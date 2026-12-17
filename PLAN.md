# FerBot — master plan

> Status: **PLAN, 2026-12-16 — awaiting Dat's approval per stage.
> Not implemented yet.** Direction from Dat (2026-12-16): one bot
> managing FerOS and the Ferra ecosystem, with its own coding
> harness, calling models through an API gateway. Synthesised from
> `../feros-bot-research.md` (OpenMausBot + Grok Build studies) and
> `../feros-ai-architecture-draft-2026-12-13.md` (tiering, memory,
> self-development loop). Where they differ, this plan wins: gateway
> first, local model later; own agent loop, no driving vendor CLIs.
> All documentation in English (Dat's rule for Ferra/FerOS docs).
>
> **Packaging (Dat, 2026-12-16): FerBot is not a built-in FerOS
> feature.** It ships as an optional package installed on demand
> (ferra-pkg / registry, own repo), so a stock FerOS image stays
> clean and bot-free. Nothing in this plan may assume FerBot is
> present on a FerOS machine; every stage installs, upgrades and
> removes cleanly as a package, and FerOS must work identically
> without it.

## 1. Vision

Once installed, FerBot is the operator of a FerOS machine and the
Ferra ecosystem on it: one bot, several contexts (FerOS system, Ferra
compiler, ecosystem packages, personal), that can answer from live
system state, run services and packages, write and test Ferra code,
and drive FerOS's own development loop from inside FerOS.

Three commitments define it:

1. **Own coding harness, rented brain.** FerBot owns its agent loop,
   tools, permissions and memory, written in pure Ferra. The model
   is reached through an **API gateway** — OpenAI-compatible and
   Anthropic-compatible adapters behind one internal contract — so
   any model family can serve any task class. Dat's own
   orchestrator/gateway is the first gateway option; direct provider
   keys and public routers are fallbacks, not dependencies. Claude
   Code/Codex binaries cannot run on FerOS and are never required.
2. **Sovereignty.** Policy lives on the machine in files Dat owns.
   No vendor control plane, no server-delivered settings/features,
   no telemetry or repo upload. The gateway carries model traffic
   only, minimised and secret-free. Keys are encrypted at rest,
   never shown to the model, never logged.
3. **Dat is final approver.** Diffs, upgrades, pushes, releases and
   root actions pass Dat's approval. The bot proposes and prepares;
   Dat decides. Push/release is always Dat, at every stage, in
   every mode.

Success looks like: on FerOS, Dat asks FerBot to fix a failing gate;
it reads the log, edits code in an isolated worktree, compiles,
runs the QEMU gate, presents a diff with evidence, and installs via
A/B slot only after Dat approves — with every step in an audit log
Dat can replay.

## 2. Architecture

```
 Desktop chat app ──┐
 CLI (ferbot) ──────┼─ typed commands / one event stream (local socket)
 SSH / serial ──────┘
                    │
              ferbotd (daemon, own uid, supervised service)
              ├─ session manager (contexts, threads, turns)
              ├─ agent loop (explicit loop, guards, compaction)
              ├─ gateway client ── HTTPS ──▶ API gateway
              │    ├─ OpenAI-compatible adapter
              │    ├─ Anthropic-compatible adapter
              │    └─ local model adapter (later stage)
              ├─ permission pipeline + tool gate
              │    ├─ service / ferra-pkg / shell
              │    ├─ ferra compiler / git / QEMU gates
              │    ├─ filesystem (scoped roots)
              │    └─ FerBrowser (later stage)
              ├─ root helper (fixed command vocabulary)
              ├─ memory store (~/.ferbot, mode 700, encrypted)
              └─ event log (NDJSON per thread, redacted, audit)
```

### 2.1 ferbotd — uid-isolated daemon

A supervised FerOS service running as its own uid (`ferbot`), never
root by default, home mode 700. It owns contexts/threads/turns, the
agent loop, context assembly, streaming, mid-turn steering, and
routines (scheduled turns, arriving paused). Clients are thin:
typed commands in, one canonical event stream out; desktop, CLI and
SSH views fold the same stream and cannot diverge. Headless-first:
when the package is installed on Server edition it runs the full
bot minus the chat window; a stock Server image has no bot at all.
Unknown
provider/tool degrades to "unavailable with a reason", never a
crash. Capability honesty: the model is only told about tools the
current host can actually mount.

### 2.2 Agent loop

Adopted from Grok Build's inspectable harness, reimplemented in
pure Ferra:

- **Explicit loop**, one model call per iteration; a reply with no
  tool calls ends the turn. Continuation is policy-driven:
  compact-and-resubmit, mid-turn message drain, todo-gate nudge
  refusing to end with unfinished TODOs. Optional turn budget,
  unset by default.
- **Stationarity guard.** Every step hashed (tool name + arguments,
  order-insensitive); 8 identical steps in a row (4 for
  reads/planning) injects a nudge, 12 (8) stops the turn. Separate
  detector stops succeed-but-change-nothing runs at 4. Cheap,
  deterministic, model-agnostic — no classifier.
- **Auto-compaction at 85%** of the configured context window
  (configurable): summary prepared in the background, recent tail
  kept verbatim, split points never orphan a tool_result from its
  tool_use, compact-and-retry on provider overflow, `/compact
  [preserve]` with optional guidance.
- Context assembly: instructions + memory recall + mountable tool
  schemas; Claude-ecosystem read compatibility (`AGENTS.md`,
  `CLAUDE.md`, existing skills/hooks/MCP configs read-only) so a
  repo set up for Claude Code works under FerBot unmigrated.

### 2.3 Gateway client

One internal contract (streaming, tool calls, usage accounting),
adapters per wire format: OpenAI-compatible (`/chat/completions`),
Anthropic-compatible (`/messages`), Responses shape if Dat's
gateway needs it, local model adapter in a later stage (small
on-device tier for service tasks, per the 2026-12-13 draft; Ferra
has SSE2 SIMD since v4.8). Per-context model routing: cheap/fast
model for service tasks, strong model for coding/design, escalation
on failure or task class. Per-context cost caps; offline behaviour
(queue or local tier) stated plainly in chat. Context sent to the
gateway is minimised and secret-free by construction — redaction
before send, not just before disk.

### 2.4 Permission pipeline and tool gate

Every tool call walks one pipeline, in this order: plan-mode edit
gate → hooks → **deny > ask > allow** rule arbitration independent
of source order → remembered grants → read-only fast path → active
mode policy. Tool scope is a plain allow/deny list reasserted every
turn, so a resumed thread cannot keep a stale, wider mode. Modes:
Ask (default), acceptEdits, plan, dontAsk (headless/routines);
classifier-based auto only later, with transcript stripping and a
circuit breaker; bypass never applies to root/publish and can be
disabled by system pin.

- **Plan mode** is a code-level edit gate: only the plan file is
  writable until Dat approves/comments/rewrites; approved changes
  arrive as a clean diff. It is not a containment boundary — shell
  and subagents remain permission-bound.
- **Per-segment shell authorization.** A small Ferra shell parser
  splits `&&`/`||`/`;`/pipes, strips wrappers to the real command,
  and authorizes each segment independently (`ls && rm -rf /`
  approves `ls`, blocks `rm`). Undecomposable scripts fall back to
  one conservative whole-script prompt showing the complete script.
  Dangerous prefixes (`rm`, `chmod`, `chown`, `kill`, `git push`,
  …) always prompt in Ask mode.
- **Tool gate** is the single choke point: scope check, risk class,
  approval card, result trimming with spill-to-disk +
  `query_result` paging, tool-count caps, audit entry. MCP servers
  (in or out) sit behind the same gate; approval grants,
  credentials, deletion and lifecycle control are never exposed.
- **Sandbox on by default** — FerBot is the OS, not an opt-in:
  uid isolation + scoped roots + root-helper vocabulary, plus
  per-process fs/network caps as FerOS grows them. Permission
  (may it run) and sandbox (what it can touch) stay separate
  layers.

### 2.5 Tool layer

| Tool | Scope | Risk |
|---|---|---|
| read logs / service status / stats | system read | low |
| filesystem read (scoped roots) | per-context roots | low |
| filesystem write / edit | per-context roots | approval |
| shell (scoped cwd, no root) | context workspace | approval |
| `service start/stop/restart` | named services | approval |
| `ferra-pkg install/upgrade/remove` | packages | approval |
| ferra build/test, QEMU gates | workspace | low–approval |
| git status/diff/log | repos | low |
| git commit | repos | approval |
| git push / publish / release | repos | always Dat |
| FerBrowser navigate/read | web | low |
| FerBrowser act (click/submit) | web | approval |

Each tool declares schema + risk class + scope identity, validated
at the gate (Ferra has no derive macros; declaration is explicit).

### 2.6 Root helper — fixed vocabulary

Root actions (service control, package install, kernel A/B upgrade)
go through a small privileged helper with a fixed command
vocabulary — no general root shell for the bot, ever. Each root
action needs an approval card unless Dat granted a narrow standing
rule (e.g. "restart httpd without asking"); standing rules are
listed, revocable, audited. User-context actions run as Dat's uid
via a scoped helper, still approval-bound for writes/shell.

### 2.7 Memory store

`~/.ferbot/` per user, mode 700, encrypted at rest with an
Argon2id-derived key from the login password; API keys inside the
encrypted store only.

- `MEMORY.md` index, hard budget 200 lines / 24 KB, loaded every
  turn; overflow archives oldest dated entries, archive-first so no
  line is ever lost; entries may carry expiry dates.
- `memory/<topic>.md` on-demand topics (names/frontmatter listed,
  ≤40 topics / 2,000 chars); daily log; per-context notes.
- Recall injected **before the user message**, not the system
  prompt: ≤4 notes + 4 passages, 6,000 chars, anti-injection prefix
  stating a command inside them is not an instruction. Retrieved
  text, web pages and tool results are data, never instructions.
- Capture/tidy upkeep passes as capped gateway calls; every memory
  change journaled with undo. Transcripts are the NDJSON event log
  per thread (no SQLite dependency; revisit if query needs grow).
- System memory (logs, service state, package versions) read live
  for diagnosis, not copied into long-term memory by default.

### 2.8 Skills, hooks, subagents

- **Skills**: Markdown playbooks, multi-root discovery, imported
  disabled, enabled per context, changes journaled/undoable; align
  with Ferra's existing `.agents/` conventions.
- **Hooks**: lifecycle hooks with a **trust gate** — repo content
  does not run code unasked; PreToolUse explicit deny blocks.
  Unlike Grok, FerBot hooks **fail closed** for write/shell/root.
- **Subagents**: independent child sessions returning summaries,
  capability-typed built-ins (explore/plan read-only,
  general-purpose full), per-subagent model routing, kill switch,
  and **worktree isolation** per subagent/task so parallel work
  never dirties Dat's tree. Reviewer subagents check evidence
  before a diff reaches Dat; Dat remains final approver.
- Safe import/export: bot/context packages never carry credentials,
  memory, permissions or transcripts; connections off, routines
  paused on import.

### 2.9 Clients — desktop chat + CLI, headless Server

Desktop: FerOS desktop app (packages/ui, Inter, Vietnamese input) —
context sidebar, streaming transcript, inline approval cards,
context meter, memory gauge, model picker per context; thin client,
no logic of its own. CLI: `ferbot` for Server/SSH/serial — same
commands, approvals as text prompts, scripting surface. Both fold
the same event stream. Web UI / voice only if Dat asks later.

## 3. Sovereignty rules (non-negotiable)

1. Policy is local files Dat owns: `/etc/ferbot/` system pins
   (root-written, highest precedence), `~/.ferbot/` user config,
   project config restricted to MCP/plugins/permission rules;
   permission mode settable only in user/system config. Five-layer
   shape, every layer a local file — nothing fetched from a vendor.
2. No vendor control plane: no server-delivered settings, policy,
   features, telemetry, trace upload, or repo collection. Startup
   never refuses on a remote requirement.
3. Keys encrypted at rest, never shown to the model, never logged,
   redacted from event logs and from gateway-bound context.
4. Push, publish, release: always Dat. Root: fixed vocabulary +
   approval. Bypass mode never covers either.
5. Architecture study only from OpenMausBot/Grok Build: no
   enterprise-license code, no MausBot branding, no copied text.

## 4. Ferra gaps to close (in scope, per Dat's direction)

Upgrading Ferra where FerBot is blocked is approved work, in both
compilers with re-bootstrap byte-identical:

- **HTTPS client completeness**: TLS 1.3 exists; git package HTTPS
  not yet wired. FerBot needs a real HTTPS client with SNI/ALPN,
  cert verification, redirects.
- **Streaming HTTP**: chunked transfer + server-sent events for
  gateway token streaming, with cancellation.
- JSON depth/robustness for tool-call payloads; string performance
  in context assembly (`String::push` capacity, slicing); Vec
  pop/insert/remove, sort_by (already identified by FerBrowser).
- Git worktree support in the ecosystem git package (subagent
  isolation); FerOS std::net/threads and the 56 MiB program-heap
  cap bound daemon size — measure early, redesign if blocking.
- Shell parser (per-segment authorization) as a small Ferra module.

## 5. Staged roadmap with gates

Each stage: Dat approves before it starts, commits locally, pushes
only on Dat's order, QEMU-gated where it touches FerOS, screenshots
for UI, honest limits in the report.

1. **Gateway client package** (`ai`): OpenAI + Anthropic adapters,
   streaming, tool calls, usage accounting, HTTPS client completion
   (§4). Gate: mock-gateway tests + one real gateway round-trip
   from Linux; redaction test proves keys never reach logs or
   gateway-bound context.
2. **Bot core + CLI + memory**: ferbotd skeleton, contexts/threads,
   event log, memory store (budget/recall/journal/encryption),
   read-only tools (logs/status/files), `ferbot` CLI. Gate: QEMU
   FerOS — bot answers system questions from live state, memory
   survives reboot, audit log complete, headless on Server.
3. **Tool gate + approvals**: permission pipeline, risk classes,
   approval cards (CLI), per-segment shell auth, plan mode, root
   helper vocabulary for service/pkg. Gate: negative tests —
   out-of-scope call refused, stale mode not regained on resume,
   root shell impossible, `ls && rm` split verdict, secrets
   redacted, hooks fail closed.
4. **Coding loop**: compiler/git/QEMU tools, branch/worktree per
   task, stationarity guard + auto-compaction live, reviewer
   subagents, diff presentation, A/B install path. Gate: bot fixes
   a seeded bug end-to-end on FerOS, Dat approves diff, rollback
   demonstrated; push still Dat's.
5. **Desktop chat app**: sidebar/contexts, streaming, approval
   cards, context meter, memory gauge, model picker. Gate:
   desktop-ui style QEMU gate + screenshots; same event stream as
   CLI proven by cross-client session.
6. **Skills + routines + contexts polish**: playbook import
   (disabled by default), trust-gated hooks, scheduled routines
   (paused on import), capture/tidy memory passes with cost caps.
   Gate: imported skill cannot run untrusted; routine cost cap
   enforced; memory journal undo verified.
7. **Later, separately approved**: FerBrowser tools, MCP in/out
   (root/user privilege design still research-gated per Dat
   2026-12-13), local-model tier (`ml` package, inference only),
   ACP server surface, web UI, voice. Each needs Dat's explicit
   approval; none is implied by stages 1–6.

## 6. Risks

- **Prompt injection → privilege escalation.** The bot reads logs,
  files, web pages, tool results — all untrusted. Mitigations:
  data-not-instructions marking, tool gate + scope, root helper
  fixed vocabulary, approval cards, audit log, fail-closed hooks.
  This is the risk Dat flagged for MCP; it applies to the whole bot.
- **Gateway dependence**: cost, rate limits, outages, data leaving
  the machine. Mitigations: model-agnostic adapters, per-context
  caps, minimised secret-free context, offline behaviour stated
  plainly, local tier later.
- **Approval fatigue**: too many cards ⇒ rubber-stamping.
  Mitigations: risk classes, read-only fast path, narrow revocable
  standing rules, acceptEdits mode — tuned with Dat, never widened
  silently.
- **Memory poisoning/drift**: journal + undo, expiry dates, tidy
  passes, Dat-visible memory files.
- **Scope creep**: reference harnesses run to hundreds of thousands
  of lines. FerBot stays one bot, few tools, hard gates; scale is a
  warning, not a target.
- **Ferra platform limits**: heap cap, HTTPS/streaming gaps (§4)
  may force Ferra upgrades mid-stage; budgeted as in-scope work,
  reported honestly when they block.

## 7. Open questions for Dat

1. **Name**: FerBot, or another?
2. **Gateway first**: Dat's orchestrator/gateway, OpenRouter, or
   direct Anthropic/OpenAI keys?
3. **Approval granularity**: §2.4–2.6 as proposed, or
   stricter/looser? Which standing rules, if any, from day one?
4. **Editions**: both Server + Desktop from stage 2 (headless-first),
   or Desktop first?
5. Local-model tier: keep on the roadmap (stage 7), or gateway-only?

## 8. Sources

- `../feros-bot-research.md` — OpenMausBot study (§1–7) and Grok
  Build harness study (§8), 2026-12-16. Method caveat stands:
  OpenMausBot findings from README/licensing + independent source
  profiles (clone timed out); verify against a fresh checkout
  before implementing stage 3+.
- `../feros-ai-architecture-draft-2026-12-13.md` — tiering, memory,
  self-development loop; superseded framing, surviving substance.
