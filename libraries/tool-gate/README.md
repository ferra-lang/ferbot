# tool-gate

FerBot's permission pipeline, tool gate and per-segment shell
authorization, in pure Ferra. This library only *decides* — it does
no IO, runs no hooks and executes nothing. The caller (ferbotd)
executes a tool call when the decision is **Allow**, shows an
approval card when it is **Ask**, and refuses when it is **Deny**.

It implements PLAN.md §2.4–2.6 and the sovereignty rules of §3:
policy is local, push/publish/release is always Dat, root goes
through a fixed vocabulary with approval, and bypass never covers
either.

## The pipeline

Every tool call walks one pipeline, in this order:

1. **Scope check** — is the tool mounted for this turn at all? Tool
   scope is a plain allow/deny list, reasserted every turn via
   `begin_turn`, so a resumed thread cannot keep a stale, wider mode.
   `intersect_scope` narrows a parent scope for a subagent; a child
   can never widen it.
2. **Plan-mode edit gate** — in plan mode only the plan file is
   writable; direct writes and write-classified shell segments are
   denied until the plan is approved.
3. **Hooks, fail closed** — an explicit hook deny blocks; a hook
   error (crash, timeout, garbage) blocks write/shell/root/publish
   calls. The library never runs hooks itself; the daemon reports
   outcomes with `add_hook`.
4. **Rule arbitration** — deny > ask > allow over *every* matching
   rule, independent of source and insertion order. A project allow
   can never override a system deny.
5. **Remembered grants** — narrow standing approvals ("restart httpd
   without asking"), listed and revocable with `revoke_grant`.
6. **Read-only fast path** — low-risk read-only calls pass.
7. **Mode policy** — Ask (default), acceptEdits (edits pass, shell /
   root / publish still ask), plan, dontAsk (headless: anything not
   pre-approved is denied, nobody is present to ask), bypass
   (everything passes **except root and publish**, which it never
   covers; a system pin can disable bypass entirely, degrading it
   to Ask).

Publish can never be turned into Allow by any rule, grant or mode:
the strongest outcome this library returns for a publish call is
Ask, and that approval is Dat's own, outside the library.

Every `Decision` carries the verdict, the pipeline stage that
produced it, and a human-readable reason — UI-agnostic, so a desktop
approval card, a CLI prompt (`approval_prompt`) and the audit log
(`decision_audit_json`, one NDJSON object) all render from the same
value.

## Shell authorization

`authorize_shell` parses a script and authorizes each segment
independently:

- Splits on top-level `&&`, `||`, `;`, `|`, `&` and newlines,
  respecting single/double quotes and backslash escapes — quoted
  operators do not split.
- Strips wrappers to the real command: `sudo`/`doas`/`pkexec`
  (marks the segment root), `env`, `xargs`, `timeout`, `nice`,
  `nohup`, `stdbuf`, `command`, `exec`, `time`, `watch`, `ionice`,
  `chrt`, `taskset`, `flock`, `busybox`, `systemd-run`, leading
  `VAR=value` assignments, and `/path/to/` program prefixes.
  `sudo env FOO=1 /bin/rm -rf /tmp/x` is authorized as `rm`, so a
  deny rule on `rm` catches it; rules also match the raw segment,
  so a deny rule on `sudo` or `bash` still bites.
- `sh -c '...'` (also bash/zsh/dash/su/runuser) recurses into the
  inner script segment by segment.
- Dangerous prefixes (`rm`, `chmod`, `chown`, `kill`, `dd`,
  `git push`, `git reset --hard`, `find -exec`, service restarts,
  package installs, redirects into `/dev/*`, …) **always prompt in
  Ask mode**, even when an allow rule or a remembered grant would
  otherwise cover them. Deny still wins.
- Read-only commands (`ls`, `grep`, `git status`, `service x
  status`, …) take the fast path; unknown programs ask. Write
  redirects (`> file`) make a segment a write; read redirects do
  not. `git push` and friends are publish; service control and
  `ferra-pkg install/remove/upgrade` are root.
- Undecomposable scripts — command substitution `$(...)`,
  backticks, process substitution, heredocs, subshells,
  control-flow keywords (`for`/`while`/`if`/`case`/…), `eval`,
  `source`, a program name taken from a variable, interpreter
  one-liners (`python3 -c`, `awk` with `system()`), `bash script.sh`,
  unbalanced quotes — fall back to **one whole-script Ask** showing
  the complete script (Deny in dontAsk mode; a matching deny rule
  or a failed hook denies outright; bypass does not cover them).

So `ls && rm -rf /` allows `ls`, asks on `rm`, and the overall
verdict is the most restrictive segment verdict.

## Usage

```ferra
let p = tool_gate::policy(tool_gate::Mode::Ask);
let scope = tool_gate::scope_new();
let mut rules = tool_gate::rules_new();
tool_gate::add_rule(&mut rules, "shell", "rm", tool_gate::Verdict::Deny, "system");
let grants = tool_gate::grants_new();
let hooks = tool_gate::hooks_new();

let d = tool_gate::authorize_shell(&p, &scope, &rules, &grants, &hooks, "ls && rm -rf /");
// d: overall deny; segment 0 allow, segment 1 deny.
```

See `examples/demo` for a runnable version:

```
ferra run --manifest-path examples/demo/ferra.toml
```

## Limits (honest)

- The shell parser is an authorization parser, not a full shell:
  it deliberately refuses to decompose anything it cannot model
  exactly, and asks about the whole script instead. It does not
  expand variables, globs or tildes; a segment like `rm $DIR/*`
  is authorized as `rm` with unknown operands (dangerous, so it
  prompts in Ask mode).
- Read-only/dangerous classification is a curated list, biased
  conservative: unknown programs ask. It is not a sandbox —
  permission (may it run) and sandbox (what it can touch) stay
  separate layers (PLAN.md §2.4); uid isolation, scoped roots and
  the root helper's fixed vocabulary are enforced by the daemon.
- Rules and grants match on tool name plus a target prefix on a
  word boundary. There is no glob/regex matching and no
  argument-level policy beyond the prefix.
- `json` is a path dependency into the local ecosystem checkout
  (used only for audit-entry escaping); switch it to a git
  dependency when this library moves to its own repository.
- Ferra shape constraints: collections are structs of parallel
  `Vec` columns (no `Vec<struct>`), and enum-valued fields are
  stored as `i32` codes behind `*_value`/`*_from_value` converters.

## Tests

```
ferra test
```

Negative tests cover: deny beating allow in both insertion orders,
plan mode blocking writes (direct and via shell), bypass refused
for root/publish and disabled by system pin, publish never allowed
by rule/grant/bypass, hooks failing closed, stale mode not regained
on resume, segment split verdicts, quoted operators not splitting,
wrapper-hidden `rm` caught, dangerous prefixes prompting despite
allow rules/grants, and undecomposable scripts asking whole.

## License

MIT. See `LICENSE`.
