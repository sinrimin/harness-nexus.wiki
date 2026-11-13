# Design: live Sender — writable mid-turn selects + queued follow-ups (#10)

The user's ask (2026-09-22): while a turn runs, the Sender should not be
read-only — model / permission mode / thinking level stay writable, and
sending new input mid-turn QUEUES it for the next turn. Ground truth that
gated this design: [`research-live-sender.md`](research-live-sender.md) —
every target ACCEPTS mid-turn config writes (server+daemon already forwarded
them; only the web locked the selects), while prompt-while-busy is
heterogeneous (claude queues natively, opencode joins the run, dsh rejects,
our pi façade rejects) — so the queue lives in OUR stack.

## Decisions (recorded on the issue)

- Queue UI: a CHIP floating ABOVE the composer card — outside it, right-
  aligned (2026-09-23 refinement: inside the card it read as an attachment
  preview; the user asked for it to hover above the Sender instead), never a
  transcript row (it is a sender affordance, not history).
- Depth 1 — a second parked send bounces `QUEUE_FULL`.
- The parked entry is cancellable (chip `×`) and editable — edit is
  TAKE-BACK-TO-DRAFT: click returns the content to the composer and drops
  the slot; re-send re-queues. One daemon-free op for both.
- Turn cancel DROPS the parked entry (does not auto-send).
- The queue lives on the SERVER, not the daemon (refined from the initial
  proposal while sizing): zero daemon changes, `queue.cancel` is atomic at
  the server, the slot rides the live-session record (channel close drops
  it for free), and the flush hook is the busy→idle transition the server
  already observes.

## Wire

- `shared/realtime.ts`: `ChatStreamEvent` gains
  `{kind:'queue_state', prompt: PromptBlock[] | null, flushed: boolean}` —
  SERVER-emitted only (never daemon); `prompt: null` clears the slot and
  `flushed` distinguishes clear-because-it-RUNS from clear-because-cancelled.
  New browser→server op `chat:queue.cancel {sessionId}` (ack
  `{accepted:true}`, idempotent). `chat:message.send`'s ack gains
  `queued: boolean`.
- Server `realtime/chat.ts`: `LiveSession.queuedPrompt` (the slot).
  `onMessageSend`: busy → park (emit `queue_state`, ack `queued:true`),
  second park → `QUEUE_FULL`; the per-machine ACTIVE budget still guards
  IDLE sends (a queued send serializes behind the running turn, adds no
  concurrency). `onStream`'s busy→idle transition is the flush hook: emit
  `queue_state(null, flushed:true)` then forward the parked
  `chat:message.send` to the daemon. `onTurnCancel` and `onQueueCancel`
  drop the slot (`queue_state(null, flushed:false)`). `reattach` replays a
  non-empty slot so a re-joining viewer restores the chip.
- Daemon: UNCHANGED — its `session-busy` reject stays as the race backstop
  it always was; the parked entry only reaches the daemon (and its history
  ring) when it actually runs, so the transcript stays honest.

## Web

- `fold.ts`: `queued` slice; a `queue_state` event sets/clears it. The
  FLUSH conversion lives in the reducer: `queue_state(null, flushed:true)`
  while a chip exists folds the parked blocks into a USER row first —
  every viewer saw the chip (live or via reattach replay), so every viewer
  can materialize the row; late joiners get it from the daemon ring.
