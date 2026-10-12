# `vec` - growable arrays you change in place

> native plugin; `import "vec"`. Part of the [plugin reference](plugin-reference).

embr's own arrays are values: a copy is cheap (the data is shared until someone writes), but a write to an array that another variable or argument still holds copies the whole array, and a `push` that returns a new array does too unless it is the `a = push(a, x)` form. a `vec` is a handle (a `vec.handle` pointer), so copies of it share the same elements, and every call below except the bulk ones is O(1). `plugins/vec/vec.h` holds the data layout, so another plugin can read a vec with a plain `#include` (no runtime link).

| function | notes |
|---|---|
| `vec() -> ptr` | new empty vec |
| `vec_from(arr) -> ptr` | new vec holding a copy of the array's elements |
| `vec_len(v) -> int` | also `len(v)` |
| `vec_get(v, i) -> any` / `vec_set(v, i, x)` | raise `index N out of bounds (length L)` outside `0..len-1` |
| `vec_push(v, x)` / `vec_pop(v) -> any` | `vec_pop` returns the removed element and raises on an empty vec |
| `vec_insert(v, i, x)` / `vec_remove(v, i) -> any` | O(n). `i` may be `vec_len(v)` for insert |
| `vec_swap(v, i, j)` / `vec_reverse(v)` / `vec_clear(v)` | |
| `vec_each_do(v, fn)` | calls `fn(x, i)` for each element. stops and returns `fn`'s result as soon as it is truthy, else returns 0. it walks the vec where it is (no copy) and checks the length at every step, so `fn` may push (new elements get visited), set or remove |
| `vec_map_do(v, fn)` | replaces each element `x` with `fn(x, i)` in place, same live walk |
| `vec_extend(v, other)` | `other` is an array or a vec, and may be `v` itself |
| `vec_assign(v, other)` | replaces all elements. this is the in-place sort: `vec_assign(v, sort(v))` |
| `vec_to_array(v) -> arr` / `vec_slice(v, start, end?) -> arr` | copies. `vec_slice` clamps both ends |
| `vec_copy(v) -> ptr` | a separate vec with the same elements |
| `is_vec(x) -> num` | 1/0 |

```embr-run
import "vec"
import "embrlib"
v = vec()
vec_push(v, 10)
vec_push(v, 20)
w = v                 # same vec, not a copy
vec_set(w, 0, 11)
print(vec_to_array(v), len(v))
v = push(v, 30)       # embrlib's push changes a vec in place
print(vec_to_array(v))
```
```output
[11, 20] 2
[11, 20, 30]
```

**working with other plugins**
- `len(v)` and `has(v, i)` work (through the `__vec_handle_len` / `__vec_handle_has` dunders, see the [type system](type-system)).
- embrlib's `push(v, x)` and `pop(v)` change a vec in place and return it, so `v = push(v, x)` is O(1). `pop` returns the vec without its last element, like it does for arrays (use `vec_pop` to get the element).
- `rand_choice`, `json_stringify` and `csv_stringify` read a vec where it is (no copy). `json_stringify` and `csv_stringify` also accept one nested inside arrays, maps and rows. a vec that holds itself raises the usual "nested too deeply" error.
- every other function that takes an array (`sort`, `join`, `filter`, `sum`, ...) does **not** take a vec, because it would only get a copy. ask for one: `sort(vec_to_array(v))`.
- `async` and `parallel` refuse a vec: it isn't thread-safe, and only plain data and `shared_table` can cross threads.
- `gc_collect()` sees the elements of a vec, and a vec that holds itself is emptied at interpreter teardown, so neither cycles nor closures stored in a vec are a problem.

**good to know**
- `b = a` makes `b` the same vec. an array stored *in* a vec is a value as usual: `vec_get(v, 0)` gives you a copy.
- `v[i]`, `v[i] = x` and `for x in v` work (the `__vec_handle_index`, `_setindex` and `_iter` dunders, see [type system](type-system)), with the same bounds errors as `vec_get`/`vec_set`. `for x in v` loops over a copy of the elements. `vec_each_do` is the one that sees changes made while it runs.
- not synchronized, so use a vec from one thread.
- `vec_push`, `vec_insert` and `vec_extend` stop at the same 256M element limit as other natives that build arrays.
