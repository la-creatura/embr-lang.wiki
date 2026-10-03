# 4. type system and values

### core types (7 total)

the core `TypeTag` is a bitmask that follows the index order of the `std::variant` underneath:

| tag        | bit     | C++ representation                    |
|------------|---------|----------------------------------------|
| `Number`   | `1<<0`  | `double` (float)                       |
| `Int`      | `1<<1`  | `int64_t` (exact integer)              |
| `String`   | `1<<2`  | `std::string`                          |
| `Array`    | `1<<3`  | `std::vector<Value>`                   |
| `Map`      | `1<<4`  | `std::unordered_map<std::string,Value>`|
| `Callable` | `1<<5`  | `shared_ptr<Callable>` (native or script)|
| `Pointer`  | `1<<6`  | `TypedPtr{void* ptr, string type, shared_ptr<void> owner}` |

`Number` and `Int` are **separate** core types: `5` is an `Int`, `5.0` is a `Number`.

**nesting limit.** an array or map nested more than **1000** levels deep can't be built. the constructor that would make it raises a catchable error (`value nested too deeply (max depth 1000)`). copying, comparing, printing and destroying a value each recurse once per level, so without a bound a script like `a = []; while ...; a = [a]; end` could build a value that overflows the native stack (a core dump that no `try` can catch). the depth is cached in `Value::nestDepth` (set by the array/map constructors in one pass over the elements), so the check never needs a recursive walk. `json_parse`/`json_stringify` use the same 1000 cap.

### no boolean, no nil core type — by design, built as typed pointers

embr's core has **no bool or nil Value tag**, on purpose. the reasoning, from the header of `plugins/embrtypes/embrtypes.cpp` (which is the authority on this):

> "a boolean doesn't need arithmetic/comparison operators of its own beyond
> what any value already gets from `truthy()`, so it doesn't earn a place in
> the small, fixed TypeTag bitmask... instead true/false are a `"bool"`
> tagged pointer: false is a null pointer, true is a non-null one (a fixed
> sentinel address), which makes the existing `Value::truthy()` rule for
> pointers (non-null is truthy) do the right thing for free."

`nil` is the same idea: a `"nil"`-tagged pointer, also null (same address as `false`). `TypedPtr::operator==` compares **both** the raw address **and** the tag string (`core/value.h`), and that is what keeps `nil` and `false` apart even though both are `nullptr`: different tag, so `nil == false` is `0`. being a null pointer also makes `nil` **falsy**, by the ordinary "null pointer is falsy" rule that every typed pointer gets, no special case needed.

`true`'s non-null address is a **fixed literal sentinel** (`reinterpret_cast<void*>(1)`), not `&someStaticGlobal`, because a global's address is different in every loaded `.so`, while a literal bit pattern is the same everywhere. that matters because `json.cpp` builds its own independent copy of the same `"bool"`/`"nil"` tag convention for JSON `null`/`true`/`false` (a **duplicated convention, not a shared type**, see the [plugin binding API](plugin-binding-api)). since both use the *same* fixed sentinel, a `true` made by `embrtypes` and a `true` made by `json` compare equal **by identity**, just like both plugins' `false`/`nil` (plain `nullptr`).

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

a typed pointer's tag can name a family of override functions. they are plain **globals** called `__<tag>_<op>` (`dunderName()`/`resolveDunder()` in `core/registry.h`), and they're used in three ways. the name is built by escaping the tag: every `.` becomes a single `_` and every real `_` is doubled to `__`. that way it's always a valid embr identifier that a script can define with plain `fn` syntax, even for a dotted plugin tag like `table.cpp`'s `"table.handle"` → `__table_handle_call`. (a plugin can still register a dunder for its own dotted tag straight from C++, since `bind()` takes any string, not a lexed identifier.) doubling the real `_` is what keeps this collision-free: just replacing `.` with `_` would give `"a.b_c"` and `"a_b.c"` the same name `"a_b_c"`, and one tag's override would silently fire for an unrelated tag. with escaping they come out different (`"a_b__c"` vs `"a__b_c"`).

1. **calling a non-callable typed pointer**: `p(...)` where `p` isn't `Callable` looks up `__<tag>_call`, and if it exists and is callable, calls it as `__<tag>_call(p, ...args)` instead of raising "value is not callable". this works the same for script calls on both backends (`doInvoke` in `tree_walker.h`, `Op::CALL` in `vm.h`) and for `embr::invoke()` itself, so a plugin calling back into a Value it was given gets the fallback too.
2. **arithmetic/comparison operators** (`+ - * / % > < >= <=`): if neither operand fits the built-in number/string rules, and either one is a typed pointer whose tag has a matching `__<tag>_<op>` global (op names: `add, sub, mul, div, mod, gt, lt, gte, lte`), it's called as `__<tag>_<op>(left, right)`. the left operand's tag is tried first, then the right's. **`==`/`!=` are deliberately not overridable**: they already have a structural fallback that always works (above), and letting a plugin override equality could break things that rely on it behaving the same everywhere (map/array comparison, `shared_table` key lookups, ...). unary `-` gets the same treatment for a non-numeric operand (`__<tag>_neg(operand)`). unary `!` doesn't, because `truthy()` already has an answer for every value, so there is no "unsupported operand" case to fall back from, the way `-`'s `asNumber()` has one.
3. **map member lookup with prototype fallback** (`lookupMapChain()` in `core/registry.h`): when indexing a map (`m[key]`, reads only) misses its own keys, it checks a reserved own key `"__proto__"`. if that exists and is a **Map**, the same lookup continues in it, recursively (capped at depth 32, so an accidental cycle fails cleanly instead of hanging). that's a JS-style prototype chain built out of plain maps. if `"__proto__"` is a **typed pointer** instead, the missing key itself becomes the "op": it looks up `__<tag>_<key>` as a global, the same dunder convention as above (a map whose `__proto__` is a `"shape"`-tagged pointer falls back to a global `__shape_area` for `m["area"]`). a total miss (no own key, no `__proto__`, or the chain misses too) still raises `"key not found"`. this only affects **reads**. `m[key] = ...` always writes to `m`'s own slots, like python/JS where assignment creates or updates an instance attribute and never touches the prototype/class. plain iteration (`for k in m`) never walks the chain either, only indexed access does.

there is no dot-call syntax (`obj.method(...)`). a "method" found this way is still just a value, called with an explicit first argument (`m["greet"](m)`), in line with embr's everything-is-a-free-function style.

### opaque handles (`TypedPtr` / userdata)

this is how a plugin hands a script a handle it can't forge (a library handle, a resource ID, a type descriptor), instead of a plain map a script could fake by hand:

- `Value::makePointer(void* p, tag="")` is an untyped-or-tagged raw pointer view, with no ownership.
- `Value::makeUserdata<T>(tag, args...)` heap-allocates a `T`, tags it, and keeps it alive through a `shared_ptr<void> owner` for as long as any `Value` copy exists.
- `.asPointer()` / `.asPointer(expectedTag)` checks the tag and raises cleanly on a mismatch (like `"expected pointer of type 'ffi.lib', got '<untyped>'"`). there is no script-visible field to forge, unlike a plain `{"__type": "lib", "__key": 123}` map convention.
- when a pointer's raw address has to be usable directly as a memory address (say passed to `ffi_call` as a `ptr` argument), `.ptr` **is** that address, and any wrapper struct lives in `.owner`. getting this backwards silently gives garbage reads, not a crash (see `embrtypes::makeBuffer` in [`embrtypes`](plugin-embrtypes)).
