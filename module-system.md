# 7. module system

`import <expr>` decides at runtime from the file extension of what it resolved: `.embr` means loading a script module, anything else means loading a native plugin (`dlopen`/`LoadLibrary`).

### path resolution (shared by both kinds, and by `load_module()`)

both loading paths, plus `embrlib`'s `load_module()`, use one shared candidate-list builder (`fileCandidates(rawPath, scriptDir, ext, subdir)`), so the tree-walker, the VM and `load_module()` can't drift apart in how they search:

- **absolute** `rawPath`: just that path (extension added if missing).
- **relative with a parent** (like `"plugins/foo"`): `scriptDir/path`, then `exeDir/path`, then `exeDir/../lib/embr/path`, then `<EMBR_PATH dir>/path` for each entry, then `cwd/path`.
- **bare name** (like `"foo"`): `scriptDir/name`, `scriptDir/<subdir>/name`, then the same pair under `exeDir` (the directory of the `embr` executable), under `exeDir/../lib/embr` (where `cmake --install` puts `plugins/` and `modules/`, so an installed `prefix/bin/embr` finds `prefix/lib/embr/plugins/name.so`) and under each entry of `EMBR_PATH` (colon-separated, `;` on Windows). last come `cwd/name` and `cwd/<subdir>/name` (kept last for back-compat). `subdir` is `"modules"` for `.embr` imports and `"plugins"` for native-plugin imports. the `scriptDir` candidates are skipped when `scriptDir` is empty (like REPL input).
- the first candidate that exists on disk wins. if none exist, the error lists every path that was tried.

`scriptDir` is set once at CLI startup to the running script's own parent directory, and is saved and restored around every nested module load, so a nested `import` resolves relative to *its own* file, not the outer script's.

plugins live under the CLI binary's own `bin/linux/plugins/`, so they are found through `exeDir/plugins/name.so` no matter which cwd the script is run from.

### native plugin loading

each candidate is tried with the platform's `dlopen` equivalent until one works. then the required `embr_register` symbol is looked up (`extern "C" void embr_register(Interpreter*)`, exactly what `EMBR_PLUGIN` expands to, see the [plugin binding api](plugin-binding-api)) and called. the handle is tracked in `interp.pluginHandles_` and closed automatically when the `Interpreter` is destroyed.

### `.embr` script module loading

two entry points share the same core logic:

- `execImportEmbrModule` (used by the plain `import` statement) always runs the module with the *same* backend that is doing the importing.
- `loadEmbrModule()` (`invoke.h`, backend-agnostic) is used by `embrlib`'s `load_module()` native and by the worker threads of the `parallel`/`async` plugins, which have no backend context of their own. it falls back to "tree-walker if compiled in, else VM".

both do the same steps: resolve the candidates, dedupe by canonicalized path in `interp.loadedModules_` (importing the same file again does nothing, unless `forceReload=true`, which is only reachable through `loadEmbrModule`'s parameter, not the plain `import` statement), save and restore `scriptDir` and the source map around the nested lex/parse/run, `pushModuleScope()` before running and `popModuleScope()` after (even on an exception), then export the module's top-level bindings to the caller according to `mutateCallerScope`:

- **`mutateCallerScope=true`** (what `import` does): every non-`local` top-level binding of the module's scope is merged straight into the *caller's* current scope.
- **`mutateCallerScope=false`** (what `load_module()` does): those bindings are collected into a `map` and *returned*, leaving the caller's scope alone, like `ffi_open()` handing back a library handle instead of injecting anything into scope. calling `load_module()` again on an already-loaded module (without `reload`) returns an empty map.
