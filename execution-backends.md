# 8. execution backends

embr has two interchangeable backends that share one `Interpreter` (global scope, plugin registry, call-depth guard): the **tree-walker** (`Runner`) and the **VM** (`VmRunner`). the CLI's `--vm` flag picks the VM, and without it you get the tree-walker (the default).

### 8.1 tree-walker (`Runner`)

walks the AST directly. `Runner::run(prog)` runs each top-level statement through a big `exec()` switch over `Stmt::Kind`, and expressions go through a matching `eval()` switch over `Expr::Kind`. it's all recursive C++ calls that mirror how the AST nests, with no bytecode and no explicit stack machine. the file header describes it as a "portable, easy-to-embed backend which walks the AST... see the vm backend for more performance."

**call frames**: `Runner::doInvoke()` pushes a capture layer (if the callee is a closure) and then a fresh parameter scope on top. so params shadow captured names, and changes to captured names inside the body update the body's capture scope, not the original frame.

**closures**: see [scoping and closures](scoping-and-closures). `captureLocals()`/`CaptureFrame` live in the core and aren't backend-specific, but the tree-walker is what calls them when a function value is created.

**`try`/`catch`**: pushes a scope and runs the try block. on an `EmbrError` it pushes a new scope, binds the catch variable to `errorToMap(e)` and runs the catch block. `BreakSignal`/`ContinueSignal`/`ReturnSignal` are plain structs, not `EmbrError`, so they pass straight through (see [error handling](error-handling)).

**error propagation**: there is no per-statement recovery. one top-level `catch` in `runSource()` prints an uncaught error and stops.

**the AST is kept forever ("leak by design")**: `Interpreter::storeProgram` puts every parsed AST (the top-level script or any imported module) into `ownedPrograms_` and never frees it while the process lives. a `ScriptFn`'s body is a raw pointer into that stored AST, and a closure can outlive the scope that parsed it (say a function exported from a module and called long after that module's `import` finished).

### 8.2 VM (`VmRunner`)

compiles the AST to a flat `Instruction` stream (`Compiler::compile()`, one pass) and runs it in a dispatch loop over a shared value stack.

**opcode set** (`Op::`):

| opcode | purpose |
|---|---|
| `PUSH_NUM` / `PUSH_INT` / `PUSH_STR` / `PUSH_NIL` | push a literal |
| `POP` | discard top of stack |
| `LOAD` / `STORE` | read/write a local or captured name |
| `DEFINE` / `DEFINE_TYPED` / `DEFINE_AUTO` | define in current scope (untyped / checked / inferred-then-enforced) |
| `LOAD_GLOBAL` / `STORE_GLOBAL` | read/write the Interpreter's global scope |
| `DEFINE_GLOBAL` / `DEFINE_GLOBAL_TYPED` / `DEFINE_GLOBAL_AUTO` | same, in global scope |
| `MARK_MODULE_LOCAL` | marks a name just `local`-declared at true top level, so module export excludes it |
| `ADD SUB MUL DIV MOD NEG` | arithmetic (`+` also does string concat) |
| `EQ NEQ LT GT LTE GTE NOT` | comparisons / logical not |
| `JUMP` / `JUMP_IF_FALSE` | control flow |
| `JUMP_IF_FALSE_PEEK` / `JUMP_IF_TRUE_PEEK` | short-circuit `&&`/`\|\|` without popping |
| `BUILD_ARRAY` / `BUILD_MAP` | construct from N (or 2N) stack values |
| `INDEX_GET` / `INDEX_SET` | container indexing |
| `INDEX_GET_VAR` / `INDEX_SET_VAR` / `APPEND_ARR` | `name[key]`, `name[key] = v` and `name = push(name, v)` on a plain variable, done where the variable lives instead of on a copy |
| `STASH_VAR` | goes before a key or value that contains calls: leaves a placeholder when no script code can change the variable meanwhile, a copy when it could |
| `REF_PATH` | builds the `&name[...]` argument of a call. the `CALL` after it (flag `kHasRef`) turns it into a reference |
| `UNPACK` | destructure one array/map into N values |
| `ITER_INIT` / `ITER_NEXT` / `ITER_POP` | `for`-loop iteration protocol |
| `MAKE_CLOSURE` | snapshot locals, push a callable (operand = function-table index) |
| `CALL` | operand = arg count, or `-1` = import sentinel |
| `RETURN` | pop return value, unwind frame |
| `YIELD` | suspend the runner, return control to the caller of `step()` |
| `NOP` | no-op / patch target |
| `SCOPE_PUSH` / `SCOPE_POP` | scope bookkeeping (name erasure only) |
| `TRY_PUSH` / `TRY_POP` | push/pop a try handler |

