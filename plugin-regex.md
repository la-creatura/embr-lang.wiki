# `regex` - regular expressions (ECMAScript grammar)

> native plugin; `import "regex"`. Part of the [plugin reference](plugin-reference).

the plugin is written in C against `embr_plugin.h`, and its engine is `plugins/regex/rx.c`. most patterns run on a linear-time engine that uses no recursion over the subject, so a long subject cannot overflow the stack, and nested quantifiers like `(a+)+$` do not blow up. patterns with a backreference (`\1`, `\k<name>`) or a lookahead (`(?=`, `(?!`) need backtracking, so they run on a second matcher that keeps its choices on the heap. that matcher only takes subjects up to **5000** bytes (a longer one raises a clear error) and gives up with an error after 50 million steps, because such a pattern can still be slow. lookbehind (`(?<=`, `(?<!`) is an error.

a malformed pattern is a normal error that a script can catch.

| function | notes |
|---|---|
| `re_test(str, pattern, flags?) -> num` | 1 if it matches anywhere, else 0 |
| `re_match(str, pattern, flags?) -> arr` | `[whole_match, group1, ...]`; unmatched optional groups are empty strings; `[]` if no match |
| `re_match_named(str, pattern, flags?) -> map` | the first match's named groups, `{name: text}`; a group that did not take part is `""`; `{}` if no match |
| `re_find_all(str, pattern, flags?) -> arr of arr` | every non-overlapping match, each shaped like `re_match`'s result |
| `re_replace(str, pattern, replacement, flags?) -> str` | `replacement` may use `$1`, `$2`, ..., `$<name>`, `$&` (the match), `` $` `` and `$'` (the text before and after it) and `$$` |

all of them raise on a malformed pattern, quoting the pattern and the underlying error text.

### characters above 0x7f

strings are UTF-8 and matching goes byte by byte. a character like `é` (written as itself or as `\u00e9`) matches its UTF-8 bytes, inside a class too: `[aé]` matches `a` or the whole `é`. `.` and a negated class like `[^a]` match one byte, not one character, and a negated class or a range with such a character in it (`[^é]`, `[à-ÿ]`) is an error, because byte by byte matching can't get them right.

### named groups

`(?<name>...)` is a capture group with a name. it still gets its number, counting from the left like any other group, so `re_match` and `re_find_all` return it in its place. `re_match_named` gives just the named ones as a map. a name is letters, digits and `_`, not starting with a digit, and can be used once per pattern.

```embr-run
import "regex"
d = re_match_named("2024-01-02", "(?<y>\\d+)-(?<m>\\d+)-(?<d>\\d+)")
print(d["m"])
print(re_replace("2024-01-02", "(?<y>\\d+)-(?<m>\\d+)-(?<d>\\d+)", "$<d>/$<m>/$<y>"))
```
```output
01
02/01/2024
```

### empty matches

`re_find_all` and `re_replace` go through the string once. the next search starts where the last match ended, and after an empty match it starts one byte further on, the same as JavaScript's `matchAll` and `replace` with `g`.

```embr-run
import "embrlib"
import "regex"
print(len(re_find_all("aa", "a*?")))
print(re_replace("abc", "x*", "-"))
```
```output
3
-a-b-c-
```

### flags

the optional last argument is a string of flags. there is one: `"m"`, multiline. with it `^` and `$` match at the start and end of every line, not only of the whole string. `\n` and `\r` end a line (the same two characters `.` does not match). any other letter is an error.

```embr-run
import "embrlib"
import "regex"
print(len(re_find_all("a\nb\nc", "^\\w$")))
print(len(re_find_all("a\nb\nc", "^\\w$", "m")))
```
```output
0
3
```
