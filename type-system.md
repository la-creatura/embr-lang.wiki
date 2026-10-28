# 4. type system and values

### core types (7 total)

a `Value` is **16 bytes**: an 8 byte payload, the nesting depth, and a one byte type. the core `TypeTag` is a bitmask of that type number, so `tag()` is a shift:

| tag        | bit     | C++ representation                    |
|------------|---------|----------------------------------------|
| `Number`   | `1<<0`  | `double` (float)                       |
| `Int`      | `1<<1`  | `int64_t` (exact integer)              |
| `String`   | `1<<2`  | counted box holding a `std::string`    |
| `Array`    | `1<<3`  | counted box holding a `std::vector<Value>` |
| `Map`      | `1<<4`  | counted box holding a `std::unordered_map<std::string,Value>` |
| `Callable` | `1<<5`  | counted box holding a `Callable` (native or script) |
| `Pointer`  | `1<<6`  | counted box holding a `TypedPtr{void* ptr, Tag type, shared_ptr<HandleData> h}` |

a number or an int sits in the payload itself, so copying and destroying one touches nothing else. for the other five the payload points at a box with an atomic reference count (`StrBox`, `ArrBox`, `MapBox`, `FnBox`, `PtrBox` in `core/value.h`). the count is atomic because `parallel` and `async` hand values to other threads.

