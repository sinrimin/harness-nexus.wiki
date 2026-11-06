# Design: reconnect recovery across the realtime axes (#66)

> Issue #66. Shipped 2026-10-19. The /app (browser↔server) axis gets the
> disconnect resilience the /ctl (daemon↔server) axis has had since W11 E,
> plus the honest-refusal gate for control verbs that would be silently
> dropped into a dead daemon socket.

## 1. What was wrong (all verified in code before designing)

Three realtime surfaces, three different disconnect behaviors:

- **/ctl (daemon↔server)** — the reference implementation. W11 E shipped the
  full pattern: an 8s server-side reap grace (`ReconnectGuard` +
  `HN_TEARDOWN_GRACE_MS`), a reconcile handshake on every (re)connect (server
  announces live rows → daemon drops unlisted, acks held → server closes
  ghosts), daemon-side permission/elicitation watchdogs (75s) so an agent
  waiter can never dangle, and socket.io-client sendBuffer so the
  daemon→server direction survives blips (buffered, ordered, flushed on
  reconnect). #66 changes nothing here.
- **/app (browser↔server)** — nothing. `onViewerGone` fired on the LAST
  socket drop with no debounce: a weak-network blip or phone lock screen
  (the SPA stays mounted; socket.io reconnects into a NEW connection)
  reaped idle channels instantly and deferred busy ones. Worse, room
  memberships (`chan:<id>`) are per-connection: after the silent reconnect
  the tab bar was right (the snapshot pushes on every /app connect) but the
  open pane's event flow was dead — the socket object survives (listeners
  stay attached), it just is in no room anymore. A frozen pane, no error.
- **The drop direction (server→daemon)** — room emits into a disconnected
  daemon socket are silently dropped. `chat:message.send` lost the prompt
  while the `user_message` echo still painted the row (looked sent, never
  ran); a user's `chat:permission.respond` was lost (the daemon watchdog
  eventually cancelled, with a confusing late settle); `chat:turn.cancel` /
  `chat:config.set` vanished. `job:dispatch` was never affected (presence
  gate + queue semantics).
- **Assistant mid-turn** — assistant rows batch-persist at turn END (the
  runner rebuilds from the DB per turn), and no ring existed: a viewer
  reconnecting mid-turn got history up to the last COMPLETE turn plus live
  deltas resuming mid-message. The fold tolerates the partial join
  (`openStep` on a delta with no open step) — the message rendered with a
  missing head.

Also fixed on the way (found by this work, security-shaped): the
`assistant:session.sync` → `resync(sid, socketId)` path had NO owner check —
any authenticated user could join another user's live assistant channel room
and receive its transcript. `resync` is now owner-checked
(`resync(userId, sessionId, socketId)`).

## 2. The five pieces

### 2.1 /app viewer grace (`CHAT_VIEWER_GRACE_MS`, default 300000, 0 = legacy)

`ChatService.onViewerGone` no longer reaps synchronously. On the user's last
/app socket drop it arms a per-user timer; the timer's tick re-checks
`userSockets` (belt-and-braces against a connect-race) and only then runs the
old reap (close idle, defer busy). Any /app connect for the user cancels the
timer first (`onViewerBack`, called at the top of the /app connection
handler, before the snapshot push). `stop()` clears the timers; the
ready-time no-viewer close rides the same grace (a blipped viewer whose
channel was still spawning gets the window too).

This is deliberately the user-axis twin of `ReconnectGuard` (machine axis):
presence-based, orthogonal to `CHAT_IDLE_TTL_MS` (activity-based). Grace
channels still cost their machine budget slot — that is the accepted trade
(the alternative, freeing the slot, would let a reconnecting user's own
channel be evicted by their next open).

### 2.2 Web resubscribe (`createResubscribeGate`, `apps/web/src/lib/resubscribe.ts`)

A reconnect-only gate wired into `appSocket()`'s `connect` handler: it fires
registered actions on connect-after-disconnect, never on the first connect
(pages mount after it and run their own open flows). The session pages
register per open view (unregister on unmount/switch):

