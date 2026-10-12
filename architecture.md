# how embr fits together

a map of the code for someone who knows what embr is but not how it is built, or who knew once
and needs to find their feet again. it is short on purpose. exact behavior is in the reference pages (start at
[home](home)), and how to write a plugin is in [writing plugins](writing-plugins).
this page is only "what are the pieces and how do they connect".

## the one-paragraph version

a script is text. the **lexer** cuts it into tokens, the **parser** turns the tokens into a tree
(the **AST**), and then a **backend** runs that tree. today the only backend is the **VM**, which
first compiles the tree to a flat list of instructions and runs those. the backend uses the
**Interpreter**, which holds the global variables and knows how to load
**plugins**. a plugin is a shared library (`.so`) that adds native functions to the script's
world. almost everything useful (strings, files, json, http...) is a plugin.

## the pipeline

```
script text
    |
    v
 Lexer            core/lexer.h        text -> tokens
    |
    v
 Parser           core/parser.h       tokens -> AST (core/ast.h)
    |
    v
 Compiler         backends/vm.h      AST -> instructions
    |
    v
 VmRunner         backends/vm.h      runs the instructions
    |
    v
 Interpreter      core/registry.h    globals, plugin loading, call-depth guard
```

`runSource(text, interp)` does the whole thing. `embr::runSource` runs on the default backend and
`embr::vm::runSource` names the VM. the CLI (`src/cli.cpp`) takes `--backend=NAME`, and everything
else (REPL, `embr test`, `embr pkg`) goes through that same choice. the AST is only needed until the
compiler is done with it, so it is thrown away after compiling.

## where things live

| folder | what is in it |
|---|---|
| `include/embr/core/` | everything a backend shares with the others: values, types, lexer, parser, AST, the Interpreter, module/plugin loading, `invoke()` |
| `include/embr/backends/` | `vm.h`. each backend switches itself off unless its `EMBR_WITH_*` flag is set |
| `plugins/<name>/` | one native plugin per folder, built to `bin/<platform>/plugins/<name>.so` |
| `include/embr_plugin.h` | the plain C interface for writing a plugin in C, see [writing plugins](writing-plugins). its host side is `core/cplugin.h` |
| `modules/` | plugins written in embr itself (`ffi.embr`, `parallel.embr`, `pkg.embr`, `testing.embr`) |
| `src/cli.cpp` | the `embr` program: argument parsing, REPL, `embr test`, `embr check`, `embr dis`, `embr compile`, `embr cache`, `embr pkg` |
| `include/embr/backends/vm_disasm.h` | `disassemble()`, which prints compiled VM code for people to read (`embr dis`) |
| `include/embr/backends/vm_bytecode.h` | the `.vmbr` helpers: save and load a compiled script, prefer a cached file, clean a cache folder |
| `include/embr_c.h`, `src/embr_c.cpp` | the plain C interface for programs that embed embr from C or another language (`libembr_c`). one `VmRunner` per state, every C++ error turned into a return code and a message |
| `src/fmt.h`, `src/lsp.h`, `src/lsp_index.h` | the formatter behind `embr fmt` and the language server behind `embr lsp`, all used only from `cli.cpp`. `lsp_index.h` walks the parsed file and records where each name is made and used |
| `tests/` | one small test program per plugin/subsystem, plus script tests and smoke scripts |
| `examples/` | small runnable scripts. each has a `.out` file and runs under CTest on every backend |
| `tools/` | amalgamation script, fuzzers, benchmarks, coverage report, the docs example checker, editor grammar check |

## the single header

the headers under `include/embr/` are split up for people to read, but embr is meant to be used
as one file: `#include <embr/embr.h>`. at build time `tools/amalgamate.py` glues them together
(starting from `core/root.h`) into `build/<preset>/generated/embr/embr.h`. every target (the
`embr` program, every plugin, every test) includes that generated file. edit the pieces under
`include/embr/`, never the generated file.

the backends are chosen here too. the names in the CMake list `EMBR_BACKENDS` become `#define`s
(`EMBR_WITH_VM`) at the top of the generated header.

## values

every value in a script is a `Value` (`core/value.h`). it holds exactly one of seven things:

| type | C++ side |
|---|---|
| number (float) | `double` |
| int | `int64_t` |
| string | shared, immutable bytes (copy on write) |
| array | shared vector of `Value` (copy on write) |
| map | shared string -> `Value` table (copy on write) |
| callable | a native function or a script function |
| pointer | `TypedPtr`: a raw pointer plus an interned tag, optionally owning what it points to |

there is deliberately **no boolean and no nil type**. things like `true`, `false` and `nil` are
tagged pointers made by the `embrtypes` plugin (the reason is in that file's header and on the
[type system](type-system) page). a plugin that wants to hand out a handle (a library, a table, a type
descriptor) makes a tagged pointer too, never a map a script could fake.

