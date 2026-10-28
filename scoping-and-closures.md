# 5. scoping and closures

## lexical scoping

embr scopes names lexically: a function can see its own locals, the variables it closed over (the functions and module it was written inside), and globals. it can **not** see the locals of whoever called it. where a name comes from depends on where the code is written, never on who called it.

```embr
fn inner() return secret end
fn outer()
    local secret = 42
    return inner()      # error: undefined variable: secret
end
```

the same goes for writing. an assignment inside a function changes its own local, a variable it captured, or an existing global, and otherwise makes a new local. it never writes into a caller's local. if `inner` above did `secret = 1` it would make its own `secret`, and `outer`'s stays 42.

a function written in an imported module is different in one way: its "existing global" is a variable of its own module, never one of the script that imported it. so a temporary in library code (`q = 5`) makes a local even when the importing script has a `q`, and cannot overwrite it. reads still fall back to the script's globals.

to hand a value to another function, pass it as an argument. to share state between functions, make the functions inside the one that owns the variable (a closure), or use a global.

## how it works

`Interpreter::scopes_` is a stack (`vector`) of scope frames (`unordered_map<string,Value>`). `varTypes_` is a matching stack that records each variable's type, one per scope: the declared type, or the type of its first value. `set()` checks a later assignment against it.

- `scopes_[0]` is the **native/global layer**. that's where `bind()`/`bindSig()`/`defineGlobal()` put plugin functions, and it's visible from every module (never merged or exported per `import`, and separate from a module's own top-level scope).
- `moduleBase_` marks the current module's "floor". for the top-level script that is `scopes_[0]` itself, for an imported module it's that module's own scope, pushed by `pushModuleScope()`.
- `set(name, v)` walks the scopes from the inside out looking for an existing binding to reuse. if there is none anywhere, it defines a **new** binding. inside a `fn` that is local to the **function call that is running** (so a name first assigned there doesn't leak out to the caller or the globals, and recursive calls don't share it), which the VM does in `resolveStore`. when no function is running (top-level code, including its `if`/`while`/`for` blocks) it's the module floor `scopes_[moduleBase_]`, so an undeclared assignment at the top level of an imported module makes a module-level global, not a process-wide one. a name first assigned inside a block *within a function* stays visible for the rest of that function. to set a global from inside a function on purpose, use [`embrmeta`](plugin-embrmeta) (`meta_set`), an assignment never does it by accident.
- `get(name)` walks the whole chain. an undefined name raises `"undefined variable: name"`.
- `define(name, v, ts)` always writes to the *current* innermost scope.

### closure capture - shared cells (`Cell` and `CaptureFrame`, `core/value.h`)

a local that an inner function uses lives in a **cell**, not in the frame's plain slot. a cell is a variable on its own: a `Value` and a flag that says whether it is defined yet. the function that owns the variable and every closure that captured it hold the *same* cell, so a write through any of them is seen by all.

```cpp
struct Cell { Value v; bool defined = false; };
struct CaptureFrame {
    std::shared_ptr<std::vector<std::shared_ptr<Cell>>> upvals;  // the enclosing variables it uses
    std::vector<std::shared_ptr<Scope>> layers;                  // only a module's own top scope
    bool hasModule = false;
};
```

the compiler does the naming work once, in `Compiler::resolveNames` (`vm.h`), so nothing is looked up by name at run time:

- a name is a plain local, a **boxed** local (a local that some inner function uses, so it gets a cell), an **upvalue** (a variable of an enclosing function), or a global. the compiler writes which one into the instruction.
- a function's upvalues are numbered. when `MAKE_CLOSURE` makes the closure it fills `upvals` from the running frame: a cell of the frame's own boxed locals, or one of the frame's own upvalues for a variable further out. a function that uses nothing from outside captures nothing, and the running frame stays on its fast slots.
- a name is only a local if no enclosing function has it. a bare assignment to a name that an enclosing function has changes that variable, it doesn't make a new local.
- only the running frame is looked at, never the callers on the call stack, and that is what makes the scoping lexical.

a cell is made when its variable is **defined**. so a `for` loop variable, or a `local` inside a loop body, is a new variable on every pass, and a closure made in the loop keeps the one from its own pass, even after the loop is over. a closure that is made before the variable it uses is defined (two nested functions that call each other) makes the cell early, undefined, and the definition fills that same cell. an undefined captured variable falls back to the module scope and then the globals, so `x = 5` inside a function that is really assigning an existing global still works for the closures around it.

a module's own top-level names are not in cells. they live in the module's scope, which a function written in the module keeps as a `layer`. that scope is shared and survives `popModuleScope()` (the `shared_ptr` keeps the object alive), so an exported closure still finds the module's names after the import is over.

`x=10; fn f() return x end; x=20; print(f())` prints `20`: a top-level `x` is a global, and a global is read live.

what this gives, all from one mechanism:

- repeated calls to the *same* closure see each other's changes to a captured variable, because the cell is the same object across calls.
- two **sibling** closures made in the same enclosing call (`make_counter()` returning `[increment, get]`, both closing over one `local count`) share that *same* cell, so one's write is visible through the other, and through the still-running enclosing function if there is one. the expected output of that example is `1, 2, 2`. `tests/core_test.cpp` covers sibling sharing, two separate factory calls not interfering, a nested closure's write showing up in its enclosing function, and loop variables.
- every call of a function has its own cells, so recursion doesn't mix up captured variables.

a captured variable's declared type is not checked when a closure assigns to it, even if it was declared typed.

### call depth

a shared `CallDepthGuard`/`enterCall`/`exitCall` mechanism with `maxCallDepth_` defaulting to **1000** covers calls that go through native code and back too (a call chain can cross VM↔native through `embr::invoke`). so runaway recursion raises a clean, catchable `"stack overflow: max call depth (1000) exceeded"` instead of overflowing the native stack.
