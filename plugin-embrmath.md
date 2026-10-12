# `embrmath` - math wrappers, min/max/clamp, seedable PRNG

> native plugin; `import "embrmath"`. Part of the [plugin reference](plugin-reference).

globals: `PI` = 3.14159265358979323846, `E` = 2.71828182845904523536.

| function | notes |
|---|---|
| `math_sqrt/pow/sin/cos/tan/asin/acos/atan/log/log2/log10/exp` | direct `<cmath>` wrappers, a float result |
| `math_atan2(y, x)` | argument order is the same as `std::atan2` |
| `math_abs(x)`, `math_floor(x)`, `math_ceil(x)`, `math_round(x)` | overload groups, see below. an int gives an int. `math_abs` of the smallest int raises, it has no int absolute value |
| `math_min(a, b)` / `math_max(a, b)` | overload groups. give back one of the arguments as it was |
| `math_clamp(x, lo, hi)` | overload group. raises if `lo > hi` |
| `math_seed(n)` | reseeds the PRNG for the **calling thread only** |
| `math_random() -> num` | uniform float in `[0, 1)` |
| `math_randint(lo, hi) -> num` | uniform int, **inclusive** both ends; raises if `lo > hi` |

**overload groups.** `abs`, `floor`, `ceil`, `round`, `min`, `max` and `clamp` are groups (see the [type system](type-system), overload groups): `__1` takes ints and gives an int, `__2` takes floats, and `min`, `max` and `clamp` have a `__3` for a mix of ints and floats. a call with known argument types goes straight to its member, so the checker knows `math_abs(n)` of an int is an int and `n = math_abs(n - 1)` keeps `n` an int. an argument that may be either (a `num` like `n - 1`, or an `any`) is picked when the script runs. a member can be called by its own name, `math_abs__2(-1.5)`.

```embr-run
import "embrlib"
import "embrmath"
print(math_abs(-3), type(math_abs(-3)), math_abs(-3.5), math_min(2, 2.5))
```
```output
3 int 3.5 2
```

**thread safety**: the PRNG (`std::mt19937_64`) is `thread_local`, not a plain shared `static`. a shared static would be an unsynchronized data race between threads/Interpreters that share the same loaded `.so`. so `math_seed()` only reseeds the calling thread's own stream, which suits embr's "one isolated Interpreter per thread" model (`parallel`/`async`): each worker seeds its own stream instead of racing over one shared seed.
