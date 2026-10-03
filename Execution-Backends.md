# 8. Execution Backends

embr has two interchangeable backends sharing one `Interpreter` (global
scope, plugin registry, call-depth guard): the **tree-walker** (`Runner`)
and the **VM** (`VmRunner`). The CLI's `--vm` flag selects the VM; its
absence selects the tree-walker (the default).

### 8.1 Tree-walker (`Runner`)

Walks the AST directly: `Runner::run(prog)` executes each top-level
statement via a big `exec()` switch over `Stmt::Kind`; expressions go
through a parallel `eval()` switch over `Expr::Kind`. Everything is
recursive C++ call recursion mirroring AST nesting — no bytecode, no
explicit stack machine. File header: *"portable, easy-to-embed backend
which walks the AST... see the vm backend for more performance."*

**Call frames**: `Runner::doInvoke()` pushes an optional capture layer
(if the callee is a closure) then a fresh parameter scope on top, so
"params shadow captured names, and mutations to captured names inside the
body update the body's capture scope, not the original frame."

**Closures**: see §5 (`captureLocals()`/`CaptureFrame` are core-level, not
backend-specific, but the tree-walker is what actually calls them at the
point a function value is created).

**`try`/`catch`**: pushes a scope, runs the try block; on `EmbrError`,
pushes a new scope, binds the catch variable to `errorToMap(e)`, runs the
catch block. `BreakSignal`/`ContinueSignal`/`ReturnSignal` are plain
structs, not `EmbrError`, so they pass through untouched (§6).

**Error propagation**: no per-statement auto-recovery (see §6) — a single
top-level `catch` in `runSource()` prints an uncaught error and stops.

