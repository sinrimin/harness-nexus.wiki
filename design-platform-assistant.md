# Design: platform assistant — a server-embedded agent that operates Harness Nexus as the user

> Issue #52 (depends on #50 Node floor, #51 provider model registry).
> Status: **agreed 2026-10-14**, implementation pending. Follow-up issues:
> tool-surface hardening, MCP+skills wiring, usage accounting/budgets.

## 1. What it is

A platform-native AI assistant: users chat with it in the web console and it
operates Harness Nexus itself — create/update skill resources, manage
profiles, search the skill hub, inspect machines, call MCP tools — always
acting AS the owning user, never with elevated permissions. Over time most
platform operations should be reachable through it.

Runtime: `@earendil-works/pi-agent-core` (agent loop, tool execution,
mid-conversation toolset/prompt changes) + `@earendil-works/pi-ai` (model
protocol) embedded **in the server**, pinned exact versions. NOT the full
`pi-coding-agent` SDK — it drags coding tools (bash/edit) and a resource
loader; a server process runs neither.

**New stance, stated explicitly** (the one-line version for AGENTS.md): the
"server never runs an agent loop" rule was always about MACHINE-side agents
(ACP adapters belong to the daemon). The platform's OWN assistant is a
platform feature and runs in-process — per-user, per-session, no machine
needs to be online.

## 2. Identity — an internal actor credential, not tokens

No minted JWTs, no user-visible credentials. A **boot-time random secret**
(32 bytes, base64url, memory-only, rotated by restart) authorizes in-process
impersonation: each tool's `app.inject()` call carries
`x-hnx-internal-auth: <secret>` + `x-hnx-actor: <userId>`:

```ts
// the ONLY call sites, in the tool executor
const res = await app.inject({
  method, url, payload,
  headers: internalActorHeaders(session.ownerId),
});
```

The root auth hook (`plugins/auth.ts`) gains a leading internal branch:
secret matches (`timingSafeEqual`) → fresh `findUserById(actor)` (disabled/
demoted takes effect on the next tool call, matching the PAT path's
per-request lookup) → `req.user` + `req.viaAssistant = true` (audit marker);
any mismatch → the existing Bearer path, untouched. External requests cannot
forge it — the gate is the process-held secret, not the header names (a
network client can set the headers but not the secret).

> S0 finding (research-platform-assistant.md §1): the first sketch — an
> `AsyncLocalStorage` actor context around inject — is DEAD: light-my-request
> dispatches outside the caller's async context, so hooks never see the store
> (verified in bare Node). The internal-credential mechanism is the settled
> replacement; a real loopback socket would lose ALS just the same.

Why `app.inject` at all: the platform's REST surface IS the tool contract —
schema validation, `AppError`→HTTP mapping, #36 scope rules, future tool
catalog generation. One front door, zero duplicated authorization. (Java
analogy: MockMvc with a trusted test principal.) `beforeToolCall` enforces
the group allowlist + writes an audit row per call (`assistant_tool_calls`).

## 3. Data model (all owner-only rows)

- `assistant_configs` — one row per named assistant, many per user:
  `{ id, ownerId, name (unique per owner), description?, providerId,
  defaultModel, systemPromptOverride?, enabledToolGroups[], mcpServerIds[],
  skillResourceIds[], createdAt, updatedAt }`. SQLite migration N+1 + memory
  driver. Soft-delete: config vanishes from pickers, sessions stay readable.
- `assistant_sessions` — `{ id, ownerId, assistantId, title, createdAt,
  updatedAt, lastMessageAt }` + messages (`assistant_messages`: role-bearing
  JSON items — user / assistant / toolCall / toolResult / usage / note).
  **Platform-owned session persistence** is the explicit W7 counter-exception:
  W7's "the platform persists nothing session-shaped" is about machine agents;
  the assistant is platform data. The pi `Agent` state is rebuilt per turn
  from the DB — server restarts lose nothing.
- `assistant_tool_calls` — audit: `{ id, sessionId, userId, tool, args
  (truncated), status, durationMs, createdAt }`.

## 4. Model & provider

Rides #51: config references `providerId` + `defaultModel`; the sender's
Model select lists that provider's `type='chat'` models. The pi-ai custom
provider is built per turn from the resolved credential
(`findCredentialForOwner` → `decryptSecret`; api mapping 1:1 as W16 verified:
anthropic→anthropic-messages, openai-chat→openai-completions,
openai-responses→openai-responses; baseUrl verbatim). temperature/topP/
serverTools/extraBody apply from the model's registry entry at request build
(our own `streamFn` wrapper is the injection seam if pi-ai's options surface
falls short — S0 spike verifies). Server→LLM outbound calls are outbound
HTTP surface **#3**, governed by credential rules like `provider-models.ts`,
not by the marketplace egress allowlist.

