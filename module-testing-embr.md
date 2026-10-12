# `testing.embr` - assertions for `embr test`

> script module; `import "testing.embr"`. Part of the [script modules](script-modules).

**capabilities.** needs none. declared in its `__module__`, see [module system](module-system).

`import "testing.embr"` (it imports `embrlib` and `str` itself). every assertion raises an ordinary error whose message says what was expected, and takes optional trailing message parts that get added in parentheses.

| function | notes |
|---|---|
| `assert_true(cond, ...note)` / `assert_false(cond, ...note)` | truthiness (embr has no bool: `0`, `""`, `[]`... are falsy) |
| `assert_eq(actual, expected, ...note)` / `assert_ne(actual, other, ...note)` | `==`/`!=` (structural for arrays and maps; callables by identity) |
| `assert_near(actual, expected, eps, ...note)` | `abs(actual - expected) <= eps` |
| `assert_raises(f, ...note) -> map` | calls `f()`; returns the error map `catch` would receive (`message`, `kind`, `line`, `trace`); fails if nothing was raised |
| `assert_raises_with(f, text, ...note) -> map` | like `assert_raises`, and the message must contain `text` |
| `fail(msg)` | always raises |

names starting with `__testing_` are internal.
