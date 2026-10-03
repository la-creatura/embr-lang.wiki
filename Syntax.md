# 3. Syntax

Blocks are delimited by the **`end`** keyword (Lua-style), not braces —
`{ }` is reserved entirely for map literals. `if`, `while`, `for`, block-form
`fn`, and `try/catch` all close with `end`.

### Statements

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

**`local` declarations** — three forms:
```
local x = 5                      # untyped
local int x = 5                  # typed: "type name" word order
local auto x = 5                 # type inferred from the initial value, then enforced
local a, b = [1, 2]               # unpack, both untyped
local int a, str b = [1, "x"]     # unpack, per-name types
local [a, b, c] = [1, 2, 3]        # bracketed unpack, one shared type/auto for the group
```
A `local` declared at a module's own top level is excluded from what
`import` exports to the caller (see §7).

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

**Function-assign sugar** (single-expression body)
```
square(x) = x * x
```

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
(An `elif` chain desugars to nested `IfStmt`s sharing one closing `end`.)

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
`break`/`continue` outside a loop, or reaching across a `fn`/lambda
boundary, is a **parse-time** error.

**`for ... in ...`** — one variable (array/string elements) or two
(map key,value):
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

**`return expr`** — always requires a value expression (no bare `return`). A `return` at
the top level (outside any `fn`), including inside a top-level `if`/`while`, ends the
script (or module) quietly on both backends.

**`try` / `catch` / `end`**
```embr-run
import "embrlib"
try
    error("boom")
catch e
    print(e["message"])   # {"message":..., "kind":..., "line":..., "trace":[...]} -- see §6
end
```
```output
boom
```
`e` is bound only for the duration of the `catch` block.

**`import <expr>`** — the path is a full **expression**, evaluated at
runtime, not just a string literal:
```
import "embrlib"
import "plugins/" + name
```

**Bare expression statement** — any expression used as a statement
(typically a call).

### Expressions

Kinds: `Number, Int, String, Var, Unary, Binary, Call, Array, Map, Index,
Lambda, And, Or`.

Precedence, low to high (Pratt/precedence-climbing parser):
1. `or`
2. `and`
3. comparisons `== != > < >= <=`
4. additive `+ -`
5. multiplicative `* / %`

All binary operators except `and`/`or` are left-associative. Unary prefix
`-` and `!` bind tighter than any binary operator.

**Postfix chain** — call, index, and dot access all apply to any primary
expression and can be chained:
```
obj.method(1, 2)[0]
```
`a.b` is pure sugar for `a["b"]`, desugared **at parse time** into an
`IndexExpr` with a string-literal key — there is no separate
method/attribute concept; `a.b` and `a["b"]` produce identical ASTs.

**Array literal**
```
[1, 2, 3]        # trailing comma tolerated
```

**Map literal**
```
{x: 1, "y": 2}    # bare identifier key is sugar for a string key: {x: 1} == {"x": 1}
```

**Lambda** (expression-position anonymous function)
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

### Sandbox mode (`--sandbox`, `--allow-plugins`, `--no-plugins`)

A plugin import allow-list for running scripts you don't fully trust (configs, embedded scripting):

