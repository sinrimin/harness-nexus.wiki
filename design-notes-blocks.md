# Design: notes content blocks — advanced editor mode (#111)

Deepens the notes pillar (#88, `design-notes.md`). A note in **advanced mode**
is an ordered list of typed content blocks; the current single-markdown-body
experience remains as **basic mode**, unchanged. Blocks are structured data —
that is what makes them honestly interactive (checkable todos, editable
tables) and addressable by agents. Tracking issue: #111.

## 1. The load-bearing decision: markdown as a projection

```
blocks: NoteBlock[]     ← source of truth in advanced mode
contentMd: string       ← derived canonical projection, materialized on save
```

Invariant: `blocks !== null ⇒ contentMd === project(blocks)`.

Everything downstream keeps consuming `contentMd` and needs **no change**:
feeds and square cards, substring search, the `<system_context>` injection,
the AI one-shot passes (summarize/revise), the MCP `notes__*` tools, and —
critically — **annotation anchoring** (quote + contextPrefix/Suffix are
matched against the projection; the whole re-anchoring machinery rides on it).

The reverse path (markdown → blocks) exists only at three narrow gates, all
solved by markers (§3): upgrading a basic note, AI revision write-back, and
agent diff-edit write-back. There is deliberately **no general lossless
round-trip**.

`project()` lives in `packages/shared` (zod schemas + the one projection
implementation) so the server (save path, MCP) and the web (editor preview,
flatten) cannot drift apart.

## 2. Data model

```ts
// zod discriminated union — shared is the single source of truth,
// mirrored as a core domain type (the established note.ts pairing).
NoteBlock =
  | { id: string; type: 'markdown'; data: { text: string } }
  | { id: string; type: 'todos';    data: { title?: string;
      items: { id: string; text: string; checked: boolean }[] } }
  | { id: string; type: 'table';    data: { title?: string;
      columns: string[]; rows: string[][] } }
  // P2: 'compare' | 'schedule'

Note += {
  editorMode: 'basic' | 'blocks';
  blocks: NoteBlock[] | null;   // null ⇔ basic mode
}
```

- Storage: `blocks` as a JSON column on the notes table (the `source`
  precedent — no migration machinery beyond one column).
- REST: create/update accept EITHER `contentMd` (basic) OR `blocks`
  (advanced) in one payload — mutually exclusive, rejected together.
- Existing rows: `editorMode` defaults to `'basic'`, `blocks` null.

### Block id discipline

Block and item ids are client-generated short ids (nanoid-style, 10–12
chars). They are stable across edits, which is what markers (§3) and
provenance references (§6) key on. An id that no longer matches anything is
garbage-collected on re-parse — never an error.

## 3. Markers — block boundaries in plain markdown

Every block projects as an invisible HTML comment immediately followed by the
block's canonical markdown:

```
<!-- hnx:block id=b1 type=todos -->
## Follow-ups
- [x] ship the projection
- [ ] agent write-back tests

<!-- hnx:block id=b2 type=table -->
| Aspect | A | B |
| --- | --- | --- |
| cost | low | mid |
```

- Invisible in every markdown renderer; `AnnotatedMarkdown`'s splitter strips
  the comments before rendering (a one-line pre-pass).
- Canonical per-type serialization: todos → `## title` + GFM task list;
  table → `## title` + GFM table; markdown → text verbatim.
- The reverse parse splits **only on markers**. Unmarked content between
  markers (a hand edit, or an agent insertion) becomes/merges into markdown
  blocks — honest degradation, never silent loss. A destroyed marker
  degrades that region the same way.

## 4. Version policy: interactive state is content

Toggling a todo checkbox changes the block data, the projection
(`- [ ]` → `- [x]`), and therefore bumps `contentVersion` + files the
immutable snapshot — exactly like any body edit. This preserves the
**snapshot = version content** invariant that annotation re-anchoring and the
revision loop rely on; a per-toggle version feels noisy only in the history
UI, which may later coalesce cosmetic versions (presentation concern, not a
model concern).

Metadata-only rules elsewhere are unchanged: title/tags/status/category edits
still do not bump.

## 5. Editor & read side

- **Editor mode is per-note.** Basic notes behave exactly as today (local
  drafts, version preview, AI summarize — untouched).
- Advanced editor: a block list; each block renders with a type chip, a
  per-block menu (move up/down, delete, convert in P2), and a small
  per-type editor — a markdown block IS the existing textarea experience.
  An add-block palette (markdown / todos / table) appends. Hand-rolled: no
  WYSIWYG, no ProseMirror; blocks are styled through the Signal kit
  (Panel/Well language) so skins keep working. Drag reorder is P2.
- Advanced → basic: explicit destructive one-way conversion — blocks flatten
  to the projection markdown behind a confirm dialog. Basic → advanced (v1):
  the whole body becomes ONE markdown block; heading-based smart splitting
  is P3.
- Detail page: advanced notes render blocks natively. Todos are checkable in
  place (each toggle = the §4 save path); tables render as real tables.

## 6. Planner promotion (P2) — "add to my todos / my schedule"

The scenario: an agent drafts a schedule or a todo list inside a note; the
owner reviews it and promotes entries into their personal planner.

- Destinations are **two lazily-created per-user system notes**:
  `systemRole: 'todos' | 'schedule'` on the Note, forced `visibility:
  'private'`, excluded from the square. They are otherwise ordinary notes —
  they surface in the library, are searchable, and (by design) ride the
  `<system_context>` injection so the platform assistant sees the owner's
  planner contextually.
- Promotion is a **copy**, per entry (with a per-block "promote all"
  convenience): the entry lands in the system note's matching block with a
  provenance back-reference
  `promotedFrom: { noteId, blockId, entryId }`.
- No live sync afterward — the planner copy is the owner's source of truth
  for follow-through; the note stays the record of the proposal.
- The P2 `schedule` block: dated items (no times), rendered as a timeline
  with days-remaining. **Reminders/notifications are out of scope** for this
  whole design.

## 7. Agent surface

P1: **unchanged.** `notes__get` returns the projection (markers included);
`notes__update`'s diff semantics operate on the projection text — markers
are ordinary text to the matcher, so per-block edits apply cleanly, and
edits that damage markers degrade per §3. Write-class gating (#79) and the
`expectVersion` read gate carry over verbatim.

P2: `notes__block_append` — append a block (todos first) to a note the caller
owns. This is the chat→notes action loop: an assistant turn produces
follow-up items and parks them as an actionable block.

## 8. Phasing

| Phase | Content |
| --- | --- |
| P1 | model + shared `project()` + storage/REST; advanced editor (md/todos/table); native detail rendering with checkable todos; marker-aware splitter; version/annotation regression suite |
| P2 | `compare` + `schedule` blocks; planner promotion (system notes + web action); `notes__block_append`; drag reorder |
| P3 | heading-based smart splitting on basic→advanced; calendar-view integration |

## 9. Out of scope

Reminders/notifications; external calendar integrations; lossless
basic↔advanced round-trip; WYSIWYG rich text; block-level permissions;
collaborative editing.
