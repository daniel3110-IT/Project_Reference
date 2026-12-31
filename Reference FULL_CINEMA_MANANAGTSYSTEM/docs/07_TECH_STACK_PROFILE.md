# 07 — Tech Stack Profile (Finalized State)

> One-screen technology profile of the reference system at the finalized state.
> Measured facts only — no aspirations. Date: 2026-12-31.

---

## 1. Runtime

| Item | Value |
|---|---|
| Language | PHP 8.5 (`declare(strict_types=1)` everywhere) |
| Web server | Apache 2.4 + `mod_php` |
| PHP extensions | `pdo_mysql`, `ldap`, `intl` |
| Framework | **none** — no framework, no Composer, no build step |
| Front controller | `app/index.php` — backed enum `Seite` route dispatch (96 enum route cases) + legacy alias map |

---

## 2. Database

| Item | Value |
|---|---|
| Engine | MariaDB 11.4 |
| Database | `cinemagsys` |
| App user | `cinehaus_app` — **DML-only** (no DDL) |
| Schema source | `app/sql/cinehausdb.sql` — ONE idempotent file, 89 tables, guarded `ALTER`s via `information_schema` |
| Schema changes | root import only |
| Concurrency safety | UNIQUE constraints (e.g. seat holds), never application timing |

---

## 3. Frontend

| Item | Value |
|---|---|
| Rendering | server-rendered PHP templates |
| Design system | `ch-*` class system, `tokens.css` (CSS custom properties), `cinehouse.css` |
| JS | vanilla ES modules |
| CDN / bundler | **none** — all assets local |
| Bilingual | `__t('Deutsch','English')` — DE default, EN secondary |

---

## 4. AI integration

| Item | Value |
|---|---|
| Protocol | OpenAI-compatible HTTP |
| Config | DB-first configuration, env fallback |
| Container | **no AI container** — services attach dynamically |
| Bridges | `llm_bridge`, `image_bridge`, `mgmt_ai` |

---

## 5. Tooling

| Item | Value |
|---|---|
| Scripting | Python 3.11+ stdlib + `customtkinter` (no pip dependencies) |
| ContainerControl | `dev_and_test/cinema_containercontrol_py/` — Python desktop GUI, compose lifecycle, shared registry v2 |
| AI toolbox | `docs/toolbox/ai_toolbox/` — CLI + CustomTkinter studio GUI (`gui_app.py`) |
| Tests | `dev_and_test/tests/*` — `smoke.sh`, `api_smoke.php`, e2e, `rbac_matrix.csv`, `quality_gate.sh` |

---

## 6. Orchestration

| Item | Value |
|---|---|
| Engine | Docker + Docker Compose (dev stack + prod compose) |
| Container inventory | **34 services** — 7 Core · 17 Management · 10 Simulation bundles (registry v2) |
| Grouping | three independently startable groups; Core carries `profile: null` + `core_preset: true` |
| Simulation budget | ≤ 15 simulation containers — currently 10 bundles (functional cohesion) |
| Networks | internal core network · edge bridge · external integration network (`cinemagsys_integration`) |

---

## 7. Explicit non-goals

- no framework, no Composer, no npm/bundler, no CDN
- no external mail SaaS (self-hosted mail in dev stack)
- no local AI containers inside the dev stack
- no migration framework (single idempotent schema file)
- no 16th simulation container (budget rule)

---

## 8. Related docs

- [05_ARCHITECTURE_MAP.md](05_ARCHITECTURE_MAP.md) — architecture map
- [06_PORT_TABLE.md](06_PORT_TABLE.md) — port table
- [01_SYSTEM_AND_TECH_STACK.md](01_SYSTEM_AND_TECH_STACK.md) — detailed system & stack blueprint
