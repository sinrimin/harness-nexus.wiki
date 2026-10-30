# Permission-card bridge — issue #101

Design stage (not built). The discovery gap of manual dispatches: the driven
agent's cards render only in the driven channel's tab; the coordinator SEES
every card in its tap but keeps only the id (`pendingPermission: boolean`),
and the user has to notice the tab, jump, answer, come back. Related:
`design-agent-dispatch.md` (§4 recorded this as a follow-up), #103
(per-dispatch stance — orthogonal, lands first), #102 (the ball — builds on
this issue's data plane).

## 1. What already works (verified in code)

- `chat:permission.respond` authenticates by OWNER, not by room
  (`chat.onPermissionRespond` checks `session.ownerId === ownerId`): the
  assistant page's socket can answer a driven channel's card TODAY — nothing
  renders the affordance there.
- `noteUserOp('permission.respond')` fires inside that socket handler, so an
  answer given anywhere reaches the model as a poll notice for free.
- First-answer-wins is the `permissionTimers` arbiter: tab, bridge, and the
  delegated gate can race safely (the second answer gets
  `PERMISSION_NOT_FOUND` and is harmless).
- The daemon reflects `permission_resolved` back as a `chat:event`, which
  feeds `emitTap` — the record's open-card set drains on every settle path,
  today already.

## 2. Design

1. **Payload retention.** `DispatchRecord.openPermissions` becomes a
   `Map<requestId, { toolCall, options, advisory? }>` — the tap keeps what
   `permission_request` carries, plus the `permission_advisory` lean when the
   delegated gate escalates (escalated cards are exactly the human-facing
   case; the advisory line belongs on the bridged card too).
2. **View + push.** `AssistantDispatchView` gains `pendingPermissions`;
   the `assistant:dispatches` snapshot push fires on card open and settle as
   well. Level-snapshot semantics, idempotent, no ordering hazard, no new
   socket verb.
3. **Eager drain.** The three server-side settles (human respond, watchdog
   timeout, delegated settle) emit `toChannel` directly without a tap today;
   they gain `emitTap` so the record and the bridged card clear immediately
   instead of waiting for the daemon reflection (which then double-drains,
   idempotently).
4. **Bootstrap/sync.** The dispatch snapshot is pushed only on the
   session-open ack path today; a remount mid-card needs it fetchable
   (extend `assistant:sessions.sync` or re-push on open) or a refresh loses
   the bridge.
5. **Web — the strip.** Above the assistant session's Composer (the
   TodoPanel/queue-chip zone: live-only state, not transcript): one row per
   dispatch with provenance (which driven agent asked) and a light
   view-session link for context; the card body is the full `PermissionCards`
   device; `onRespond` emits `chat:permission.respond` with the DRIVEN
   channelId. NOT inside the stream — the transcript is the assistant's
   persisted conversation; foreign live-only cards would pollute the
   fold/history model and reappear on replay.
6. **Model-side copy.** Tool descriptions and the turn brief move from
   "answerable in the web chat tab" to "answerable in the assistant page or
   the channel tab".

The 60s watchdog keeps parity with tab cards: settle = the card leaves both
surfaces, no countdown UI.

## 3. Out of scope

Elicitation cards (form input is rare on dispatched runs; same shape later if
wanted), the ball (#102), timeout changes.

## 4. Verification plan

- Server: payload retention; snapshot push on open/settle; eager tap drain;
  the bootstrap path; terminal records clear their pending cards (a channel
  death with a card open drops it).
- Web (agent-browser on the bench rig): the strip renders and answers in
  place; a simultaneous tab + bridge answer is race-safe.
