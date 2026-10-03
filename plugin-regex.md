# `regex` — regular expressions (ECMAScript grammar)

> native plugin; `import "regex"`. Part of the [plugin reference](plugin-reference).

most patterns run on the plugin's own linear-time engine (`plugins/regex/pike.h`), which uses no recursion. `std::regex` recurses over the subject, so even `[ab]*c` over about 30,000 characters could overflow the stack and kill the process, and nested quantifiers like `(a+)+$` backtrack exponentially. patterns that need backtracking (backreferences like `\1`, lookahead/lookbehind, named groups) can't run on that engine, so they fall back to `std::regex`, but only for subjects up to **5000** bytes. a longer subject raises a clear error, and a fallback pattern can still be slow.

every entry point compiles its pattern through one shared helper, and a malformed pattern becomes a catchable `EmbrError`. it never escapes as a raw C++ exception that would crash the process.

| function | notes |
|---|---|
| `re_test(str, pattern) -> num` | 1 if it matches anywhere, else 0 |
| `re_match(str, pattern) -> arr` | `[whole_match, group1, ...]`; unmatched optional groups are empty strings; `[]` if no match |
| `re_find_all(str, pattern) -> arr of arr` | every non-overlapping match, each shaped like `re_match`'s result |
| `re_replace(str, pattern, replacement) -> str` | `replacement` may reference capture groups via `$1`, `$2`, ... |

all four raise on a malformed pattern, quoting the pattern and the underlying error text.
