# 05 — Architecture Map (Finalized State)

> Consolidated architecture map of the reference system at the finalized state:
> **34 containers — 7 Core · 17 Management · 10 Simulation bundles** · clean
> `core/` / `modules/` / `views/` separation · zero legacy helper scripts.
> Date: 2026-12-31 · Pure architecture — zero source code, zero secrets.

---

## 1. Stack (as built)

| Layer | Choice | Hard rule |
|---|---|---|
| Runtime | PHP 8.5, Apache mod_php (`pdo_mysql`, `ldap`, `intl`) | no framework, no Composer, no build step |
| Database | MariaDB 11.4 — `cinemagsys`, app user DML-only | schema changes only via root import |
| Frontend | server-rendered PHP + vanilla JS/CSS (`ch-*` design system, `tokens.css`) | no CDN, assets local |
| AI | OpenAI-compatible HTTP, DB-first config, env fallback | **no AI container** |
| Tooling | Python 3.11+ stdlib + `customtkinter`; Python ContainerControl GUI | no pip dependencies |
| Orchestration | Docker Compose dev stack — 3 independently startable groups | compose only — strict lifecycle |
| i18n | `__t('Deutsch','English')` — DE default, EN secondary | see governance doc |

---

## 2. Layers & entry points

| Entry | Path | Responsibility |
|---|---|---|
| Web | `app/index.php` | security headers → session → i18n switch → enum route dispatch (+ legacy alias map) — 96 enum route cases |
| Pages | `app/pages/*.php` | route entry files; MVC split: thin delegators to `app/controllers/` (logic) + `app/views/` (output) |
| REST API | `app/api/index.php`, `app/api/internal.php` | own router, `X-API-Token`, rate limit 300 req/min/IP, brute-force lockout · internal service API |
| API spec | `app/api/openapi.yaml` | v1 current, v2 target · internal contract |
| CLI | `dev_and_test/tes_seed/*.php` | seeds (`seed_all.php`), backups, `webhook_cron`, `gdpr_delete`, `iam_sync`, `seed_mode_accounts` |
| Generators | `app/tools/*` | posters/trailers, icons, content/AI images, gallery art, extra posters |
| ContainerControl | `dev_and_test/cinema_containercontrol_py/` | Python desktop GUI — compose lifecycle, shared registry v2 |
| Tests | `dev_and_test/tests/*` | `smoke.sh`, `api_smoke.php`, `e2e_*`, `rbac_matrix.csv`, `quality_gate.sh` |
| Admin shell | `app/includes/admin_panel_shell.php` + `mgmt_meganav.php` | two-tier mega-menu (8 categories); RBAC gates from `seiten_recht_map()` |

---

## 3. Request flow (web)

```mermaid
flowchart LR
  B["Browser ?seite=route"] --> I["app/index.php"]
  I --> S["security headers, session, i18n"]
  S --> R{"enum Seite + alias map"}
  R --> P["app/pages/<route>.php"]
  P --> C["controllers/ + views/ (MVC)"]
  P --> D[("db.php pdo() → MariaDB")]
  P --> F{"integration_enabled()"}
  F -->|"on"| X["LDAP · Nextcloud · mail · payment · LLM · ERP"]
```

- Protected page: `requireRolle('mgmt')` | `requireRecht('<key>')` → `header.php` → logic → `footer.php`.
- State change: `csrf_verify()` → `pdo()` transaction → `audit('aktion','objekt','detail')`.
- A switched-off or failing integration never breaks a core page.
- `$panelAktiv` is set by the router before any admin shell include.

---

## 4. Integration contract

| Flag source (first hit wins) | Used by |
|---|---|
| `dev_and_test/docker_containers/integrations.json` | dev stack, written by the Control Center |
| `CINEHAUS_INTEGRATION_<NAME>` = `0` / `1` | prod / LAMP without GUI |
| default `false` | safe core-only mode |

- Guard every call with `integration_guard('<name>')`; OFF = no network call at all.
- Clients (`ldap_client`, `nextcloud_client`, `mail`, `payments`, `llm_bridge`, `image_bridge`, `integration_orchestrator` + `includes/sync/`) return `['ok'=>bool,'data'=>mixed,'error'=>string]`, never throw, timeout ≤ 3 s.
- The admin DB switch is AND-ed with the flag.

---

## 5. Identity & access