| Flag | Effect |
|---|---|
| `--sandbox` | allow only the plugins that cannot reach the outside world — `embrlib str unicode json csv encoding regex embrmath table time path random embrmeta embrtypes gc coroutine` — and turn off embrlib's file natives (`load_file`, `write_file`, `append_file`). Denied: `os fs http ffi parallel async` |
| `--allow-plugins=a,b` | exactly this list (embrlib's file natives stay on, unless combined with `--sandbox`/`--no-plugins`) |
| `--no-plugins` | no plugin may be imported at all (only the core language and the CLI's own `print`/`ast`/`lex`) |

Enforcement is in **one place**, `importNativePlugin()` (`core/module.h`), which both backends call. A
denied import raises a normal, catchable error (`plugin "os" is not allowed in this sandbox (allowed: ...)`).
Side doors that are closed, each covered by `tests/sandbox_smoke.sh` (which also checks, by mutation, that the
tests fail when the check is bypassed):

- **only bare names** are accepted (`import "./json"`, `"../plugins/os"`, `"/tmp/x/json"`, `"json.so"` are refused),
  so a script can't choose *which file* gets loaded;
- **trusted locations only**: a restricted policy loads from the executable's directory and `EMBR_PATH` (both
  under the host's control) and never searches the script's directory or the cwd, where a same-named
  library could have been planted;
- **script modules** (`import "x.embr"`, `load_module`) run under the same policy, so a module cannot import a denied plugin;
- **worker threads**: `parallel` and `async` copy the spawning script's policy into every worker `Interpreter`
  (and the async pool's cached workers are keyed by policy), so a script can't escape by spawning one;
- **embrlib file access** is refused under `--sandbox` (it is a "pure" plugin that otherwise reads and writes any file).

Embedders use the same mechanism: set `interp.pluginPolicy` (`PluginPolicy` in `core/registry.h`) before running code.

**What this is not.** It is an *import allow-list*, not a full sandbox. There is **no CPU, memory or time limit**
(`while 1 end` runs forever; a doubling string exhausts memory — see the resource-limits card), allowed plugins
can do anything they can do (`time_sleep`, `embrmeta` can redefine builtins, `gc`, `coroutine`), and a native
plugin bug is a bug in the host process. Treat it as a way to keep a config/script away from files, processes,
the network and foreign code, not as a container.

### `embr test`

`embr test [--filter=TEXT] [PATH...]` runs script tests. `PATH` is a file or a directory (searched
recursively for `test_*.embr` and `*_test.embr`; default `.`). Each file is loaded into a **fresh**
interpreter on the selected backend (`--vm`; sandbox flags apply), then every top-level function named
`test_*` (optionally only those containing `TEXT`) is called **individually, in name order, inside its own
try/catch**, so one failure never stops the rest. An optional `setup()` runs before each test and
`teardown()` after it (also after a failed test). A file that fails to parse, or whose top level raises, counts as
one failed test ("while loading"). Output is one `PASS`/`FAIL` line per test — a failure shows the error message and
its call-stack trace (§6) — and a `N passed, M failed` summary. Exit status: `0` all passed, `1` any failure, `2`
nothing to run or bad path. Assertion helpers are in `modules/testing.embr` (§11).

### `embr check`

`embr check FILE...` lexes, parses and (when the VM is compiled in) compiles each file **without running
it and without loading plugins** (imports are not resolved). The parser recovers after an error, so
several can be reported per file; each is one plain-text line `file:line:col: kind: message`, meant for
editors and CI. Exit status: `0` all files clean, `1` at least one error or unreadable file, `2` usage.
Programmatic users get the same list from `Parser::collectErrors(std::vector<EmbrError>*)`.

### `embr fmt`

`embr fmt [--check] [--stdout] [--indent=N] FILE...` rewrites each file in place with consistent
indentation (4 spaces per level by default) and spacing. It works on the token stream, so comments are
kept, and it keeps the line breaks you wrote: it never joins, splits or wraps lines. Runs of blank lines
become one. Before writing, it lexes its own output and compares tokens and comments with the input; if
they differ it reports an error and leaves the file alone. `--check` writes nothing and lists the files
that would change; `--stdout` prints instead of writing. Exit status: `0` nothing to change (or written),
`1` `--check` found files to change, `2` usage, unreadable file or a file that does not lex.

### `embr lsp`

`embr lsp` is a language server on stdin/stdout (JSON-RPC with `Content-Length` framing). It supports
`initialize`, `shutdown`/`exit`, and full-text document sync (`didOpen`, `didChange`, `didClose`), and
answers each change with `textDocument/publishDiagnostics` carrying the same errors `embr check` finds.
Columns are converted from bytes to UTF-16 units as the protocol requires. Other requests get
`method not found`; hover and go-to-definition are not implemented.

### Parser limits

Pathological input must produce a parser error, never a native stack overflow (an
uncatchable process kill). Two hard limits, both far above real code and far below where a
default 8 MB stack gives out (found by `tools/fuzz`, which segfaulted at ~20k–50k levels):

- **nesting ≤ 2500** simultaneous recursive parse calls (`stmt`/`expr`/`unary` — roughly
  800–1200 levels of parentheses, nested blocks, or unary prefixes): `nesting too deep`.
- **expression height ≤ 4000** (`Expr::depth`, set on every compound node): a chain like
  `1+1+...` or `a[0][0]...` of more than ~4000 links raises `expression too deeply nested
  or too long`.

After a parse error the parser resynchronizes and continues (and resets its loop-depth
bookkeeping), so one bad statement doesn't hide the rest.

### Type annotation syntax

`: typename` after a parameter/local name; `-> typename` after a parameter
list. Valid type names (`TypeSet::fromName`):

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
