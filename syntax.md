# 3. syntax

blocks end with the **`end`** keyword (like lua), not braces. `{ }` is only used for map literals. `if`, `while`, `for`, block-form `fn` and `try/catch` all close with `end`.

### statements

**Assignment**
```
x = 5
arr[0] = "hi"
x += 1        # desugars to x = x + 1; LHS must be a bare variable name
```

**Multi-assign** (unpack into *existing* names)
```
a, b, c = [1, 2, 3]
```

**`local` declarations**, three forms:
```
local x = 5                      # untyped
local int x = 5                  # typed: "type name" word order
local x = 5                      # no type needed: a plain assignment takes its type from the value
local a, b = [1, 2]               # unpack, both untyped
local int a, str b = [1, "x"]     # unpack, per-name types
local [a, b, c] = [1, 2, 3]        # bracketed unpack, one shared type for the group
```
a `local` at a module's own top level is left out of what `import` exports to the caller (see the [module system](module-system)).

**Function statement**
```embr-run
import "embrlib"
fn add(a, b)
    return a + b
end

fn add(a: int, b: int) -> int      # optional param/return type annotations
    return a + b
end

fn variadic(first, ...rest)        # variadic must be last; collects into an array
    return len(rest)
end
print(add(1, 2))
print(variadic(1, 2, 3))
```
```output
3
2
```

**optional and in-out parameters** (aembr only): in a function that aembr compiles, a typed parameter can have a default, `fn f(a: int, b: int = 5)`, a number or a string written out, and only after the parameters without one. a call may leave those out. a parameter written `&n: int` is changed where the caller keeps it, and the call writes `f(&x)` with a variable. a function value cannot have either, a function written inside another cannot use the in-out parameter of the outer one, and an exported plugin function can have defaults but not in-out parameters. `embr` refuses both with an error when the file is compiled.

**host values** (aembr plugins only): `fn f(v: host) -> host` takes the host's own value without copying it and gives a result that C text writes straight into the host. a `host` parameter is only good during the call, so it can only be passed on to another `host` parameter or named in C text, where `$v` is a `const EmbrValue*`, `$ctx` the host handle for the `embrp_` calls and `$out` the result slot of a function written `-> host`. it cannot be kept in a variable, array, closure or global, or used in an expression. `host` is not allowed in a program, in a function value, as a result of a `const fn` (it may take one, and use `$out` when it is called from a function that has `-> host`), as an optional parameter, or as the type of a variable or an element. `embr` refuses a function that uses it.

**Function-assign sugar** (single-expression body)
```
square(x) = x * x
```
a function written like this is also written out at its calls, so a small helper in a hot loop costs no call:
```embr-run
sq(x) = x * x
hyp(a, b) = sq(a) + sq(b)

local total = 0
for i in [1, 2, 3]
    total += sq(i)
end
print(total, hyp(3, 4))
local f = sq
print(f(5))
```
```output
14 25
25
```
what to know:

- the function is still defined as a variable, so it can be passed around, called through another name and replaced. only a call that names it directly, in the same file and after the declaration, is written out. a call through a copy, or from another file, is an ordinary call.
- each argument is worked out once, left to right, as in an ordinary call. a parameter with a written type is checked when the call runs.
- it only happens for a top-level function with plain parameters (no `...`, optional ones or `arr<T>`), no return type, no function value or `&` argument inside, and an expression of up to 40 nodes. anything else is an ordinary function, with no error.
- the name must be bound once in the whole file. if the file also assigns it, or uses it as a parameter or variable anywhere, or the expression reads a name that some function or block binds, those calls stay ordinary ones, so the answer is the same as without it.
- a function that calls itself is written out once, the inner call is an ordinary call. an error inside the expression shows the line of the expression, and the call does not appear in the stack trace.

