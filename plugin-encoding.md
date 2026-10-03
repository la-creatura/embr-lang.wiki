# `encoding` — base64, hex, sha256, crc32

> native plugin; `import "encoding"`. Part of the [plugin reference](plugin-reference).

strings are byte strings, so decoders may return bytes that aren't valid UTF-8. every decoder raises on malformed input.

| function | notes |
|---|---|
| `base64_encode(data, urlsafe?, nopad?) -> str` | RFC 4648; truthy `urlsafe` uses `-`/`_`; truthy `nopad` drops `=` |
| `base64_decode(text, urlsafe?) -> str` | strict: rejects whitespace/foreign characters, bad padding, non-canonical trailing bits; padding may be omitted entirely |
| `hex_encode(data) -> str` / `hex_decode(text) -> str` | lowercase out; either case in; odd length raises |
| `sha256(data) -> str` / `sha256_raw(data) -> str` | 64 hex chars / 32 raw bytes |
| `crc32(data) -> int` | IEEE 802.3 (zip/gzip/png), `0..2^32-1` |