- machine rail (`AgentSession.tsx`): re-emit `chat:session.open` rejoin for
  the open channel. The server reattaches (join + ready re-push +
  `chat:session.resync`), the daemon replays its per-channel history ring
  (`HISTORY_MAX = 2000` events), and the fold rebuilds — the missed events
  replay. A channel that died anyway (grace expiry) bounces
  `SESSION_NOT_FOUND` and the pane surfaces the honest error instead of
  freezing.
- assistant rail (`AssistantSession.tsx`): re-emit `assistant:session.sync`
  → `resync` re-joins the socket and re-pushes ready + history + the ring
  (below) + config + active.

> **Amendment (#119): a channel that died anyway now recovers, not errors.**
> The honest-error arm above was the wrong default for a pane the user is
> still holding: a grace-expiry reap (or a server restart — channels are
> memory-only) while the tab was away leaves the ROW (assistant) / the
> native session (agent) intact, and both panes can transparently reopen.
> The assistant recovery escalates a sync `SESSION_NOT_FOUND` ack (which it
> used to discard, leaving a live-looking pane whose next send toasted the
> raw code) to `assistant:session.open {sessionId}`; the agent recovery
> carries the resume arm (`nativeSessionId` + the rail row's `cwd`, falling
> back to the honest error when either is unknown) so the rejoin→resume
> fallback reopens the SAME native session. Verified by restarting the
> server under an open pane on both axes: assistant — auto reopen, next
> send accepted; agent — same native session id, next turn echoed; no
> raw-code toasts.

Listeners never need re-attaching (the socket.io-client Socket object
survives reconnects); only room membership and missed pushes are recovered.

### 2.3 `reattach` clears `closeWhenIdle`

Pre-#66, a channel deferred at viewer-gone kept its deferred flag even when
a viewer rejoined — the turn's end closed the channel out from under the
returned viewer. `reattach` now revokes the defer (the premise "nobody is
watching" is gone). With the grace in place this matters only for real
long absences (past the grace), which is exactly when it should.

### 2.4 Assistant per-channel event ring

`LiveChannel.ring` (`ChatStreamEvent[]`, cap 2000) mirrors the daemon's
per-channel history ring. `emit()` feeds it — EXCEPT `user_message` echoes:
the turn's user row is persisted at turn START, so history already carries
it and a replayed echo would duplicate the row (verified: exactly one user
row after a mid-turn reconnect). `resync`/rejoin replay ready → history
(complete turns) → ring (the in-flight turn) → config → active; the ring is
cleared in `startTurn`'s finally (after `done` — rows persisted; BEFORE
`flushQueue` so a next-turn flush starts an empty ring).

Mid-turn approval cards survive reconnects for free: the
`permission_request` event sits in the ring, its watchdog is still armed,
and the replayed card is answerable.

### 2.5 Control-verb presence gate + parked-prompt reflush

`onMessageSend` / `onTurnCancel` / `onConfigSet` / `onPermissionRespond` /
`onElicitationRespond` now bounce `MACHINE_OFFLINE` when
`!isOnline(machineId)` — the emit would be dropped anyway; refusing is the
honest signal (the composer keeps its draft; a refused permission respond
leaves the card open for the timeout to settle). The queue-flush path
(busy→idle with a parked prompt) re-parks instead of flushing while offline,
and `onMachineOnline(machineId)` — called on the /ctl online transition next
to `jobs.dispatchPending` — re-flushes parked prompts. The web maps the new
code to the existing `chat.errMachineOffline` copy.

## 3. Verification

- **Unit/integration** (`packages/server/test/reconnect.test.ts`, 4): grace
  arm/expire/reap (idle), reconnect-cancels-reap + rejoin continues the
  channel, busy-defer + reattach-revokes-defer, the presence-gate matrix
  (all four verbs bounce, then work after the daemon returns) — all with
  real sockets, blip daemons (`reconnection: false` + `engine.close()`, the
  `forceNew: true` lesson below), and a service-level flush-guard test.
  `assistant-reconnect.test.ts` (2): mid-turn resync replays history-then-
  ring without user-row duplication and clears at settle; resync is
  owner-only. Web: `lib/resubscribe.test.ts` (2) — first-connect no-fire,
  reconnect fires, unregister works. Totals: server 371, web 109.
- **Bench E2E** (agent-browser over the §5c.3 rig: real server + stub ACP
  agent + fake streaming OpenAI gateway; the machine agent is a FIXTURE —
  no real agent sessions):
  - 30s server freeze mid-chat → socket reconnects (fresh engine.io sid
    verified) → post-blip send's reply RENDERS (without the resubscribe the
    reply never reaches the pane — the ack-only socket is in no room);
  - SIGSTOP daemon (transport-shaped offline; channel survives the /ctl
    grace) → send bounces with the 机器当前离线 toast and the draft is
    restored verbatim; daemon resumed → the restored draft sends and echoes;
  - assistant turn against the slow gateway (24 tokens × 250ms): server
    frozen mid-turn for 30s → on reconnect the message renders COMPLETE
    (tok00…tok23) — the ring replayed the pre-freeze deltas the DB did not
    have — and the user row appears exactly once.
