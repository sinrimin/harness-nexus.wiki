# Skin system — design

**Issue #23. Status (2026-09-25): Signal + BAY shipped. LEDGER and NIGHTWATCH are not
built — the skeleton was proven flexible instead (P7's drill, see "Skeleton flexibility").**
The exploration comps (three static-HTML theme directions + the full research) live
locally on the dev box under `docs/dev/theme-designs/` (git-ignored by policy); this is
the durable design. The phase record is local too (`docs/dev/ui-refactor/`); the code is
the authority and `apps/web/src/skins/registry.test.tsx` holds the promises below as
assertions.

## What this is

A multi-skin architecture for the web console: the shipped **Signal** system stays the
default and gains the ability to host additional skins (BAY shipped, LEDGER / NIGHTWATCH
later). A skin is **a token override sheet + a scoped style package + a manifest** — it
never restructures the app shell, and it can never alter a status value, only its
rendering.

Decisions (2026-09-23, amended after P7/P8):

| # | Decision |
|---|---|
| 1 | Architecture = token contract + scoped skin packages + topology-renderer registry. **Layout skeleton never changes.** Fidelity is reached through two controlled extension points: (a) `data-*` annotations and the base's empty `Region` slots, (b) the topology registry. ~~manifest-declared widgets~~ — the `widgets` field was **deleted** in P7: the regions the skins-of-record want (`marginalia`, `watchbar`, `baystrip`) are base slots that render nothing while empty, so a skin never needs a manifest field to own DOM. |
| 2 | Ship order: BAY shipped (P7). NIGHTWATCH / LEDGER deferred — but the skeleton they need was proven by a placeholder skin that ran a real browser walk (P7 §Skeleton flexibility), not by a document. |
| 3 | Topology style is locked to the skin (constellation / engraved plate / radar); not a standalone user option. All three keys are real renderers. |
| 4 | Skin preference = `localStorage['hnx.skin']` (same family as `hnx.lang`). No server-side user field. |
| 5 | Visual snapshot rig (`scripts/ui-snap.mjs`) ships as a local/manual tool; CI adoption deferred. |
| 6 | The hexagonal brand mark's **shape is frozen**; `--brand-bright/mid/deep` are per-skin overrides. Wordmark + auth-page banner material follow the skin. |

## The two axes

- **Mode axis** (light/dark) — `next-themes`, class on `<html>`, storage key `theme`,
  `system` default.
- **Skin axis** — `<html data-skin="signal|bay|…">`, set pre-paint by an inline script in
  `apps/web/index.html` (which also closes the pre-existing theme-flash window),
  persisted as `hnx.skin`, driven by `SkinProvider`
  (`src/components/skin-provider.tsx`) + `src/skins/registry.ts`.

A manifest declares `modes: ['light']` etc. A **single-mode skin locks the theme toggle**
(`ThemeToggle` disables with an explanatory title) and switching onto it forces the mode
it ships. The rig does not mirror this: it asks the document which mode it resolved to
and skips the shot when the skin locked the other one (§Snapshot rig).

## Manifest (the contract every skin declares)

```ts
interface SkinManifest {
  id: SkinId;                    // 'signal' | 'bay' | 'ledger' | 'nightwatch'
  nameKey: `app.skin${Capitalize<SkinId>}`; // i18n; product names untranslated
  modes: SkinMode[];             // locks the light/dark toggle when length 1
  statusStyle: 'dot' | 'led' | 'lamp' | 'word';
  topology: 'constellation' | 'plate' | 'radar';
  load: () => Promise<unknown>;  // runtime-injects tokens.css / skin.css / fonts
}
```

`signal` is the zero-package baseline (`load` is a no-op); every other skin is pure
addition under `apps/web/src/skins/<id>/` (`index.ts`, `tokens.css`, `skin.css`,
`fonts.ts`). Skin CSS may use exactly two selector prefixes: `:root[data-skin='<id>']`
(tokens) and `[data-skin='<id>']` (signature surfaces). Nothing else — no bare classes,
no `!important` wars with utilities.

Every manifest field must have a consumer; the registry test fails on a field nothing
reads, which is how `widgets` was caught.

## Token contract

Frozen: every variable in `apps/web/src/index.css` (surfaces, text, borders, `--signal`,
`--ok/--warn/--danger`, `--brand-*`, `--sidebar-*`, `--radius`, …). Components reference
**names only**; skins override **values only**. Additions since M1:

| Token | Role |
|---|---|
| `--scrim` | overlay base color (alpha at use site: `bg-scrim/50` replaced the last hardcoded `bg-black/50` in shadcn primitives) |
| `--surface-inverted` / `-ink` / `-dim` | the "well": a surface darker than the page for terminal/code/diff readouts |
| `--app-font-sans` / `--app-font-mono` / `--app-font-display` / `--app-font-label` | runtime font hooks — the `@theme inline` layer maps `--font-*` onto them, so a skin swaps families by overriding a variable |
| `--panel-pad(-wide)`, `--panel-head-h`, `--table-head-h`, `--row-h`, `--control-h(-sm/-lg)`, `--gap(-tight)`, `--touch`, `--tray` | density contract: panel chrome, table headers, rows and every control's height (P7 added the control/table/tray set so BAY's machined controls did not need per-component px) |

