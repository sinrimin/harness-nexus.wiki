# Skin system — design

**Issue #23. Status: M1 (infrastructure) shipped; BAY (M2) and NIGHTWATCH (M3) follow.**
The exploration comps (three static-HTML theme directions + the full research) live
locally on the dev box under `docs/dev/theme-designs/` (git-ignored by policy); this is
the durable design.

## What this is

A multi-skin architecture for the web console: the shipped **Signal** system stays the
default and gains the ability to host additional skins (BAY, NIGHTWATCH, later LEDGER).
A skin is **a token override sheet + a scoped style package + a manifest** — it never
restructures the app shell, and it can never alter a status value, only its rendering.

Decisions (2026-09-23):

| # | Decision |
|---|---|
| 1 | Architecture = token contract + scoped skin packages + topology-renderer registry. **Layout skeleton never changes.** Fidelity is reached through three controlled extension points: (a) `data-*` annotations, (b) the topology registry, (c) manifest-declared widgets (the only new DOM allowed; current candidates: `watchbar`, `marginalia`). |
| 2 | Ship order: BAY (M2) → NIGHTWATCH (M3); LEDGER deferred (M4 or descope — its marginalia column is the one element that cannot be realized losslessly without a widget). |
| 3 | Topology style is locked to the skin (constellation / engraved plate / radar); not a standalone user option. |
| 4 | Skin preference = `localStorage['hnx.skin']` (same family as `hnx.lang`). No server-side user field. |
| 5 | Visual snapshot rig (`scripts/ui-snap.mjs`) ships as a local/manual tool; CI adoption deferred. |
| 6 | The hexagonal brand mark's **shape is frozen**; `--brand-bright/mid/deep` are per-skin overrides (proposed: bay steel-blue deepened, ledger monochrome ink, nightwatch bone + amber facet). Wordmark + auth-page banner material follow the skin. |

## The two axes

- **Mode axis** (light/dark) — unchanged: `next-themes`, class on `<html>`, storage key
  `theme`, `system` default.
- **Skin axis** (new) — `<html data-skin="signal|bay|…">`, set pre-paint by an inline
  script in `apps/web/index.html` (also fixes the pre-existing theme-flash window for
  the skin axis), persisted as `hnx.skin`, driven by `SkinProvider`
  (`src/components/skin-provider.tsx`) + `src/skins/registry.ts`.

A skin's manifest declares `modes: ['light']` etc. A **single-mode skin locks the theme
toggle** (`ThemeToggle` disables with an explanatory title) and switching onto it forces
the mode it ships.

## Manifest (the contract every skin declares)

```ts
interface SkinManifest {
  id: SkinId;                    // 'signal' | 'bay' | 'ledger' | 'nightwatch'
  nameKey: `app.skin${Capitalize<SkinId>}`; // i18n; product names untranslated
  modes: SkinMode[];             // locks the light/dark toggle when length 1
  statusStyle: 'dot' | 'led' | 'lamp' | 'word';
  topology: 'constellation' | 'plate' | 'radar';
  widgets?: ('watchbar' | 'marginalia')[];  // the only new DOM a skin may add
  load: () => Promise<unknown>;  // runtime-injects tokens.css / skin.css / fonts
}
```

`signal` is the zero-package baseline (load is a no-op); every other skin is pure
addition under `apps/web/src/skins/<id>/` (`manifest.ts`, `tokens.css`, `skin.css`,
`fonts.ts`). Skin CSS may use exactly two selector prefixes: `:root[data-skin='<id>']`
(tokens) and `[data-skin='<id>']` (signature surfaces). Nothing else — no bare classes,
no `!important` wars with utilities.

## Token contract

Frozen: every variable already in `apps/web/src/index.css` (surfaces, text, borders,
`--signal`, `--ok/--warn/--danger`, `--brand-*`, `--sidebar-*`, `--radius`, …).
Components reference **names only**; skins override **values only**. Additions:

| Token | Role |
|---|---|
| `--scrim` | overlay base color (alpha at use site: `bg-scrim/50` replaced the last hardcoded `bg-black/50` in shadcn primitives) |
| `--surface-inverted` / `-ink` / `-dim` | the "well": a surface darker than the page for terminal/code/diff readouts (consumed by skins; unused by Signal itself) |
| `--app-font-sans` / `--app-font-mono` / `--app-font-display` | runtime font hooks — the `@theme inline` layer maps `--font-sans/--font-mono/--font-display` onto them, so **skins swap font families by overriding a variable** (previously the theme inlined literal stacks and runtime swapping was impossible) |

## Status truth is data, never style

The scattered status dots were consolidated into `StateSignal`
(`src/components/state-signal.tsx`): one primitive, `data-state="<semantic state>"`
on the DOM, color classes mapped from state (`SIGNAL_DOT_CLASS` for HTML,
`SIGNAL_FILL_CLASS` for SVG — the mesh topology consumes the same map). Pulse is an
explicit per-site prop (a running job is steady in the jobs table, pulsing in the chat
tool row — both pre-existing behaviors preserved). Skins restyle through
`[data-skin] [data-state=…]`; a future skin may render the state as a **word**
(LEDGER) — the word strings already exist in i18n (`machines.online` etc.).

Replaced sites: chat tool-card (4), channel tabs, session-page gutter + working dot,
Machines presence, machine-detail job badges, Dashboard fleet rows, SkillHub badge,
mesh-topology legend/nodes. Deliberate exclusion: `todo-panel`'s `StatusGlyph` (a
check/ring/dash glyph trio, not a status dot — already fully token-driven).

## Shell annotations (no structural variants)

`app-shell.tsx` carries `data-region="sidebar|brand|nav|signed-in|header|main"`, and
every nav item carries `data-nav-group="nav|mesh|asset|access|admin"` (menu overhaul,
2026-09-24: `fleet` and `tokens` are gone — mesh = the machine network plus the chats
on it; assets = MCP/profiles/resources/skill-hub; access = credentials/providers/
tokens). Group headings render in the default chrome as `data-nav-heading` divs
interleaved between the flat anchor siblings (anchors MUST stay siblings — BAY's
spine plates collapse on `a[x] ~ a[x]`; the 'nav' group, Home, is headingless).
Skins restyle and re-lay these regions in place (BAY's numbered bay spine = a CSS grid split
of the existing sidebar + CSS-counter numbering of the groups; nothing in the DOM
restructures). The mesh visualization swaps through the topology registry (M3), sharing
one data contract.

## Snapshot rig

`scripts/ui-snap.mjs` boots the server (memory driver) + web dev server, seeds honest
data over the API, and captures **route × skin × mode × viewport** (desktop 1440×900,
mobile 390×844 via CDP device emulation — headless Chrome clamps raw windows at 500px,
so raw `--window-size=390` screenshots lie). Every mobile capture on a shelled route
also records a **drawer-open variant** (`<name>.drawer.png`) — the drawer mirrors the
sidebar (grouped nav + account block) and is a designed surface. `--update` refreshes
the baseline (`docs/dev/ui-baselines/`, machine-local by gitignore policy); without it
the rig compares with pixelmatch and fails on real drift. Run it before merging
skin-visible changes.

## Non-goals / future

- No layout-variant mechanism, no per-skin component code (beyond the widget slots).
- LEDGER (M4) needs `statusStyle: 'word'` support in `StateSignal` (render dot + word,
  skin chooses which shows) and the `marginalia` widget — both are contract slots
  already; the skin itself is a product decision deferred.
- Server-side per-user skin preference — explicitly not built (localStorage only).
