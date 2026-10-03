# `pkg.embr` — package manager

> script module; `import "pkg.embr"`. Part of the [Script Modules](Script-Modules).

A package manager written in embr itself on top of `http`, `fs`, `json`, `embrlib` and `str`, wired into
the CLI: `embr pkg [--registry URL] install NAME [VERSION]`, `embr pkg list`, `embr pkg remove NAME`,
`embr pkg versions NAME`. As a library (`import "pkg.embr"`):

| Function | Notes |
|---|---|
| `pkg_configure(opts)` | `{"registry_url": "http://host:port", ...}`; raises if unset when a registry is needed |
| `pkg_install(name, spec?)` / `pkg_remove(name)` / `pkg_list()` | `spec` is an exact version or `"latest"` (default); `pkg_list()` returns name → `{version, type, ...}` |
| `pkg_fetch_index()`, `pkg_versions(index, name)`, `pkg_resolve(index, name, spec)` | registry index access and semver resolution (ascending order; `"latest"` prefers the index's own `latest` field, else the highest semver) |

A **registry** is anything serving `GET <registry_url>/index.json`: `{ "<name>": {"latest": "2.0.0",
"versions": {"1.0.0": {"url": "...", "sha256": "...", "type": "embr"}, ...}} }`. `url` is resolved against
`registry_url` unless it is already an absolute `http(s)://` URL (so an index can point straight at release
assets). `type` picks where an artifact is installed: `embr` → `./modules/`, `plugin` → `./plugins/` (both
already on the `import` search path), anything else → `./vendor/`. `sha256` is optional; when present a
mismatching download is rejected, never installed or cached. Downloads are cached per `name-version`, so
switching between already-downloaded versions costs no network round trip. See the header of
`modules/pkg.embr` for the full protocol notes.
