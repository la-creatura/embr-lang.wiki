# 5. scoping and closures

`Interpreter::scopes_` is a stack (`vector`) of scope frames (`unordered_map<string,Value>`). `varTypes_` is a matching stack that records the type constraints from typed/`auto` locals, one per scope.

- `scopes_[0]` is the **native/global layer**. that's where `bind()`/`bindSig()`/`defineGlobal()` put plugin functions, and it's visible from every module (never merged or exported per `import`, and separate from a module's own top-level scope).
- `moduleBase_` marks the current module's "floor". for the top-level script that is `scopes_[0]` itself, for an imported module it's that module's own scope, pushed by `pushModuleScope()`.
- `set(name, v)` walks the scopes from the inside out looking for an existing binding to reuse. if there is none anywhere, it defines a **new** binding in `scopes_[assignFloor()]`. that's the scope of the **function call that is running** (so a name first assigned inside a `fn` is local to that call: it doesn't leak out to the caller or the globals, and recursive calls don't share it). when no function is running (top-level code, including its `if`/`while`/`for` blocks) it's the module floor `scopes_[moduleBase_]`, so an undeclared assignment at the top level of an imported module makes a module-level global, not a process-wide one. both backends do this (the VM in `resolveStore`). a name first assigned inside a block *within a function* stays visible for the rest of that function. to set a global from inside a function on purpose, use [`embrmeta`](plugin-embrmeta) (`meta_set`), an assignment never does it by accident.
- `get(name)` walks the whole chain. an undefined name raises `"undefined variable: name"`.
- `define(name, v, ts)` always writes to the *current* innermost scope.

### closure capture — shared upvalues (`CaptureFrame`, `core/value.h`)

a scope layer (`Scope = unordered_map<string,Value>`) is always managed by a `shared_ptr`, never held by value. `Interpreter::scopes_` is a `vector<shared_ptr<Scope>>`, and `vm.h`'s `CallFrame::locals` is a `shared_ptr<Scope>` too. a closure's `CaptureFrame` is an **ordered list of these same live objects** (outermost to innermost), not a copy of what is in them:

```cpp
struct CaptureFrame {
    std::vector<std::shared_ptr<Scope>> layers;
    Value* find(const std::string& name) const {   // innermost-first
        for (auto it = layers.rbegin(); it != layers.rend(); ++it) {
            auto f = (*it)->find(name);
            if (f != (*it)->end()) return &f->second;
        }
        return nullptr;
    }
};
```

`Interpreter::captureLocals()` (tree-walker) builds one by assigning the right slice of `scopes_` (`scopes_.begin()+moduleBase_` to `scopes_.end()`) into `layers`. that copies the `shared_ptr`s (cheap, just refcounts), never the maps they point to. `vm.h`'s `snapshotLocals()` builds the VM's version of the list: the current module's top scope (through `interp_.currentModuleScope()`, if `insideImportedModule()`), then each active call frame's own `captured` layers and its own `locals`, in order.
calling a closure (`pushCapture()` / the frame setup in `Op::CALL`) puts those exact same objects back where lookups find them. the tree-walker pushes each layer straight onto `scopes_`, and the VM's `resolveLoad`/`resolveStore` walk `CallFrame::captured->layers` directly. either way, a captured name is read or written through the `Value*` that `CaptureFrame::find()` returns, which is the live cell itself, not a copy.

**skipped only for a plain top-level script** (`moduleBase_ == 0`, nothing nested above `scopes_[0]`). that's just a shortcut, not something correctness needs: `scopes_[0]` lives for the whole process, so sharing a reference to it would be just as right, only a redundant extra reference in the most common case (a plain script, no modules). either way, `x=10; fn f() return x end; x=20; print(f())` prints `20` on both backends, because it's the *same* object however you get to it.

sharing the actual objects, instead of copying values, is what makes closures behave like closures in any other language, all from one mechanism:

- a captured enclosing name keeps resolving *live*. a module's own top-level scope, once captured by an exported closure, survives `popModuleScope()` tearing it down (the `shared_ptr` keeps the object alive), so calling that closure from outside the module doesn't raise `"undefined variable"`.
- repeated calls to the *same* closure see each other's changes to a captured variable, because the layer is the same object across calls.
- two **sibling** closures made in the same enclosing call (`make_counter()` returning `[increment, get]`, both closing over one `local count`) share that *same* layer, so one's write is visible through the other, and through the still-running enclosing function if there is one. the expected output of that example is `1, 2, 2` on both backends. `tests/core_test.cpp` covers sibling sharing, two separate factory calls not interfering, and a nested closure's write showing up in its enclosing function.

a captured variable's original type constraint is not carried into the closure (`varTypes_` gets a fresh empty map for each pushed layer on the tree-walker), so assigning to a captured name from inside a closure body is not type-checked, even if it was declared typed.

### call depth

a shared `CallDepthGuard`/`enterCall`/`exitCall` mechanism with `maxCallDepth_` defaulting to **1000** covers calls across backend hops too (a call chain can cross tree-walker↔VM through `embr::invoke`). so runaway recursion raises a clean, catchable `"stack overflow: max call depth (1000) exceeded"` instead of overflowing the native stack.
