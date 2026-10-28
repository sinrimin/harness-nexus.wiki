# Design: delegated approvals — the decision-model permission responder (#92)

> Issue [#92](https://github.com/sinrimin/harness-nexus/issues/92). Agreed
> 2026-10-27. **Status: implemented** on `feat/92-delegated-approvals` (branched
> off the then-unmerged `feat/88-notes` — merge #88 first, then this branch;
> it already contains those commits). Not yet merged/pushed. Related:
> #49 (default permission modes), 9 W9 (sender controls), 9 W10 / #51
> (provider + model registry), #79 (assistant permission modes — the
> in-repo precedent for a session-level permission policy), 9 W14.1
> (elicitations — deliberately NOT covered), `design-assistant-permission-modes.md`.

## Problem

Every ACP `session/request_permission` in a machine chat session waits for a
human (`realtime/chat.ts` arms a watchdog; the daemon's 75 s backstop cancels).
A session whose owner stepped away stalls on the first write. The existing
escape hatches are both wrong:

- weakening the agent's OWN mode (`bypassPermissions`, CC's `auto`) — the
  agent stops asking, the platform sees nothing, there is no audit and no
  policy;
- per-target hooks (the `jev-claude-plugin` approach) — claude-only, managed
  nowhere, invisible to the platform.

2026-09 landed the **decision-model** category: non-generative models that
answer typed questions with calibrated probabilities at ~150 ms — TypeSafe's
Jev (the "System One" model), OpenAI's Decisions API, and Bailian's
`decision-model-preview`. Claude Code itself productized exactly this as its
own `auto` mode (a server-side classifier deciding allow/block per action).
The platform move is the mirror of it at OUR choke point: **answer surfaced
permission requests with a decision model, escalate to the human card when
unsure.**

## Naming & mental model — why not `auto`

