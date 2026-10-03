# 5. Scoping and Closures

`Interpreter::scopes_` is a stack (`vector`) of scope frames
(`unordered_map<string,Value>`); `varTypes_` is a parallel stack recording
per-scope type constraints from typed/`auto` locals.

- `scopes_[0]` is the **native/global layer** — where `bind()`/`bindSig()`/
  `defineGlobal()` install plugin functions, visible from every module
  (never merged/exported per-`import`; distinct from a module's own
  top-level scope).
- `moduleBase_` marks the current module's "floor": for the top-level
  script this is `scopes_[0]` itself; for an imported module it's that
  module's own dedicated scope, pushed by `pushModuleScope()`.
- `set(name, v)` walks scopes innermost-out looking for an existing binding
  to reuse; if none is found anywhere, it defines a **new** binding in
  `scopes_[assignFloor()]`: the scope of the **function call currently running** (so a name first
  assigned inside a `fn` is local to that call — it does not leak out to the caller or the globals, and
  recursive calls don't share it), or, when no function is running (top-level code, including its
  `if`/`while`/`for` blocks), the module floor `scopes_[moduleBase_]` — so an undeclared assignment
  inside an imported module's top level creates a module-level global, not a true process-wide
  one. Both backends behave this way (the VM: `resolveStore`). A name first assigned inside a block
  *within a function* is visible for the rest of that function. To set a global from inside a function
  on purpose, use the `embrmeta` plugin (`meta_set`, §10) — an assignment never does it by accident.
- `get(name)` walks the whole chain; undefined raises `"undefined variable:
  name"`.
- `define(name, v, ts)` always writes to the *current* innermost scope.

### Closure capture — shared upvalues (`CaptureFrame`, `core/value.h`)

A lexical scope layer (`Scope = unordered_map<string,Value>`) is always
`shared_ptr`-managed, never held by value — `Interpreter::scopes_` is
`vector<shared_ptr<Scope>>`, and `vm.h`'s `CallFrame::locals` is a
`shared_ptr<Scope>` too. A closure's `CaptureFrame` is an **ordered list of
these same live objects** (outermost to innermost), not a value-copy of
their contents:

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

`Interpreter::captureLocals()` (tree-walker) builds one by literally
assigning the relevant slice of `scopes_` (`scopes_.begin()+moduleBase_` to
`scopes_.end()`) into `layers` — copying the `shared_ptr`s (cheap,
refcount-only), never the maps they point to. `vm.h`'s `snapshotLocals()`
builds the VM's equivalent list: the current module's own top scope (via
`interp_.currentModuleScope()`, if `insideImportedModule()`), then each
active call frame's own `captured` layers and its own `locals`, in order.
Invoking a closure (`pushCapture()`/`Op::CALL`'s frame setup) puts those
exact same objects back where lookups will find them — the tree-walker
pushes each layer straight onto `scopes_`; the VM's `resolveLoad`/
`resolveStore` walk `CallFrame::captured->layers` directly. Either way, a
captured name is read or written through `CaptureFrame::find()`'s
returned `Value*` — the live cell itself, not a copy.

**Skipped only for the true top-level SCRIPT case** (`moduleBase_ == 0`,
nothing nested above `scopes_[0]`) — a pure optimization, not a correctness
requirement: `scopes_[0]` persists for the whole process, so sharing a
reference to it would be just as correct as skipping, just a redundant
extra reference for the overwhelmingly common case (a plain script, no
modules). Either way, `x=10; fn f() return x end; x=20; print(f())` prints
`20` on both backends, since it's the *same* object however you get there.

Sharing the actual objects (rather than the old design's flattened
value-copy, rebuilt fresh on every capture and copied again on every
invocation) is what makes closures behave the way every other language
with real closures does, all from one mechanism:

- A captured enclosing name keeps resolving *live* — a module's own
  top-level scope, once captured by an exported closure, survives
  `popModuleScope()` tearing it down (the `shared_ptr` keeps the object
  alive) instead of raising `"undefined variable"` the first time that
  closure is actually called from outside the module — a previously
  real, now-fixed core-language bug.
- Repeated calls to the *same* closure see each other's mutations to a
  captured variable — the layer is the same object across calls, never
  copied-then-discarded per invocation the way it used to be.
- Two **sibling** closures created from the same enclosing activation
  (`make_counter()` returning `[increment, get]`, both closing over one
  `local count`) share that *same* layer object, so one's write is
  visible through the other — and through the still-executing enclosing
  function itself, if any. Previously each closure got its own
  independent snapshot: `1, 1, 0` on the tree-walker (neither closure's
  own mutation even persisted across its own separate calls) and `1, 2,
  0` on the VM (a genuine backend divergence — `increment`'s write
  reached a live-fallback global, `get` read a stale copy) instead of the
  expected `1, 2, 2`. Fixed uniformly on both backends; regression tests
  in `tests/core_test.cpp` cover sibling mutation-sharing, two independent
  factory calls not interfering with each other, and a nested closure's
  write being visible back in its enclosing function — verified identical
  on tree-walker and `--vm` via manual diff.

A captured variable's original type constraint is still not carried into
the closure (`varTypes_` gets a fresh empty map per pushed layer on the
tree-walker) — mutating a captured name from inside a closure body is
therefore not type-checked even if its original declaration was typed.

### Call depth

A shared `CallDepthGuard`/`enterCall`/`exitCall` mechanism, `maxCallDepth_`
default **1000**, applies across backend hops (a call chain can cross
tree-walker↔VM through `embr::invoke`) so uncontrolled recursion raises a
clean, catchable `"stack overflow: max call depth (1000) exceeded"` instead
of a native stack overflow.
