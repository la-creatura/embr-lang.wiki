# how embr fits together

a map of the code for someone who knows what embr is but not how it is built, or who knew once
and needs to find their feet again. it is short on purpose. exact behavior is in the reference pages (start at
[home](home)), and how to write a plugin is in [writing plugins](writing-plugins).
this page is only "what are the pieces and how do they connect".

## the one-paragraph version

a script is text. the **lexer** cuts it into tokens, the **parser** turns the tokens into a tree
(the **AST**), and then one of two **backends** runs that tree: the **tree-walker** walks it
directly, the **VM** first compiles it to a flat list of instructions and runs those. both
backends use the same **Interpreter**, which holds the global variables and knows how to load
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
    +--------------------------+
    v                          v
 tree-walker               Compiler            backends/vm.h
 (Runner)                  AST -> instructions
 backends/tree_walker.h        |
    |                          v
    |                       VmRunner            runs the instructions
    |                          |
    +------------+-------------+
                 v
            Interpreter       core/registry.h   globals, plugin loading, call-depth guard
```

`runSource(text, interp)` does the whole thing. there is one for each backend
(`embr::runSource` for the tree-walker, `embr::vm::runSource` for the VM). the CLI
(`src/cli.cpp`) picks one with `--vm`, and everything else (REPL, `embr test`, `embr pkg`) goes
through that same choice.

## where things live

| folder | what is in it |
|---|---|
| `include/embr/core/` | everything both backends share: values, types, lexer, parser, AST, the Interpreter, module/plugin loading, `invoke()` |
| `include/embr/backends/` | `tree_walker.h` and `vm.h`. each one switches itself off unless its `EMBR_WITH_*` flag is set |
| `plugins/<name>/` | one native plugin per folder, built to `bin/<platform>/plugins/<name>.so` |
| `modules/` | plugins written in embr itself (`ffi.embr`, `parallel.embr`, `pkg.embr`, `testing.embr`) |
| `src/cli.cpp` | the `embr` program: argument parsing, REPL, `embr test`, `embr check`, `embr pkg` |
| `src/fmt.h`, `src/lsp.h` | the formatter behind `embr fmt` and the language server behind `embr lsp`, both used only from `cli.cpp` |
| `tests/` | one small test program per plugin/subsystem, plus script tests and smoke scripts |
| `examples/` | small runnable scripts. each has a `.out` file and runs under CTest on both backends |
| `tools/` | amalgamation script, fuzzers, benchmarks, the docs example checker, editor grammar check |

## the single header

the headers under `include/embr/` are split up for people to read, but embr is meant to be used
as one file: `#include <embr/embr.h>`. at build time `tools/amalgamate.py` glues them together
(starting from `core/root.h`) into `build/<preset>/generated/embr/embr.h`. every target (the
`embr` program, every plugin, every test) includes that generated file. edit the pieces under
`include/embr/`, never the generated file.

the backends are chosen here too. the CMake options `EMBR_WITH_TREE_WALKER` and `EMBR_WITH_VM`
become `#define`s at the top of the generated header.

## values

every value in a script is a `Value` (`core/value.h`). it holds exactly one of seven things:

| type | C++ side |
|---|---|
| number (float) | `double` |
| int | `int64_t` |
| string | `std::string` (just bytes) |
| array | vector of `Value` |
| map | string -> `Value` |
| callable | a native function or a script function |
| pointer | `TypedPtr`: a raw pointer plus a tag string, optionally owning what it points to |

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

the same primitives are what the VM's `INDEX_SET_VAR` and `APPEND_ARR` use, and the tree-walker's `a[i] = x`
and `a = push(a, x)` fast paths, so a plain variable is changed where it lives instead of on a copy.

## scopes, variables and closures

variables live in a `Scope`, which is just a map from name to `Value`. the Interpreter keeps a
stack of scopes; the bottom one is the globals.

