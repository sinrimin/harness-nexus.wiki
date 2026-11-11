# Assistant session titles: prompt-time fallback + background refinement

> **Status:** shipped (issue #109, v0.1.0-alpha.11) — build notes in §7.
> Scope: the PLATFORM-ASSISTANT
> session rail's titles only — the machine rail keeps #14's first-prompt
> stance (agent-owned sessions are not ours to retitle).
> **Origin:** trial finding + a proven three-part design borrowed from
> another project's portal (DSH `session-title` semantics, simplified).

## 1. Problem

The title is a raw slice of the first user message, written only when the
FIRST TURN SETTLES (`assistant/runner.ts`):

- The rail shows the generic "untitled" for the entire first turn.
- `.slice(0, 80)` counts UTF-16 units — a surrogate pair can be split
  (emoji mojibake), and newlines/control characters land in the stored title
  verbatim.
- The title is NEVER refined: a long chatty opener is the permanent label.

## 2. Design

### 2.1 Fallback at PROMPT time (not settle)

When the first user message is appended (turn start), derive and persist
immediately, then push `assistant:sessions`:

1. Strip ANSI/OSC escapes and control characters.
2. Collapse whitespace to a single line.
3. Truncate by CODEPOINTS (~40) — never splits a surrogate pair.

The rail has a real title from the moment the turn starts; the turn-error
path is covered too (settle never had to run).

### 2.2 Background model refinement (fire-and-forget)

Fired at first prompt, parallel with the main turn; `void`-shaped, zero
impact on it. One small call on the session's OWN provider/model/credential
(the runner already resolves them — NOT the decision model):

- first-prompt ONLY, `maxTokens` 64, 20s timeout, no retry;
- system prompt: one line of plain text, SAME LANGUAGE as the user's
  message, ~5 words or ~10 CJK characters, no Markdown/quotes/code;
- validate the reply: reject a leading `` ` `` `*` `#` `>` quote, code
  fences, list markers — any failure returns empty and keeps the fallback.

### 2.3 Precedence — user rename wins

Already implicit in the single `title` column (`''` = auto) plus the rename
service (empty = restore auto): fallback and LLM writes only touch an empty
title, EXCEPT the refine may replace the exact fallback value it was fired
with (fallback → llm is allowed; llm never overwrites a later user rename).

## 3. Disciplines

- The title never enters the model context — list/header display only.
- Refinement sees only the FIRST prompt: later topic drift does not retitle
  (deliberate, DSH-compatible).
- No startup backfill needed: the display fallback chain already covers
  legacy empty titles.

## 4. Verification plan

Unit tests: the derivation (cleaning, emoji-safe truncation) and the reply
validator. Rig: a refine round-trip on the fake provider; the rail shows the
fallback during turn one; a rename during a slow refine pins (the late
result is dropped).

## Build notes (2026-11-02, shipped)

- The fallback write and the refine both live in `realtime/assistant.ts`
  `startTurn` (right after the first user row's append) + the pure halves in
  `assistant/titles.ts` (`deriveFallbackTitle`, `validateRefinedTitle`,
  `refineSessionTitle`). The refine rides the runner's `buildModel` seam —
  unit harnesses pin `titleRefine: false` so a scripted single response
  feeds the TURN, not the refine.
- Removing the runner's settle-title exposed a latent clobber: settle spread
  the turn-start session snapshot, which would now overwrite a mid-turn
  rename (or the refine's own landing). Settle writes onto the LIVE row
  instead — title ownership stays with whoever wrote it last.
- Rig round-trip: a fake anthropic endpoint answers the refine's system
  prompt with a CJK title; the rail showed the refined title end-to-end
  (browser + socket), and a prompt carrying OSC/ESC noise was accepted,
  cleaned into the fallback, then refined — protocol-level probes.
