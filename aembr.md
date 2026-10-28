# aembr, the compiler

aembr reads an embr file and writes C, which the system C compiler builds into a native program or a plugin. it is a separate tool: `embr` (the VM) does not change and does not use it. a program is either accepted and means what it means in the VM, or refused with `file:line:col: outside the compiled subset: reason`. the places where it differs on purpose are listed below.

### commands

```bash
aembr check FILE [--plugin]                 # say what cannot be compiled, change nothing
aembr build FILE [-o OUT] [--infer] [--stats] [--fatal-overflow] [-O0..3] [--cc=CC] [--deny-caps=LIST] [-lX -LX -IX -DX]
aembr run FILE [-- args]                    # build into a temp folder, run, remove
aembr plugin FILE [-o OUT.so]               # the functions of FILE as a C plugin that `import "name"` loads
aembr package FILE [-o OUT.pmbr] [--sign KEY]   # a plugin with its source and build record
aembr info FILE                             # what made a program, a plugin or a package
aembr verify PKG.pmbr                       # does the package match its own source
```

`--emit-c` and `--emit-ir` print and build nothing. the compiler is `--cc`, else `$CC`, else `cc`. a source file may end in `.embr` or `.aembr`.

### what it compiles

types are `int` (64 bit, wraps), `float`, `str`, `arr<T>`, `map<T>` (also nested), function values `fn(int, str) -> int`, `any` (a value with no fixed type) and, in a plugin, `host`. every parameter and result type is written, or with `--infer` worked out from the first call and the first `return value`. the statements are the ones of the language: `local`, assignment, `if`, `while`, `for` over arrays, ranges and strings, `try`/`catch`, functions, lambdas, `const fn` (one version per argument types), unpacking, `import`. the natives of `embrlib`, `str` and `embrmath` are there once the file imports their plugin, with the VM's names, messages and error kinds. C plugins are called through their `embr_plugin.h` table.

what is out: coroutines, `eval`, computed imports, `embrmeta`, `for k, v in map`, `str_format`, `items`, the random numbers, the file natives, and C++ plugins (they need the interpreter). each is refused with a reason.

### differences from the VM

- `int + - *` and unary `-` wrap around (the VM turns an overflow into a float). `/` is always a float.
- a stack budget (1 MB, `EMBR_STACK_KB` changes it) replaces the call depth limit of 1000, and there is no step or time limit.
- `--fatal-overflow` (programs only): a stack overflow prints its error and stops at once. nothing can catch it and there is no trace. in return a recursive function that raises nothing else needs no error check after its calls.
- a script module's top level variables are the program's own variables (see "several files"); in the VM the importing script gets a copy when it imports.
- `e["trace"]` and `print(e)` work; an uncaught error does not print the source snippet.

### several files

`import "util.embr"` brings in a script module. the file is looked for next to the file that imports it, then in the `EMBR_PATH` folders, then in the current folder. the module runs where the import is, once (importing a file again does nothing), and its names are the program's names, as in the VM. a module may import others, relative to its own folder. an error in a module names the module's file in the stack trace.

in a plugin, only the functions of the file you build are exported; the functions of its modules are used, not exported. `aembr package` puts the modules in the package (they have to be in the folder of the file or below it) and `aembr verify` builds from them. the capabilities of a module (`native` for one with C text) count for the file that imports it.

### aembr only syntax

the VM refuses all of these, so a file that uses them is for aembr.

```embr
fn scale(x: int, by: int = 3) -> int       # a default is a number or a string written out
    return x * by
end

fn bump(&n: int)                            # in-out: the call writes bump(&x) and x is changed
    n = n + 1
end

fn first(v: host) -> int                    # a plugin only: the host's own value, not copied
    r = 0
    c """
        if (embrp_array_len($ctx, $v)) $r = embrp_to_int($ctx, embrp_array_at($ctx, $v, 0));
    """
    return r
end
```

`c """ ... """` is C text for the compiler. `$name` is the C name of a variable of the function, `$$` a dollar sign, `cx` the error context (`rt_raise(cx, "error", 0, "text")` raises), everything in `rt.h` is there. a variable that holds a str, array or map owns one count of it: give it a value with `rt_set_str(&$s, v)` and the like. do not `return` or `goto` out of the block. `c file """ ... """` is C for the whole file (an `#include`, a helper function). a file with C text needs the `native` capability in its `__module__`.

in a plugin, `host` is the type of a parameter or a result. `value: host` is the host's value where it keeps it (a `const EmbrValue*`, read with the `embrp_` calls and `$ctx`), and `-> host` means the C text writes the result into `$out`. a host value is only good during the call, so it can only be passed on to another `host` parameter or named in C text.

### plugins written in aembr

`aembr plugin x.embr -o x.so` exports every top level function whose name does not start with `__`. the name of the plugin is the name of the output file; version, description and capabilities come from the file's `__module__`. parameters may be int, float, str, `any`, arrays and maps (also nested), optional (`b: int = 5`), variadic (`...rest: int`) or `host`. an error reaches the script with its own kind. `tools/aembr/ports` has the C plugins `encoding`, `path`, `csv` and `json` written this way, and a script that checks they print what the C ones print.

### measuring

`aembr run --stats FILE` prints how often the program retained, released, allocated, checked an error flag and so on when it ends. `tools/aembr/STATS.md` has the counters and the numbers, and `tests/aembr_stats_smoke.sh` keeps budgets on a few of them.

### for maintainers

`tools/aembr/DESIGN.md` in the source describes the pipeline, the runtime layout, the library written in aembr (`tools/aembr/std`) and how to add a native.
