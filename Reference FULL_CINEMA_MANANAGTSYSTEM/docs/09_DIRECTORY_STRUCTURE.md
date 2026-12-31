# 09 — Directory Structure (Finalized Layout)

> Clean finalized layout: `core/` / `modules/` / `views/` separation, zero legacy
> helper scripts, clean public visual assets. Date: 2026-12-31.

---

## 1. Application root — `app/`

```
app/
├── index.php            # front controller — enum route dispatch + alias map
├── db.php               # PDO factory
├── config.php           # .env loader + config array (no secrets in code)
├── healthz.php          # health endpoint
├── api/                 # REST API router + internal service API + openapi.yaml
│                        #   endpoints split: endpoints_a.php / endpoints_b.php
├── assets/              # runtime CSS/JS/img (ch-* design system, tokens.css)
├── backups/             # CLI backups output
├── cache/               # cache files
├── cli/                 # ops + seed CLI entry points (seed_mode_accounts.php, …)
├── contracts/           # versioned contract definitions
├── controllers/         # business logic per route (CSRF, audit, dispatch)
├── core/                # SHARED INFRASTRUCTURE (see §2)
├── includes/            # shared helpers + integration clients + admin shell
├── knowledge/           # in-app knowledge data
├── maps/                # map/floor-plan data
├── media/               # media pools (posters, ads, mascots, runtime assets)
├── modules/             # DOMAIN LOGIC (see §2)
├── pages/               # thin route entry files → controllers + views
├── receipts/            # generated receipts (runtime)
├── sql/                 # cinehausdb.sql — ONE idempotent schema file
├── tools/               # asset/SQL generators (posters, icons, content images)
└── views/               # ch-* OUTPUT PARTIALS (see §2)
```

---

## 2. The three-layer separation (binding)

| Layer | Contains | Boundary rule |
|---|---|---|
| `app/core/` | shared infrastructure — `core/router/dispatch.php` (404 handling), UI page anatomy (`page_anatomy.php`), shared UI components (`ch_toast.php`, `ch_skeleton.php`, `ch_table_nav.php`), shared utilities | NO domain logic; imported everywhere, imports nothing domain-specific |
| `app/modules/` | domain logic — booking, pricing, loyalty, tickets, webhooks, auth/RBAC, integrations | NO HTML output; NO direct template rendering |
| `app/views/` | `ch-*` output partials, admin view partials (`admin_system/*`, `admin_films_*`, …) | NO SQL; receives prepared data only |

---

## 3. Dev/test tree — `dev_and_test/`

```
dev_and_test/
├── docker_containers/       # full dev stack compose + profiles + overlays
│                            #   docker-compose.yml, .sim-bundles.yml, .labels.yml
│                            #   ldap/, authentik/, nextcloud/, mosquitto/, …
├── cinema_containercontrol_py/   # Python desktop Control GUI + registry v2 (34 services)
├── demo_data/               # ALL demo/seed data (sql/, openldap/, config/, assets/, media/)
├── e2e/                     # pytest e2e suite
├── seed_cli.py              # demo-data seeding CLI (module/profile selection)
├── services/                # shared simulation base server
├── simulations/             # ephemeral host mocks + controller script
├── sync_demo_media.py       # one-way media mirror → demo_data/media/
├── tes_seed/                # PHP seeds (seed_all.php, backups, webhook_cron, …)
├── tests/                   # smoke.sh, api_smoke.php, e2e_*, rbac_matrix.csv, quality_gate.sh
├── tools_dev/               # code audit, stack model, dev helpers
├── bin/                     # stack.sh + helper entrypoints
├── credentials/             # dev/test credential files (fictional only)
└── README.md
```

**Rules:** all non-production assets live under `dev_and_test/`; production code
stays in `app/` only; demo data is encapsulated in `demo_data/`; media sync is
one-way (app → demo_data, never reverse).

---

## 4. Documentation tree — `docs/`

```
docs/
├── README.md                # master documentation index
├── PROJECT_CHARTER.md       # project charter
├── architecture/            # as-built architecture + knowledge modules + ADRs
├── AUDIT/                   # reusable audit & screenshot playbook suite
├── toolbox/                 # generators + ai_toolbox (CLI + GUI studio)
├── project_planning/        # active project hub (topics, requirements, roadmaps)
├── guides/                  # setup / operations runbooks
├── completed/               # completed feature docs (lifecycle archive)
├── planning/ · features/ · processes/ · design/   # active lifecycle folders
├── interactive_map/         # interactive 2D SVG map docs
├── reference/               # reference tables (status history, openapi)
├── templates/               # reusable doc templates
└── archive/                 # historical, non-binding
```

Root rule: **≤ 2 `.md` files per root** — details live in subfolders.

---

## 5. Cleanup state (finalized)

| Item | State |
|---|---|
| Legacy helper scripts | **ZERO** — all one-off helper scripts removed |
| Public visual assets | **clean** — no placeholder junk, real generated assets only |
| Old legacy assets directory | **REMOVED** — no references remain anywhere |
| Old folder-name typos | **NONE** — exact name `FULL_CINEMA_MANANAGTSYSTEM` everywhere |

---

## 6. Related docs

- [05_ARCHITECTURE_MAP.md](05_ARCHITECTURE_MAP.md) — §7 core/modules/views rules
- [01_SYSTEM_AND_TECH_STACK.md](01_SYSTEM_AND_TECH_STACK.md) — stack + container matrix
