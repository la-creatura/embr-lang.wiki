# `pmbr` - read and unpack package files

> native plugin; `import "pmbr"`. Part of the [plugin reference](plugin-reference).

reads [`.pmbr` packages](package-format) from a script, and unpacks one the way `import` would, without running anything in it. needs the `filesystem` capability.

| function | notes |
|---|---|
| `pmbr_header(path: str) -> map` | the table of contents: `format`, `abi` (the plugin interface number, 0 with no plugin), `version`, `id`, `size`, and `entries`, an array of maps with `label`, `offset`, `length` and `sha256`. raises if the file is not a package or is damaged |
| `pmbr_meta(path: str) -> map` | what the package says about itself: `name`, `version`, `description`, `kind` (`module` or `plugin`), `capabilities`, `targets` (platforms with a build), `builds` (`platform/tag` for each build of a plugin), `files`, `libraries`, `requires` (a map from name to version), `abi`, `id`, `size`, `signed` (1/0), `signer` (the public key in hex, `""` when unsigned), `trusted` (1 when the signature is valid and the key is in your trust list or the project's) and `problems` (empty when the package is fine, a signature that does not match is a problem). nothing is unpacked, safe on a downloaded file |
| `pmbr_unpack(path: str) -> str` | checks the package like `import` does (every file against its sha256, a capability the host denies refuses it), writes its files into the cache folder and gives that folder. nothing in it is run. the package is also registered, so `package_path` in the [package](plugin-package) plugin finds its files |

`pmbr_unpack` is the way to get a package's script module as a map of its globals, which a plain `import` does not give:

```
import "pmbr"
dir = pmbr_unpack("tools.pmbr")
tools = load_module(dir + "/tools.embr")     # a map of what the module defines
print(tools["greet"]("you"))
```

unlike `import`, the file can have any name, not only `<package>.pmbr`.
