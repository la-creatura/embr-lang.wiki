# 8. execution backends

embr runs scripts on one backend today, the **VM** (`VmRunner`). a backend compiles the AST and runs it on a shared `Interpreter` (global scope, plugin registry, call-depth guard). `embr --backend=NAME` picks one by name, `embr --version` lists the ones in your build, and `--vm` is the same as `--backend=vm`, kept so older scripts work.

there used to be a second backend, the tree-walker, which walked the AST directly. it was removed: it had turned into the de facto spec, which held back the VM and the plugin interface, and every feature had to be written twice. the rules it used to define are described on their own pages ([scoping and closures](scoping-and-closures), [error handling](error-handling)), and the tests run against the VM.

### 8.1 VM (`VmRunner`)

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

**`CompiledChunk`** fields: `name`, `params`, `returnType`, `code`, `strings` (an interned string table per chunk), `definedAt`, `sourceFile`, and **`siblings`**. `siblings` is a `shared_ptr<vector<shared_ptr<CompiledChunk>>>`, filled in once right after `Compiler::compile()` finishes, holding *every* chunk compiled in that same call (a deliberate cycle: the vector holds a `shared_ptr` to the chunk itself). `Op::MAKE_CLOSURE` looks up its function-table index in the **currently running chunk's own** `siblings` list, not in the `VmRunner`'s current `prog_`. that's what lets a function exported from a module, and called long after that module's `import` finished (under a completely different `prog_`), still build nested closures correctly. the price is that a compiled chunk family is never freed once compiled, even when nothing refers to it. the AST itself is not kept, a chunk copies everything it needs.

**call frames** (`frames_`, one shared value stack across all frames): each `CallFrame` holds `chunk`, `ip`, `stackBase`, `locals`, `localTypes`, `captured` (the closure env, can be null), `returnType`, `fnName`, `scopeDepth`/`scopeNames` (name lists per `SCOPE_PUSH`, erased on `SCOPE_POP`), its own `iterStack` (so a nested call in the middle of an iteration can't corrupt an outer loop's bookkeeping), a LIFO `tryHandlers` stack, and `isPersistentTop` (set only on the very first frame, so top-level locals survive repeated `run()` calls, which the REPL and several files on one command line rely on).

**closures, cells and the in-thread write hazard**: `Compiler::resolveNames` decides, per name, whether it is a plain local, a boxed local (a local an inner function uses, kept in a `Cell`, see `CallFrame::cells`), an upvalue (a variable of an enclosing function) or a global, and writes that into `Instruction::slot` (`kBoxedBase - n`, `kUpvalBase - n`, `kFreeSlot`). `MAKE_CLOSURE` calls `makeCaptured()`, which fills the new closure's `CaptureFrame::upvals` from the **running frame** only (its own cells and its own upvalues), plus the module scope inside an imported module. never the callers below it: that is what makes scoping lexical (see [scoping and closures](scoping-and-closures)). a function that uses nothing from outside captures nothing. an assignment to a captured variable writes the shared cell **in place**, so every closure made from that scope sees it, which is the documented contract. this in-place, unsynchronized write is exactly why a closure is **not** safe to share across threads (see [`parallel`](plugin-parallel)): two threads sharing one closure could race on that cell, and nothing locks it.

