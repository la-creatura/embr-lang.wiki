# `parallel.embr` - `worker_map`, the higher-level scatter/gather pattern

> script module; `import "parallel.embr"`. Part of the [script modules](script-modules).

**capabilities.** needs `threads` (it starts workers through the `parallel` plugin). declared in its `__module__`, see [module system](module-system).

built on `plugins/parallel`'s raw channel and worker primitives (never on `async`, which is a separate model you can use on its own, see the [plugin reference](plugin-reference)).

```
import "parallel.embr"
results = worker_map("worker.embr", "process", [1,2,3,4], 4)
```

`worker_map(module_path, fn_name, inputs, n_workers)` splits `inputs` into **contiguous** chunks, one per worker (`n_workers` is lowered to `len(inputs)` if it's bigger), starts one worker per chunk with its *own* channel pair, feeds it, and collects the results. each worker's channel is strictly first-in-first-out and holds a contiguous slice, so the overall order of the results comes back for free, with no index bookkeeping. a task that raises calls `error(...)` to abort the whole `worker_map` call (it reaches the caller as a catchable error, results are never dropped or returned half done).
