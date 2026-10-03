# `pkg.embr` — package manager

> script module; `import "pkg.embr"`. Part of the [script modules](script-modules).

a package manager written in embr itself on top of `http`, `fs`, `json`, `embrlib` and `str`, and hooked into the CLI: `embr pkg [--registry URL] install NAME [VERSION]`, `embr pkg list`, `embr pkg remove NAME`, `embr pkg versions NAME`. as a library (`import "pkg.embr"`):

| function | notes |
|---|---|
| `pkg_configure(opts)` | `{"registry_url": "http://host:port", ...}`; raises if unset when a registry is needed |
| `pkg_install(name, spec?)` / `pkg_remove(name)` / `pkg_list()` | `spec` is an exact version or `"latest"` (default); `pkg_list()` returns name → `{version, type, ...}` |
| `pkg_fetch_index()`, `pkg_versions(index, name)`, `pkg_resolve(index, name, spec)` | registry index access and semver resolution (ascending order; `"latest"` prefers the index's own `latest` field, else the highest semver) |

a **registry** is anything that serves `GET <registry_url>/index.json`: `{ "<name>": {"latest": "2.0.0", "versions": {"1.0.0": {"url": "...", "sha256": "...", "type": "embr"}, ...}} }`.
- `url` is resolved against `registry_url` unless it's already an absolute `http(s)://` url (so an index can point straight at release assets).
- `type` says where an artifact is installed: `embr` goes to `./modules/`, `plugin` goes to `./plugins/` (both are already on the `import` search path), anything else goes to `./vendor/`.
- `sha256` is optional. if it's there, a download that doesn't match is rejected, never installed or cached.
- downloads are cached per `name-version`, so switching between versions you already downloaded needs no network.

see the header of `modules/pkg.embr` for the full protocol notes.
