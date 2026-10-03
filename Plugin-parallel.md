# `parallel` — isolated-Interpreter-per-thread concurrency ("Model 1")

> native plugin; `import "parallel"`. Part of the [Plugin Reference](Plugin-Reference).

Fully isolated `Interpreter`s (one per worker thread), connected only
through explicit, internally-synchronized primitives: channels for message
passing, plus an opt-in `shared_table` for genuinely shared mutable state.
**Nothing here makes an existing Interpreter/Runner safe to call
concurrently** — every worker gets its own private `Interpreter`, the same
way a plain `embr` process would.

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

| Function | Notes |
|---|---|
| `channel(capacity?: num) -> ptr` | `0`/omitted = unbounded; otherwise `channel_send` blocks once that many items are queued |
| `channel_send(ch, value)` | raises if `value` isn't cross-thread-safe (see below) |
| `channel_recv(ch) -> any` | blocks; raises `"channel closed"` once closed **and** drained |
| `channel_try_recv(ch) -> [found: num, value: any]` | non-blocking |
| `channel_close(ch)` | wakes any blocked `recv`/`send` |
| `channel_len(ch) -> num` / `channel_closed(ch) -> num` | |
| `worker_spawn(module_path, fn_name, in_channel, out_channel, extra_args?: arr) -> ptr` | starts a thread with its own private `Interpreter`; loads `module_path` exactly like `import` (resolved relative to the *spawning* script's directory); loops `recv → fn_name(task, ...extra_args) → send(wrapped result)` until `in_channel` closes |
| `worker_join(w)` | blocks until the thread has exited; safe to call more than once |
| `shared_table() -> ptr` | like `table()` but internally locked (`std::recursive_mutex`) — the one container type this plugin considers safe to alias across workers on purpose |
| `shared_table_set/get/has/delete/len/clear/keys/values/items` | same semantics as `table`'s equivalents, lock-guarded |
| `shared_table_update(t, key, default, fn) -> any` | **atomic** read-modify-write: `cur = t[key]` if present else `default`; stores and returns `fn(cur)`, whole operation under one lock acquisition — the safe way to build a counter/accumulator (a `get`+`set` pair from script would race) |

**What's safe to cross a channel or populate a `shared_table`**: plain
data (numbers/strings/arrays/maps, recursively) or another `shared_table`
handle. **Not** a plain `table()` handle, an FFI handle, or a closure —
none of those are internally synchronized (a closure's captured frame can
be written in place by the VM backend, §8.2) — `channel_send`/
`shared_table_set` raise a clear error instead of silently letting an
unsafe value cross.
