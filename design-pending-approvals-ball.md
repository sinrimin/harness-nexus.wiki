# Global pending-approval attention — issue #102

Design stage, FUNCTIONAL contract only — **a visual design pass is REQUIRED
before implementation** (ball form, pulse language, sheet/popover
composition). Build order: after #101 (the permission-card bridge), whose
card-payload + snapshot-push plane this generalizes from per-assistant-session
to per-user.

## 1. The gap

Pending permission cards live only where they were raised: the channel tab
(ordinary manual sessions — the quietest pain: their cards have NEVER left
their own tab) or the assistant-session bridge strip (#101). A user on any
other page gets no signal that an agent is blocked waiting on them, although
the dispatch pushes already reach the `user:${userId}` room.

## 2. Functional contract

All surfaces are projections of ONE server-side truth: the live sessions'
open-card map (per-session `permissionTimers` + payloads). No server-side
read/seen state, ever.

### 2.1 The ball

- **A pure alert element, not navigation.** Absent when nothing pends.
- Present = N pending cards (numerator count on the element).
- **Pulse until opened once, then steady + count** — attention vs
  acknowledged-but-pending. The "seen" bit is client-only, one pending
  episode, never persisted.
- `--warn` semantics (attention needed) — NEVER `--signal` (that marks live);
  `prefers-reduced-motion` drops the animation, count only.
- **Deferral rule:** the ball counts only cards NOT already on screen.
  Entering the session whose strip shows those cards removes them from the
  ball; cards elsewhere stay. The strip is the in-place action surface, the
  ball is everywhere-else attention + action — zero overlap, and the rule is
  computed client-side (the page knows what it renders; the server never
  learns "seen").

### 2.2 The open state

- Desktop: popover anchored above the ball. Mobile: bottom sheet (Radix
  Dialog, the mobile-nav technique). One component tree, breakpoint-switched
  presentation.
- Cards grouped by session, the full option buttons on each (quick approve IS
  the card's own buttons — the sheet is on-demand UI, not transient, so full
  answer affordances are safe here unlike in toasts), plus view-session
  links. All resolved → sheet closes, ball leaves.

### 2.3 Placement

Bottom-right; on chat pages lifted above the Composer via a shell-level
bottom-offset variable (one element, two offsets — not two forms).

### 2.4 Notifications — two layers, strict division

| layer | covers | rule |
| --- | --- | --- |
| in-page (the ball) | tab in the foreground | base, always on, no grant |
| browser Notification | tab hidden / minimized | fires ONLY when not visible (never both); click = focus + deep link |

The Notification grant is requested contextually (first pending card, or a
settings toggle), never on first load. A card the user reaches after the
watchdog settled it renders honestly as settled. Absence is answered by
delegated stance (#103), not by longer waits — notifications deliver
attention, not presence.

## 3. Out of scope

A general notification center/bus (job failures, daemon-offline may join
later — the component shape leaves room; nothing general is built now);
timeout changes.

## 4. Visual design (pending)

To be resolved before implementation: ball form (size/material relative to
the shell's chrome language), the pulse cadence and its reduced-motion
fallback, sheet/popover composition, how the deferral rule reads visually
(ball fading on entry vs disappearing).
