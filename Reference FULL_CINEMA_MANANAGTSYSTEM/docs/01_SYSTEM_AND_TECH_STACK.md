# 01 — System & Tech Stack (Reference Blueprint)

> Standalone architectural reference derived from a real cinema-management
> platform. Pure architectural knowledge — zero source code, zero secrets.
> Baseline: Rev. 85–112 era · Date: 2026-12-29

---

## 1. System Purpose & Architectural Style

**Domain:** Cinema operations platform — public cinema website with online seat
booking, a point-of-sale (box office) workspace, a management/administration
suite, and a simulation fleet for development and testing.

**Architectural style:**

| Aspect | Choice |
|---|---|
| Application shape | **Modular monolith** (single deployable) with an optional 5-way app-mode split |
| Routing | **Front controller** — every request enters via one entry file; route = query parameter backed by a route enum + legacy alias map |
| Internal layering | **MVC split**: thin route entry files → controllers (logic) → views (output) |
| API style | **REST API v1** with its own router inside the same codebase; token auth; OpenAPI spec kept in sync |
| Infrastructure | **Docker Compose** for dev/test stacks; profiles separate core from optional services |
| Multi-mode | One codebase deployable in several **app modes** (public site, management, POS kiosk, control center, core API) behind one shared API contract |
| Frontend | Server-rendered templates + a custom CSS design system + vanilla ES modules — **no bundler, no CDN** |

**Design philosophy (reusable):** zero external dependencies in the runtime
(no framework, no package manager, no build step), strict separation of
concerns (presentation ↔ domain logic ↔ persistence), and every external
integration is switchable via feature flags with a safe OFF default.

---

## 2. Full Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| Language | PHP ≥ 8.5 (strict types) | Native PDO for new DB code; legacy mysqli shim isolated |
| Database | MariaDB 11.4 | Single idempotent schema file; app DB user is **DML-only** (no DDL) — schema changes via root import only |
| Web server | Apache 2.4 + `mod_php` | Loopback-only published ports in dev |
| Frontend | Custom `ch-*` design system (CSS tokens), vanilla ES modules | No bundler, no CDN, no framework |
| API | REST API v1 — own router, token header auth, rate limiting (300 req/min/IP), error envelope, OpenAPI spec | 23 endpoints at baseline |
| Auth / RBAC | Role hierarchy `customer ⊂ staff ⊂ management` + fine-grained permission keys (`has_permission()` / `require_permission()`) | Permission union across departments |
| i18n | German default, DE/EN switch; bilingual admin UI via translation helper | Bilingual content pairs for knowledge/news |
| Dev tooling | Rust desktop GUI (eframe/egui + tokio) for container control; Python CLI tools (stdlib + customtkinter); Bash test scripts; pytest e2e suite | Standalone GUI reads a shared container registry (v2) |
| AI tooling | Python CLI "AI media toolbox": 5 image providers, aspect-ratio presets, budget guardrails, status dashboard | Dev/Test only; API keys entered manually in a config popup |
| Containers | Docker + Docker Compose (multiple stacks, profiles, label overlays) | See §4 |
| Simulation | Python stdlib HTTP mock servers (one shared base image) + ephemeral host mocks | See §5 |

**Explicit non-goals:** no framework, no Composer, no npm/bundler, no CDN, no
external mail SaaS (self-hosted mail server in dev stack), no local AI
containers inside the dev stack (AI services attach dynamically).

---

## 3. High-Level Folder Organization & Module Responsibilities

```
<project root>/
├── app/                  # The deployable PHP application
│   ├── index.php         #   front controller (route enum dispatch)
│   ├── config.php        #   .env loader + config array (no secrets in code)
│   ├── db.php            #   PDO factory (+ legacy shim)
│   ├── pages/            #   route entry files (thin delegators)
│   ├── controllers/      #   business logic per route
│   ├── views/            #   output templates
│   ├── includes/         #   shared domain services: auth/RBAC, i18n, payments,
│   │                     #   seat locks, pricing rules, loyalty, QR tickets,
│   │                     #   webhooks, integrations, AI bridges, mail, PDF
│   ├── api/              #   REST API v1 router + OpenAPI spec
│   ├── cli/              #   ops + seed command-line entry points
│   ├── assets/           #   design-system CSS (ch-*), vanilla JS, fonts, images
│   ├── sql/              #   ONE consolidated idempotent schema + migrations
│   ├── media/            #   media pools (posters, placeholders)
│   └── tools/            #   asset/SQL generators
├── database/seeds/       # Dev/Test seed bundle (Mode B — never production)
├── scripts/              # one-command dev helpers (setup, reset, seed)
├── dev_and_test/         # ALL non-production assets (designated home):
│   ├── docker_containers/#   full dev stack compose files + profiles + overlays
│   ├── simulations/      #   ephemeral host mocks + controller script
│   ├── services/         #   shared simulation base server
│   ├── tests/            #   smoke, e2e, RBAC matrix, quality gate
│   ├── e2e/              #   pytest suite
│   ├── cinema_containercontrol/  # native Rust desktop control GUI
│   └── tools_dev/        #   docker proxy, code audit, stack model
├── docs/                 # English documentation hub (index: docs/README.md)
├── workflows/            # AI agent slice protocol
├── AGENT.md / AGENTS.md  # binding agent governance
├── docker-compose*.yml   # root stacks: dev (quick), prod, prod-apps
└── Dockerfile            # PHP 8.5 + Apache image
```

