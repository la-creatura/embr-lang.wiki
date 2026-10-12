# `embrlib` - the "batteries" stdlib

> native plugin; `import "embrlib"`. Part of the [plugin reference](plugin-reference).

**capabilities.** needs none. the file functions (`load_file`, `write_file`, `append_file`) use the `filesystem` capability only when it is allowed: a host that denies it (`--sandbox`, `--deny-caps=filesystem`) still loads embrlib, and those three raise `file access is disabled`.

the standard library. most scripts start with `import "embrlib"`. you can also link it straight into your program with `embr::registerStdlib` (not just `import`). it has the core scalar/container ops, functional helpers, control flow as functions, file io and script-module loading.

**dunder-aware**: every parameter documented below as `fn|ptr` accepts a typed pointer with a `__<tag>_call` dunder in place of a real `Callable`. it's just handed to `embr::invoke()`, which resolves it (see the [type system](type-system)). `str`/`len`/`has` also check their own dunders (`__<tag>_str`/`__<tag>_len`/`__<tag>_has`) for a pointer operand before falling back to their built-in behavior (or, for `len`/`has`, raising). `fn_name`/`fn_arity`/`fn_sig`/`is_native` look at the `__<tag>_call` function behind a dunder-callable pointer (`fn_arity` leaves out its leading self/pointer parameter, since a script calling `p(x, y)` never writes that argument).
one detail worth knowing: the free `invoke()` function in `core/invoke.h` (used by embrlib and every other plugin that calls back into script code) resolves the dunder *first* and only then picks the backend from the resolved target. picking the backend from the original, non-callable value could choose the wrong one for the function that really runs.

