# 08 — SSO / LDAP Read-Only Flow

> How the application consumes the directory and the identity provider without
> ever writing back. Date: 2026-12-31 · zero secrets — fictional labels only.

---

## 1. Core contract — read-only directory access

**The application treats LDAP as strictly read-only.**

| Operation | Allowed | Note |
|---|---|---|
| Bind (service account) | ✅ | search + authentication bind |
| Search / lookup | ✅ | user + group lookups only |
| Add / modify / delete entries | ❌ | never — the directory is owned by LDAP templates |

- LDAP directory state is generated from templates under
  `dev_and_test/docker_containers/ldap/` → output `ldap/generated/`.
- Service accounts live in `ou=services` (search bind only, no write rights).
- Role data: **16 consolidated roles across 6 departments** — the app maps
  group membership to local role rows; the directory remains the source for
  identity, the app DB for permissions.

---

## 2. Authentication flow (webapp)

1. Login form posts credentials → `includes/auth_ldap.php` performs a **bind**
   with the user's DN (read-only).
2. On success the app loads/creates the local user row keyed by `ldap_uid`
   (`auth_source='ldap'`).
3. Local RBAC assigns permissions via role + department permission union.
4. LDAP accounts carry `PassHash='!ldap'` → **no local password fallback**.
5. Break-glass path: local accounts with argon2id hash (`AuthQuelle='lokal'`)
   exist for emergency access only.

---

## 3. Role hierarchy & permission model

| Layer | Design |
|---|---|
| Base roles | `kunde` ⊂ `mitarbeiter` ⊂ `mgmt` |
| Fine-grained RBAC | permission keys via `hat_recht()` + `seiten_recht_map()` (route → permission map, single source of truth) |
| Permission union | effective permissions = direct role permissions ∪ department permissions |
| Directory sync | `auth_source` = local \| ldap; `ldap_uid` links the DB row to the directory |
| Audit | every state change writes an audit entry |

`hat_recht()` short-circuits for role `mgmt`.

---

## 4. Account modes (D6)

| Column | Values | Purpose |
|---|---|---|
| `Benutzer.AccountMode` | prod / dev / sim | separates production identities from dev/test identities |
| `Benutzer.RecordMode` | record classification | demo/sim record marking |

Dev/sim accounts are seeded via `cli/seed_mode_accounts.php` — fictional
passwords only, never production credentials.

---

## 5. Session hardening

- `session_start_secure()` — httponly, SameSite, timeout.
- CSRF token on all POST forms (`csrf_token()` hidden input + `csrf_verify()`).
- Permission denials redirect to login with the `?redirect=` param preserved.

---

## 6. SSO (OIDC via the identity provider)

| Element | Design |
|---|---|
| Provider | authentik — profile `sso` (4 containers: server/worker/db/redis, :9000) |
| Login route | unified login across app modes; SSO hand-off tokens between modes |
| Grouping | `docker compose --profile sso up -d` — independent of Core and Simulation |
| Health check | `admin_sso` probe cached with TTL (5 min) — request path never blocks on network I/O |
| Failure mode | integration flag OFF → password login still works; SSO is optional |

Integration flags resolve: `integrations.json` → env variable → **OFF** (safe default).

---

## 7. Reusable takeaways

1. Treat the directory as **read-only** — identity in LDAP, permissions in the app DB.
2. Keep a coarse role column (compatibility) + a permission-key layer (growth).
3. Map route → permission in ONE place (`seiten_recht_map()`), never in views.
4. Always keep a local break-glass account (argon2id), never a shared password.
5. Cache identity-provider probes — blocking network I/O must never stall a page.

---

## 8. Related docs

- [05_ARCHITECTURE_MAP.md](05_ARCHITECTURE_MAP.md) — §5 identity & access summary
- [03_WORKFLOWS_AND_API_PATTERNS.md](03_WORKFLOWS_AND_API_PATTERNS.md) — §8 auth/RBAC patterns