The control scale is only real if **every** control reads it: `ui/button` did from P7, while `ui/input` (`h-9`) and `ui/select` (`h-9`/`h-8`) kept literals until #23 — so BAY's inputs stood a tier taller than its buttons (36 vs 30px) and its densest toolbar (the chat Sender) was 7px too tall. They read `--control-h`/`-sm` now. Two related rules from the same round:

- **A pinned table column is an overlay, so a tap target inside a row must not be a bigger BOX.** `(pointer: coarse)` used to raise the row menu and a Well's copy affordance with `min-width/min-height: 2.5rem`; inside a Well that inflated the well (242×50) and its row (33 → 51px) and pushed the copy icon under the pinned column. The extra area is an overlay hit area (`::after`), the visuals stay at their designed size.
- **A phone Sender trades values for icons, not for labels.** Below `sm` the chat Sender's three config controls are icon buttons (permission / model / effort) and the picker is where the value is read, check included; from `sm` up they show the value and a chevron. Labelling each control was tried and rejected in review — it made an already-tight strip taller. The fingertip comes from the same overlay hit area as the table rules above.
- **A Well hugs its value.** In a flex container an inline-flex well stretches (a black bar across every card in BAY); `self-start` at the call site / a block parent restores the comps' behaviour. Table cells use the chip scale for protocol values — the comps' `wchip wide` carries whole session ids — while `well` belongs to kv rows and labelled fields.
- **When the base must opt OUT of a skin, the opt-out is a variant.** Skin rules are unlayered, so no Tailwind utility can out-vote one: the chat Sender's config selects carried `border-none bg-transparent shadow-none` and BAY still painted them as inverted LCD windows. `SelectTrigger variant="bare"` (`data-variant="bare"`) is the socket — the skin scopes its window rule with `:not([data-variant='bare'])`, and any future bare select gets the exemption by asking for it. Reported as "无论主题，都只显示文字或图标，不要底色和边框了".
- **A skin that moves something must know which property the base moves it with.** Tailwind v4 compiles `translate-x-*` into the standalone `translate:` property, which does NOT overwrite `transform:`. BAY's switch thumb was placed with `transform: translateX(22px)` while the base animated `translate: calc(100% - 2px)` — the ON knob landed at the SUM (34px) of a 38px track and poked out of the switch. The comp positions `.sw i` with `left`; the skin now does the same and resets `translate: none`. Same family as the unlayered-rule lesson: the bottom layer owns the mechanism, and a skin has to read it.
- **A shadow is only a plate if it is a different tone.** BAY's figure shadow started as the aluminium `--bezel` (#c3cad4) — but the figures sit inside inverted wells, whose ink is already light (#c8d4e0): 20 lightness units apart is not depth, it is the same word printed twice ("两个同色字重叠在一起看着有点眼花"). It is `--surface-inverted-dim` now — the dim ink *of that same window*.
- **A token fixes WHO decides a size, not WHETHER it fits.** Replacing a row's `h-8` with `--control-h-sm` made BAY's rows right and left Signal's flush against the cell rules: Signal's small control is 32px and its row is 30px. The constraint belongs in the token — `--row-ctl-h: min(var(--control-h-sm), calc(var(--row-h) - 4px))`, "the skin's small control, never taller than the row holding it" (Signal 26, BAY 25).
- Row-level controls read `--row-ctl-h` (see above).
- **A piloted bay never moves its address.** The live bay's lamp sits in the module's top corner (`absolute`), not in the number's row: a lamp beside the address pushed the address sideways on the one bay the eye is on (reported from a desktop). Same rule as the hit areas — the marker may not re-lay-out the thing it marks.
- **A topbar action shrinks to its icon on a phone** (`shell/page-action.tsx`): the bar is 48px and already holds the drawer button, the identity and three toggles. Icon + label from `sm` up, the icon alone below with the name in `aria-label`/`title`. It is one component because "uniform" has to be a property of the code: two pages had grown their own `hidden sm:inline` span and six had not.
- **The Sender's toolbar sits on its baseline, not on its centre.** `items-end`: the config words line up with the Send control they sit beside. Centring them against a taller button floated them a few pixels above the card's edge ("下拉菜单离下边距特别远"), and the row's height came from a 36px circle that was never in the comp — the control height is `--control-h`, the shape a rounded square (the skin's radius), and on a phone the fingertip stays `--touch`.
| `--radius-panel` / `--radius-well`, `--shadow-panel`, `--press-shift` / `--shadow-press` | material contract. `--press-shift`/`--shadow-press` are **read** by `[data-slot='button']:active`; Signal sets them to zero (no displacement), BAY to 2px (a key that goes down) |
| `--lamp-ok/warn/fail/off`, `--state-ok/warn/fail-ink` | status device colours: the lamp body (tones) and the *ink* the state word is printed in |
| `--marginalia-w` | the folio column's width (the slot is the base's; the width is the skin's) |
| `--label-size(-sm)`, `--data-size(-sm)`, `--readout-size*` | type scale for the three roles (`.role-label`, `.role-data`, `.role-readout`) |
| `--motion-seat` (180ms) / `--motion-breath` (2.4s) | the two sanctioned motions: a panel seating, a lamp breathing (both zeroed by the global reduced-motion block) |

