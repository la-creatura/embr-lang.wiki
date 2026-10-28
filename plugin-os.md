# `os` - environment, arguments, process

> native plugin; `import "os"`. Part of the [plugin reference](plugin-reference).

**capabilities.** needs `process` (`os_exec`, `os_exit`, the stdin and stdout functions) and `env` (environment variables, the working folder, the arguments).

| function | notes |
|---|---|
| `os_getenv(name, default?: str) -> str` | raises if unset and no default (there is no nil core type, see the [type system](type-system)) |
| `os_has_env(name) -> num` | 1/0 |
| `os_setenv(name, value) -> 0` / `os_unsetenv(name) -> 0` | affects this process and later `os_exec` children; invalid names (empty, containing `=`) raise |
| `os_environ() -> map` | snapshot of all variables |
| `os_args() -> arr of str` | arguments after a bare `--`: `embr script.embr -- a b` → `["a", "b"]` (stored in `Interpreter::scriptArgs`; `embr pkg` keeps its own arg handling; `parallel` worker interpreters see `[]`) |
| `os_cwd() -> str`, `os_pid() -> num`, `os_platform() -> str` | `os_cwd` returns `/` separators on Windows too. platform is `"linux"`, `"macos"`, `"windows"` or `"unknown"` |
| `os_script_dir() -> str` | the absolute folder of the script or module that is running, `""` in the REPL. call it at the top level of a script: inside a function that runs later it is the folder of whichever script is running then. use it to hand an absolute path to a worker (`worker_spawn`) |
| `os_exit(code?: num)` | flushes stdout then ends the process; **not** catchable by `try`/`catch` |
| `os_exec(argv: arr of str, input?: str) -> map` | runs a program directly (PATH lookup, **no shell**), feeds `input` to stdin, returns `{code, stdout, stderr}`; `code` is `-N` if killed by signal N (POSIX only, Windows reports the plain exit code); a program that can't start raises, one that exits nonzero does not. stdout/stderr/stdin are pumped concurrently (no deadlock on large data). on Windows it uses `CreateProcess`, so `argv[0]` must be a real program (`cmd`, `findstr`), not a shell builtin or `sh` |
| `os_stdin_read(n: int) -> str` | up to `n` raw bytes from stdin. it waits for `n`, so a shorter answer means end of input and `""` means nothing is left |
| `os_stdin_read_all() -> str` | everything left on stdin |
| `os_stdout_write(data: str) -> int` / `os_stderr_write(data: str) -> int` | raw bytes, no newline added, returns the byte count. stdout is the same stream `print()` uses, so the order holds; stderr write flushes stdout first |
| `os_stdout_flush() -> int` | flushes stdout |

the stdin and stdout functions are for filters and other system utilities that move bytes (audio, images, binary data). strings are byte strings, so any byte value goes through. on windows the stream is switched to binary mode the first time one of them is used. for text lines use `input()` and `print()`.

deliberately left out: `chdir` (it would quietly move every other plugin's relative paths and the cwd fallback for plugin lookup) and running a shell string.
