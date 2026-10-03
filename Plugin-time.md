# `time` — wall clock, monotonic timing, sleep, UTC formatting

> native plugin; `import "time"`. Part of the [Plugin Reference](Plugin-Reference).

Calendar math uses a proleptic-Gregorian day-count algorithm (not
`gmtime`/`timegm`, for portability across POSIX/MinGW); `strftime`/
`get_time` still handle the actual format-string parsing/rendering.

| Function | Notes |
|---|---|
| `time_now() -> num` | seconds since Unix epoch (UTC), sub-second precision |
| `time_now_ms() -> num` | whole milliseconds since epoch (int64-exact) |
| `time_monotonic() -> num` | steady-clock seconds from an unspecified fixed point — stopwatch use only, unaffected by wall-clock adjustments |
| `time_sleep(seconds)` | raises on negative |
| `time_format(epoch, fmt) -> str` | `fmt` is strftime-style; `epoch` always interpreted as UTC (no timezone/local-time concept) |
| `time_parse(str, fmt) -> num` | `fmt` is `get_time`-compatible; raises (quoting the input+format) on unparseable input |
