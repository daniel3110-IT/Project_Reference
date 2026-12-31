# ARCHITECTURE_REFERENCE.md — Master Architectural Synthesis

> Root synthesis of the Reference FULL_CINEMA_MANANAGTSYSTEM repository.
> Combines the detailed blueprints in `docs/01..04` into reusable guidance.
> Date: 2026-12-29 · License: MIT

---

## 1. Purpose

This file is the single entry point for architectural decision-making when
reusing this reference. The detailed docs remain the source of truth:

- `docs/01_SYSTEM_AND_TECH_STACK.md` — stack, structure, container architecture
- `docs/02_DATA_MODELS_AND_ERD.md` — entities, ERD, states, indexing
- `docs/03_WORKFLOWS_AND_API_PATTERNS.md` — booking, concurrency, API patterns
- `docs/04_UI_AND_MOCKUP_BLUEPRINT.md` — design system, mockups, UI governance
- `docs/05_ARCHITECTURE_MAP.md` … `docs/12_MODULE_DESCRIPTIONS.md` — finalized-state
  maps: architecture map, port table, tech-stack profile, SSO/LDAP read-only flow,
  directory structure, AI toolbox, planning roadmap, module descriptions

---

## 2. Master Design Decisions (and why they transfer)

| # | Decision | Reusable rationale |
|---|---|---|
| 1 | Modular monolith, no framework, no build step | Zero supply-chain surface; long-term maintainability; direct deployability for small teams |
| 2 | Front controller + route enum + alias map | One entry point; renames stay backward compatible |
| 3 | MVC split inside the monolith | Controllers = logic, views = output, pages = thin delegators — testable boundaries without a framework |
| 4 | Single idempotent schema file | Re-runnable DDL; no migration framework needed; app user stays DML-only |
| 5 | DB-enforced concurrency (UNIQUE keys) | Correctness does not depend on application timing |
| 6 | Hold-then-book pattern (TTL locks) | UX-friendly, race-safe resource allocation |
| 7 | Snapshot pricing on line items/documents | History never mutates when prices change |
| 8 | Pricing rules as data rows + one engine function | Auditable, configurable, testable |
| 9 | Append-only ledgers (loyalty, audit, POS) | Traceability; balances are caches, ledgers are truth |
| 10 | Integration flags with OFF default | Core works with everything disabled; failures degrade gracefully |
| 11 | Outbox/queue for mail & webhooks | External delivery never blocks the booking path |
| 12 | Coarse role + permission keys (RBAC union) | Least privilege with growth path; directory + local coexistence |
| 13 | REST API: header token, rate limit, lockout, idempotency, error envelope | Minimum viable hardening for internal APIs |
| 14 | Multiple app modes, one codebase | Public site, management, POS, control, core API share domain logic |
| 15 | Token-based custom CSS design system | Consistent UI across modes; theme scopes as token overrides |
| 16 | Simulation fleet as first-class dev infra, ≤15 containers | Reproducible offline scenarios without container sprawl |
| 17 | Dev/Test-only AI execution; checksummed production handover | Production stays AI-free and human-controlled |
| 18 | Docs/agent governance as code (AGENT.md/AGENTS.md) | AI agents follow the same rules as humans |
| 19 | Tabbed mega-menu overflow prevention | Categories beyond scannable size (>7 items) use horizontal tabs + grouped cards — keeps RBAC gating, prevents cognitive overload |
| 20 | Mode-aware widget loading | Container-specific feature suppression (public chat hidden in the admin container) removes 404 noise without code duplication |
| 21 | TTL caches for probe endpoints | OIDC discovery + simulator health checks session-cached (60 s–5 min) — the request path never blocks on network I/O |
| 22 | Bulk approve/purge for pairing queues | Device registration batch actions cut N individual approvals to one click (approve-all + purge-stale >24 h) |

---

## 3. Bounded Simulation Container Architecture (≤15 rule)

### 3.1 The rule
> **Never more than 15 simulation containers in total.** New capabilities are
> merged into an existing container, or the fleet is reorganized by functional
> cohesion. A 16th simulation container is a design failure.

### 3.2 The grouping pattern
1. **List simulation capabilities by domain** (payments, hardware/AV, access,
   resilience/chaos, foyer/media, data/finance, transit …).
2. **Create one container per domain group** running all member sims in
   parallel: thread-per-sim worker pool + shared registry.
3. **Uniform HTTP contract** for every sim: `GET /health`, `GET /state`,
   `POST /event`, `POST /reset`; personality via env (name/port/group).
4. **Path routing per member:** `/s/<name>/...`; legacy root endpoints remain
   as aliases for compatibility.
5. **Shared support services** (e.g. an MQTT bus) count against the budget too.

### 3.3 Why it transfers
- Container count, RAM and healthcheck overhead shrink dramatically (reference:
  38 → 6 containers, ~−84 % containers, ~−73 % idle RAM).
- One shared base image → one place for simulation fixes.
- The budget forces functional cohesion instead of one-off containers.

### 3.4 Anti-patterns
- One container per simulated device (unbounded growth)
- Ephemeral host mocks that duplicate fleet capabilities
- Simulation state scattered across containers without a shared registry

---

## 4. UI / Mockup-to-Code Strategy

1. **Design tokens first** — canvas, brand accent, semantic colours, spacing,
   radius; theme variants are scope-class token overrides.