**Permanent AST retention ("leak by design")**: `Interpreter::storeProgram`
pushes every parsed AST (top-level script or any imported module) onto
`ownedPrograms_`, never freed for the process's lifetime — because a
`ScriptFn`'s body is a raw pointer into that stored AST, and a closure can
outlive the scope that parsed it (e.g. a function exported from a module,
called long after that module's own `import` finished).

### 8.2 VM (`VmRunner`)

Compiles the AST to a flat `Instruction` stream (`Compiler::compile()`,
one pass) and executes it in a dispatch loop over a shared value stack.

**Opcode set** (`Op::`):

| Opcode | Purpose |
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
| `UNPACK` | destructure one array/map into N values |
| `ITER_INIT` / `ITER_NEXT` / `ITER_POP` | `for`-loop iteration protocol |
| `MAKE_CLOSURE` | snapshot locals, push a callable (operand = function-table index) |
| `CALL` | operand = arg count, or `-1` = import sentinel |
| `RETURN` | pop return value, unwind frame |
| `YIELD` | suspend the runner, return control to the caller of `step()` |
| `NOP` | no-op / patch target |
| `SCOPE_PUSH` / `SCOPE_POP` | scope bookkeeping (name erasure only) |
| `TRY_PUSH` / `TRY_POP` | push/pop a try handler |

**`CompiledChunk`** fields: `name`, `params`, `returnType`, `code`,
`strings` (per-chunk interned string table), `definedAt`, `sourceFile`, and
**`siblings`** — `shared_ptr<vector<shared_ptr<CompiledChunk>>>`, populated
once right after `Compiler::compile()` finishes, containing *every* chunk
compiled in that same call (a deliberate cyclic self-reference: the vector
holds a `shared_ptr` to the chunk itself). `Op::MAKE_CLOSURE` resolves its
function-table index against the **currently executing chunk's own**
`siblings` list, not the `VmRunner`'s current `prog_` — this is what makes a
function exported from a module (and invoked long after that module's
`import` finished, under a completely different `prog_`) able to correctly
build nested closures. The tradeoff — a compiled chunk family is never
freed once compiled, even after nothing references it — is explicitly
framed in the source as matching, not worsening, the tree-walker's own
permanent AST retention (`storeProgram`, above). The VM path additionally
*also* calls `storeProgram()` on the AST it compiled from, purely to keep
`ScriptFn::body` valid for anything (e.g. introspection) that still expects
it, even though the VM itself executes via `compiledChunk`, not `body`.

**Call frames** (`frames_`, one shared value stack across all frames):
each `CallFrame` holds `chunk`, `ip`, `stackBase`, `locals`, `localTypes`,
`captured` (nullable closure env), `returnType`, `fnName`,
`scopeDepth`/`scopeNames` (per-`SCOPE_PUSH` name lists, erased on
`SCOPE_POP`), a per-frame `iterStack` (so a nested call mid-iteration can't
corrupt an outer loop's bookkeeping), a LIFO `tryHandlers` stack, and
`isPersistentTop` (set only on the very first frame, so top-level locals
persist across repeated `run()` calls the same way `scopes_[0]` does on the
tree-walker side).

**Closures / `CaptureFrame` and the in-thread write hazard**:
`MAKE_CLOSURE` calls `snapshotLocals()`, which walks *every* frame in
`frames_` (not just the innermost), folding each frame's own `captured` map
and then its `locals` into one new `CaptureFrame` — necessary so a doubly
nested lambda doesn't lose visibility into a grandparent's variable.
Critically, `resolveStore()` mutates an enclosing frame's `captured` map
**in place** (`(*it->captured)[name] = std::move(v);`) when an assignment
target is found there — i.e. the *same shared* `CaptureFrame` object
backing every closure created from that scope is mutated directly, matching
`CaptureFrame`'s own documented "closures created in the same scope share
the same frame and see each other's mutations" contract. This in-place,
unsynchronized mutation is exactly why a closure is **not** safe to alias
across threads (see `plugins/parallel`, §10) — two threads sharing the same
closure could race on that map with no lock protecting it.

**`try`/`catch` at the bytecode level**: `TRY_PUSH` (compiled with its
operand pointing at the catch block's own `SCOPE_PUSH`) pushes a handler
record; on an uncaught `EmbrError`, the dispatch loop's `handleTry()`
searches frames innermost-out for the nearest open handler, unwinds
scopes/call frames opened since the try, truncates the value stack back to
the handler's recorded base, pushes `errorToMap(e)` for the catch
variable's `DEFINE`, and resumes at the catch block. If no handler is found
in range, the error propagates out of the C++ call stack exactly like the
tree-walker (§6). A native-invoked re-entrant call (`VmRunner::invoke()`)
passes its own call-depth floor so an uncaught error from that sub-call
can't be swallowed by an outer, unrelated `try` handler.

### 8.3 Concrete backend-observable differences

- **Closure capture mechanism** differs (tree-walker walks the live
  `Interpreter::scopes_` stack from `moduleBase_` up; VM walks its own
  `frames_` stack), but both are documented to agree on the ordinary
  "mutate a captured global after the closure was created" case — both
  headers carry the identical worked example (`x=10; fn f() return x
  end; x=20; print(f())` prints `20` on both backends).
- **Cross-module closures**: fixed specifically on the VM side via
  `CompiledChunk::siblings` (above); this class of bug — "VM behaves
  differently from tree-walker for the same script" — is explicitly named
  in AGENTS.md's project history as a recurring real-bug category
  (closure capture semantics, scope leakage into enclosing frames,
  error-recovery granularity).
- **Error-recovery granularity**: now identical on both backends (§6) —
  this was itself a fix, removing tree-walker leniency the VM never had.
- **Scope leakage into enclosing frames**: not an open/reproducible issue
  in the current source; both backends erase block-local names on scope
  exit by construction.
- **Test harness backend choice**: on a dual-backend build, `tests/harness.h`'s `runSourceAny()` picks the
  backend from the `EMBR_TEST_BACKEND=tree|vm` environment variable (default: tree-walker), and CTest
  registers every suite twice (`<name>_tw` and `<name>_vm`), so the default `ctest` run covers both
  backends. On a single-backend build it uses whichever one is compiled in.
- **Framing**: the tree-walker's own header calls it "portable, easy to
  embed... see the vm backend for more performance"; the VM's header calls
  itself a bytecode compiler/executor with `YIELD`/`step()`/`inject()`
  hooks for splicing plugin-driven control flow into a running instruction
  stream. (The specific phrasing "standalone application scripting via the
  CLI" vs. "lightweight alternative for embedded scripting use," used in
  earlier project discussion, is a paraphrase of this framing — it does not
  appear verbatim in the source.)
