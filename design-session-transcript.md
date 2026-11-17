# Session transcript store: turns, provenance, fork & rollback

> Issue [#144](https://github.com/sinrimin/harness-nexus/issues/144) · Status: design (P1 + P2 scope) · 2026-11-17

The platform assistant's transcript storage is rebuilt around three primitives —
**turns**, **per-row provenance**, and an **archive-suffix rollback model** — and session
**fork / rollback / restore** are built on top. The transcript port is split out of
`AssistantRepository` so a future server-side machine agent (loop on the server, tools on
enrolled machines) reuses the transcript machinery unchanged.

## 1. Current shape

Two tables back the assistant today:

- `assistant_sessions` — one row per session: owner, assistant config, title, timestamps,
  permission mode.
- `assistant_messages (session_id, seq, item)` — one row per message part
  (`user` / `assistant` / `toolResult` / `note`; `item` is JSON). Seq is allocated by the
  caller as live-max+1; every turn re-reads all rows and rebuilds the model context from
  them; the web replays the same rows into the message stream.

Turns exist only in memory: a per-user busy gate, a depth-1 queued prompt, and settlement
bookkeeping in the realtime module. Nothing durable records "this turn ran on this model,
started here, stopped with this reason".

## 2. Why change

A production incident established the first two gaps; the rest are structural.

1. **Rows carry no timestamps.** The transcript cannot answer when a turn happened;
   duration and replay heuristics have nothing to anchor on.
2. **Provenance is erased on rebuild.** The history rebuild labels every historical
   assistant row with the *current* turn's api/model/provider. pi-ai's cross-model
   protections (tool-call id normalization to `^[a-zA-Z0-9_-]+$`, thinking downgrade) are
   gated on "this message came from a different model", so they never engage. The
   incident: a session ran tool calls on an `openai-responses` provider (that adapter
   records tool-call ids as `call_id + "|" + item id`), then switched to an
   anthropic-compatible relay; the replayed `tool_use.id` contained `|`, failed the
   pattern check, and the relay wrapped the 400-class validation error as
   `429 / shell_api_error` — indistinguishable from rate limiting, so retries were
   pointless. Persisting the real per-row binding makes the normalization fire and the
   request pass. Upstream pi-ai versions still gate the normalization the same way, so
   the fix belongs in what WE persist.
3. **No truncation primitive.** Storage offers whole-session delete only; nothing can
   express "roll back to turn N", reversibly.
4. **Turns are not durable.** The UI must synthesize turn boundaries from timestamps,
   and fork/rollback have no anchor that guarantees an assistant row and its tool results
   move together.

## 3. Design principles

1. **The turn is the unit.** Fork, rollback, turn folding, and replay anchor on turn
   boundaries; an assistant row and its tool results can never be split — the
   orphaned-toolResult failure class becomes structurally impossible.
2. **The transcript is append-only compute history.** Rollback *archives* a suffix (rows
   stay, marked), archived rows remain a valid fork source, and seq values are never
   reused (allocation is max over all rows including archived).
3. **Transcript / model context / environment are separated.** Fork and rollback act on
   the transcript only; machine-side state is never rolled back by conversation
   operations. Model-context compaction (summary + boundary) and the capability
   fingerprint are recorded *beside* the transcript, never by rewriting it.
4. **Row storage stays.** Decision, against a single context blob per session: row
   appends are cheap (no per-turn full rewrite), a crashed turn leaves its persisted
   prefix on disk, fork is a row copy, rollback is a row marking, and incremental replay
   is natural.
5. **Typed columns over JSON blobs for stable triples.** Provenance is three columns
   (`provider_id` / `model_id` / `model_api`), not a JSON field — stable shape, queryable.
   Composite evolving state (compaction, usage) stays JSON.
6. **ISO-8601 TEXT timestamps**, per the repository's existing convention across tables.

## 4. Schema

One migration; every new column is nullable/defaulted so existing code runs unchanged.

```sql
-- sessions: the anchor row gains typed, single-purpose columns
ALTER TABLE assistant_sessions ADD COLUMN title_source       TEXT;    -- 'fallback' | 'llm' | 'user'
ALTER TABLE assistant_sessions ADD COLUMN fork_of_session_id TEXT;    -- lineage
ALTER TABLE assistant_sessions ADD COLUMN fork_at_turn       INTEGER; -- lineage: fork point (turn no)
ALTER TABLE assistant_sessions ADD COLUMN compact_json       TEXT;    -- {summary, boundaryTurn, preTokens, postTokens, createdAt}
ALTER TABLE assistant_sessions ADD COLUMN cap_fingerprint    TEXT;    -- hash of config + tool groups + MCP + skill bindings
ALTER TABLE assistant_sessions ADD COLUMN usage_json         TEXT;    -- session-aggregated usage + calibrated tokenScale

-- turns: durable truth for what is today in-memory state
CREATE TABLE assistant_turns (
  session_id  TEXT NOT NULL, turn_no INTEGER NOT NULL,
  user_seq    INTEGER NOT NULL,                    -- opening user row (anchor)
  provider_id TEXT, model_id TEXT, model_api TEXT, -- the binding actually used this turn
  status      TEXT NOT NULL,                       -- running | settled | error | aborted
  stop_reason TEXT, usage_json TEXT,
  started_at  TEXT NOT NULL, settled_at TEXT,
  PRIMARY KEY (session_id, turn_no)
);

-- messages: turn anchor, timestamp, provenance, archive marker
ALTER TABLE assistant_messages ADD COLUMN turn_no     INTEGER;
ALTER TABLE assistant_messages ADD COLUMN created_at  TEXT;
ALTER TABLE assistant_messages ADD COLUMN provider_id TEXT;   -- assistant rows only
ALTER TABLE assistant_messages ADD COLUMN model_id    TEXT;
ALTER TABLE assistant_messages ADD COLUMN model_api   TEXT;
ALTER TABLE assistant_messages ADD COLUMN archived_at TEXT;  -- rollback suffix marker
```

Field notes:

- `compact_json.boundaryTurn` anchors model-context compaction to a turn — it converges
  naturally when a rollback moves the head below it, and the summarized-away rows remain
  in the transcript for UI replay.
- `cap_fingerprint` records which tool/config surface the model saw (assistant config +
  tool groups + MCP servers + skill bindings, hashed). A mismatch at turn open marks the
  session stale; mid-session capability refresh (system-section append) is future work on
  top of the same column.
- `usage_json` carries the session-aggregated usage and the calibrated token scale, so
  estimation calibration survives across turns instead of resetting each turn.
- No discriminator column, and no machine/workspace fields, are added to
  `assistant_sessions`: product lines get their own session tables (see §9); the
  transcript store is what they share.

## 5. The transcript port

The message/turn methods move out of `AssistantRepository` into a `TranscriptRepository`
(core port; sqlite + memory drivers implement it). Session/config methods stay where
they are.

```ts
interface TranscriptRepository {
  appendMessage(sessionId, row)            // rows now carry turn_no / created_at / provenance
  listMessages(sessionId)                  // archived_at IS NULL, ordered by seq
  listMessagesAll(sessionId)               // including archived (restore, fork-from-archived)
  allocateSeq(sessionId)                   // max(seq) over ALL rows + 1 — never reused
  appendTurn / settleTurn / listTurns      // turn lifecycle
  archiveFromTurn(sessionId, turnNo)       // rollback
  restoreArchived(sessionId)               // undo rollback (suffix invariant enforced)
  copyTranscript(srcId, dstId, uptoTurn)   // fork: rows + turns, original seqs kept
}
```

Session ids are globally unique, so nothing in this port is assistant-specific — that is
the point of the split.

## 6. Runtime wiring

- **Turn open** (realtime module, inside the session's transaction chain): insert a
  `running` turn row with the resolved provider/model/api; every message row written
  during the turn carries `turn_no` + `created_at`; assistant rows carry the real binding
  (provenance).
- **Turn settle**: `stop_reason` / usage / `settled_at` land on the turn row. Turn-tail
  becomes stored truth; the UI's timestamp-based synthesis remains only as a fallback for
  legacy rows.
- **History rebuild**: assistant rows with provenance replay under their **own**
  api/model/provider — pi-ai's cross-model defenses engage (this closes the platform side
  of the incident in §2). Rows without provenance (legacy) keep today's behavior of
  stamping the current turn's binding.
- **Seq allocation** moves to `allocateSeq`: max over ALL rows of the session (archived
  included) + 1. Seqs are never reused; after a rollback new rows simply skip the
  archived range.
- **Capability fingerprint**: computed at turn open from the current bindings; a mismatch
  with the stored value marks the session stale (surfaced in the UI; refresh semantics
  land later).

## 7. Fork / rollback / restore

```
POST /api/assistants/sessions/:id/fork      { atTurn? }  → new session id
POST /api/assistants/sessions/:id/rollback  { atTurn }   → 204
POST /api/assistants/sessions/:id/restore                → undo the latest rollback
```

- **fork** — snapshot copy of live rows + turns with `turn_no <= atTurn` (default: the
  head), executed inside the source session's transaction chain for consistency. Original
  seq values are kept. Lineage columns (`fork_of_session_id`, `fork_at_turn`) land on the
  new session; title is `<source title> · fork` with `title_source='user'`; owner is the
  source owner. Tool-call audit rows are NOT copied — they are execution records, not
  transcript. A running turn on the source is fine: only persisted rows can be copied,
  so the snapshot is always consistent.
- **rollback** — refused (409) while a turn is running on the session; the parked queued
  prompt is dropped; `archiveFromTurn` marks every live row with `turn_no > atTurn`; a
  compact boundary beyond the point converges; open viewers get a history rebuild.
- **restore** — clears the archive marker on the contiguous archived suffix. The service
  maintains the invariant that the archived set is always a suffix of the live
  transcript; `restoreArchived` refuses anything else.
- Boundaries are turn numbers only. Rollback to an arbitrary row index is deliberately
  not offered — it could split a toolResult from its assistant row.

## 8. Migration & backfill

- `turn_no` / turn rows are derived for existing sessions by splitting on user rows (a
  user row opens a turn); derived turns get `status='settled'`, timestamps NULL.
- `created_at` and provenance backfill NULL (no invention); `archived_at` NULL.
- Legacy transcripts that already contain `|`-shaped tool-call ids are **not**
  batch-repaired: every new turn writes provenance, and cross-provider replay of
  provenance-carrying rows is normalized automatically by pi-ai; the exposure ages out
  with history. Rows without provenance keep today's passthrough behavior.

## 9. Forward compatibility: server-side machine agent sessions

A planned product line runs the agent loop in the platform server while tools execute on
enrolled machines (bash / read / write over the existing machine control channel). The
commitments this design makes for it:

- **Separation of compute / state / environment.** Compute (loop + transcript) lives in
  the server. State (working tree, shells, processes) lives on the machine and is
  anchored by machine-session fields — execution cwd, project cwd, worktree identity.
  Environment (the tool surface) is advertised by the machine daemon and recorded per
  session as a capability fingerprint. Conversation-level fork/rollback never attempts to
  roll machine state back; environment anchoring is data on the machine session row, not
  a conversation operation.
- **Own session table.** Machine agent sessions get their own table with their own typed
  columns (machine binding, the cwd / project-cwd / worktree trio, agent-definition
  binding, capability fingerprint, compact state, usage, title + title source). They do
  NOT grow discriminator columns on `assistant_sessions`.
- **Shared transcript.** The transcript store, turns, and fork/rollback machinery are
  product-line agnostic; the `TranscriptRepository` split (§5) is what makes the reuse
  zero-change.

## 10. Phasing & acceptance

| Phase | Scope | Acceptance |
|---|---|---|
| P1 | schema + port split + provenance write/read + turn lifecycle + seq-never-reuse | a session switching models across the openai-responses ↔ anthropic wires no longer trips the `tool_use.id` pattern error; turn rows pair 1:1 with message rows |
| P2 | fork / rollback / restore endpoints + services + UI (turn-anchored) + stale fingerprint badge + history rebuild broadcast | rollback→restore round-trip; fork-from-archived works; the suffix invariant is covered by tests; the running-turn refusal path |
