# 6. error handling

`EmbrError : std::runtime_error` carries:

- `message`: the raw string passed to `raiseError()` (or to the `error()` native). this is what a script sees in `catch`, not the terminal-formatted `what()`.
- `context`: `raiseError()`'s first argument, a free-form tag (`"assert"`, `"error"`, `"runtime"`, `"value"`, `"parser"`, `"vm"`, or a plugin's own tag like `"[ffi:ffi_call]"` / `"math_clamp"`). it is reused as-is for the `kind` field of the map that `catch` gets, instead of inventing a second set of categories.
- `hasLocation` / `range`: whether a source location is known.

`raiseError(context, msg[, range, srcMap])` formats a colored, caret-underlined terminal message and throws. the shorter 2-argument form (no range) is what most plugin bindings use.

### `try` / `catch`

```
try
    error("boom")
catch e
    print(e["message"])
end
```
`e` exists only inside the `catch` block, and is bound to `errorToMap(const EmbrError&)`, a map with exactly four keys:

```
{
  "message": <raw string>,
  "kind":    <the raiseError() context tag>,
  "line":    <source line, or 0.0 if unknown>,
  "trace":   <array of {"fn", "file", "line"}, innermost call first; [] for an error raised at top level>
}
```

`print(e)` prints that map, not just the message. use `e["message"]` for the text.

**call-stack trace.** as an error unwinds out of script functions it collects one frame per function: the function's name (`"<lambda>"` for an anonymous one) and where it was *called from*, which is the file and line of the call expression in the caller (a call that spans several lines reports the line it starts on). a frame that was entered because *native* code called back into script (a `for_each_do` or `sort_cmp` callback, ...) has `"line": 0` and is printed as "called from native code". natives themselves and top-level code are not frames, and a `try`/`catch` further up the stack cuts the trace off at the handler: the map a `catch` receives holds only the frames between the raise and that handler. an uncaught error prints the trace after the usual message and source snippet:

```
stack trace (most recent call first):
  in parse_age() called at line 10 of app.embr
  in load_user() called at line 12 of app.embr
  in <lambda>() called from native code
```

both backends produce the same frames (tree-walker: `Runner::doInvoke`, VM: `VmRunner::handleTry`, which records the frames it is about to unwind, and `core_test.cpp` covers it). one known difference is in the *snippet* above the trace: the VM's instructions only carry a line, so its error message has no column-accurate caret.

(`0.0` for "unknown" follows `SourceRange`'s own convention that 0 means invalid. embr has no core `nil` to use here without the `embrtypes` plugin, see the [type system](type-system).)

### no implicit per-statement recovery

both backends send an uncaught `EmbrError` all the way out of the current `run()`/`dispatch()` call. there is **no** "catch, print and keep going with the next top-level statement" behavior on either backend. (the tree-walker used to have it, which let a script quietly run past a bug it never handled, and which the VM never did.)

a script that wants to survive an expected failure has to say so with `try ... catch ... end`, the same on both backends. one `catch (const EmbrError&) { std::cerr << e.what(); }` still wraps the *whole* `runSource()` call on both backends, only so the process doesn't crash on an uncaught error. that is not per-statement recovery.

`return`/`break`/`continue` are plain C++ control structs (not `EmbrError`), so they pass through an enclosing `try`/`catch` untouched: a `return` inside a `try` block isn't swallowed by its `catch`.
