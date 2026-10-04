# `unicode` - UTF-8 aware companion to `str`

> native plugin; `import "unicode"`. Part of the [plugin reference](plugin-reference).

`str`'s `str_ord`/`str_chr`/`str_isalpha`/... work on **bytes**, on purpose (embr strings are plain byte strings, and `split`/`find`/`replace` are byte-based too). `unicode` is the opt-in "i mean code points" half, so a script that never touches non-ASCII text pays nothing for it. decoding rejects overlong encodings, surrogate halves and values above U+10FFFF. classification (`unicode_isalpha`/`isdigit`/`isalnum`) uses the process's `LC_CTYPE` locale through `<cwctype>`. it's accurate for the scripts glibc's locale knows, but not a full unicode property table. loading the plugin sets the process's `LC_CTYPE` from the environment's locale (`setlocale(LC_CTYPE, "")`).

| function | notes |
|---|---|
| `unicode_len(s) -> num` | code points, not bytes (`"héllo"` → 5); raises on invalid UTF-8 |
| `unicode_ord(ch) -> num` | code point of the first character; raises on `""` or invalid UTF-8 |
| `unicode_chr(code) -> str` | UTF-8 encoding of `code`; raises outside `0..0x10FFFF` or for a surrogate |
| `unicode_chars(s) -> arr` | one string per code point |
| `unicode_valid(s) -> num` | 1/0, never raises |
| `unicode_isalpha(s)` / `unicode_isdigit(s)` / `unicode_isalnum(s) -> num` | 1 only if `s` is non-empty and **every** code point matches (`""` → 0); **raises** on invalid UTF-8 |
