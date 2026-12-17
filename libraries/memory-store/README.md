# memory-store

FerBot's encrypted long-term memory store, in pure Ferra
(PLAN.md §2.7). Optional-package library: nothing here assumes
FerBot is installed on the machine.

## What it does

- **Encrypted at rest.** Every content file is a ChaCha20-Poly1305
  AEAD blob (`crypto` package) with a fresh random 12-byte nonce per
  write and the logical file name as AAD, so blobs cannot be swapped
  between files undetected. A wrong password fails cleanly at
  `open` via an AEAD verifier in `store.header`; a tampered file
  fails decryption loudly.
- **Index with a hard budget.** `MEMORY.md` is capped at 200 lines /
  24 KiB. Overflow archives the oldest dated entries into
  `memory/archive.md` — archive-first, so no line is ever lost
  between writes. Entries may carry an expiry date;
  `prune_expired` archives expired entries, and recall excludes
  them even before pruning.
- **Topic files.** `memory/<topic>.md`, listed by name +
  frontmatter `description:` (or first line), at most 40 topics /
  2,000 chars of listing. Topic names are `[a-z0-9-_]{1,64}`;
  `archive` is reserved.
- **Daily log.** `daily/<YYYY-MM-DD>.md` append/read.
- **Recall.** `recall(store, query, today)` returns a block meant to
  be injected **before the user message, never in the system
  prompt**: at most 4 index notes + 4 topic passages, at most 6,000
  chars total, wrapped in anti-injection fencing that states the
  contents are data, not instructions. Fence markers inside stored
  text are escaped so memory cannot break out of the fence. No
  match returns an empty string. Scoring is distinct query terms
  present (ASCII-lowercased substring) — simple and explainable, no
  embeddings.
- **Journal + undo.** Every mutation is journaled (encrypted)
  *before* it is applied, with the full prior content. `undo`
  restores the most recent not-yet-undone change (deleting a file
  the change created); repeated calls walk further back.

## Crypto — read this before trusting it

- **KDF: Argon2id** (RFC 9106, from the `crypto` package since
  crypto 0.3.0; default m = 19 MiB, t = 2, p = 1 — the OWASP
  floor, ~0.5 s per unlock measured on a shared host with pure
  Ferra — 16-byte random salt, 32-byte key). Override via
  `create_with_params(root, password, m_kib, t, p)`; the
  parameters are recorded in `store.header` (`kdf=argon2id`,
  `argon2_m_kib=`, `argon2_t=`, `argon2_p=`) and honoured on
  `open`, with the crypto package's bounds enforced so a crafted
  header cannot force unbounded work. **Legacy stores** created
  by memory-store 0.1.0 (`kdf=pbkdf2-hmac-sha256`, default 60,000
  iterations) still open read-compatibly, but they are **not**
  silently re-keyed — there is no re-key function yet, so a
  legacy store keeps its non-memory-hard PBKDF2 key until it is
  recreated. PBKDF2 remains in the code for that read path only
  (verified against the RFC 7914 §11 vectors); new stores never
  use it.
- **AEAD: ChaCha20-Poly1305** from the `crypto` package
  (AES-GCM is also available there; ChaCha was chosen for constant-
  time software behaviour without AES-NI assumptions).
- Salt and nonces come from `crypto::random_bytes` (`/dev/urandom`).
- The derived key lives in the `Store` value in memory; there is no
  zeroisation API in Ferra, and no password-change/re-key function
  yet.

## Platform limits (Ferra `std::fs` gaps, worked around)

- **No `chmod`**: keeping the store root at mode 700 is the
  installer's / FerOS package's job, as PLAN.md §2.7 intends.
- **No `rename`**: writes are not atomic. A crash mid-write can
  leave a torn file, which then fails AEAD verification instead of
  decrypting to garbage; the journal-before-change order keeps
  `undo` able to restore the prior content.
- Builds on the released Ferra 4.9.0 (no 4.10-only string slicing /
  `Vec::remove` / `String::new`); local helpers fill those gaps.
- Caps are enforced in **bytes**, which is stricter than the char
  caps in the plan for non-ASCII text.
- Recall searches the index and topic files only; the archive and
  daily log are cold storage. Search is ASCII-case-insensitive
  substring matching, so Vietnamese text matches byte-exactly apart
  from ASCII case.

## Layout on disk

```
<root>/
  store.header            plaintext: kdf id + parameters, salt, verifier
  MEMORY.md.enc           index (200 lines / 24 KiB hard budget)
  journal/<seq>.enc       change journal, one encrypted record per change
  memory/<topic>.md.enc   topic files
  memory/archive.md.enc   overflow + expired entries
  daily/<date>.md.enc     daily log
```

## API sketch

```ferra
let store = memory_store::create("/home/user/.ferbot", password)?;
memory_store::add_index_entry(&store, "2026-12-16", "gateway first", "")?;
memory_store::add_index_entry(&store, "2026-12-16", "temp note", "2027-01-01")?;
memory_store::write_topic(&store, "ferbot", "---\ndescription: notes\n---\n...")?;
let listing = memory_store::list_topics(&store)?;      // <=40 topics, <=2000 chars
let block = memory_store::recall(&store, "gateway", "2026-12-16")?;  // fenced, <=6000
memory_store::prune_expired(&store, "2026-12-16")?;
memory_store::undo(&store)?;
let reopened = memory_store::open("/home/user/.ferbot", password)?;
```

See `examples/demo` for a runnable version.

## Tests

```
ferra test
```

Covers PBKDF2 vectors (legacy read path), a hand-built legacy
PBKDF2 store opening under the Argon2id code, Argon2id header
recording, encrypt/decrypt round-trip, wrong password,
tamper detection, line- and byte-budget overflow archiving with
nothing lost, recall caps + fencing (including a forged fence
marker in stored text), journal undo, expiry, and topic listing
caps / name validation.

MIT licensed; see LICENSE.
