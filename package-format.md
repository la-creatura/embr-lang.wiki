# packages (`.pmbr`)

a package is one file that holds everything one `import "name"` can pick: a script module or a native plugin (a build for each platform), the libraries a module wraps, and any files it needs. it says what it is, what it needs and which platforms it runs on in the file itself, so a tool can read all that without running anything and without opening a library.

three kinds of package come out of the same format:

| package | holds | needs |
|---|---|---|
| a plugin | `meta.embr` and the library for each platform | what the plugin says it needs |
| a module | `meta.embr`, the module (`.embr` source or compiled `.vmbr`), maybe more scripts and data | what its imports need |
| a module that wraps a library | the same, plus the library for each platform | always `native` |

## making one

put the files in a folder with a `meta.embr` next to them and run `embr pack`:

```
mylib/
    meta.embr
    mylib.embr
    lib/linux-x86_64/libmylib.so
    lib/windows-x86_64/mylib.dll
```

```
__package__ = {
    "name": "mylib",
    "version": "1.0.0",
    "description": "adds numbers through a C library",
    "capabilities": ["native"],
    "module": "mylib.embr",
    "libraries": ["lib/{target}/libmylib.so", "lib/{target}/mylib.dll"],
}
```

```bash
embr pack mylib -o mylib.pmbr
```

`meta.embr` holds one literal map (like `__module__`, it is read from the text, never run). the keys:

| key | meaning |
|---|---|
| `name` | what a script imports. letters, digits, `_` and `-`. the file must be called `name.pmbr` |
| `version`, `description` | free text, shown by `embr packages` |
| `capabilities` | what the package may do: `filesystem`, `network`, `process`, `env`, `threads`, `native`. the package's own entry point must not need more |
| `module` | the entry point when it is a script module, a label |
| `plugin` | the entry point when it is a plugin: a map from platform to the label of its library, or to a map from C++ ABI tag to label when there are several builds (see below) |
| `libraries` | native libraries the module wraps, labels. `{target}` stands for the platform. a package with any must declare `native` |
| `requires` | other packages, plugins or modules it needs, as a map from name to an exact version: `{"json": "1.0.0"}` |

a package has exactly one entry point, a `module` or a `plugin`: one import, one thing it gives. a file in `libraries` is just a file to embr; it is the module that opens it (see `package_path` below).

a platform is written like `linux-x86_64`, `windows-x86_64`, `macos-arm64`. `embr pack` refuses a package that is wrong on its own: an entry point that is not in the folder, two entry points, a module that needs more than `capabilities` says, bundled libraries without `native`, and (for the platform it runs on) a plugin library that is not the plugin `meta.embr` describes.

## reading one

```bash
embr package mylib.pmbr            # what it says about itself and what is inside
embr package mylib.pmbr --json
embr packages                      # the installed ones
embr unpack mylib.pmbr some_dir    # write every file out
```

nothing is unpacked into the cache and nothing is run. in a script, `pmbr_header(path)` and `pmbr_meta(path)` in [pmbr](plugin-pmbr) give the same as maps.

## importing one

`import "mylib"` looks for `mylib.pmbr` in the same places as a plugin (next to the script, in a `packages` folder there, next to `embr`, in the folders of `EMBR_PATH`), before a loose `mylib.so` or `mylib.embr`. `import "mylib.pmbr"` names the file.

1. the table of contents and `meta.embr` are read and checked. a host that denies a capability the package declares refuses it here, before anything is unpacked.
2. the package is unpacked, each file where its label says, into a folder named after the package and its id. the cache folder is `EMBR_PACKAGE_DIR`, else `~/.cache/embr/packages` (`%LOCALAPPDATA%\embr\packages` on Windows, `~/Library/Caches/embr/packages` on macOS). a package that is already there is not written again. the table of contents is kept in the folder as `.header`.
3. a plugin: the library for this platform is hashed again, opened, and what it says about itself must match: its name, its version, and no capability the package leaves out.
   a module: its imports must not need more than the package declares. then it runs from the unpacked folder, so it can `import "other.embr"` a file that came in the package.

`import` is the way in. `load_module` does not know packages, because what it adds is the module's globals as a map, and that is one step from the unpacked files: `dir = pmbr_unpack("x.pmbr")` unpacks (and checks) without running anything, and `load_module(dir + "/x.embr")` gives the map. see [pmbr](plugin-pmbr).

