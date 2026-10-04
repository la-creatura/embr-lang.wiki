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
local auto x = 5                 # type inferred from the initial value, then enforced
local a, b = [1, 2]               # unpack, both untyped
local int a, str b = [1, "x"]     # unpack, per-name types
local [a, b, c] = [1, 2, 3]        # bracketed unpack, one shared type/auto for the group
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

**`return expr`** always needs a value (there is no bare `return`). a `return` at the top level (outside any `fn`), even inside a top-level `if`/`while`, ends the script (or module) quietly on both backends.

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

### expressions

kinds: `Number, Int, String, Var, Unary, Binary, Call, Array, Map, Index,
Lambda, And, Or`.

precedence, low to high (the parser is a pratt / precedence-climbing one):
1. `or`
2. `and`
3. comparisons `== != > < >= <=`
4. additive `+ -`
5. multiplicative `* / %`

all binary operators except `and`/`or` are left-associative. unary prefix `-` and `!` bind tighter than any binary operator.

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

### sandbox mode (`--sandbox`, `--allow-plugins`, `--no-plugins`)

a plugin import allow-list, for running scripts you don't fully trust (configs, embedded scripting):

| flag | effect |
|---|---|
| `--sandbox` | allow only the plugins that cannot reach the outside world - `embrlib str unicode json csv encoding regex embrmath table time path random embrmeta embrtypes gc coroutine` - and turn off embrlib's file natives (`load_file`, `write_file`, `append_file`). Denied: `os fs http ffi parallel async` |
| `--allow-plugins=a,b` | exactly this list (embrlib's file natives stay on, unless combined with `--sandbox`/`--no-plugins`) |
| `--no-plugins` | no plugin may be imported at all (only the core language and the CLI's own `print`/`ast`/`lex`) |

the check happens in **one place**, `importNativePlugin()` (`core/module.h`), which both backends call. a denied import raises a normal, catchable error (`plugin "os" is not allowed in this sandbox (allowed: ...)`).
these side doors are closed, and `tests/sandbox_smoke.sh` covers each one (it also checks, by mutation, that the tests fail when the check is bypassed):

- **only bare names** are accepted (`import "./json"`, `"../plugins/os"`, `"/tmp/x/json"` and `"json.so"` are refused), so a script can't choose *which file* gets loaded
- **trusted locations only**: a restricted policy loads from the executable's directory and `EMBR_PATH` (both under the host's control). it never searches the script's directory or the cwd, where someone could have planted a library with the same name
- **script modules** (`import "x.embr"`, `load_module`) run under the same policy, so a module can't import a denied plugin
- **worker threads**: `parallel` and `async` copy the spawning script's policy into every worker `Interpreter` (and the async pool's cached workers are keyed by policy), so a script can't escape by spawning one
- **embrlib file access** is refused under `--sandbox` (embrlib counts as a "pure" plugin, but it can otherwise read and write any file)

embedders use the same mechanism: set `interp.pluginPolicy` (`PluginPolicy` in `core/registry.h`) before running code.

**what this is not.** it is an *import allow-list*, not a full sandbox. there is **no CPU, memory or time limit** (`while 1 end` runs forever, a doubling string eats all the memory). allowed plugins can do anything they can do (`time_sleep`, `embrmeta` can redefine builtins, `gc`, `coroutine`), and a bug in a native plugin is a bug in the host process. use it to keep a config or script away from files, processes, the network and foreign code, not as a container.

### `embr test`

`embr test [--filter=TEXT] [PATH...]` runs script tests. `PATH` is a file or a directory (searched recursively for `test_*.embr` and `*_test.embr`, default `.`). each file is loaded into a **fresh** interpreter on the selected backend (`--vm`, sandbox flags apply). then every top-level function named `test_*` (only the ones containing `TEXT`, if you gave one) is called **on its own, in name order, inside its own try/catch**, so one failure never stops the rest. an optional `setup()` runs before each test and `teardown()` after it (also after a failed test). a file that fails to parse, or whose top level raises, counts as one failed test ("while loading"). the output is one `PASS`/`FAIL` line per test (a failure shows the error message and its call trace, see [error handling](error-handling)) and a `N passed, M failed` summary. exit status: `0` all passed, `1` any failure, `2` nothing to run or a bad path. the assertion helpers are in [`testing.embr`](module-testing-embr).

### `embr check`

`embr check FILE...` lexes, parses and (when the VM is compiled in) compiles each file **without running it and without loading plugins** (imports are not resolved). the parser recovers after an error, so several can be reported per file. each one is a plain-text line `file:line:col: kind: message`, made for editors and CI. exit status: `0` all files clean, `1` at least one error or unreadable file, `2` usage.
from C++ you get the same list from `Parser::collectErrors(std::vector<EmbrError>*)`.

### `embr fmt`

`embr fmt [--check] [--stdout] [--indent=N] FILE...` rewrites each file in place with consistent indentation (4 spaces per level by default) and spacing. it works on the token stream, so comments are kept, and it keeps the line breaks you wrote: it never joins, splits or wraps lines. runs of blank lines become one. before writing, it lexes its own output and compares tokens and comments with the input, and if they differ it reports an error and leaves the file alone. `--check` writes nothing and lists the files that would change, `--stdout` prints instead of writing. exit status: `0` nothing to change (or written), `1` `--check` found files to change, `2` usage, an unreadable file, or a file that does not lex.

### `embr lsp`

`embr lsp` is a language server on stdin/stdout (JSON-RPC with `Content-Length` framing). it supports `initialize`, `shutdown`/`exit`, and full-text document sync (`didOpen`, `didChange`, `didClose`), and answers each change with `textDocument/publishDiagnostics` carrying the same errors `embr check` finds. columns are converted from bytes to UTF-16 units, as the protocol wants. other requests get `method not found`. hover and go-to-definition are not implemented.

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