| Part | Location | Note |
|---|---|---|
| LDAP | `dev_and_test/docker_containers/ldap/` | templates → `ldap/generated/`; service accounts in `ou=services`; 16 consolidated roles across 6 departments |
| Webapp auth | `includes/auth.php`, `includes/auth_ldap.php` | roles `kunde` ⊂ `mitarbeiter` ⊂ `mgmt`; RBAC via `hat_recht()` + `seiten_recht_map()`; permission union (Department/DepartmentRecht) |
| Account modes | `Benutzer.AccountMode` + `RecordMode` (D6) | dev/sim accounts via `cli/seed_mode_accounts.php` |
| Break-glass | local argon2id hash (`AuthQuelle='lokal'`) | LDAP accounts use `PassHash='!ldap'`, no local fallback |
| Session | `session_start_secure()` | httponly, SameSite, timeout |

---

## 6. Data model — 89 tables, one file

| Group | Tables (selection) |
|---|---|
| Program | `Film`, `Saal`, `Platz`, `Sitzklasse`, `Auffuehrung`, `Special` |
| Booking | `Reservierung`, `Res_position`, `Res_beinh_Platz`, `Gutschein`, `Snack` |
| People & roles | `Benutzer`, `LoginVersuch`, `Mitarbeiter`, `PersonalRolle`, `RolleRecht`, `MitarbeiterRolle` |
| Money | `Zahlung`, `Rechnung`, `MitgliedAbo`, `MailOutbox` |
| Realtime & SaaS | `Sitzsperre` (seat holds), `Preisregel` (dynamic pricing), `TreuePunkte` (loyalty) |
| Gastronomy | `MenuItem`, `MenuPlan`, `DiningTable`, `TableReservation`, `BarDrink`, `BarPreorder`, `Holiday`, `TipPool`, `OpsZone` |
| System | `Konfiguration`, `AenderungsLog`, `ApiZugriff`, `Webhook`, `WebhookLog` |

Source of truth: `app/sql/cinehausdb.sql` (idempotent, guarded `ALTER`s via `information_schema`).

---

## 7. Clean directory separation — core / modules / views

| Layer | Contains | Boundary rule |
|---|---|---|
| `app/core/` | shared infrastructure — router dispatch (`core/router/dispatch.php`), UI page-anatomy components (`page_anatomy.php`, `ch_toast.php`, `ch_skeleton.php`, `ch_table_nav.php`), shared utilities | no domain logic; imported by everything, imports nothing domain-specific |
| `app/modules/` | domain logic — booking, pricing, loyalty, tickets, webhooks, auth/RBAC, integrations | no HTML output; no direct template rendering |
| `app/views/` | `ch-*` output partials | no SQL; receives prepared data only |

Zero legacy helper scripts remain; public visual assets are clean (no placeholder junk).

---

## 8. Container groups — 34 services (registry v2)

| Group | # | Gating | Services |
|---|---|---|---|
| **Core** | 7 | `profile: null` + `core_preset: true` → starts without any profile | db · core-api :8097 · public-web :8081 · admin-suite :8098 · pos-kiosk :8099 · cinema-control :8100 · kiosk-display :8101 |
| **Management** | 17 | profile-gated (only started when its profile is enabled) | `sso` (authentik-server/-worker/-db/-redis) · `nextcloud` (nextcloud, nextcloud-db, redis) · `erp` (erp-db, dolibarr, invoice-ninja) · `identity` (ldap, lam) · `office` (collabora) · `tools` (phpmyadmin) · `mail` (stalwart-mail) · `talk` (talk-turn) · `sim-bus` (mqtt) |
| **Simulation** | 10 | `profile: sim`, `stack: sim`, no dependencies | sim-bundle-hardware · -pos · -gate · -chaos · -foyer · -a11y · -data · -transit · -payment · -mail |

- A Core start emits zero `--profile` flags → Management/Simulation can never be dragged in.
- Dependencies are auto-implied inside groups (`effective()` state model + compose `depends_on`).
- Simulation bundles join the external integration network (`cinemagsys_integration`), independent of Core and Management.

---

## 9. Related docs

- [01_SYSTEM_AND_TECH_STACK.md](01_SYSTEM_AND_TECH_STACK.md) — full stack, container matrix, simulation budget
- [06_PORT_TABLE.md](06_PORT_TABLE.md) — finalized port table
- [07_TECH_STACK_PROFILE.md](07_TECH_STACK_PROFILE.md) — tech-stack profile
- [09_DIRECTORY_STRUCTURE.md](09_DIRECTORY_STRUCTURE.md) — finalized directory layout
