# `async` — future/promise layer over a shared thread pool

> native plugin; `import "async"`. Part of the [Plugin Reference](Plugin-Reference).

Built on the same isolation model as `parallel`, but for the "fire off
independent work, get a handle back immediately, collect the result later"
pattern without managing threads/channels by hand. `async_spawn` does
**not** start a new thread per call — it submits to a small, lazily-started
**shared pool** (sized by `hardware_concurrency()`, or `async_pool_size(n)`
called beforehand). Each pool thread keeps its own cache of `WorkerModule`s
(a private `Interpreter` + resolved `fn_name -> Value` lookups), keyed by
**(scriptDir, module_path)** — `scriptDir` is captured per task, from
whichever script's `async_spawn` call submitted it, not fixed once at
pool-start — so two different task modules (or the same relative path
meant for two different script directories) never share one `Interpreter`'s
global scope, while repeated calls to the same module from the same
directory still reuse the cached `Interpreter`/resolved function.

```
import "async"
p1 = async_spawn("worker.embr", "fetch_thing", url1)
p2 = async_spawn("worker.embr", "fetch_thing", url2)
r1 = async_await(p1)   # {"ok":1,"value":...} or {"ok":0,"error":{...}}
r2 = async_await(p2)

results = async_all([p1, p2, p3])   # array of results, same order
```

| Function | Notes |
|---|---|
| `async_pool_size(n)` | must be called **before** the pool has started (i.e. before the first `async_spawn`); raises otherwise |
| `async_spawn(module_path, fn_name, arg) -> ptr` | returns a promise handle immediately, does not block; `arg` must be cross-thread-safe (same rule as `parallel`) |
| `async_await(p) -> {"ok":..., "value"/"error":...}` | blocks until resolved; safe to call more than once |
| `async_try_await(p) -> {"ready":0}` or `{"ready":1, "ok":..., ...}` | non-blocking poll |
| `async_all(promises: arr) -> arr` | waits for all, results in input order; does **not** short-circuit on the first failure (every task was already dispatched independently and can't be cancelled — Promise.allSettled semantics, not fail-fast) |

`isCrossThreadSafe` is duplicated from `parallel.cpp` (same convention,
recognizing plain data plus `parallel.shared_table` handles) rather than
shared at compile time — see §9.

---