**Reusable principle — dev/test isolation:** all test, simulation, and dev
infrastructure lives under one designated folder (`dev_and_test/`) and never
inside the application directory. The application folder contains production
code only.


---

## 4. Infrastructure & Container Architecture

### 4.1 Compose file matrix (measured inventory)

| Stack | Services | Purpose |
|---|---|---|
| Dev stack (`docker_containers/docker-compose.yml`) | 24 | core web + db + profiles: tools (phpMyAdmin), identity (LDAP + admin), nextcloud (nextcloud, db, redis), office (collabora), mail (self-hosted mail), sso (4 × authentik), erp (erp-db, dolibarr, invoice-ninja), sim (pos simulator), sim-bus (mqtt) |
| Apps split (`docker-compose.apps.yml`) | 5 | core-api :8097 · public-web :8081 · admin-suite :8098 · pos-kiosk :8099 · control-center :8100 |
| Simulation fleet (`docker-compose.sim.yml`) | 33 | identical mock containers, loopback :9001–:9033, profile `sim` |
| Quick dev (`docker-compose.dev.yml`, root) | 3 | web :8081 + db [+ phpMyAdmin :8082 via profile] |
| Production (`docker-compose.yml`, root) | 3 | web :8090 + db + mail |
| Production apps split (`docker-compose.prod.apps.yml`) | 6 | db + 5 app modes :8090–:8094 |
| Overlays | — | label overlays (group/subgroup labels), opt-in DB debug port overlay |

### 4.2 Network topology

| Network | Type | Use |
|---|---|---|
| `ch_core` | internal | web ↔ db ↔ admin tools (no host egress) |
| `ch_edge` | bridge | published UIs + host egress |
| `ch_integration` (external) | shared, survives `compose down` | LDAP, Nextcloud, Collabora, Redis, Mail, simulators |

**Conventions:** loopback-only ports in dev (`127.0.0.1`), per-service log
rotation (10 MB × 3), healthchecks with `start_period`, `restart: "no"` in dev
and `unless-stopped` in production, env-driven secrets from a gitignored
`.env` only.

### 4.3 Container registry (control plane)

A **shared JSON registry (v2)** describes every container target with group and
subgroup labels. Baseline: **64 registered targets** — 17 core (web apps, API
gateway, databases, identity/SSO, caching/bus), 10 management (files/collab,
admin UIs, mail/groupware, ERP/invoicing), 37 simulation. The registry drives
the standalone desktop control GUI (Rust) and compose label overlays. Known
issue: a second legacy registry drifts from the main one (dual-registry drift)
— treat the v2 registry as the single source of truth.

### 4.4 Production topology

Human-run production apps split: `db` (internal only, dedicated volume) +
`core-api` + 4 UI containers on loopback ports; TLS/reverse proxy terminates
outside. Dev/Test → Production handover happens only via a frozen, checksummed
handover package executed by a human operator (AI-free production rule).


---

## 5. Simulation Container Architecture & ≤15 Budget

### 5.1 Measured inventory (baseline)

| Kind | Count | Description |
|---|---|---|
| Fleet containers | 34 | identical shared base server (Python 3.12-alpine, stdlib `ThreadingHTTPServer`); uniform HTTP contract: `GET /health`, `GET /state`, `POST /event`, `POST /reset`; env: name, port, group; loopback :9001–:9034 |
| POS payment simulator | 1 | dedicated payment-terminal simulator :9090 |
| Ephemeral host mocks | 4 | paypal :8181 · stripe :8182 · credit_card :8183 · mail :8184 (+ SMTP 2525); started/stopped on demand via controller script |

**Total ≈ 39 simulation services** — historically grew one-container-per-
capability (payment, hardware, gate, chaos, foyer media, data/finance, transit).

### 5.2 Mandate: ≤ 15 simulation containers (consolidation by functional cohesion)

