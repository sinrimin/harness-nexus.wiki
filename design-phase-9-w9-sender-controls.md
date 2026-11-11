# Design: Phase 9 W9 — Sender controls (session config + attachments)

> Status: **SHIPPED 2026-09-11** (see §Post-ship notes). Ground truth:
> `research-phase-9-w9-composer-controls.md` (adapter matrix verified
> against claude wrapper 0.76.0 / codex-acp 0.16.0 / dsh-acp 0.1.2-rc.1).
> Predecessor: `design-phase-9-w8-sender.md` §"Deferred" — this wave
> builds the four wire arms that table enumerated.

## Problem

The W8 composer card is presentational only: no permission-mode chip, no
model / reasoning-effort selectors, no attachments. All four controls exist as
STANDARD ACP surface (session modes & configuration; prompt content blocks)
that every shipped adapter already implements — our wire drops them on the
floor (establishment responses only read `sessionId`; `current_mode_update` /
`config_option_update` fall to `raw` and render nothing; `promptBlockSchema`
has no `image` variant; the UI has no attach affordance).

## Scope

1. **A — session-config selectors** (mode / model / reasoning effort) on the
   composer toolbar, data-driven from the adapter's advertised options.
2. **B — image attachments** (`+` menu, paste, drag-drop; client-side
   downscale; thumbnails in the stream).
3. **C — file references** (`+` menu / trailing `@` → workspace file picker →
   `resource_link` prompt blocks, rendered as chips).

Out of scope: audio attachments, embedded-resource upload, `@` caret-aware
mention popover (only the trailing-`@` trigger ships), machine-level
permission-mode policy (C6), the claude wrapper's `providers/*` client-managed
LLM routing, effort auto-max (portal-specific behavior — NOT copied).

## A. Session-config wire

### Shared schemas (`packages/shared/src/realtime.ts`)

```
SessionConfigState rides THREE surfaces — all additive:

1. stream event (daemon → server → browser, and inside history items):
   { kind: 'session_config',
     modes?:   { currentModeId?: string, availableModes?: [{id,name,description?}] },
     configOptions?: [{ id, name, description?, category?, currentValue?,
                        options?: [{ value, name, description?, group? }] }] }
   PATCH semantics: `availableModes` / `configOptions` replace when present,
   `currentModeId` alone patches the current mode. The daemon always emits a
   FULL merged snapshot; `mapAcpUpdate` (the load-replay capture path, which
   has no session state to merge into) emits the adapter's patch verbatim.

2. browser → server → daemon request:
   chat:config.set = { sessionId, kind: 'mode', modeId }
                        | { sessionId, kind: 'option', configId, value }
   (`value` may be '' — dsh's provider-default reasoning value.)

3. chat:session.ready += promptCapabilities?: { image, audio?, embeddedContext? }
   (from the initialize result's agentCapabilities — the B gating signal).
```

Option `value`s are OPAQUE keys (dsh model values are `JSON.stringify([
provider, model])`) — the UI compares by equality, never parses. Only
`type:'select'` options are surfaced; the daemon filters other kinds
(boolean options from future adapters) at mapping time.

Caps: ≤32 modes, ≤256 option values, ≤64 options, strings ≤2k.

### Daemon (`packages/cli/src/daemon/chat.ts`)

- `DaemonSession.config: { modes?: …; options: SessionConfigOption[] }`.
- Establishment: read `modes` / `configOptions` off the `session/new` /
  `session/load` / `session/resume` RESPONSE (load: AFTER the capture window,
  so the replayed patches settle before the authoritative snapshot) → store →
  `emitConfig` (full snapshot; enters the history ring → resync restores the
  selectors for free).
- `wireSession`: intercept `current_mode_update` / `config_option_update`
  before the ordinary mapping → merge into `session.config` → `emitConfig`.
- `mapAcpUpdate` (exported; the capture path): map the same two updates to
  PATCH events verbatim (`config_option_update` carries a full option list;
  `current_mode_update` only `currentModeId`).
- `chat:config.set` handler: forward `session/set_mode` /
  `session/set_config_option` with the ACP session id; on success apply the
  requested value into `session.config` and `emitConfig` (daemon-side
  optimistic update — codex does not reliably push after set; adapter pushes
  then confirm/correct); on RPC error ack the message. NOT busy-gated: dsh
  pins the selection per turn (a mid-turn set applies to the next turn) and
  the UI disables selectors while a turn runs anyway.
