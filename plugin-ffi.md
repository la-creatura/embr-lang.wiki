# `ffi` — libffi-based foreign function interface

> native plugin; `import "ffi"`. Part of the [plugin reference](plugin-reference).

usually imported together with `embrtypes`. a call can use `i8..f64, ptr, str, nil (as the return type, meaning void)` and structs built from those. other `TypeDesc` kinds raise a clear error.

| function | notes |
|---|---|
| `ffi_open(path) -> ptr<ffi.lib>` | `dlopen`, raises with the platform's own dlerror text |
| `ffi_close(lib)` | closes right away (not deferred to the gc), raises if already closed |
| `ffi_sym(lib, name) -> ptr<ffi.sym>` | holds only a **weak** reference to the lib handle, so it raises cleanly (no undefined behavior) if the library was closed first |
| `ffi_call(sym, ret: desc\|nil, arg_types: arr of desc, args: arr) -> any` | one-shot: rebuilds the cif on every call, fine for a single call, wasteful in a loop |
| `ffi_prepare(sym, ret, arg_types) -> ptr<ffi.prepared>` | resolves the types and runs `ffi_prep_cif` **once**, then caches it |
| `ffi_invoke(prepared, args) -> any` | fast path for a prepared call |
| `ffi_callback(fn: fn, ret, arg_types) -> ptr<ffi.callback>` | makes a real executable C function pointer that calls back into `fn`. **not** refcounted: it lives until `ffi_callback_free` |
| `ffi_callback_free(cb)` | raises if already freed |
| `ptr_null() -> ptr` | canonical null pointer (no pointer literal syntax in embr) |
| `ptr_offset(p, n?) -> ptr` | pointer displaced by `n` bytes |
| `ptr_read(p, desc) -> any` / `ptr_write(p, desc, val)` | raise on a null pointer; struct descriptors expect/produce a field-name-keyed map |
| `ffi_call_var(sym, ret, arg_types, args, nfixed) -> any` | variadic version. uses `ffi_prep_cif_var`, which the ABI needs (x86-64 SysV, for one, counts vector registers in `%al`) |
| `ffi_prepare_var(sym, ret, arg_types, nfixed) -> ptr<ffi.prepared>` | cached variadic prepare. **only valid for calls with exactly this total argument count**, because libffi bakes the total count into the cif |

**marshaling notes**:
- strings are passed as a `malloc`'d null-terminated buffer, freed after the call.
- integer args and returns use an exact `int64` (not a round trip through a double), so full 64-bit values keep their precision. the register-width return slot is read first and narrowed after, to avoid garbage on big-endian or partly uninitialized little-endian reads.
- the struct-by-value `ffi_type` cache is **`thread_local`**, not a shared static, to avoid a data race between threads in the same loaded `.so` (same reasoning as `embrmath`'s `thread_local` PRNG).

`ffi.cpp` itself has **no C struct/typedef parser**. that's the job of the separate script module [`ffi.embr`](module-ffi-embr).
