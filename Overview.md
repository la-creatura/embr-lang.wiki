# 1. Overview

embr ("Embeddable/Extensible Meta-Binding Runtime") is a small, dynamically
typed, single-header-amalgamated scripting language with two interchangeable
execution backends (a tree-walking interpreter and a bytecode VM), a native
C-ABI plugin system (`dlopen`'d `.so`/`.dll`/`.dylib` files), and a parallel
"script module" mechanism for `.embr` files that are `import`-able the same
way native plugins are.

Core language properties:

- Minimalistic Lua-like syntax: `end`-delimited blocks, 18 reserved keywords.
- Dynamically typed values, with **optional** structural type annotations on
  parameters, locals, and return values (`Param`/`TypeSet` — checked, not
  inferred, unless `auto` is used).
- First-class functions and closures with real upvalue capture — a
  captured variable is a shared, mutable cell, not a per-closure snapshot
  (see §5).
- A **7-type** core value system: `Number`, `Int`, `String`, `Array`, `Map`,
  `Callable`, `Pointer`. Deliberately **no boolean or nil core type** — see
  §4.
- A Python-esque module system: `import` for both native plugins and `.embr`
  script modules, resolved by a shared path-candidate search (§7).
- Two backends, selectable at the CLI with `--vm` (default: tree-walker),
  sharing one `Interpreter` (global scope, plugin registry, call-depth
  guard) and one backend-agnostic invocation path (`embr::invoke`) so a
  plugin never needs to know or care which backend is running it (§8).