## Status truth is data, never style

One device, two call shapes (P8 closed this — D-13):

- **`Lamp`** (`components/kit/lamp.tsx`) — the status *readout*: wrapper +
  `data-slot="lamp-body"` + an optional word/label. Its shape follows
  `manifest.statusStyle` (dot / LED / phosphor lamp / printed word).
- **`StateSignal`** (`components/state-signal.tsx`) — the inline *mark*: the same
  `data-slot="lamp-body"` element carrying the same `data-state`, with no wrapper and no
  word channel, so it fits a 2px gutter or a tool row.

Both carry `data-state="<semantic state>"`; `SIGNAL_TONE` maps the 18 states onto five
tones and both devices read it, so a new state cannot be added without choosing a tone,
and a skin writes **one** rule family (`[data-skin='x'] [data-slot='lamp-body'][data-state=…]`)
instead of one per device. Before P8 they were two element shapes: BAY carried every LED
rule twice, and a word-style skin could only neutralize one of them.

A skin that replaces colour with a printed word (`statusStyle: 'word'`) gets no lamp body
from `Lamp`, and hides the mark itself —
`[data-skin='ledger'] [data-slot='lamp-body'] { display: none }` — because only the skin
knows whether a word can be printed where the mark sits. The word strings live in i18n.

`SIGNAL_FILL_CLASS` remains the SVG equivalent (the mesh topology fills nodes from the
same map).

## Shell annotations (no structural variants)

`data-region` slots rendered by `app-shell.tsx` and friends: `chrome`, `spine`, `brand`,
`nav`, `plate`, `header`, `watchbar`, `main`, `marginalia`. Nav items carry
`data-nav-group="nav|mesh|asset|access|admin"` (menu overhaul 2026-09-24: `fleet` and
`tokens` are gone — mesh = the machine network plus the chats on it; assets =
MCP/profiles/resources/skill-hub; access = credentials/providers/tokens), and the spine
renders each group's `number` (`01`…`05`) + label from the nav manifest — **data, never
CSS `content:`**.

