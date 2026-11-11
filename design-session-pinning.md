# Session pinning (both rails) + rail row actions

> **Status:** shipped (issue #110, v0.1.0-alpha.11) — build findings in §6.
> Extends #99's session-rail
> contract (`design-session-rail.md`) with per-row actions and a pinned
> block; the row geometry rules below ride the #99/#104 contracts.

## 1. Storage — one pin store, both rails

`session_pins(owner_id, session_key, pinned_at)`, PK `(owner_id,
session_key)`. The key is the stable NATIVE identity with an axis prefix:

- `assistant/<sessionId>`
- `machine/<machineId>/<target>/<nativeSessionId>`

> **Amendment (at build):** the machine key carries the TARGET. Native
> session ids are only unique within one agent's own store, and listings are
> per agent INSTANCE — without the segment, one instance's listing would GC
> a sibling instance's pins on the same machine. The key builders live in
> `@harness-nexus/shared` (one definition; the web matches GET keys against
> live rows through the SDK re-export).

Pins survive channel open/close and machine re-enroll (machineId is stable).
Personal scope (#36 rules). REST: `GET /api/session-pins` + PUT/DELETE whose
BODY names the session by axis (the server composes the key — callers never
assemble one). No cap.

**Orphan pins.** A pin whose native session was deleted agent-side is
filtered at RENDER (orphanhood is never user-visible) and GC'd
opportunistically when a listing is computed — but ONLY on a SUCCESSFUL,
NON-EMPTY listing. An empty result (a failed or degraded daemon listing, an
offline machine) must never read as "all sessions deleted": one bad listing
would otherwise wipe every pin for that axis. The accepted trade: a machine
whose sessions were genuinely all deleted keeps its orphan pins until the
next non-empty listing — harmless, because render filters them anyway.

Rejected: a column on `assistant_sessions` (cannot serve the machine rail);
localStorage (per-device, unsynced).

## 2. Desktop rails

### 2.1 Leading pin slot (symmetric with the hover trash)

The row's existing 30px left inset hosts the pin, mirroring the trash
reserve on the right:

- PINNED rows: a persistent solid `PinIcon` at the trash's own 14px
  (`size-3.5` — the draft said 12px; review caught it reading 2px smaller
  than the trash/menu beside it), muted (pinning is not a connection state —
  it does not spend the semantic palette).
- UNPINNED rows: a faint outline pin appears on row hover.
- Click toggles (`aria-pressed`); the slot renders NOTHING when unpinned, so
  text never shifts — the same no-shift discipline as the trash reserve.
- The ⋮ menu keeps a pin/unpin item for discoverability.

### 2.2 ⋮ row menu — ASSISTANT rows only

置顶/取消置顶 → 重命名 → separator → 删除 (destructive, last) — the list
pages' row-menu language. Machine rows keep the trash + the leading pin and
get NO menu: their titles are agent-owned and rename is not ours.

### 2.3 Inline rename

The title swaps to an input in place: Enter saves, Esc cancels, blur saves;
maxLength 256 (the service cap); empty = restore the auto title, and the
placeholder says so. No modal — the rail is 288px and the phone rail lives
in a drawer.

## 3. Pinned blocks and sorting

- **Assistant rail (flat):** pinned block first (by `pinned_at` DESC), then
  the existing newest-first order.
- **Machine rail (grouped by cwd):** the pinned block floats above ALL group
  headers. Because those rows leave their group, their meta line swaps from
  `relative time · short id` to `relative time · <cwd basename>` (full path
  in the `title` tooltip). Rows INSIDE groups keep `time · short id` — the
  group already carries the directory, and the short id is the only
  cross-reference to agent-side logs.

## 4. Phone

- `SwipeRow` becomes direction-aware, each reveal staying 72px: LEFT swipe
  reveals DELETE at the right edge (destructive red, unchanged); RIGHT swipe
  reveals a leading PIN action (NEUTRAL background — not destructive). Axis
  lock already exists; per-direction snap states.
- Rename/pin/delete also reachable from a ⋮ in the SESSION PAGE header
  (rendered below `md` — the rail drawer has no hover), same menu items.
- The welcome pane's recent cards follow the new order naturally.

## 5. Out of scope

Machine-rail rename (agent-owned), pinning a whole cwd group, cross-user
pins, pin-count caps.

## 6. Build findings (2026-11-02, shipped)

- **`assistant:sessions.sync` now re-pushes the room.** The handler only
  acked before; emitters that discard the ack (the rail's refreshSessions)
  never saw a fresh list. Rename was the first flow to depend on it — the
  PATCH carries no push of its own, so the rail kept the old title until a
  remount. Found live on the rig.
- The machine pinned block renders with `border-b` and NO group header; a
  cwd group whose every row left it disappears entirely (groupSessions only
  sees the remainder) — correct, the directory is on each pinned row's meta.
- Deleting a session drops its pin in the same request (assistant service +
  the native-delete route) — no orphan window even before the next listing.
- Phone: the agent session header's ⋮ offers ONLY pin/unpin — the viewed
  session holds a live channel and the daemon would refuse its delete;
  delete on the phone stays the left swipe on non-current rows.
