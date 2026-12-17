# gateway-client

FerBot's model gateway client, pure Ferra. One internal contract
(request / response / stream events / usage) with two wire
adapters, so any model family behind an API gateway can serve
any FerBot context:

| Format | Endpoint | Auth header |
|---|---|---|
| `FORMAT_OPENAI` | `POST {base}/chat/completions` | `Authorization: Bearer <key>` |
| `FORMAT_ANTHROPIC` | `POST {base}/messages` | `x-api-key: <key>` + `anthropic-version: 2023-06-01` |

Part of FerBot (see `../../PLAN.md` §2.3). Optional package: a
stock FerOS image stays bot-free.

## What it does

- **Internal contract** — `Request` (system prompt, user /
  assistant / tool-result rows, assistant tool calls, tool
  definitions with JSON Schemas), `Response` (text, normalised
  finish reason `stop` / `tool_calls` / `length`, tool calls,
  token usage), `Events` for streaming. Struct fields are
  package-private in Ferra; external code uses the accessor
  functions (`response_text`, `event_kind`, `usage_cost_micro`,
  `wire_url`, …) and setters (`set_max_tokens`,
  `set_temperature_milli`, `set_stream`).
- **Tool calls both ways, both formats** — definitions and
  assistant calls/results encode to OpenAI `tools` /
  `tool_calls` / `role:"tool"` and Anthropic `input_schema` /
  `tool_use` / `tool_result` blocks (consecutive calls and
  results are grouped into one wire message). Tool arguments
  are JSON object text; invalid argument/schema JSON is an
  encode error, never sent.
- **Streaming SSE** — incremental `SseParser` (`sse_feed` /
  `sse_finish`, lines may split across chunks) producing
  `EVENT_TEXT`, `EVENT_TOOL_CALL` (argument fragments joined
  per index by `events_to_response`), `EVENT_USAGE`,
  `EVENT_DONE`, `EVENT_ERROR` for both formats, including
  Anthropic `message_start` / `content_block_*` /
  `message_delta` / `message_stop` and OpenAI `[DONE]`.
- **Token + cost accounting** — integer micro-USD end to end
  (no float drift). `PriceTable` prices are configurable per
  model in micro-USD per million tokens (`set_price`);
  `default_price_table()` holds illustrative starting points
  only — verify against your gateway and override. Unknown
  models cost 0 and are reported by `price_known`, never
  silently billed at a guessed rate. `Usage` accumulates
  tokens, request count, and cost across calls.
- **Per-context routing + cost caps** — `Router` maps a
  context name to (format, model, cap in micro-USD; 0 =
  uncapped). `chat_routed` checks the cap before anything is
  sent (a capped context makes zero transport calls), records
  actual spend afterwards, and errors on format mismatch or
  unknown context instead of silently rerouting.
  `check_cap(router, context, estimate)` with estimate 0 means
  "may I make another call at all" and requires headroom.
- **Secrets never leak** — the API key lives only in
  `Client` and the one auth header of a `WireRequest`.
  `client_debug`, `wire_debug`, `call_log_line`, and every
  error this library returns are passed through `redact`,
  which scrubs the exact key and any `Bearer <token>` run.
  A provider echoing the key back in an error body cannot
  leak it into logs. The redaction test proves a sentinel key
  is absent from all of these outputs.

## Transport

Transport is decoupled from the adapters. `encode_request`
turns a `Request` into a `WireRequest` (method, URL, headers,
JSON body); `decode_response` / `decode_stream` /
`SseParser` turn a status + body (or SSE chunks) back into
the internal contract.

Built-in transports (kind-tagged `Transport` struct — Ferra
cannot call trait methods through a generic bound, trait
objects are single-slot, and there are no closures, so this
matches the ecosystem `http` Router / `web` App pattern):

- `mock_transport(status, body)` / `mock_error_transport(msg)`
  — canned replies, captures the last request
  (`transport_calls`, `transport_last_url`,
  `transport_last_header`). Used by every test and the demo.
  No network, no real key.
- `http_transport()` — plain HTTP/1.1 POST over `std::net`
  (chunked responses decoded). For local gateways only; it
  refuses `https://` URLs with an error pointing here.

### Plugging in https-client

The sibling `https-client` library does **not** implement a
trait here and this library does not depend on it. The
integration is the wire boundary:

1. `encode_request(&client, &req, &mut wire)` — read
   `wire_method` / `wire_url` / `wire_header_name` +
   `wire_header_value` / `wire_body`.
2. https-client performs the HTTPS POST itself (SNI, cert
   verification, streaming reads are its job). For streaming,
   set `set_stream(&mut req, true)` before encoding and feed
   response chunks to `new_sse_parser(format, key)` +
   `sse_feed` as they arrive; otherwise collect the body.
3. Hand the result back: `decode_response(format, status,
   body, key, &mut resp)` for a complete body, or
   `events_to_response(&ev, &mut resp)` after streaming.
   Pass the real key as the `secret` argument so provider
   errors are redacted; never log the wire headers raw —
   use `wire_debug(&wire, key)`.

Usage/cost then accumulate with `usage_add(&mut usage,
&prices, model, input_tokens, output_tokens)`, and routing
caps with `check_cap` before / `record_spend` after, exactly
as `chat` / `chat_stream` / `chat_routed` do internally for
the built-in transports.

## Dependencies

Only the ecosystem `json` package (path dependency locally;
registry dependency when published). The ecosystem `http`
package is server-side only (`read_request` /
`write_response`, no client API), so the plain-HTTP transport
is written directly on `std::net`, like the ecosystem `git`
package's remote client. `call_log_line` returns a plain
string so the caller can hand it to the ecosystem `log`
package; no `log`/`datetime` dependency is taken.

## Example

`examples/demo` runs both formats end to end against the mock
transport (tool call, streaming, usage, redacted log line):

```
cd examples/demo && ferra run
```

## Tests

```
ferra test
```

22 `#[test]` tests, all against mock fixtures — no network, no
real API key: encode/decode and tool-call round-trips for
both formats, streamed text/tool-call fragments/usage/done
for both formats, incremental SSE line splitting, error
responses and stream error events, redaction (key absent from
debug strings, log line, provider-echoed errors, transport
errors), cost/usage accounting, routing + cap blocking with
zero transport calls, HTTPS refusal, chunked decoding.

## Limits

- No real gateway round-trip yet: that needs the sibling
  https-client library plus a gateway/key (FerBot plan stage
  1 gate). Everything here is verified against fixtures
  modelled on the two wire formats.
- One choice / content stream per response (no `n > 1`), text
  and tool calls only — no images/audio parts, no
  `tool_choice` forcing, no Responses-API shape.
- Anthropic cache-token usage fields are not accounted yet;
  `input_tokens` / `output_tokens` only.
- `chat_stream` over the built-in transports buffers the
  whole body before parsing events; true incremental
  streaming is `SseParser` fed by https-client chunks.
- Ferra gap worked around, not fixed here: borrowing a
  `String` struct field (`&req.model`) miscompiles in Ferra
  4.9/4.10 (garbage length → OOM/segfault, verified with a
  minimal probe; borrowing a local or a `Vec` element is
  fine). Field strings are cloned into locals before
  borrowing — see `esc` in `src/lib.fer`. Do not simplify
  those clones away until the compiler is fixed.

MIT licensed; see LICENSE.