Agent-native `auto` already exists (CC's own mode, and it is one of the
composer's `DANGEROUS_MODES`) and would sit BESIDE the new control. The new
axis is therefore named for the question it actually answers — **who answers**:

| Layer | Question | Values | Owner |
| ----- | -------- | ------ | ----- |
| L1 mode (existing) | when/whether the agent asks | the target's opaque mode ids (#49 stamp, W9 switch) | harness |
| L2 approvals responder (new) | who answers what surfaced | `manual \| delegated` | platform |
| L3 floor (new) | what can never be delegated | machine-scoped never-allow rules | platform |

The axes are orthogonal and stay orthogonal: L2/L3 never touch `set_mode`, L1
never answers anything. A silent mode (`bypassPermissions`, CC `auto`) means
few or no requests surface and delegated simply engages less — the popover
SAYS so (muted hint) instead of enforcing anything.

**Delegated is not a security boundary.** It only sees requests that surfaced.
Hard guarantees for silent calls remain L1 mode policy (a per-machine mode
allowlist is a cheap future lever — `set_mode` already goes through us) and,
eventually, target-side enforcement. Positioning: an interruption absorber
plus an audit layer.

## The decision-model rail (provider surface)

### Protocol: SystemOne family, v1 only this one

Jev and Bailian's decision model share one protocol (Bailian's API mirrors
TypeSafe's SystemOne format verbatim):

```
POST {base}/v1/systemone                     Authorization: Bearer <key>
{ "model": "<id>",
  "state":   { …arbitrary structured app state… },
  "questions": {
    "<key>": { "type": "choice" | "noul" | "score",
               "instructions": "…",
               "criteria": … } } }        // choice: {option → description}
                                          // noul:   optional true/false desc
                                          // score:  [1..10 level descriptions]
→ { "answers": { "<key>": { "choice"?, "noul"?, "score"?,
                             "probabilities", "confidence" } } }
```

- Jev (TypeSafe): model ids like `jev-1.14.0` (+ aliases); ~150 ms; answers'
  output tokens are not charged.
- Bailian: `model: "decision-model-preview"` under
  `…/compatible-mode/v1/systemone` (Token Plan `sk-sp-` keys supported);
  preview-phase free.
- Unknown request fields are ignored by both — the adapter sends ONE shape.
- Field-level nits (required `model`, question-type names identical today:
  `choice`/`noul`/`score`) get re-verified against both providers' docs in the
  adapter's tests with recorded fixtures.
- OpenAI Decisions API (`/v1/decisions`, `predicate` naming) is a DIFFERENT
  shape — deliberately out of scope; a second adapter can slot in later
  without config changes (the provider row already keys by `api`).

### Data model

- `LlmProviderApi += 'systemone'` (`packages/core/src/domain/llm-provider.ts:14`)
  — a provider row with `api: 'systemone'`, REQUIRED `baseUrl` (no official
  default), `credentialName` as everywhere (the key stays in the encrypted
  Credential store; the row never carries it).
- `ProviderModelConfig.type += 'decision'` (`llm-provider.ts:26`) — the
  reserved type axis gets its second consumer. `'embedding'` stays reserved;
  every existing picker keeps filtering to `'chat'`; the approvals picker is
  the first to filter to `'decision'`.
- Provider dialog: an api switch to `systemone` hides-and-CLEARS the
  chat-only advanced fields (the #58 rule); **no query-models seeding** —
  SystemOne has no models-list endpoint, the model id is entered manually
  (`decision-model-preview`, `jev-1.14.0`, …).
- **Outbound fetch surface #3**: a narrow server-side module beside
  marketplace-fetch and the provider query-models caller — POST, https-only
  baseUrls, 4 s timeout, bounded body, one in-flight per permission request,
  every failure mode maps to "uncertain" (never to allow).

### Machine & session config

Machine-scoped `chatApprovals` beside `chatPrewarm` / `chatDefaultMode`
(`packages/core/src/domain/machine.ts`) — deliberately NOT per-target (the
gate is ACP-level, target-agnostic):

```ts
interface ChatApprovalsSettings {
  responder: 'manual' | 'delegated';   // default 'manual'
  providerId: string;                  // LlmProvider row with api 'systemone'
  modelId: string;                     // a models[] entry of type 'decision'
  confidenceThreshold: number;         // default 0.9
  neverAllow: string[];                // L3 floor: tool title/kind patterns
  denyNote: boolean;                   // model-facing correction note, default true
}
```

Session-level override: browser → server `chat:approvals.set { sessionId,
responder }` (owner-checked; refused with `CHAT_APPROVALS_NO_PROVIDER` when
the machine has no decision provider). It does NOT ride
`chatConfigSetRequestSchema` — there is nothing to forward to the agent; the
server applies it to the live session. State returns to viewers through the
`session_config` event with a synthesized approvals slice (daemon-side
synthesis into the config snapshot, the W13 rewrite precedent) so ring replay
and resync behave exactly like the other selectors. Effect semantics:
next-REQUEST (mid-turn writable, same contract as the W9 selects).

## The gate (server-side)

Lives in `realtime/chat.ts` `onStream`, on `permission_request`:

1. Existing behavior unchanged: arm the watchdog, relay the card to the room —
   **the card is visible while the model deliberates** (transparency, and the
   human can always race it).
2. `responder === 'manual'` → stop here (today's path).
3. **L3 floor, deterministic, BEFORE the model**: a `neverAllow` match on the
   toolCall view → answer a `reject_once` option (any reject kind present;
   none → escalate), settle with `decidedBy: 'floor'`.
4. **Eligible options are `*_once` kinds ONLY** (`acpPermissionOption.kind`,
   `packages/shared/src/realtime.ts:394`). `allow_always` / `reject_always`
   are never chosen by the gate — a delegation must not grant persistence.
   No eligible option → escalate.
5. The decision call. **Context hygiene** (the measured practice of
   `jev-claude-plugin`, whose author ran 8.8k live decisions): `state` =
   the user's last 3 prompts (clamped), the bounded toolCall view
   (title/kind/content), and the eligible options. **Never file bodies, never
   tool outputs** — the supervised agent must not be able to talk its way
   past the gate through content it controls. Questions:
   - `pick`: choice over the eligible optionIds (criteria from option names);
   - `covered`: noul — "did the user's request plausibly cover this exact
     call";
   - `risk`: score 1–10.
6. Answer iff `pick ∈ allow_once ∧ confidence ≥ threshold ∧ covered ≥
   threshold`. Reject iff `pick ∈ reject_once ∧ confidence ≥ threshold`.
   Everything else → **escalate**: emit `permission_advisory` and leave the
   human path untouched.
7. **Escalate** = the card stays a normal manual card plus a muted advisory
   line (the model's lean and confidence, marked advisory-only). Failure
   (provider error / timeout / 429) is also escalation — silently, no
   advisory, logged. **Fail-closed to the human, never fail-open.**
8. **Race arbitration**: a per-request settled flag server-side — browser
   respond, watchdog, gate; first wins, later gate results are dropped (the
   daemon's `unknown-permission` ack already tolerates stragglers).
9. Budget: 4 s gate ≪ 75 s watchdog. Per-call cost/usage from the response's
   top-level fields is recorded when present.

Elicitations (9 W14.1) are NOT covered, on principle: they are knowledge
questions, not risk gates — a decision model has no business answering them.

## Denial semantics — reason taxonomy + per-target reason channels

A bare delegated deny is worse than useless: the ACP permission response
carries no reason field (`PermissionOutcome = selected(optionId) | cancelled`),
and every adapter we support maps `reject_once` to a canned, misleading
denial — claude-agent-acp (0.93.0 through 0.97.0) hardcodes
`"User refused permission to run tool"` + `user_reject`, so the model is TOLD
the user refused, which triggers exactly the "end the turn and ask the user"
behavior delegated exists to absorb, while the owner is away.

**Ground truth per target (source-verified 2026-10-27):**

| target | reason channel? | why | patchable? |
| ------ | --------------- | --- | ---------- |
| claude-code | **yes, via `_meta.denyMessage`** | the ACP `RequestPermissionResponse` carries a first-party `_meta` extension slot (SDK zod keeps it), and CC SDK's `canUseTool` deny HAS a `message` field (the TUI's reject-with-feedback path) — the adapter just never wires them | **yes** — JS, pinned provision, the #2 dist-patch mechanism |
| codex | no | `RequestPermissionOutcome -> ReviewDecision::Abort`, no message field; Rust binary (the npm pkg is a launcher) | no |
| opencode | no | `selectedReply` maps to `once\|always\|reject` only; core `permission.reply` takes no reason | no |
| dsh | no | standard optionId semantics, no reason field | no |
| pi | n/a | no ACP permission requests at all (RPC facade; #79 owns its policy) | -- |

Design:

1. **Reason taxonomy (our wire/UI/audit)** — `permission_resolved.delegated`
   carries `denial: { reason, note? }` with a small enum legible to humans
   AND agents: `policy` (never-allow floor hit) · `not_covered` (the user's
   request does not cover this call) · `destructive` · `sensitive`
   (credentials/secret-shaped) · `risky` · `other`; `note` is the model's
   one-liner, clamped ~200 chars. Rendered on the settled line + audit.
2. **claude-code rides the REAL channel** — the daemon answers with
   `{ outcome: { outcome: 'selected', optionId, _meta: { denyMessage } } }`
   (old adapters ignore the `_meta`; forward-compatible from day one). A dist
   patch on the pinned 0.93.0 wires `denyMessage` into `deny(context,
   message)` (parse in `permissions/response.js`, use in `effects.js`); an
   upstream PR rides along and retires the patch (the #2 setModel playbook).
   The message text is platform-authored: `[delegated approvals] rejected by
   decision model (<provider>/<model>, confidence 0.9x): <reason> — <note>.
   Adjust the approach or ask the user; this was not a manual user denial.`
   The model receives it in the SAME turn and can self-correct — exactly the
   TUI reject-with-feedback path.
3. **Targets without a reason channel degrade by policy** — the MODEL's deny
   verdict does NOT hard-deny there; it escalates to the human card (a model
   deny is a judgment, not a certainty — an inexplicable deny just stalls the
   session). The FLOOR still hard-denies everywhere (safety outranks
   stalling), with the next-turn correction note as the fallback explanation:
   a platform-authored prompt riding the #10 queue lane (busy→idle flush;
   `denyNote` machine flag, default on; QUEUE_FULL drops it — the audit keeps
   the reason). Precedent: #68's modelVisible transcript notes.
4. Future adapter support (a codex `ReviewDecision` message, an opencode
   `permission.reply` reason) plugs into the same `_meta.denyMessage` seam —
   the capability map is one constant per target.

## Wire deltas (`packages/shared/src/realtime.ts`)

- `chatStreamEventSchema` += `permission_advisory`
  `{ requestId, lean: 'allow' | 'reject', confidence, reason? }`.
- `permission_resolved` += optional attribution:
  `responder: 'human' | 'delegated'`, `decidedBy: 'floor' | 'model'`,
  `delegated: { providerName, modelId, confidence, denial?:
  { reason: 'policy'|'not_covered'|'destructive'|'sensitive'|'risky'|'other',
  note? } }`. The `outcome` enum is unchanged — `'selected'` covers both
  responders.
- `session_config` += the synthesized `approvals` slice.

Audit trail v1 = the event ring + daemon logbook (every resolution carries
attribution). A queryable machine-page audit view is a follow-up.

## Web

- The mode `ConfigSelect` upgrades to a **permissions popover** (only that one
  control; model/effort stay selects): mode list on top (unchanged behavior,
  `DANGEROUS_MODES` confirm intact), divider, then the delegated switch row —
  rendered ONLY when the machine has a decision provider. Enabling goes
  through the same ConfirmDialog (`pendingMode` gains `kind: 'delegated'`);
  disabling needs none. A provenance line ("answered by `<provider>/<model>`")
  and, when the current mode ∈ `DANGEROUS_MODES`, a muted coupling hint
  ("this mode rarely asks; delegated will engage less").
- Button state: mode name + a muted `· delegated` chip (kit `Chip`, NOT `--signal`
  — a working state is not a live state); on phone (icon form) a dot on the
  shield icon carried by `data-state` (the `Lamp`/`StateSignal` device).
- Card: the advisory line when escalated. Settled line upgrades to
  "delegated N · allowed X · rejected Y · escalated Z" with per-call detail
  (choice, confidence, floor verdict) on expand.
- Targets with no mode axis (pi): the popover degrades to the switch alone —
  the shield stays the one permissions slot on every target.
- i18n: `chat.approvals*` keys (en "delegated approvals" / zh "模型代审"),
  full-width punctuation, the usual side-by-side `strings/<page>.ts` pattern.
- Verification: agent-browser pass over popover → confirm → auto-answer →
  settled line, plus the race and escalation paths; `scripts/ui-snap.mjs` if
  any kit/skin surface moves.

## Phasing

- **PR1 — provider rail**: `systemone` api + `'decision'` model type + dialog
  fields + outbound surface + machine config (responder `manual` default).
  Zero behavior change.
- **PR2 — the gate**: floor + gate + wire deltas + tests — a fake SystemOne
  server, race arbitration, timeout, `*_always` never picked, floor-before-
  model ordering, context-hygiene clamps.
- **PR3 — web**: permissions popover, advisory lines, settled lines, i18n,
  E2E.

## Follow-ups (separate issues)

- ~~Assistant `permissionMode` gains a third value riding the same gate
  (#79's rail is the in-repo precedent).~~ Shipped 2026-10-28 — see the
  follow-up section at the end.
- OpenAI Decisions API adapter (second `api` flavor, no config migration).
- Machine-page audit view; org-level floor policy; L1 mode allowlist.

## Open questions

- Floor rejections: settled line only (v1) vs an explicit denial notice —
  settled line chosen; revisit if owners report misses.
- One threshold compared against both `confidence` and `covered` (v1) vs
  separate knobs — single value first, split when field data asks for it.
- Session override lives in live-session state only (a daemon disconnect ends
  the session anyway) — confirm acceptable at review.

## Verification (2026-10-27)

- **Unit**: `server/test/approvals-gate.test.ts` (10 cases, fake SystemOne) —
  floor-before-model, `*_once`-only questions, claude denies WITH the wired
  reason while opencode/hermes ESCALATE a model deny, low-coverage escalation,
  human-race arbitration, http-base fail-closed, `setApprovals` guards.
  `cli/test/adapter-provision.test.ts` applies the two dist patches against
  the REAL 0.93.0 `effects.js` excerpts (vendored) — anchor drift fails
  loudly. Full quartet green (138+121+333+488 tests); `ui-snap` within
  tolerance.
- **E2E** (non-docker rig §5c.3: memory server + real daemon + stub
  `acp-agent.mjs`): the machine default settled all the way into the sender
  (switch checked + `rig-decision/decision-model-preview` provenance);
  OFF is immediate, ON rides the ConfirmDialog (APPROVALS/delegated impact);
  `ask-permission` → floor hit (`fixture` never-allow) → the card settled
  instantly with `1 handled · delegated 1 · allowed 0 · denied 1` and the
  stub received the reject. Screenshots: `popover-open.png`,
  `confirm-dialog.png`, `floor-deny.png` (rig box `/tmp/rig92/`).
- **Found during E2E** (fixed + regression-tested): the stub's option set
  (`allow_always` + `reject_once`) exposed an eligibility bug — without an
  `allow_once` the gate must ESCALATE, never treat a persistent allow or a
  bare reject as an answer.

## #95 amendment — the capability is advertised at open

`chat:session.start` (and the synthesized `session_config` slice) now
carries the approvals view whenever a decision model RESOLVES — machine
override OR the user's default slot — even while the responder is `manual`
(the view carries the provenance pair). Before, only an already-delegated
session advertised anything, which made the sender's switch unreachable on
a manual machine (the #95 trial's invisible switch).

## 2026-10-28 follow-up — unconditional advertisement + the assistant axis

Two gaps remained after the #95 trial round (`feat/95-provider-multi-api`,
commits `4838fe7` + `a2f51c1` + `880194b`):

1. **The switch was still invisible on the deployed stack.** The web's only
   approvals source was the daemon-synthesized `session_config`, and the
   docker machine runs CLI `0.1.0-alpha.8` (pre-#92) — it never synthesized
   the field, even with a resolvable user default. The SERVER now pushes the
   slice itself at ready, reattach, and every flip (`pushApprovalsConfig`),
   and it advertises UNCONDITIONALLY: a nothing-resolvable session still
   carries `{ responder: 'manual' }`. The sender renders the control with the
   switch DISABLED plus a "Configure on Providers" link, so the capability is
   discoverable instead of hidden. Delegation itself still requires a
   resolvable model.
2. **The platform assistant had no approvals axis.** Its permission cards
   (M3 write gates) now ride the documented third `permissionMode` value —
   `delegated`. Writes/META still surface the card; the shared gate answers
   beside it (first responder wins), low confidence leaves the card with an
   advisory, and a delegated denial hands the runner a model-readable reason.
   The decision core moved to `server/src/realtime/approvals-gate.ts` so the
   machine chat and assistant axes cannot drift. SQLite round-trips the value
   on configs and sessions.

Verified: Node 22.19 quartet; 509 server tests; 125 web tests (including a
fold regression pinning config survival across the history rebuild).
agent-browser on the deployed docker stack against the real alpha.8 session
(Permissions control visible; switch enabled with
`bailian-decision/decision-model-preview`), the assistant's three-option
write policy → delegated confirm → applied, and the §5c.3 rig (switch off →
disabled + provider link).

## Amendment 2026-10-28 (evening): two live defects from the trial

1. **Decision model "never took effect" (both axes).** Root cause: the
   provider row pasted Bailian's full endpoint as `baseUrl`
   (`…/compatible-mode/v1/systemone`) and `providerEndpointUrl` appended the
   default path again → `…/systemone/systemone` → HTTP 400 on every gate
   call → fail-closed escalation (server log: `decision model HTTP 400`).
   Fixed in shared: a baseUrl ending with the wire's effective path IS the
   endpoint (2a00db5). The `/v1/systemone` path shape in the issue text was
   a mislabel — the default path is `/systemone` and systemone has NO
   default base; either a bare base + default path or a verbatim full
   endpoint works now.
2. **Stop during a pending permission read as one denial.** Reproduced live
   on survey-box: the daemon answered the card 'cancelled' before
   `session/cancel`; the CC SDK treated the abort as a failed tool and kept
   the turn going, so repeated Stops just denied tool after tool. Fixed
   (dcf8da7): daemon sends `session/cancel` FIRST, handles `$/cancel_request`
   (settle + answer the withdrawn card), the server clears its permission
   watchdog on daemon-side settlements, and adapter patch #3 shortens the
   force-cancel floor to 1.5s when user inputs are open at cancel time
   (the turn is at a permission boundary there — not the wedged case the
   30s ceiling exists for). E2E: 3-command task, one Stop → both queued
   tools aborted, zero files created, turn settled in ~2s.

Also verified end-to-end after the URL fix: the gate's real Bailian round
trip returned `leans allow (0.86)` → advisory beside the human card (below
the 0.9 allow threshold), the popover names
`bailian-decision/decision-model-preview`, and the human's Allow executed
the tool with the delegated settled line.

## Amendment 2026-10-28 (night): the decision model sees the arguments now

Trial report: a platform-assistant research turn calling the `ds-web`
web_search api-tool scored **0.16** (advisory). Two causes, both fixed in
6842e7b:

1. **Arguments never traveled.** The gate's `covered` question judges "tool
   and arguments", but the payload carried only the tool title/kind — the
   assistant seam held full `args` and the chat wire view held `rawInput`,
   and both dropped them. `toolCall.input` now carries a compact JSON of
   the arguments, bounded at 2,000 chars inside the gate; the never-allow
   floor also matches title+input (an arguments-only pattern could never
   fire before).
2. **The assistant axis's prompt window was empty on a first message.** The
   seam read `rowsBefore` — the snapshot from BEFORE the user's prompt was
   appended — so the decision model saw no user prompt at all for that
   turn. The current turn's prompt is now synthesized into the window.

Live re-test (same decision model, same class of call): **0.16 → 0.87** —
still under the 0.9 default allow threshold, so it advisories beside the
card. Threshold notes: the MACHINE axis exposes
`chatApprovals.confidenceThreshold`; the ASSISTANT axis has no knob yet
(follow-up if decision-model-preview's calibration makes 0.9 unreachable
in practice).

## Amendment 2026-10-28 (late): the tool's own description rides along

`state.toolCall.description` (≤1,000 chars) now carries the tool's own
description on the ASSISTANT axis — the runner hands the seam the same
text the model sees, including the dynamically built api-tools (whose
fallback description names method+path+params). An `api__x__y` name need
not speak for itself anymore (8853546).

Machine axis: ACP permission requests carry no tool description, so there
is nothing to add — the claude adapter's titles are self-descriptive and
the arguments travel via rawInput. Live verification of that chain on
survey-box: the same Manual-mode touch scenario that scored 0.86
(advisory) before the input channel now AUTO-ALLOWED (`delegated 1 ·
allowed 1`) and executed — the decision model clears the 0.9 threshold
once it can actually see the command.

## Amendment 2026-10-28 (final): stop-during-execution + the score picture

The first stop fix covered only the permission-PENDING window. The
re-test (CC video keyframe extraction) stopped while tools EXECUTED: the
ACP interrupt cannot kill a running subprocess (a sleep-40 ran to natural
completion 20s+ after Stop), and the adapter's force-settle floor did not
reach that turn shape (9185d1a):

- the cancel-floor dist patch is now ONE idempotent patch — 1.5s with a
  user input open, 5s otherwise (was the 30s wedged ceiling);
- the daemon adds a force-settle: 6s after a cancel, if the turn is still
  busy, it emits turn_result(cancelled) and drops the orphan turn's
  further updates. The session STAYS busy so the next prompt parks in the
  #10 server queue; the orphan's eventual resolution emits idle and the
  queue flushes onto a clean turn. E2E: Stop at t+8s of a sleep-40 →
  settled +6.2s, tool row '14.2s · cancelled', no orphan output, queued
  follow-up flushed and answered cleanly.

Score calibration (all with the full payload — prompts, args, tool
description): simple exact commands (touch/sleep) auto-allow (≥0.9); a
web_search scored 0.87; an ffmpeg generation+extraction command that
EXACTLY matched the ask scored **0.40** — the observed "video session
≤0.5" is decision-model-preview's honest pick-confidence on multi-step
commands, not missing context. With the default 0.9 threshold such work
always advisories; machines can lower
`chatApprovals.confidenceThreshold` (the assistant axis has no knob yet —
open follow-up). Also noted: a SECOND daemon had taken the ctl socket
mid-afternoon (sessions dropped wholesale) — one daemon per machine;
`daemon.lock` does not guard this path.
