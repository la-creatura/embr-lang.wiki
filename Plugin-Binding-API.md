# 9. Plugin Binding API (for plugin authors)

Every native plugin is a `.so`/`.dll`/`.dylib` ending in an `EMBR_PLUGIN`
block, which expands to (`include/embr/core/root.h`):

```cpp
#define EMBR_PLUGIN extern "C" void embr_register(embr::Interpreter *interp)
```

Inside that block, register functions/globals via:

- **`interp->bind(name, NativeFn)`** — no arity/type checking at all.
- **`interp->bindSig(name, vector<Param> sig, NativeFn)`** — the form
  virtually every real plugin uses; attaches a `Param` signature consumed
  by the invocation path's arity/type checking and by introspection natives
  (`fn_sig()`, etc). Convention: wrap `Param::req`/`Param::opt` in tiny
  local helpers, e.g.:
  ```cpp
  static Param pStr(std::string n) { return Param::req(std::move(n), TS::Str); }
  static Param pOpt(std::string n, TypeSet m = TS::Any) { return Param::opt(std::move(n), m); }
  ```
- **`interp->define(name, value, typeset=Any)`** — writes into the
  *currently active* scope (used by `local`/`auto`, not typically by plugin
  registration itself, which should target the global layer).
- **`interp->defineGlobal(name, value)` / `undefineGlobal` / `hasGlobal` /
  `getGlobal`** — the global layer, reachable even from inside an active
  module scope, for installing a binding under a **name only known at
  runtime** (a plain `name = value` assignment can't do this, since its
  target must be a compile-time identifier token). This is `embrmeta`'s
  entire purpose (§10) — e.g. `ffi.embr`'s `ffi_cdef` installing a function
  like `InitWindow` as a real global, having parsed that name out of a C
  declaration string at runtime.

`Param`/`TypeSet` helpers (`include/embr/core/types.h`): `Param::req(name,
ts)`, `Param::opt(name, ts)`, `Param::rest(name, ts)` (variadic — collects
remaining args into an array). `TS::` constants: `TS::Float, TS::Int,
TS::Num (Number|Int), TS::Str, TS::Arr, TS::Map, TS::Fn, TS::Ptr, TS::Any`.

**Raising errors**: `raiseError(context, msg[, range, srcMap])` — the
2-arg form (no range) is what almost every plugin binding uses. The first
argument becomes the `kind` field a script sees via `catch e ... e["kind"]`
(§6).

**Opaque handles**: use `Value::makePointer`/`Value::makeUserdata<T>`/
`TypedPtr`, never a plain, script-forgeable map — see §4 and AGENTS.md's
"typed pointers over spoofable maps" convention.

**Calling back into script code**: use `embr::invoke(interp, callee, args,
site)` (`include/embr/core/invoke.h`), never a specific backend's
`Runner`/`VmRunner` directly, so the plugin binary works whichever
backend(s) the host process was compiled with. Dispatch is per-callable: if
the VM is compiled in and the callee's body was actually VM-compiled, it
runs on a fresh `VmRunner`; otherwise it falls through to the tree-walker
(if compiled in) or the VM's own native-call path as a last resort.
`callee` not being `Callable` isn't necessarily the end of it either — see
§4's "Dunder dispatch": if `callee` is a typed pointer whose tag names a
`__<tag>_call` global, that's invoked instead (`callee` prepended to
`args`), the same fallback a plain script-level call gets.

**Loading a script module from a plugin**: use `embr::loadEmbrModule(interp,
path, site, mutateCallerScope, forceReload=false)` — the same
backend-agnostic entry point `load_module()` and `import` itself use (§7).
This is how `parallel`/`async`'s worker threads load a task module into
their own fresh `Interpreter`.

**Sharing a real C++ type between two plugins at compile time** (not a
runtime/link dependency): a plain relative `#include` of a sibling plugin's
header, e.g. `ffi.cpp`'s `#include "../embrtypes/embrtypes.h"` to read
`TypeDesc`'s field layout directly — still no `dlopen`-time dependency
between the two `.so`s, exactly like `core/value.h`'s `Value` already
crosses every plugin boundary via the single-header amalgamation.

**Convention duplication across plugins** (the default, when two plugins
just need to *agree* on a Value's meaning, not share a struct layout): copy
the small piece of logic into both files with a comment saying to keep them
in sync — e.g. `"bool"`/`"nil"` tagged-pointer conventions duplicated
between `embrtypes.cpp` and `json.cpp`; `isCrossThreadSafe()` duplicated
between `parallel.cpp` and `async.cpp`.
