# `embrmeta` — programmatic global create/update/delete

> native plugin; `import "embrmeta"`. Part of the [Plugin Reference](Plugin-Reference).

Motivating use case: an FFI-declarations script module installing a
callable under a C function's own runtime-parsed name — embr's syntax has
no way to assign to "whatever variable this string names," so this plugin
exposes that as a primitive over `Interpreter::defineGlobal`/
`undefineGlobal`/`hasGlobal`/`getGlobal` (§9). "Global" here means the
front/native scope layer — visible from every module, unaffected by
import's per-module export filtering, and distinct from whatever a
module's own local scope might shadow.

| Function | Notes |
|---|---|
| `meta_set(name: str, value: any)` | creates or overwrites a global binding; works uniformly for a plain value or a callable |
| `meta_get(name: str) -> any` | reads a global by name, bypassing any local-scope shadow; raises `"meta_get: undefined global: <name>"` if undefined |
| `meta_has(name: str) -> num` | 1/0 |
| `meta_undef(name: str) -> num` | 1 if something was actually removed, 0 if it was a no-op (not an error) |

**VM-specific instruction injection is deliberately *not* exposed here.**
The VM does have an internal splicing mechanism (`VmRunner::inject()`) for
inserting raw `Instruction` sequences into a running chunk, but this plugin
does not wrap it — that mechanism operates on backend-internal state (the
`Op` enum, a specific live `VmRunner` instance, per-chunk string tables)
with no meaningful script-level representation, unlike global-scope
manipulation, which is backend-agnostic shared `Interpreter` state. This
remains a separately-scoped, still-open idea, not something embedded in
`embrmeta`.