**`const`** names a value that is worked out when the script is compiled:
```embr-run
const WIDTH = 8
const AREA = WIDTH * 2 + 1
const TITLE = "grid " + "demo"
print(TITLE, WIDTH * AREA)
```
```output
grid demo 136
```
a const is made of numbers, strings, other consts, `+ - * / %`, the bit operators on ints, comparisons, `!`, `and` and `or`, and calls of **pure** plugin functions with constant arguments. a pure function gives the same answer for the same arguments and changes nothing: `len`, `str`, `type`, the `str_*`, `math_*` (not the random ones), `unicode_*`, encoding and path string functions. its plugin has to be imported at the top of the file, so it is there when the file is compiled. anything else (a variable, another call, an int too big to fit, a division by zero) is a compile error that says why: "not a constant: 'math_random' is not a pure native, so a const can't call it". it goes at the top level of a file.

```embr-run
import "embrlib"
import "str"
const LABEL = str_upper("total") + ": " + str(len("abcd") * 2)
print(LABEL)
```
```output
TOTAL: 8
```

- every use of the name after the declaration is replaced by the value. so is any other expression made only of constants (`2 * 3 + 4` is the number `10`), const or not.
- the name is still a variable at run time (other files that import this one can read it), and its type is the type of its value. assigning to it is an error (`embr check` says so too).
- the use is only replaced when the name is bound once in the whole file. if a function or block also uses it as a parameter or variable, those uses stay variable reads, so the answer is the same as without `const`.
- a call of a pure function is only worked out inside a `const`. the same call anywhere else runs when the script runs, as usual.

**`const fn`** is a function the compiler copies into each call of it, with any statements in it:
```embr-run
const fn clamp(v, lo, hi)
    if v < lo
        return lo
    elif v > hi
        return hi
    end
    return v
end
print(clamp(15, 0, 10), clamp(-3, 0, 10), clamp(clamp(7, 0, 5), 2, 4))
```
```output
10 0 4
```
it is a template, not a call:

- the parameters and every name the body makes (locals, loop variables) are hidden local variables of the place it is copied to, so they never clash with the caller's names. each argument is worked out once, left to right.
- a `return` jumps to the end of the copy, from inside blocks and loops too. falling off the end gives `0`, as a function does.
- there is no frame of its own: no call depth, no line in the stack trace, and an error inside shows the line in the body.
- it may hold `local`, assignments, `if`, `while`, `for`, `break`, `continue`, `return` and calls. it may not hold `try`, `import`, a nested function, a function value or a `&` argument, a `local` that unpacks, or a `const`. these are errors where it is declared, and so are a return type and `...`, optional or `arr<T>` parameters.
- it can only change its own parameters and locals (`total += 1` yes, `some_global = 1` no, and neither does `list[i] = v` on a name it did not make).
- it has to be at the top level of a file, and a body longer than about 150 nodes is an ordinary function. the same rules as for `name(x) = expr` decide whether a call is copied: the name must be bound once in the whole file, and the body must not read a name that some function or block binds. a call that is not copied (an argument count that does not match, a call from inside itself, a call through another variable or from another file) is an ordinary call of the same function, which is defined as usual.

**`if` / `elif` / `else` / `end`**
```embr-run
x = 2
if x == 1
    print("a")
elif x == 2
    print("b")
else
    print("d")
end
```
```output
b
```
(an `elif` chain is turned into nested `IfStmt`s that share one closing `end`.)

**`while` / `break` / `continue`**
```embr-run
i = 0
while i < 10
    if i == 5
        break
    end
    i += 1
end
print(i)
```
```output
5
```
`break` or `continue` outside a loop, or reaching across a `fn`/lambda boundary, is a **parse-time** error.

**`for ... in ...`** takes one variable (array or string elements) or two (map key, value):
```embr-run
for x in [1, 2, 3]
    print(x)
end

for k, v in {"a": 1}
    print(k)
    print(v)
end
```
```output
1
2
3
a
1
```

**`return expr`** always needs a value (there is no bare `return`). a `return` at the top level (outside any `fn`), even inside a top-level `if`/`while`, ends the script (or module) quietly.

**`try` / `catch` / `end`**
```embr-run
import "embrlib"
try
    error("boom")
catch e
    print(e["message"])   # {"message":..., "kind":..., "line":..., "trace":[...]}
end
```
```output
boom
```
`e` only exists inside the `catch` block. what's in it is explained in [error handling](error-handling).

**`import <expr>`**: the path is a full **expression**, worked out at runtime, not just a string literal:
```
import "embrlib"
import "plugins/" + name
```

