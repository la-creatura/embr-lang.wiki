# 4. Type System and Values

### Core types (7 total)

The core `TypeTag` is a bitmask matching the index order of the underlying
`std::variant`:

| Tag        | Bit     | C++ representation                    |
|------------|---------|----------------------------------------|
| `Number`   | `1<<0`  | `double` (float)                       |
| `Int`      | `1<<1`  | `int64_t` (exact integer)              |
| `String`   | `1<<2`  | `std::string`                          |
| `Array`    | `1<<3`  | `std::vector<Value>`                   |
| `Map`      | `1<<4`  | `std::unordered_map<std::string,Value>`|
| `Callable` | `1<<5`  | `shared_ptr<Callable>` (native or script)|
| `Pointer`  | `1<<6`  | `TypedPtr{void* ptr, string type, shared_ptr<void> owner}` |

`Number` and `Int` are **separate** core types (`5` is `Int`, `5.0` is
`Number`) — the README's "number, string, array, map, callable, pointer"
list undercounts this by one.

**Nesting limit.** An array or map nested more than **1000** levels deep cannot be built: the constructor that
would create it raises a catchable error (`value nested too deeply (max depth 1000)`). Copying, comparing,
printing and destroying a value each recurse once per level, so without a bound a script like
`a = []; while ...; a = [a]; end` built a value that overflowed the native stack (a core dump no `try` can
catch). The depth is cached in `Value::nestDepth` (set by the array/map constructors, one pass over the
elements), so the check costs no recursive walk; `json_parse`/`json_stringify` use the same 1000 cap.

### No boolean, no nil core type — by design, built as typed pointers

embr's core deliberately has **no dedicated bool or nil Value tag**. Quoted
from `plugins/embrtypes/embrtypes.cpp`'s file header, which is the
authoritative rationale:

> "a boolean doesn't need arithmetic/comparison operators of its own beyond
> what any value already gets from `truthy()`, so it doesn't earn a place in
> the small, fixed TypeTag bitmask... instead true/false are a `"bool"`
> tagged pointer: false is a null pointer, true is a non-null one (a fixed
> sentinel address), which makes the existing `Value::truthy()` rule for
> pointers (non-null is truthy) do the right thing for free."

