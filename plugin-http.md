# `http` - HTTP(S) client

> native plugin; `import "http"`. Part of the [plugin reference](plugin-reference).

**capabilities.** needs `network`, and `filesystem` (`http_download` writes the response to a file). a sandbox that denies either refuses the plugin.

a thin wrapper over the vendored single-header cpp-httplib (MIT, pinned at v0.58.0). every request **blocks** the calling thread. responses are maps `{"status": num, "ok": num, "headers": map, "body": str}` (`"ok"` is 1 for 2xx/3xx, header names are lowercased). connection failures, TLS failures and malformed responses **raise**, there is no separate network-error return value. redirects are followed (up to **10** hops), because one of this plugin's main jobs is fetching release assets that 302 to signed urls.

`https://` needs OpenSSL when you configure the build (`libssl-dev` / `openssl-devel`). the Windows (mingw) build needs nothing installed, it links the static OpenSSL kept in `include/openssl` and reads the system certificate store. without OpenSSL the plugin still builds, plain `http://` works and `https://` raises (`http_tls_available()` is `0`). with TLS, the certificate **and** hostname are checked against the system CA store by default.

| function | notes |
|---|---|
| `http_request(method, url, headers?, body?, opts?) -> map` | `opts`: `timeout` (seconds, default 10; connect/read/write), `follow` (default 1; 0 returns the 3xx itself, target in `headers["location"]`), `verify` (default 1; **0 accepts any certificate, for local testing only**), `ca_file` (PEM bundle to trust instead of the system store, e.g. to pin a private CA or a self-signed server cert), `max_bytes` (the biggest body it will accept, default 64 MiB, 0 for no limit; a bigger response raises) |
| `http_get(url, headers?) -> map` / `http_post(url, body, headers?) -> map` | no `opts` (so the 64 MiB body limit applies), use `http_request` for timeouts and TLS options. `http_post` defaults `Content-Type: application/octet-stream` if none given |
| `http_download(url, path, headers?, opts?) -> map` | same `opts`, but no size limit unless you give `max_bytes`; streams the body to `path` (relative paths resolve like `write_file`'s, parents created) and returns `{"status","ok","headers","bytes"}` (no `"body"`) |
| `http_url_encode(s) -> str` | percent-encodes everything outside `[A-Za-z0-9-_.~]` |
| `http_sha256(data) -> str` | hex digest, for checking downloads against a published checksum (`modules/pkg.embr` uses it) |
| `http_tls_available() -> num` | 1 if this build can do `https://` |
