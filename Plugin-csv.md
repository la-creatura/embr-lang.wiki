# `csv` — RFC 4180 parse/stringify

> native plugin; `import "csv"`. Part of the [Plugin Reference](Plugin-Reference).

Fields are always strings on parse. Quoted fields may contain the delimiter,
newlines and `""`. `\n`, `\r\n` and bare `\r` end a record; a trailing terminator
adds no record; blank lines are skipped; a leading UTF-8 BOM is ignored.
Malformed input (unterminated quote, quote inside an unquoted field, text after
a closing quote) raises with `line L, column C`. Parsing is iterative (no
recursion).

| Function | Notes |
|---|---|
| `csv_parse(text, delimiter?: str) -> arr of arr` | delimiter is one byte, not `"`, CR or LF (default `,`) |
| `csv_parse_dicts(text, delimiter?) -> arr of map` | first record is the header; ragged records and duplicate header names raise |
| `csv_stringify(rows, delimiter?) -> str` | quotes only when needed (delimiter, `"`, CR/LF, leading/trailing space, a record that is one empty cell); every record ends `\n`; cells must be str or number |
