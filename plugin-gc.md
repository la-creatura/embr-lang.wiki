# `gc` - opt-in cycle collector

> native plugin; `import "gc"`. Part of the [plugin reference](plugin-reference).

closures hold refcounted variable cells, and reference counting can't free a cycle (a named closure stored in a variable that it captured itself, say). `import "gc"` adds a mark-and-sweep you run on demand. it marks every scope and variable cell reachable from an active call stack (the VM's frame locals count as roots too), then clears the contents of every live scope and cell it didn't reach, so the cycle's refcounts can drop to 0. nothing runs on its own while a script executes. at interpreter teardown all scopes and cells are cleared, so exit is leak-free (LeakSanitizer-clean).

| function | notes |
|---|---|
| `gc_collect() -> num` | how many scopes and cells were cleared |
| `gc_scope_count() -> num` | scopes and variable cells alive right now (diagnostic / testing hook) |

**known limitation:** a value that is only reachable through a plugin's opaque userdata (`TypedPtr::owner`, like a `shared_table` or a queued async callback) is invisible to the walk, so a closure kept alive only that way is never swept.
