# `parallel` - isolated-interpreter-per-thread concurrency

> native plugin; `import "parallel"`. Part of the [plugin reference](plugin-reference).

**capabilities.** needs `threads`.

fully isolated `Interpreter`s (one per worker thread) that only talk through explicit, internally-synchronized primitives: channels for passing messages, plus an opt-in `shared_table` for when you really want shared mutable state. **nothing here makes an existing Interpreter/VmRunner safe to call from several threads.** every worker gets its own private `Interpreter`, like a separate `embr` process would.

```
import "parallel"
in_ch  = channel()
out_ch = channel()
w = worker_spawn("worker.embr", "process", in_ch, out_ch)
channel_send(in_ch, 21)
channel_close(in_ch)
r = channel_recv(out_ch)      # {"ok": 1, "value": 42} or {"ok":0,"error":{...}}
worker_join(w)
```

| function | notes |
|---|---|
| `channel(capacity?: num) -> ptr` | `0`/omitted = unbounded; otherwise `channel_send` blocks once that many items are queued |
| `channel_send(ch, value)` | raises if `value` isn't cross-thread-safe (see below) |
| `channel_recv(ch) -> any` | blocks; raises `"channel closed"` once closed **and** drained |
| `channel_try_recv(ch) -> [found: num, value: any]` | non-blocking |
| `channel_try_send(ch, value) -> 1 or 0` | non-blocking. gives 0 (and sends nothing) when a channel made with a capacity is full right now. `channel()` has no limit; `channel(n)` holds n values and `channel_send` waits for room, so use a capacity when a fast producer feeds a slow worker |
| `channel_close(ch)` | wakes any blocked `recv`/`send` |
| `channel_len(ch) -> num` / `channel_closed(ch) -> num` | |
| `worker_spawn(module_path, fn_name, in_channel, out_channel, extra_args?: arr) -> ptr` | starts a thread with its own private `Interpreter`; loads `module_path` exactly like `import` (resolved relative to the *spawning* script's directory); loops `recv → fn_name(task, ...extra_args) → send(wrapped result)` until `in_channel` closes |
| `worker_join(w)` | blocks until the thread has exited; safe to call more than once |
| `shared_table() -> ptr` | like `table()` but locked (`std::recursive_mutex`): the one container this plugin treats as safe to share across workers on purpose |
| `shared_table_set/get/has/delete/len/clear/keys/values/items` | same semantics as `table`'s equivalents, lock-guarded |
| `shared_table_update(t, key, default, fn) -> any` | **atomic** read-modify-write: `cur = t[key]` if present else `default`, then stores and returns `fn(cur)`, all under one lock. the safe way to build a counter or accumulator (a `get` + `set` pair from script would race) |

**what can cross a channel or go into a `shared_table`**: plain data (numbers/strings/arrays/maps, recursively) or another `shared_table` handle. **not** a plain `table()` handle, an FFI handle or a closure, because none of those are locked (the VM can write a closure's captured frame in place, see [execution backends](execution-backends)). `channel_send` and `shared_table_set` raise a clear error instead of letting an unsafe value through.