**`try`/`catch` at the bytecode level**: `TRY_PUSH` (compiled with its operand pointing at the catch block's own `SCOPE_PUSH`) pushes a handler record. on an uncaught `EmbrError`, `handleTry()` in the dispatch loop looks through the frames from the innermost out for the nearest open handler, unwinds the scopes and call frames opened since the try, cuts the value stack back to the handler's recorded base, pushes `errorToMap(e)` for the catch variable's `DEFINE`, and carries on at the catch block. if no handler is found in range, the error propagates out of the C++ call stack (see [error handling](error-handling)). a re-entrant call started by native code (`VmRunner::invoke()`) passes its own call-depth floor, so an uncaught error from that sub-call can't be swallowed by an outer, unrelated `try` handler.

**the in-place ops and the fuzz oracle**: `APPEND_VAR`, `INDEX_GET_VAR`, `INDEX_SET_VAR`, `STASH_VAR` and `APPEND_ARR` change a variable where it lives, so `arr[i] = x`, `s = s + x` and `arr = push(arr, x)` don't copy the whole value. they are the part of the VM that is easiest to get subtly wrong (a copy taken earlier must never change). `Compiler::options.inPlaceOps = false` (or `compileSource(src, interp, file, false)`) makes the compiler use the plain load, change, store ops instead. the `programs` fuzz target compiles each generated program both ways and compares what they print, which is the check for the fast ops since there is no second backend to compare with. normal builds keep the fast ops on.

**looking at the compiled code**: `embr dis script.embr` compiles a script and prints the VM code, one instruction per line, without running it or loading any plugin. a chunk is the top level or one function: each prints a header, then `ip`, the source line (when it changes), the op and its operand in words (names, constants, jump targets, where a variable lives). a line starting with `>` is the target of a jump. `--chunk=N` shows one chunk. an instruction is 16 bytes (`op`, `flags`, `typeHint`, `operand`, `slot`, `arg`), the number and int constants live in the chunk (`nums`, `ints`) and so do the source lines (`lines`). `disassemble()` in `backends/vm_disasm.h` does the printing, and a new op that is not named there is a compiler warning.

**compiled script files (`.vmbr`)**: `backends/vm_bytecode.h` can save a compiled script and load it back, so a program that runs the same script many times can skip lexing, parsing and compiling. embr only provides the helpers and never writes a file by itself, the program using it decides. `embr` writes nothing unless you pass `--cache-dir=DIR`. the helpers:

| helper | what it does |
|---|---|
| `serializeProgram(prog, sourceHash)` / `deserializeProgram(bytes, filename)` | a program to bytes and back. numbers are little endian, so a file means the same on every platform. loading checks every index, so a damaged file raises a `vmbr` error instead of crashing |
| `writeCompiledFile(path, prog, hash)` / `readCompiledFile(path, hash, filename)` | the same with a file. writing goes through a temporary file and a rename. reading returns nothing (never throws) when the file is missing, damaged, from another build, or made from a different script |
| `compileSourcePreferCached(src, interp, filename, cacheDir)` | `compileSource()` that uses a valid cached file when there is one and writes one when there is not. an empty `cacheDir` means no cache |
| `cleanCache(cacheDir, all)` | removes the `.vmbr` files that can no longer be used (damaged, other build, script changed or gone), or every one with `all` |
| `releaseProgram(prog)` | frees a loaded program you decided not to run (chunks hold each other on purpose, see `siblings`) |

a file starts with `VMBR`, a format version, the number of ops and a fingerprint of all op names in order, then the source hash and path, the chunks, and a checksum of everything before it. adding, removing, renaming or reordering an op changes the fingerprint, so files from an older build are ignored, and a cached script is only used while its source hash is unchanged. the cache name is `<script name>-<hash of its full path>.vmbr`. a loaded file is checked before it runs: every index (strings, constants, jumps, slots, captured variables), and that every path through every function leaves the value stack, the loop stack and the try handlers in a state the ops can rely on (`verifyStack`, which also runs over the compiler's own output in debug builds, so the compiler and the checker are kept in agreement). a file that passes can't crash the VM or read outside it. it is still code and can do anything a script can, so it is not a sandbox: run it under the plugin policy you would give a script. 

from the command line:

* `embr compile script.embr [-o out.vmbr]` writes a `.vmbr` next to the script (or at `-o`) and runs nothing.
* `embr script.vmbr` runs a compiled script. like a source script, `embr` exits 1 when it can't be read or raises an error, and 0 otherwise. it has no source text, so an error shows its line number and call trace but no source line. `embr dis script.vmbr` shows its code.
* `embr --cache-dir=DIR script.embr` keeps the compiled script **and every script module it imports** in `DIR`, and reuses them while their source is unchanged. without this flag `embr` writes no compiled file (except `embr compile`).
* `embr cache clean [--all] DIR` removes the files in `DIR` that can't be used any more, or every `.vmbr` with `--all`. other files in the folder are left alone.

`import "mod.vmbr"` and `load_module("mod.vmbr")` load a compiled module (same search rules as `.embr`: next to the script, then `modules/`, then the usual paths). `import "mod.embr"` and `load_module("mod.embr")` use the cache folder when `Interpreter::cacheDir` is set, which `--cache-dir` does. worker interpreters started by `parallel` and `async` get the same folder, so the modules they load are cached too.

`tools/fuzz/run.sh vmbr` fuzzes the loader: mutated bytes of real compiled scripts, with the checksum fixed up again so the parser and checks are reached. what loads is run for a limited number of steps (`VmRunner::runLimited`) with no plugins and no file access, so a gap in the checks shows up as a crash. half of its inputs edit the instructions of a valid file (change an op, delete, duplicate, swap), because flipped bytes rarely make code that gets past the first undefined name.

### 8.2 behavior worth knowing

- **closure capture**: `MAKE_CLOSURE` captures the cells the new function uses, from the running frame, never the callers on `frames_`. changing a captured global after the closure was created is seen by the closure (`x=10; fn f() return x end; x=20; print(f())` prints `20`).
- **cross-module closures** are handled through `CompiledChunk::siblings` (above).
- **error recovery** is per `run()` call, see [error handling](error-handling).
- **block-local names** are erased when the scope ends, so they don't leak into the enclosing frame.
- **a name assigned for the first time inside a function** is local to that call. to set a global from inside a function, use the `embrmeta` plugin.
- **the AST is thrown away after compiling**. a compiled chunk copies what it needs (parameters, names, types), so a closure can outlive the code that made it.
- **test harness backend choice**: `tests/harness.h`'s `runSourceAny()` picks the backend from the `EMBR_TEST_BACKEND` environment variable (the default backend if unset), and CTest registers every suite once per backend (`<name>_<backend>`, today `<name>_vm`).

- **the hot loop**: `VmRunner::fastRun` runs the common instructions (numbers, compares, jumps, locals and globals, the fused ops, array reads and `name[i] = number`, `for` loop heads, `push` appends, calls and returns of script functions, natives that take a view of their arguments) on plain pointers kept in registers. it never raises an error and never takes anything on trust: at the first instruction or operand it does not expect (a string, an overflow, a global not looked up yet, a type to check) it stops with that instruction not started, and the ordinary `execOne` runs it, so every error and every odd case comes from one place. `EMBR_NO_FAST=1` turns it off, and the fuzzer runs every program both ways and compares the output. a variable's type (the first value's type, or the declared one) is kept per local slot, so a store tests it without a name lookup.
- **calls**: the compiler flags the load of the function a call names (`kCallee`). when that holds a function, the load pushes a mark that points at where the function lives (a global, a local, a captured variable) instead of a counted copy, and the call looks at what is there when it runs. a plain script function (the exact number of arguments, no rest parameter, no declared types, nothing of its own captured in a cell), a native bound with `bindTyped` (see [writing plugins](writing-plugins)) whose arguments are of the types it takes, and a native that takes a view of its arguments are called from there, so a call does not count a reference up and down. anything else puts a real copy of the function where the mark was and goes the ordinary way. if the function was replaced while the arguments were worked out, the call uses what the variable holds then. a frame keeps its buffers (locals, defined flags, types) between calls and only grows them, and what the hot loop needs of a chunk and of a frame is found once (`CompiledChunk::Fast`, `CallFrame::Fast`), so a call or a return reloads it in one copy.
- **functions written out at their calls**: a call by name of a `name(params) = expr` function is compiled as the expression (`Compiler::tryInline`, `vm.h`). the arguments go into hidden locals inside a block (named after the parameter, a `\x01` and a number, which error messages cut off), or are used as they stand when they are literals or variables and the expression cannot run script code. a scan of the whole file first (`scanBlock`) decides whether a name is safe to write out. the function is still defined as a variable. see the [syntax](syntax) page.
- **const and const fn**: `foldExpr` (`vm.h`) works out an expression made of constants with the same arithmetic the fused instructions use (`fuseArithNum`, `fuseCmpNum`), and leaves anything they refuse (overflow, division by zero) to run normally. `compileExpr` tries it on every operator and every variable read, and a `const` registers its value. a `const fn` is copied by `expandTemplate`: a block holding hidden locals for the parameters and for every name the body makes (`renamed`), the body, then the end label a `return` jumps to. a return leaves the blocks it is in with `SCOPE_POP`, and the `for` loops it is in with `ITER_POP`. the function is defined as a variable as well.
- **blocks without scope ops**: a block (`if`, `else`, `while` body) gets SCOPE_PUSH / SCOPE_POP only when it has a `local`, an `fn` or a nested index write (`a[i][j] = v`) directly in it, since those are the things the pop erases (`Compiler::blockNeedsScope`). a plain assignment to a new name makes a variable of the whole function, which no block erases. `for` and `try` blocks always have them.
- **native signature checks**: `Callable::SigInfo`, worked out when a native is bound, lets a call that plainly fits (the right number of arguments, each of an allowed type, no `&`) skip the full check in `checkNativeSig`. everything else, and every error message, goes through the full check.
- **fused instructions**: when a program starts to run, `quickenChunk` (`vm.h`) replaces the first instruction of some short runs of ordinary ones with a fused op (`F_CMP_LI_JIF` is `LOAD local; PUSH_INT k; <compare>; JUMP_IF_FALSE`, `F_ARITH_LI_ST` is `x = x + 1`, and so on, also for globals). a fused op does the whole job when the values are ints, and when they are not (a float, an overflow, a modulo by zero, a name not defined yet) it runs the ordinary instructions it replaced, which stay where they were, so jump targets and line numbers don't move and every error comes from the same code as before. nothing is taken on trust from the type checker. the compiler never makes them and a `.vmbr` never holds them: the file writer, the disassembler and the checkers read the code through `plainCode()`, which puts the originals back. `EMBR_NO_FUSE=1` turns the pass off, and the fuzzer runs every program with it off as well and compares the output.
- **call frames and the gc**: a popped `CallFrame` is kept and cleaned (`FrameStack`), so the next call at that depth reuses its buffers. a frame points at its chunk with a plain pointer. the gc does not get an entry per call: each `VmRunner` registers once with the `Interpreter` (`GcFrameSource`) and `gcRoots()` / `gcValueRoots()` / `gcCellRoots()` ask the runners for the locals, cells and module scopes of the frames running right now.

### 8.3 adding a backend

the places that have to know about backends are few on purpose. to add one (a JIT, say), called `jit` here:

1. put it in `include/embr/backends/jit.h`, behind `#ifdef EMBR_WITH_JIT`, and include it from `core/root.h` after `vm.h`.
2. add `jit` to the `EMBR_BACKENDS` list in the top-level `CMakeLists.txt`. that defines `EMBR_WITH_JIT`, and every test suite, example and smoke test then runs on it too (`<name>_jit`) without any further change.
3. add a case at each place marked `backend switch`:
   - `embr::invoke()` in `core/invoke.h`: which backend runs a script function. a function carries what its backend compiled in `ScriptFn::compiledChunk`.
   - `embr::runSource()` and `loadEmbrModule()` in `core/invoke.h`: the default backend for whole scripts and for `load_module()`.
   - `runSourceDispatch()` and `runTestCommand()` in `src/cli.cpp`, and `runSourceAny()` in `tests/harness.h`.
4. add the name to `embr::backendNames()` in `core/invoke.h`.

what a backend gets for free: parsing, the AST, `Interpreter`, plugin and module loading (`importNativePlugin()`, `exportModuleScope()`), type checks of native signatures, the in-out reference helpers and the dunder helpers (`resolveDunder()`, `arithDunderOp()`) in `core/registry.h`. a backend must do on its own: calling convention and type checks for script functions, closures (`CaptureFrame`), `try`/`catch`, the call-depth guard, and error traces (one frame per script function an error unwinds through).

the `coroutine` plugin needs pause and resume and is built on `VmRunner` directly, so a new backend can't run coroutines until it can do the same.
