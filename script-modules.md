# script modules

script modules are `.embr` files under `modules/`. they are copied (not compiled) into the CLI's `modules/` folder at build time, and you `import` them the same way as a native plugin (`import "name.embr"`, or just `import "name"`, which finds it through the `modules` subfolder candidate, see the [module system](module-system)).

- [`testing.embr`](module-testing-embr): assertions for `embr test`
- [`cheader.embr`](module-cheader-embr): reads constants, enums, structs and function declarations from a C header
- [`ffi.embr`](module-ffi-embr): a higher-level wrapper for FFI declarations
- [`parallel.embr`](module-parallel-embr): `worker_map`, the higher-level scatter/gather pattern
- [`pkg.embr`](module-pkg-embr): the package manager
