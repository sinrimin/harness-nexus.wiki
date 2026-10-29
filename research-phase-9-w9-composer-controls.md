# Research: Phase 9 W9 — Sender controls (attachments / permission mode / model picker / thinking level)

> Status: **research complete 2026-09-11**, implementation NOT started. Feeds the
> W8 design doc's "Deferred" table (`design-phase-9-w8-sender.md`) — the
> four composer controls that each need a wire arm first. This doc is the
> empirical ground truth + the proposed wire plan; the design doc for the
> implementation wave should be written against it.

Sources verified (all local / pinned):

| Source                                               | Version                    | Where                                                                                            |
| ---------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------ |
| `@agentclientprotocol/claude-agent-acp` (CC wrapper) | **0.76.0**                 | rig machine npx cache (our shipped default)                                                      |
| `@zed-industries/codex-acp`                          | **0.16.0**                 | npm tarball + GitHub `main` source                                                               |
| dsh ACP adapter                                      | **0.1.2-rc.1**             | `~/acp-ref/dsh/packages/acp/acp/src/` (official monorepo checkout = rig version)                 |
| `@agentclientprotocol/sdk` schema                    | wrapper 0.76's bundled SDK | npx cache `dist/schema/types.gen.d.ts`                                                           |
| portal reference (UI logic)                          | snapshot 2026-09-10        | `~/acp-ref/portal/src/components/{ChatInput,SessionConfigBar}.tsx` + `hooks/useAcpConnection.ts` |

(2026-10-29: this document was originally written in Chinese; translated to
English in place, content unchanged.)

## TL;DR

- **Mode / model / thinking level need no protocol invention** — ACP already
  has the whole "session modes & configuration" surface: `session/new|load|resume`
  responses carry `modes` + `configOptions`; switching goes through
  `session/set_mode` / `session/set_config_option`; changes are pushed as
  `current_mode_update` / `config_option_update`. **All three adapters in use
  (claude wrapper 0.76, codex-acp 0.16, dsh 0.1.2-rc.1) implement it** (dsh
  has no set_mode — no permission-mode concept). What we lack is only wiring
  that chain onto our own realtime channel.
- **Attachments split in two classes**: images are ACP first-class
  (`{type:'image', data, mimeType}` base64 inline blocks, accepted by all
  three adapters); file references go through `resource_link` (**our
  `promptBlockSchema` already has that variant and the daemon forwards blocks
  verbatim — a pure UI gap**). Audio / embedded blob resources are ignored by
  all three adapters; not doing those.
- Suggested implementation order: **A. session-config selectors
  (mode/model/effort) → B. image attachments → C. file references
  (@ mention + workspace picker)** — each independently shippable.

---

## 1. The ACP standard surface: session modes & configuration

SDK `types.gen.d.ts` (protocol docs agentclientprotocol.com/protocol/session-modes):

```ts
// Establish responses (session/new | load | resume all carry these; both optional)
modes?: { currentModeId: string; availableModes: { id, name, description?, _meta? }[] }
configOptions?: SessionConfigOption[]

SessionConfigOption = {
  id: string                      // 'mode' | 'model' | 'effort' | 'reasoning_effort' | …
  name: string                    // display name
  description?: string
  category?: 'mode' | 'model' | 'model_config' | 'thought_level' | (string)
  type: 'select' | 'boolean'
  currentValue?: string           // the select's current value (OPAQUE)
  options?: { value, name, description?, group?, _meta? }[]   // group = grouping (dsh groups by provider)
  _meta?: …
}

// Switching (ordinary JSON-RPC requests, client → agent)
'session/set_mode'          { sessionId, modeId }
'session/set_config_option' { sessionId, configId, value }    // select: string; boolean: boolean

// Pushes (one kind of session/update)
{ sessionUpdate: 'current_mode_update', currentModeId }
{ sessionUpdate: 'config_option_update', configOptions: SessionConfigOption[] }
```

Key points:

- **An option's `value` is an OPAQUE string.** dsh's model value is
  `JSON.stringify([provider, model])` — the client only compares for equality
  when rendering, and must **never parse or compose it itself**.
- Permission cards **cannot** switch modes: `PermissionOptionKind` is only
  `allow_once|allow_always|reject_once|reject_always`, and the response only
  returns `optionId` (the wrapper's internal `updatedPermissions` is Claude
  SDK internals, never on the ACP wire). The four kinds in our
  `acpPermissionOptionSchema` are correct — no change needed.
