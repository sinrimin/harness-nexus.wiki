# Workspace channels — file manager, changes view, web terminal

Issue: #131. Status: **shipped** (F1–F4: file manager read/write, changes mode, terminal).

The agent session page gains a **workspace panel**: a right-hand, collapsible
panel over the session's working directory with three modes — **Files**,
**Changes** (git), and **Terminal**. This is the durable design doc for all
three; the security substrate they ride (TOTP second factor, step-up ledger,
trusted devices) shipped with #130 and is assumed, not restated.

```
┌─ Agent session page ──────────────────────────┬─ Workspace panel ──────┐
│  transcript / composer                        │ [Files|Changes|Term.] │
│                                               │  (tree / diff / pty)  │
└───────────────────────────────────────────────┴───────────────────────┘
```

## 1. Concept and placement

- **One panel, one root**: the panel browses the machine's `baseWorkspace`
  (F1 amendment: the tree root is the workspace itself, which always
  contains the session `cwd` — a per-session root would hide the rest of
  the workspace for no security gain, since containment is the same). The
  session's `cwd` becomes the initially-expanded node in a later slice.
  There is deliberately no machine-level or global entry point in v1 (§9).
- #139 split the surfaces by context. The SIDE PANEL on the agent session
  page keeps Files + Changes ONLY, both bound to the ACTIVE session's cwd
  on every switch and re-keyed per machine. After acceptance feedback the
  session panel's tree is ROOTED at the session cwd (the panel IS the
  session's project directory), superseding the F1 base-root + expanded
  chain for this variant — a cwd outside the base falls back to the base
  tree (containment is server-side either way); the ROOT tab keeps the
  base-rooted tree. Changes resolves its repo from the session cwd. #140:
  a session whose cwd sits OUTSIDE the base (foreign/legacy sessions) shows
  an honest notice instead of the base tree — the panel cannot follow it
  there (containment); and the directory-less open (the assistant dispatch
  path) no longer defaults to the agent's config directory outside the
  base. #142 generalizes the root set: `Machine.baseWorkspaces` is a LIST
  (up to 8; sqlite migration backfills the single value), containment is
  "under ANY base" everywhere (chat open validation, the workspace listing,
  every files op, the terminal), and the server passes the CONTAINING base
  to the daemon as the per-op root — the daemon's single-root contract is
  unchanged. The directory picker's first level IS the base list, a typed
  path outside every base is refused INLINE (the dialog stays open;
  open-refusal codes map inline too), and the root files tab plus the
  @-file picker list the bases as their first level. #143 closes the
  contract: a FRESH open must carry an explicit full project directory —
  DIRECTORY_REQUIRED / WORKSPACE_NOT_SET / WORKSPACE_INVALID refusals, no
  default anywhere. The TERMINAL and
  a ROOT-workspace file manager (full Files set, no Changes) became
  machine-scoped documents in the CHANNEL TAB STRIP: pure icon buttons left
  of the cleanup control (agent page only — that is where the active
  machine is known), at most one tab of each kind, both chat pages can show
  them, and the views STAY MOUNTED (hidden when inactive) so a live PTY and
  a half-expanded tree survive every switch. Closing the panel/tab closes
  the workspace session (and the PTY). #140: the PTY shell is the USER'S
  configured one — `$SHELL`, then the passwd login shell for the daemon's
  uid, `/bin/sh` floor — spawned as a LOGIN shell so the user's profile
  (completions, aliases) loads; dash-as-/bin/sh had no Tab completion.
- The platform assistant gets **no** tools on these surfaces in this issue.
  Driven execution is `agent_dispatch`'s job and is already gated.

## 2. Security model (normative)

