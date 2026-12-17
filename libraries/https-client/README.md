# https-client

HTTPS/HTTP client with streaming response bodies and
server-sent events (SSE), in pure Ferra. FerBot prerequisite
library 1: the gateway client needs token streaming over
HTTPS with cancellation (FerBot `PLAN.md` sections 2.3 and 4).

Built on the ecosystem `tls` package (TLS 1.3) and `dns`
package plus `std::net`. Ferra has no closures, so streaming
is a **pull API**: the caller owns the loop and pulls body
chunks or SSE events one at a time.

## Usage

Streaming SSE (the gateway shape):

```ferra
let mut client = https_client::new_client();
let mut req = https_client::post_json_request(
    "https://gateway.example/v1/chat/completions", body_json);
https_client::add_header(&mut req, "authorization", "Bearer ...")?;

let mut stream = https_client::open(&mut client, &req);
if stream.error.len() > 0 {
    // connect / TLS / response-head failure; stream.status is 0
}
loop {
    let ev = stream.next_sse_event()?;
    if ev.kind == https_client::SSE_EOF { break; }
    // ev.event, ev.data, ev.id, ev.retry_ms
}
stream.close_stream();
```

`open()` returns the stream directly with an `error` field
rather than `Result<ResponseStream, String>`: Ferra codegen
cannot put a struct holding a `TcpStream` in a `Result`
payload (verified on Ferra 4.10.0), the same reason the `tls`
package splits `new_stream`/`connect`. Buffered `fetch()`
does return `Result<Response, String>`.

Buffered fetch and raw chunks:

```ferra
let resp = https_client::get(&mut client, "https://api.github.com/")?;
// resp.status, resp.header_names/values, resp.body (Vec<u8>),
// resp.final_url, resp.redirects, resp.alpn, resp.tls_used
https_client::response_header(&resp, "content-type");
https_client::response_body_string(&resp); // lossy UTF-8

let mut stream = https_client::open(&mut client, &req);
let chunk = stream.next_body_chunk()?; // empty Vec = end of body
let all = stream.read_body_all(1048576)?; // capped drain
```

Requests: `new_request(method, url)`, `get_request(url)`,
`post_request(url, body_bytes)`, `post_json_request(url, json)`,
`add_header`/`remove_header`. Header names are lower-cased;
CR/LF in names/values is rejected (no request smuggling);
`Host`, `Content-Length`, `Connection`, `Accept-Encoding`
and `Transfer-Encoding` are client-managed.

Client configuration (`new_client()` defaults):
`ca_pem` (`""` = system bundle, loaded lazily and cached),
`user_agent`, `follow_redirects` (1), `max_redirects` (10),
`total_timeout_ms` (0 = none), `idle_timeout_ms` (30000),
`max_body_bytes` for `fetch()` (16 MiB), `cancel` token.

Cancellation: `new_cancel_token()` / `cancel_token_clone()` /
`cancel()` / `is_cancelled()`. Copying a token shares the
flag (it wraps an `AtomicBool`), so another thread can cancel
while the streaming thread pulls events. Cancellation is
observed before every read and between chunks/events; a
blocked read is bounded by the idle timeout. It cannot
interrupt a blocked TLS read sooner: the `tls` package loses
a partially read record if a short socket timeout fires
mid-record, so this client never slices reads for polling.
`stream.cancel_stream()` additionally shuts the socket down.

Pure parsers, usable and testable without sockets:
`new_chunked_decoder()` + `chunked_feed` / `chunked_take_ready`
/ `chunked_is_done` / `chunked_finish`, and
`new_sse_parser()` + `sse_feed` / `sse_next` / `sse_finish`.
Both are incremental: any byte split works, including inside
a chunk-size line, between CR and LF, and inside a multi-byte
UTF-8 sequence (SSE lines are decoded lossily once complete).

## Behaviour

- HTTP/1.1, one request per connection (`Connection: close`,
  no keep-alive pool). Any method token; body is one `Vec<u8>`
  (no request-body streaming).
- Redirects 301/302/303/307/308 with relative `Location`
  resolution (dot segments removed). 307/308 preserve method
  and body; 303 becomes GET (HEAD stays HEAD) and drops the
  body; 301/302 become GET only for POST. `Authorization`
  and `Cookie` are stripped when scheme/host/port changes.
- Body framing: chunked (extensions and trailers handled),
  `Content-Length` (repeated headers must agree), or
  read-to-EOF. Interim 1xx heads are skipped; 101 is an
  error. HEAD/204/304 have no body. Truncated bodies are
  errors, not silent short reads.
- DNS via the ecosystem `dns` package; every returned
  address is tried for TCP connect. IPv6 literals work.

## TLS, honestly

The `tls` package is TLS 1.3 only (no TLS 1.2). This client
sends SNI for the URL host, offers ALPN `http/1.1` only
(no HTTP/2; the negotiated value is exposed as `alpn`), and
verifies the certificate chain against the CA bundle, the
leaf validity window, and the hostname (SAN/CN, wildcards).
There is **no insecure-skip-verify option**. With no explicit
`ca_pem`, the system bundle is loaded from
`/etc/ssl/certs/ca-certificates.crt`,
`/etc/pki/tls/certs/ca-bundle.crt`, `/etc/ssl/cert.pem` or
`/etc/pki/tls/cert.pem`; if none exists, HTTPS requests fail
rather than falling back to unverified TLS.

Known limits inherited from the `tls` package: no OCSP/SCT
revocation checking, no client certificates, no session
resumption, and chains with more than 3 presented
certificates are rejected — measured 2026-12-16,
`https://example.com/` (4 presented certs) fails with
`tls: unsupported certificate` while
`https://api.github.com/` succeeds (200, ALPN `http/1.1`).
Raising that cap is a `tls`-package change.

Other limits: no gzip decoding (`Accept-Encoding: identity`
is sent; a gzip body would be returned raw), no proxies, no
cookie jar, no URL userinfo (use an `Authorization` header),
DNS and TCP connect use OS timeouts (`std::net` has no
connect-timeout control).

## Examples

- `examples/fetch` — buffered GET.
  `ferra run -- [url] [ca-pem-file]` (default
  `https://api.github.com/`).
- `examples/sse` — POST JSON, stream SSE events.
  `ferra run -- [url] [ca-pem-file]` (default the mock
  gateway below).
- `examples/mock-gateway` — plain-HTTP local server on
  127.0.0.1:18099 answering with a chunked SSE stream whose
  events are split across chunks.

## Dependencies

Local-build shape (same pattern as FerBrowser): `tls` is a
sibling path dependency into the ecosystem checkout, and
`dns` is a git dependency because `tls` already depends on
git `dns` and Ferra rejects the same package from two
sources. When this library gets its own repo, convert `tls`
to `{ git = "https://github.com/ferra-lang/tls.git", branch = "main" }`
and keep `dns` as the identical git dependency.

## Tests

`ferra test` — unit tests for URL parsing/resolution, header
validation, the chunked decoder and SSE parser (whole and
byte-at-a-time / split-chunk feeds), cancellation, plus
loopback mock-server tests: chunked SSE split across chunks,
redirect + buffered fetch, and idle timeout.

MIT licensed; see LICENSE.
