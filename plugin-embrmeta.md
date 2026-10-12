# `embrmeta` - programmatic global create/update/delete

> native plugin; `import "embrmeta"`. Part of the [plugin reference](plugin-reference).

embr's syntax has no way to assign to "whatever variable this string names". this plugin adds that as a primitive on top of `Interpreter::defineGlobal`/`undefineGlobal`/`hasGlobal`/`getGlobal` (see the [plugin binding api](plugin-binding-api)). the main use is a script module that installs a callable under a C function's own name, which it only learns at runtime (that's what `ffi.embr` does). "global" here means the front/native scope layer: visible from every module, not touched by import's per-module export filtering, and separate from whatever a module's own local scope might shadow.

| function | notes |
|---|---|
| `meta_set(name: str, value: any)` | creates or overwrites a global binding, works the same for a plain value or a callable |
| `meta_get(name: str) -> any` | reads a global by name, ignoring any local-scope shadow. raises `"meta_get: undefined global: <name>"` if undefined |
| `meta_has(name: str) -> num` | 1/0 |
| `meta_undef(name: str) -> num` | 1 if something was removed, 0 if there was nothing to remove (not an error) |
| `meta_overload(base: str, fn: fn) -> str` | adds `fn` to the overload group `base` under the next free number and returns the name it made (`base__1`, then `base__2`, ...). see below |
| `meta_overloads(base: str) -> arr` | the names of the members of the group, in number order |
| `meta_plugins() -> arr` | one summary map per native plugin imported so far, in import order (see below) |
| `meta_plugin(name: str) -> map` | the summary of one imported plugin plus its functions; raises if it was not imported |
| `meta_modules() -> arr` | one summary map per script module imported so far, sorted by path (see below) |
| `meta_module(name: str) -> map` | the summary of one imported script module plus its functions; raises if it was not imported |
| `meta_module_file(path: str) -> map` | the same for any script module file (`.embr`, or a compiled `.vmbr`) by path, imported or not. nothing in the file is run |

**overloads.** a group is the functions `base__1`, `base__2`, ... and a bare `base(x)` picks one by the argument types (see [type system](type-system), overload groups). `meta_overload` writes the number for you: the next one is always one above every number the group has had, so a number is never reused, even after `meta_undef("area__2")`. give each function typed parameters, because that is what the dispatcher tells them apart by. it raises when `base` is already a plain function, is empty, or already ends in `__<number>`. a script compiled before the group existed still works: the bare name is bound when the first member is added, and calls to it are dispatched when they run (no compile-time pick is possible for code that was compiled earlier).

```
import "embrmeta"
meta_overload("area", fn(r: int) return r * r end)        # area__1
meta_overload("area", fn(w: str) return len(w) end)       # area__2
print(area(5))        # 25
print(area("abc"))    # 3
```

**what a plugin says about itself.** every native plugin describes itself: a name, a version, a one line description, the capabilities it needs, and a doc line for each function. `meta_plugins()` and `meta_plugin(name)` give a script that description, and `embr plugins` / `embr plugin NAME` give it on the command line (see [writing plugins](writing-plugins)). the map has these keys:

| key | value |
|---|---|
| `name`, `version`, `description` | as the plugin wrote them |
| `kind` | `"c"` (a plugin written against `embr_plugin.h`) or `"cxx"` |
| `abi` | the plugin interface number (`1` today) the plugin was built for |
| `build_id` | for a C++ plugin, the compiler, standard library and embr C++ interface it was built with; `""` for a C plugin |
| `abi_tag` | for a C++ plugin, its C++ ABI tag (`cxx1-itanium-libstdcxx13`): what embr compares to decide whether it can load it; `""` for a C plugin |
| `capabilities` | array of names the plugin needs: `filesystem`, `network`, `process`, `env`, `threads`, `native` |
| `optional_capabilities` | array of names it uses only when allowed (embrlib's file functions) |
| `path` | the file it was loaded from |
| `functions` | (`meta_plugin` only) an array of maps with `name`, `signature`, `doc` and `group` |

a `signature` is read from the function the plugin really bound, so it cannot drift from the code. a numbered function (`math_abs__1`) has its overload group (`math_abs`) in `group`, otherwise `group` is `""`.

```embr-run
import "embrlib"
import "embrmeta"
import "regex"
p = meta_plugin("regex")
print(p["name"], p["kind"], p["capabilities"])
for f in p["functions"]
    if f["name"] == "re_test"
        print(f["signature"])
    end
end
```
```output
regex cxx []
fn re_test(string: str, pattern: str, flags?: str) -> int
```

**what a script module says about itself.** a module declares its version, description and capabilities with a `__module__` map, and `meta_module(name)` reads it back (the name is the `name` in the map, or the file name). nothing is run to read it: the file is parsed and the map is taken from the text. the keys are `name`, `version`, `description`, `path`, `declared` (1 if it has a `__module__`), `dynamic_imports`, `capabilities` (what the module needs: declared plus what its imports need), `declared_capabilities`, `inferred_capabilities`, `problems` (why embr would refuse it), `imports` (each with `path`, `kind`, `found` and `capabilities`) and, for `meta_module` and `meta_module_file`, `functions` (`name`, `signature` and `doc`). see [module system](module-system) for how a module declares itself.

`meta_module_file` is the one to use on a file you have not imported, for example a package that was just downloaded. it only parses the file and looks up the plugins it imports in the places the host controls, never next to the file, so reading a stranger's module cannot run anything. there is no such function for a native plugin file: opening one runs its start-up code.

**raw instruction injection is deliberately *not* exposed here.** the VM has an internal way to splice raw `Instruction` sequences into a running chunk (`VmRunner::inject()`), but this plugin doesn't wrap it. it works on backend internals (the `Op` enum, a live `VmRunner`, per-chunk string tables) that mean nothing at script level, unlike global-scope changes, which are plain `Interpreter` state any backend can use. it stays a separate, open idea.