**`CompiledChunk`** fields: `name`, `params`, `returnType`, `code`, `strings` (an interned string table per chunk), `definedAt`, `sourceFile`, and **`siblings`**. `siblings` is a `shared_ptr<vector<shared_ptr<CompiledChunk>>>`, filled in once right after `Compiler::compile()` finishes, holding *every* chunk compiled in that same call (a deliberate cycle: the vector holds a `shared_ptr` to the chunk itself). `Op::MAKE_CLOSURE` looks up its function-table index in the **currently running chunk's own** `siblings` list, not in the `VmRunner`'s current `prog_`. that's what lets a function exported from a module, and called long after that module's `import` finished (under a completely different `prog_`), still build nested closures correctly. the price is that a compiled chunk family is never freed once compiled, even when nothing refers to it, which the source treats as matching the tree-walker's own permanent AST retention (`storeProgram`, above) rather than making things worse. the VM path *also* calls `storeProgram()` on the AST it compiled from, only to keep `ScriptFn::body` valid for anything (introspection, say) that still expects it, even though the VM runs from `compiledChunk`, not `body`.

**call frames** (`frames_`, one shared value stack across all frames): each `CallFrame` holds `chunk`, `ip`, `stackBase`, `locals`, `localTypes`, `captured` (the closure env, can be null), `returnType`, `fnName`, `scopeDepth`/`scopeNames` (name lists per `SCOPE_PUSH`, erased on `SCOPE_POP`), its own `iterStack` (so a nested call in the middle of an iteration can't corrupt an outer loop's bookkeeping), a LIFO `tryHandlers` stack, and `isPersistentTop` (set only on the very first frame, so top-level locals survive repeated `run()` calls the way `scopes_[0]` does on the tree-walker side).

**closures, `CaptureFrame` and the in-thread write hazard**: `MAKE_CLOSURE` calls `snapshotLocals()`, which walks *every* frame in `frames_` (not just the innermost) and folds each frame's own `captured` map and then its `locals` into one new `CaptureFrame`. that's needed so a doubly nested lambda doesn't lose sight of a grandparent's variable. `resolveStore()` changes an enclosing frame's `captured` map **in place** (`(*it->captured)[name] = std::move(v);`) when an assignment target is found there. so the *same shared* `CaptureFrame` object behind every closure made from that scope is changed directly, which is the documented contract of `CaptureFrame` ("closures created in the same scope share the same frame and see each other's mutations"). this in-place, unsynchronized write is exactly why a closure is **not** safe to share across threads (see [`parallel`](plugin-parallel)): two threads sharing one closure could race on that map, and nothing locks it.

**`try`/`catch` at the bytecode level**: `TRY_PUSH` (compiled with its operand pointing at the catch block's own `SCOPE_PUSH`) pushes a handler record. on an uncaught `EmbrError`, `handleTry()` in the dispatch loop looks through the frames from the innermost out for the nearest open handler, unwinds the scopes and call frames opened since the try, cuts the value stack back to the handler's recorded base, pushes `errorToMap(e)` for the catch variable's `DEFINE`, and carries on at the catch block. if no handler is found in range, the error propagates out of the C++ call stack just like on the tree-walker (see [error handling](error-handling)). a re-entrant call started by native code (`VmRunner::invoke()`) passes its own call-depth floor, so an uncaught error from that sub-call can't be swallowed by an outer, unrelated `try` handler.

### 8.3 concrete backend-observable differences

- **closure capture mechanism** differs (the tree-walker walks the live `Interpreter::scopes_` stack from `moduleBase_` up, the VM walks its own `frames_` stack), but both agree on the ordinary "change a captured global after the closure was created" case. both headers carry the same worked example (`x=10; fn f() return x end; x=20; print(f())` prints `20` on both backends).
- **cross-module closures** are handled on the VM side through `CompiledChunk::siblings` (above). "the VM behaves differently from the tree-walker for the same script" is a bug category that has come up repeatedly in this project (closure capture, scope leakage into enclosing frames, error-recovery granularity).
- **error-recovery granularity** is identical on both backends (see [error handling](error-handling)).
- **scope leakage into enclosing frames** is not a known open issue in the current source: both backends erase block-local names when the scope ends.
- **test harness backend choice**: on a dual-backend build, `tests/harness.h`'s `runSourceAny()` picks the backend from the `EMBR_TEST_BACKEND=tree|vm` environment variable (default: tree-walker), and CTest registers every suite twice (`<name>_tw` and `<name>_vm`), so the default `ctest` run covers both backends. on a single-backend build it uses whichever one is compiled in.
- **framing**: the tree-walker's header calls it "portable, easy to embed... see the vm backend for more performance". the VM's header describes it as a bytecode compiler/executor with `YIELD`/`step()`/`inject()` hooks for splicing plugin-driven control flow into a running instruction stream.
