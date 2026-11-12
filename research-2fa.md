# Research: 2FA — TOTP login, PAT interplay, and step-up for web terminal / file management

Question (2026-11-12): how do we integrate two-factor authentication, ahead of
adding the two planned interactive extensions over the channel substrate —
**web terminal** (`terminal:*`, 命令行模式) and **channel-based file
management** (`file:*`, 文件管理模式)? `design-phase-8-client.md` already
names web terminal "the highest-risk extension — needs its own per-machine
enable + audit, same posture as remote chat but stricter". This doc is the
option comparison and the proposed shape; no issue is open yet.

Ground truth sources: `packages/server/src/services/auth.ts`,
`plugins/auth.ts`, `infra/jwt.ts`, `infra/crypto.ts`, `config.ts`,
`services/pats.ts`, `services/workspace.ts` (W6), migration list in
`infra/storage/sqlite/migrations.ts` (latest = 34), npm registry checks
(2026-11-12).

## 1. What exists today (the facts any design must build on)

| Fact | Where | Consequence for 2FA |
| --- | --- | --- |
| Login = username + argon2id password → JWT (HS256, 7-day TTL, stateless) | `services/auth.ts` `loginUser`, `infra/jwt.ts` | A second factor slots in BETWEEN password OK and token mint — one place to touch |
| JWT claims = `{ sub, role }`; `verifyAccessToken` REQUIRES a valid `role` | `infra/jwt.ts:40-49` | An MFA ticket signed without `role` can never pass the auth hook — natural isolation for a pending-auth token |
| PATs `hnpat_…`, sha256 at rest, per-request lookup; `marketplace`/`machine-ctl` scopes REST-rejected | `plugins/auth.ts:39-59`, `services/pats.ts` | PATs are non-interactive possession credentials — they cannot do TOTP; policy question §5 |
| `encryptSecret`/`decryptSecret` — AES-GCM, key = `CREDENTIAL_ENCRYPTION_KEY` (falls back to `JWT_SECRET` with a prod warning) | `infra/crypto.ts:71`, `config.ts:181` | The TOTP secret is exactly this class of secret — reuse the mechanism, no new crypto |
| Timing-equalized login (dummy argon2 hash), post-verification-only status reveal | `services/auth.ts:39-92` (#21) | `MFA_REQUIRED` must likewise be revealed only after the password verifies |
| Login route already rate-limited (10/min) | `modules/auth.ts:41` | MFA verify needs its own limiter + a per-user failure lockout (§3) |
| CLI is PAT-only (`--token <pat>`); no password login anywhere in `packages/cli` | `cli/src/index.ts:66` | NO CLI TOTP prompt needed today — the only CLI touch is documentation |
| Directory listing over `/ctl` (`workspace:list`, owner-only, base-workspace-gated) shipped in W6 | `services/workspace.ts` | The seed of file management: its READ side exists; `file:*` adds mutation + events, `terminal:*` adds streams |
| `file:*` / `terminal:*` are "designed for, not scheduled" channel extensions | `design-phase-8-client.md` §Future | Their open/enable paths are the natural step-up enforcement points |
| Self-hosted everything; the product makes no outbound asset requests | AGENTS.md (fonts rule), marketplace-fetch = the only blessed outbound module | QR codes MUST render locally — never an external chart/QR service |

## 2. Method choice

| Method | Verdict | Why |
| --- | --- | --- |
| **TOTP (RFC 6238)** — authenticator apps | **Pick** | Fully offline (secret provisioned once via QR/manual base32), zero recurring cost, zero outbound surface, works with every app (Google/Microsoft Authenticator, 1Password, Aegis…), secrets are small and AES-GCM-able |
| SMS / email OTP | Reject | New outbound surface (violates the "marketplace-fetch is the only outbound module" posture), per-message cost, SIM-swap weakens it — strictly worse than TOTP for a self-hosted product |
| WebAuthn / passkeys | Defer (design for) | Strongest factor and also outbound-free (`@simplewebauthn/server` 14.1.0), but it adds credential management + registration ceremonies + recovery complexity. The step-up ledger (§6) is factor-agnostic — a passkey can slot in later as another `step-up` acceptance |

Library diligence (npm, 2026-11-12):

- **`otpauth` 9.6.0** — pick. Pure TS, single dependency (`@noble/hashes`,
  audited family), actively maintained, ESM-clean, exports
  `TOTP`/`Secret`/`URI` (generate + validate with window, exposes the matched
  `counter` so replay protection is possible). Server-side only, behind the
  service layer.
- `otplib` 13.6.0 — effectively unmaintained since ~2021 (last real fixes),
  pull in `@otplib/core`+`base32-enc` yourself if ever; no reason over otpauth.
- `speakeasy` 2.0.0 — last modified 2022, callback-era API, stale.
- Hand-rolled (`node:crypto` HMAC-SHA1 + base32, ~30 LOC) — viable and honest,
  but the enrollment URI format, drift windows, and SHA-1 truncation edge cases
  are exactly where self-rolled TOTP goes wrong; not worth it when otpauth
  exists.
- **QR**: `uqr` 0.1.3 (zero deps) renders the `otpauth://` URI to an SVG/data-URI
  **client-side** in `apps/web` — the server never generates images, and no
  external service is touched. (`qrcode` 1.5.4 works but drags pngjs/yargs —
  server-side image generation we don't need.)

## 3. Data model (migration 35)

`users` gains four 1:1 columns (attributes of the user, no independent
lifecycle — they belong on the row, not in a new repo/table):

```sql
ALTER TABLE users ADD COLUMN totp_secret       TEXT;    -- AES-GCM via encryptSecret, NULL = not enrolled
ALTER TABLE users ADD COLUMN totp_pending      TEXT;    -- AES-GCM; enroll-in-progress secret (§4)
ALTER TABLE users ADD COLUMN totp_enabled_at   TEXT;    -- NULL = off; the single enable flag
ALTER TABLE users ADD COLUMN totp_last_step    INTEGER; -- last accepted timestep (replay guard, RFC 6238 §5.2)
ALTER TABLE users ADD COLUMN strong_auth_at    TEXT;    -- step-up ledger timestamp (§6)
```

Recovery codes: a NEW table `mfa_recovery_codes` — NOT a reuse of
`personal_access_tokens`. They are sha256-at-rest single-use rows (PAT shape),
but reusing the tokens table would (a) pollute the user-visible Tokens page,
(b) muddy the PAT lifecycle (prefix/name/expiry semantics). Clear over clever:

```sql
CREATE TABLE mfa_recovery_codes (
  id         TEXT PRIMARY KEY,
  user_id    TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  code_hash  TEXT NOT NULL UNIQUE,
  used_at    TEXT,              -- NULL = live; set = burned (keep the row for audit)
  created_at TEXT NOT NULL
);
```

- Codes: 10 × `hnrec_<base32-ish>` generated like PATs (`infra/crypto.ts`),
  shown/downloaded ONCE at enable, verified by the same sha256 lookup, burned
  by setting `used_at`. Each code is single-use; TOTP verify accepts a
  recovery code as an alternative (standard lockout recovery).
- Encryption key: reuse `CREDENTIAL_ENCRYPTION_KEY` (it exists for exactly
  this class of at-rest secret; rotating it re-encrypts credentials and TOTP
  secrets together). A distinct `MFA_ENCRYPTION_KEY` buys nothing — noted as
  an open question only if rotation independence is ever wanted.
- Core domain: `User` gains the nullable fields (they ride the existing
  `UserRepository`); a small `MfaRepository` (or methods on the users repo)
  covers recovery-code rows — decision for the design doc, leaning
  users-repo methods to avoid a sixth repository for one table.

## 4. Login flow — two-step challenge

One request shape change, minimal client surgery:

1. `POST /api/auth/login` — unchanged input. After the password verifies
   (and only then, #21): if `totp_enabled_at` is set, return
   `200 { mfaRequired: true, mfaTicket }` — NO token. `mfaTicket` is a JWT
   signed with the same secret but claims `{ sub, typ: 'mfa-ticket' }`,
   5-minute TTL, no `role` claim — it cannot pass `verifyAccessToken`, so the
   auth hook treats it as anonymous everywhere except the one endpoint that
   expects it.
2. `POST /api/auth/mfa/verify` `{ ticket, code }` — verify TOTP (window ±1,
   reject timesteps ≤ `totp_last_step`, then persist the new step) or match +
   burn a recovery code. Success → the normal `{ token, user }` reply (same
   `AuthResult`), and stamp `strong_auth_at` (a TOTP login IS strong auth, §6).
3. Failure handling: route-level rate limit (10/min like login) PLUS a
   per-user in-memory counter — 5 failures → 15-minute lockout of MFA verify
   for that user. Single-instance posture matches the SQLite default; if the
   server ever goes multi-instance this moves to the DB (noted, not built).

Anti-enumeration stays intact: unknown username / wrong password →
`INVALID_CREDENTIALS` exactly as today; `MFA_REQUIRED` is post-verification
information, same tier as `ACCOUNT_DISABLED`.

## 5. PAT interplay — the policy decision

PATs (api/marketplace/machine-ctl) are non-interactive possession
credentials; TOTP cannot apply to their use. Options:

| Option | Shape | Assessment |
| --- | --- | --- |
| A — login-only 2FA | 2FA gates the interactive login; PATs untouched | Zero breakage; the trust chain is "an authenticated session minted this PAT". **v1 pick** |
| B — GitHub-2023 model | PAT creation requires a TOTP-enrolled account | Strongest, but hard-codes a policy self-hosted single-admin instances don't want (and existing PATs would predate it anyway) |
| C — instance setting | `SystemSettings.requireMfa` — admin forces enrollment at next login | The flexible version of B; one more settings field + one more gate. Deferred knob, not v1 |

The load-bearing control for the NEW features is step-up (§6), not PAT
policy: a leaked JWT (7-day TTL!) or PAT still cannot open a terminal without
passing step-up. 2FA-on-login is baseline account hygiene; step-up is what
protects the RCE-grade surface. Recommendation: **A now; C available later;
B never hard-coded.**

## 6. Step-up ("sudo mode") — the terminal / file-management gate

A recent-strong-verification requirement at the moment of first use,
independent of how old the session is:

- **Ledger**: `users.strong_auth_at` (DB, survives restarts). Stamped by (a)
  a login that completed TOTP, (b) `POST /api/auth/step-up`.
- **`POST /api/auth/step-up`** `{ password?, code? }` — accepts the TOTP code
  (or a recovery code) when enrolled; the PASSWORD when not enrolled (a
  stolen session token still lacks it). Enrolled accounts may NOT step up
  with password alone — the stronger factor is required for the RCE-grade
  surface. Reply `{ strongUntil }`.
- **Window**: 15 minutes (env `STEP_UP_TTL_MS`, default 900000).
- **Enforcement points** (services are the authorization point, #53 — the
  check belongs in the service, the typed error at the boundary):
  - `terminal:*` — ANY open (room join on `/app`): refuse the join with a
    typed `STEP_UP_REQUIRED` event so the web prompts inline and retries after
    `step-up`; PLUS the per-machine enable flag + audit the phase-8 doc
    already demands.
  - `file:*` — mutations (write/rename/delete) require step-up; read/browsing
    rides normal auth (the W6 listing already ships owner-gated).
  - Machine enrollment (`POST /api/machines` → enroll token) is a natural
    third checkpoint (it mints a machine-ctl capability) — open question §9.
- This is factor-agnostic: today password/TOTP, later passkey
  (`@simplewebauthn/server`) — the ledger and gates don't change.

## 7. API surface sketch

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| POST | `/api/auth/login` | public | MAY return `{ mfaRequired: true, mfaTicket }` instead of a token |
| POST | `/api/auth/mfa/verify` | public (ticket) | `{ ticket, code }` → `{ token, user }`; rate-limited + per-user lockout |
| POST | `/api/auth/mfa/enroll` | auth | → `{ secret (base32), otpauthUri }`; stores `totp_pending` |
| POST | `/api/auth/mfa/enable` | auth | `{ code }` verifies against pending → enabled + returns 10 recovery codes ONCE |
| POST | `/api/auth/mfa/disable` | auth | `{ code }` (or `{ password }` if unenrollable — lost device) |
| POST | `/api/auth/step-up` | auth | `{ password? , code? }` → `{ strongUntil }` |
| DELETE | `/api/users/:id/mfa` | admin | lockout recovery: clears TOTP + recovery codes; audit-logged |
| GET | `/api/auth/me` | auth | `publicUser` gains `mfaEnrolled` (the UI needs the flag) |

Shared zod schemas for all bodies (`packages/shared`); SDK methods ride along;
`smoke.mjs` extended with the full enroll → logout → two-step login → recovery
code path.

## 8. Web UI (Signal constraints)

- **Login.tsx**: step two appears on `mfaRequired` — a single 6-8 digit code
  input, `autoComplete="one-time-code"`, `inputMode="numeric"`,
  `spellCheck={false}` (form-hygiene rules), mono digits, Enter submits; the
  "use a recovery code" toggle switches to a full-width code field.
- **Settings.tsx — Security card** (or the Tokens page's sibling section):
  enroll wizard = `uqr` QR (local SVG, no external anything) + manual base32
  reveal + verify code → backup codes shown ONCE with a download button →
  enrolled state (Lamp, enabled date, Disable with ConfirmDialog requiring a
  code). Admin's Users page gains a reset-2FA row action (admin-only).
- **StepUpDialog**: one shared dialog component; triggered centrally on
  `403 STEP_UP_REQUIRED` (API wrapper retry) and the socket's typed refusal;
  never a per-page bespoke prompt.
- i18n: full en/zh pairs in `src/i18n/strings/` (login + settings namespaces);
  codes/URIs stay mono/English per the wire-value rule.

## 9. Open questions (for the design-discussion issue)

1. PAT policy: adopt Option A (recommended) or gate PAT creation on
   enrollment from day one?
2. Step-up at machine enrollment (enroll-token minting) now, or only with
   terminal/file-management?
3. `SystemSettings.requireMfa` knob in v1 or deferred?
4. Recovery-code count (10 proposed) and whether admin reset should require
   an explicit reason string for the audit entry.
5. Recovery-code storage: dedicated table (proposed) vs riding the tokens
   table with a scope tag (rejected for UI pollution — confirm).
6. Should TOTP enrollment invalidate EXISTING JWTs? (Cannot today — stateless
   tokens, no denylist. GitHub behaves the same; accepted risk unless a
   `tokenVersion` column is wanted.)

## 10. Suggested slicing

- **S1 — server** (one issue): migration 35 + core fields + auth-service TOTP
  (login two-step, enroll/enable/disable, recovery codes, step-up endpoint) +
  shared schemas + routes + sdk methods + service tests + smoke. CLI untouched
  (PAT-only).
- **S2 — web** (same issue or a fast-follow): login step two + Settings
  security card + StepUpDialog + i18n + agent-browser acceptance pass.
- **S3 — gates** (rides the terminal / file-management issues): wire
  `STEP_UP_REQUIRED` into their open paths; per-machine enable flags land with
  terminal itself per the phase-8 posture.

Effort feel: S1+S2 is a mid-size issue — smaller than #92 (delegated
approvals), comparable to a W-wave slice; no daemon involvement at all until
terminal/file-management themselves ship.