2. **Mockup scaffold before the first UI slice** — `mockups/wireframes/`,
   `mockups/screens/`, `mockups/components/`, `mockups/assets/` + `README.md`
   (naming, screen inventory, breakpoints, mapping).
3. **Implementation mapping** — approved screen mockup → shared `ch-*` component
   classes + tokens only; no page-specific raw values; screen → route → template
   traceability.
4. **Governance** — agents MUST inspect `mockups/` and the design docs before
   implementing any UI/frontend feature.
5. **Accessibility is testable** — dedicated simulation scenarios (screenreader,
   contrast-stress) keep a11y verifiable in dev flows.

---

## 5. Documentation & Agent Governance Rules (mandatory for reuse)

| Rule | Statement |
|---|---|
| **Max 2 `.md` files per root** | Every root directory (`docs/`, `Project_Reference/`, this reference root, its `docs/` root) holds **at most 2 `.md` files** — e.g. `README.md` + `ARCHITECTURE_REFERENCE.md` |
| **Feature lifecycle** | Active work lives in dedicated subfolders (`docs/planning/`, `docs/features/`, `docs/processes/`, `docs/design/`); **finished features move to `docs/completed/`** and are marked completed in the index |
| **Mockups before UI** | Agents MUST inspect `mockups/` and `docs/design/` before implementing any UI/frontend feature |
| **≤15 simulation containers** | Agents MUST enforce the simulation budget: merge new sim functions into existing containers or reorganize by functional cohesion — never add a 16th container |
| **350-line file cap** | Every created/modified file stays under 350 lines; split into single-responsibility modules before extending |
| **English-only** | All documentation, diagrams and comments in English |
| **Zero secrets** | `.env`, credentials, keys and tokens never appear in docs, references or repositories (hardened `.gitignore`) |

These rules belong in every project's `AGENT.md` / `AGENTS.md` so that AI
agents enforce them automatically.

---

## 5.5 Forensic Audit & Verification Pattern

Preserved in the source project's reusable audit suite (`docs/AUDIT/`):

| Phase | Tool | Output |
|---|---|---|
| A — Setup | credential validation (`cred_test.py` pattern) | authenticated session cookies |
| B — Capture | CDP headless Chrome (`capture.py` pattern) | 5 screenshots/route, timings.csv, error logs |
| C — Analysis | aggregation (`analyze_capture.py`) | min/avg/max stats, top-N slowest, error patterns |
| D — Mirror | code parse + authenticated scrape (`mirror_audit.py`) | L1–L4 RBAC matrix |
| E — Probes | overflow + device API probe | overflow.csv, API status JSON |

Every finding maps to: Issue ID → source file:lines → severity → planned fix.
Fixes are verified by the dual-pass gate (static → runtime) before the audit
output directory is emptied.

---

## 6. Adaptation Blueprints for Other Domains

The same architecture transfers almost unchanged; only the resource graph changes:

| Domain | "Seat" becomes | "Screening" becomes | Notes |
|---|---|---|---|
| **Hotel / hostel booking** | Room-night (room × date) | Date range stay | UNIQUE(room_id, date) per night row; hold TTL at checkout; rate rules = pricing_rules |
| **Restaurant table reservation** | Table-slot (table × time slot) | Service period | Slot grid instead of seat rows; table capacity + combine-table logic |
| **Event ticketing** | Seat / general-admission quota | Event date | GA quota needs a counter row + atomic decrement instead of seat UNIQUE |
| **Clinic appointment scheduling** | Practitioner-slot | Working day | Resource = practitioner + room; no-show status in reservation lifecycle |
| **Equipment / vehicle rental** | Item-day | Rental period | Overlap check via UNIQUE(start) pattern or exclusion constraint; damage fee = dynamic pricing |
| **Co-working desk booking** | Desk-slot | Day / half-day | Membership plans map to subscriptions; check-in via QR scan |

**Always reusable as-is:** hold-then-book concurrency, snapshot pricing,
append-only ledgers, integration flags, outbox queues, RBAC union, REST API
hardening, the ≤15 simulation grouping, docs/agent governance.

---

## 7. Template Library Reference (AI_PROJECT_TEMPLATES)

Reusable roles, skills, blueprints, rules and workflows live in the template library:

- **GitHub:** https://github.com/daniel3110-IT/AI_PROJECT_TEMPLATES
- **Local mirror:** `../AI_PROJECT_TEMPLATES` (sibling directory in this workspace)

Key matching artefacts for this domain:
- `blueprints/architecture/reservation-state-machine.md` — reservation state machine
- `blueprints/architecture/booking-management-domain.md` — booking/management domain blueprint incl. simulation container grouping
- `blueprints/frontend/seat-map-rendering.md` — interactive seat-map rendering
- `blueprints/backend/dynamic-pricing-engine.md` — dynamic pricing engine
- `blueprints/backend/webhook-delivery-queue.md` — webhook queue + retry
- `blueprints/architecture/rbac-auth.md` — auth/RBAC patterns
- `skills/concurrency-seat-locking/SKILL.md` — concurrency & TTL seat locking
- `skills/ticketing-booking-workflows/SKILL.md` — ticketing/booking workflows
- `skills/membership-loyalty-engine/SKILL.md` — loyalty engine
- `skills/qr-ticket-validation/SKILL.md` — QR e-ticket validation
- `workflows/05-vertical-slice-protocol.md` — vertical slice protocol

---

## 8. License

MIT — Copyright (c) 2026 Daniel. See [LICENSE](LICENSE). Free for commercial
and private use, modification, distribution and sublicensing.

