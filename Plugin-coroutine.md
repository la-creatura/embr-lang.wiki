# `coroutine` — cooperative coroutines (VM backend only)

> native plugin; `import "coroutine"`. Part of the [Plugin Reference](Plugin-Reference).

Lua-style coroutines built on the VM's own suspend/resume. A **different concurrency model** from `async`/
`parallel`: single-threaded and cooperative, sharing the *same* `Interpreter` (globals, closures, plugin
handles) as its creator; only one of {main script, resumed coroutine} ever runs at a time, and control
moves only via `coroutine_resume`/`coroutine_yield`. **VM-only:** the body must be a script function the VM
compiled, i.e. the script runs under `--vm`. The plugin still imports under the tree-walker, but every
`coroutine_*` call raises a clear error.

```embr-run-vm
import "coroutine"
fn counter(start)
    local n = start
    while 1
        local step = coroutine_yield(n)   # returns what the next resume passed
        n = n + step
    end
end
local co = coroutine_create(counter)
print(coroutine_resume(co, 10))   # 10
print(coroutine_resume(co, 1))    # 11
print(coroutine_status(co))       # suspended
```
```output
10
11
suspended
```

| Function | Notes |
|---|---|
| `coroutine_create(fn) -> ptr` | does not start `fn`; raises unless `fn` is VM-compiled |
| `coroutine_resume(co, value?) -> any` | first call: `value` becomes the body's single argument; later calls: `value` is what the pending `coroutine_yield` returns. Returns the next yielded value, or the body's return value when it finishes. Raises if `co` is dead or already running (resuming from inside itself) |
| `coroutine_yield(value?) -> any` | suspends the innermost running coroutine; raises outside any coroutine |
| `coroutine_status(co) -> str` | `"suspended"`, `"running"` or `"dead"` |
