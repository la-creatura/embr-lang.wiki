# `ffi` — libffi-based foreign function interface

> native plugin; `import "ffi"`. Part of the [Plugin Reference](Plugin-Reference).

Typically imported alongside `embrtypes`. Only `i8..f64, ptr, str, nil (as
return type, meaning void)`, and structs built from those, are usable in a
call — other `TypeDesc` kinds raise a clear error.

| Function | Notes |
|---|---|
| `ffi_open(path) -> ptr<ffi.lib>` | `dlopen`; raises with the platform's own dlerror text |
| `ffi_close(lib)` | real synchronous close (not GC-deferred); raises if already closed |
| `ffi_sym(lib, name) -> ptr<ffi.sym>` | holds only a **weak** ref to the lib handle, so it raises cleanly (not UB) if the library was closed first |
| `ffi_call(sym, ret: desc\|nil, arg_types: arr of desc, args: arr) -> any` | one-shot: rebuilds the cif every call — fine for one-offs, wasteful in a loop |
| `ffi_prepare(sym, ret, arg_types) -> ptr<ffi.prepared>` | resolves + `ffi_prep_cif` **once**, cached |
| `ffi_invoke(prepared, args) -> any` | fast path for a prepared call |
| `ffi_callback(fn: fn, ret, arg_types) -> ptr<ffi.callback>` | synthesizes a real executable C function pointer that calls back into `fn`; **not** refcounted — lives until `ffi_callback_free` |
| `ffi_callback_free(cb)` | raises if already freed |
| `ptr_null() -> ptr` | canonical null pointer (no pointer literal syntax in embr) |
| `ptr_offset(p, n?) -> ptr` | pointer displaced by `n` bytes |
| `ptr_read(p, desc) -> any` / `ptr_write(p, desc, val)` | raise on a null pointer; struct descriptors expect/produce a field-name-keyed map |
| `ffi_call_var(sym, ret, arg_types, args, nfixed) -> any` | variadic version — uses `ffi_prep_cif_var` (required for ABI correctness, e.g. x86-64 SysV's `%al` vector-register count) |
| `ffi_prepare_var(sym, ret, arg_types, nfixed) -> ptr<ffi.prepared>` | cached variadic prepare; **valid only for calls with exactly this total argument count** — libffi bakes the total count into the cif |

Marshaling notes: strings marshal to a `malloc`'d null-terminated buffer,
freed after the call; integer returns/args use exact `int64` (not a
double round-trip) to preserve full 64-bit precision, reading the
register-width return slot before narrowing (to avoid garbage on
big-endian or partially-initialized little-endian reads); the struct-by-
value `ffi_type` cache is **`thread_local`**, not a shared static, to avoid
a cross-thread data race in the same loaded `.so` (documented alongside
`embrmath`'s identical `thread_local` PRNG fix, see below).

`ffi.cpp` itself has **no C struct/typedef parser** — that is entirely the
job of the separate script module `modules/ffi.embr` (§11).
