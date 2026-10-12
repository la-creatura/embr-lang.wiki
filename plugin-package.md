# `package` - the files that came in a package

> native plugin; `import "package"`. Part of the [plugin reference](plugin-reference).

a [package](package-format) is unpacked once into a folder. this plugin lets its entry point find the other files that came in it: a library it wraps, data it reads. the package has to be imported already; its own module runs after that, so a module can ask in its first line.

| function | notes |
|---|---|
| `package_dir(name: str) -> str` | the folder the package was unpacked into. raises if the package was not imported |
| `package_path(name: str, label: str) -> str` | where one file of the package is, after checking it against the package's sha256. `{target}` in the label is this platform (`linux-x86_64`). raises if there is no such file, if the label is not a name inside a package, or if the file was changed after it was unpacked |
| `package_files(name: str) -> arr` | the labels of every file in the package, sorted |

```
import "ffi.embr"
import "package"
lib = ffi_open(package_path("mylib", "lib/{target}/libmylib.so"))
```

the plugin needs no capability: it only says where files are. opening a library is the `native` capability of whoever calls `ffi_open`, and a package that bundles one has to declare it.
