# Design: assistant permission modes — read / write / meta (#79)

> Issue [#79](https://github.com/sinrimin/harness-nexus/issues/79). From the
> API-tools discussion (#80) but valuable alone and landing FIRST: it is the
> class system API tools ride on. Agreed 2026-10-22. **Status: shipped**
> (config-level mode first; revised at E2E review to the session-level sender
> switch described below).

## Problem

Assistant tool authorization is one flat tier: every mutating tool prompts
via the M3 `requestApproval` card, always. Routine writes cannot be
pre-authorized, and there is no distinction between a routine write and an
operation that changes the platform's trust boundary itself.

## Classes (declared BY each tool)

The static `WRITE_TOOLS` name-set is replaced by a `class` property on every
assistant tool:

| class   | policy                                                                 | examples                              |
| ------- | ---------------------------------------------------------------------- | ------------------------------------- |
| `read`  | always silent                                                          | list/get-style tools, HTTP GET tools  |
| `write` | approval card per call; silent when the SESSION's policy is `autoWrite` (config default, sender switchable) | resource writes, POST/PUT/DELETE tools |
| `meta`  | ALWAYS prompts — no silent tier exists, `autoWrite` never applies      | API-tool config tools (#81: `api_tools_save`/`api_tools_delete`), credential/system-setting knobs, destructive ops |

The class lives with the tool declaration, never inferred from the model's
behavior — the model cannot argue its way into a quieter class.

## Config surface → session surface (revised at E2E review)

`permissionMode: 'prompt' | 'autoWrite'` on the assistant config (default
`'prompt'`) is only the **DEFAULT stamped into a new conversation** — exactly
like the provider/model bindings. The live switch lives in the CHAT SENDER
(like the client agents' permission-mode select, 9 W9 / #49), not in the
config dialog:

- `assistant:config.set {configId: 'permissionMode'}` — next-turn effect (the
  runner reads the channel at turn start, pinned like the model binding).
- The `session_config` event carries a `permissionMode` config option; the
  Composer special-cases it (`id === 'permissionMode'`): localized labels,
  ShieldCheck icon, and picking `autoWrite` (a weakening pick) goes through
  the same designed ConfirmDialog as the client's dangerous modes
  (`DANGEROUS_MODES`).
- Persisted on the session row (`assistant_sessions.permission_mode`, sqlite
  v27, nullable — pre-v27 rows fall back to the config default at open). An
  idle switch writes the row immediately; a switch mid-turn is persisted by
  the turn's `settle` (which stamps the channel's CURRENT mode), so the
  in-flight turn's row snapshot can never revert the user's fresh choice.
- A rebind to another config does NOT reset the policy: it is a property of
  the conversation, not of the config's model surface. The config dialog's
  field is labeled as the default ("Write policy (default)") and the list
  column reads "Default mode".
- Invalid values are refused with `ASSISTANT_BAD_PERMISSION_MODE`.

## Runner gate

`beforeToolCall` resolves `class(tool) × session.permissionMode` (the
turn-pinned channel policy; `input.permissionMode ?? config.permissionMode`
— direct runner callers keep the config fallback):

- `read` → run.
- `write` + `autoWrite` → run (audited as auto-approved).
- `write` + `prompt` → existing card flow (timeout 120 s → decline).
- `meta` → existing card flow, unconditionally.

Declines keep erroring the tool ("the user declined this write operation");
approvals/declines keep the `viaAssistant` audit marker.

## API tools interplay (#80)

A tool's class derives from its HTTP method (GET → read, others → write) at
definition time and is stored on the definition. Creating or modifying API
tool configs through the assistant is `meta` — it opens a new outbound
surface, so it never goes silent.
