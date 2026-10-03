# `http` — HTTP(S) client

> native plugin; `import "http"`. Part of the [Plugin Reference](Plugin-Reference).

Thin wrapper over the vendored single-header cpp-httplib (MIT, pinned v0.58.0). Every request **blocks**
the calling thread. Responses are maps `{"status": num, "ok": num, "headers": map, "body": str}` (`"ok"` is
1 for 2xx/3xx; header names are lowercased); connection failures, TLS failures and malformed responses
**raise** — there is no separate network-error return value. Redirects are followed (up to **10** hops),
because the plugin's main job includes fetching release assets that 302 to signed URLs.

`https://` needs OpenSSL at configure time (`libssl-dev` / `openssl-devel`); without it the plugin still
builds, plain `http://` works and `https://` raises (`http_tls_available()` is `0`). With TLS the
certificate **and** hostname are verified against the system CA store by default.

| Function | Notes |
|---|---|
| `http_request(method, url, headers?, body?, opts?) -> map` | `opts`: `timeout` (seconds, default 10; connect/read/write), `follow` (default 1; 0 returns the 3xx itself, target in `headers["location"]`), `verify` (default 1; **0 accepts any certificate — local testing only**), `ca_file` (PEM bundle to trust instead of the system store, e.g. to pin a private CA or a self-signed server cert) |
| `http_get(url, headers?) -> map` / `http_post(url, body, headers?) -> map` | no `opts`; use `http_request` for timeouts/TLS options. `http_post` defaults `Content-Type: application/octet-stream` if none given |
| `http_download(url, path, headers?, opts?) -> map` | same `opts`; writes the body to `path` (relative paths resolve like `write_file`'s, parents created) and returns `{"status","ok","headers","bytes"}` — no `"body"` |
| `http_url_encode(s) -> str` | percent-encodes everything outside `[A-Za-z0-9-_.~]` |
| `http_sha256(data) -> str` | hex digest, for verifying downloads against a published checksum (used by `modules/pkg.embr`) |
| `http_tls_available() -> num` | 1 if this build can do `https://` |