`nil` is the same idea: a `"nil"`-tagged pointer, also null (same address as
`false`). `TypedPtr::operator==` compares **both** the raw address **and**
the tag string (`core/value.h`) — not just the address — which is exactly
what keeps `nil` and `false` distinct despite sharing the same `nullptr`:
different tag, so `nil == false` is `0`. Being a null pointer also makes
`nil` **falsy**, via the ordinary "null pointer is falsy" rule every other
typed pointer already gets — no special-casing required. (An earlier
revision of this design made `nil` a *non-null* sentinel specifically to
keep it distinct from `false`, back when `TypedPtr::operator==` compared
only the raw address — with the accepted-at-the-time consequence that `nil`
was truthy. That's no longer the case; `nil` is falsy.)

`true`'s non-null address is a **fixed literal sentinel** (`reinterpret_cast
<void*>(1)`), not `&someStaticGlobal` — because a global variable's address
differs per `.so` load, while a literal bit pattern doesn't. That matters
because `json.cpp` builds its own, independent copy of the same
`"bool"`/`"nil"` tag convention for JSON `null`/`true`/`false`
round-tripping (a **duplicated convention, not a shared type** — see
AGENTS.md's "tag conventions are copied between plugins" rule) — using the
*same* fixed sentinel address means a `true` built by `embrtypes` and a
`true` built independently by `json` compare equal **by identity**, exactly
like both plugins' `false`/`nil` (plain `nullptr`) already did.

Printing reflects the tag directly: `print(true)` → `<bool 0x1>`,
`print(false)`/`print(nil)` → `<bool 0x0>` / `<nil 0x0>` — see "Printing
typed pointers" below.

Both `true`/`false`/`nil` are installed as plain global **values** (not
functions, not keywords) by the `embrtypes` plugin — `import "embrtypes"` is
required to get them.

### Truthiness (`Value::truthy()`)

- `Number`/`Int` `0` is falsy; any other number is truthy.
- Empty `String`/`Array`/`Map` is falsy; non-empty is truthy.
- `Callable` is **always** truthy.
- `Pointer` is truthy iff its raw `.ptr` is non-null — this is exactly what
  `true`/`false`/`nil` ride on top of (`false` and `nil` are both null,
  hence both falsy; `true` is the one non-null sentinel among the three).

### Equality (`operator==`)

Same-tag comparison is structural (deep for `Array`/`Map`). Two
`Callable`s are equal iff they are the **same function object** (identity): `f == f` and `g = f; g == f` are
true, two separately created closures are not, even with identical source. This is deliberately not
structural — captured upvalues make structural equality ill-defined — and lets callables be deduplicated
or looked up in arrays/maps. **Cross-tag**
comparison (including `Int` vs `Number`, e.g. `5 == 5.0`) falls back to
comparing `formatAsString()` output of both sides — this is looser than a
plugin like `table`'s own key-equality rule (§10, `table`), which
deliberately does *not* do this fallback. **Pointer equality compares both
the raw address and the tag string** (`TypedPtr::operator==`) — two null
pointers with different tags (e.g. `nil` vs `false`) are unequal; two
pointers with the same tag are only equal if they're literally the same
address (e.g. `type_int() == type_int()` is `0` — each call heap-allocates
a fresh `TypeDesc`, same tag, different address).

### Printing typed pointers (`formatAsString()`)

A tagged pointer prints as `<TAG 0xADDR>` — the tag leads directly, e.g.
`<nil 0x0>`, `<bool 0x1>`, `<table.handle 0x55a1b2c3d4e0>`. An **untyped**
pointer (empty tag, e.g. `ffi`'s `ptr_null()`) keeps the generic
`<ptr 0xADDR>` form, since it has no type to lead with.

### Dunder dispatch: operator/call overloading and map prototypes by tag

A typed pointer's tag can name a family of override functions, resolved as
plain **globals** named `__<tag>_<op>` (`core/registry.h`'s `dunderName()`/
`resolveDunder()`), reused three ways. The name is built by escaping tag —
every `.` becomes a single `_`, and every literal `_` is doubled to `__` —
so it's always a valid embr identifier a script can define with plain `fn`
syntax, even for a dotted plugin tag like `table.cpp`'s `"table.handle"` →
`__table_handle_call` (a plugin can still register a dunder for its own
dotted tag directly from C++, since `bind()` takes an arbitrary string, not
a lexed identifier). Doubling literal `_` (not just mapping `.` to `_`) is
what keeps this collision-free — a naive "just replace `.` with `_`" scheme
would map both `"a.b_c"` and `"a_b.c"` to the same `"a_b_c"`, silently
invoking one tag's override for an unrelated tag with a colliding
sanitized name; escaping makes the two diverge (`"a_b__c"` vs `"a__b_c"`).

1. **Calling a non-callable typed pointer** — `p(...)` where `p` isn't
   itself `Callable` resolves `__<tag>_call` and, if it exists and is
   itself callable, invokes it as `__<tag>_call(p, ...args)` instead of
   raising "value is not callable". Applies uniformly to script-level calls
   on both backends (`tree_walker.h`'s `doInvoke`, `vm.h`'s `Op::CALL`) and
   to `embr::invoke()` itself (so a plugin calling back into a Value it
   received also gets this fallback).
2. **Arithmetic/comparison operators** (`+ - * / % > < >= <=`) — if neither
   operand fits the built-in numeric/string rules, and either operand is a
   typed pointer whose tag names a matching `__<tag>_<op>` global (op names:
   `add, sub, mul, div, mod, gt, lt, gte, lte`), it's dispatched as
   `__<tag>_<op>(left, right)` — left operand's tag tried first, then
   right's. **`==`/`!=` are deliberately not overridable this way** — they
   already have an always-succeeding structural fallback (above), and
   letting a plugin override equality risks breaking anything that assumes
   it behaves consistently elsewhere (map/array structural comparison,
   `shared_table` key lookups, ...). Unary `-` gets the same treatment for a
   non-numeric operand (`__<tag>_neg(operand)`); unary `!` does not — `!`'s
   `truthy()` is already a fixed, total rule for every value (§4), so
   there's no "unsupported operand" case for it to fall back from the way
   `-`'s `asNumber()` has one.
3. **Map member lookup with prototype fallback** (`core/registry.h`'s
   `lookupMapChain()`) — indexing a map (`m[key]`, read-only) that misses
   its own keys checks a reserved own key `"__proto__"`: if present and it's
   a **Map**, the same own-slot-then-`__proto__` lookup continues into it,
   recursively (depth-capped at 32, so an accidental cycle fails cleanly
   instead of hanging) — a JS-style prototype chain built entirely out of
   plain maps. If `"__proto__"` is a **typed pointer** instead, the missing
   key itself becomes the "op" — it resolves `__<tag>_<key>` as a global,
   the same dunder convention as above (e.g. a map whose `__proto__` is a
   `"shape"`-tagged pointer falls back to a global `__shape_area` for
   `m["area"]`). A total miss (no own key, no `__proto__`, or the chain
   also misses) still raises `"key not found"`, unchanged. Only affects
   **reads** — `m[key] = ...` always writes to `m`'s own slots, matching
   Python/JS's default "assignment creates/updates an instance attribute,
   never touches the prototype/class." Plain iteration (`for k in m`) also
   never walks the chain — only indexed access does.

There is no dot-call syntax (`obj.method(...)`) — a "method" resolved this
way is still just a plain value, called with an explicit first argument
(`m["greet"](m)`), consistent with embr's existing everything-is-a-
free-function style.

### Opaque handles (`TypedPtr` / userdata)

The standard mechanism for a plugin to hand a script an unforgeable handle
(a library handle, a resource ID, a type descriptor) rather than a plain map
a script could hand-forge:

- `Value::makePointer(void* p, tag="")` — untyped-or-tagged raw pointer
  view, no ownership.
- `Value::makeUserdata<T>(tag, args...)` — heap-allocates a `T`, tags it,
  keeps it alive via a `shared_ptr<void> owner` for as long as any `Value`
  copy survives.
- `.asPointer()` / `.asPointer(expectedTag)` — validates the tag, raises
  cleanly on mismatch (e.g. `"expected pointer of type 'ffi.lib', got
  '<untyped>'"`) — there is no script-visible field to forge, unlike a
  plain `{"__type": "lib", "__key": 123}` map convention.
- When a pointer's raw address must be directly usable as a memory address
  (e.g. passed into `ffi_call` as a `ptr` argument), `.ptr` **is** that
  address; a wrapper struct, if any, lives in `.owner` instead — getting
  this backwards silently produces garbage reads, not a crash (see
  `embrtypes::makeBuffer`, §10).
