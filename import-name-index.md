# plugin and module import-name index

| import | kind | purpose |
|---|---|---|
| `embrlib` | native plugin | the stdlib (control flow, containers, file IO, module loading) |
| `str` | native plugin | string utilities |
| `json` | native plugin | JSON parse/stringify |
| `embrtypes` | native plugin | runtime type descriptors, bool/nil, raw buffers |
| `ffi` | native plugin | libffi-based foreign function interface |
| `embrmath` | native plugin | math wrappers, min/max/clamp, seedable PRNG |
| `fs` | native plugin | filesystem (existence, listing, mkdir/remove, path utils) |
| `path` | native plugin | pure path-string utilities (join, dirname, basename, normalize, ...) |
| `os` | native plugin | environment, script args, cwd/pid/platform, exit, run a subprocess |
| `random` | native plugin | secure random bytes/tokens/UUIDs, seedable shuffle/choice/sample |
| `encoding` | native plugin | base64, hex, sha256, crc32 |
| `csv` | native plugin | RFC 4180 CSV parse/stringify |
| `unicode` | native plugin | UTF-8 aware length/ord/chr/chars/validation/classification |
| `gc` | native plugin | opt-in mark-and-sweep cycle collector |
| `coroutine` | native plugin | cooperative coroutines (VM backend only) |
| `http` | native plugin | HTTP(S) client (TLS needs OpenSSL at build time, bundled for Windows) |
| `time` | native plugin | wall clock, monotonic timing, sleep, UTC date formatting |
| `regex` | native plugin | regular expressions (ECMAScript grammar) |
| `embrmeta` | native plugin | programmatic global create/update/delete |
| `package` | native plugin | where the files that came in a package were unpacked |
| `pmbr` | native plugin | read and unpack package files |
| `table` | native plugin | Lua-style tables keyed by any Value |
| `vec` | native plugin | growable arrays you change in place (handle, O(1) get/set/push) |
| `parallel` | native plugin | isolated-Interpreter-per-thread concurrency (channels + shared_table) |
| `async` | native plugin | future/promise layer over a shared thread pool |
| `cheader.embr` | script module | reads constants, enums, structs and function declarations from a C header |
| `ffi.embr` | script module | C declaration → callable wrapper, built on `ffi`+`embrtypes`+`embrmeta` |
| `parallel.embr` | script module | `worker_map` scatter/gather, built on `parallel` |
| `pkg.embr` | script module | package manager (`embr pkg ...`), built on `http`/`fs`/`json` |
| `testing.embr` | script module | assertion helpers for `embr test` |
