# `ffi.embr` — higher-level FFI declaration wrapper

> script module; `import "ffi.embr"`. Part of the [Script Modules](Script-Modules).

Built on `ffi` + `embrtypes` + `embrmeta`. Provides:

- `ffi_cdef(lib, decl: str) -> 0` — regex-parses a single C function
  declaration (e.g. `"size_t strlen(const char *s);"`), resolves each type
  through a base-type table plus `embrtypes` descriptors, calls
  `ffi_prepare`/`ffi_prepare_var` as appropriate, and installs a real
  global callable under the declaration's own function name via
  `embrmeta`'s `meta_set()`.
- `ffi_typedef(name: str, desc: any) -> 0` — registers a name (typically a
  `struct_type()` result) resolvable in later `ffi_cdef` declarations.

**Explicitly not a real C parser**: no `struct{...}`/`typedef` syntax
support at all — structs must be pre-registered via `ffi_typedef` +
`struct_type()`, and struct arguments are passed as field-name-keyed maps,
not positional arrays. A variadic declaration rebuilds `ffi_call_var` on
every actual call (can't be cached like a fixed-arity one), inferring each
vararg's type from the value passed (string → `type_str`, pointer →
`type_ptr`, int → `type_i32`, else → `type_f64`) with no per-call override.

Its own helper functions are deliberately **not** declared `local` and
instead use a `__`-prefix naming convention — a direct, applied instance of
the module-top-level closure-capture limitation documented in §5.