- `initialize`'s response `agentCapabilities.promptCapabilities.{image,audio,embeddedContext}`
  is **what the client uses to decide whether the attachment button is available**.

## 2. Adapter support matrix

| Capability               | claude wrapper 0.76.0                                                                                                                               | codex-acp 0.16.0                                                                                          | dsh-acp 0.1.2-rc.1                                                                                                  |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `modes` + `set_mode`     | ✅ `default`(Manual)/`acceptEdits`/`plan`/`auto` (+`bypassPermissions` only when non-root or `IS_SANDBOX`; `dontAsk` resolvable but not listed)     | ✅ `read-only`/`auto`/`full-access` (approval+sandbox presets; untrusted projects get read-only shown so trust can be upgraded) | ❌ **none** (permission modes are not on ACP)                                                                       |
| mode also a configOption | ✅ id=`mode`                                                                                                                                        | ✅ id=`mode` (named "Approval Preset")                                                                    | ❌                                                                                                                  |
| model selection          | ✅ id=`model`, from SDK model infos (incl. context-hint normalization)                                                                              | ✅ id=`model`, from models_manager presets (`show_in_picker` filter)                                      | ✅ id=`model`, **grouped by provider** (`group` field), value=JSON `[provider,model]`                               |
| thinking level           | ✅ id=`effort`, category `thought_level`, options = current model's `supportedEffortLevels` + a `default` row; **persisted to settings** (per-model `modelSettings`) | ✅ id=`reasoning_effort`, only when the preset supports >1 level                                          | ✅ id=`reasoning_effort`, **dynamic per current model** (`llm.resolveModelInfo().reasoning.efforts`), `''` = provider default |
| push after switch        | ✅ `config_option_update` / `current_mode_update`                                                                                                   | ✅                                                                                                        | ✅ (plus spontaneous pushes on topology changes)                                                                    |
| model-switch coupling    | rebuilds effort options; `auto` mode falls back to `acceptEdits` with a notice when the model doesn't support it                                     | —                                                                                                         | **pinned per turn**: `selection` snapshotted when the prompt arrives; a switch only affects the next turn           |
| image prompts            | ✅ base64 + **http(s) URL** both                                                                                                                    | ✅ base64 (converted to data URL)                                                                         | ✅ base64 only, png/jpeg/webp/gif, **strict canonical-base64 validation** and the current route must support images (else invalid_params) |
| `promptCapabilities`     | `{image:true, embeddedContext:true}` static                                                                                                         | `{image:true, embeddedContext:true}` static                                                               | `{image: dynamic}` (probed per provider+model) + `audio:false`                                                      |
| resource_link (file ref) | → `[@name](uri)` text link (the agent reads it itself via the Read tool)                                                                            | → `[@name](uri)` text                                                                                     | → `[resource_link name=… uri=…]` text marker (**weakest**: nothing reads it automatically)                         |
| resource(text) embedding | ✅ injected as `<context ref=…>`                                                                                                                    | ✅ same                                                                                                   | ❌ not accepted                                                                                                     |
| audio / resource(blob)   | ignored                                                                                                                                             | ignored                                                                                                   | rejected/ignored                                                                                                    |

Mode semantics memo (for UI copy):

- claude: `default` = "Manual" (always asks), `acceptEdits` (auto-accept file
  edits), `plan` (plan first), `auto` (Claude decides permissions itself),
  `bypassPermissions` (allow everything; not offered under root by default —
  **render from the data, we add no blocking of our own**).
- codex: `read-only` / `auto` (workspace sandbox) / `full-access`
  (`:danger-no-sandbox`).
- Dangerous directions (auto/full-access/bypass) should confirm-first (the W8
  design already concluded this: weakening the gate approximates a destructive
  action).

## 3. The portal reference's implementation pattern (has config, no attachments — matches the earlier assessment)

`SessionConfigBar.tsx` + `useAcpConnection.ts`:

- Data read from the session/new/load/resume/fork **responses**: `modes` +
  `configOptions`; the three selects are located by `category` (`model` /
  `thought_level` / `mode`), with a fallback that builds the mode control from
  `modes.availableModes` when the mode item is missing.
