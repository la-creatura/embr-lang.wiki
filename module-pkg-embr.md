# `pkg.embr` - package manager

> script module; `import "pkg.embr"`. Part of the [script modules](script-modules).

**capabilities.** needs `network` and `filesystem` (it downloads with `http` and writes files). declared in its `__module__`, see [module system](module-system). a package it installs is checked against `--deny-caps` first, see below.

a package manager written in embr itself on top of `http`, `fs`, `json`, `embrlib` and `str`, and hooked into the CLI: `embr pkg [--registry URL] install NAME [VERSION]`, `embr pkg install` (everything the project lists), `embr pkg list`, `embr pkg remove NAME`, `embr pkg versions NAME`. as a library (`import "pkg.embr"`):

| function | notes |
|---|---|
| `pkg_configure(opts)` | `{"registry_url": "http://host:port", ...}`; raises if unset when a registry is needed |
| `pkg_install(name, spec?)` / `pkg_remove(name)` / `pkg_list()` | `spec` is an exact version, `">=X.Y.Z"` or `"latest"` (default). installs what the package depends on too, and records it in `embr.json` and `embr.lock`. `pkg_remove` takes it out of `embr.json` and deletes `embr.lock`. `pkg_list()` returns name → `{version, type, ...}` |
| `pkg_install_project()` | installs everything `embr.json` lists, see below |
| `pkg_info(name, spec?)` | what the registry says about a package, without installing it: `name`, `version`, `type`, `url`, `sha256`, `deps`, `description`, `capabilities` and `claimed` (1 if the registry says what it needs) |
| `pkg_verify(name, spec?)` | `pkg_info`, and the downloaded file read as well (it is fetched into the cache, checked against its sha256, nothing is installed). adds `verified` (1 when the file was read), `file_capabilities`, `file_version`, `file_description`, `problems` and `over_claimed` (what the registry claims that the file does not need). a native plugin is never opened, so for `"type": "plugin"` `verified` is 0 |
| `pkg_download(name, version, entry)` | downloads (or reuses the cached copy of) one version's artifact, checking its sha256, and gives the path of the cached file |
| `pkg_load_manifest()` / `pkg_save_manifest(m)` | read and write the manifest of installed packages (name → `{version, type, path}`) |
| `pkg_load_project()` | the project file `embr.json` as a map (`{}` when there is none) |
| `pkg_main(argv)` | what `embr pkg ...` runs: the command line as an array, gives the process exit code |
| `pkg_resolve_all(index, wants)` | the version of every wanted package and of everything they depend on, name → version. raises on a conflict |
| `pkg_fetch_index()`, `pkg_versions(index, name)`, `pkg_resolve(index, name, spec)` | registry index access and semver resolution (ascending order; `"latest"` prefers the index's own `latest` field, else the highest semver) |

the rules for the index are written down as a JSON schema, `tools/pkg/registry.schema.json` in the embr source, and `python3 tools/pkg/check_registry.py index.json` checks an index against it (also that `latest` and every dependency exist in the index). `tools/pkg/example-index.json` is a small valid one.

a **registry** is anything that serves `GET <registry_url>/index.json`: `{ "<name>": {"latest": "2.0.0", "versions": {"1.0.0": {"url": "...", "sha256": "...", "type": "embr"}, ...}} }`.
- `url` is resolved against `registry_url` unless it's already an absolute `http(s)://` url (so an index can point straight at release assets).
- `type` says where an artifact is installed: `embr` goes to `./modules/`, `plugin` goes to `./plugins/` (both are already on the `import` search path), anything else goes to `./vendor/`.
- `sha256` is optional. if it's there, a download that doesn't match is rejected, never installed or cached.
- `deps` (optional) lists what a version needs, at exact versions: `"deps": {"helper": "2.0.0"}`. they are installed with it.
- downloads are cached per `name-version`, so switching between versions you already downloaded needs no network.
- a registry can be a folder: `registry_url` `file:///path/to/registry` reads `index.json` and the artifacts from there (an offline mirror, or a test).

## the project file and the lockfile

`embr.json` says what a project needs: `{"dependencies": {"greet": "2.0.0"}}`. `embr pkg install greet` adds `greet` there at the exact version it picked. `embr pkg install` with no name installs everything listed.

`embr.lock` is what was picked: every package, the ones pulled in by `deps` too, with its exact version, url, sha256 and type, and a copy of the dependencies it was made for. as long as `embr.json` still says the same, `install` uses the lock and doesn't read the registry index, so a fresh checkout gets the same files. a download whose sha256 differs from the lock is refused. when `embr.json` changed, the versions are worked out again and a new lock is written.

when two packages need different versions of the same package, the install stops with an error that names both: `pkg: 'helper' is needed at 1.0.0 by the project and at 2.0.0 by greet@2.0.0`. there is no search for a version that suits everyone, so a dependency names an exact version.

see the header of `modules/pkg.embr` for the full protocol notes.

## capabilities of a package

a registry may say what each version needs, and `embr pkg` checks it before anything is installed:

- a version entry may carry `"capabilities": ["network"]` (any of `filesystem`, `network`, `process`, `env`, `threads`, `native`) and `"description"`. `embr pkg info NAME [VERSION]` shows them, and the dependencies. that is the registry's word. `embr pkg info --verify NAME [VERSION]` also downloads the package (nothing is installed) and prints what the file itself needs, read without running it, and any capability the registry claims that the file does not need. a native plugin is not verified, because it is never opened.
- `embr pkg install NAME --deny-caps=network,process` (or `pkg_configure({"deny_caps": ["network", "process"]})`) refuses a package that needs a denied capability, **before** it is copied into `modules/` or `plugins/`. everything the install pulls in through `deps`, and every package the project already lists, is checked the same way.
- for a script module (`"type": "embr"`) the downloaded file is **read** before it is installed (nothing in it is run, see `meta_module_file` in [embrmeta](plugin-embrmeta)): its real capabilities, from its `__module__` and its imports, are what count. if the registry claims less than the file needs, the install is refused (`the registry says netpkg@1.0.0 needs [network] but the file also needs filesystem`), so a registry cannot understate what a package does.
- a [package](package-format) (`"type": "package"`, a `.pmbr` file, installed to `./packages/`) is read like a module: its description is inside the file, so it can be checked before it is installed, plugin packages included. `embr pkg info --verify` works on it.
- `embr pkg ... --require-signed` (or `pkg_configure({"require_signed": 1})`) installs only [packages](package-format) signed by a key you trust (your `embr trust` list, the project's `trusted_keys`, or `pkg_configure`'s `trusted_keys`). a script module or plugin cannot be signed, so it is refused then.
- `embr pkg` pins the signer of each [package](package-format): a later install of the same name signed by another key (or unsigned, or newly signed) is refused unless you pass `--allow-signer-change`. `embr pkg pins` shows the pins, and `embr.lock` records them, so an install from the lock must come with the same signer.
- a native plugin (`"type": "plugin"`) is **never opened** before it is installed, because opening one runs its start-up code. so only the registry's claim is known. with `--deny-caps`, a plugin the registry gives no claim for is refused, and one that claims a denied capability too.
- the option goes after `pkg` (`embr pkg install foo --deny-caps=network`); before it, `embr --deny-caps=network pkg ...` would also deny them to `pkg` itself.