| function | signature | notes |
|---|---|---|
| `input` | `(prompt?: str) -> str` | prints prompt if given, reads one stdin line |
| `assert` | `(cond: any, msg?: str)` | raises `["assert", msg or "assertion failed"]` if falsy |
| `error` | `(msg: str)` | always raises `["error", msg]` |
| `type` | `(val: any) -> str` | `val.typeName()` (not dunder-aware: this is a core-type question, not a plugin one) |
| `num` | `(val: num\|str) -> num` | parses a string; raises on failure |
| `str` | `(val: any) -> str` | `__<tag>_str(val)` if defined for a pointer, else `val.formatAsString()` |
| `len` | `(val: any) -> num` | length of string/array/map; `__<tag>_len(val)` for a pointer, else raises |
| `push` | `(arr: arr, val: any) -> arr` | returns a **new** array (not in place) |
| `pop` | `(arr: arr) -> arr` | new array minus last element; raises on empty |
| `append` | `(&arr: arr, val: any) -> num` | in place: adds `val` to the end of the variable and returns the new length. call it as `append(&list, x)` |
| `insert` | `(&arr: arr, pos: num, val: any) -> num` | in place: `pos` 0 to the length (the length appends), raises outside that |
| `remove_at` | `(&arr: arr, pos: num) -> any` | in place: removes and returns the element at `pos` |
| `remove_last` | `(&arr: arr) -> any` | in place: removes and returns the last element, raises on empty |
| `remove_key` | `(&m: map, key: str) -> num` | in place: 1 if the key was there and is gone, 0 if it was never there |
| `keys` | `(m: map) -> arr` | alphabetically sorted (deterministic despite `unordered_map` backing) |
| `values` | `(m: map) -> arr` | same key order as `keys()` |
| `has` | `(container: arr\|map\|ptr, key: any) -> num` | map: string key + `.count()`; array: in-range int index; pointer: `__<tag>_has(container, key)` |
| `slice` | `(container: arr\|str\|map, start: num, end?: num) -> arr\|str\|map` | clamps bounds; map slices by alphabetical key order |
| `join` | `(arr: arr, sep?: str) -> str` | joins `asString()` of each element |
| `globals` | `() -> map` | snapshot of the interpreter's global bindings |
| `call` | `(fn: fn\|ptr, args?: arr) -> any` | `invoke(interp, fn, args or [])` |
| `fn_name` | `(fn: fn\|ptr) -> str` | script: `name@file:line`; native: `c.name()` |
| `fn_arity` | `(fn: fn\|ptr) -> num` | native w/o sig: `-1` (open arity) |
| `fn_sig` | `(fn: fn\|ptr) -> str` | human-readable signature incl. types |
| `is_native` | `(fn: fn\|ptr) -> num` | 1/0 |
| `if_do` | `(cond: any, then_fn: fn\|ptr, else_fn?: fn\|ptr) -> any` | |
| `while_do` | `(cond_fn: fn\|ptr, body_fn: fn\|ptr) -> 0` | re-evaluates `cond_fn()` each iteration |
| `do` | `(fn: fn\|ptr) -> any` | `invoke(interp, fn, {})` |
| `for_each_do` | `(container: arr\|map\|str, fn: fn\|ptr) -> arr\|map` | array: `fn(el)`; map: `fn(k,v)` rebuilt into map; string: `fn(char)` → array |
| `filter` | `(arr: arr, pred: fn\|ptr) -> arr` | |
| `reduce` | `(arr: arr, fn: fn\|ptr, init: any) -> any` | left fold |
| `sort` | `(arr: arr, descending?: any) -> arr` | numeric only; raises with a hint to use `sort_do` otherwise |
| `sort_do` | `(arr: arr, weight: fn\|ptr, descending?: any) -> arr` | `weight(el)` computed once per element; raises if non-numeric |
| `sort_cmp` | `(arr: arr, cmp: fn\|ptr, descending?: any) -> arr` | stable merge sort; `cmp(a, b)` returns a number (negative = a first). Inconsistent comparators give an unspecified order but never crash; `sort`'s `__lt` path and `sort_do` are stable for the same reason |
| `zip` | `(a: arr, b: arr, ...more: arr) -> arr` | array of index-aligned arrays, truncated to the shortest |
| `enumerate` | `(arr: arr, start?: int) -> arr` | `[[start, el0], [start+1, el1], ...]` |
| `concat` | `(a: arr\|str, b: arr\|str, ...more) -> arr\|str` | all arguments must be the same kind |
| `items` | `(m: map) -> arr` | `[[key, value], ...]` in `keys()` order |
| `min` / `max` | `(arr: arr) -> num` | numeric arrays only; raises on empty; keeps int/float type |
| `sum` | `(arr: arr) -> num` | exact int64 while all ints and no overflow, else float; `sum([])` is `0` |
| `find_do` | `(arr: arr, pred: fn\|ptr, default?: any) -> any` | first element with truthy `pred(el)`; `default` if none and one was given, else raises (no nil, so "not found" is never a missing value) |
| `find_index_do` / `index_of` | `(arr, pred) -> int` / `(arr, value) -> int` | index of the first match, or `-1`; `index_of` uses *strict* equality (same core type and `==`: `5`, `5.0`, `"5"` are all different) |
| `any_do` / `all_do` | `(arr, pred) -> num` | 1/0, short-circuiting; `any_do([])` is 0, `all_do([])` is 1 |
| `count_do` / `partition` | `(arr, pred) -> int` / `-> [matching, other]` | original order kept |
| `unique` | `(arr) -> arr` | first occurrence of each distinct element, stable, strict equality, O(n) for typical arrays (bucketed by type + printed form) |
| `flatten` | `(arr, depth?: num) -> arr` | splices nested arrays `depth` levels deep (default 1, 0..100) |
| `reverse` | `(arr\|str) -> arr\|str` | copy; strings reverse byte-wise |
| `chunk` | `(arr, n: num) -> arr of arr` | `n >= 1`; the last chunk may be shorter |
| `take` / `drop` | `(arr, n: num) -> arr` | first `n` / all but the first `n`; `n` clamped to `0..len` |
| `group_by` | `(arr, keyfn: fn\|ptr) -> map` | key -> array of elements, original order; `keyfn` must return a string or number (numbers become their printed form - map keys are strings) |
| `min_do` / `max_do` | `(arr, weight: fn\|ptr) -> any` | element with the smallest/largest `weight(el)` (first on ties); raises on `[]` or a non-number weight |
| `load_file` | `(path: str) -> str` | resolves against `scriptDir` then cwd |
| `write_file` | `(path: str, contents: str) -> 0` | truncate+write |
| `append_file` | `(path: str, contents: str) -> 0` | append mode |
| `range` | `(start: num, end: num, step?: num) -> arr` | int elements iff all-int args, and then it is a lazy range like `[a...b]` (see [syntax](syntax)) with the end left out; raises on `step==0` or a step that never reaches `end` |
| `map_merge` | `(a: map, b: map) -> map` | shallow merge, `b` wins on conflict |
| `map_pick` | `(m: map, keys: arr) -> map` | project to given (string) keys |
| `map_omit` | `(m: map, keys: arr) -> map` | inverse of `map_pick` |
| `load_module` | `(path: str, reload?: num) -> map` | loads via `loadEmbrModule(..., mutateCallerScope=false, ...)`; **does not** touch caller's scope; a no-op (returns `{}`) on an already-loaded path unless `reload` is truthy |
