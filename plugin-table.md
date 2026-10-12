# `table` - lua-style tables with non-string keys

> native plugin; `import "table"`. Part of the [plugin reference](plugin-reference).

`plugins/table/table.h` holds the key representation and hashing, so `plugins/parallel`'s `shared_table` can use the same key rules (the shared-header pattern from the [plugin binding api](plugin-binding-api)). `table.cpp`'s own `Table` is **not** synchronized (use it from one thread/Interpreter), and `parallel`'s `SharedTable` adds its own lock on top of the same key logic.

| function | notes |
|---|---|
| `table() -> ptr` | new empty table handle |
| `table_set(t, key, value)` | |
| `table_get(t, key) -> any` | raises `"key not found: <repr>"` if absent. `t[key]` does the same, `t[key] = x` is `table_set`, and `for pair in t` loops over the `[key, value]` pairs (the `__table_handle_index`, `_setindex` and `_iter` dunders) |
| `table_has(t, key) -> num` | 1/0 |
| `table_delete(t, key) -> num` | 1 if removed, 0 if absent (no-op) |
| `table_len(t) -> num` | |
| `table_clear(t)` | |
| `table_keys(t) -> arr` / `table_values(t) -> arr` | unspecified bucket order |
| `table_items(t) -> arr of [key, value]` | the documented iteration idiom: `for pair in table_items(t) ... pair[0]/pair[1] ... end` |

**key rules** (deliberately stricter than core `Value::operator==`, which is loose across types):
- **numeric** keys: int and float land in the same bucket when they're mathematically equal (`table_set(t, 5, ...)` and `table_get(t, 5.0)` hit the same slot). NaN is rejected, it raises "table index is NaN" (like lua).
- **string** keys compare by content only, and are **never** equal to a numeric key even if they print the same: `"5"` and `5` are different slots.
- **pointer/callable** keys compare by raw identity (address), so two tables or two functions with identical contents are different keys unless they're literally the same object.
- **array/map keys are not supported** (raises). arrays and maps are plain values with no identity, so there is no sound "same key" without a recursive structural hash, which would bring back the same cross-type problems core `Value::operator==` has.
- the **original** Value (not the normalized key) is stored, so `table_keys`/`table_items` return exactly what the caller passed (the int `5`, not a coerced double).
