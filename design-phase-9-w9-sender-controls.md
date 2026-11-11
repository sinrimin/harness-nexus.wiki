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
CTX ▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮ 8% 5.2K/64K   TOK 10.4K | IN 9K | OUT 700 | HIT 80% | REQ 2   FILES 0 +0 −0
```

*(Alpha.11 reference revision — the 4-cell face above was replaced: seven
fixed cells in three groups, hairline rules INSIDE the middle cluster only,
and a fixed face — see the honesty bullet.)*

- **Fixed slots**: each cell owns a min-width slot in the fixed reference
  order CTX · TOK · IN · OUT · HIT · REQ · FILES — a real HUD's gauges
  don't shuffle when one goes dark. Three groups across one glass face: CTX
  on the left, the token/cache cluster (TOK · IN · OUT · HIT · REQ)
  behind hairline rules in the middle, FILES on the right. Content starts at
  the corner radius.
- **Material**: an always-dark instrument glass in Signal (light AND dark); a
  skin repaints it whole — BAY maps the tokens to its inverted LCD window. The
  hook is `data-surface="hud"`; palette/geometry live on the `--hud-*` tokens.
  No `--signal` ever enters the HUD (the accent budget stays with the live
  channel).
- **Type**: VT323 on BOTH labels and figures (11/14px — the face runs small
  on the em), rendered with antialiasing off (the full pixel-render recipe;
  only the WebKit font-smoothing hook actually reaches text rasterisation,
  other engines keep their AA). Labels are English in both locales
  (`CTX / TOK / IN / OUT / HIT / REQ / FILES`) — an engraved instrument
  face, the same exception as nav-group labels.
- **Cells**: CTX = 16-segment bar + percentage (green under the warn line,
  amber then red as pressure climbs), the used/window fraction only when the
  strip's container is ≥768px; activating it opens the shared
  context-details popover. TOK = total tokens through the session
  (input + output + cache read/written); its tooltip's in/out are those same
  TOTALS. IN = input + cache read (the prompt side as the provider billed
  it), tooltip carries the two parts; OUT = output + cache write, ditto —
  cache write is absent on many models and reads into OUT only when
  reported. Tooltip PARTS print 0 for the unreported (a readable sentence —
  the cells keep the honest `--`); the zh tooltips say 输入/输出 for the
  input/output words. HIT = `cacheRead / (input + cacheRead + cacheWrite)`, only when
  input and cache-read are known. REQ = requests (user turns). FILES = distinct edited paths + added/removed lines
  from the loaded transcript's edit-class tool calls (sub-agent folds
  included, deduped by path); counts print whole K above 10k and M at the
  near-million boundary so pathological diffs still fit one line — exact
  figures stay in the title.
- **Honesty** *(alpha.11 fixed-face revision — supersedes the hide-when-unknown
  stance)*: the face is fixed — labels and gauges always render, on both pages,
  in every state; an UNKNOWN value reads `--` (never a fake number), and
  FILES' zero state is a real number (`0 +0 −0` — nothing edited is data, not
  absence). The strip never unmounts. CTX comes from occupancy;
  TOK/IN/OUT/HIT/REQ come from the `session_usage` snapshot (see
  `design-phase-8-c5.md`); FILES is a client walk over the loaded transcript,
  memoized on a new `toolRevision` in the fold.
- **Scope**: the token/cache cells (TOK/IN/OUT/HIT/REQ) describe the open channel within the
  daemon run behind a machine session (the server-side accumulator for the
  assistant); the ready re-push restores them after a refresh. FILES
  describes what the loaded transcript can see. Both scopes are spelled out
  in the cells' titles.
- **The toolbar ring moves out of the agent page**: one context reading per
  composer, not two. (The assistant session originally kept #123's ring;
  #128 — the next section — moved it to the HUD on that page too.) Long
  history, per-file detail popovers, COST/TURNS cells and persistence across
  daemon restarts are out of scope.
- **Faces on EXPLICIT container widths** (`@min-[640px]` / `@min-[768px]`)
  — never Tailwind's NAMED container steps, which are not viewport-scale
  (`@sm` is 384px) and left dead zones where mid-width devices (430px-class
  phones in responsive-design mode, 640–716px columns) showed the wide face
  and scrolled. Reproduced across a 320–1280 sweep before the fix; clean
  390–1280 after (the strip scrolls only below ~380px).
- **Phone face**: a 6-segment CTX bar, 12px figures (the 14px em read
  oversized at 390px; the wide face keeps the token), tighter cell padding —
  the seven fixed cells fit a 390px composer at 366/366 with the section's
  8px corner clearance intact on both ends. IN/OUT are short labels, so no
  abbreviations exist at any width. The earlier iterations (26px floating
  strip, Silkscreen labels, reflowing cells, R/W abbreviations, arrows on
  TOK) were replaced in review.

## #128 — the assistant session HUD (2026-11-11)

The platform assistant page adopts the same strip under the Sender's top
edge: the identical component (`SessionHud`), the identical fixed face and
reference cell order. Everything assistant-specific lives in what feeds the
cells.

- **TOK/IN/OUT/HIT/REQ come from the SERVER, not a daemon.** The
  assistant runs in-process over pi-ai, whose `AssistantMessage.usage` is a
  required object (input/output/cacheRead/cacheWrite); the turn runner
  forwards the cache fields on its per-response `usage` events (the shared
  schema already allowed them — additive). A `SessionUsageAccumulator`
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
  direction: IN/OUT/HIT read `--` (fixed face) rather than rendering a
  possibly-fake value. input/output are genuine reports in every pi-ai
  dialect, so 0 counts as reported there.
- **CTX derives from the response's own token counts.** No adapter reports
  the assistant's window, so each turn-loop `usage` event carries
  `contextUsed` = input + cache read/written + output (pi-ai normalizes
  `input` to EXCLUDE the cached parts on every dialect — openai-completions
  subtracts `cached_tokens`, anthropic never included them — so the sum never
  double-counts) and `contextSize` = the model registry's `contextWindow` for
  the current binding. The denominator re-resolves wherever the binding moves
  (open, config rebind, model pick); a registry entry without a window keeps
  the fields absent — CTX reads `--` (fixed face).
- **Occupancy and cache counts persist with the transcript.** The first #128
  build kept them channel-lifetime, so a reopened session showed CTX `--`
  (and IN/OUT/HIT `--`) until the next turn. The assistant rows now carry
  the cache counts and the derived `contextUsed`/`contextSize`
  (`AssistantMessageRow.usage`, additive), the accumulator seeds from them,
  and the ready push gained an optional `contextUsage` field (open and
  resync). A reopen therefore restores the WHOLE strip; legacy rows without
  those fields keep them honestly unknown.
- **Wire.** The derived snapshot rides the #124 `session_usage` event shape
  verbatim (`sessionUsageSnapshotSchema` — already a member of
  `chatStreamEventSchema`, which the assistant event family shares; zero
  shared-schema change). It is emitted after each countable response
  (JSON-compared, never re-sent unchanged), never enters the reconnect ring
  or history (derived state — a resync rebuilds the transcript, not the
  telemetry), and `assistant:session.ready` carries `sessionUsage` +
  `contextUsage` on open/resync — additive for old clients.
- **FILES applies here too.** With the reference face the fourth slot is
  FILES on both pages; the assistant's edit-class walk reads its zero state
  (`0 +0 −0`) because its tools are not file edits. The earlier TOOLS tenant
  (a per-page fourth-slot variant counted from the transcript's tool rows)
  was removed when the seven-cell reference face landed — REQ now carries
  the session's activity reading.
- **The composer ring stays gone** (`showContextMeter={false}`): one reading
  per composer.
- **Rig pass (2026-11-11, stub openai-chat gateway)**: a turn whose provider
  reported `prompt_tokens=5000, cached_tokens=4000, cache_write_tokens=500`
  renders
  `CTX 8% 5.2K/64K · TOK 10.4K · IN 9K · OUT 700 · HIT 80% · REQ 2 ·
  FILES 0 +0 −0` after two turns (IN tooltip `500 input + 4K cache read`,
  OUT tooltip `200 output + 500 cache write`, TOK tooltip's in/out the
  cache-inclusive totals), and the same readings after a page reload +
  rejoin (CTX restored from `contextUsage`, the rest from the seeded rows).
  The phone face renders the same cells at 366/366px — fixed cells in
  order, no horizontal scroll; a 320–1280 viewport sweep shows no overflow
  above 390px. Verified in Signal light/dark, 1280 and 390, and the zh
  locale (labels stay English, tooltips localize).
- Tests: `packages/server/test/assistant-usage.test.ts` (accumulator
  semantics incl. reported-vs-missing and the cache-0 rule, row seeding with
  cache + occupancy, per-response emits + ring exclusion, resync snapshot,
  reopen restore, refine exclusion, schema additivity) and the web HUD suites
  (fixed face, reference order, `--` states, FILES zero state, the 6-segment
  phone face, tooltip localization, IN/OUT composites and part tooltips).
