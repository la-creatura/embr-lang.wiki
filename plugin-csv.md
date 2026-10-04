# `csv` - RFC 4180 parse/stringify

> native plugin; `import "csv"`. Part of the [plugin reference](plugin-reference).

fields are always strings on parse. quoted fields may contain the delimiter, newlines and `""`. `\n`, `\r\n` and a bare `\r` all end a record, a trailing terminator adds no record, blank lines are skipped, and a leading UTF-8 BOM is ignored. malformed input (an unterminated quote, a quote inside an unquoted field, text after a closing quote) raises with `line L, column C`. parsing is iterative (no recursion).

| function | notes |
|---|---|
| `csv_parse(text, delimiter?: str) -> arr of arr` | delimiter is one byte, not `"`, CR or LF (default `,`) |
| `csv_parse_dicts(text, delimiter?) -> arr of map` | first record is the header; ragged records and duplicate header names raise |
| `csv_stringify(rows, delimiter?) -> str` | quotes only when needed (delimiter, `"`, CR/LF, leading/trailing space, a record that is one empty cell); every record ends `\n`; cells must be str or number |
