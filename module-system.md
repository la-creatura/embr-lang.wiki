# 7. module system

`import <expr>` decides at runtime from the file extension of what it resolved: `.embr` means loading a script module, anything else means loading a native plugin (`dlopen`/`LoadLibrary`).

### path resolution (shared by both kinds, and by `load_module()`)

both loading paths, plus `embrlib`'s `load_module()`, use one shared candidate-list builder (`fileCandidates(rawPath, scriptDir, ext, subdir)`), so every backend and `load_module()` can't drift apart in how they search:

- **absolute** `rawPath`: just that path (extension added if missing).
- **relative with a parent** (like `"plugins/foo"`): `scriptDir/path`, then `exeDir/path`, then `exeDir/../lib/embr/path`, then `<EMBR_PATH dir>/path` for each entry, then `cwd/path`.
- **bare name** (like `"foo"`): `scriptDir/name`, `scriptDir/<subdir>/name`, then the same pair under `exeDir` (the directory of the `embr` executable), under `exeDir/../lib/embr` (where `cmake --install` puts `plugins/` and `modules/`, so an installed `prefix/bin/embr` finds `prefix/lib/embr/plugins/name.so`) and under each entry of `EMBR_PATH` (colon-separated, `;` on Windows). last come `cwd/name` and `cwd/<subdir>/name` (kept last for back-compat). `subdir` is `"modules"` for `.embr` imports and `"plugins"` for native-plugin imports. the `scriptDir` candidates are skipped when `scriptDir` is empty (like REPL input).
- the first candidate that exists on disk wins. if none exist, the error lists every path that was tried.

`scriptDir` is set once at CLI startup to the running script's own parent directory, and is saved and restored around every nested module load, so a nested `import` resolves relative to *its own* file, not the outer script's.

plugins live under the CLI binary's own `bin/linux/plugins/`, so they are found through `exeDir/plugins/name.so` no matter which cwd the script is run from.

### native plugin loading

each candidate is tried with the platform's `dlopen` equivalent until one works. then the required `embr_register` symbol is looked up (`extern "C" void embr_register(Interpreter*)`, exactly what `EMBR_PLUGIN` expands to, see the [plugin binding api](plugin-binding-api)) and called. the handle is tracked in `interp.pluginHandles_` and closed automatically when the `Interpreter` is destroyed.

### packages

a plugin that is already loaded in this interpreter is not searched for again: a module in another folder that says `import "mylib"` after the entry script did gets the same one. a [worker](plugin-parallel) interpreter starts with no plugins, so each module a worker runs has to import what it uses.

for a bare name like `import "mylib"`, a `mylib.pmbr` [package](package-format) is looked for in the same places as the plugin library, and wins over a loose `mylib.so`. it holds either a plugin or a script module, and the import runs whichever it holds. in a restricted host (`--sandbox`, `--deny-caps`) only the folders the host controls are searched, the same rule as for plugins.

### `.embr` script module loading

two entry points share the same core logic:

- `execImportEmbrModule` (used by the plain `import` statement) always runs the module with the *same* backend that is doing the importing.
- `loadEmbrModule()` (`invoke.h`, backend-agnostic) is used by `embrlib`'s `load_module()` native and by the worker threads of the `parallel`/`async` plugins, which have no backend context of their own. it uses the default backend (the VM).