## in-out parameters

values are copied when you pass them around, so a function can't change the caller's array. a few natives
need to anyway (`append(&list, x)` should not rebuild the whole list). the call site says so with `&`:

* the parser turns `&name`, `&name[i]`, `&name[i]["k"]` into a `RefExpr`, and only accepts it as a direct
  call argument. it is never a value a script can hold.
* the backends evaluate the keys in order, and build a *reference path* (`RefPath` in `core/value.h`): the
  variable's name plus the keys. it points at nothing yet.
* once every argument is in, the backend looks the variable up and follows the keys, and swaps each path for a
  *reference* whose pointer is the `Value` to change. doing it last matters: evaluating a later argument
  could grow a container and move the thing the pointer would have pointed at.
* the native gets that reference, calls `inoutTarget()` to get the `Value&`, and changes it with the
  `Value` primitives (`arrayAppend`, `mapSet`, ...), which keep `nestDepth` right. afterwards the backend calls
  `settleRefs()` to fix the depth of the containers above the target.

a native with an in-out parameter must keep the value's type and must not run script code. a `Param` made with
`Param::io(...)` is in-out; the call fails if the `&` is missing or is on any other parameter. script functions
can't have in-out parameters yet.

the same primitives are what the VM's `INDEX_SET_VAR` and `APPEND_ARR` use, so a plain variable is changed
where it lives instead of on a copy.

## scopes, variables and closures

variables live in a `Scope`, which is just a map from name to `Value`. the Interpreter keeps a
stack of scopes; the bottom one is the globals. inside a function the VM keeps locals in plain slots
that the compiler numbered, so a read doesn't look anything up by name.

a **closure** is a function that remembers the variables around it. a local that an inner function
uses lives in a `Cell` (one variable, a value and a flag), and the closure holds the cells it uses.
the cells are the *same live ones*, not copies, so two closures made in the same place see each
other's changes (a counter's `increment` and `get` share one count). a function only sees the cells
of the functions it was written inside, plus the globals. it never sees the locals of whoever called it.
a cell is made when its variable is defined, so every pass of a loop gets its own loop variable.

consequence: a closure holds the cell that holds the closure, which is a reference cycle that
reference counting alone can't free. the Interpreter's destructor breaks these cycles when the
program ends, and the opt-in `gc` plugin can break them while the program runs.

## the interpreter

`core/registry.h`. one per running script (the CLI makes one for the whole process). it owns:

- the scope stack (globals and everything nested)
- the open plugin libraries, closed again in the destructor
- the **call-depth guard**: recursion deeper than 1000 raises a normal catchable error instead of
  crashing the process
- the **plugin policy** (see sandbox, below)

plugins talk to the Interpreter through `bind()` / `bindSig()`, which add a native function to the
globals.

## backends

the VM is `backends/vm.h`: a `Compiler` that turns the AST into instructions and a `VmRunner` whose
loop runs them. it can also pause and resume (`YIELD`), which the `coroutine` plugin builds on. the
details are on the [execution backends](execution-backends) page. there used to be a second backend
that walked the AST directly (the tree-walker). it was removed because it had become the
de facto spec, which held back the VM and the plugin interface, and because every feature had to be
written twice.

the code that has to pick a backend is small on purpose, so another one (a JIT, say) can be added
next to the VM. see "adding a backend" on the execution backends page.

### `invoke()`: how native code calls a script function

a plugin sometimes needs to call back into script code (`sort` with a comparator, an async
callback, a worker). it must not care which backend is running, so it calls `embr::invoke()`
(`core/invoke.h`). `invoke()` looks at the function it was given: a native function is just
called, and a script function carries the compiled form its backend made, so that backend runs it.

## plugins

a plugin is a shared library with one exported function, `embr_register`. the `EMBR_PLUGIN` macro
in `core/root.h` writes it for you:

```cpp
EMBR_PLUGIN { interp->bind("hello_answer", ...); }
```

`import "name"` in a script ends up in `importNativePlugin()` (`core/module.h`). it is the one place
that: checks the sandbox policy, looks for `name.so` in the usual places (the script's folder, the
folder of the `embr` binary and its `plugins/`, each `EMBR_PATH` entry, the current folder), opens
it, calls `embr_register`, and remembers the handle so it can close it later. every backend calls
this same function.

`import "name.embr"` loads a script module instead. same search, but the file is run and its
global names become the module's exports (`modules/` has some).

plugins never depend on each other at runtime. where two have to agree on something (the
bool/nil pointer tags, the type-descriptor layout) the agreement is written down in both files,
or shared through a plain `#include` of a header, never through one `.so` loading the other.

`embrlib` is the standard library plugin: containers, functional helpers, file io, `load_module`.
most scripts start with `import "embrlib"`.