**Bare expression statement**: any expression used as a statement (usually a call).

**const import**: `const import "path/to/file.embr"` puts the statements of another file here, as if they were written in place. it is the `#include` of embr: the file is read when the script is read (not when it runs), the path is relative to the file that has the `const import`, and it has to be a string written out (not computed). it works at the top level and inside functions and blocks, and a file can include others (a file that includes itself, or more than 16 deep, is an error). errors and line numbers inside the included statements point at the `const import` line. the compile cache (`--cache-dir`) notices when an included file changes.

`const c import "path/to/file.c"` reads the file as text and makes it a C text statement (see below), as if it was written between `c """` and `"""`. `embr` refuses it like any C text. in aembr the C compiler's messages name the file and its own line numbers.

`c file """ ... """` is C text for the whole C file instead of a block: a header, a helper function, a table. it has to be at the top level, it goes before everything aembr writes, and nothing in it is replaced. `const c file import "path/to/file.h"` reads it from a file. with these, a plugin can be written in aembr and do its work in C (`aembr plugin`).

**C text** (for aembr): `c` and then text between three double quotes, as a statement of its own, in a function or at the top level:

```
fn add3(n: int) -> int
    r = 0
    c """
        $r = $n + 3;
    """
    return r
end
```

aembr, the compiler, puts the text into the C program it writes, in place and inside its own braces. `embr` cannot run it: a file with a `c` block is refused with an error when it is compiled. the text is not escaped, it ends at the next three quotes. `$name` is the C name of a variable of the function (or of the top level), and `$$` is a dollar sign. the text counts as native code: a file that has it needs the `native` capability, and `--deny-caps=native` refuses it. see `tools/aembr/DESIGN.md` in the source for what the C text may use.

### expressions

kinds: `Number, Int, String, Var, Unary, Binary, Call, Array, Map, Index,
Lambda, And, Or`.

precedence, low to high (the parser is a pratt / precedence-climbing one):
1. `or`
2. `and`
3. comparisons `== != > < >= <=`
4. bitwise or `|`
5. bitwise xor `^`
6. bitwise and `&`
7. shifts `<< >>`
8. additive `+ -`
9. multiplicative `* / %`

all binary operators except `and`/`or` are left-associative. unary prefix `-`, `!` and `~` bind tighter than any binary operator.