- `composer.tsx`: `controlsDisabled = disabled` (selects + attach stay
  writable mid-turn; the trigger tooltip shows "applies from the next
  turn" while a turn runs). While `turnActive` with a non-empty draft, the
  primary Send (title "Queue message") renders ALONGSIDE Stop; empty draft
  is Stop-only. The chip (rendered by `AgentSession.tsx`, floating above the
  card): clock glyph + label + mono preview + take-back (pencil) + cancel (×).
- `AgentSession.tsx`: `send()` no longer bounces on `turnActive` — mid-turn
  it skips the optimistic `user_message` dispatch (the chip is the
  projection; the fold adds the row at flush), acks `queued:true` as a
  toast, `QUEUE_FULL` as an error (draft restored). `queueEdit` prefills
  the draft from the parked blocks (text → value, `resource_link` → file
  refs, image → attachments) then `queue.cancel`s.

## Semantics summary

| Moment | Behavior |
| --- | --- |
| Turn running, change a select | forwarded immediately; the running turn keeps its pinned config — applies from the next turn (claude-code may apply sooner; dsh/pi have no permission modes at all) |
| Turn running, send | parks (chip + toast); `QUEUE_FULL` if the slot is taken |
| Turn running, chip × / pencil | slot dropped atomically server-side (pencil also refills the draft) |
| Turn ends (idle) | `queue_state(null, flushed:true)` → `user_message` echo → forwarded prompt runs |
| Stop pressed | turn cancelled AND the parked entry dropped (`flushed:false`) |
| Page refresh / second tab | `queue_state` replayed on reattach — the chip restores |

## Multi-viewer (#11, 2026-09-23)

Two gaps surfaced when two windows of the same account watched one
session:

- **Prompt echo.** The daemon's live stream never carries the user's own
  message (ACP `session/update` is agent-side), so the user row existed
  only on the sending tab's optimistic dispatch — every other viewer saw
  just the agent's rows. The SERVER now emits a `user_message` stream
  event (`{kind:'user_message', blocks}`) to the room on BOTH send paths
  (direct and queue flush); the web dropped the optimistic dispatch and
  the fold's flush-row workaround, so the echo is the single source of
  truth. No adapter can double-render it: no live user-item kind exists.
- **Turn state after refresh.** The fold's history ingestion rebuilds
  from scratch and force-closes running rows, so a viewer (re)joining
  mid-turn landed with `turnActive=false` (Send where Stop belongs) even
  though `LiveSession.busy` was true. When the server relays a history
  batch for a busy session it follows it with a synthetic
  `session_status {state:'active'}` — same socket, emitted after the
  history event, so the rebuild-then-set order is guaranteed.

Verified with two simultaneous rig viewers: live echo on the passive
tab (no refresh), mid-turn join AND mid-turn refresh both restore the
user row and the Stop button.

## Test & verification

- `server/test/chat.test.ts`: the busy-gate case became the queue case
  (ack `queued:true`, chip event, `chat:queue.cancel` drop); a new
  lifecycle test covers park → `QUEUE_FULL` → rejoin replay → idle flush
  (forwarded prompt + `flushed:true`) → turn-cancel drop with a no-flush
  counter assertion.
- `apps/web` `fold.test.ts`: queue slice set/clear, flush clear adds no
  row (the `user_message` echo paints it), echo starts the turn for a
  non-sending viewer, cancel-clear adds no row.
- Rig E2E (agent-browser, live claude-code session): selects enabled
  mid-turn; 排队发送+停止生成 coexist; chip + toast on queue; `QUEUE_FULL`
  on a second; the sleep-45 turn's end auto-flushed 排队消息A (fold made
  the user row, the turn ran and answered); a cancelled entry produced NO
  flush after the turn ended. (Take-back was exercised only partially in
  the UI — the flush raced the click — but it is the cancel op plus local
  draft prefill.)

## Revision 2026-11-13 — the steering lane + honest stop/state (post-#10)

Two user-reported defects reshaped the interjection and stop paths.

### Stop never reached the adapter (fixed)

The daemon sent `session/cancel` as a JSON-RPC **request with empty
params**. ACP defines it as a **notification carrying `{sessionId}`**, and
the official adapter registers the handler notification-only — the SDK
answers the request form with `-32601` and the daemon's `.catch(()=>{})`
swallowed it. Every Stop was a silent no-op (probe-verified against
claude-agent-acp 0.79 and 0.93: request form → `-32601 "Method not
found"`; only closing the channel — a process-group kill — stopped the
agent). The test fixture used to answer the request form, which is why
tests stayed green; it now mirrors the adapter (notification honored,
request answered `-32601`). `AgentConnection.cancel()` owns the honest
wire form per dialect (pi keeps its `abort` command).

