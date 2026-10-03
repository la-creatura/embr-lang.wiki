# 9. plugin binding API (for plugin authors)

every native plugin is a `.so`/`.dll`/`.dylib` that ends in an `EMBR_PLUGIN` block, which expands to this (`include/embr/core/root.h`):

```cpp
#define EMBR_PLUGIN extern "C" void embr_register(embr::Interpreter *interp)
```

inside that block you register functions and globals with:

- **`interp->bind(name, NativeFn)`**: no arity or type checking at all.
- **`interp->bindSig(name, vector<Param> sig, NativeFn)`**: the form nearly every real plugin uses. it attaches a `Param` signature that the call path uses for arity/type checks and that introspection natives (`fn_sig()`, etc) read. the usual habit is to wrap `Param::req`/`Param::opt` in tiny local helpers:
  ```cpp
  static Param pStr(std::string n) { return Param::req(std::move(n), TS::Str); }
  static Param pOpt(std::string n, TypeSet m = TS::Any) { return Param::opt(std::move(n), m); }
  ```
- **`interp->define(name, value, typeset=Any)`**: writes into the *currently active* scope (that's what `local`/`auto` use, plugin registration normally shouldn't, it should target the global layer).
- **`interp->defineGlobal(name, value)` / `undefineGlobal` / `hasGlobal` / `getGlobal`**: the global layer, reachable even from inside an active module scope. use them to install a binding under a **name that is only known at runtime** (a plain `name = value` can't do that, since its target has to be an identifier written in the source). that's the whole point of [`embrmeta`](plugin-embrmeta), and it's how `ffi.embr`'s `ffi_cdef` installs a function like `InitWindow` as a real global after reading that name out of a C declaration string.

`Param`/`TypeSet` helpers (`include/embr/core/types.h`): `Param::req(name, ts)`, `Param::opt(name, ts)`, `Param::rest(name, ts)` (variadic, collects the remaining args into an array). `TS::` constants: `TS::Float, TS::Int, TS::Num (Number|Int), TS::Str, TS::Arr, TS::Map, TS::Fn, TS::Ptr, TS::Any`.

**raising errors**: `raiseError(context, msg[, range, srcMap])`. the 2-argument form (no range) is what almost every plugin binding uses. the first argument becomes the `kind` field a script sees through `catch e ... e["kind"]` (see [error handling](error-handling)).

**opaque handles**: use `Value::makePointer`/`Value::makeUserdata<T>`/`TypedPtr`, never a plain map a script could forge. see the [type system](type-system) and [writing plugins](writing-plugins) (the "typed pointers, never maps" section).

**calling back into script code**: use `embr::invoke(interp, callee, args, site)` (`include/embr/core/invoke.h`), never a specific backend's `Runner`/`VmRunner` directly, so the plugin binary works with whichever backend(s) the host was built with. the choice is made per callable: if the VM is compiled in and the callee's body was VM-compiled, it runs on a fresh `VmRunner`, otherwise it falls through to the tree-walker (if compiled in) or the VM's own native-call path as a last resort.
a `callee` that isn't `Callable` isn't necessarily the end of it: see "Dunder dispatch" in the [type system](type-system). if `callee` is a typed pointer whose tag has a `__<tag>_call` global, that gets called instead (with `callee` put in front of `args`), the same fallback a plain script call gets.

**loading a script module from a plugin**: use `embr::loadEmbrModule(interp, path, site, mutateCallerScope, forceReload=false)`, the same backend-agnostic entry point that `load_module()` and `import` itself use (see the [module system](module-system)). this is how the worker threads of `parallel`/`async` load a task module into their own fresh `Interpreter`.

**sharing a real C++ type between two plugins at compile time** (not a runtime or link dependency): a plain relative `#include` of a sibling plugin's header, like `ffi.cpp`'s `#include "../embrtypes/embrtypes.h"` to read `TypeDesc`'s field layout directly. there is still no `dlopen`-time dependency between the two `.so`s, the same way `core/value.h`'s `Value` crosses every plugin boundary through the single-header build.

**duplicating a convention across plugins** (the default, when two plugins only need to *agree* on what a Value means, not share a struct layout): copy the small piece of logic into both files with a comment saying to keep them in sync. examples: the `"bool"`/`"nil"` tagged-pointer convention copied between `embrtypes.cpp` and `json.cpp`, and `isCrossThreadSafe()` copied between `parallel.cpp` and `async.cpp`.
