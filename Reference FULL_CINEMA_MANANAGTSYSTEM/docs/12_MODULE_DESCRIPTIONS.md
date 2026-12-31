# 12 — Module Descriptions (Finalized Catalogue)

> Description-only catalogue of the finalized module landscape — no code dumps.
> Date: 2026-12-31.

---

## 1. Domain libraries

| Module | Responsibility |
|---|---|
| `gastronomy.php` | menu plans, dining tables, table reservations, holiday rules |
| `bar.php` | bar drinks, preorders, tip pool |
| `payroll_rules.php` | payroll export rules — surcharges, cost centers (prod-only) |
| `talk_client.php` | Talk integration client (turn server) |
| `mgmt_ai.php` | management AI helpers (assistant bridge) |
| `env_banner.php` | environment banner (dev/test indicator) |

---

## 2. Booking & commerce modules

| Module | Responsibility |
|---|---|
| `seats_lock.php` | TTL seat holds (`Sitzsperre`) — race-safe allocation, UNIQUE guard |
| `pricing_rules.php` | dynamic pricing engine — rule rows (`Preisregel`), one pricing function |
| `loyalty.php` | append-only points ledger (`TreuePunkte`) + cached balance |
| `qr_ticket.php` | signed QR e-ticket payload — HMAC over booking facts |
| `webhooks.php` | outbound webhook queue + retry/backoff + HMAC signature + logs |

---

## 3. Admin shell & navigation

| Module | Responsibility |
|---|---|
| `admin_panel_shell.php` | admin layout wrapper (two-tier mega-menu host) |
| `mgmt_meganav.php` | mega-menu registry — 8 top-level categories, RBAC-filtered via `seiten_recht_map()` |
| tabbed overflow | largest category collapses into 4 tabs (`role="tablist"`, `aria-selected`, `[hidden]` panels, deep-link `&mmtab=`) |
| mode-aware widgets | public chat widget suppressed in the admin container (zero 404 poll noise) |

---

## 4. Integration clients

| Client | Contract |
|---|---|
| `ldap_client` | directory lookup — read-only (bind + search only) |
| `nextcloud_client` | files/groupware integration |
| `mail` | provider abstraction — outbox queue driven |
| `payments` | payment provider abstraction — simulation / live mode switch |
| `llm_bridge` | OpenAI-compatible HTTP bridge — DB-first config |
| `image_bridge` | AI image generation bridge |
| `integration_orchestrator` + `includes/sync/` | multi-instance sync hub — registry + sync log tables |

**Uniform contract:** every client returns `['ok'=>bool,'data'=>mixed,'error'=>string]`,
never throws, timeout ≤ 3 s; callers guard with `integration_guard()`.

---

## 5. API layer

| Piece | Responsibility |
|---|---|
| `app/api/index.php` | REST API v1 router — `X-API-Token` header only, rate limit 300 req/min/IP, brute-force lockout, error envelope |
| `app/api/internal.php` | internal service API (app-mode split) |
| `endpoints_a.php` / `endpoints_b.php` | split API dispatcher (endpoint groups) |
| `openapi.yaml` | v1 current spec; v2 target spec kept alongside |
| internal contract | `cinehaus-internal-api-v1.yaml` |

---

## 6. Simulation bundles — 10 containers (profile `sim`)

| Bundle | Domain cohesion |
|---|---|
| `sim-bundle-hardware` | cinema control, screen masking, 3D rig, VIP seating, projector thermals, hall CCTV |
| `sim-bundle-pos` | TSE printer, POS hardware, customer display, tip jar, cash recycler, POS simulator |
| `sim-bundle-gate` | NFC tap, gate turnstile, wallet pass |
| `sim-bundle-chaos` | webhook race, overflow trigger, chaos engine, split brain |
| `sim-bundle-foyer` | signage, trailer stream, PA intercom, captive WiFi, concessions IoT, dispenser |
| `sim-bundle-a11y` | accessibility sims (screenreader, contrast stress) |
| `sim-bundle-data` | SEPA bank, DATEV validator, DSFinV-K validator, ticket bot, floor staff, year timelapse |
| `sim-bundle-transit` | map/transit simulation (:9034) |
| `sim-bundle-payment` | payment-terminal simulation |
| `sim-bundle-mail` | mail simulation |

- Uniform contract per sim: `GET /health`, `GET /state`, `POST /event`, `POST /reset`.
- One process per bundle runs all member sims in parallel (thread-per-sim pool +
  shared registry; path routing `/s/<name>/...`, legacy root aliases kept).

---

## 7. Pluggable module contract

| Element | Design |
|---|---|
| Manifest | `module.json` per extension module |
| Scaffold | `_module_template/` copy source |
| Runtime toggle | DB `modules.is_active` flag — enable/disable without deploy |
| Rule | core is fixed; extensions plug in via the contract, never fork the core |

---

## 8. Related docs

- [05_ARCHITECTURE_MAP.md](05_ARCHITECTURE_MAP.md) — architecture map
- [09_DIRECTORY_STRUCTURE.md](09_DIRECTORY_STRUCTURE.md) — module file locations
- [03_WORKFLOWS_AND_API_PATTERNS.md](03_WORKFLOWS_AND_API_PATTERNS.md) — workflow patterns
