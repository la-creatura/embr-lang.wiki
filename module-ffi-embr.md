# `ffi.embr` - higher-level FFI declaration wrapper

> script module; `import "ffi.embr"`. Part of the [script modules](script-modules).

built on `ffi` + `embrtypes` + `embrmeta`. it gives you:

- `ffi_cdef(lib, decl: str) -> 0`: parses a single C function declaration with regexes (like `"size_t strlen(const char *s);"`), resolves each type through a base-type table plus `embrtypes` descriptors, calls `ffi_prepare`/`ffi_prepare_var` as needed, and installs a real global callable under the declaration's own function name through `embrmeta`'s `meta_set()`.
- `ffi_typedef(name: str, desc: any) -> 0`: registers a name (usually a `struct_type()` result) that later `ffi_cdef` declarations can use.

**this is not a real C parser.** there is no `struct{...}` or `typedef` syntax at all. structs have to be registered first with `ffi_typedef` + `struct_type()`, and struct arguments are passed as maps keyed by field name, not as positional arrays. a variadic declaration builds a fresh `ffi_call_var` on every call (it can't be cached like a fixed-arity one), and picks each vararg's type from the value passed (string → `type_str`, pointer → `type_ptr`, int → `type_i32`, anything else → `type_f64`), with no way to override it per call.

its own helper functions are deliberately **not** declared `local`. they use a `__` prefix as a naming convention for "internal" instead (see [scoping and closures](scoping-and-closures) for how module-level names and closures work).
