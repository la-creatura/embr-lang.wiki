# `regex` — `std::regex` (ECMAScript grammar) wrapper

> native plugin; `import "regex"`. Part of the [Plugin Reference](Plugin-Reference).

Every entry point compiles its pattern through a shared helper that
catches `std::regex_error` and converts it to a catchable `EmbrError`,
specifically so a malformed pattern can't escape as an unrecognized C++
exception and crash the process.

| Function | Notes |
|---|---|
| `re_test(str, pattern) -> num` | 1 if it matches anywhere, else 0 |
| `re_match(str, pattern) -> arr` | `[whole_match, group1, ...]`; unmatched optional groups are empty strings; `[]` if no match |
| `re_find_all(str, pattern) -> arr of arr` | every non-overlapping match, each shaped like `re_match`'s result |
| `re_replace(str, pattern, replacement) -> str` | `replacement` may reference capture groups via `$1`, `$2`, ... |

All four raise on a malformed pattern, quoting the pattern and the
underlying `regex_error::what()`.
