# `gc` — opt-in cycle collector

> native plugin; `import "gc"`. Part of the [Plugin Reference](Plugin-Reference).

Closures hold refcounted scope layers, which cannot free a reference cycle (e.g. a named closure stored
into a variable in its own captured scope). `import "gc"` adds an on-demand mark-and-sweep: mark every
scope reachable from an active call stack (both backends; the VM's un-captured frame locals are roots
too), then clear the contents of every live-but-unreached scope so the cycle's refcounts can reach 0.
Nothing runs automatically during execution; at interpreter teardown all scopes are cleared, so exit is leak-free (LeakSanitizer-clean).

| Function | Notes |
|---|---|
| `gc_collect() -> num` | how many scopes were cleared |
| `gc_scope_count() -> num` | scope layers alive right now (diagnostic / testing hook) |

**Known limitation:** a value reachable only through a plugin's opaque userdata (`TypedPtr::owner`, e.g.
a `shared_table` or a queued async callback) is invisible to the walk, so a closure kept alive only that
way is never swept (Trello: "gc: cycles through plugin userdata").
