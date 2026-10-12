# plugin reference

every plugin below is a native `.so` registered through `EMBR_PLUGIN`, and you import it by name: `import "<name>"`.

the words in brackets after a plugin say which [capabilities](syntax) it needs (`--sandbox` and `--deny-caps` refuse a plugin that needs a denied one). a plugin with nothing in brackets needs none. `embr plugin NAME` shows the same, read from the plugin itself.

- [`embrlib`](plugin-embrlib) - the "batteries" stdlib (file functions use filesystem when allowed)
- [`str`](plugin-str) - string utilities
- [`json`](plugin-json) - JSON parse/stringify
- [`embrtypes`](plugin-embrtypes) - runtime type descriptors, bool/nil, and raw buffers
- [`ffi`](plugin-ffi) - libffi-based foreign function interface (needs native)
- [`embrmath`](plugin-embrmath) - math wrappers, min/max/clamp, seedable PRNG
- [`fs`](plugin-fs) - filesystem (needs filesystem)
- [`path`](plugin-path) - pure path-string utilities
- [`os`](plugin-os) - environment, arguments, process (needs process, env)
- [`random`](plugin-random) - secure randomness, seedable shuffle/choice
- [`encoding`](plugin-encoding) - base64, hex, sha256, crc32
- [`csv`](plugin-csv) - RFC 4180 parse/stringify
- [`time`](plugin-time) - wall clock, monotonic timing, sleep, UTC formatting
- [`regex`](plugin-regex) - regular expressions (ECMAScript grammar)
- [`embrmeta`](plugin-embrmeta) - programmatic global create/update/delete
- [`package`](plugin-package) - where the files that came in a package were unpacked
- [`pmbr`](plugin-pmbr) - read and unpack package files (needs filesystem)
- [`vec`](plugin-vec) - growable arrays you change in place
- [`table`](plugin-table) - Lua-style tables with non-string keys
- [`parallel`](plugin-parallel) - isolated-Interpreter-per-thread concurrency ("Model 1") (needs threads)
- [`async`](plugin-async) - future/promise layer over a shared thread pool (needs threads)
- [`unicode`](plugin-unicode) - UTF-8 aware companion to `str`
- [`gc`](plugin-gc) - opt-in cycle collector
- [`coroutine`](plugin-coroutine) - cooperative coroutines (VM backend only)
- [`http`](plugin-http) - HTTP(S) client (needs filesystem, network)
