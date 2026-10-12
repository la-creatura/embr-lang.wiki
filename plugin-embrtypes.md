# `embrtypes` - runtime type descriptors, bool/nil, and raw buffers

> native plugin; `import "embrtypes"`. Part of the [plugin reference](plugin-reference).

provides `TypeDesc` (a runtime counterpart to the compile-time `Param`/`TypeSet` system that `bindSig` uses), this plugin's `true`/`false`/`nil` values (see the [type system](type-system)), and a `Buffer` raw-byte type. `embrtypes.h` holds `TypeDesc` separately so `plugins/ffi` can `#include` it directly (see the [plugin binding api](plugin-binding-api)).

`TypeDesc::Kind`: `Any, Num, Float, Int, Str, Arr, Map, Fn, Ptr, Union, I8, I16, I32, I64, U8, U16, U32, U64, F32, F64, Struct, Void`. `Void` only exists so ffi's "no return value" case matches vacuously. there is no `type_void()` binding, scripts use `nil` there instead.

| function | notes |
|---|---|
| `true` / `false` / `nil` | plain global **values**, not calls |
| `make_true()` / `make_false()` | zero-arg natives, for `while_do`-style re-evaluated conditions |
| `is_nil(v) -> num` | |
| `type_any/num/float/int/str/fn/bool/nil/buffer() -> desc` | zero-arg constructors |
| `type_i8/i16/i32/i64/u8/u16/u32/u64/f32/f64() -> desc` | fixed-width numeric descriptors (shape-equivalent to Int/Float for `type_check`; width only matters for packing/FFI) |
| `struct_type(fields: arr of [name, type]) -> desc` | computes the layout a C compiler would (each field at its own alignment, a nested struct at its widest member's alignment). a field can be a number type, a `ptr` (pointer-sized, any pointer) or another struct; any other field makes the struct a shape for `type_check` only, not packable. raises on an empty field list or malformed field shape |
| `type_ptr(...tags) -> desc` | 0 tags = any pointer; 1 = exact match; 2+ = union |
| `type_arr(elem?: desc) -> desc` / `type_map(value?: desc) -> desc` | homogeneous container descriptors |
| `type_union(alts: arr of desc) -> desc` | raises if fewer than 2 alternatives |
| `type_check(desc, value) -> num` | 0/1 |
| `type_assert(desc, value, msg?) -> value` | raises (catchable) on mismatch; passes value through unchanged on match |
| `type_name(desc) -> str` | human-readable (`describe()`) |
| `type_of(value) -> desc` | best-effort shallow inference |
| `buffer(size) -> buf` | zeroed; raises on negative size |
| `buffer_from_str(s) -> buf` / `buffer_to_str(buf) -> str` | |
| `buffer_len(buf) -> num` | |
| `buffer_get(buf, i) -> num` / `buffer_set(buf, i, v)` | single byte 0–255 (`v mod 256` on write); raises out of range |
| `buffer_fill(buf, v) -> buf` | |
| `buffer_slice(buf, start, end?) -> buf` | new independent copy |
| `buffer_concat(a, b) -> buf` | |
| `buffer_pack(desc, values) -> buf` / `buffer_unpack(desc, buf) -> map\|num` | raises if `desc` isn't packable, or `buf` too small. an integer that doesn't fit its field (`300` for `u8`, `-1` for `u16`, `1.5` for `i32`) raises and names the field, it is never cut down to its low bytes |

**buffer pointers**: the `Value` that `makeBuffer()` returns points at the buffer's raw `data()` address, **not** at the owning `Buffer` struct, so it works directly as a memory address elsewhere (like an `ffi_call` `ptr` argument). the wrapper struct lives in `TypedPtr::owner` instead. getting this backwards silently gives garbage reads, not a crash. **never resize an existing `Buffer`'s bytes after construction**, that can reallocate and invalidate every `.ptr` already handed out for it.

**`requireDesc()`** returns a raw pointer, not a reference, on purpose: it avoids a GCC `-Wdangling-reference` false positive on the validate-and-return idiom (a known false positive for this validate-and-return pattern).