a **closure** is a function that remembers the variables around it. when a function value is
created, embr grabs the scopes it can see into a `CaptureFrame`. the important part is that those
are the *same live scopes*, not copies, so two closures made in the same place see each other's
changes (a counter's `increment` and `get` share one count). both backends do this, in slightly
different ways: the tree-walker looks through the Interpreter's scope stack, the VM looks through
its own call frames.

consequence: a closure holds the scope that holds the closure, which is a reference cycle that
reference counting alone can't free. the Interpreter's destructor breaks these cycles when the
program ends, and the opt-in `gc` plugin can break them while the program runs.

## the interpreter

`core/registry.h`. one per running script (the CLI makes one for the whole process). it owns:

- the scope stack (globals and everything nested)
- every parsed AST, kept for as long as the Interpreter lives, because a function value points
  into its AST and may be called long after the code that created it finished
- the open plugin libraries, closed again in the destructor
- the **call-depth guard**: recursion deeper than 1000 raises a normal catchable error instead of
  crashing the process
- the **plugin policy** (see sandbox, below)

plugins talk to the Interpreter through `bind()` / `bindSig()`, which add a native function to the
globals.

## the two backends

|  | tree-walker | VM |
|---|---|---|
| how it runs | recursive C++ calls that mirror the AST | compiles to instructions, one loop runs them |
| good at | simple, portable, easy to embed | speed (several times faster on call-heavy code, see `tools/bench/README.md`) |
| code | `backends/tree_walker.h`, class `Runner` | `backends/vm.h`, classes `Compiler` and `VmRunner` |
| extra | none | can pause and resume (`YIELD`), which the `coroutine` plugin builds on |

they are meant to behave identically. when they don't, it's a bug, and a very common kind of bug
in this project. that is why the tests run every suite on both backends and why the first thing to
do for a weird bug is run the same script with and without `--vm`.

### `invoke()`: how native code calls a script function

a plugin sometimes needs to call back into script code (`sort` with a comparator, an async
callback, a worker). it must not care which backend is running, so it calls `embr::invoke()`
(`core/invoke.h`). `invoke()` looks at the function it was given: a native function is just
called, a function the VM compiled gets a `VmRunner`, one that only has an AST body gets a tree-walker
`Runner`. that is also why a function made by one backend can be called from the other, as long
as both are compiled in.

## plugins

a plugin is a shared library with one exported function, `embr_register`. the `EMBR_PLUGIN` macro
in `core/root.h` writes it for you:

```cpp
EMBR_PLUGIN { interp->bind("hello_answer", ...); }
```

`import "name"` in a script ends up in `importNativePlugin()` (`core/module.h`). it is the one place
that: checks the sandbox policy, looks for `name.so` in the usual places (the script's folder, the
folder of the `embr` binary and its `plugins/`, each `EMBR_PATH` entry, the current folder), opens
it, calls `embr_register`, and remembers the handle so it can close it later. both backends call
this same function.

`import "name.embr"` loads a script module instead. same search, but the file is run and its
global names become the module's exports (`modules/` has some).

plugins never depend on each other at runtime. where two have to agree on something (the
bool/nil pointer tags, the type-descriptor layout) the agreement is written down in both files,
or shared through a plain `#include` of a header, never through one `.so` loading the other.

`embrlib` is the standard library plugin: containers, functional helpers, file io, `load_module`.
most scripts start with `import "embrlib"`.

## the sandbox

`--sandbox`, `--allow-plugins=a,b` and `--no-plugins` set a `PluginPolicy` on the Interpreter.
`importNativePlugin()` enforces it (only bare plugin names, only from the binary's own folder and
`EMBR_PATH`), and the `parallel` and `async` plugins copy it into the workers they start. it is an
**import allow-list**, not a real sandbox: nothing limits cpu, memory or time. details on the
[syntax](syntax) page (sandbox mode).

## concurrency, three separate ideas

- `parallel`: real threads, one fully separate Interpreter per thread, talking only through
  channels (and an optional shared table).
- `async`: futures on a shared thread pool, built on the same isolation idea.
- `coroutine`: no threads at all. one thread, cooperative, VM only, shares the same Interpreter.

## tests and tools

- `tests/<name>_test.cpp` + `tests/harness.h`: one test program per plugin/subsystem. CTest
  registers each twice, `<name>_tw` (tree-walker) and `<name>_vm`.
- `tests/script_tests/`: tests written in embr, run by `embr test`.
- `examples/*.embr`: golden-output programs, also run on both backends.
- `tools/fuzz`: feeds mutated or generated programs to the frontend and both backends and compares.
- `tools/bench`: timing on both backends.
- build output of **every** preset goes to the same `bin/<platform>/`, so building one preset can
  silently replace another's binaries. if a run looks wrong in a way that smells like "the wrong build", run `embr --version` first, it prints which build directory made the binary and which backends it has. to fix it, delete `bin/<platform>/embr`, the `tests/test_*` binaries and `plugins/*.so`, and rebuild the preset you want.

## where to look when...

| you want to... | start here |
|---|---|
| add or change a syntax rule | `core/lexer.h` / `core/parser.h` / `core/ast.h`, then **both** backends |
| add a native function | the matching `plugins/<name>/<name>.cpp`, then its `Plugin-<name>` wiki page |
| add a new plugin | [writing plugins](writing-plugins), `plugins/CMakeLists.txt`, a `tests/<name>_test.cpp` |
| understand a wrong result on only one backend | run with and without `--vm`; compare `tree_walker.h` and `vm.h` for that feature |
| understand a crash with closures or modules | `core/value.h` (`CaptureFrame`), `core/registry.h` (scopes), [scoping and closures](scoping-and-closures) and [module system](module-system) |
| change what `import` can load | `core/module.h` (`importNativePlugin()`, the search order) |
| change the CLI | `src/cli.cpp` |

## small glossary

- **AST**: the tree the parser builds. every statement and expression is a node.
- **backend**: the thing that executes a program (tree-walker or VM).
- **chunk**: one compiled function body in the VM (a list of instructions plus a string table).
- **closure**: a function plus the variables it captured.
- **opcode / instruction**: one VM step, like `ADD` or `CALL`.
- **plugin**: a native `.so` that adds functions to a script. **module**: the same idea written in embr.
- **upvalue**: a captured variable, as seen from inside the closure.