- `AcpAgentConnection.start` also derives `promptCaps: { image: boolean }`
  from `agentCapabilities.promptCapabilities` → rides the ready push.

### Server (`packages/server/src`)

- `ChatService.onConfigSet(ownerId, sessionId, …)` — owner check + phase
  ready (no busy gate) → forward over /ctl. `/app` handler validates the
  shared schema (same envelope-identity binding as the other chat handlers).
- `chat:session.ready` relay passes `promptCapabilities` through; the new
  stream event kind needs no special handling in `onStream`.

### Web

- `fold.ts`: `FoldState.config` (patch-merged in `applyEvent`); user rows
  switch from `{text}` to `{blocks: UserBlock[]}` (B/C need it — see below).
- Composer toolbar-left, data-driven (render NOTHING when the category is
  absent — dsh has no mode selector; effort appears per model):
  - mode ← configOptions `category:'mode'` (fallback `modes.availableModes`),
  - model ← `category:'model'` (grouped options via `group`),
  - effort ← `category:'thought_level'`.
    Selects disabled while `turnActive` or not ready. Mode values are wire
    enums (English, per the i18n exception); labels come from the adapter.
  - Effort ground truth (claude-code, wrapper 0.79, CC 2.1.28x — binary-
    verified, user-rig cross-checked): the option exists only when the
    current model's catalog entry carries `supportedEffortLevels`, and CC
    decides that with a RUNTIME latch: any request carrying the new
    `output_config.effort` parameter — including the side-query probe sent
    during set-model, BEFORE the first message — that the gateway 400s
    makes CC `markEffortUnsupported(resolvedModel)` (in-memory per CC SDK
    process, keyed by the BARE model name, so switching between `[1m]` and
    bare entries does not escape it), silently retry without effort, and
    drop the levels from the catalog; wrapper and web then honestly show no
    selector. In short: when some platforms answer `output_config.effort`
    incorrectly (a rejection instead of accepting/ignoring it), CC stops
    showing the thinking-level selector for that model. A probe that only
    opens a session still latches (the side query fires during set-model).
    A gateway whose 400s DON'T match CC's effort_unsupported error shape
    (e.g. a plain subscription-expired error) never latches — the same
    binary can show full effort levels through one endpoint and none
    through another. An old session still displaying the selector is the
    pre-latch snapshot replayed (and is NOT actually live there). Real fix
    is model/gateway-side (a model that supports thinking-level switching,
    or the platform tolerating `output_config.effort`);
    `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT=1` re-shows the selector but cannot
    make a rejecting gateway honor it (and the latch outranks the env in
    the catalog check anyway).
- Dangerous modes (id ∈ {bypassPermissions, full-access, auto}) confirm via
  `window.confirm` first — same pattern as MachineDetail's actions.
- Switch errors surface as toasts; state settles only through
  `session_config` events (single source of truth — no browser-side optimism).

### W3 interplay

Machine-level `RuntimeConfig` stays the DEFAULT (settings writers); a
session-level switch overrides for that channel's subsequent turns only. A
NEW session starts from the machine default again; a resumed session's
`currentValue` reflects its pinned model (W7 stale-model annotation logic
unchanged — it reads the transcript, not live config).

## B. Image attachments

- `promptBlockSchema` += `{ type:'image', data: base64 ≤6MB, mimeType:
png|jpeg|webp|gif }`; send-path schemas refine ≤4 images and ≤6MB total
  per turn (the socket buffer is 8MB — headroom for the envelope).
- Client-side downscale BEFORE send (canvas, long edge ≤1568px, JPEG 0.85 —
  animated GIFs pass through untouched if ≤2MB, else rejected). The wire
  therefore usually carries hundreds of KB, the caps are the backstop.
- Sources: `+` menu → file input (four accept types, multiple), clipboard
  paste on the textarea, drag-drop onto the composer card.
- Gating: the attach control enables only when `promptCapabilities.image`
  (from ready) is true — dsh advertises it dynamically per model route.
- Fold user row renders image blocks as thumbnails (click → lightbox
  Dialog); the daemon's `hnx/prompt-error` raw event already surfaces dsh's
  image-admission rejections as a system note.
- History: user items keep blocks verbatim (live echo → ring → resync
  replays thumbnails). Adapter-replayed history (load/transcript) is
  text-only by construction — placeholder-free, images simply never appear
  there.