strings, arrays and maps are shared when a `Value` is copied (the box's count goes up), and copied only when someone writes to one that another `Value` still holds (copy on write). to a script they are plain values: `b = a` then changing `b` never changes `a`, and strings can never change at all (`s[0] = "z"` makes a new string). a copy costs one reference count, so passing a big array to a function or looping over it does not copy it. a `Tag` is a pointer to a tag string that lives for the whole run, so copying a handle copies one pointer and comparing two tags is usually one pointer compare.

`Number` and `Int` are **separate** core types: `5` is an `Int`, `5.0` is a `Number`.

**nesting limit.** an array or map nested more than **1000** levels deep can't be built. the constructor that would make it raises a catchable error (`value nested too deeply (max depth 1000)`). copying, comparing, printing and destroying a value each recurse once per level, so without a bound a script like `a = []; while ...; a = [a]; end` could build a value that overflows the native stack (a core dump that no `try` can catch). the depth is cached in `Value::nestDepth` (set by the array/map constructors in one pass over the elements), so the check never needs a recursive walk. `json_parse`/`json_stringify` use the same 1000 cap.

### static type checking

**the rule.** a variable has the type of its first value, and a value of another type is an error. there is no `auto`: a plain assignment already does it. `x = 1` makes `x` an `int`, so `x = "a"` is an error, and so is `x = 2.5` and `x = x / 2` (a division is always a float). `num` is the union of `int` and `float`, and it behaves like one: to hold both, declare it, `local num x = 1`. a declared type is just as exact (`local int n = 5` then `n = 2.5` is an error), and `local any x = 1` allows anything. a function parameter without a type is not checked when it is assigned, one with a type is.

the rule is enforced in two places, and both use the same one. before the script runs, `embr` looks for mistakes in the code (`core/typecheck.h`): `embr check` shows all of them with a line and column, and `embr script.embr` stops at the first, before anything runs. then, while the script runs, a value the checker could not see (the result of a native, an array element, a variable another function writes) is tested when it is stored, so `x = [5][0]` fixes `x` as an `int` too, and `x = ["s"][0]` later raises a catchable error.

the checker only reports a mistake that can never be right: the type of the value and the type of the variable share nothing. a value that is only *maybe* the wrong type is left to the run-time test, so the checker never refuses a program that could have worked. int arithmetic may overflow into a float, so `x = x + 1` is not a mistake for the checker. at run time an overflow into an int variable is an error, like any other float.

what it reports:

* a value of the wrong type assigned to a variable, a typed parameter (`f("x")` for `fn f(a: int)`), or a declared return type
* too few arguments to a function in the same file
* the arguments of a native with a signature, the way the VM checks them when it makes the call: how many, their types, and `&` where a native changes an argument in place (`append(&list, 3)`)
* an operation no value of that type can do: `"a" - 1`, `[1] * 2`, `-"s"`, indexing a number, calling a number, an array index that is not a number, a map key that is not a string

**what it can see.** literals, arithmetic (`int + int` is `int` or `float`, `/` is a float), comparisons and `!` (an int, 0 or 1), the declared or worked-out return type of functions in the same file, the type of a variable, and the names the interpreter already has: a global an earlier file or REPL line made keeps the type it was given (and the element type of an array or map), so `shared = 1` in one file and `shared = "x"` in the next is an error. a global that this file assigns further down is known to the functions above it, and a function that gives a global made before it another type is an error. the result of a native whose plugin declared one (`len` is an `int`, `str_upper` a `str`, `fs_list_dir` an `arr`). what it cannot see is `any`, and `any` is never an error: names from files it cannot read, natives that did not declare a result, the elements of an array whose contents it does not know.

**plugins.** the checker needs a plugin's signatures, and plugins are imported while a script runs. so for the script you run, `embr` registers the plugins named by `import "name"` at the top of the file before it checks it (a plugin that is not allowed, or fails to load, is left for the import to report when it runs). a script module imported later, or code in the REPL, is checked with whatever is loaded by then.

**untyped parameters take their types from the calls**, when every call can be seen. `fn f(a)` that is only ever called by name as `f(1)` has `a` as an `int` inside. a function counts as fully visible when it is declared inside another function and never used as a value, or when it is top-level in the script you run (the file is then the whole program) and the file imports no script module and starts no worker. a top-level function in a module, or one that is passed around as a value, keeps `any` parameters, because some other code could call it. a parameter called with several types takes all of them.

an interpreter keeps the types of its globals for as long as it lives, so code that reuses one global name for different types needs an interpreter of its own each time (the test suites do this: every test snippet gets a fresh one).

### element types

an array or a map can say what it holds: `arr<int>` is an array of ints, `map<str>` a map whose values are strings, `arr<arr<float>>` an array of arrays of floats. write one wherever a type goes: `local arr<int> xs = []`, `fn f(a: arr<str>) -> map<int>`. for a rest parameter (`...n: int`) the type says what each argument is, so `n` is an `arr<int>`. there is no syntax for a union of element types, so `arr<num>` is the widest you can say besides `arr<any>`. write a space between the closing `>` and an `=`, because `>=` is one token.

a literal works out its own element type: `[1, 2]` is an `arr<int>`, `{"a": 1.5}` a `map<float>`, `[1, "s"]` holds an int or a string, `[0...9]` is an `arr<int>`. an empty `[]` or `{}` says nothing about what will go in, so it takes anything, and it is how you start an array of a declared type: `local arr<int> xs = []`. as with variables, the first value fixes the type, so after `xs = [1, 2]` an `xs[0] = "s"` or a `push(xs, "s")` is an error. to hold more, declare it: `local arr<any> xs = [1, 2]`.

what is checked, before the script runs: a function handed to a function type has to take the same number of arguments, and its parameters and result must not be of a type that can never fit (`fn(a: str) -> int` does not go where `fn(int) -> int` is wanted). a lambda or function whose parameters have no type fits any type for them, and so does a result that is not written. a call of something that holds a function type is checked against it: the number of arguments, their types, and what comes out is the written result. a variable that only got its function from its first value keeps no function type (a later assignment may be a function of another arity), only a written type does. at run time only the number of arguments is checked, when a function is handed to a parameter of a function type; everything else is for the checker.

```embr-run
import "embrlib"
fn apply(f: fn(int) -> int, x: int) -> int
    return f(x)
end
fn make_adder(k: int) -> fn(int) -> int
    return fn(x: int) -> int
        return x + k
    end
end
print(apply(make_adder(5), 10))
two = fn(a, b) return a end
try
    apply(two, 1)
catch e
    print(e["message"])
end
```

```output
15
argument 'f' to 'apply': expected a function that takes 1 argument, but got one that takes 2 arguments
```

what is checked, before the script runs:

* a literal against the type it is going into: `local arr<str> n = ["a", 1]` points at the `1`
* a store into an element: `xs[i] = v` and `m["k"] = v`
* arrays handed over: an `arr<str>` where a parameter, a variable, a return type or a native wants an `arr<int>` (an array whose elements are not known is always accepted)
* the elements of a native's array argument: `push`, `append` and `insert` of embrlib take what the array holds
* what comes out: `xs[i]` has the element type, a `for x in xs` loop variable too, and the values of `for k, v in m`. a native can say what it returns (`str_split` is an `arr<str>`)

```embr-run
import "embrlib"
local arr<int> scores = []
append(&scores, 90)
append(&scores, 75)
total = 0
for s in scores
    total = total + s
end
print(total)
```
```output
165
```

an element type is a promise that the run time does not check: at run time an array is an array, and a typed parameter only tests that it got one. so what the VM skips is never built on one. a value read from an array is tested when it is stored, like any value the checker cannot prove. a program that breaks the promise through code the checker cannot see (an `any` value, a native without a declared signature) can get an error here that the run time would have let through.

two things keep a map's elements from being exact. a key the map does not have is looked up in its `__proto__`, so `m[k]` is not typed (it is `any`), and the key `__proto__` itself is not one of the values: `m["__proto__"] = base` is allowed in a `map<int>`.

### function types

`any` is the type of a value that is not one type, like what `json_parse` gives or an array such as `[1, "a"]`. `embr` accepts it anywhere. the compiler aembr gives it a real run-time form: a value of any type can be put in one, and an `any` is checked where a typed value is wanted (an error at run time if it is not that type).

a function value can say what it takes and gives: `fn(int, str) -> int`. write one wherever a type goes: `f: fn(int) -> int` for a parameter, `-> fn() -> int` for a result, `local fn(int, int) -> int add = ...`, or as an element, `arr<fn(int) -> int>`. only types are written, there are no parameter names. the result is optional: `fn(int)` does not say what comes back, and nothing about the result is checked. a result that is a function reads to the right, `fn(int) -> fn(int) -> int` returns a function. a plain `fn` still means any function.

### names from other files

`import "x.embr"` brings in the names that file makes at its top level, and the checker reads the file to know their types: a variable's type and what it holds, and what a function returns. a name the module declares with `local` is not brought in. a module it cannot find or read is just not known (`import` itself reports it when the script runs), and a mistake inside the module is reported when the module is checked, not here.

### overload groups

functions whose names are the same up to `__` and a number are one **overload group**: `fn show__1(x: int)` and `fn show__2(x: str)` are the group `show`. a call of the bare name picks one from the argument types. the author writes the number, and it is part of the function's name, so `show__2("a")` always means that function, and adding `show__3` never changes what an existing call does. a number is never reused. natives work the same way (`bindSig("name__1", ...)`, see [writing plugins](writing-plugins)).

how a call of `show(x)` is decided:

1. when every argument has one definite type (a literal, a typed variable, the result of a function with a known return type), the checker picks the member whose parameters take all of them and are the narrowest (`int` before `num` before `any`), and the call is compiled as a direct call of that member, with its result type. nothing is looked up when the script runs.
2. when no member can take the arguments, or two fit equally well, it is a compile error that lists the candidates (`no overload of 'show' takes (arr); candidates: show__1(int), show__2(str)`).
3. when the argument types are not known well enough (an `any`, a union), `show` is a runtime dispatcher: it takes the narrowest member that accepts the real arguments, and raises the same kind of error when there is none or a tie. a bare `show` is also a value, so `f = show` works and is dispatched.

what is not allowed: a plain `show` in the same file as `show__N` (or next to a native group of that name) is an error; a numbered function that is not at the top level of its file is just a function; a name like `utf8_2` (one underscore) or `a__01` (a leading zero) is not a group. a native without a signature can't be a member. parameters of the members are never inferred from calls when the call goes through the dispatcher.

### no boolean, no nil core type - by design, built as typed pointers

embr's core has **no bool or nil Value tag**, on purpose. the reasoning, from the header of `plugins/embrtypes/embrtypes.cpp` (which is the authority on this):

> "a boolean doesn't need arithmetic/comparison operators of its own beyond
> what any value already gets from `truthy()`, so it doesn't earn a place in
> the small, fixed TypeTag bitmask... instead true/false are a `"bool"`
> tagged pointer: false is a null pointer, true is a non-null one (a fixed
> sentinel address), which makes the existing `Value::truthy()` rule for
> pointers (non-null is truthy) do the right thing for free."

`nil` is the same idea: a `"nil"`-tagged pointer, also null (same address as `false`). `TypedPtr::operator==` compares **both** the raw address **and** the tag string (`core/value.h`), and that is what keeps `nil` and `false` apart even though both are `nullptr`: different tag, so `nil == false` is `0`. being a null pointer also makes `nil` **falsy**, by the ordinary "null pointer is falsy" rule that every typed pointer gets, no special case needed.

`true`'s non-null address is a **fixed literal sentinel** (`reinterpret_cast<void*>(1)`), not `&someStaticGlobal`, because a global's address is different in every loaded `.so`, while a literal bit pattern is the same everywhere. that matters because `json.c` builds its own independent copy of the same `"bool"`/`"nil"` tag convention for JSON `null`/`true`/`false` (a **duplicated convention, not a shared type**, see the [plugin binding API](plugin-binding-api)). since both use the *same* fixed sentinel, a `true` made by `embrtypes` and a `true` made by `json` compare equal **by identity**, just like both plugins' `false`/`nil` (plain `nullptr`).

printing shows the tag directly: `print(true)` gives `<bool 0x1>`, and `print(false)` / `print(nil)` give `<bool 0x0>` / `<nil 0x0>` (see "Printing typed pointers" below).

`true`, `false` and `nil` are plain global **values** (not functions, not keywords) installed by the `embrtypes` plugin, so you need `import "embrtypes"` to get them.

### truthiness (`Value::truthy()`)

- `Number`/`Int` `0` is falsy, any other number is truthy.
- an empty `String`/`Array`/`Map` is falsy, a non-empty one is truthy.
- a `Callable` is **always** truthy.
- a `Pointer` is truthy if its raw `.ptr` is non-null. this is what `true`/`false`/`nil` are built on (`false` and `nil` are both null, so both falsy, and `true` is the one non-null sentinel of the three).

### equality (`operator==`)

comparing two values of the same tag is structural (deep for `Array`/`Map`). two `Callable`s are equal only if they are the **same function object** (identity): `f == f` and `g = f; g == f` are true, but two separately created closures are not, even with identical source. that's deliberately not structural, because captured upvalues make structural equality ill-defined, and it lets callables be deduplicated or looked up in arrays/maps.
**comparing different tags** (including `Int` vs `Number`, like `5 == 5.0`) falls back to comparing the `formatAsString()` output of both sides. that is looser than the key-equality rule of a plugin like [`table`](plugin-table), which deliberately does *not* do this fallback.
**pointer equality compares both the raw address and the tag string** (`TypedPtr::operator==`): two null pointers with different tags (say `nil` vs `false`) are unequal, and two pointers with the same tag are only equal if they are literally the same address (`type_int() == type_int()` is `0`, since each call heap-allocates a fresh `TypeDesc`, same tag, different address).

### printing typed pointers (`formatAsString()`)

a tagged pointer prints as `<TAG 0xADDR>`, with the tag first, like `<nil 0x0>`, `<bool 0x1>`, `<table.handle 0x55a1b2c3d4e0>`. an **untyped** pointer (empty tag, like `ffi`'s `ptr_null()`) prints in the generic `<ptr 0xADDR>` form, since it has no type to lead with.

### dunder dispatch: operator/call overloading and map prototypes by tag

a typed pointer's tag can name a family of override functions. they are plain **globals** called `__<tag>_<op>` (`dunderName()`/`resolveDunder()` in `core/registry.h`), and they're used in four ways. the name is built by escaping the tag: every `.` becomes a single `_` and every real `_` is doubled to `__`. that way it's always a valid embr identifier that a script can define with plain `fn` syntax, even for a dotted plugin tag like `table.cpp`'s `"table.handle"` → `__table_handle_call`. (a plugin can still register a dunder for its own dotted tag straight from C++, since `bind()` takes any string, not a lexed identifier.) doubling the real `_` is what keeps this collision-free: just replacing `.` with `_` would give `"a.b_c"` and `"a_b.c"` the same name `"a_b_c"`, and one tag's override would silently fire for an unrelated tag. with escaping they come out different (`"a_b__c"` vs `"a__b_c"`).

1. **calling a non-callable typed pointer**: `p(...)` where `p` isn't `Callable` looks up `__<tag>_call`, and if it exists and is callable, calls it as `__<tag>_call(p, ...args)` instead of raising "value is not callable". this works for script calls (`Op::CALL` in `vm.h`) and for `embr::invoke()` itself, so a plugin calling back into a Value it was given gets the fallback too.
2. **arithmetic/comparison operators** (`+ - * / % > < >= <=`): if neither operand fits the built-in number/string rules, and either one is a typed pointer whose tag has a matching `__<tag>_<op>` global (op names: `add, sub, mul, div, mod, gt, lt, gte, lte`, and for the bit operators `band, bor, bxor, shl, shr`), it's called as `__<tag>_<op>(left, right)`. the left operand's tag is tried first, then the right's. **`==`/`!=` are deliberately not overridable**: they already have a structural fallback that always works (above), and letting a plugin override equality could break things that rely on it behaving the same everywhere (map/array comparison, `shared_table` key lookups, ...). unary `-` gets the same treatment for a non-numeric operand (`__<tag>_neg(operand)`), and so does `~` (`__<tag>_bnot(operand)`). unary `!` doesn't, because `truthy()` already has an answer for every value, so there is no "unsupported operand" case to fall back from, the way `-`'s `asNumber()` has one.
3. **indexing and `for`** (`__<tag>_index`, `__<tag>_setindex`, `__<tag>_iter`): `v[k]` on a typed pointer calls `__<tag>_index(v, k)` and the result is the value of the expression. `v[k] = x` calls `__<tag>_setindex(v, k, x)`, which must **return the object** (usually `v` itself): the assignment writes that result back into the variable the way it does for an array, so a function can also hand back a different object. `for x in v` calls `__<tag>_iter(v)` and loops over what it returns, an array, a map or a string, the same as for a core value. without the dunder an index or a loop over a typed pointer is the usual "cannot index" / "cannot iterate" error. `vec` and `table` define all three (`v[i]`, `t["name"]`, `for pair in t` give the `[key, value]` pairs).

all of 1 to 3 are made as an ordinary call of the dunder global: the function and its arguments go on the value stack and the same `CALL` runs, so a script dunder gets a frame of its own like any function and no runner is nested. which dunder to call depends on the tag of the value at run time, so it can't be fixed when the script is compiled (the type checker only knows a value is a `ptr`). what is compiled once per tag is the name (`__table_handle_index` is built the first time and kept).
4. **map member lookup with prototype fallback** (`lookupMapChain()` in `core/registry.h`): when indexing a map (`m[key]`, reads only) misses its own keys, it checks a reserved own key `"__proto__"`. if that exists and is a **Map**, the same lookup continues in it, recursively (capped at depth 32, so an accidental cycle fails cleanly instead of hanging). that's a JS-style prototype chain built out of plain maps. if `"__proto__"` is a **typed pointer** instead, the missing key itself becomes the "op": it looks up `__<tag>_<key>` as a global, the same dunder convention as above (a map whose `__proto__` is a `"shape"`-tagged pointer falls back to a global `__shape_area` for `m["area"]`). a total miss (no own key, no `__proto__`, or the chain misses too) still raises `"key not found"`. this only affects **reads**. `m[key] = ...` always writes to `m`'s own slots, like python/JS where assignment creates or updates an instance attribute and never touches the prototype/class. plain iteration (`for k in m`) never walks the chain either, only indexed access does.

there is no dot-call syntax (`obj.method(...)`). a "method" found this way is still just a value, called with an explicit first argument (`m["greet"](m)`), in line with embr's everything-is-a-free-function style.

### opaque handles (`TypedPtr` / userdata)

this is how a plugin hands a script a handle it can't forge (a library handle, a resource ID, a type descriptor), instead of a plain map a script could fake by hand:

- `Value::makePointer(void* p, tag="")` is an untyped-or-tagged raw pointer view, with no ownership.
- `Value::makeUserdata<T>(tag, args...)` heap-allocates a `T`, tags it, and keeps it alive through a `shared_ptr<void> owner` for as long as any `Value` copy exists.
- `.asPointer()` / `.asPointer(expectedTag)` checks the tag and raises cleanly on a mismatch (like `"expected pointer of type 'ffi.lib', got '<untyped>'"`). there is no script-visible field to forge, unlike a plain `{"__type": "lib", "__key": 123}` map convention.
- when a pointer's raw address has to be usable directly as a memory address (say passed to `ffi_call` as a `ptr` argument), `.ptr` **is** that address, and any wrapper struct lives in `.owner`. getting this backwards silently gives garbage reads, not a crash (see `embrtypes::makeBuffer` in [`embrtypes`](plugin-embrtypes)).
