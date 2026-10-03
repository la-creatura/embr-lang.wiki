# `unicode` — UTF-8 aware companion to `str`

> native plugin; `import "unicode"`. Part of the [Plugin Reference](Plugin-Reference).

`str`'s `str_ord`/`str_chr`/`str_isalpha`/... are **byte**-oriented by design (embr strings are plain
byte strings, and `split`/`find`/`replace` are byte-oriented too). `unicode` is the opt-in "I mean code
points" half, so a script that never touches non-ASCII text pays nothing for it. Decoding rejects
overlong encodings, surrogate halves and values above U+10FFFF. Classification
(`unicode_isalpha`/`isdigit`/`isalnum`) uses the process's `LC_CTYPE` locale via `<cwctype>` — accurate for
the scripts glibc's locale knows, not a full Unicode property table; loading the plugin opts the
process's `LC_CTYPE` into the environment's locale (`setlocale(LC_CTYPE, "")`).

| Function | Notes |
|---|---|
| `unicode_len(s) -> num` | code points, not bytes (`"héllo"` → 5); raises on invalid UTF-8 |
| `unicode_ord(ch) -> num` | code point of the first character; raises on `""` or invalid UTF-8 |
| `unicode_chr(code) -> str` | UTF-8 encoding of `code`; raises outside `0..0x10FFFF` or for a surrogate |
| `unicode_chars(s) -> arr` | one string per code point |
| `unicode_valid(s) -> num` | 1/0, never raises |
| `unicode_isalpha(s)` / `unicode_isdigit(s)` / `unicode_isalnum(s) -> num` | 1 only if `s` is non-empty and **every** code point matches (`""` → 0); **raises** on invalid UTF-8 |
