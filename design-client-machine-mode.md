# Client image: machine mode — persistent home, workspace mount, host-uid remap

> **Status:** shipped (issue #118). Evolves the #28 client image: the
> disposable MCP-client box stays as-is, and a `machine` mode turns the same
> image into a persistent machine container. Depends on #117 (the adapter
> store must follow its pins once it lives in a volume).

## 1. Why on this image

A fourth image was rejected: the box flow is unchanged, the audience overlaps
(every machine operator is also a client), and one image keeps the
`docker.yml` lockstep builds as they are. The public box usage (published
ports, `--rm`) and the machine usage (no ports, long-lived, volumes) are
separated by the `machine` argument, not by the repository name.

## 2. The state contract

- `/home/box` is the machine's state: enrollment identity + pinned adapters
  (`~/.hnx`), every agent's home (skills, settings, credentials, **native
  session history** — the platform persists nothing session-shaped), and
  user-level installs (`~/.npm-global`, `~/.local`). Mount a **named
  volume**: an empty volume is seeded from the image's home on first mount
  (docker copy-up), and no host-uid question arises. A bind-mounted home also
  works — the entrypoint restores the shell skeleton into an empty directory
  without clobbering anything present.
- `/workspace` holds project files — a bind mount; the machine's base
  workspace is set to `/workspace`. Agents key sessions by cwd, so a stable
  mount target is part of the contract.
- Everything image-owned (`hnx`, the Inspector) lives under `/usr/local`, so
  an upgrade is `pull` + `recreate` with the same volume. No `VOLUME`
  instruction on purpose: it would discard what a derived image
  (`FROM sinrimin/harness-nexus-client`) writes under `/home/box` at build
  time.

### User-level installs

`NPM_CONFIG_PREFIX=/home/box/.npm-global` (set AFTER the image's global
installs) + `~/.local/bin` on PATH, APPENDED after `/usr/local/bin`: harness
install jobs (`npm install -g`, `daemon/runtime.ts`) land in the home and
survive upgrades, while the image's own `hnx` always wins over a stray copy
in the volume.

### uid

The box user is the base image's `node` (uid/gid 1000) renamed — a fresh
`useradd` had landed on 1001, which cannot write the typical single-user
host's bind-mounted workspace (uid 1000). Hosts with another uid start with
`--user 0 -e HNX_UID=… -e HNX_GID=…` (never 0): the entrypoint remaps `box`
(`-o`, no home move — the home is the volume, not `/home/<name>`), hands the
home over once (only when its owner differs; no per-boot `chown -R` over a
multi-hundred-MB home), and `exec`s back down via
`setpriv --reuid --regid --init-groups`. Verified post-drop: uid/gid moved,
`CapEff` empty. The default run stays non-root and never enters the root
phase.

### PID 1 and pid-keyed state

- PID 1 is **tini**: adapter process trees orphan grandchildren that a node
  PID 1 never reaps (a known ledger-audit hazard, `adapter-ledger.ts`), and
  `docker stop`'s SIGTERM must reach the daemon (measured: stop in 0.2s,
  clean "disconnected (io client disconnect)").
- A container start is a fresh pid namespace: every pid a previous instance
  recorded under `~/.hnx` died with it. Machine mode clears the daemon lock
  and the adapter ledger before anything starts. Counterfactual measured with
  `hnx daemon` passthrough (no reset): a lock naming pid 1 →
  `DAEMON_LOCKED: Another daemon is already running (pid 1)` on every
  restart. An inherited lock could equally name a NEW unrelated process
  (tini is pid 1), and the ledger's boot sweep could then aim at an unrelated
  process group. Precondition: **one container per home volume** (running two
  on one volume is exactly the double-dispatch the lock exists to prevent —
  with the reset it would instead be twice-billed prompts, so the docs state
  the constraint).

## 3. `machine` mode (first match wins)

1. an identity in the volume (`~/.hnx/config.json`) and no
   `HNX_MACHINE_ID` → `hnx daemon`; a still-set `HNX_TOKEN` gets a
   "no longer needed" note.
2. `HNX_MACHINE_ID` set (needs `HNX_SERVER` + `HNX_TOKEN` = the machine
   token) → `hnx daemon --server --token --machine-id` (the web UI's
   Machines → Enroll triple).
3. `HNX_SERVER` + `HNX_TOKEN` (a user PAT) → `hnx enroll --name
   ${HNX_MACHINE_NAME:-$(hostname)}` once, then the daemon. The enrollment
   console output was checked: it prints name/id and "never shown again",
   never the token.
4. neither → guidance + exit 64.

Machine mode also prints a loud warning when `/home/box` is not a mounted
volume (everything vanishes with the container), and skips the box mode
exports (`HOST=0.0.0.0` etc.) — passthrough and box keep them.

## 4. Toolbox

`git`, `openssh-client`, `procps`, `python3` join the image (the baseline
coding agents reach for; measured on the rig box: none of them were there).
Anything heavier belongs in a derived image. Image cost: ~579 MB → ~639 MB —
~10% for the whole machine-container capability on one image.

## 5. Rig findings (2026-11-06, all against a throwaway server)

- First start with a user PAT: enrolled, daemon online, server saw one
  machine row, `baseWorkspace: null` → set via PATCH to `/workspace`,
  workspace listing round-tripped, container `box` wrote into the
  bind-mounted workspace as host-uid 1000 (host dir is `ubuntu`'s).
- Harness install job (`pi`) → `succeeded`, `binPath:
  /home/box/.npm-global/bin/pi`, `pi --version` answers after recreate.
- `docker rm` + run WITHOUT env: same machine id (one row, not two),
  adapters "present, patches already in place" (no reinstall),
  `pi` still on PATH, workspace files intact. `docker restart` (same
  container): same, no lock trouble.
- Box mode unchanged: UI loads via the token URL, connect → `tools/list`
  OK (agent-browser). Found while rigging this: `/mcp?profile=` resolves by
  profile **id** (`registry.profileEntriesFor` → `findById`), so
  `HNX_PROFILE` must carry the id from the web UI — the docs now say so
  (pre-existing #28 subtlety, unchanged behavior).
- Offline caveat: a machine that cannot reach the npm registry right after
  an upgrade stays on npx (the #117 repair needs `npm install`) — the same
  requirement a freshly enrolled machine has. Documented in the #117
  amendment (`design-fast-session-pipeline.md`).

## 6. Out of scope

A docker variant of the web UI's enroll command; removing the Inspector;
non-amd64 images; healthchecks (the server's presence IS the health signal).