**bit operators.** `&`, `|`, `^`, `<<`, `>>` and the prefix `~` work on **ints** (64 bit, two's complement) and give an int. a float, a string or any other value is an error, and so is a shift count outside 0 to 63. `<<` wraps (`1 << 63` is the smallest int, it does not turn into a float the way `*` does), `>>` keeps the sign (`-16 >> 2` is `-4`). they bind tighter than a comparison, as in Python and unlike C, so `x & 1 == 0` is `(x & 1) == 0`. the type checker refuses a float or a string where it can see one, and leaves a `num` (which might be an int) to the run time. a typed pointer can take part through `__<tag>_band`, `bor`, `bxor`, `shl`, `shr` and `bnot`, see [the type system](type-system). the results of `==`, `<`, `!` and the like are the ints `1` and `0`, so `(a == b) << 2` works and `flags | (x > 3)` too.
```embr-run
import "embrlib"
flags = (1 << 0) | (1 << 5)
print(flags, flags & 32 == 32, ~flags, -16 >> 2)
print(2 + 3 << 1, 1 | 2 & 3)
```
```output
33 1 -34 -4
10 3
```
`>>` is lexed as two `>`, because `arr<arr<int>>` has to close two types. a `>` right after a `>` where an operator is expected is a shift, whatever sits between them, and `embr fmt` writes them together.

**ranges.** `[a...b]` and `[a, b...c]` are arrays of whole numbers written as a range, with the **end included**: `[0...5]` is `[0, 1, 2, 3, 4, 5]`, and `[0, 2...10]` steps by the difference of the first two numbers, `[0, 2, 4, 6, 8, 10]`. going down needs a step (`[10, 8...0]`; `[5...0]` is empty, and so is a range whose end is on the wrong side). the numbers can be any expressions that give whole numbers (`[0...len(a) - 1]`). equal first two numbers (a step of zero) or a fraction is an error.

a range is a real array, but it does not build its elements until something needs the list. a `for` loop over it, `len`, and `r[i]` work from the three numbers it is made of, so `for i in [0...1000000000]` takes no memory and `r = [0...100000000000]` is fine as long as only those are used. changing it (`r[0] = 1`, `push`) or anything else that needs the list builds it, and a range with more than 268 million elements refuses to (an error you can catch). `range(a, b)` from embrlib is a range too when its arguments are whole numbers, but its end is not included.

**Postfix chain**: call, index and dot access all work on any primary expression and can be chained:
```
obj.method(1, 2)[0]
```
`a.b` is just sugar for `a["b"]`. the parser turns it into an `IndexExpr` with a string-literal key, so there is no separate method or attribute idea, `a.b` and `a["b"]` give the same tree.

**Array literal**
```
[1, 2, 3]        # trailing comma tolerated
```

**Map literal**
```
{x: 1, "y": 2}    # bare identifier key is sugar for a string key: {x: 1} == {"x": 1}
```

**Lambda** (an anonymous function written as an expression)
```embr-run
make_adder = fn(n)
    return fn(x) return x + n end
end
print(make_adder(2)(3))
```
```output
5
```

**Grouping**: `(expr)`.

**in-out arguments (`&`)**: a few natives change a variable instead of returning a new value. you pass the variable as `&name`, which hands the function the variable itself and not a copy of what's in it:

```embr-run
import "embrlib"
list = [1, 2]
copy = list
append(&list, 3)
print(list)
print(copy)
grid = [[1], [2]]
append(&grid[1], 9)
print(grid)
```
```output
[1, 2, 3]
[1, 2]
[[1], [2, 9]]
```

`&` takes a variable or an element of one (`&a`, `&a[i]`, `&a["k"][0]`) and only works as a direct argument of a call. it is not a value: you can't store it, return it or pass it on. the callee has to be a native with an in-out parameter in that position (`append`, `insert`, `remove_at`, `remove_last`, `remove_key`). leaving the `&` off, or adding it where the parameter isn't in-out, is an error. an element has to exist already (`&a[10]` on a short array raises). `b = a` still copies, so a change through `&a` never shows up in `b`.

### sandbox mode (`--sandbox`, `--deny-caps`, `--allow-plugins`, `--no-plugins`)

for running scripts you don't fully trust (configs, embedded scripting). every plugin says which **capabilities** it needs, and the host says which it denies. the capabilities are `filesystem`, `network`, `process` (starting programs, exiting), `env` (environment variables, the working folder), `threads` and `native` (loading foreign code). `embr plugins` lists what each installed plugin needs.

| flag | effect |
|---|---|
| `--sandbox` | deny every capability: a plugin that needs any of them is refused, whatever its name. that leaves `embrlib str unicode json csv encoding regex embrmath table vec time path random embrmeta embrtypes gc coroutine`, and embrlib's file natives (`load_file`, `write_file`, `append_file`) are turned off |
| `--deny-caps=a,b` | deny just these, for example `--deny-caps=network` keeps files and processes but refuses `http`. denying `filesystem` also turns embrlib's file natives off. plugins load only from the places the host controls, like `--sandbox` |
| `--require-signed` | does not restrict anything by itself: it refuses a [package](package-format) that is not signed by a key you trust (`embr trust`), whatever else is allowed |
| `--allow-plugins=a,b` | exactly this list of names (embrlib's file natives stay on, unless combined with `--sandbox`/`--no-plugins`). combine it with `--deny-caps` to also check capabilities |
| `--no-plugins` | no plugin may be imported at all (only the core language and the CLI's own `print`/`ast`/`lex`) |

a plugin is checked **before any of its code runs**: embr reads the description the plugin exports, and refuses it if it needs a denied capability. a C++ plugin that does not describe itself cannot be checked, so a host that denies any capability refuses it too. a plugin built with another compiler or standard library than embr is refused with a message that names both.

the check happens in **one place**, `importNativePlugin()` (`core/module.h`), which every backend calls. a denied import raises a normal, catchable error (`plugin "os" is not allowed in this sandbox: it needs process, env`).
these side doors are closed, and `tests/sandbox_smoke.sh` covers each one (it also checks, by mutation, that the tests fail when the check is bypassed):

- **only bare names** are accepted (`import "./json"`, `"../plugins/os"`, `"/tmp/x/json"` and `"json.so"` are refused), so a script can't choose *which file* gets loaded
- **trusted locations only**: a restricted policy loads from the executable's directory and `EMBR_PATH` (both under the host's control). it never searches the script's directory or the cwd, where someone could have planted a library with the same name
- **script modules** (`import "x.embr"`, `load_module`) run under the same policy, so a module can't import a denied plugin. a module is also checked **before it runs**: embr reads its `__module__` and the plugins and modules it imports, and refuses one that needs a denied capability (`module "pkg" is not allowed in this sandbox: it needs network`), so none of its code runs. see [module system](module-system). a computed import (`import some_variable`) can't be read ahead of time, so it is caught at the import itself
- **worker threads**: `parallel` and `async` copy the spawning script's policy into every worker `Interpreter` (and the async pool's cached workers are keyed by policy), so a script can't escape by spawning one
- **embrlib file access** is refused under `--sandbox` or `--deny-caps=filesystem` (embrlib needs no capability, but its three file functions use `filesystem` when it is allowed, and can otherwise read and write any file)

embedders use the same mechanism: set `interp.pluginPolicy` (`PluginPolicy` in `core/registry.h`) before running code.

**what this is not.** it is an *import allow-list*, not a full sandbox. there is **no CPU, memory or time limit** (`while 1 end` runs forever, a doubling string eats all the memory). allowed plugins can do anything they can do (`time_sleep`, `embrmeta` can redefine builtins, `gc`, `coroutine`), and a bug in a native plugin is a bug in the host process. use it to keep a config or script away from files, processes, the network and foreign code, not as a container.

### `embr test`

`embr test [--filter=TEXT] [PATH...]` runs script tests. `PATH` is a file or a directory (searched recursively for `test_*.embr` and `*_test.embr`, default `.`). each file is loaded into a **fresh** interpreter on the selected backend (`--backend=NAME`, sandbox flags apply). then every top-level function named `test_*` (only the ones containing `TEXT`, if you gave one) is called **on its own, in name order, inside its own try/catch**, so one failure never stops the rest. an optional `setup()` runs before each test and `teardown()` after it (also after a failed test). a file that fails to parse, or whose top level raises, counts as one failed test ("while loading"). the output is one `PASS`/`FAIL` line per test (a failure shows the error message and its call trace, see [error handling](error-handling)) and a `N passed, M failed` summary. exit status: `0` all passed, `1` any failure, `2` nothing to run or a bad path. the assertion helpers are in [`testing.embr`](module-testing-embr).

### `embr check`

`embr check FILE...` lexes, parses, type checks and (when the VM is compiled in) compiles each file **without running it**. a plugin the file imports by a literal name (`import "json"`) is loaded so calls to its functions are type checked like `embr FILE` does, but only from next to `embr` and `EMBR_PATH` (the same places `--sandbox` uses), never the file's own folder. a plugin that is only found there is not loaded, and calls to it are not checked. the parser recovers after an error, so several can be reported per file. each one is a plain-text line `file:line:col: kind: message`, made for editors and CI. exit status: `0` all files clean, `1` at least one error or unreadable file, `2` usage.
from C++ you get the same list from `Parser::collectErrors(std::vector<EmbrError>*)`.

### `embr fmt`

`embr fmt [--check] [--stdout] [--indent=N] FILE...` rewrites each file in place with consistent indentation (4 spaces per level by default) and spacing. it works on the token stream, so comments are kept, and it keeps the line breaks you wrote: it never joins, splits or wraps lines. runs of blank lines become one. a run of two or more `name = value` lines that you lined up on the `=` (same indent, the `=` in one column) stays lined up; everywhere else an operator gets one space. before writing, it lexes its own output and compares tokens and comments with the input, and if they differ it reports an error and leaves the file alone. `--check` writes nothing and lists the files that would change, `--stdout` prints instead of writing. exit status: `0` nothing to change (or written), `1` `--check` found files to change, `2` usage, an unreadable file, or a file that does not lex.

### `embr lsp`

`embr lsp` is a language server on stdin/stdout (JSON-RPC with `Content-Length` framing). it supports `initialize`, `shutdown`/`exit`, and full-text document sync (`didOpen`, `didChange`, `didClose`), and answers each change with `textDocument/publishDiagnostics` carrying the same errors `embr check` finds. columns are converted from bytes to UTF-16 units, as the protocol wants. other requests get `method not found`.

it also answers questions about names:

- `textDocument/definition`: where a name is made. this follows the scoping rules (see [scoping and closures](scoping-and-closures)): a `local` belongs to its block, a plain `x = 1` inside a function assigns an `x` that an enclosing function or the top level already has, and otherwise makes a name for that function, and a function can call one defined further down the file.
- `textDocument/references`: every place in the file the same thing is used. a `local total` inside a function is not the top-level `total`, a plain `total = 9` there is (it assigns the global that exists).
- `textDocument/rename` (and `prepareRename`): renames a name made in this file, everywhere it is used in this file. it refuses a builtin, a keyword, a name that is already used where the renamed one is seen (that would change what the code means), and any rename while the file has errors. a file that imports this one keeps the old name.
- `textDocument/hover`: a function's signature (`fn add(a: int, b) -> int`), a parameter with its type, or the line that makes a variable. for a builtin, a function from an imported plugin or one from an imported script module it shows the signature and where it comes from (`builtin`, `plugin json`, `from util.embr`).
- `textDocument/completion`: the names you can use at the cursor, the builtins, the functions of each plugin the file imports by a literal name, the names of imported script modules, and the keywords. nothing is offered after a `.` (that is a map key). while a function does not parse, its names come from the last version of the file that did.
- `textDocument/documentSymbol`: the outline, top-level functions (with the functions inside them) and top-level names.

to list a plugin's functions the server loads it, but only from the trusted places `--sandbox` uses (next to the `embr` binary and `EMBR_PATH`), never from the file's folder or the current directory. no script code runs.

### parser limits

weird input has to give a parser error, never a native stack overflow (that kills the process and can't be caught). there are two hard limits, both far above real code and far below where a default 8 MB stack gives out (`tools/fuzz` found segfaults at around 20k–50k levels):

- **nesting ≤ 2500** recursive parse calls at once (`stmt`/`expr`/`unary`, which is roughly 800–1200 levels of parentheses, nested blocks or unary prefixes): `nesting too deep`.
- **expression height ≤ 4000** (`Expr::depth`, set on every compound node): a chain like `1+1+...` or `a[0][0]...` of more than about 4000 links raises `expression too deeply nested
  or too long`.

after a parse error the parser resynchronizes and carries on (and resets its loop-depth bookkeeping), so one bad statement doesn't hide the rest.

### type annotation syntax

`: typename` after a parameter or local name, and `-> typename` after a parameter list. valid type names (`TypeSet::fromName`):

| name(s)              | matches                    |
|-----------------------|-----------------------------|
| `num` / `number`      | `Number` or `Int`           |
| `float` / `double`    | `Number` only                |
| `int` / `integer`     | `Int` only                   |
| `str` / `string`      | `String`                     |
| `arr` / `array`       | `Array`                      |
| `map`                 | `Map`                        |
| `fn` / `func` / `function` | `Callable`               |
| `ptr` / `pointer`     | `Pointer`                     |
| `any`                 | anything                     |

`arr` and `map` can say what they hold, in angle brackets: `arr<int>`, `map<str>`, `arr<arr<float>>` (see the [type system](type-system), element types). only `arr` and `map` take one, and the closing `>` must not touch an `=`, because `>=` is one token.

a function value has a type of its own, written like a function without names or a body: `fn(int, str) -> int` is a function that takes an int and a str and gives an int. it goes wherever a type does: `f: fn(int) -> int` for a parameter, `-> fn() -> int` for a result, `local fn(int, int) -> int add = ...`, `arr<fn(int) -> int>` for an element. only types are written, no parameter names. the result is optional: `fn(int)` is a function whose result is not checked. a result that is itself a function reads to the right, so `fn(int) -> fn(int) -> int` returns a function. the bare `fn` (or `func`) still means any function. see the [type system](type-system), function types.

