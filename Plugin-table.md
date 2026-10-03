# `table` — Lua-style tables with non-string keys

> native plugin; `import "table"`. Part of the [Plugin Reference](Plugin-Reference).

`plugins/table/table.h` factors out key representation/hashing so
`plugins/parallel`'s `shared_table` can reuse identical key semantics
(§9's compile-time-shared-header pattern) — `table.cpp`'s own `Table` is
**not** synchronized (single-thread/Interpreter use only); `parallel`'s
`SharedTable` adds its own lock on top of the same key logic.

| Function | Notes |
|---|---|
| `table() -> ptr` | new empty table handle |
| `table_set(t, key, value)` | |
| `table_get(t, key) -> any` | raises `"key not found: <repr>"` if absent |
| `table_has(t, key) -> num` | 1/0 |
| `table_delete(t, key) -> num` | 1 if removed, 0 if absent (no-op) |
| `table_len(t) -> num` | |
| `table_clear(t)` | |
| `table_keys(t) -> arr` / `table_values(t) -> arr` | unspecified bucket order |
| `table_items(t) -> arr of [key, value]` | the documented iteration idiom: `for pair in table_items(t) ... pair[0]/pair[1] ... end` |

**Key semantics** (deliberately stricter than core `Value::operator==`'s
loose cross-type fallback):
- **Numeric** keys normalize int/float to the same bucket when
  mathematically equal (`table_set(t, 5, ...)` and `table_get(t, 5.0)` hit
  the same slot). NaN is rejected — raises "table index is NaN" (matching
  Lua's own error).
- **String** keys compare by content only, and are **never** equal to a
  numeric key even if they stringify the same — `"5"` and `5` are distinct
  slots.
- **Pointer/callable** keys compare by raw identity (address) — two
  structurally identical tables or two functions with identical bodies are
  distinct keys unless literally the same object.
- **Array/map keys are unsupported** (raises) — embr's arrays/maps are
  plain value types with no identity of their own, so there is no sound,
  non-surprising "same key" notion without a recursive structural hash
  that would reopen the same cross-type-coercion problems core
  `Value::operator==` already has.
- The **original** Value (not the normalized key) is stored, so
  `table_keys`/`table_items` return exactly what the caller passed (e.g.
  the int `5`, not a coerced double).