## the sandbox

`--sandbox`, `--deny-caps=a,b`, `--allow-plugins=a,b` and `--no-plugins` set a `PluginPolicy` on the Interpreter. a plugin says which capabilities it needs (filesystem, network, process, env, threads, native) in the description it exports, and the policy denies some of them.
`importNativePlugin()` enforces it (only bare plugin names, only from the binary's own folder and
`EMBR_PATH`), and the `parallel` and `async` plugins copy it into the workers they start. it is an
**import allow-list**, not a real sandbox: nothing limits cpu, memory or time. details on the
[syntax](syntax) page (sandbox mode).

`embr plugins` and `embr plugin NAME` print what each plugin says about itself, the `embrmeta` plugin gives a script the same,
and the language server shows a function's doc line on hover. all of them read one description per plugin (`core/plugininfo.h`,
`core/describe.h`), see [writing plugins](writing-plugins).

a script module describes itself too, with a `__module__` map written out at the top of the file (`core/modinfo.h`). embr reads it from the
parsed file without running anything, and works out the capabilities the module needs from the plugins and modules it imports. `embr module`,
`embr modules`, `meta_module` and the editor hover show it, and the loader refuses a module that needs a denied capability before it runs.
see [module system](module-system).

## concurrency, three separate ideas

- `parallel`: real threads, one fully separate Interpreter per thread, talking only through
  channels (and an optional shared table).
- `async`: futures on a shared thread pool, built on the same isolation idea.
- `coroutine`: no threads at all. one thread, cooperative, VM only (a backend added later would need to pause and resume too), shares the same Interpreter.

### reference counts and threads

a string, array, map, function or pointer value is a counted box, and copying a value only adds one to the count. adding one with a locked instruction is slow, and most programs never use a second thread, so a box counts with plain loads and stores until it is **marked shared**. after that its count is atomic, for good.

the rule: **a value must be marked with `Value::markShared()` before another thread can reach it.** it marks the value and everything inside it, every time (a box that is already marked may have been given new elements since). the places that do it today are `channel_send` and `channel_try_send`, the `extra_args` of `worker_spawn`, `shared_table_set` and `shared_table_update`, and the argument and the result of `async_spawn`. if you add another place where a value goes from one thread to another, mark it there. leaving it out is a silent data race on a count, not an error. the test `channel_send: one value kept by the sender...` in `tests/parallel_test.cpp` is built to fail under ThreadSanitizer when a mark is missing (see AGENTS.md for how to run it).

## tests and tools

- `tests/<name>_test.cpp` + `tests/harness.h`: one test program per plugin/subsystem. CTest
  registers each once per backend, `<name>_<backend>` (today just `<name>_vm`).
- `tests/script_tests/`: tests written in embr, run by `embr test`.
- `examples/*.embr`: golden-output programs, also run on every backend.
- `tools/fuzz`: feeds mutated or generated programs to the frontend, the formatter, the VM and some plugins, and watches for crashes and hangs.
- `tools/bench`: timing, and a guard that compares this commit with an older build.
- `tools/coverage`: which lines the tests never reach. builds a copy of the tree with `--coverage` and writes an html page per file.
- build output of **every** preset goes to the same `bin/<platform>/`, so building one preset can
  silently replace another's binaries. if a run looks wrong in a way that smells like "the wrong build", run `embr --version` first, it prints which build directory made the binary and which backends it has. to fix it, delete `bin/<platform>/embr`, the `tests/test_*` binaries and `plugins/*.so`, and rebuild the preset you want.

## where to look when...

| you want to... | start here |
|---|---|
| add or change a syntax rule | `core/lexer.h` / `core/parser.h` / `core/ast.h`, then the compiler in `backends/vm.h` |
| add a native function | the matching `plugins/<name>/<name>.cpp`, then its `Plugin-<name>` wiki page |
| add a new plugin | [writing plugins](writing-plugins), `plugins/CMakeLists.txt`, a `tests/<name>_test.cpp` |
| understand a crash with closures or modules | `core/value.h` (`CaptureFrame`), `core/registry.h` (scopes), [scoping and closures](scoping-and-closures) and [module system](module-system) |
| change what `import` can load | `core/module.h` (`importNativePlugin()`, the search order) |
| change the CLI | `src/cli.cpp` |

## small glossary

- **AST**: the tree the parser builds. every statement and expression is a node.
- **backend**: the thing that executes a program (today the VM).
- **chunk**: one compiled function body in the VM (a list of instructions plus a string table).
- **closure**: a function plus the variables it captured.
- **opcode / instruction**: one VM step, like `ADD` or `CALL`.
- **plugin**: a native `.so` that adds functions to a script. **module**: the same idea written in embr.
- **upvalue**: a captured variable, as seen from inside the closure.
