# 1. overview

embr ("Embeddable/Extensible Meta-Binding Runtime") is a small, dynamically typed scripting language that comes as a single header. it has two interchangeable execution backends (a tree-walking interpreter and a bytecode VM), a native C-ABI plugin system (`dlopen`'d `.so`/`.dll`/`.dylib` files), and "script modules": `.embr` files you can `import` the same way as native plugins.

the core language in a few points:

- minimalistic lua-like syntax: `end`-delimited blocks, 18 reserved keywords.
- dynamically typed values, with **optional** type annotations on parameters, locals and return values (`Param`/`TypeSet`). they are checked, not inferred, unless you use `auto`.
- first-class functions and closures with real upvalue capture: a captured variable is a shared, mutable cell, not a per-closure snapshot (see [scoping and closures](scoping-and-closures)).
- a **7-type** core value system: `Number`, `Int`, `String`, `Array`, `Map`, `Callable`, `Pointer`. there is deliberately **no boolean or nil core type**, see the [type system](type-system).
- a python-esque module system: `import` works for native plugins and `.embr` script modules, using one shared path search (see the [module system](module-system)).
- two backends, picked on the CLI with `--vm` (default: tree-walker). they share one `Interpreter` (global scope, plugin registry, call-depth guard) and one backend-agnostic way to call functions (`embr::invoke`), so a plugin never has to know which backend is running it (see [execution backends](execution-backends)).
