# `async` - future/promise layer over a shared thread pool

> native plugin; `import "async"`. Part of the [plugin reference](plugin-reference).

**capabilities.** needs `threads`.

built on the same isolation model as `parallel`, for the "start some independent work, get a handle back right away, collect the result later" pattern, without managing threads or channels yourself. `async_spawn` does **not** start a thread per call. it submits to a small **shared pool** that starts on first use (sized by `hardware_concurrency()`, or `async_pool_size(n)` called beforehand). each pool thread keeps its own cache of `WorkerModule`s (a private `Interpreter` plus resolved `fn_name -> Value` lookups), keyed by **(scriptDir, module_path)**. `scriptDir` is taken per task, from the script whose `async_spawn` call submitted it, not fixed when the pool starts. so two different task modules (or the same relative path meant for two different script directories) never share one `Interpreter`'s globals, while repeated calls to the same module from the same directory reuse the cached `Interpreter` and resolved function.

```
import "async"
p1 = async_spawn("worker.embr", "fetch_thing", url1)
p2 = async_spawn("worker.embr", "fetch_thing", url2)
r1 = async_await(p1)   # {"ok":1,"value":...} or {"ok":0,"error":{...}}
r2 = async_await(p2)

results = async_all([p1, p2, p3])   # array of results, same order
```

| function | notes |
|---|---|
| `async_queue_limit(n?) -> int` | how many tasks may wait for a free pool thread, default 10000, 0 for no limit. `async_spawn` waits when the queue is full, so a loop that spawns faster than the workers finish slows down instead of using more and more memory. on a pool thread (a task that spawns tasks) it raises instead of waiting, so the pool cannot jam itself. with `n` it sets the limit; it always returns the limit |
| `async_pool_size(n)` | must be called **before** the pool has started (i.e. before the first `async_spawn`); raises otherwise |
| `async_spawn(module_path, fn_name, arg) -> ptr` | returns a promise handle immediately, does not block; `arg` must be cross-thread-safe (same rule as `parallel`) |
| `async_await(p) -> {"ok":..., "value"/"error":...}` | blocks until resolved; safe to call more than once |
| `async_try_await(p) -> {"ready":0}` or `{"ready":1, "ok":..., ...}` | non-blocking poll |
| `async_all(promises: arr) -> arr` | waits for all, results in input order. does **not** stop at the first failure (every task is already running and can't be cancelled), so it behaves like `Promise.allSettled`, not fail-fast |

`isCrossThreadSafe` is copied from `parallel.cpp` (same convention, it accepts plain data plus `parallel.shared_table` handles) instead of being shared at compile time, see the [plugin binding api](plugin-binding-api).