**Hard budget rule:** a project may run **at most 15 simulation containers in
total**. When new simulation capabilities are needed, do NOT add a 16th
container — either integrate the function into an existing container or
reorganize containers by functional domain grouping.

**Reference grouping blueprint (38 → 6 multi-function containers):** one
process per group running all member sims in parallel (thread-per-sim worker
pool + shared registry; path routing `/s/<name>/health|state|event|reset`,
legacy root endpoints kept as aliases).

| Group container | Absorbs | Domain cohesion |
|---|---|---|
| `sim-hardware-av` | 6 sims | cinema-control, screen masking, 3D rig, VIP seating, projector thermals, hall CCTV |
| `sim-pos-payments` | 9 sims | TSE printer, POS hardware, customer display, tip jar, cash recycler, POS simulator, paypal, stripe, credit-card |
| `sim-gate-access` | 3 sims | NFC tap, gate turnstile, wallet pass |
| `sim-chaos-resilience` | 4 sims | webhook race, overflow trigger, chaos engine, split brain |
| `sim-foyer-media` | 9 sims | signage, trailer stream, PA intercom, captive WiFi, concessions IoT, dispenser, a11y (Greta/screenreader/contrast) |
| `sim-data-finance` | 7 sims | SEPA bank, DATEV validator, DSFinV-K validator, ticket bot, floor staff, year timelapse, mail |

Plus one shared support service (MQTT bus). Savings: containers 38 → 6 (−84 %),
estimated RAM ≈ 770 MB → ≈ 210 MB (−73 %), healthchecks/binds 38 → 6.

**Consequence for this reference:** with 6 grouped sim containers + 1 shared
bus + at most a handful of core/dev containers, the whole stack stays well
below the 15-container budget. The budget rule and the grouping pattern are
the transferable assets — not the specific sim names.


---

## 6. External Integration Patterns

| Integration | Pattern |
|---|---|
| LDAP / SSO / IAM | Directory integration + OIDC identity provider (authentik) + SSO hand-off tokens between app modes |
| Groupware | Nextcloud (files/collab) + office suite via OIDC login route |
| ERP / Invoicing | Dolibarr + Invoice Ninja behind an ERP profile |
| Mail | Self-hosted mail server in dev stack; provider abstraction in app |
| Payments | Provider abstraction: simulation Docker mocks in dev, live provider in prod; pure-PHP PDF receipts |
| Webhooks | Outbound signed webhooks with retry queue (cron-driven) |
| Multi-instance hub | Service-instance/endpoint registry + sync log tables; 6 local instances |
| AI / LLM | Dynamic attachment (host gateway or cloud) — never baked into the dev stack; bridge modules per capability |
| Feature flags | Resolution chain: integrations flag file → environment variable → **OFF** (safe default) |

**Reusable rule:** every external client returns a uniform result envelope
(`ok` / `data` / `error`) and never throws; callers guard with an integration
guard helper. All integrations must degrade gracefully when disabled.

---

## 7. Key Architectural Decisions & Trade-offs

| # | Decision | Rationale |
|---|---|---|
| 1 | No framework / no build step | Long-term maintainability, zero supply-chain surface, direct deployability |
| 2 | Single consolidated idempotent schema file | Simple root import; app user stays DML-only; guarded `IF NOT EXISTS` blocks |
| 3 | Front-controller with route enum + aliases | One entry point; renames stay backward compatible via alias map |
| 4 | Roles + permission keys (RBAC union) | Least privilege; permission union across departments |
| 5 | Switchable integrations with OFF default | Core works with every integration disabled (tested e2e) |
| 6 | Simulation fleet as first-class dev infra | Payment/chaos/a11y scenarios reproducible offline |
| 7 | Consolidation blueprint instead of unbounded container growth | ≤15 container budget; functional cohesion grouping |
| 8 | Dev/Test-only AI execution | Production stays AI-free; handover via checksummed package |
| 9 | Dual-mode initialization (clean vs seeded) | Production clean install vs Dev/Test seed bundle, strictly separated |
| 10 | Docs/agent governance as code | AGENT.md / AGENTS.md contracts; ≤2 root .md rule; completed-feature archiving |

---

## 8. Glossary

| Term | Meaning |
|---|---|
| App mode | One of several deployment personalities of the same codebase (public, management, POS, control, core-api) |
| Seat hold | Time-boxed reservation lock (5 min TTL) on a seat before checkout |
| Fleet container | Identical simulation container whose personality comes from env vars |
| Registry v2 | Shared JSON container-target registry driving GUI and labels |
| Integration flag | Switchable on/off state for an external service (file → env → OFF) |
| Mode A / Mode B | Clean production install / Dev-Test seeded dataset |

