# `ffi.embr` - higher-level FFI declaration wrapper

> script module; `import "ffi.embr"`. Part of the [script modules](script-modules).

**capabilities.** needs `native` (it calls foreign code through the `ffi` plugin). declared in its `__module__`, see [module system](module-system).

built on `ffi` + `embrtypes` + `embrmeta`. it gives you:

- `ffi_cdef(lib, decl: str) -> 0`: parses a single C function declaration with regexes (like `"size_t strlen(const char *s);"`), resolves each type through a base-type table plus `embrtypes` descriptors, calls `ffi_prepare`/`ffi_prepare_var` as needed, and installs a real global callable under the declaration's own function name through `embrmeta`'s `meta_set()`.
- `ffi_cdef_at(address: ptr, decl: str) -> 0`: the same for a function that is not in a library you opened, an address from `glXGetProcAddress` or `rlGetProcAddress` (it uses `ffi_fn`). the name in `decl` is what the global is called. nothing checks the address.
- `ffi_typedef(name: str, desc: any) -> 0`: registers a name (usually a `struct_type()` result) that later `ffi_cdef` declarations can use.

- `ffi_typedef_fn(name: str, ret: str, params: arr of str) -> 0`: registers a C function pointer type (`typedef ret (*name)(params)`, the types as C text). in a declaration it is a plain `ptr`. `ffi_bind` does this for every function pointer typedef of a header.
- `ffi_callback_for(name: str, f: fn) -> ptr<ffi.callback>`: a callback typed by that function pointer type, so you do not repeat its result and argument types (`ffi_callback(f, ret, args)` still works). the result of a callback may be a struct by value. free it with `ffi_callback_free`.
- `ffi_ctype(text: str) -> desc`: the descriptor for a C type written as text (`"unsigned int"`, `"const char *"`, `"Vector2"`), looked up the way `ffi_cdef` looks up a parameter.
- `ffi_bind(lib, header: map, options?: map) -> map`: binds a header that [`cheader.embr`](module-cheader-embr) has read. it registers the header's structs, typedefs and enums with `ffi_typedef`, then installs every function the library exports with `ffi_cdef`. what comes back says what happened: `bound` (how many functions), `missing` (declared in the header but not exported by the library) and `failed` (`{name: reason}` for a declaration or type it could not bind). options: `only` is an array of function names to bind (a library with 600 functions takes a while), `aliases: 1` also installs the header's function aliases.

```
import "ffi.embr"
import "cheader.embr"
h = cheader_load("raylib.h")
lib = ffi_open("libraylib.so")
r = ffi_bind(lib, h, {only: ["InitWindow", "WindowShouldClose", "CloseWindow"]})
InitWindow(800, 450, "hello")
```

**this is not a real C parser.** there is no `struct{...}` or `typedef` syntax at all. structs have to be registered first with `ffi_typedef` + `struct_type()` (or read from a header and registered by `ffi_bind`), and struct arguments are passed as maps keyed by field name, not as positional arrays. a variadic declaration builds a fresh `ffi_call_var` on every call (it can't be cached like a fixed-arity one), and picks each vararg's type from the value passed (string → `type_str`, pointer → `type_ptr`, int → `type_i32`, anything else → `type_f64`), with no way to override it per call.

its own helper functions are deliberately **not** declared `local`. they use a `__` prefix as a naming convention for "internal" instead (see [scoping and closures](scoping-and-closures) for how module-level names and closures work).
