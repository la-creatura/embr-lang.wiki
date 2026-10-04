# `embrmath` - math wrappers, min/max/clamp, seedable PRNG

> native plugin; `import "embrmath"`. Part of the [plugin reference](plugin-reference).

globals: `PI` = 3.14159265358979323846, `E` = 2.71828182845904523536.

| function | notes |
|---|---|
| `math_sqrt/pow/abs/floor/ceil/round/sin/cos/tan/asin/acos/atan/log/log2/log10/exp` | direct `<cmath>` wrappers |
| `math_atan2(y, x)` | argument order is the same as `std::atan2` |
| `math_min(a, b)` / `math_max(a, b)` | |
| `math_clamp(x, lo, hi)` | raises if `lo > hi` |
| `math_seed(n)` | reseeds the PRNG for the **calling thread only** |
| `math_random() -> num` | uniform float in `[0, 1)` |
| `math_randint(lo, hi) -> num` | uniform int, **inclusive** both ends; raises if `lo > hi` |

**thread safety**: the PRNG (`std::mt19937_64`) is `thread_local`, not a plain shared `static`. a shared static would be an unsynchronized data race between threads/Interpreters that share the same loaded `.so`. so `math_seed()` only reseeds the calling thread's own stream, which suits embr's "one isolated Interpreter per thread" model (`parallel`/`async`): each worker seeds its own stream instead of racing over one shared seed.
