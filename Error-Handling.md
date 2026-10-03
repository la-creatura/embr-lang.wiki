# 6. Error Handling

`EmbrError : std::runtime_error` carries:

- `message` — the raw string passed to `raiseError()` (or to the `error()`
  native) — what a script sees via `catch`, not the terminal-formatted
  `what()`.
- `context` — `raiseError()`'s first argument: a free-form, taxonomy-free
  tag (`"assert"`, `"error"`, `"runtime"`, `"value"`, `"parser"`, `"vm"`, or
  a plugin's own tag like `"[ffi:ffi_call]"`/`"math_clamp"`) — reused as-is
  for the `catch`-bound map's `kind` field rather than inventing a separate
  taxonomy.
- `hasLocation` / `range` — whether a source location is known.

`raiseError(context, msg[, range, srcMap])` formats a colorized,
caret-underlined terminal message and throws; the shorter 2-arg overload
(no range) is what most plugin bindings use.

### `try` / `catch`

```
try
    error("boom")
catch e
    print(e["message"])
end
```
`e` is bound, for the duration of the `catch` block only, to
`errorToMap(const EmbrError&)` — a map with exactly four keys:

```
{
  "message": <raw string>,
  "kind":    <the raiseError() context tag>,
  "line":    <source line, or 0.0 if unknown>,
  "trace":   <array of {"fn", "file", "line"}, innermost call first; [] for an error raised at top level>
}
```

**Call-stack trace.** As an error unwinds out of script functions it collects one frame per function:
the function's name (`"<lambda>"` for an anonymous one) and where it was *called from* — the file and
line of the call expression in the caller (a multi-line call reports the line it starts on). A frame
entered because *native* code called back into script (a `for_each_do` / `sort_cmp` callback, ...) has
`"line": 0` and is printed as "called from native code". Natives themselves and top-level code are not
frames, and a `try`/`catch` inside the stack cuts the trace off at the handler: the map a `catch`
receives holds only the frames between the raise and that handler. An uncaught error prints the
trace after the usual message and source snippet:

```
stack trace (most recent call first):
  in parse_age() called at line 10 of app.embr
  in load_user() called at line 12 of app.embr
  in <lambda>() called from native code
```

Both backends produce the same frames (tree-walker: `Runner::doInvoke`; VM: `VmRunner::handleTry`,
which records the frames it is about to unwind; covered by tests in `core_test.cpp`). One known
difference in the *snippet* above the trace: the VM's instructions carry only a line, so its error
message has no column-accurate caret (Trello: VM column info).

(`0.0` for "unknown" follows `SourceRange`'s own "0 means invalid"
convention — embr has no core `nil` to use for this without the
`embrtypes` plugin, per §4's design constraint.)

This replaced an earlier design where `e` was just the raw message string;
the map lets a script distinguish an assertion failure from a type error
from its own `error()` call without pattern-matching text, at the cost that
`print(e)` now prints a map, not a message (`e["message"]` recovers the old
behavior).

### No implicit per-statement recovery

Both backends propagate an uncaught `EmbrError` all the way out of the
current `run()`/`dispatch()` call — there is **no** implicit "catch, print,
and keep going to the next top-level statement" behavior on either backend.
This was a deliberate, relatively recent change on the tree-walker side
(quoted from `tree_walker.h`'s own header comment on `Runner::run()`):

> "there is no implicit per-statement recovery here (previously this
> caught+printed each statement's error and moved on to the next one, which
> let a script silently keep running past a bug it never actually handled,
> and disagreed with the VM backend, which has never had this leniency)."

A script that wants to survive an expected failure must say so explicitly
with `try ... catch ... end`, identically on both backends. A single
top-level `catch (const EmbrError&) { std::cerr << e.what(); }` still wraps
the *entire* `runSource()` call on both backends, purely so the process
doesn't crash on an uncaught error — this is not per-statement recovery.

`return`/`break`/`continue` are implemented as plain C++ control structs
(not `EmbrError`), so they pass through an enclosing `try`/`catch`
untouched — a `return` inside a `try` block is not swallowed by its
`catch`.