- Switching = send `session/set_config_option` / `session/set_mode` with an
  **optimistic local-state update**; the agent's response/push then confirms
  or corrects (`config_option_update` fully replaces options;
  `current_mode_update` only changes currentModeId).
- One effort quirk: **detected at session establishment and switched to max
  once** (Anthropic doesn't persist max; the response always says "default").
  ⚠️ **Do not copy** — that is the product's preference, not a universal
  behavior; we simply show the true value.
- @ file references use a `FileMentionPopover` (fixed-position floating layer
  + cursor trigger) and send resource_link; **there is no image/upload
  attachment UI** (hence the reference project has no attachment logic).

## 4. Our side: current state and gaps

Already in place (more than expected):

- `promptBlockSchema` (shared/realtime.ts) already has `text` + `resource_link`
  variants; the daemon's `runPrompt` forwards blocks **verbatim** to
  `session/prompt` — file references are end-to-end working today, only the
  UI is missing.
- socket.io `maxHttpBufferSize` is already 8MB (`SOCKET_MAX_HTTP_BUFFER`) —
  base64 images fit (a single ≤4MB original ≈ 5.4MB base64).
- Permission-card optionIds pass through verbatim + the four kinds — matches
  the current protocol, nothing to change.

Gaps (by layer):

| Layer  | Current state                                                                                                                         | Needed                                                                                                                                                                                                                                            |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| shared | `promptBlockSchema` has no `image` variant; `chatStreamEventSchema` has no config events; ready schema has no capabilities                                            | +image block (with size caps); +`session_config` event (full modes+configOptions snapshot, last-wins); +`chat:config.set` request (one shape for mode/option, or two); ready +`promptCapabilities`                                                                                  |
| daemon | session/new/load/resume responses only read `sessionId`; `mapAcpUpdate` drops `current_mode_update`/`config_option_update` into `raw`; initialize doesn't capture promptCapabilities | capture modes/configOptions → carry them on the ready event + emit one `session_config` stream event (enters the history ring, so resync replays it for free); map the two updates to `session_config` (merged, full push); `chat:config.set` → `conn.request('session/set_mode'/'session/set_config_option')`; capture `agentCapabilities.promptCapabilities` at initialize |
| server | no corresponding /app handler; `onStream`'s validation allowlist needs the new event kind                                             | `/app` `chat:config.set` (validate + forward to /ctl, same owner gating as the other chat handlers); allow the new event kind                                                                                       |
| web    | the fold's user row is **plain text** (`{row:'user', text}`, resource_link folded to `[name]`); the composer has no attachment/selector controls | switch the fold user row to a blocks model (text + image thumbnail chips + file chips); composer `+` menu (image upload / file reference) + mode/model/effort selects (data-driven, switchable only when idle)                                      |

## 5. The plan (suggested W9 slicing)

### A. session-config selectors (mode / model / effort)

Wire (add in one pass):

1. shared: `sessionModeStateSchema` / `sessionConfigOptionSchema` (mirroring
   the ACP shapes, with size caps: ≤32 options, strings ≤256, etc.);
   `chatStreamEventSchema` gains `{kind:'session_config', modes?, configOptions?}`;
   browser→server `chat:config.set {sessionId, modeId?} | {sessionId, configId, value}`;
   `chatSessionReadyEventSchema` gains `promptCapabilities` (used by B later).
2. daemon: the establish responses read modes/configOptions (new/load/resume
   arms) → ready + a `session_config` event (**pushed into the history ring**,
   so resync/refresh restores the selectors' state for free);
   `current_mode_update`/`config_option_update` → merged into a full
   `session_config`; a `chat:config.set` handler → forwards the ACP request
   (errors go through the ack).
3. server: the `/app` handler validates and forwards (owner-only, same gating
   shape as message.send); `onStream` allows the new kind.
4. web: fold state + `config` (last-wins); three small selects on the
   composer toolbar's left (or chip+popover):
   - **Data-driven rendering**: `category==='mode'` (or the modes fallback) →
     the permission chip; `category==='model'` → model;
     `category==='thought_level'` → thinking level. Absent → not rendered
     (dsh has no mode chip; effort appears dynamically per model).
   - Option names/descriptions used as the agent gives them (English verbatim —
     fits the i18n rule's wire-values-stay-English exception: mode/model ids
     are protocol values; an id→localized-label map is a possible enhancement).
   - value used as an OPAQUE key; dsh's grouping via `<Select group>` or a
     group label.
   - **Disabled while turnActive** (dsh pins the selection per turn; also
     avoids busy races), optimistic updates + `session_config` pushes
     correcting (same as the portal).
   - Dangerous modes (id ∈ {bypassPermissions, full-access, auto})
     confirm-first.
   - Relationship to W3 RuntimeConfig: **orthogonal and composable** — W3 is
     the machine-level default (landed in settings/config.toml/settings.yaml);
     an in-session switch only affects this channel's subsequent turns; a new
     session still starts from the machine default. A resumed session's
     currentValue reflects its pinned model (W7's stale-model annotation
     logic is unaffected).

Effort estimate: shared+daemon+server ~1 day (with tests), web ~1 day.

### B. image attachments

1. shared: `promptBlockSchema` + `{type:'image', data: base64(≤6MB),
   mimeType: enum(png/jpeg/webp/gif)}`; a total-payload cap check on
   `chatMessageSendRequestSchema` (≤6MB/turn, ≤4 images).
2. daemon: runPrompt already forwards verbatim — only the schema needs to
   allow it; when dsh rejects, the invalid_params message passes through to
   the ack.
3. web:
   - composer `+` menu → image upload (file input accepting the four mimes)
     + **paste** + drag-drop (paste is the main path for screenshot flows).
   - **Client-side compression/edge-limiting first** (canvas, long edge
     ≤1568px, re-encode at quality 0.85) — keep the wire at hundreds of KB
     instead of relying on the 8MB buffer; the server keeps a hard cap as
     backstop.
   - draft state gains attachment chips (thumbnail + remove); the fold user
     row switches to the blocks model to render thumbnails (click-to-enlarge
     via the existing lightbox pattern or a new Dialog).
   - Availability gate: the `+` image item is enabled only when ready's
     `promptCapabilities.image === true` (dsh is dynamic and may be false —
     the UI disables honestly and says so).
4. History replay: user blocks are already in the history ring — replaying
   images as base64 would eat memory (ring ≤2000 items); dsh's transcript
   history contains no user images (dsh persists its own attachment
   vocabulary), and claude's load replays `user_message_chunk` with text
   blocks only — **acceptable**: show a placeholder chip where the image was
   in history; reproducing the original image on replay is not a goal.

### C. file references (@ mention)

- The wire already works (resource_link reaches the agent verbatim). Pure UI:
  `@` triggers a popover, the data source reusing W6's `workspace:list`
  (already in the daemon, lazy one level per cwd — same as the dir picker);
  selecting inserts `{type:'resource_link', name: basename, uri: file://<abs>}`.
- Rendering: a resource_link in user rows/the stream shows as an `[@name]`
  mono chip (upgrading the fold's current `[${b.name}]` text folding to a
  chip).
- Expectation management: claude/codex hand the link to the agent to read
  itself (best outcome); dsh only gets a text marker — document that.

### Not doing / later

- Audio attachments, resource(blob) uploads (all three adapters ignore them).
- Embedded text-resource uploads (only claude/codex accept, dsh rejects —
  revisit on demand; C's @ references already suffice).
- codex `dontAsk`, the claude wrapper's `providers/list|set|disable`
  (client-managed LLM routing — could someday replace W3's settings writes;
  a separate topic).
- The portal's effort-auto-max trick (a product preference, not universal).

## 6. Risks and open questions

- **The OPAQUEness of dsh's model value**: resist any urge to "display
  provider/model in separate columns" — display via the option's
  `group`/`name`; the value is only ever a key.
- **Ring memory**: config events are full snapshots (model lists of ~tens of
  items) pushed whole on every change — low frequency (user switches / model
  topology changes), acceptable; add debounce if dsh turns out to push often.
- **Permission modes vs C6**: a mode is an in-session gate-weakening switch;
  the machine-level "lowest allowed mode" policy belongs to the C6 permission
  work (see the bridge's policy-engine shape).
- **The image size cap** interacts with `SOCKET_MAX_HTTP_BUFFER` (8MB):
  document where "≤6MB total per turn" comes from (base64 inflates 1.35x +
  headroom).
- The claude wrapper's model display normalization (the `[1m]` context-hint
  suffix etc.) — we only display `name`, never touch value; sidestepped
  naturally.
