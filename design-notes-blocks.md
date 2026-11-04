# Design: notes content blocks — advanced editor mode (#111)

Deepens the notes pillar (#88, `design-notes.md`). A note in **advanced mode**
is an ordered list of typed content blocks; the current single-markdown-body
experience remains as **basic mode**, unchanged. Blocks are structured data —
that is what makes them honestly interactive and addressable by agents.
Tracking issue: #111.

> **v2 revision (2026-11-04, post-prototype review).** Changes from v1:
> todos switch from a boolean to a **status model** with dynamic states
> (§2.1); tables gain **typed columns** and render-time sort/filter (§2.2);
> multi-level todos are **reserved** in the schema (§2.1); planner promotion
> switches from **copy to reference with state write-back** (§6); the
> planner covers BOTH system notes (my-todos + my-schedule) with real views (§6.3);
> canonical degradations are pinned per type — todos project grouped by
> status (kanban-like), schedule projects as a **mermaid gantt** (§3); the
> flatten entry moves into the editor's overflow menu (§5).

## 1. The load-bearing decision: markdown as a projection

```
blocks: NoteBlock[]     ← source of truth in advanced mode
contentMd: string       ← derived canonical projection, materialized on save
```

Invariant: `blocks !== null ⇒ contentMd === project(blocks)`.

Everything downstream keeps consuming `contentMd` and needs no change:
feeds and square cards, substring search, the `<system_context>` injection,
the AI one-shot passes, the MCP `notes__*` tools, and — critically —
**annotation anchoring** (quote + context matching rides the projection).

The reverse path (markdown → blocks) exists only at narrow gates, all solved
by markers (§3). There is deliberately **no general lossless round-trip**:
block-layer metadata that cannot survive plain markdown (item refs, column
types) degrades honestly on a projection-path edit (§3.4).

`project()` lives in `packages/shared` — one implementation for server and
web.

## 2. Data model

```ts
NoteBlock =
  | { id; type: 'markdown'; data: { text } }
  | { id; type: 'todos';    data: TodosData }     // §2.1
  | { id; type: 'table';    data: TableData }     // §2.2
  // P2: 'compare' | 'schedule'

Note += { editorMode: 'basic' | 'blocks'; blocks: NoteBlock[] | null }
```

Block and item ids are client-generated short ids, stable across edits —
markers and planner references key on them. An id that no longer matches
anything is garbage-collected on re-parse, never an error.

### 2.1 todos — status model with dynamic states

```ts
TodosData = {
  title?: string;
  /** Ordered kanban columns. MUST contain 'todo' and 'done'; the Agent may
   * preset intermediate states at creation ('doing', 'review', …). */
  states: string[];            // default ['todo', 'done']
  items: {
    id: string;
    text: string;
    status: string;            // ∈ states
    /** Reserved for multi-level todos (P3 rendering). */
    parentId?: string;
    /** Real references to other notes' blocks (§2.3). */
    refs?: { noteId: string; blockId: string }[];
  }[];
}
```

- `checked: boolean` is **gone**: `status === 'done'` is the single truth.
  Two-state blocks behave exactly like the old checkboxes.
- States are per-block vocabulary, ordered — that order IS the kanban column
  order. `todo` and `done` are mandatory members (first/last by convention);
  everything between is free.
- Views (§6.3): **list** (status dropdown per row, inline refs) and
  **kanban** (drag between state columns writes status).

### 2.2 table — typed columns, view-level sort/filter

```ts
TableData = {
  title?: string;
  columns: { name: string; type?: 'text' | 'number' | 'date' }[];  // default text
  rows: string[][];
}
```

- Sorting and filtering are **render-time view state** — they never mutate
  block data; the canonical row order is what saves and projects.
- `number` right-aligns and sorts numerically; `date` sorts chronologically.
- Column types are JSON-layer metadata: the projection is plain GFM, so a
  projection-path edit degrades types to text (§3.4).
- Schema ships in P1; sort/filter UI lands with the advanced editor read
  views (P2).

### 2.3 item references (`@note#block`)

A todo item may reference other content: `refs: { noteId, blockId }[]`.
Rendering turns each ref into a link that opens the note and scrolls to the
block. `@person` mentions stay **plain text** in v1 (no user entities). Refs are
JSON-layer metadata: the projection degrades them into the plain text label
(§3.4). The authoring `@`-picker is P2; the schema and render path ship
earlier.

## 3. Markers and canonical projections

Every block projects behind an invisible marker, which is also the only
thing the reverse parse splits on:

```
<!-- hnx:block id=b1 type=todos -->
```

Unmarked content between markers degrades to markdown blocks — honest
degradation, never silent loss. Per-type canonical bodies:

### 3.1 todos → grouped task lists (kanban-like in markdown)

Default two-state blocks project as a flat GFM task list (`- [x]` /
`- [ ]`) — universally rendered. Blocks with extra states project **grouped
by status**, one `## <state>` heading per state with its task list under it
— so a grouped block reads like a kanban top-to-bottom in linear markdown. The
reverse parse reads the headings back as the state list (in order of
appearance, union with `todo`/`done`) and indentation as `parentId`
reserved depth.

### 3.2 schedule → mermaid gantt (P2 block)

The schedule block (dated items, no times) projects as a **mermaid `gantt`
fenced block** — readable everywhere mermaid renders (GitHub, editors); the
app's native calendar/gantt/list views are the primary surface and do not
depend on mermaid rendering in-app (deferred). The reverse parse does NOT
reconstruct a schedule from mermaid source: a `type=schedule` marker whose
body is gantt code degrades to a markdown block holding it (one-way;
re-promotion goes through the UI).

### 3.3 table / markdown → plain GFM / verbatim

Tables project as GFM tables (types invisible). Markdown blocks verbatim.

### 3.4 Metadata that does not survive a projection-path edit

Item `refs`, table column `type`s, and schedule structure are JSON-layer.
An edit arriving as `contentMd` on an advanced note (the agent/AI path)
re-parses markers and bodies; what cannot be reconstructed degrades:
refs → plain text, column types → text, schedule → markdown with mermaid
source. Declared, visible, never silently lost.

## 4. Version policy: interactive state is content

Any block-data change — status flips included — re-derives the projection
and bumps `contentVersion` + files the immutable snapshot. The
snapshot = version content invariant (annotation re-anchoring) holds.
Marker-only mode switches mint no version (compare marker-stripped
content). A planner write-back (§6.2) bumps **both** notes: the source
(item changed) and the planner (snapshot synced) — the honest cost of two
durable records.

## 5. Editor & read side

- Per-note mode; basic notes untouched.
- Advanced editor: block list; per-block header = index + mono type chip +
  block facts + edit toggle + `⋯` menu (move up/down, delete, and — for
  todos/schedule — "Add to my todos / Add to my schedule" (§6)). Add-block palette. Hand
  -rolled, Signal kit language; drag reorder P2.
- The flatten entry ("Switch to basic mode") lives in the editor's `⋯` overflow menu as a destructive
  menu item** (the danger color budget belongs to confirmations, not
  chrome) — the ConfirmDialog carries the one-way warning: block structure,
  block ids, statuses and refs collapse into flat markdown.
- Basic → advanced (v1): whole body → one markdown block; heading-based
  smart splitting P3.
- Detail page renders blocks natively; todos rows offer the status control
  and show refs as links.

## 6. Planner — the two system notes (P2)

### 6.1 Destinations are two per-user system notes

`systemRole: 'todos' | 'schedule'`, lazily created, forced private, hidden
from the square; otherwise ordinary notes (searchable, in the library,
riding `<system_context>` injection — the assistant sees the planner
contextually by design).

### 6.2 Promotion is a REFERENCE, with state write-back

The promotion unit is the **whole block** (block-menu action; no per-item
hover). Each item lands in the planner note's matching block as a
**reference**, not a copy:

```ts
planner item = { id, text, status, ref: { noteId, blockId, itemId } }
```

- **Toggling status in the planner writes back to the source note's item**
  (the normal save path → source version bump), then syncs the planner's
  stored snapshot (planner version bump, §4). One truth (the source), two
  projections (source note, planner) — no drift.
- Live hydration: `GET /api/notes/planner` resolves every ref server-side
  (one request) and returns current text/status plus a `lost` flag when the
  source item no longer exists (rendered like a lost annotation; the row is
  removable). The stored `text`/`status` snapshots exist only so the md
  projection stays truthful for non-hydrated consumers (agents reading the
  planner via `notes__get` may see slightly stale text; the source note is
  the thing to read).
- Refs are JSON-layer: a projection-path edit of a planner note degrades
  referenced items to plain items (§3.4).
- Rationale: a copy forks the work — the owner reviews an agent-drafted
  plan, promotes it, then revises the source midway and the copy silently
  diverges. A reference keeps the planner pointing at the source's present
  state while follow-through happens in the planner.

### 6.3 The planner page: both notes, real views

One planner surface with two tabs (Todos and Schedule):

- **Todos tab**: **list view** (per-row status control, inline refs) and
  **kanban view** (columns = the block's `states`, drag writes status).
- **Schedule tab**: **list** (dated rows, days-remaining), **calendar**
  (month grid), **gantt** (timeline bars) — gantt lands last (P3).
- The prototype's planner page shows this shape with P2 markers.

## 7. Agent surface

P1: unchanged — `notes__get` returns the projection (markers included);
`notes__update` diff semantics operate on projection text; damaged markers
degrade per §3. `expectVersion` read gate carries over.

P2: `notes__block_append` — append a block to an owned note; for todos the
Agent **presets `states`** (e.g. `['todo','doing','review','done']`) and may
embed refs. Planner write-backs flow through the same services.

## 8. Phasing

| Phase | Content |
| --- | --- |
| P1 | model v2 (status todos, typed table columns, reserved parentId/refs) + `project()`/`parseProjection()` + storage/REST; advanced editor (md/todos/table); native detail rendering with status control; marker-aware splitter; version/annotation regression suite |
| P2 | `compare` + `schedule` blocks; planner (system notes, reference promotion + write-back, hydration endpoint, todos list/kanban + schedule list/calendar); `notes__block_append`; ref authoring picker; table sort/filter views; drag reorder |
| P3 | gantt view; multi-level todos rendering; heading-based smart splitting; calendar integration |

## 9. Out of scope

Reminders/notifications; external calendar integrations; lossless
basic↔advanced round-trip; WYSIWYG rich text; block-level permissions;
collaborative editing; `@person` user entities (text only); in-app mermaid
rendering (native views are primary).