- `scripts/ui-snap.mjs` 52/52 (no visual surface moved; the only UI change
  is a toast mapping).
- **Test-rig lessons worth keeping**: (a) socket.io-client caches Managers
  per URL — without `forceNew: true`, a suite's /app and /ctl fake sockets
  share ONE engine and killing a blipped viewer takes the daemon socket
  down with it; (b) an ack packet and the daemon-side emit ride different
  sockets (no ordering) — close-trackers in tests must be session-scoped or
  a previous test's late close pollutes absence assertions; (c) tsx `watch`
  respawns its child — kill the watcher (and check `ss -ltnp` for who
  actually owns the port), or the "restarted" server never started and the
  old env silently applies.

## 4. Out of scope (recorded, not built)

- P2 assistant dispatch tooling (sync/async dispatch over live channels,
  `sessions:read` transcript filters) — the design discussion on #66's
  issue; the grace + gate work here is its substrate.
- URL/localStorage restore of the selected session after a full page
  refresh (explicitly excluded per discussion — refresh ≠ blip).
- Any change to the /ctl axis resilience (it is the template, not the
  patient). The known /ctl-axis warts stay: double job execution on blips
  (idempotent plans by design), immediate presence flip (honest presence),
  and the `chat:channels.closeAll`-family verbs not being presence-gated
  (server-local state only — nothing to drop).

## #57 — the assistant axis joins the viewer grace

The #66 viewer grace originally covered only machine-chat channels; the
assistant axis (`AssistantRealtimeService`) cleared `live` ONLY on an
explicit `assistant:session.close` or server `stop()` — an abruptly closed
tab (crash, kill, automation) leaked the live flag forever: the row stayed
busy in the rail and undeletable (`409 ASSISTANT_SESSION_LIVE`) until a
restart.

The fix mirrors the chat axis exactly, on the SAME knob
(`CHAT_VIEWER_GRACE_MS`, default 5min):

- `/app` disconnect → `assistant.onViewerGone(userId)`; user-scoped
  liveness (any sibling socket keeps the channel), grace-delayed reap,
  reconnect within the window cancels (`onViewerBack`, wired beside the
  chat axis's).
- At reap: an idle channel closes (reason `connection-lost`, rail unpaints);
  a channel MID-TURN flips `closeWhenIdle` — the generation finishes and
  persists, and the startTurn settle hook closes the channel (guarded
  against a channel the user already closed explicitly mid-turn).
- `stop()` clears armed reaps.

Rig: reproduced live on the stack (settled turn + abrupt socket kill →
permanent 409), then post-fix: 409 INSIDE the grace (a blip must not kill),
`200 {ok:true}` after the window. Unit tests cover grace 0/positive,
sibling-socket keep, cancel-on-reconnect, and the mid-turn settle close.
