# `parallel.embr` — `worker_map`, the higher-level scatter/gather pattern

> script module; `import "parallel.embr"`. Part of the [Script Modules](Script-Modules).

Built on `plugins/parallel`'s raw channel/worker primitives (never on
`async` — a separate, independently-usable concurrency model, see §10).

```
import "parallel.embr"
results = worker_map("worker.embr", "process", [1,2,3,4], 4)
```

`worker_map(module_path, fn_name, inputs, n_workers)`: splits `inputs` into
**contiguous** per-worker chunks (`n_workers` clamped down to `len(inputs)`
if larger), spawns one worker per chunk each with its *own* dedicated
channel pair, feeds it, and collects results. Because each worker's own
channel is strictly FIFO and gets a contiguous slice, the overall result
order is reconstructed for free — no index-tagging bookkeeping needed. A
task that raises calls `error(...)` to abort the whole `worker_map` call
(propagates as a catchable error to the caller, does not silently drop or
partially return results).

---