A bay's name is **English and uppercase in both locales** (`NAV MESH ASSET ACCESS
ADMIN`): it is an address engraved on a rack, not prose, and translating it is how one
section ends up with two names. The manifest carries `label` (the engraving, constant)
beside `labelKey` (the section as a LINK in the page trail, translated) — the same split
as the wire values that stay English in both locales. 01-skeleton.md §6 had drawn the
phone strip as `NAV MESH ASSET ACCES ADMIN` all along; the skeleton shipped with the
translated names instead, which is what a phone reported.

The spine is **30px wide with its name running down** (`--spine-w`, `writing-mode:
vertical-rl` on `.role-label-vertical`; the comp's 72px was mostly air once the name
turned sideways) — reported from a phone as "PC 模式不需要占那么大空间，竖着展示文字，
宽度压缩到 30px". Bays keep a `--bay-h` floor so the rack still reads as units.

`baystrip` (the mobile strip of five BAYS) became **`navstrip`** (2026-09-25): a bay-only
strip landed every tap on a section's FIRST page, so switching between interior pages was
a drawer trip ("切换非常麻烦") — and a caret menu next to the title was rejected in review
as a second copy of the drawer button. The strip keeps its dress (numbered, hairline
separated, the current item underlined in the accent, non-wrapping horizontal scroll,
its own scrollbar hidden) and carries **every destination** now, section address first:
`03 技能 │ 03 子代理`. It scrolls the current item into view, and on a coarse pointer each
item is 2.5rem tall. The drawer stays (full nav + account).

`marginalia` is a base slot **outside** the content frame: empty it is `display: none`
and costs nothing; a page fills it with `<PageSlot slot="margin">`. That is how LEDGER's
folio column arrives without touching the skeleton.

Skins restyle and re-lay these regions in place; nothing in the DOM restructures. The
mesh visualization swaps through the topology registry, sharing one data contract.

## Hand-rolled chrome is where a page stops looking designed

A page's bands and lists are devices (panel nameplates, tray strips, wells, lamps, the label/data roles) — and a band built out of raw `div`s with literal type sizes reads as foreign no matter which skin is on ("会话列表的样式感觉游离于设计之外，两个主题都是"). The chat session rail was exactly that: a group header that printed a directory's basename and kept the path in a `title`, and one-line rows where the comp has `.sgroup-h` (tray strip + label + the directory as a Well) and `.sess` (lamp + title + mono meta `when · short-id`, hairline rows). Rebuilt on the comp's devices, both skins read as the same product.

## The two hard rules

A skin may not:

1. **inject text with `content:`** — text is data the CSS cannot know (the bay numbers
   were injected that way and could never follow the manifest);
2. **tear a component open with negative margins** — the remedy is a base hook, not
   surgery.

Both are asserted by the registry test over every `skins/*/skin.css` (comments stripped),
so a new skin cannot break them by accident.

## Topology registry

`components/topology.tsx` maps the manifest's `topology` onto a renderer:
`constellation` (the SVG fan-in/out, the product's signature), `plate` (the same mesh as
a two-column list; also what `constellation` degrades to on narrow screens) and `radar`
(an instrument sweep, built in P7). All three are real; `radar` has no shipped consumer —
kept because the key is part of the frozen contract and a third skin gets it by editing
its manifest alone.

## Skeleton flexibility (how the deferred skins are still safe)

P7 proved the skeleton can host NIGHTWATCH / LEDGER **without structural change** by
running a placeholder skin in a real browser, one line of the promise at a time: region
slots (the folio column appeared and moved `main` without breaking it), `statusStyle:
'word'`, the via-token topology swap, no light-mode assumptions in structure, the accent
withdrawn to ink (with "current" still carried by position and weight), and density/fonts
entirely through tokens. Two real gaps surfaced that way — the missing folio mount and
the two status devices — and both were fixed rather than documented.

## Snapshot rig

`scripts/ui-snap.mjs` boots the server (memory driver) + web dev server, seeds honest
data over the API, and captures **route × skin × mode × viewport** (desktop 1440×900,
mobile 390×844 via CDP device emulation — headless Chrome clamps raw windows at 500px,
so raw `--window-size=390` screenshots lie). `--update` refreshes the baseline
(`docs/dev/ui-baselines/`, machine-local by gitignore policy) and prunes entries the
matrix no longer produces; without it the rig compares with pixelmatch and fails on real
drift. Run it before merging skin-visible changes.

Determinism is enforced where it can be: reduced motion + frozen clock, an injected mask
for timestamps/ids, `document.fonts` gated on the active skin's families, and a settle
gate that waits for network-quiet *and* two byte-identical frames (socket.io long-polls
forever, so `networkidle` never fires). Single-mode skins are not mirrored in the rig —
the capture reads the resolved mode off the document and skips the duplicate shot
(measured before P8: 22 of 88 baselines were byte-identical pairs).

## Non-goals / future

- No layout-variant mechanism, no per-skin component code.
- NIGHTWATCH / LEDGER themselves: product decisions, deferred. Their contract slots
  (`statusStyle: 'word' | 'lamp'`, `marginalia`, the topology keys) are in place and
  exercised by tests.
- Server-side per-user skin preference — explicitly not built (localStorage only).
- Font subsetting is per-package (`latin-*.css` from Fontsource); the CJK chain in
  `--font-sans` stays system fonts, and extended-Latin characters beyond the shipped
  subset fall back to the system stack.