## 5. Tools

v1 groups (all read-heavy; **no delete tools, no credential tools —
destructive ops stay human**):

| group | surface |
| --- | --- |
| `resources` | list/get/create/update (incl. skill bodies) |
| `profiles` | list/get/create/update |
| `mcp` | list servers / status / list tools (read) |
| `skills-hub` | multi-source search |
| `machines` | machines / agent instances / jobs (read) |
| `system` | info (read) |

Defaults: reads on everywhere, writes on for resources/profiles. Tools are
typebox-parameterized `AgentTool`s (pi-native; the cross-package zod schemas
stay the wire source — tool parameter schemas never leave the server).

## 6. MCP & skills

- **MCP**: reuse the server-side `McpRegistry` pool. Config lists
  `mcpServerIds` the user can see; at session build each server's tools wrap
  as `AgentTool`s named `<server>__<tool>`, executed via
  `registry.callTool` (credential resolution already lives there).
  Server-dialed rows only — client-dialed rows are honestly unavailable
  (greyed with a reason). Offline servers skip with a note (registry posture).
- **Skills**: platform skill resources (inline / inline-bundle) → a skills
  INDEX section in the system prompt (name + description) + a `read_skill`
  tool for full bodies incl. bundle files. Progressive disclosure, Agent
  Skills-shaped, nothing lands on disk, single source of truth stays the
  resource store.

## 7. Streaming & transport

`/app` socket namespace, rooms `chan:<assistantSessionId>`, event family
`assistant:*` (`session.open` → `session.ready`, `message.send`, `abort`,
`event {sessionId, event}`, `history`). Event payloads REUSE the
`ChatStreamEvent` shapes (`message_delta`, `thought_delta`, `tool_call`,
`usage`, `turn_result`, `queue_state`, `user_message`) — pi-agent-core events
map ~1:1, and the web's composer/tool cards/usage components come for free.
Per-user busy gate + depth-1 queue (LiveSender semantics).
`assistant:config.set {kind:'option', configId:'agent'|'model', value}` —
opaque values, writable mid-turn, NEXT-TURN effect. Switching the agent
mid-session is natively supported (pi diffs the toolset per request and
announces changes in a system message; prompt patches ride system-message
sections) — the transcript records a system note on rebind.

## 8. Web UI

- **Chat page integration** (not a separate destination): the assistant is a
  pinned-first 端. Entry lands directly on the SESSION LIST of the default 端
  (initial default: the assistant); the `- All agents` back-link position
  becomes a 端 dropdown (assistant pinned top, machine agents grouped with
  state lamps); a star next to the session-refresh button pins the default 端
  (`localStorage hnx.chat.defaultEnd` — no server per-user pref store exists
  and none is created). The agent-cards screen retires (dropdown rows carry
  the state) — flagged as a reviewable call. `AgentSession` generalizes to an
  endpoint descriptor `{type:'assistant'} | {type:'agent', agentInstanceId}`:
  shared skeleton, branch points = socket family, new-session flow (no cwd),
  gates (no machine-online gate; per-user busy instead). Sender on the
  assistant 端 gains Agent + Model selects (machine 端 unchanged, W9).
- **Config page** = new nav destination (one `nav.ts` declaration):
  `DataTable` + create button + shared `FormDialog` + two-stage delete.
  Dialog sections: basic (name/description), model (provider dropdown +
  registry models, default model), prompt (platform template prefilled,
  overridable) — tool groups and MCP/skills pickers grow in follow-ups.
  Empty assistant 端 → `EmptyState` + "create assistant" CTA.
- **i18n** en/zh throughout; assistant → 助理; the chat-端 term is kept
  visually distinct from dial-site 拨号端 (the dropdown shows the 端's name).

## 9. Verification

S0 spike (before M1): pi-ai custom provider against a gateway baseUrl;
pi-agent-core custom tools + `beforeToolCall` + event mapping; ALS context
flowing through `app.inject()` to the auth hook; Node 22 static import
health. Then: shared schema tests, server unit tests (fixture model stream —
the network is never touched), inject-tool authz tests (404 hiding, admin
gates), agent-browser acceptance over the full Chat-page path, quartet on
the Node 22 floor before merge.
