# Script Modules

Script modules are `.embr` files under `modules/`, copied (not compiled)
into the CLI's `modules/` directory at build time, and `import`-able the
same way a native plugin is (`import "name.embr"`, or bare `import "name"`
resolving via the `modules` subdir candidate — see §7).

- [`testing.embr`](Module-testing-embr) — assertions for `embr test`
- [`ffi.embr`](Module-ffi-embr) — higher-level FFI declaration wrapper
- [`parallel.embr`](Module-parallel-embr) — `worker_map`, the higher-level scatter/gather pattern
- [`pkg.embr`](Module-pkg-embr) — package manager
