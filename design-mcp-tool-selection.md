# Design — per-tool selection for MCP entries in profiles

Issue: [#113](https://github.com/sinrimin/harness-nexus/issues/113) · Status: shipped (2026-11-04)

## Problem

A profile entry for an MCP server is all-or-nothing: `{ mcpServerId: <id> }` exposes every tool
the upstream serves at resolution time, and every tool it serves tomorrow. Two consumption
postures are genuinely different and deserve distinct semantics:

- **Whole server** — the profile should follow the upstream wherever it goes (the common case
  for a trusted, first-party server).
- **Pinned subset** — the profile should expose exactly the chosen tools and nothing else, even
  as the upstream evolves (the case for broad toolboxes — GitHub MCP has 70+ tools — or for
  curated agent surfaces).

## Model

`ProfileEntry` (core, `packages/core/src/domain/profile.ts`) gains an optional field on the mcp
arm:

```ts
export interface ProfileEntry {
  resourceId: string;
  kind: ResourceKind;
  pinnedVersion?: string;
  /** mcp entries only: absent/empty = whole server (follow upstream);
   *  present = pinned allow-set of the upstream's OWN tool names. */
  tools?: string[];
  installOptions?: Record<string, unknown>;
}
```

Semantics are carried by **absence vs presence**, not by an enum mode:

- `tools` absent ⇒ whole server: the exposed list is whatever the upstream serves when the
  session lists tools (follow-at-connection semantics — see "Cadence" below).
- `tools` present (non-empty array) ⇒ pinned subset: resolution **intersects** the allow-set
  with the live tool list at list time. Consequences, each a property of the intersection —
  not of any sync job:
  - new upstream tools never appear (they are not in the set);
  - removed upstream tools automatically disappear (the intersection is over live tools — a
    set entry whose tool no longer exists contributes nothing);
  - the stored names are the upstream's **own, un-namespaced** tool names; the `srv__` prefix
    (`sanitizeNamespace(serverName) + '__'`) stays derived at list time, so renaming the
    server row cannot orphan the pin set.

Empty array `[]` is rejected at validation (it is indistinguishable from "server with no
tools" and would silently blank the entry; an editor wanting "nothing" should remove the
entry).

## Wire + validation (shared)

`packages/shared/src/schemas/profile.ts`:

- `profileEntrySchema` (stored shape) — add `tools: z.array(z.string().min(1)).optional()`;
- `profileEntryInputSchema`, `mcpServerId` arm — add the same field (the `builtin` literal arm
  rides the same arm shape);
- `resolveEntries` (`packages/server/src/services/profiles.ts`) — copy `tools` through for mcp
  entries the way it copies `pinnedVersion`, after filtering empty arrays to `undefined` and
  deduping names.

## Resolution (server)

`McpRegistry.profileEntriesFor` (`packages/server/src/mcp/registry.ts`) changes its return from
`{ serverIds, builtin }` to a per-server selection map, e.g.:

```ts
type ServerToolSelection = Map<string, 'all' | Set<string>>; // upstream id → selection
```

plus the existing `builtin` flag widened the same way (`'all' | Set<string>` over the built-in
tool names). The gate (`proxy.ts`) stores the resolved selection on the request;
`buildSession` closes over it for the session lifetime.

`UpstreamPool.listTools` (`packages/mcp-runtime/src/index.ts`) accepts the selection map
instead of (or alongside) the bare id filter and applies, per upstream:
`'all'` → every cached tool; `Set` → only tools whose **upstream name** is in the set. The
`[serverName]` description prefix and `srv__` namespacing stay as-is.

## Call-side enforcement (security fix, in scope)

The `CallToolRequestSchema` handler (`packages/server/src/mcp/proxy.ts`) currently forwards
`registry.callTool(name, args)` for any pooled upstream **without consulting the profile's
resolved server set**. Listing is filtered per profile; calling is not: any profile session
can invoke any pooled server's tools — including other tenants' personal-scope rows, since the
pool spans every tenant and visibility is enforced only at `profileEntriesFor`. This work must
close it:

- the session resolves `exposedName → (upstreamId, upstreamToolName)` (a registry helper; the
  pool already does the split internally in `callTool`),
- the handler checks that selection against the resolved map **before** forwarding; a
  non-member yields the standard `unknown tool` error result (indistinguishable from a
  nonexistent tool — no existence leak).

The same check covers the pinned-subset case: a tool in the server but not in the set is not
callable from that session. `notes__` already gates on the `builtin` flag (#107); it gains the
per-tool intersection the same way if `builtin` selection becomes a set.

## Empty-profile behavior change (in scope)

`buildSession` today: `const filter = serverIds.length ? serverIds : undefined` — a profile
with zero mcp entries exposes the **entire pool**. Under entries-define-the-surface this
becomes: no mcp entries ⇒ no pooled tools listed and none callable (`api__` still rides the
session per #80; `notes__` still gated per #107). Existing profiles with no mcp entries
silently lose their full-pool view — accepted, because that view contradicts the reference
model (a profile is what its entries say it is) and leaks pooled tools across tenants only
subject to the (already broken) listing filter.

## Cadence — what "follows upstream" means

The pool caches each upstream's tool list **once per connection** (`connectOne`), refreshed on
`doSync` re-dial (definition change) or `POST /api/mcp-servers/:id/tools/refresh`. `reload()`
does not re-list tools for unchanged definitions. Therefore:

- whole-server entries follow the upstream **at connection (re)establishment**, not live per
  listing;
- a running session keeps listing the snapshot it resolved at first use — sessions resolve the
  selection map at the gate but list tools through the live pool cache per call;
- after an upstream adds tools, new tools appear for whole-server profiles when the upstream
  reconnects or an operator refreshes tools — not the instant the upstream ships them. This is
  the intended cadence; per-listing live `tools/list` is deliberately out of scope.

## Built-in service (#106/#107)

The `builtin` entry (`{ mcpServerId: 'builtin' }`) joins the same mechanism: `tools: ['notes__search', …]`
selects a subset of the built-in toolset; absent = all built-in tools. `api__` remains
always-on and NOT selectable (#80 stance unchanged — it is the caller's own read-set surface,
not a profile asset).

## Scope boundaries

- **Server-dialed rows + builtin** are covered. Client-dialed rows keep whole-server
  semantics: the shim dials them locally and the platform never sees their tool lists. The
  outlet side of the shim (the `/mcp?profile=` upstream) inherits outlet filtering verbatim
  through the passthrough; shim-side filtering of locally dialed upstreams is future work
  (the shim would fetch the profile's selection map and filter `pool.listTools` locally).
- **Install pipeline unchanged** — profiles still collapse to the one `hnx mcp serve` shim
  entry; no adapter learns about tool sets.
- **UI**: the Profiles editor's server checkboxes grow an optional tool picker per selected
  server (fetch via `GET /api/mcp-servers/:id/tools`). Availability follows the existing
  inspection auth — global rows are admin-only (`toolsAdminOnly`); a non-admin editing a
  personal profile that references a global server keeps a whole-server entry and sees the
  picker disabled with an explanation, rather than the route surface widening. A pinned entry
  whose tools all vanish upstream stays pinned (harmless, exposes nothing) until edited.
  *(Design-time stance — #114, landing in the same release, widened inspection from
  admin-only to visibility-gated; see "Implementation notes (as shipped)" below.)*

## Implementation notes (as shipped, 2026-11-04)

- The selection types live in `@harness-nexus/mcp-runtime`: `ToolSelection = 'all' | ReadonlySet<string>`
  and `ToolSelectionMap` (upstream id → selection). Pool semantics: `listTools(undefined)` = every
  connected upstream (the assistant/operator default — the assistant seam maps its per-id contract to
  `'all'` per id in `plugins/realtime.ts`); a map — EVEN AN EMPTY ONE — is a closed world, so a profile
  with zero mcp entries lists nothing (behavior change landed as designed).
- The shared schemas carry `tools: z.array(z.string().min(1)).min(1).optional()` on BOTH the stored
  entry shape and the `mcpServerId` input arm — empty pin sets are rejected at the wire, before the
  service (which dedupes and stores the upstream's own names).
- Call-side enforcement landed in `UpstreamPool.callTool` (selection param): the rejection is the
  ordinary `tool not found: <tool> on <server>` error — identical to a genuinely unknown tool, so
  membership is not leakable from the error shape.
- Picker availability (design open question 1): overtaken by #114 the same day — `GET /api/mcp-servers/:id/tools`
  is VISIBILITY-gated (global → everyone), so the Profiles editor's picker fetches for every viewer of
  the row; the drawer's Refresh stays manager-only (re-dialing is an operator action), but the picker
  needs no refresh — it reads the connection's cached list.
- Re-sync affordance (open question 2): deferred — uncheck/recheck in the picker reproduces it; the
  stored set is only mutated through the profile editor.
- Tests: `tool-selection-outlet.test.ts` boots a minimal fake streamable-HTTP upstream and drives the
  whole matrix over `/mcp?profile=` (whole / pinned / call-in-set / call-out-of-set / zero-entry /
  builtin 'all' / builtin pinned), and `services-profiles.test.ts` pins the dedupe + empty-set rejection.

## Test matrix

- shared schema: mcpServerId arm accepts/rejects `tools` shapes (empty array rejected, dupes
  deduped server-side);
- `resolveEntries`: copies `tools` for mcp entries only; non-mcp arms reject it;
- `profileEntriesFor`: returns `'all'` vs `Set` per entry; builtin flag → selection;
- outlet list: whole-server sees everything its servers serve; pinned sees the intersection
  (upstream adds → invisible; upstream removes → gone); zero-entry profile ⇒ empty `srv__`
  list;
- outlet call: in-set tool succeeds; out-of-set tool of a referenced server → unknown-tool
  result; tool of an unreferenced server → unknown-tool result (the security fix);
- shim passthrough: filtered outlet propagates unchanged;
- regression: `notes__` gating (#107) and `api__` always-on (#80) unchanged.
