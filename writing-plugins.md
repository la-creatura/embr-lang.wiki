# writing an embr plugin

a plugin is a shared library (`.so` / `.dylib` / `.dll`) that embr `dlopen`s when a script says `import "name"`. this page builds one from scratch. everything here is real code: [`examples/hello/hello.cpp`](https://github.com/la-creatura/embr-lang/blob/main/examples/hello/hello.cpp) is the finished plugin, it is compiled by the normal build, and [`examples/plugin_hello.embr`](https://github.com/la-creatura/embr-lang/blob/main/examples/plugin_hello.embr) exercises it in CTest on both backends. so if this page and the api ever disagree, a test fails.

the reference for the binding api is the [plugin binding API](plugin-binding-api) page, and the [plugin reference](plugin-reference) shows what finished plugins look like.

## 1. the smallest plugin

```cpp-compile
#include <embr/embr.h>
using namespace embr;

EMBR_PLUGIN {
    interp->bind("hello_answer",
        [](const std::vector<Value>&) -> Value { return Value((int64_t)42); });
}
```

`EMBR_PLUGIN` expands to `extern "C" void embr_register(embr::Interpreter* interp)`, the one symbol the loader looks for. whatever you register there becomes a global in the importing script.

`<embr/embr.h>` is the *single generated header* (all of `include/embr/` glued together, with the active backends baked in). every plugin, the `embr` binary and every test compile against the same one, which is what makes a `Value` safe to pass across the plugin boundary.

## 2. add it to the build

plugins live in `plugins/<name>/<name>.cpp` and are registered in `plugins/CMakeLists.txt`:

```cmake
add_plugin(mything mything.cpp)
```

that builds `bin/<platform>/plugins/mything.so`. (the examples use the same function from `examples/CMakeLists.txt`.) re-run `cmake --preset linux-vm-debug` after adding a file, a plain `cmake --build` won't notice a new target.

`import "mything"` finds the library in the script's directory, then next to the `embr` executable (and its `plugins/` folder), then in each `EMBR_PATH` entry, and only then the current directory (see the [module system](module-system) page).

## 3. give functions signatures with `bindSig`

`bind` does no checking at all. use `bindSig`, which takes a parameter list that embr checks *before* calling you (arity and types) and which also powers `fn_sig()` and friends:

```cpp-check
static Param pStr(std::string n)                      { return Param::req(std::move(n), TS::Str); }
static Param pOpt(std::string n, TypeSet m = TS::Any) { return Param::opt(std::move(n), m);       }

interp->bindSig("hello_greet", {pStr("name"), pOpt("greeting", TS::Str)},
[](const std::vector<Value>& args) -> Value {
    std::string greeting = args.size() >= 2 ? args[1].asString() : "hewwo";
    return Value(greeting + ", " + args[0].asString() + " uwu!");
});
```

* `Param::req` / `Param::opt` / `Param::rest` (variadic, arrives flattened in `args`).
* type sets: `TS::Str`, `TS::Num` (int or float), `TS::Int`, `TS::Float`, `TS::Arr`, `TS::Map`, `TS::Fn`, `TS::Ptr`, `TS::Any`, combined with `|`.
* inside the lambda the types are already guaranteed, so `args[0].asString()` can't fail. optional parameters are just absent, hence the `args.size()` test.
* return a `Value`. for numbers, `Value(int64_t)` is an exact **Int** and `Value(double)` is a **Number** (float). pick on purpose, they are different core types (see the [type system](type-system)). a bare `Value(42)` is *ambiguous* (int converts to int64_t, double and bool alike) and won't compile: write `Value((int64_t)42)` or `Value(42.0)`.
* embr has **no bool and no nil** core type, by design. return `1`/`0` for yes/no, and raise an error or take a default for "missing" (see `os_getenv`, `rand_choice`).

### A function that changes its argument

a native normally gets copies, so changing an argument changes nothing for the caller. for a function that should change the caller's array or map (an `append`), declare the parameter with `Param::io` and take the `Value` it points at from `inoutTarget`:

```cpp
interp->bindSig("hello_append", {Param::io("arr", TS::Arr), Param::req("val")},
[](const std::vector<Value>& args) -> Value {
    Value& arr = inoutTarget(args[0], args[1].nestDepth);   // the caller's variable, not a copy
    arr.arrayAppend(args[1]);                               // keeps the nesting depth right
    return Value((double)arr.asArray().size());
});
```

scripts call it as `hello_append(&list, 3)`. two rules: keep the value's type, and don't call back into script code from inside (that could resize the container the pointer lives in). use the `Value` primitives (`arrayAppend`, `arraySet`, `mapSet`, ...) instead of editing `std::get<...>(data)` yourself, so `nestDepth` stays correct.

## 4. raise errors, don't crash

```cpp-check
raiseError("hello_counter_add", "n must be an integer, got " + args[1].formatAsString());
```

`raiseError` throws an `EmbrError`. a script catches it with `try`/`catch` and sees `e["message"]` and `e["kind"]` (the first argument). **nothing can catch a segfault**, so turn every failure you can see coming into a `raiseError`: null or out-of-range inputs, NaN or huge numbers before casting to an integer (a raw `(int64_t)x` on NaN is undefined behavior), malformed text, a closed handle. the [json](plugin-json) and [ffi](plugin-ffi) plugins were audited for exactly this.

## 5. opaque handles: typed pointers, never maps

if your plugin hands out a resource (a counter, a file, a connection), return a **typed pointer**:

```cpp-check
struct Counter { int64_t value = 0; };

interp->bindSig("hello_counter", {},
[](const std::vector<Value>&) -> Value {
    return Value::makeUserdata<Counter>("hello.counter", Counter{});
});

interp->bindSig("hello_counter_get", {pPtr("c")},
[](const std::vector<Value>& args) -> Value {
    return Value(args[0].userdata<Counter>("hello.counter")->value);
});
```

* **never** represent a handle as a map like `{"__type": "counter"}`: a script can forge that by hand and pass it back in. a typed pointer can't be made up, and `userdata<T>(tag)` raises a clean error on any tag mismatch (try `hello_counter_get({"__type": "hello.counter"})`, the example test does).
* put the plugin name in the tag: `"hello.counter"`, `"ffi.lib"`, `"types.desc"`.
* `makeUserdata` puts the object in a `shared_ptr` owned by the `Value`. it is freed when the last copy of the handle goes, so most handles need no `close()`. if `.ptr` itself has to be a usable raw address (like buffers passed to `ffi_call`), put a wrapper struct in `TypedPtr::owner` instead.
* a script can give a tag behavior with *dunder* globals (`__hello_counter_str`, `__..._add`, ...), see the [type system](type-system).

## 6. calling back into script code

```cpp-check
interp->bindSig("hello_map_sum", {pArr("values"), pFn("fn")},
[interp](const std::vector<Value>& args) -> Value {
    double total = 0;
    for (const Value& v : args[0].asArray()) {
        Value r = embr::invoke(*interp, args[1], {v});
        if (!r.isNumeric())
            raiseError("hello_map_sum", "fn must return a number, got " + r.typeName());
        total += r.asNumber();
    }
    return Value(total);
});
```

always call through **`embr::invoke`**, never a specific backend's `Runner`/`VmRunner`: that one call works under the tree-walker, the VM, and for typed pointers with a `__<tag>_call` dunder. give the parameter `TS::Fn | TS::Ptr` so a callable pointer is accepted too. a script error thrown by the callback travels as an `EmbrError` through your code, **but not through C code**: if you hand a callback to a C library (like `ffi_callback` does), catch everything at the C boundary and rethrow after the call returns.

## 7. threads

plugins that run script code on worker threads (`parallel`, `async`) give every thread its **own `Interpreter`**. only plain data crosses (numbers, strings, arrays/maps of those, and explicitly shared handles). if you keep process-global state, make it `thread_local` or guard it with a mutex (see `embrmath`'s generator and `async`'s pool). don't write to `std::cout` from a worker thread, the test harness swaps its buffer, so that isn't safe. the plugin loader's own banner goes to `std::cerr` for that reason.

## 8. plugins are independent

plugins have **no runtime dependency on each other**: `import "ffi"` must work without `embrtypes` ever loading. where two plugins have to agree on what a value means (like the `"bool"`/`"nil"` tagged pointers shared by `embrtypes` and `json`), the convention is **copied** into both files with a "keep these in sync" comment. the one exception is sharing a real C++ type at compile time: a plain relative `#include "../other/other.h"`, which adds no link or load-order dependency.

## 9. test it

each plugin gets `tests/<name>_test.cpp`, a list of `{name, script, expected stdout}`:

```cpp
#include "harness.h"
int main() {
    using embr_test::Test;
    std::vector<Test> tests = {
        { "hello_greet: default greeting",
          "print(hello_greet(\"world\"))\n",
          "Hello, world!\n" },
    };
    return embr_test::runSuite("mything plugin test suite", tests, {"embrlib", "mything"});
}
```

the last argument lists the plugins imported once before all tests (add `embrlib` for `len`, `str`, `error`, ...). then register it in `tests/CMakeLists.txt` with **both** lines:

```cmake
add_embr_test(mything)
add_dependencies(test_mything mything_plugin embrlib_plugin)
```

the `add_dependencies` line is what makes CTest build the plugin before running the test. on a dual-backend build each suite is registered twice (`mything_tw`, `mything_vm`) and every test runs on both. each registered test has its **own working directory**, so fixture files don't collide.

things the harness can't see (real C libraries through FFI, stdout written by native code, `os_exit`) belong in a manual smoke script run under both `embr` and `embr --vm`, *on top of* CTest.

stress the concurrency and error paths too: `tools/fuzz/run.sh` (frontend, JSON and a tree-walker-vs-VM comparison) and a `-fsanitize=thread` build of your suite have each found real bugs that unit tests missed.

## 10. document it

add a `Plugin-mything` page to this wiki (a table of the functions and what they do when something goes wrong, like the other plugin pages), add it to the list on the [plugin reference](plugin-reference) page, and add a row to the [import name index](import-name-index).

## checklist

- [ ] `plugins/mything/mything.cpp` ending in an `EMBR_PLUGIN` block, and `add_plugin(...)`
- [ ] every function through `bindSig`, every failure path a `raiseError` (no casts of unchecked doubles, no unchecked pointers)
- [ ] handles are typed pointers with a tag that starts with the plugin name
- [ ] callbacks go through `embr::invoke`
- [ ] `tests/mything_test.cpp` + `add_embr_test` + `add_dependencies`, and it passes on both backends
- [ ] zero-warning build (the project builds with `-Wall -Wextra -Wpedantic`, CI adds `-Werror`)
- [ ] the wiki page, the Plugin Reference entry and the Import Name Index row
