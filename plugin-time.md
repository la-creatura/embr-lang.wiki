# `time` - wall clock, monotonic timing, sleep, UTC formatting

> native plugin; `import "time"`. Part of the [plugin reference](plugin-reference).

calendar math uses a proleptic-gregorian day-count algorithm (not `gmtime`/`timegm`, which aren't portable between POSIX and MinGW). `strftime`/`get_time` still do the actual format-string work.

| function | notes |
|---|---|
| `time_now() -> num` | seconds since Unix epoch (UTC), sub-second precision |
| `time_now_ms() -> num` | whole milliseconds since epoch (int64-exact) |
| `time_monotonic() -> num` | steady-clock seconds from an unspecified fixed point. for stopwatch use only, wall-clock changes don't affect it |
| `time_sleep(seconds)` | raises on negative |
| `time_format(epoch, fmt, offset?) -> str` | `fmt` is strftime-style. shows the time in the zone `offset` seconds east of UTC (default 0, must be within +-86400). `%z` prints that offset like `+0130`. no named zones, no `%Z` |
| `time_parse(str, fmt, offset?) -> num` | `fmt` is `get_time`-compatible. reads the text as being in the zone `offset` seconds east of UTC, unless `fmt` has `%z` (accepts `+hhmm`, `+hh:mm`, `Z`), which wins. raises (quoting the input and format) on input it can't parse |
| `time_utc_offset(t?) -> num` | seconds east of UTC for the machine's local zone at time `t` (default now), so `time_format(t, fmt, time_utc_offset(t))` prints local time |
