# `json` — JSON parse/stringify

> native plugin; `import "json"`. Part of the [Plugin Reference](Plugin-Reference).

- `json_parse(text: str) -> any` — recursive-descent parser; raises on
  malformed input with `at line L, column C (position N)` (1-based line and
  byte column, plus the raw byte offset); depth-limited to **1000** to
  prevent stack overflow on adversarial input. `\uXXXX` surrogate pairs
  decode to one code point; a lone or mismatched surrogate raises (it has no
  valid UTF-8 encoding). Integers beyond int64 fall back to float; a literal
  that overflows a double (`1e999`) raises. **UTF-8:** by default the parser is lenient —
  raw invalid bytes inside a string body pass through unchanged. `json_parse(text, {"strict_utf8": 1})`
  (also accepted by `json_valid`) follows RFC 8259: it rejects invalid UTF-8 (stray continuation bytes,
  truncated or overlong sequences, surrogate halves, values above U+10FFFF) and unescaped control
  characters in strings.
- `json_valid(text: str) -> num` — 1/0, never raises.
- `json_stringify(value: any, indent?: num, opts?: map) -> str` — `indent<=0` = compact (capped at 16 spaces
  per level); a string (or map key) that is not valid UTF-8 **raises** with the byte offset, because
  emitting the raw bytes would silently produce a document other parsers reject —
  `{"lossy": 1}` substitutes U+FFFD for each invalid byte instead;
  raises on a `Callable` value or any pointer that isn't its own bool/nil
  sentinel.

Value mapping (quoted from the file header): JSON `null` → a null
`"nil"`-tagged pointer (falsy); JSON `true`/`false` → a `"bool"`-tagged
pointer (a fixed non-null sentinel/null, truthy/falsy); JSON number → `Int`
if it has neither `.` nor exponent, else `Number` (large integer IDs
round-trip exactly via `from_chars`); JSON string/array/object →
`String`/`Array`/`Map`. `json.cpp` builds its own independent `"bool"`/
`"nil"` tag helpers (including the same fixed sentinel address for `true`)
rather than depending on `embrtypes` — see §4/§9 on duplicated conventions.
Map serialization uses sorted keys for deterministic output; NaN/Infinity
serialize as `null` (JSON has no such literals).
