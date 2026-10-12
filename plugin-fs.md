# `fs` - filesystem

> native plugin; `import "fs"`. Part of the [plugin reference](plugin-reference).

**capabilities.** needs `filesystem`.

relative paths resolve against `interp.scriptDir` if it's set, else the cwd (same as `embrlib`'s `write_file`/`append_file`).

| function | notes |
|---|---|
| `fs_exists(path) -> num` | 1/0, OS errors count as "doesn't exist" |
| `fs_is_dir(path) -> num` | 1/0 |
| `fs_list_dir(path) -> arr of str` | entry names (not full paths), alphabetically sorted; raises if not a directory |
| `fs_mkdir(path, recursive?) -> num` | non-recursive = `create_directory`; recursive = `create_directories` (mkdir -p); returns 1 if newly created |
| `fs_remove(path) -> num` | **a single file or an empty directory only**. it's deliberately not recursive or forced, so it never silently deletes a directory's contents, and it raises on a non-empty directory |
| `fs_join(...parts: str) -> str` | variadic; always joins with `/`, also on Windows; raises with zero args |
| `fs_basename(path) -> str` / `fs_dirname(path) -> str` / `fs_extname(path) -> str` | pure path-string ops, no filesystem access; results use `/` on every platform |