## C. File references

- The `resource_link` prompt block already flows verbatim end-to-end
  (schema + daemon passthrough) — this is UI only, plus a file listing:
- `workspace:list` grows a `files` array (`{name, path}`, hidden skipped,
  capped, sorted) next to `directories`; the REST route returns it; old
  daemons simply omit it. DirPicker ignores it.
- Picker: `+` menu → "reference file" opens a lazy file tree dialog (same
  listing call as DirPicker; dirs expand, files select) — ALSO triggered by
  typing a trailing `@` in the textarea (on pick, the trailing `@` is
  stripped from the draft). Picking inserts a `fileRef` chip
  (`{type:'resource_link', name: basename, uri:'file://'+abs}`).
- User rows render `resource_link` blocks as a mono `@name` chip. Honest
  expectation-setting: claude/codex turn the link into agent-readable text;
  dsh treats it as a plain marker (the agent must be asked to read it).

## Plan (implementation order)

1. shared: schemas + types + tests (session-config surfaces, image block,
   workspace files) → build.
2. cli: agent-connection caps; daemon capture/merge/emit/set; workspace
   files; fixture arms (`FIXTURE_SESSION_CONFIG=1`, `FIXTURE_IMAGE_CAPS=1`,
   `session/set_mode` / `session/set_config_option` arms); tests.
3. server: `onConfigSet` + `/app` handler + ready passthrough + workspace
   route files arm; tests.
4. sdk-ts: mirror `files` on the workspace listing type.
5. web: fold (config + user blocks) → stream rows (image/link chips) →
   composer (+ menu, three selects, attachments row) → page wiring
   (send blocks, config.set, ready caps) → FilePicker; strings en/zh.
6. Gates: `pnpm -r build` + `typecheck` + `test`, `task verify` (Node 20),
   web build; rig E2E against the real claude adapter.
7. Docs: this file → SHIPPED; AGENTS.md section; roadmap/README.

## Testing matrix

- shared: schema accept/reject (patch event, config.set union incl. empty
  value, image caps, file listing).
- cli: ready carries caps; establishment snapshot event; push patches;
  `chat:config.set` → ACP request → optimistic snapshot; workspace files
  listing; fixture image-block echo.
- server: config.set owner gating + forward; session_config relay; ready
  passthrough.
- web: build gate + rig E2E (selectors render from real wrapper data, mode
  switch round-trip, image paste → thumbnail → echo, file ref chip).

## Post-ship notes (2026-09-11)

- **Landed as designed** — all three wires (A config selectors, B image
  attach, C file references), daemon `0.12.0-p9w9` (workspace `files` arm +
  session-config capture/merge + `chat:config.set`), schema arms per §A/B/C.
