# Plugin Reference

Every plugin below is a native `.so` registered via `EMBR_PLUGIN`,
imported by name: `import "<name>"`.

- [`embrlib`](Plugin-embrlib) — the always-available "batteries" stdlib
- [`str`](Plugin-str) — string utilities
- [`json`](Plugin-json) — JSON parse/stringify
- [`embrtypes`](Plugin-embrtypes) — runtime type descriptors, bool/nil, and raw buffers
- [`ffi`](Plugin-ffi) — libffi-based foreign function interface
- [`embrmath`](Plugin-embrmath) — math wrappers, min/max/clamp, seedable PRNG
- [`fs`](Plugin-fs) — filesystem
- [`path`](Plugin-path) — pure path-string utilities
- [`os`](Plugin-os) — environment, arguments, process
- [`random`](Plugin-random) — secure randomness, seedable shuffle/choice
- [`encoding`](Plugin-encoding) — base64, hex, sha256, crc32
- [`csv`](Plugin-csv) — RFC 4180 parse/stringify
- [`time`](Plugin-time) — wall clock, monotonic timing, sleep, UTC formatting
- [`regex`](Plugin-regex) — `std::regex` (ECMAScript grammar) wrapper
- [`embrmeta`](Plugin-embrmeta) — programmatic global create/update/delete
- [`table`](Plugin-table) — Lua-style tables with non-string keys
- [`parallel`](Plugin-parallel) — isolated-Interpreter-per-thread concurrency ("Model 1")
- [`async`](Plugin-async) — future/promise layer over a shared thread pool
- [`unicode`](Plugin-unicode) — UTF-8 aware companion to `str`
- [`gc`](Plugin-gc) — opt-in cycle collector
- [`coroutine`](Plugin-coroutine) — cooperative coroutines (VM backend only)
- [`http`](Plugin-http) — HTTP(S) client
