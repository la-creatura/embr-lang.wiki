# `path` — pure path-string utilities

> native plugin; `import "path"`. Part of the [plugin reference](plugin-reference).

purely lexical: it never touches the filesystem, so paths don't have to exist. both `/` and `\` are read as separators on Windows, and results always use `/`, on every platform. it does everything the older `fs_join`/`fs_basename`/`fs_dirname`/`fs_extname` do, and more.

| function | notes |
|---|---|
| `path_join(a, ...more: str) -> str` | a later absolute component throws away the earlier ones (like python), empty components are skipped |
| `path_dirname(p) -> str` / `path_basename(p) -> str` | trailing separators ignored (`"a/b/"` → `"a"` / `"b"`) |
| `path_extname(p) -> str` / `path_stem(p) -> str` | last extension only (`y.tar.gz` → `.gz` / `y.tar`); dotfiles have no extension |
| `path_normalize(p) -> str` | collapses `.`, `..`, repeated separators; `""` → `"."`; no symlink resolution |
| `path_is_abs(p) -> num` | 1/0; a leading `/` counts as absolute on Windows too |
| `path_relative(p, base) -> str` | lexical; `""` if no relative path exists |
