# `str` - string utilities

> native plugin; `import "str"`. Part of the [plugin reference](plugin-reference).

| function | signature |
|---|---|
| `str_split` | `(string, separator) -> arr` (empty separator splits into characters) |
| `str_replace` | `(string, old, new) -> str` (raises if `old` is empty) |
| `str_strip` / `str_ltrim` / `str_rtrim` | `(string) -> str` (trims `" \t\n\r\f\v"`) |
| `str_lower` / `str_upper` | `(string) -> str` |
| `str_cmp` | `(a, b) -> num`: `-1`, `0` or `1` when a sorts before, equals or sorts after b. compares bytes, so `"Z"` sorts before `"a"` and a prefix sorts first. pass it to `sort_cmp` to sort strings |
| `str_find` | `(string, substring, start_pos?) -> num` (`-1` if not found) |
| `str_startswith` / `str_endswith` | `(string, affix) -> num` (1/0) |
| `str_isdigit` / `str_isalpha` / `str_isalnum` | `(string) -> num` (1 iff non-empty and every char qualifies) |
| `str_count` | `(string, substring) -> num` (non-overlapping; 0 if substring empty) |
| `str_ord` | `(char) -> num` (raises on empty string) |
| `str_chr` | `(ord) -> str` (raises outside 0–255) |
| `str_repeat` | `(string, count) -> str` (raises on negative count) |
| `str_reverse` | `(string) -> str` |
| `str_pad_left` / `str_pad_right` | `(string, width, pad_char?) -> str` (default pad `" "`; raises if `pad_char` isn't exactly 1 char) |
| `str_format` | `(template: str, ...args) -> str` - `{}` (next arg), `{N}` (explicit, 0-based; never mixed with `{}`), `{{`/`}}` literal braces, then `:[[fill]align][sign][#][0][width][.prec][type]` with align `< > ^` (numbers default right, others left), sign `+ - ' '`, `#` adds `0x`/`0o`/`0b`, `0` zero-pads after the sign, width in **bytes**, precision = digits after the point for `f e g` or max bytes for strings, type `d x X o b` (integers; an integral float is accepted, `1.5` raises) / `f e g` (floats; always a `.` decimal point) / `s` / omitted (natural form, as `print` shows it). Too few arguments, bad specs, mixed numbering and stray braces raise; extra arguments are ignored. Implemented by hand, no `std::format` |
| `num_fixed` | `(x: num, digits: num) -> str` - `x` with exactly `digits` (0–100) decimals |
