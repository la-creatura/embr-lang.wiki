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

the frames are recorded by `VmRunner::handleTry`, which notes the frames it is about to unwind (`core_test.cpp` covers it). the *snippet* above the trace underlines the expression that failed. the compiler keeps a column range for each instruction in a side table of the chunk (`CompiledChunk::cols`, 4 bytes per instruction, not part of the instruction itself). that table is not saved in a `.vmbr` file, so an error from a loaded `.vmbr` shows the line but no caret. an expression that runs over several lines is underlined to the end of its first line.

(`0.0` for "unknown" follows `SourceRange`'s own convention that 0 means invalid. embr has no core `nil` to use here without the `embrtypes` plugin, see the [type system](type-system).)

### no implicit per-statement recovery

an uncaught `EmbrError` goes all the way out of the current `run()`/`dispatch()` call. there is **no** "catch, print and keep going with the next top-level statement" behavior, because that would let a script quietly run past a bug it never handled.

a script that wants to survive an expected failure has to say so with `try ... catch ... end`. one `catch (const EmbrError&) { std::cerr << e.what(); }` still wraps the *whole* `runSource()` call, only so the process doesn't crash on an uncaught error. that is not per-statement recovery.

`return`/`break`/`continue` are plain C++ control structs (not `EmbrError`), so they pass through an enclosing `try`/`catch` untouched: a `return` inside a `try` block isn't swallowed by its `catch`.

### running out of memory

a value that grows until memory runs out (`a = a + a` in a loop) raises a normal error, `out of memory: a value grew too large`, that `try` / `catch` can handle. natives also refuse to build a single string or array above 256 million elements or bytes, and `http_get` and friends refuse a body above 64 MiB (`max_bytes` changes it). 

### step and time limits

`embr --max-steps=N` and `embr --timeout=SECONDS` stop a script that runs too long. a step is one turn of a loop or one call of a script function, so any script that never ends uses them up. the script ends with `script stopped: step limit of N steps reached` (or the time one) and exit code 1, and `try` / `catch` **cannot** catch it, otherwise a `while 1 try ... catch ... end end` would carry on forever. a worker started by `async` or `parallel` gets the same limit; its error comes back as the task's error. a native that blocks (`time_sleep`, `http_get`) is not interrupted, and a native that loops inside itself counts as one step.

an embedder sets the same limits with `interp.setBudget(maxSteps, seconds)`. a limit of 0 means none.
