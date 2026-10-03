# `fs` — filesystem

> native plugin; `import "fs"`. Part of the [Plugin Reference](Plugin-Reference).

Relative paths resolve against `interp.scriptDir` if set, else cwd (same
convention as `embrlib`'s `write_file`/`append_file`).

| Function | Notes |
|---|---|
| `fs_exists(path) -> num` | 1/0; OS errors treated as "doesn't exist" |
| `fs_is_dir(path) -> num` | 1/0 |
| `fs_list_dir(path) -> arr of str` | entry names (not full paths), alphabetically sorted; raises if not a directory |
| `fs_mkdir(path, recursive?) -> num` | non-recursive = `create_directory`; recursive = `create_directories` (mkdir -p); returns 1 if newly created |
| `fs_remove(path) -> num` | **single file or empty directory only** — deliberately not recursive/force, so it never silently deletes directory contents; raises on a non-empty directory |
| `fs_join(...parts: str) -> str` | variadic; platform-native separator; raises with zero args |
| `fs_basename(path) -> str` / `fs_dirname(path) -> str` / `fs_extname(path) -> str` | pure path-string ops, no filesystem access |
