# 7. Module System

`import <expr>` dispatches at runtime on the resolved file's extension:
`.embr` → script-module loading; anything else → native plugin loading
(`dlopen`/`LoadLibrary`).

### Path resolution (shared by both kinds, and by `load_module()`)

Both loading paths, plus `embrlib`'s `load_module()`, funnel through a
single shared candidate-list builder (`fileCandidates(rawPath, scriptDir,
ext, subdir)`) so the tree-walker, VM, and `load_module()` can't drift in
their search behavior:

- **Absolute** `rawPath` → just that path (extension appended if missing).
- **Relative-with-parent** (e.g. `"plugins/foo"`) → `scriptDir/path`, then
  `exeDir/path`, then `exeDir/../lib/embr/path`, then `<EMBR_PATH dir>/path` for each entry, then `cwd/path`.
- **Bare name** (e.g. `"foo"`) → `scriptDir/name`, `scriptDir/<subdir>/name`,
  then the same pair under `exeDir` (the directory of the `embr` executable),
  under `exeDir/../lib/embr` (where `cmake --install` puts `plugins/` and `modules/`,
  so an installed `prefix/bin/embr` finds `prefix/lib/embr/plugins/name.so`)
  and under each entry of `EMBR_PATH` (colon-separated; `;` on Windows),
  and finally `cwd/name`, `cwd/<subdir>/name` (kept last for back-compat) —
  `subdir` is `"modules"` for `.embr`
  imports, `"plugins"` for native-plugin imports. `scriptDir`-based
  candidates are skipped when `scriptDir` is empty (e.g. REPL input).
- The first candidate that exists on disk wins; if none exist, the error
  lists every candidate path that was tried.

`scriptDir` is set once at CLI startup to the running script's own parent
directory, and is saved/restored around every nested module load so a
nested `import` resolves relative to *its own* file, not the outer script's.

Because plugins live under the CLI binary's own `bin/linux/plugins/`,
they are found via `exeDir/plugins/name.so` regardless of the cwd the
script is run from. (This used to fall through to cwd-relative lookup, the
old "plugins load relative to cwd" trap in AGENTS.md.)

### Native plugin loading

Tries each candidate with the platform's `dlopen`-equivalent until one
succeeds, then resolves the mandatory `embr_register` symbol
(`extern "C" void embr_register(Interpreter*)`, exactly what `EMBR_PLUGIN`
expands to — see §9) and calls it. The resulting handle is tracked in
`interp.pluginHandles_` and closed automatically when the `Interpreter` is
destroyed.

### `.embr` script module loading

Two entry points share the same core logic:

- `execImportEmbrModule` (used by the bare `import` statement) — always
  runs the module with the *same* backend that's doing the importing.
- `loadEmbrModule()` (`invoke.h`, backend-agnostic) — used by `embrlib`'s
  `load_module()` native and by the `parallel`/`async` plugins' worker
  threads, which have no backend context of their own; falls back to
  "tree-walker if compiled in, else VM."

Both: resolve candidates → dedupe by canonicalized path in
`interp.loadedModules_` (a repeat `import` of the same file is a no-op,
unless `forceReload=true`, only reachable via `loadEmbrModule`'s parameter,
not the bare `import` statement) → save/restore `scriptDir`/source map
around the nested lex/parse/run → `pushModuleScope()` before running,
`popModuleScope()` after (even on exception) → export the module's own
top-level bindings to the caller according to `mutateCallerScope`:

- **`mutateCallerScope=true`** (`import`'s own semantics): every non-`local`
  top-level binding from the module's scope is merged directly into the
  *caller's* current scope.
- **`mutateCallerScope=false`** (`load_module()`'s semantics): those
  bindings are collected into a `map` and *returned* instead, leaving the
  caller's scope untouched — "the way `ffi_open()` hands back a library
  handle instead of injecting anything into scope." Calling `load_module()`
  again on an already-loaded module (without `reload`) returns an empty map.
