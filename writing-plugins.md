# writing an embr plugin

a plugin is a shared library (`.so` / `.dylib` / `.dll`) that embr `dlopen`s when a script says `import "name"`. this page builds one from scratch. everything here is real code: [`examples/hello/hello.cpp`](https://github.com/la-creatura/embr-lang/blob/main/examples/hello/hello.cpp) is the finished plugin, it is compiled by the normal build, and [`examples/plugin_hello.embr`](https://github.com/la-creatura/embr-lang/blob/main/examples/plugin_hello.embr) exercises it in CTest on every backend. so if this page and the api ever disagree, a test fails.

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

that builds `bin/<platform>/plugins/mything.so`. (the examples use the same function from `examples/CMakeLists.txt`.) re-run `cmake --preset linux-debug` after adding a file, a plain `cmake --build` won't notice a new target.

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

scripts call it as `hello_append(&list, 3)`. two rules: keep the value's type, and don't call back into script code from inside (that could resize the container the pointer lives in). use the `Value` primitives (`arrayAppend`, `arraySet`, `mapSet`, ...) instead of editing `std::get<...>(data)` yourself. they keep `nestDepth` correct and copy the data first when another `Value` shares it (`arrayMut()`, `mapMut()` and `strMut()` do the same). never write through the reference `asArray()` or `asString()` gives you.

## 4. raise errors, don't crash

```cpp-check
raiseError("hello_counter_add", "n must be an integer, got " + args[1].formatAsString());
```

`raiseError` throws an `EmbrError`. a script catches it with `try`/`catch` and sees `e["message"]` and `e["kind"]` (the first argument). **nothing can catch a segfault**, so turn every failure you can see coming into a `raiseError`: null or out-of-range inputs, NaN or huge numbers before casting to an integer (a raw `(int64_t)x` on NaN is undefined behavior), malformed text, a closed handle. the [json](plugin-json) and [ffi](plugin-ffi) plugins were audited for exactly this.

## typed bindings

when a function takes plain numbers, ints or strings and gives one value back, bind it with `bindTyped` and write it as an ordinary C++ function. the parameter list, the checks and the result type come from the signature, so there is nothing to keep in step.

```cpp
interp->bindTyped("math_sqrt", {"x"}, +[](double x) { return std::sqrt(x); });
interp->bindTyped("str_count_chars", {"s"}, +[](const std::string& s) -> int64_t { return (int64_t)s.size(); });
```

the names are the parameter names in error messages. what a C++ type means in a script:

| C++ parameter | takes |
|---|---|
| `double` | a number; an int is turned into a float |
| `int64_t` | an int only |
| `const std::string&` | a string |
| `const Value::array_type&` | an array |
| `const Value::map_type&` | a map |
| `const Value&` | anything |

and a result of `double` is a float, `int64_t` an int, `std::string` a string, `bool` an int (1 or 0), `Value` anything, and `void` gives 0. the checker knows all of it before the script runs, and a call with a value of the wrong type is refused with the usual message. the function must be a leaf, like `bindSpan`'s: it can't call back into script code.

a function that needs the interpreter (to look up a `__tag_len`-style hook, say) takes it as its first C++ parameter, which is not one of the script's: `interp.bindTyped("len", {"val"}, +[](Interpreter& in, const Value& v) -> Value { ... })`. it gets the interpreter the native was bound in.

a native with up to four such parameters is also called straight from the VM when a call names it, with no `std::function` and no signature check, because the types were already tested on the spot. that makes a call to a small numeric function about twice as cheap, and one that takes a string or an array about 60 instructions cheaper than the same function bound with `bindSpan`. use `bindSpan` or `bindSig` for what a plain signature can't say: in-out arguments, optional or variadic parameters, a parameter that takes more than one type (`str|arr`), a number that may also be a float where an int is wanted (`int64_t` takes only an int, `bindSpan` can go through `numToInt64`), and a result whose type depends on the arguments. `EMBR_NO_TYPED=1` binds every typed native the ordinary way, to compare the two or to check that they answer alike.

## result types

a signature describes the arguments. to also say what a function gives back, call `setResultTypes` once at the end of `EMBR_PLUGIN`. the checker then knows what `x = hello_greet("a")` makes, and the VM can skip some checks.

```cpp-check
interp->setResultTypes({{"hello_greet", TS::Str}, {"hello_describe__1", TS::Str}, {"hello_describe__2", TS::Str}});
```

a function whose result depends only on its arguments, and that changes nothing (no files, no time, no randomness, no calls back into the script), can say so with `setPure`. a `const` may then call it while the script is compiled (see [syntax](syntax), `const`). a function the plugin does not list is never called that way.

```cpp-check
interp->setPure({"hello_greet"});
```

a function that returns an array or a map can say what it holds with `setResultElems`, and one that hands back the container it was given (`push(list, x)` returns the list) says which argument with `setResultLike`. a parameter that has to fit what another argument holds (the `x` of `push(list, x)`) sets `elemOf` to the number of that argument, so `push(numbers, "s")` is refused before the script runs when `numbers` is an `arr<int>`.

```cpp
interp->setResultElems({{"str_split", TS::Str}});          // an arr<str>
interp->setResultLike({{"push", 0}, {"reverse", 0}});      // gives back argument 0, changed
Param val = Param::req("val", TS::Any);
val.elemOf = 0;                                            // has to fit the elements of argument 0
```

only claim a type when every way out of the function returns it. the VM checks the claim on every call and raises an `internal error` when it is wrong, so a wrong claim is found fast. leave a function out when it can return different types. counts and lengths are `TS::Int`; yes/no answers are a float, 1 or 0.

## overloads

two functions whose names are the same up to `__` and a number are one **overload group**. a script calls the bare name and embr picks the member from the argument types, before the script runs when it can, and when the call happens when it can't.

```cpp-check
interp->bindSig("hello_describe__1", {pStr("text")},
[](const std::vector<Value>& args) -> Value {
    return Value("a string of " + std::to_string(args[0].asString().size()) + " bytes");
});
interp->bindSig("hello_describe__2", {pNum("n")},
[](const std::vector<Value>& args) -> Value {
    return Value("a number, doubled it is " + formatNumber(args[0].asNumber() * 2));
});
```

`hello_describe("abc")` runs the first, `hello_describe(21)` the second, and `hello_describe([1])` is an error that lists both. rules:

* the number is part of the name and is never reused. a script that calls `hello_describe__2` always gets that function, so add `hello_describe__3` instead of changing one. binding the same numbered name twice raises an error.
* every member needs a signature (`bindSig`). a native without one says nothing about its types, so it can't be told apart.
* give each member its own `setResultTypes` entry. a call that is resolved before the script runs has the type of the member it picked.
* the group name itself (`hello_describe`) can't also be a plain function.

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
* a count, a length, an index, a code point or a status is an `int`: return `Value((int64_t)n)`, not a `double`. a variable takes the type of its first value, so `n = 0` followed by `n = n + len(x)` only works if `len` gives an int. a measurement, a ratio or anything fractional is a float.
* `makeUserdata` puts the object in a `shared_ptr` owned by the `Value`. it is freed when the last copy of the handle goes, so most handles need no `close()`. if `.ptr` itself has to be a usable raw address (like buffers passed to `ffi_call`), put a wrapper struct in the handle's owner instead (`TypedPtr(ptr, tag, shared_ptr)`, read back with `asPointer().owner()` or `ownerPtr()`).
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

always call through **`embr::invoke`**, never a specific backend's `VmRunner`: that one call works whichever backend runs the callback, and for typed pointers with a `__<tag>_call` dunder. give the parameter `TS::Fn | TS::Ptr` so a callable pointer is accepted too. a script error thrown by the callback travels as an `EmbrError` through your code, **but not through C code**: if you hand a callback to a C library (like `ffi_callback` does), catch everything at the C boundary and rethrow after the call returns.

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

the `add_dependencies` line is what makes CTest build the plugin before running the test. each suite is registered once per backend (`mything_vm` today, and a `mything_<name>` for every backend added later). each registered test has its **own working directory**, so fixture files don't collide.

things the harness can't see (real C libraries through FFI, stdout written by native code, `os_exit`) belong in a manual smoke script run with `embr`, *on top of* CTest.

stress the concurrency and error paths too: `tools/fuzz/run.sh` (frontend, formatter, JSON, generated programs and the plugins) and a `-fsanitize=thread` build of your suite have each found real bugs that unit tests missed.

## 10. say what the plugin is

every plugin describes itself: a name, a version, a one line description, the capabilities it needs, and a doc line for each function. embr reads this **before it runs any of your code**, so it can refuse a plugin that needs something the host denies (`--sandbox`, `--deny-caps=network`), and so `embr plugins`, `embr plugin NAME`, the `embrmeta` plugin and the language server's hover can show it. a C++ plugin says it with one macro at the end of its source:

```cpp-check
EMBR_PLUGIN_INFO("hello", "1.0.0", "the worked example for the writing-plugins wiki page", EMBR_CAP_NONE, EMBR_CAP_NONE,
    {"hello_counter", "a new counter handle, starting at 0"},
    {"hello_counter_add", "adds n to the counter and gives back the new total"},
```

the arguments are the name a script imports, the version, the description, the capabilities the plugin **needs**, and the capabilities it **only uses when they are allowed**. then one `{"name", "doc"}` for every function the plugin binds. a signature is not written: embr reads it from the function you bound, so it cannot go stale. the doc line is the part a signature cannot say (what it returns when something is missing, what it raises). `tools/docs/check_wiki.py` fails the build when a function has no doc line, or a function and the plugin's wiki page disagree.

the capabilities, and when to claim one:

| capability | claim it when the plugin... |
|---|---|
| `EMBR_CAP_FILESYSTEM` | reads, writes, lists or removes files or folders |
| `EMBR_CAP_NETWORK` | opens a network connection |
| `EMBR_CAP_PROCESS` | starts programs, exits the process, or sends signals |
| `EMBR_CAP_ENV` | reads or changes environment variables or the working folder |
| `EMBR_CAP_THREADS` | starts threads |
| `EMBR_CAP_NATIVE` | loads or calls other native code (like `ffi`) |

claim every capability the plugin **needs**: a host that denies one will refuse the whole plugin. if only some functions need one, and the rest work without it, claim it in the second list instead (`optional capabilities`), so the plugin still loads where the capability is denied, and make those functions check the policy when they run and raise a clear error, as `embrlib`'s file functions do (they raise `file access is disabled in this sandbox` when `interp.pluginPolicy.fileIo` is off). a plugin with no description at all still loads, but a host that denies any capability refuses it, because it cannot check what it needs.

the macro also exports two texts. the **build id** is the exact toolchain: the compiler, the standard library and the C++ interface number (`embr::kCxxAbiVersion`). the **C++ ABI tag** (`embr::abiTag()`, `embr abi` prints it) is the short name of what the plugin and embr must share to use each other's objects: the object ABI family, the C++ runtime and its major version, and what changes layouts (`cxx1-itanium-libstdcxx13`, `cxx1-msvc-v143`). embr loads a plugin whose tag equals its own, whichever compiler made it: a plugin built with clang loads into an embr built with gcc when both use libstdc++ 13. when the exact toolchains differ it prints a warning that names both (`EMBR_NO_ABI_WARNINGS=1` hides it). a plugin with another tag is refused, with both tags in the message, instead of crashing on a layout it does not share. so build a plugin with a compiler of the same ABI as the embr that will load it. raise `kCxxAbiVersion` (in `core/plugininfo.h`) when you change the C++ interface in a way the tag does not show. a package can hold a build for each ABI, see [packages](package-format).

### the version of a plugin

the version is about what a script can see, as `MAJOR.MINOR.PATCH`:

| you... | raise |
|---|---|
| removed a function, or changed its signature (a parameter, a type, the result) | MAJOR |
| added a function | MINOR |
| fixed a bug, changed a doc line, made it faster | PATCH, or leave it |

`tools/plugins/api.lock.json` records the version and every function signature of each plugin and shipped module, and the test `plugin_api_lock` fails when the build and the lock disagree, saying what changed. after changing a plugin, change its version in `EMBR_PLUGIN_INFO` (or `__module__`), then run `python3 tools/plugins/api_lock.py update bin/linux/embr`. until plugins are first released (published for `embr pkg`) the lock says `"_released": false` and nothing is enforced: change the interface and the version freely, and just run `update`. once it is set to `true`, the update **refuses** to write the lock if the version did not move far enough for what changed (`added num_fixed, so raise the MINOR version`). the C++ build id and the plugin interface number are separate: the loader checks them, not this version.

## 11. document it

add a `Plugin-mything` page to this wiki (a table of the functions and what they do when something goes wrong, like the other plugin pages), add it to the list on the [plugin reference](plugin-reference) page, and add a row to the [import name index](import-name-index).

## plugins in C

a plugin does not have to be C++. `include/embr_plugin.h` is a plain C header: a plugin built with it needs no C++ compiler and not the compiler or standard library `embr` was built with, so it can also be written in anything that makes a C shared library (rust, zig, go). the worked example is `examples/hello_c/hello_c.c`, built and run by CTest like `examples/hello/hello.cpp` is.

a C plugin is a table. it exports one function, `embr_plugin_info()`, that returns a pointer to a struct of data: the plugin's name, version, description, the capabilities it needs, and for every function its name, a doc string, the parameter types, the result types and the code. `embr` reads the table and binds the functions, nothing of the plugin runs at load. a library with `embr_plugin_info` is read as a C plugin, one with only `embr_register` is a C++ plugin.

a function looks like this:

```c
static int twice(EmbrCtx* ctx, const EmbrValue* args, size_t n, EmbrValue* out) {
    return embrp_set_int(ctx, out, embrp_to_int(ctx, &args[0]) * 2);
}
```

- **values.** `EmbrValue` has the same layout as embr's own 16 byte `Value`, so the arguments are passed as they sit, nothing is copied. read them with `embrp_to_int`, `embrp_str`, `embrp_array_at`, `embrp_map_get`, `embrp_ptr_get`. never poke at the fields of a string, array or map: only `embr` may touch the counted box behind it.
- **results.** write the result into `*out` with `embrp_set_*`. a value you build in the middle (an element of an array) goes in a slot from `embrp_temp`, which lives until the function returns. you never retain or release anything.
- **errors.** a nonzero return after `embrp_fail(ctx, "message")`. the script sees an ordinary error it can catch. a failing `embrp_set_*` call (a value nested too deeply) records its own error, so returning its code is enough. no exception ever crosses the boundary.
- **handles.** `embrp_set_ptr(ctx, out, p, "myplugin.thing", finalize)` makes a tagged pointer value, `embrp_ptr_get(ctx, v, "myplugin.thing")` gives `p` back or NULL for any other tag. `finalize` runs when the last copy is gone.
- **keeping a value.** a value is only valid during the call. `embrp_root(ctx, v)` keeps a copy alive for the gc until `embrp_unroot`. a function is a leaf: it cannot call script code.
- **types.** a parameter or result is a set of `EMBR_T_*` bits. `embr` checks the arguments before it calls the function.
- **metadata.** `abi_version` is `EMBR_PLUGIN_ABI_VERSION`. `embr` refuses a plugin with another number and says to rebuild it. `capabilities` is a set of `EMBR_CAP_*` bits (filesystem, network, process, env, threads, native code) the plugin needs: a host that denies one refuses the plugin before it binds anything. `optional_capabilities` are the ones it only uses when allowed. each function has a `doc` line, and `embr plugin NAME` prints the table. a C++ plugin exports the same table through `EMBR_PLUGIN_INFO` (a function with no `fn` documents one its `embr_register` binds), see "say what the plugin is" above.

- **speed.** a function with at most four fixed parameters (none optional or variadic) is bound for the VM's typed call: the VM checks the argument types from the `EmbrParam` table and calls the function directly, with no `std::function` and no signature check. `EMBR_NO_TYPED=1` turns that off, to compare. an `EmbrValue` that holds an int, a float or a tag is read straight from the struct, and a number is written into a fresh result slot without a call, so only strings and containers go through the table of host functions.
- **strings.** `embrp_set_str_alloc(ctx, slot, len)` makes the result string and gives back where to write its bytes, so a function that builds text does not build it somewhere else and copy it (a copy of a 2 MB result is the difference between faster and slower than the C++ version). `embrp_to_string` gives any value as text, the way `print()` shows it, for a function like `str_format` that takes any argument.
- **lists.** `embrp_array_len` and `embrp_array_at` read an array and also a `vec` handle (any handle that gave an array view), where it is. `embrp_array_push_str` and friends add to an array without a temp slot, `embrp_map_set_str` sets a map entry (its key has a length, so it may hold NUL bytes). `result_elem` in `EmbrFunc` says what the elements of an array result always are, for the static type checker.
- **bulk calls.** three calls were added to the end of the table after the first version (same interface number, so an old plugin still loads, and a new plugin on an old `embr` asks first with `embrp_has_bulk(ctx)`). `embrp_array_data(ctx, v, &len)` gives the elements of an array as one block of `EmbrValue`, read only, valid until the function returns (a lazy range is made first), so a loop reads the tag and the number straight from memory instead of calling `embrp_array_at` for each: 10 to 14 times faster over a long array. `embrp_array_push_ints` and `embrp_array_push_floats` append a block of numbers in one call.
- **error kinds.** `embrp_fail_kind(ctx, "value", "message")` is `embrp_fail` with a kind of your own: the script's `e["kind"]` is `"value"` instead of the name of the function. on an old `embr` it falls back to `embrp_fail`.
- **streams and script arguments.** five calls were added after those (ask first with `embrp_has_stdio(ctx)`): `embrp_script_arg_count` and `embrp_script_arg` give the words after `--` on the command line, `embrp_stdio_write(ctx, fd, p, n)` writes raw bytes to stdout (fd 1) or stderr (fd 2) in order with `print()`, `embrp_stdio_flush` flushes stdout, and `embrp_stdin_read(ctx, buf, n)` reads up to `n` bytes of stdin and waits until they came, so fewer means end of input. the `os` plugin uses them, and they go through the host's own streams, so an embedder that redirects them still sees the output.
- **init.** an optional `init` in `EmbrPluginInfo` runs each time the plugin is imported into an interpreter, before its functions are bound (the `unicode` plugin uses it for `setlocale`).

ten plugins are written this way: `encoding`, `csv`, `json`, `path`, `fs`, `regex` (with an engine file, `rx.c`), `unicode`, `os`, `random` and `time` (each `plugins/<name>/<name>.c`). the last five were moved so that compiled code can call them. all link only libc. they were moved over from C++ one at a time and each was measured against the C++ version in the same build before it was kept (release, best of 5, pinned core):

| | C | C++ |
|---|---|---|
| csv parse of 4 MB (60,000 rows) | 35 ms | 45 ms |
| csv parse into maps | 64 ms | 72 ms |
| csv stringify | 10.5 ms | 19 ms |
| `sha256`, `crc32`, base64, hex on 400 KB | 85 ms | 101 ms |
| json parse of 7.7 MB | 57 ms | 56 ms |
| json validate 7.7 MB | 14 ms | 75 ms |
| json stringify 7.7 MB (compact, pretty) | 43, 47 ms | 59, 66 ms |
| `path_basename`, `dirname`, `extname`, `stem` on 5 paths, 100,000 times | 146 ms | 360 ms |
| `path_normalize` and `path_join` on 5 paths, 100,000 times | 149 ms | 402 ms |
| `path_relative`, 100,000 times | 25 ms | 81 ms |
| `fs_exists` and `fs_is_dir`, 300,000 calls | 132 ms | 221 ms |
| `fs_list_dir` of 300 files, 300 times | 24 ms | 46 ms |
| `fs_mkdir` and `fs_remove`, 5,000 times | 60 ms | 63 ms |
| `fs_join`, `basename`, `dirname`, `extname`, 100,000 times | 35 ms | 79 ms |
| 100,000 tiny `json_parse` calls | 55 ms | 44.5 ms |
| a tiny call (`crc32("hello")`, `unicode_len("héllo")`) | about 3 to 5 ns more | |

`json_valid` is much faster in C because it only checks and builds nothing (the C++ version parsed the whole document and threw it away). a tiny `json_parse` costs about 100 ns more in C: that is a fixed cost per call (the call setup and the host calls that build each value), so it only matters for documents of a handful of values.

`path` and `fs` were the big wins, because the C++ versions built a `std::filesystem::path` for every call and the C versions only scan the bytes. the C versions give the same answers as `std::filesystem` (the first versions were built on it): they were compared on tens of thousands of generated paths, odd ones with repeated slashes and a double-slash root included, and `path` is also fuzzed against `std::filesystem`. `fs` needed one more call from the host, `embrp_script_dir`, because a relative path resolves against the folder of the running script.

a C function reads a string through the host table and builds results through it, so a call on a tiny string costs a few nanoseconds more than a `bindTyped` function, and work on big strings or lists is faster, since the C code scans the bytes in place and builds each result once. `str` was ported and measured too, and stayed C++: the C version was a little faster on `upper`/`lower`, `split` and `pad`, and 9 to 26 % slower on `strip`, `startswith`/`find`/`count`, `replace` and `format` (the most common string calls), about 3 % slower over all of them. the port also showed that the C++ `str_replace` was quadratic (1.1 seconds on a 2 MB string with 45,000 matches against 0.8 ms), which was fixed in the C++ plugin. `regex` moved because it has its own engine in C (with a backtracking matcher for backreferences and lookahead) and is 2 to 15 times faster than the old plugin, which spent its time in `std::regex`. `unicode`, `os`, `random` and `time` moved anyway, because compiled code can only call a plugin written against this interface, and the cost was measured: release, best of 5, one core, C against the old C++ plugin. `unicode_len` on a word 27 % slower (8.8 to 11.2 ms for 300,000 calls), `unicode_valid` on 1.5 MB 60 % slower, `unicode_chars` on 1.5 MB 27 % faster, `os_getenv` 9 % slower, `os_pid` and `os_exec` the same, `rand_uuid4` the same, `rand_shuffle` of 200,000 items 44 % slower (the items are copied one call each), `rand_choice` 15 % slower, `time_monotonic` and `time_now` 5 % slower, `time_format` 28 % slower, and `time_parse` 2.5 times faster. `time_parse` is a port of libstdc++'s `std::get_time` and was compared with the old plugin on 40,000 generated formats and inputs: the answers are the same, except for a week number 0 with `%U`/`%W` and `%w`, where the old plugin read outside its own table. seeded `random` functions give the same shuffles as before. the rest cannot move: `http` is built on a C++ library, and `table`, `vec`, `embrtypes`, `gc`, `coroutine`, `parallel`, `async`, `embrmeta`, `embrlib` and `ffi` work on embr's own C++ types or call script code, which the C interface does not offer. the rule used: keep the C version when it is not slower on what the plugin mostly does, unless the plugin has to be callable from compiled code.

the host side is in `include/embr/core/cplugin.h`. the other direction, a C program that embeds `embr`, is `include/embr_c.h`.

a finished plugin can be shipped as one file for every platform with `embr pack`: a [package](package-format) holds the library for each platform and what the plugin says about itself, so a tool can read its description without opening it.

## checklist

- [ ] `plugins/mything/mything.cpp` ending in an `EMBR_PLUGIN` block, and `add_plugin(...)`
- [ ] every function through `bindSig`, every failure path a `raiseError` (no casts of unchecked doubles, no unchecked pointers)
- [ ] handles are typed pointers with a tag that starts with the plugin name
- [ ] callbacks go through `embr::invoke`
- [ ] `tests/mything_test.cpp` + `add_embr_test` + `add_dependencies`, and it passes on every backend
- [ ] zero-warning build (the project builds with `-Wall -Wextra -Wpedantic`, CI adds `-Werror`)
- [ ] `EMBR_PLUGIN_INFO` with the capabilities it needs and a doc line for every function
- [ ] the wiki page, the Plugin Reference entry and the Import Name Index row
