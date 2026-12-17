# FerBot

An operator bot for FerOS and the Ferra ecosystem, written in [Ferra](https://github.com/ferra-lang/ferra).

FerBot is planned as one bot that can answer from live system state, run services and packages, write and test Ferra code, and drive FerOS's own development loop. It owns its agent loop, tools, permissions and memory in pure Ferra, and reaches models through an API gateway (OpenAI-compatible and Anthropic-compatible adapters behind one internal contract).

FerBot is an optional package, not a built-in FerOS feature. A stock FerOS image stays bot-free, and FerOS works the same without it.

## Status

Early stage. This repository contains:

- [PLAN.md](PLAN.md): the architecture and staged roadmap.
- Four foundation libraries under `libraries/`, each with tests and runnable examples.

Not built yet: the `ferbotd` daemon, the agent loop, the `ferbot` CLI, the desktop chat app, the tool layer, the root helper, skills, hooks, subagents and routines. No real gateway round-trip has been made yet; the gateway client is verified against mock fixtures only.

## Foundation libraries

| Library | Version | Purpose | State |
| --- | --- | --- | --- |
| [https-client](libraries/https-client) | 0.1.0 | HTTPS/HTTP client with streaming bodies, server-sent events and cancellation, on the ecosystem `tls` (TLS 1.3) and `dns` packages | Pull-based streaming API, redirects, certificate verification; 14 tests including loopback mock-server tests |
| [gateway-client](libraries/gateway-client) | 0.1.0 | Model gateway client: one internal contract with OpenAI and Anthropic wire adapters, tool calls, SSE streaming, token and cost accounting, per-context routing and cost caps, secret redaction | 22 tests against mock fixtures; not yet wired to https-client |
| [memory-store](libraries/memory-store) | 0.2.0 | Encrypted long-term memory: Argon2id key derivation, ChaCha20-Poly1305 at rest, budgeted index, topic files, daily log, fenced recall, journal with undo | 10 tests; no re-key or password-change function yet |
| [tool-gate](libraries/tool-gate) | 0.1.0 | Permission pipeline, rule arbitration, modes, remembered grants and per-segment shell authorization; decides only, executes nothing | 37 tests, mostly negative |

Each library README documents its API, behaviour and known limits in detail.

## Architecture

```
 Desktop chat app ──┐
 CLI (ferbot) ──────┼─ typed commands / one event stream (local socket)
 SSH / serial ──────┘
                    │
              ferbotd (daemon, own uid, supervised service)
              ├─ session manager (contexts, threads, turns)
              ├─ agent loop (explicit loop, guards, compaction)
              ├─ gateway client ── HTTPS ──▶ API gateway
              ├─ permission pipeline + tool gate
              ├─ root helper (fixed command vocabulary)
              ├─ memory store (~/.ferbot, mode 700, encrypted)
              └─ event log (NDJSON per thread, redacted, audit)
```

Key design points:

- **Own harness, rented model.** The agent loop, tools, permissions and memory are FerBot's own; models are reached through a gateway.
- **Local policy.** Policy lives in local files the machine owner controls. No vendor control plane, no telemetry, no server-delivered settings.
- **Owner approval.** Diffs, upgrades, root actions, pushes and releases require the owner's approval. Push and release are never automated.
- **Single tool gate.** Every tool call goes through one permission pipeline (deny > ask > allow), with root actions limited to a fixed vocabulary.

See [PLAN.md](PLAN.md) for the full design.

## Build and test

Requires the Ferra toolchain. The libraries use path dependencies into a sibling `ferra-ecosystem` checkout (`json`, `tls`, `crypto`, `datetime`), so clone it next to this repository:

```
<parent>/
  ferbot/
  ferra-ecosystem/
```

Build and test a library from its directory:

```sh
cd libraries/gateway-client
ferra build
ferra test
```

All tests run offline except https-client's loopback tests, which use a local mock server. No API key is needed.

Run an example:

```sh
cd libraries/gateway-client/examples/demo
ferra run
```

Available examples:

- `libraries/https-client/examples/fetch`: buffered GET (`ferra run -- [url] [ca-pem-file]`)
- `libraries/https-client/examples/sse`: POST JSON and stream SSE events
- `libraries/https-client/examples/mock-gateway`: local plain-HTTP SSE server on `127.0.0.1:18099`
- `libraries/gateway-client/examples/demo`: both wire formats against the mock transport
- `libraries/memory-store/examples/demo`: create, write, recall, undo and reopen a store
- `libraries/tool-gate/examples/demo`: pipeline and shell authorization decisions

## Project layout

```
ferbot/
  PLAN.md                 architecture and staged roadmap
  README.md
  libraries/
    https-client/         HTTPS client, streaming, SSE
    gateway-client/       model gateway adapters, routing, accounting
    memory-store/         encrypted memory store
    tool-gate/            permission pipeline and shell authorization
```

Each library has its own `ferra.toml`, `src/lib.fer`, `examples/`, `README.md` and `LICENSE`.

## Roadmap

Each stage is approved before it starts and has its own gate. See [PLAN.md](PLAN.md) section 5 for the full gates.

1. **Gateway client package**: OpenAI and Anthropic adapters, streaming, tool calls, usage accounting, HTTPS client completion.
2. **Bot core, CLI and memory**: `ferbotd` skeleton, contexts and threads, event log, memory store, read-only tools, `ferbot` CLI.
3. **Tool gate and approvals**: permission pipeline, risk classes, approval prompts, per-segment shell authorization, plan mode, root helper.
4. **Coding loop**: compiler, git and QEMU tools, worktree per task, stationarity guard, auto-compaction, reviewer subagents.
5. **Desktop chat app**: contexts sidebar, streaming, approval cards, context meter, memory gauge, model picker.
6. **Skills, routines and context polish**: playbook import, trust-gated hooks, scheduled routines, memory upkeep with cost caps.
7. **Later, separately approved**: FerBrowser tools, MCP, a local-model tier, ACP server, web UI, voice.

The foundation libraries cover groundwork for stages 1 to 3; none of those stages has passed its gate yet.

## Contributing

FerBot is at the planning and foundation stage. Before proposing larger changes, read [PLAN.md](PLAN.md); work follows its stages and gates.

- Keep changes small and in pure Ferra.
- Add tests with each change and run `ferra test` in every library you touch.
- Document known limits honestly in the library README.
- Never commit API keys or other secrets.

## License

A license for the repository as a whole is not yet specified. Each library under `libraries/` is MIT licensed; see the `LICENSE` file in each library directory.
