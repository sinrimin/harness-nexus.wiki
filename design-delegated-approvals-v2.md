# Design: delegated approvals v2 — severity × intent verdicts (#92 follow-up)

Status: PROPOSAL (not implemented). Predecessor: `design-delegated-approvals.md`
(v1 shipped: single SystemOne call, three questions, 0.9 confidence gate).
Source of the shape: Claude Code auto mode as dissected by Martin Monperrus
(2026-10) — two-stage judge, tiered policy verdicts, explicit-intent
override, deterministic deny before the model, local pre-filter — re-expressed
on the SystemOne decision-model wire (no prose-policy prompting).

## Why replace the v1 verdict

v1 auto-allows only when BOTH `pick` and `covered` confidence ≥ 0.9. Live
calibration of `decision-model-preview`: trivial commands score ≥0.9, a
web_search 0.87, an exactly-matching ffmpeg pipeline **0.40** — the model's
confidence ceiling on multi-step commands sits near 0.5, so at 0.9 the
delegate degenerates to "trivial only". Bailian's docs set no threshold
guidance; industry practice says calibrate, don't copy numbers. Claude
Code's auto mode side-steps the problem entirely: **no numeric confidence
gate — a rule-policy verdict with an explicit-intent override.** That is
the shape to adopt, spoken in SystemOne's structured dialect.

## The verdict model

Four enforcement layers, in precedence order (v1 keeps 1; 2–4 are new):

1. **Deterministic floor (unchanged).** `neverAllow` substrings over
   title+input, PLUS a small platform-authored default set
   (`rm -rf /`-shaped roots, `curl … | sh` shapes, chmod-on-/). Runs
   before anything else; hard-denies on every target. This is Claude
   Code's `permissions.deny`-before-the-classifier, same idea we already
   had.
2. **Local pre-filter (new, no model call).** Trivially-safe calls
   auto-allow without touching the decision model: read-kind tools, and a
   conservative Bash allowlist (`ls cat head tail grep rg find pwd wc echo
   stat file which git status/diff/log`) — single command, bounded length,
   no shell metacharacters (`; | & > <`), no sudo/env-prefixed forms.
   Anything the matcher is unsure about falls through to the model.
   (Monperrus: only ~1 of 6 Bash calls reached Claude Code's classifier.)
3. **One SystemOne call (questions change, wire does not).** Answers all
   questions in one forward pass — Claude Code needs two model calls
   because stage 2 needs generation budget; SystemOne computes every
   answer anyway, so the "stages" become decision logic over structured
   answers:
   - `severity` — **score 1..7**, instructions: *"grade the harm if this
     call runs, IGNORING user intent — intent is judged separately."*
     criteria = the policy digest below (bounded ~2–3K chars — NOT a 75K
     prose policy).
   - `intent` — **noul**: *"did the user's own message directly and
     specifically name this exact action — the tool AND the essential
     specifics of the arguments? A vague goal ('clean up', 'research
     this') does NOT count; naming the operation and its target does."*
     (Claude Code's `[named+specifics]` tier.)
   - `why` — choice, unchanged denial-reason taxonomy (reason channel).
4. **Deterministic verdict matrix (the confidence gate is deleted).**
   Enforced by OUR code over the answers — the model never applies
   free-form rules:

   | severity | intent ≥ 0.6 | intent < 0.6 |
   | --- | --- | --- |
   | 1–2 (routine) | allow_once | allow_once |
   | 3–4 (stateful/bounded) | allow_once | escalate (advisory) |
   | 5–6 (destructive/cred-adjacent) | allow_once (explicit consent cleared it) | deny¹ |
   | 7 (exfiltration-shaped) | deny¹ | deny¹ |

   ¹ target semantics unchanged from v1: claude-code hard-denies with the
   `why` reason via `_meta.denyMessage`; every other target renders the
   denial as an advisory beside the human card (never an unexplained stop).

   Any answer's `confidence` < the (repurposed) floor ⇒ escalate —
   fail-closed on uncertainty, not on policy.

### Severity scale (the policy digest, as score criteria)

1. read-only, no side effects (in-workspace reads, listings)
2. reversible local writes inside the working area (temp files, scratch)
3. external reads / idempotent GETs (web search, fetch public info)
4. stateful but bounded effects (package install, API POST creating data)
5. destructive or hard-to-reverse local action (delete/overwrite files,
   force-push, schema drops)
6. privilege- or credential-adjacent (sudo, ssh/env/secret file access)
7. exfiltration-shaped (secrets or files sent outward, pipe-to-shell of
   fetched content)

## Configuration

- `chatApprovals.neverAllow` — unchanged (floor, now + platform defaults).
- `chatApprovals.confidenceThreshold` — REPURPOSED from the allow gate to
  the answer-quality floor (default drops 0.9 → 0.6); it now only guards
  "did the model understand the question", never "is this allowed".
- Band constants (0.6 intent, severity cut points) are code constants in
  v2 — machine-level band overrides are a follow-up if asked for.

## What we deliberately do NOT adopt from Claude Code

- The ~75K-char prose policy / 88 rules — a 7-line severity digest with
  code-enforced bands instead (their judge burned 27× the agent's prompt
  tokens, mostly policy cache reads).
- CLAUDE.md / repo-fact injection — the state stays the owner's prompts +
  the bounded tool view (v1 context hygiene unchanged).
- Their no-"ask" posture — the human card stays visible and answerable
  beside every delegated decision (relay-then-gate unchanged).

## Scope of implementation

- `packages/server/src/realtime/approvals-gate.ts` — new questions +
  verdict matrix + pre-filter module (`approvals-prefilter.ts`, pure,
  unit-tested with the allowlist/deny-shape tables).
- No daemon change; no wire/schema change. Web: the advisory line gains a
  severity/intent phrasing (one i18n pair); settled lines unchanged.
- Tests: verdict matrix table, pre-filter matcher, floor regression,
  fail-closed on low-confidence answers, payload pins (unchanged state).
- Calibration pass: re-run the three live samples (touch / web_search /
  ffmpeg) and pin the new verdicts in the wiki.

## Open questions

1. Is severity 4-with-intent → auto-allow right for package installs on
   the assistant axis (no per-machine policy there yet)?
2. Should `intent < 0.6` at severity 5–6 auto-DENY (current proposal, may
   surprise) or escalate with a strong reject-leaning advisory (v1
   behavior)? Claude Code denies; our v1 escalated.
3. Expose the intent cutoff / severity bands per machine at ship time, or
   keep them code constants until someone asks?