### Running-but-idle surfaces (fixed)

`LiveSession.busy` was driven by `session_status` events alone; two shapes
diverged it from the truth and nothing healed it:

- **Orphan output** — an adapter that settles its prompt RPC early and
  keeps streaming (claude's trailing reaction turns) leaves the daemon
  idle while chunks pour in. The daemon now runs an **orphan-activity
  guard**: turn-activity updates while `busy === false` (⇒ no prompt RPC
  outstanding, since `runPrompt` holds `busy` for its whole life) flip the
  session active, and a quiesce watch (`HN_ORPHAN_QUIESCE_MS`, 10s
  default) ends the window — nothing else would (there is no RPC whose
  finally could). Suppressed 30s after a CANCELLED settle (that trailing
  output is what the user asked to cut) and during the post-cancel
  force-settle window.
- **A lost status emit at a ctl-blip seam** — on every socket reconnect
  the daemon re-asserts each channel's CURRENT status; the server's
  `onStream` is idempotent, so the emit is a no-op when nothing was lost
  and the repair when it was.

The cancel force-settle learned the same distinction (`promptInFlight`):
a force-settle inside a guard window (no RPC outstanding) now emits the
idle itself — previously the window would have wedged busy forever.

### Steering — mid-turn interjections land in the RUNNING turn

User expectation: an interjection takes effect at the agent's next tool
boundary, not after the whole turn. Claude Code supports exactly that
natively (`_session/steering`; the CLI injects at the next cycle boundary
and — CLI ≥2.1.286 — moves a foreground tool to the background to join
the running cycle; the adapter defers turn settlement until the steered
work completes). The #10 queue stays the FALLBACK lane; steering is the
primary one:

- `LiveSession.steer` (true for `claude-code`): a busy send still parks
  (chip, depth-1, `QUEUE_FULL` — unchanged) and THEN forwards
  `chat:message.steer {sessionId, prompt}` to the daemon. A daemon too
  old to know the event ignores it — the parked entry flushes at idle, so
  the flag never strands a message.
- Daemon `chat:message.steer`: with a busy session and a steering-capable
  connection it calls `_session/steering` WITH
  `_meta.steering.idleBehavior:'promptRequired'` — without that flag the
  adapter would start a DETACHED, unsupervised turn on a settle race
  (`startedNewTurn`); with it, the adapter answers `promptRequired` and
  the daemon runs an ordinary supervised prompt instead. `injected` ⇒ the
  message is in the turn. Every delivery path emits the `hnx/steer.ok`
  marker FIRST (out-of-band — never the history ring); the server's
  `onStream` intercepts it, clears the slot (`queue_state(null,
  flushed:true)`), and echoes the row (`user_message`). Paths that do NOT
  emit the marker leave the slot parked — the idle flush runs it as the
  next turn, exactly the pre-steering behavior; a steer can be refused
  explicitly but never lost silently.
- Web `fold.ts`: a mid-turn `user_message` echo is an INTERJECTION —
  prior running rows keep their honest state (a tool still executing is
  not swept to "completed") and the turn clock is not reset; only a user
  row + a fresh running step open.

### Related hardening

- The adapter store's version-vs-pin check is #117's (landed on main
  after this branch forked; re-verified here that all three production
  dist patches anchor on the real 0.93.0 — the cancel floors the stop
  fix depends on are live once the store follows its pins).
- Verified end-to-end on the local rig (agent-browser): Stop settles in
  <0.5s via the adapter (not the 6s backstop); orphan trailing output
  flips the rail/button to running and quiesces back; a 4s daemon blip
  mid-turn keeps the channel + running state, Stop still works after;
  a mid-turn interjection streams `steered: …` inside the SAME turn with
  one turn tail, and the settle-race fallback runs it as a clean new
  turn.
