# `path` — pure path-string utilities

> native plugin; `import "path"`. Part of the [Plugin Reference](Plugin-Reference).

Lexical only — never touches the filesystem, so paths need not exist.
Separators follow `std::filesystem` (`/`; also `\\` on Windows). Supersets
the older `fs_join`/`fs_basename`/`fs_dirname`/`fs_extname`.

| Function | Notes |
|---|---|
| `path_join(a, ...more: str) -> str` | later absolute component discards earlier ones (like Python); empty components skipped |
| `path_dirname(p) -> str` / `path_basename(p) -> str` | trailing separators ignored (`"a/b/"` → `"a"` / `"b"`) |
| `path_extname(p) -> str` / `path_stem(p) -> str` | last extension only (`y.tar.gz` → `.gz` / `y.tar`); dotfiles have no extension |
| `path_normalize(p) -> str` | collapses `.`, `..`, repeated separators; `""` → `"."`; no symlink resolution |
| `path_is_abs(p) -> num` | 1/0 |
| `path_relative(p, base) -> str` | lexical; `""` if no relative path exists |