both do the same steps: resolve the candidates, dedupe by canonicalized path in `interp.loadedModules_` (importing the same file again does nothing, unless `forceReload=true`, which is only reachable through `loadEmbrModule`'s parameter, not the plain `import` statement), save and restore `scriptDir` and the source map around the nested lex/parse/run, `pushModuleScope()` before running and `popModuleScope()` after (even on an exception), then export the module's top-level bindings to the caller according to `mutateCallerScope`:

- **`mutateCallerScope=true`** (what `import` does): every non-`local` top-level binding of the module's scope is merged straight into the *caller's* current scope.
- **`mutateCallerScope=false`** (what `load_module()` does): those bindings are collected into a `map` and *returned*, leaving the caller's scope alone, like `ffi_open()` handing back a library handle instead of injecting anything into scope. calling `load_module()` again on an already-loaded module (without `reload`) returns an empty map.

### what a module says about itself (`__module__`)

a script module can describe itself the way a native plugin does: a version, a one line description, and the **capabilities** it needs (`filesystem`, `network`, `process`, `env`, `threads`, `native`, see [syntax](syntax), sandbox mode). it does it with a map at the top level of the file:

```
__module__ = {
    "version": "1.2.0",
    "description": "reads and writes the config file",
    "capabilities": ["filesystem"],
}
```

the keys are `name` (the file name when left out), `version`, `description` and `capabilities`. the map has to be **written out in the file** (strings, numbers, arrays and maps of those), not computed, because embr reads it from the text **before any of the module runs**, so a host can look at a module, or refuse it, without running it. a value that is not a literal, an unknown key, a name that is not a capability, or a second `__module__` is an error, which `embr check` and the editor show at its line. it has to be at the top level of the file. the module itself can read it like any other variable. an importer never gets it: `import` and `load_module` leave `__module__` out of what they hand over, so two modules do not overwrite each other's.

**capabilities are inferred and declared.** embr reads every `import "name"` and `load_module("name")` in the file (anywhere, also inside functions): a plugin brings the capabilities its own description says, a module brings its own, down the whole chain. that is the least the module needs. a declaration may list more, but one that **leaves out** something the module imports is an error when the module is imported (`declares filesystem but imports "http", which needs network`). a module with no `__module__` is not wrong, it just has no version or description, and its capabilities are the inferred ones. an import or `load_module` with a computed path (`import "plugins/" + name`) cannot be followed: embr reports `dynamic_imports`, and only a declaration can say what such a module needs.

**what it is for, and what it is not.** it lets a host decide before running anything. under `--sandbox` or `--deny-caps=network` a module that needs a denied capability is refused when it is imported, before its first line runs: `module "pkg" is not allowed in this sandbox: it needs network`. it also lets you read a module you are about to trust (`embr module NAME`) and lets `embr pkg` check a package before installing it. it is **not** the security boundary: a module that imports a denied plugin is refused at that import whatever it declared, and a module that does something sneaky with a computed import is caught there too. so a wrong or missing declaration cannot make a module more powerful, only less well described.

**the doc line of a function** is the block of `#` comment lines directly above it, with no blank line in between. it is shown by `embr module`, by `meta_module` and when you hover over the function in an editor.

```embr-run
import "embrlib"
import "embrmeta"
write_file("demo_mod.embr", "__module__ = {\"version\": \"2.1.0\", \"description\": \"a demo\", \"capabilities\": [\"filesystem\"]}\nimport \"fs\"\n\n# doubles n\nfn twice(n)\n    return n * 2\nend\n")
import "demo_mod.embr"
m = meta_module("demo_mod")
print(m["name"], m["version"], m["capabilities"])
print(m["functions"][0]["signature"], "|", m["functions"][0]["doc"])
print(twice(4))
print(has(globals(), "__module__"))
```
```output
demo_mod 2.1.0 ["filesystem"]
fn twice(n) | doubles n
8
0
```

**compiled modules carry it too.** `embr compile FILE` writes what the script says about itself (the declaration, the imports as written, the functions with their doc lines) into the `.vmbr` file, so a compiled module can be read and refused the same way as its source, without the source and without running it. the capabilities are not stored: they are worked out again from the imports when the file is read, because the plugins it imports may have changed since. `embr module FILE.vmbr`, `embr modules` (it lists `.vmbr` files too), `meta_module_file` and the checks under `--sandbox` and `--deny-caps` all accept one. a script that imports a compiled module takes on what it needs. a `.vmbr` written without a description (the files `--cache-dir` keeps are, since their source is next to them) shows up as `written without a description`: nothing is known about it, so it is not refused up front, and the plugin import stays the boundary.

**the script you run** is checked like a module when it declares `__module__`: `embr --sandbox tool.embr` stops before the first line if `tool.embr` says it needs a capability the sandbox denies, and a wrong declaration is reported at once. a script that declares nothing runs as before, up to the import that is refused (so a script can still try an import inside `try` to see what is allowed).

on the command line, `embr modules` lists the installed script modules with their versions and capabilities, and `embr module NAME` (or a path) prints one module: its declaration, what each import needs, its problems if any, and its functions with signatures and doc lines. `--json` gives the same as JSON. nothing is run.