| Control | Files / Changes | Terminal |
| --- | --- | --- |
| Step-up gate | **Every request, reads included** (F1 amendment of the "session open" sketch — stronger and simpler): each REST call checks the stamp or the trust cookie; parity rule unchanged (the covered agent's file reads sit behind the gate, so browser reads must too), and logout now invalidates reads synchronously. | **Every open, reconnect included.** A live PTY is direct code execution — stricter than chat channels, where a rejoin rides free. A page refresh that reopens the terminal re-prompts (within the step-up TTL / trusted device it is silent, by design). |
| Per-machine switch | follows `baseWorkspace` being set (the workspace root is already an explicit exposure boundary; no extra switch). | `remoteTerminalEnabled`, **default off** — same posture as `remoteChatEnabled`. |
| Capability bit | `files` | `terminal` (+ `terminal` implies nothing else) |
| Old daemon | typed 409 + "upgrade hnx on the machine" hint (the `sessions-delete` precedent: refuse, never time out on a request the daemon cannot answer). | same |
| Ownership | chat channels are owner-only; workspace sessions inherit that (the panel only exists inside an owned session). | same |
| Audit | `files` axis: session open/close, write-side ops (write/move/remove/mkdir) with target path. Contents are never recorded. | `terminal` axis: open/close with cwd + exit code. **Keystrokes are never recorded** (a keylog is a privacy liability and a secondary leak surface). |

Hard rules that live in the daemon (the server never inspects machine paths —
containment is enforced where the filesystem is):

- **Path containment, twice**: every requested path resolves under
  `baseWorkspace` (prefix check after normalization, machine-appropriate
  normalization — a Linux server must not `resolve()` a Windows machine's
  `D:\code`), **then** a realpath pass rejects symlink escapes. Both checks
  run daemon-side on every operation; server-side tests mirror the negative
  matrix (absolute-path injection, `..` traversal, symlink hop).
- **PTY environment scrubbing**: the shell spawns with a minimal env —
  `TERM=xterm-256color`, `COLORTERM=truecolor`, `HOME`, `PATH`, `LANG` —
  and **never** the daemon process env, which carries the machine token.
  Spawning with inherited env would hand every shell the machine credential.
- **Invalid cwd is refused, not redirected**: a requested terminal/workspace
  root outside `baseWorkspace` answers a typed refusal (`WORKSPACE_INVALID`
  semantics). Silent fallback to the workspace root is forbidden — an honest
  error beats a shell in the wrong place.
- **Lifetime**: terminal cap per machine (`TERM_MAX_PER_MACHINE`, default 2)
  and terminal idle TTL **on by default** (`TERM_IDLE_TTL_MS`, default
  30 min — a forgotten shell must not live forever; chat's TTL is opt-in,
  the terminal's is opt-out). Socket disconnect closes the PTY: **no viewer
  grace in v1** — refresh ends the terminal. Accepted trade-off, revisited
  in §9.

## 3. Wire protocol

Everything rides the existing namespaces: browser ↔ `/app`, server ↔ `/ctl`.
The daemon has no HTTP surface; there is no exception #4.

### 3.1 FS operations (request/response, coordinator pattern)

Same shape as the workspace-listing coordinator: the server holds a pending
map, forwards to the machine's `/ctl` room with a request id, resolves the
ack or times out (`FILES_OP_TIMEOUT_MS`, default 10 s).

| Browser event | `/ctl` event | Payload → ack |
| --- | --- | --- |
| `files:session.open` | `files:session.open` | `{machineId}` → gated join (§2); ack `{root}` |
| `files:list` | `files:list` | `{path}` → `{entries: [{name, path, dir, size, modTime}]}` (dirs first, lazy — children on expand) |
| `files:read.begin` | `files:read.begin` | `{path}` → `{readId, size, binary}` (over threshold → `binary`, no chunks) |
| `files:read.chunk` | `files:read.chunk` | `{readId, offset, bytes}` → `{data: base64}` |
| `files:write.begin` | `files:write.begin` | `{path, size}` → `{writeId}` (mkdir -p parent) |
| `files:write.chunk` | `files:write.chunk` | `{writeId, offset, data: base64}` → `{received}` |
| `files:write.end` | `files:write.end` | `{writeId}` → `{path, size}` |
| `files:mkdir` / `files:move` / `files:remove` | same | `{path}` / `{from, to}` / `{path}` → entry / ok (remove refuses the workspace root) |
| `files:gitstatus` | `files:gitstatus` | `{cwd}` → `{files: [{path, status}], notRepo?}` (porcelain, one line per entry) |
| `files:gitdiff` | `files:gitdiff` | `{cwd, path}` → `{original, modified, binary}` (HEAD vs worktree, NUL sniff → binary) |

- **Chunking**: chunk ceiling derives from the socket `maxHttpBufferSize`
  (default 1 MiB); base64 grows payloads 4/3 — chunk at 512 KiB. A read or
  write larger than the preview/upload threshold (§5) is still allowed, just
  chunked; progress is client-side from `offset`/`size`.
- Base64 on the wire (not UTF-8 text) keeps binary safety in one code path.

### 3.2 Terminal (stream, not request/response)

| Direction | Event | Payload |
| --- | --- | --- |
| browser → daemon | `terminal:start` | `{cwd, cols, rows}` → ack `{pid}`; gated per §2 on **every** start |
| browser → daemon | `terminal:input` | `{data}` — raw keystrokes incl. escape sequences (UTF-8 string) |
| browser → daemon | `terminal:resize` | `{cols, rows}` |
| daemon → browser | `terminal:data` | `data: base64` — PTY output frames |
| daemon → browser | `terminal:exit` | `{exitCode}` then `terminal:ended` |
| browser → daemon | `terminal:close` | the panel/tab closed while the SPA stayed alive — the PTY closes with it (shipped addition) |
| daemon → browser | `terminal:closed` | `{reason: idle / viewer-gone / server-shutdown / machine-offline}` — the visible `[closed: …]` footer (shipped addition) |

The server is a pure router for these (ownership + budget + gate at `start`,
relay afterwards). One PTY per terminal session; a second `start` on a live
session is a typed refusal.

## 4. Server-side session model

- **Workspace session** (file/changes modes): membership room
  `files:<machineId>:<userId>` joined after the gate; every FS relay checks
  membership. Panel close leaves the room. No server-side state beyond the
  room and the coordinator pendings.
- **Terminal session**: a small record (machine, owner, pid, openedAt,
  lastOutputAt) in the realtime service — enough for the budget, the idle
  sweep, and `stop()` teardown; deliberately NOT a chat channel (no
  SERVER-side channel identity, no snapshot entry in v1 — the #139 tab-bar
  presence is a pure client construct over the same terminal:open event).

## 5. Files mode — interaction spec (normative)

This surface is a **redo**: an earlier file-management interaction shipped
uncomfortable and is replaced wholesale. The rules below are requirements,
not suggestions.

### 5.1 Tree

- Lazy: expanding a directory fetches its children only. Refresh is
  per-directory (node-level action), not global.
- Toolbar: refresh, upload, new file, new folder — **every tree action has a
  button; drag-and-drop is an accelerator, never the only path**.
- Inline rename; delete and overwrite are confirmed (`ConfirmDialog`,
  destructive conventions).
- Keyboard operable: arrows to traverse, Enter to open, Delete to act.

### 5.2 Upload — the drop-targeting rules (the headline fix)

- **Valid drop targets are directory nodes and one always-visible drop
  strip** pinned to the panel's top showing "upload to `<current dir>`".
  Nothing else accepts a drop.
- While dragging, the target under the pointer highlights **and renders the
  absolute destination path**. No destination is ever inferred from where
  the pointer happens to land: a drop on empty panel space, a file node, or
  outside a valid target is **rejected with a visible hint** (toast naming
  the valid targets) — never silently uploaded to the tree root or the
  session cwd.
- Folder drops recurse (`webkitGetAsEntry` traversal); each file uploads
  independently with **its own progress row and individual retry on
  failure** — one failed file never blocks or fails the batch.
- Chunked per §3.1; the progress bar is driven by `offset/size`.

### 5.3 Preview / edit / download

- Text ≤ 2 MiB previews inline (mono Well; read-only render, no execution of
  any embedded content). Larger or binary (NUL-sniffed) answers a plain
  "download" affordance — never a frozen pane.
- Text files are editable in a plain textarea with an explicit **Save**
  (dirty marker; Cmd/Ctrl+S binds); save is a confirmed overwrite. No
  editor component in v1 (§9).
- Download streams chunks to a blob client-side.

## 6. Changes mode

- `files:gitstatus` on the session cwd → flat change list, status-colored
  (`--signal` discipline: status is data-mapped, never free color).
- Selecting an entry loads `files:gitdiff` into a read-only, in-house
  diff renderer (line pairs, +/- gutter marks). Binary files show the
  honest "binary" row. Non-repo directory → empty state saying so.
- No git write operations (no stage/commit/push) — this is an observation
  surface; corrections go through the agent or the terminal.

### 6.1 Shipped shape (F3)

- Browser leg is REST like every other panel call:
  `GET /api/machines/:id/files/git-status` and `…/files/git-diff`, both
  behind the same per-request step-up gate. The daemon shells out to the
  machine's `git` (read-only subcommands, 8 s timeout, capped buffers).
- **Repo anchoring**: BOTH ops resolve the repository from the workspace
  root (git walks up parent directories, so the workspace may be a
  subdirectory of the repo) — the same anchor the panel always queries.
  A repo nested in a subdirectory with a non-repo root answers `notRepo`.
- Status is `--porcelain=v1 -z --untracked-files=all`, parsed NUL-safely
  (rename/copy records consume their trailing orig-path record); XY folds
  to ONE display letter — `'??'`→`?`, otherwise the non-space column —
  capped at 1024 rows with an honest `truncated` flag. `notRepo` is a
  VALUE on the reply, never an error.
- The diff request carries a REPO-RELATIVE path (exactly what the status
  list reports); the daemon joins it against the repo top and THEN
  containment-checks against the workspace root — when the workspace is a
  subdirectory of the repo, a repo-side change outside the workspace is a
  typed `escape` refusal (400 `FILES_ESCAPE`), rendered as an honest row.
  The server pre-checks only the root itself (it cannot normalize a
  repo-relative path without knowing the repo top).
- The reply is the two SIDES' full text (HEAD blob via `git show`, empty
  for missing-in-HEAD/unborn-branch; worktree file, empty for deleted) —
  either side over 2 MiB is a typed `too-large` refusal (413), and a NUL
  in either side answers `binary: true` with the contents omitted.
- The in-house renderer (`apps/web/src/lib/diff.ts`): common
  prefix/suffix trim, LCS DP over the middle when ≤ 4 M cells, otherwise
  ONE coarse replace block (bounded, never quadratic); context runs
  longer than 8 lines collapse to 3 + skip-marker + 3; DOM output is
  capped at 4000 rows. Status letters render as flat mapped-ink glyphs
  (the letter itself is one channel, the ink the second — chip surfaces
  stay out), and +/- rows tint via the existing `ok`/`danger` token
  utilities with the mark always printed.

## 7. Terminal mode

- In-browser terminal emulator is an npm dependency, **bundled and
  self-hosted** (zero outbound assets; font is the product's IBM Plex Mono;
  ANSI palette derived from the design tokens, dark well background).
- Wiring: fit-on-mount, `ResizeObserver` with ~100 ms resize throttle,
  input → `terminal:input`, output frames → base64-decode → `write`.
- Exit/ended render a one-line footer (`[exited (code N)]` + a reopen
  button). Reopen = a fresh gated `start`.
- The idle sweep and the budget close terminals with the same visible
  `[closed: idle]` / `[closed: budget]` footer — never a silent blank.

### 7.1 Shipped shape (F4)

- The wire rides the /app and /ctl sockets exactly as §3.2 sketches, plus
  `terminal:close` (browser) and `terminal:closed` (server push) so a
  panel/tab close kills the PTY even while the SPA socket stays alive.
- The gate ladder runs in `TerminalService` on EVERY open: ownership →
  `remoteTerminalEnabled` (machine switch, default off, confirm-first in
  the web UI — same tier as chat) → presence → `terminal` capability →
  step-up (the opener socket's pinned trust cookie satisfies it) → cwd
  containment (`WORKSPACE_INVALID` for outside OR nonexistent — refused,
  never redirected) → per-machine budget (`TERM_MAX_PER_MACHINE`, default
  2). Open/close are logged server-side with cwd and exit code;
  keystrokes are relayed and never recorded.
- Lifetime: idle sweep `TERM_IDLE_TTL_MS` (default 30 min, ON — 0
  disables), viewer-socket death and panel close kill the PTY (no grace),
  server shutdown and machine-offline close with the visible reasons.
- Daemon side: node-pty is an OPTIONAL native dependency — loaded lazily
  at boot, and the `terminal` capability is advertised only when it
  loaded (machine:hello is gated on the load, so the bit always tells the
  truth; a failed native build answers the typed `DAEMON_NO_TERMINAL`
  refusal, never a timeout). The PTY env is the five-key whitelist
  (`TERM`, `COLORTERM` constants; `HOME`, `PATH`, `LANG` copied by value)
  — the daemon env with the machine token is never inherited. The cwd
  goes through the same double containment as every file op.
- Web: `@xterm/xterm` + fit addon bundled (self-hosted, zero outbound
  assets; `--app-font-mono`, surface colors from the well tokens).
  Resize is throttled to 100 ms; a STEP_UP_REQUIRED bounce opens the
  shared step-up dialog and retries once; every terminal state renders a
  visible footer — `[exited (code N)]` with a reopen button (a FRESH
  gated open), or `[closed: idle/viewer gone/…]` — never a silent blank.
- Teardown discipline (test-hardened): each open attempt owns its own
  terminal id; an ack that lands after the view unmounted closes the
  terminal immediately (a disposed run must never leave a live PTY), and
  effect re-runs (reopen, dev double-mount) never close each other's
  terminals.

## 8. i18n and design language

- Mode labels: Files / Changes / Terminal — 文件 / 改动 / 终端. Full en/zh
  pairs; wire values (status letters, event names) stay English in both.
- Everything renders through kit devices (Panel/Well/ConfirmDialog/…); the
  tree is a kit-level primitive if a second consumer appears, until then it
  stays a panel-local component. `data-state` truth for status coloring.

## 9. Non-goals and upgrade paths

- **No SFTP**/full transfer protocol — chunked events suffice for the scale.
- **No in-browser IDE** (heavy editor component) — v1 is textarea + diff
  renderer; an editor upgrade stays possible without protocol changes.
- **No multi-terminal tab bar** (one terminal tab globally in v1) and still
  **no PTY survival across disconnect/refresh** — the #139 tab is a
  CLIENT-side document; the terminal is still not a server-side channel.
  The chat channel machinery (snapshot, viewer grace) remains the
  documented upgrade path if refresh-kills-the-terminal proves annoying.
- **No assistant tools** on these surfaces (§1).
- Machine-scoped browsing outside a chat session (a machine-detail file tab)
  is a possible later entry point; v1 keeps one surface.

## 10. Slicing

1. **F1 — fs read path** ✅ **shipped**: daemon ops (list/stat/read chunked,
   containment + realpath), coordinator, three REST routes, tree + preview +
   download, the per-request gate.
2. **F2 — fs write path** ✅ **shipped**: chunked size-declared uploads
   (atomic temp-sibling commit), mkdir/move/remove, the full §5.2
   interaction spec (drop targeting, per-file progress/retry, folder drops),
   inline rename, confirmed delete, textarea edit with confirmed save.
3. **F3 — changes mode** ✅ **shipped**: gitstatus/gitdiff daemon ops + REST
   routes (repo anchoring at the workspace root, repo-relative diff paths,
   typed escape/too-large/binary answers — §6.1), the in-house diff renderer
   (trim + bounded LCS + context collapse), the Files/Changes tab strip.
4. **F4 — terminal** ✅ **shipped**: optional node-pty + the five-key env
   whitelist, the every-open gate ladder + budget/idle/close lifecycle
   (§7.1), self-hosted xterm with visible state footers, the machine-page
   confirm-first switch, and the packaging check (optionalDependency —
   native-build failure degrades to the typed refusal).

Each slice lands test-complete (unit + gate lifecycle + agent-browser pass);
F4 additionally needs the daemon packaging check for the native pty dep.
