# `random` — secure randomness, seedable shuffle/choice

> native plugin; `import "random"`. Part of the [plugin reference](plugin-reference).

goes alongside `embrmath`'s `math_seed`/`math_random`/`math_randint` (which are unchanged). **the state is not shared** with embrmath (plugins don't depend on each other at runtime): `rand_seed` only seeds the generator behind `rand_shuffle`/`rand_choice`/`rand_sample`, so seed both if you want one reproducible stream. both generators are `thread_local`.

| function | notes |
|---|---|
| `rand_bytes(n: int) -> str` | `n` raw bytes from the OS CSPRNG (`getrandom`, `/dev/urandom` fallback); max 1 MiB; raises if no secure source. Never uses the seeded generator |
| `rand_token(nbytes?: int) -> str` | lowercase hex of `nbytes` secure bytes (default 16 → 32 chars; max 65536) |
| `rand_uuid4() -> str` | RFC 4122 v4 from the OS CSPRNG |
| `rand_seed(n: int) -> 0` | seeds the shuffle/choice/sample generator |
| `rand_shuffle(arr) -> arr` | new array (Fisher-Yates); input untouched |
| `rand_choice(arr) -> any` | raises on an empty array |
| `rand_sample(arr, k: int) -> arr` | `k` distinct positions; raises if `k > len(arr)` |