`--sandbox` and `--deny-caps` apply as they do to a plugin: a package is looked for only in the folders the host controls, and refused when it needs a denied capability.

### requirements

`requires` lists what the package needs to be installed next to it. importing the package checks that each one is there at that exact version, in the places `import` looks: a package (`name.pmbr`), a plugin library (its version from its own description) or a script module (its `__module__` version). a missing one, or another version, refuses the import with a message naming both. nothing is imported for you: the package's module still writes its own `import "json"`. a package does not inherit the capabilities of what it requires, only of what it imports.

### the other files

a module that wraps a library asks where it is:

```
import "ffi.embr"
import "package"

lib = ffi_open(package_path("mylib", "lib/{target}/libmylib.so"))
ffi_cdef(lib, "int add(int a, int b);")
```

`package_path(name, label)` checks the file against its sha256 and gives its path. see [package](plugin-package).

## what is inside the file

```
"PMBR", the format number, the plugin interface number (0 with no plugin), the entry count,
the package's version, then one row per file: label, offset, length, sha256,
then the sha256 of all of that (the package's id), then the files one after the other.
```

numbers are little endian and the files are sorted by label, so the same folder always makes the same bytes. a label is a path of names with `/`: no empty name, no `.` or `..`, no backslash or colon, nothing a platform would read as something else. the reader checks every row (inside the file, no overlaps, a name once even in another case) before it looks at anything else, and the hashes catch a damaged or half-written file.

the hashes catch damage and mix-ups. they do not stop whoever makes the file from making consistent hashes. what ties a download to its publisher is the sha256 of the whole file in the registry.

## one file for several compilers

a C++ plugin is built against the C++ ABI of the program that loads it, so a C++ program that embeds embr with its own compiler needs a plugin built with a compatible one. a package can hold one build for each, named by the **C++ ABI tag**:

```
"plugin": {
    "windows-x86_64": {
        "cxx1-msvc-v143":            "lib/windows-x86_64/msvc/mylib.dll",
        "cxx1-itanium-libstdcxx13":  "lib/windows-x86_64/mingw/mylib.dll",
        "c":                         "lib/windows-x86_64/mylib_c.dll"
    },
    "linux-x86_64": "lib/linux-x86_64/mylib.so"
}
```

`embr abi` prints the tag of the embr you run (the second line is the exact toolchain). the tag is the object ABI family (`itanium` or `msvc`), the C++ runtime and its major version (`libstdcxx13`, `libcxx18`, `msvc-v143`), and what changes layouts or exceptions (`-cxx98` for the old string ABI, `-debugstl` or `-debug` for debug libraries, `-static` for a static MSVC runtime, `-noexc` without exceptions, `-32` on 32 bit), after the number of embr's C++ interface (`cxx1`). **the compiler is not part of it**: gcc and clang on the same libstdc++ have the same tag, and so do MSVC 19.38 and 19.39.

