# `embrmeta` - programmatic global create/update/delete

> native plugin; `import "embrmeta"`. Part of the [plugin reference](plugin-reference).

embr's syntax has no way to assign to "whatever variable this string names". this plugin adds that as a primitive on top of `Interpreter::defineGlobal`/`undefineGlobal`/`hasGlobal`/`getGlobal` (see the [plugin binding api](plugin-binding-api)). the main use is a script module that installs a callable under a C function's own name, which it only learns at runtime (that's what `ffi.embr` does). "global" here means the front/native scope layer: visible from every module, not touched by import's per-module export filtering, and separate from whatever a module's own local scope might shadow.

| function | notes |
|---|---|
| `meta_set(name: str, value: any)` | creates or overwrites a global binding, works the same for a plain value or a callable |
| `meta_get(name: str) -> any` | reads a global by name, ignoring any local-scope shadow. raises `"meta_get: undefined global: <name>"` if undefined |
| `meta_has(name: str) -> num` | 1/0 |
| `meta_undef(name: str) -> num` | 1 if something was removed, 0 if there was nothing to remove (not an error) |

**raw instruction injection is deliberately *not* exposed here.** the VM has an internal way to splice raw `Instruction` sequences into a running chunk (`VmRunner::inject()`), but this plugin doesn't wrap it. it works on backend internals (the `Op` enum, a live `VmRunner`, per-chunk string tables) that mean nothing at script level, unlike global-scope changes, which are backend-agnostic `Interpreter` state. it stays a separate, open idea.
