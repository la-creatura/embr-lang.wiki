# `cheader.embr` - read a C header

> script module; `import "cheader.embr"`. Part of the [script modules](script-modules).

**capabilities.** needs none. it only reads text. `cheader_load` and the `include` option read files through `load_file`, so a host that denies `filesystem` can still use `cheader_parse` on text it already has.

it reads a C header and tells you what the header declares: constants, enums, structs, typedefs and function prototypes. it is for binding a native library without typing every declaration by hand. [`ffi_bind`](module-ffi-embr) takes the result and makes the library's functions callable.

**it is not a C compiler.** it reads the part of C that headers use to describe an interface, and it says so when it skips something.

| function | what it does |
|---|---|
| `cheader_parse(text, options?)` | reads header text and gives back a map (see below) |
| `cheader_load(path, options?)` | the same, from a file |
| `cheader_eval(expression, header?)` | works out a C constant expression such as `1 << 3` or `FLAG_A \| FLAG_B`, with the constants of a parsed header in scope |

```embr-run
import "cheader.embr"
import "embrlib"
h = cheader_parse("
#define FLAG_A 0x40
#define FLAG_B (1 << 5)
#define BOTH (FLAG_A | FLAG_B)
typedef struct Vec2 { float x, y; } Vec2;
typedef enum { RED, GREEN = 5, BLUE } Color;
Vec2 Scale(Vec2 v, float by);
")
print(h["constants"]["BOTH"], h["enums"]["Color"]["BLUE"])
print(h["structs"]["Vec2"])
print(h["functions"]["Scale"])
```
```output
96 6
[["x", "float"], ["y", "float"]]
{params: ["Vec2", "float"], ret: "Vec2", variadic: 0}
```

### what it reads

- **a small preprocessor.** `#define` (with or without arguments), `#undef`, `#if`, `#ifdef`, `#ifndef`, `#elif`, `#else` and `#endif`, with `defined()` and integer expressions. comments are dropped, and a `//` inside a string is left alone. an `#if` it cannot work out counts as false. `#include` is ignored unless you ask for it (see `include` below).
- **constants.** every `#define` that works out to a number, a string or a struct literal. `CLITERAL(Color){ 200, 200, 200, 255 }` and `(Color){ ... }` become a map keyed by the struct's field names (`{r: 200, g: 200, b: 200, a: 255}`). enum members are constants too. numbers follow C: `0x40`, `0b101`, `010`, `1.5f`, `'a'`, the `u`, `l` and `f` suffixes. `/` of two whole numbers is a whole number.
- **operators.** `+ - * / %`, `<< >>`, `& | ^ ~`, comparisons, `&& || !`, `?:` and casts to a basic type. embr has no bit operators, so these are done with arithmetic and are exact below 2^53. a larger shifted value is an error.
- **structs and typedefs.** each field keeps its C type as text (`"unsigned char"`, `"float *"`, `"Vec2"`). `float x, y;` is two fields. an array field `float m[4]` becomes four fields (`m_0` to `m_3`), which lays out the same in memory. a typedef of a function pointer is a `funcptr` with its `ret` and `params` like a function has, a `typedef struct Name Name;` with no body is `opaque`.
- **function prototypes.** the return type, the parameter types (names dropped, an array parameter becomes a pointer, a function pointer parameter becomes `void *`) and whether it ends in `...`. a function with a body (`static inline`) is skipped. an export macro such as `RLAPI` or `GLAPI` is dropped, and so is `extern`, `static`, `inline` and `__attribute__((...))`. a macro that stands for words and stars (like `APIENTRYP`, which is `APIENTRY *`) is written out.

### what it gives back

| key | value |
|---|---|
| `constants` | name -> number, string, or a map for a struct literal |
| `enums` | enum name -> `{member: value}` |
| `types` | the typedefs and structs in file order, each `{kind, name, ...}`. `kind` is `struct` (with `fields` and `tag`), `enum`, `alias` (with `target`), `funcptr` (with `ret` and `params`) or `opaque` |
| `structs` | struct name -> array of `[field, c type]` |
| `functions` | name -> `{ret, params, variadic}` |
| `function_order` | the function names in file order |
| `aliases` | macro name -> function name, for `#define GetMouseRay GetScreenToWorldRay` |
| `function_macros` | the names of the macros that take arguments (they are not worked out) |
| `skipped` | the names of macros it could not work out to a value |
| `problems` | a line for every declaration it could not read |

### options

the last argument is a map:

- `defines`: macros to define before reading, `{GRAPHICS_API_OPENGL_43: 1}`. use it to pick a branch of an `#if` the header chooses on its own.
- `strip`: extra words to drop from declarations. an export macro that expands to nothing is dropped without being listed.
- `include`: the `#include` lines to follow, as `{"KHR/khrplatform.h": "/usr/include/KHR/khrplatform.h"}` (the name as written in the `#include`, and the file to read). an `#include` that is not listed is ignored, so system headers are never read by accident.

### good to know

- it takes about a second for a 1700 line header (raylib.h), and about six seconds for the 6000 line OpenGL `glcorearb.h`. read a header once and keep the result if start-up time matters.
- the reader keeps its working state in module level names, because a map handed to a function is a copy. that makes it not reentrant, which is fine for a script.
- a `sizeof`, or a macro that takes arguments used inside another expression, is an error in that one constant (it lands in `skipped`), not in the whole run.
- a macro defined twice keeps its last definition, since the preprocessor reads the file once before the declarations.