- **Rig E2E against the REAL claude wrapper 0.76.0** (agent-browser through
  the live web image): the three selectors render from the adapter's own
  data (`Manual` / `deepseek-v4-flash` custom model row / `Default`), mode
  Manual→**Auto** round-trips (confirm accepted, snapshot re-emitted), model
  →**Sonnet 5**, effort →**High**; a canvas-synthesized PNG rides the drop
  handler → compression → chip → user-row thumbnail → the model ANSWERS
  ABOUT THE IMAGE CONTENT ("青绿色背景上白色粗体 W9 attach test") — vision
  verified end-to-end; a trailing `@` opens the picker, `NOTES.md` becomes a
  chip, and the agent's own **Read tool** returns the file's content. Resume
  re-renders the selectors from the load response; replayed history shows
  the image turn as the adapter's text-only `[image]` placeholder (by
  design). One honest upstream finding: resuming an image-bearing session
  under a TEXT-ONLY gateway model fails on the API side (400 "Model only
  support text input") — surfaced as a system note via `hnx/prompt-error`;
  switching the channel's model to a vision model heals it.
- **E2E incidental**: first rig pass "showed no selectors" because the
  machine's dsh agent was entered — dsh advertised no configOptions on that
  channel (data-driven hiding works as designed); the claude agent showed
  everything.
- **Rig hygiene**: `pnpm deploy` now produces the machine overlay (the old
  hand-copied dist lost `node_modules` — `pnpm --filter @harness-nexus/cli
deploy --prod` + strip the one absolute self-symlink
  `node_modules/.pnpm/node_modules/@harness-nexus/cli` before `docker cp`).
  Daemon restart reaps channels; post-run adapter scan: zero processes.

## Post-ship fix — `hnx/prompt-error` now carries adapter `data.message` (2026-09-14)

Rig finding (codex): when a turn fails at the TRANSPORT layer (gateway
unreachable, TLS verification failure), codex-acp answers `session/prompt`
with `-32603 "Internal error"` and hides the real reason in
`error.data.message` (`"stream disconnected before completion: error sending
request for url (…)"`). The daemon's JSON-RPC error mapping only read
`data.details` (dsh's dialect — see its `"no adapter registered…"` rejections),
so the system note was a bare, useless `Internal error`. The mapping
(`agent-connection.ts`) now joins BOTH dialect fields (`data.message`, then
`data.details`) onto the top-level message; the fixture gained a
`please error with detail` arm and `chat.test.ts` a regression test asserting
the full enriched string. Unrelated-but-same-session rig note: that failure
was the machine container missing `ca-certificates` (codex-acp is the only
NATIVE adapter — system openssl + system CA store; Node adapters bundle their
own CAs and stayed green, which is what made it look gateway-side).

## Post-ship note — the toolbar's dressing and density (2026-09-25)

The three config selects keep their data-driven behavior (render nothing when the category
is absent) and their place at the toolbar's left. Their dressing is the shell's now:

- trigger height `--control-h-sm` instead of a literal, so BAY's selects are 25px like the
  rest of its controls, and `variant="bare"` — no fill, no border, no window of their own
  in either theme (a skin's `[data-slot='select-trigger']` rule is unlayered, so the
  opt-out has to be a variant it can read);
- below `sm` width they are icon buttons (permission / model / effort) with the current
  value read in the picker (check-marked) and the fingertip supplied by a `::after` hit
  area — a 2.5rem box would put the toolbar back on two rows;
- from `sm` up: icon + value + chevron.

The toolbar itself is `items-end` (baseline with the send control) and wraps below `sm`.
See `design-skin-system.md` §The control scale and §Devices.

## #49 addendum (2026-10-14): the platform's DEFAULT permission mode

Problem: the claude ACP wrapper (0.79.0 ≡ 0.89.x logic) always resolves an
EXPLICIT mode at session/new (`creationOpts.permissionMode ??
settings.permissions.defaultMode ?? default`) and the `session/new` wire
params carry no mode field — CC 2.1.285's own headless auto default can
never reach an ACP session, so every platform chat started in Manual (ask).
Writing `permissions.defaultMode` into the user's `~/.claude/settings.json`
would work (the SettingsManager hot-reloads) but mutates the user's own
global CC config; the platform stays out of that file.

Design (machine-scoped, mirrors `chatPrewarm`):

- **Storage**: `machines.chat_default_mode` JSON `{'claude-code': string|null}`
  (migration 18; NULL column on pre-feature rows). The value is the
  adapter's OPAQUE mode id; explicit null clears it. PATCH replace-semantics.
- **Relay**: the server stamps `defaultMode` into `chat:session.start` at
  open (claude-code target only — the only adapter advertising permission
  modes), exactly like `modelOptions`/`prewarm`. Absent/null = omitted.
- **Daemon**: right after establishment and BEFORE the first config snapshot
  emits (no default→auto flicker), it issues one `session/set_mode` — only
  when the established session advertises the mode (honest absence = no-op;
  an adapter refusal keeps its own resolved mode). The optimistic merge
  updates BOTH surfaces (`modes.currentModeId` and the `mode` option's
  `currentValue`) because the wrapper's post-set push is what usually
  refreshes the option — a push-silent adapter would sit stale otherwise.
- **Web**: a "Default permission mode" select on the claude-code agent card
  (Adapter default / Manual / Accept edits / Plan / Auto; option names stay
  English — the adapter's own wire names, same as the W9 dropdown). The W9
  dropdown remains the mid-session switch; this only sets the INITIAL mode.
- Rig E2E (2026-10-14): PATCH auto → open → both config surfaces arrive with
  `auto`; cleared → omitted; raw-wrapper control probe resolves `default`
  (proving the delta is ours, not the wrapper's).

## #122 — one meter shape, one toolbar row

- **The context meter is the 20px ring at EVERY size.** The figures-plus-bar
  arm (`sm:` up) is gone; the figures live in the popover, where they were
  always complete. The trigger rides `--control-h-sm` with the ring centred,
  so its optical centre sits exactly on the dropdowns' — a content-height
  trigger under `items-end` used to sink ~8px below them.
- **The toolbar never wraps.** The composer is its own `@container`, and
  below ~672px of it the config selects and the permissions control collapse
  to their icon squares (the phone shape — the `max-sm` viewport utilities
  moved to `@max-2xl` container ones), the meter is the bare ring, and
  Send/Stop take `--touch`. Ground truth for the container (not viewport)
  rule, measured on the rig: at a 900px window the rail (288) and the plate
  (198) leave a 390px composer, so the OLD viewport-keyed row wrapped into
  two (Send alone on its own line) while 780px — no plate — stayed single;
  a browser-zoomed desktop lands exactly in that band.
- The pointer-coarse hit-area overlays in `index.css` are unchanged — they
  key on shape-agnostic selectors (`[data-slot='select-trigger']` etc.).

## #123 — the meter is a ring plus its number

- **A lone ring is not a reading.** At toolbar size the 20px ring (#122)
  read as a status lamp or a spinner: it named no value, and the trigger had
  no hover feedback. The inline form is now the **ring plus its percentage**
  (16px ring, 10px mono tabular figures), with the full figures still in the
  popover — the composer-footer pattern Cursor uses (`17% context`, opening
  a panel with `17% Full`, `33.3K / 200K Tokens` and a breakdown bar).
- **The noun is a container query, not a second device.** `17% context` /
  `上下文 17%` rides only when the composer's own container is ≥672px — the
  same threshold that gives the config selects their text values; below it
  the ring + bare `17%` keeps the toolbar single-row (measured at a 390px
  viewport: composer 364, meter 48, Send right edge 365, no overflow).
- **Tone drives both halves.** Neutral, warn above 80 %, danger above 95 %:
  the ring and the number carry the same `data-tone`; the number uses the
  text inks (`--state-warn-ink` / `--state-fail-ink`), not the lamp colours.
  The neutral ring has no colour class and inherits the trigger's
  `text-muted-foreground hover:text-foreground`, so the whole cluster
  brightens on hover/focus — the affordance the ring-only trigger lacked.
- **No new tokens, no new skin hook.** The ring keeps `meter-ring`,
  `meter-ring-fill` and `data-tone`; BAY's ring rules still paint it (steel,
  square cap). The percentage is a new `meter-pct` slot for skins that want
  it; the details popover and its wide bar are unchanged.
- **Out of scope**: per-category context breakdown (the adapter reports only
  used/size) and moving the meter into the model selector.

## #124 — the session HUD under the Sender's top edge

The #123 ring-plus-percentage still read as a widget in the toolbar, not as
instrumentation. The agent session page gained a telemetry band, iterated to
its final shape in review: an **18px strip UNDER the Sender's rounded top
edge** — the card keeps its full rounded rectangle, the band extends behind
it, and the card's opaque background cuts the band's bottom into the concave
corners of a slider-phone body. One `shadow-sm` and one focus ring sit on the
composer SHELL (whose border box is the union silhouette), so band and card
share one device's physics; the band carries no shadow or border of its own.

```
CTX ▮▮▯▯▯▯▯▯ 17% 34.1K/200K   TOK ↑34.1K ↓1.2K   CACHE 84%   FILES 3 +42 −7
```

- **Fixed slots**: each cell owns a min-width slot in the fixed order
  CTX · TOK · CACHE · FILES — a real HUD's gauges don't shuffle when one goes
  dark. *(Alpha.11 fixed-face revision: a dark gauge keeps its face — labels
  and graphics always render; an unknown VALUE reads `--`, and the fourth
  slot's empty state is a real zero — `FILES 0 +0 −0` / `TOOLS 0`. The strip
  never unmounts.)* No divider
  rules between cells (the strip is one glass face); content starts at the
  corner radius (the section keeps an 8px inline pad).
- **Material**: an always-dark instrument glass in Signal (light AND dark); a
  skin repaints it whole — BAY maps the tokens to its inverted LCD window. The
  hook is `data-surface="hud"`; palette/geometry live on the `--hud-*` tokens.
  No `--signal` ever enters the HUD (the accent budget stays with the live
  channel).
- **Type**: VT323 on BOTH labels and figures (11/14px — the face runs small
  on the em), rendered with antialiasing off (the full pixel-render recipe;
  only the WebKit font-smoothing hook actually reaches text rasterisation,
  other engines keep their AA). Labels are English in both locales
  (`CTX / TOK / CACHE / FILES`) — an engraved instrument face, the same
  exception as nav-group labels. VT323 ships no arrows, so TOK's direction is
  a 5×9 crisp-edges SVG drawn on the digits' own pixel grid.
- **Cells**: CTX = ten-segment bar + percentage, the used/window fraction only
  when the strip's container is ≥672px; activating it opens the shared
  context-details popover. TOK = session-cumulative input/output. CACHE =
  `cacheRead / (input + cacheRead + cacheWrite)`, only when input and
  cache-read are known. FILES = distinct edited paths + added/removed lines
  from the loaded transcript's edit-class tool calls (sub-agent folds
  included, deduped by path); counts print whole K above 10k and M at the
  near-million boundary so pathological diffs still fit one line — exact
  figures stay in the title.
- **Honesty** *(alpha.11 fixed-face revision — supersedes the hide-when-unknown
  stance)*: the face is fixed — labels and gauges always render, on both pages,
  in every state; an UNKNOWN value reads `--` (never a fake number), and the
  fourth slot's zero state is a real number (nothing ran is data, not absence).
  CTX
  comes from occupancy; TOK/CACHE come from the daemon's `session_usage`
  snapshot (see `design-phase-8-c5.md`); FILES is a client walk over the
  loaded transcript, memoized on a new `toolRevision` in the fold.
- **Scope**: TOK/CACHE describe the open channel within the daemon run; the
  ready re-push restores them after a refresh. FILES describes what the
  loaded transcript can see. Both scopes are spelled out in the cells' titles.
- **The toolbar ring moves out of the agent page**: one context reading per
  composer, not two. (The assistant session originally kept #123's ring;
  #128 — the next section — moved it to the HUD on that page too.) Long
  history, per-file detail popovers, COST/TURNS cells and persistence across
  daemon restarts are out of scope.
- Rig readings (2026-11-11): slots at x 8/269/459/610 on a 768px strip and
  x 8/113/197/262 at 390px, positions identical with CTX blank; no overflow
  at 390; rejoin after a refresh restores the token snapshot. The earlier
  iterations (26px floating strip above the card, Silkscreen labels, hairline
  dividers, reflowing cells) were replaced in review — the font dependency is
  gone and the ui-snap font-gate note with it.

## #128 — the assistant session HUD (2026-11-11)

The platform assistant page adopts the same #124 strip under the Sender's
top edge. It is the identical component (`SessionHud`) and the identical
fixed-slot honesty; everything assistant-specific lives in what feeds the
cells and in the fourth slot's tenant.

- **TOK/CACHE come from the SERVER, not a daemon.** The assistant runs
  in-process over pi-ai, whose `AssistantMessage.usage` is a required object
  (input/output/cacheRead/cacheWrite); the turn runner now forwards the cache
  fields on its per-response `usage` events (the shared schema already
  allowed them — additive). A `SessionUsageAccumulator`
  (`server/src/assistant/usage.ts`) lives on the live channel and folds every
  model response of the turn loop — tool round-trips included — with the
  daemon-side `UsageLedger`'s semantics: a field rides the snapshot only when
  it was reported (0 is a report, absence is unknown), `turns` counts user
  turns (bumped at the prompt's append, so it equals the persisted user rows).
- **Bypass calls are excluded by construction**: the accounting hook is the
  TURN's emit path, and the two off-conversation model calls — the background
  title refine (#109) and the delegated-approvals decision model (#95
  follow-up) — build their own calls outside it. A rig-style test proves it
  end-to-end for the refine (identical usage on both scripted replies: the
  totals must describe exactly one response).
- **A 0 CACHE field is treated as unknown.** pi-ai normalizes missing cache
  fields to 0 in several dialects (openai-completions maps
  `cached_tokens ?? 0`), so 0 cannot be told apart from absent. The
  accumulator marks cache fields reported only when > 0 — the conservative
  direction: the CACHE cell reads `--` (fixed face) rather than rendering a
  possibly-fake 0%. input/output are genuine reports in every pi-ai dialect,
  so 0 counts as reported there.
- **CTX derives from the response's own token counts** (alpha.11 amendment —
  the first #128 build left CTX permanently dark). No adapter reports the
  assistant's window, so each turn-loop `usage` event carries `contextUsed` =
  input + cache read/written + output (pi-ai normalizes `input` to EXCLUDE
  the cached parts on every dialect — openai-completions subtracts
  `cached_tokens`, anthropic never included them — so the sum never
  double-counts) and `contextSize` = the model registry's `contextWindow` for
  the current binding. The denominator re-resolves wherever the binding moves
  (open, config rebind, model pick); a registry entry without a window keeps
  the fields absent — CTX reads `--` (fixed face).
- **Seeding and lifetime.** A fresh live channel seeds the accumulator from
  the persisted transcript rows (user rows count turns; each assistant row's
  `usage` — inputTokens/outputTokens — one recorded response). Cache totals
  are channel-lifetime: rows do not persist cache fields, so a channel that
  closes and reopens restores TOK/TOOLS but leaves CACHE honestly blank until
  the next response reports one. This mirrors the chat axis (daemon-lifetime
  ledger) with one improvement the assistant's own DB buys it: input/output
  and turns survive everything. No storage schema changed for this.
- **Wire.** The derived snapshot rides the #124 `session_usage` event shape
  verbatim (`sessionUsageSnapshotSchema` — already a member of
  `chatStreamEventSchema`, which the assistant event family shares; zero
  shared-schema change). It is emitted after each countable response
  (JSON-compared, never re-sent unchanged), never enters the reconnect ring
  or history (derived state — a resync rebuilds the transcript, not the
  telemetry), and the handshake push `assistant:session.ready` gained an
  optional `sessionUsage` field re-pushed on open/resync — the same contract
  as `chat:session.ready` on the machine axis, additive for old clients.
- **CTX unchanged, ring removed.** The CTX cell reads the same occupancy
  slice that fed the composer's #123 ring (`usage.contextUsed/contextSize`).
  With the HUD mounted the assistant composer passes
  `showContextMeter={false}` — one reading per composer, the agent-page form.
  (Until an assistant source reports occupancy the cell stays honestly
  blank; today nothing on that axis emits `contextUsed/contextSize`.)
- **The fourth slot renders TOOLS.** The assistant edits no files; its work
  product is tool calls (notes, dispatch, decision records, API tools).
  `SessionHud` gained an optional `toolCalls` prop (`{ count, list }` from
  `hud-stats.sessionToolCallStats`, which walks the loaded transcript's tool
  rows incl. one level of sub-agent folds); when present the fourth FIXED
  slot renders TOOLS instead of FILES — a per-page tenant, never a live flip.
  The label is engraved English in both locales (the #124 exception); the
  tooltip is LOCALIZED copy (tool names are protocol identifiers, the
  sentence around them is UI text — the one deliberate departure from #124's
  all-English tooltips), listing the top 5 tools by count then a `+N more`
  line. The value uses the same bounded `shortCount`. The walk memoizes on
  the fold's `toolRevision` — never per streamed token. The TOK/CACHE tooltip
  titles dropped their "(daemon run)" qualifier (the assistant shares them
  and has no daemon); lifetime semantics live here, not on the strip.
- **Rig pass (2026-11-11, stub openai-chat gateway)**: a scripted two-response
  turn (tool call → text, usage with `cached_tokens`) renders
  `TOK ↑200 ↓40 · CACHE 84% · TOOLS 1` with CTX reading `--` (that rig's
  provider row carried no contextWindow; since then CTX derives from the
  response's token counts + the registry window — see the CTX amendment
  above). The hit rate checks
  out (1050/1250). A page refresh restores the snapshot from the ready push;
  an explicit close + reopen restores TOK/TOOLS from the seeded rows and
  leaves CACHE at `--` (the documented lifetime). The composer's
  toolbar ring is gone. Verified in Signal light/dark, BAY, 390px, and the
  zh locale (labels stay English, tooltip localizes; screenshots
  `/tmp/hnx-128-rig/shots/01…05`, 2026-11-11 session).
- Tests: `packages/server/test/assistant-usage.test.ts` (accumulator
  semantics incl. reported-vs-missing and the cache-0 rule, row seeding,
  per-response emits + ring exclusion, resync snapshot, refine exclusion,
  schema additivity) and the web HUD suites (TOOLS cell, slot order, tooltip
  localization, `sessionToolCallStats`).
