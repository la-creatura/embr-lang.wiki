# `random` — secure randomness, seedable shuffle/choice

> native plugin; `import "random"`. Part of the [Plugin Reference](Plugin-Reference).

Complements `embrmath`'s `math_seed`/`math_random`/`math_randint` (left as they
are). **State is not shared** with embrmath (no cross-plugin runtime dependency):
`rand_seed` seeds only the generator behind `rand_shuffle`/`rand_choice`/
`rand_sample`; seed both for one reproducible stream. Both generators are
`thread_local`.

| Function | Notes |
|---|---|
| `rand_bytes(n: int) -> str` | `n` raw bytes from the OS CSPRNG (`getrandom`, `/dev/urandom` fallback); max 1 MiB; raises if no secure source. Never uses the seeded generator |
| `rand_token(nbytes?: int) -> str` | lowercase hex of `nbytes` secure bytes (default 16 → 32 chars; max 65536) |
| `rand_uuid4() -> str` | RFC 4122 v4 from the OS CSPRNG |
| `rand_seed(n: int) -> 0` | seeds the shuffle/choice/sample generator |
| `rand_shuffle(arr) -> arr` | new array (Fisher-Yates); input untouched |
| `rand_choice(arr) -> any` | raises on an empty array |
| `rand_sample(arr, k: int) -> arr` | `k` distinct positions; raises if `k > len(arr)` |