- a plugin whose tag equals the tag of the embr that loads it is loaded, even if another compiler made it. when its exact toolchain differs, embr prints a warning naming both (`EMBR_NO_ABI_WARNINGS=1` hides it). a plugin with another tag is refused, with both tags in the message.
- the loader takes the build with its own tag, then the one named `c` (a C plugin, written against `embr_plugin.h`, which any compiler's embr can load), then one that does not say (a plain label). if none fits, the message lists the tags the package has.
- `embr pack` opens the libraries of its own platform and checks the tag you wrote against the one the library says (a C plugin is `c`), and the name, version and capabilities as before. a library of another ABI can be read there too, it just cannot be loaded.
- `embr merge` joins builds by platform and tag, so each compiler's build can be packed on a machine with that compiler. a plain label (no tag) still works for a package with one build per platform.

## one file for several platforms

a plugin library is built per platform, often on different machines. there are two ways to get them into one package:

- copy the libraries into one folder, list them all in `plugin` (or `libraries`) in `meta.embr`, and run `embr pack` once. only the library of the platform you pack on is checked against `meta.embr`.
- or pack on each machine (each folder's `meta.embr` names only its own platform) and join the results:

```bash
embr merge linux.pmbr windows.pmbr macos.pmbr -o mylib.pmbr
```

`embr merge` refuses packages that are not the same package: the name, version, description, capabilities, entry point, plugin interface number and `requires` must agree. the `plugin` maps and the `libraries` are joined, the files are the union, and a label that is a different file in two of them is an error. the order of the inputs does not matter, the result is the same bytes.

## the unpacked files

unpacked packages stay in the cache folder, one folder per package and id, so an older version is still there after you install a newer one. each folder keeps a `.sources` file with the package files it was unpacked from. `embr cache clean --packages` removes the folders nothing uses: half-written ones, ones whose table of contents does not match the folder name, ones whose package file is gone or has changed, and temporary folders older than ten minutes. `--all` removes every folder (they are unpacked again on the next import).

## signing

a package can be signed, so its publisher can be told without a registry. keys are Ed25519 (32 byte public keys, 64 byte signatures).

```bash
embr keygen alice                          # writes alice.key (secret, keep it) and alice.pub (give it out)
embr pack mylib --sign alice.key -o mylib.pmbr
embr sign mylib.pmbr --key alice.key       # or sign a finished file; an older signature is replaced
embr package mylib.pmbr                    # signed by: <key>  (trusted | not in your trust list)
```

the signature signs the package's id (the sha256 of the table of contents, which already holds the hash of every file) under a fixed label. it sits after the last file, as `"PSIG"`, the public key and the signature, so the table of contents is not touched and a package is signed after it is packed. changing anything in the package afterwards, a file or a hash, breaks the signature. `embr merge` writes a new package, so it is unsigned: sign the result.

a signature that does not match always refuses the package (`import`, `embr pkg`, `pmbr_meta` reports it in `problems`). a missing signature, or one by a key you do not trust, refuses it only when the host asks for signed packages:

```bash
embr --require-signed script.embr          # imports only packages signed by a trusted key
embr pkg install mylib --require-signed    # same for the package manager
```

a key is trusted when it is in

- your list: `embr trust alice.pub "alice's key"` (or the 64 hex digits), `embr untrust`, `embr trusted`. the list is a text file, one key a line, in `~/.config/embr/trusted_keys` (`%APPDATA%\embr\trusted_keys` on Windows, `~/Library/Application Support/embr/trusted_keys` on macOS), or where `EMBR_TRUST_FILE` says
- the project's `embr.json` in the working folder: `"trusted_keys": ["<64 hex digits>"]`. a sandboxed host (`--sandbox`, `--deny-caps`) does not read it, because a script could have planted it
- a host program's own list, `PluginPolicy::trustedKeys`, for an embedder

### pinning the signer

trusting a key says who may sign. it does not say that the package called `foo` has always been signed by the same one. `embr pkg` remembers that: the first time a package is installed, the key that signed it (or that it was unsigned) is written to the installed list and to `embr.lock`, and a later install of that name signed by another key is refused:

```
pkg error: pkg: foo was signed by the key 5f6eaa68627bc083... when you installed it, and foo@1.1.0 is signed by the key 1db907e6d79fc2c1..., if the publisher changed keys on purpose, install it again with --allow-signer-change
```

the same goes for a package that was signed and now is not, and for one that was not and now is. `embr pkg install foo --allow-signer-change` accepts the new signer and pins it. `embr pkg pins` lists what each installed package is pinned to. when installing from `embr.lock`, the file must be signed by the key the lock says. this is trust on first use, like an ssh host key: it catches a name that changes hands, but not a first install that was already the wrong one, so combine it with `--require-signed` and your own trust list.

a script module or a plugin file on its own cannot be signed, so `--require-signed` refuses them in `embr pkg`. pack them as a package to sign them. nothing here says a signed package is safe: it says who made it. what the package may do is still its declared capabilities.

## packages and `embr pkg`

a registry entry can say `"type": "package"`. `embr pkg install` puts the file in `./packages/`, where `import` already looks. before that it reads the downloaded file (`pmbr_meta`), and refuses it when it needs a capability that `--deny-caps` denies, or more than the registry claims, or when it `requires` something the registry does not list as a dependency of that version (the registry's `deps` are what gets installed with it). with `--require-signed` (or `require_signed` in `pkg_configure`) only a package signed by a trusted key is installed. unlike a plugin, a package can be checked before it is installed, because its description is in the file. see [module-pkg-embr](module-pkg-embr).

`embr package mylib.pmbr --registry-entry /artifacts/mylib.pmbr` prints the registry entry for a package served at that url, made from the file itself: the sha256 of the whole file, the description, the capabilities, and `deps` from `requires`. a registry maintainer pastes it into `index.json` instead of writing it by hand.
