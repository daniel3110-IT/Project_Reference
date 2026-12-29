# Reference: FULL_CINEMA_MANANAGTSYSTEM — Cinema Booking & Management Platform Architecture

> A standalone, reusable architectural reference extracted from a real cinema
> booking/management platform (PHP monolith + MariaDB + Docker dev stack +
> bounded simulation fleet). Pure architecture — zero source code, zero secrets.
> Date: 2026-12-29

---

## 1. Problem Statement

Building a cinema/venue management system means solving recurring problems:

- **Double-booking under concurrency** (two guests picking the same seat)
- **Dynamic pricing** (weekday/time-based multipliers & discounts)
- **A long booking pipeline** (holds → checkout → payment → invoice → ticket → notifications)
- **Multiple deployment personalities** (public site, management suite, POS kiosk, control center)
- **Many optional integrations** (directory/SSO, groupware, ERP, payments, mail, AI) that must degrade gracefully
- **A reproducible dev/test environment** including payment/chaos/accessibility simulations — without container sprawl

This reference captures the architectural patterns that solved these problems,
so the next booking, reservation, ticketing or venue-management project can
start from proven structure instead of a blank page.

---

## 2. What This Reference Contains

| Document | Content |
|---|---|
| [docs/01_SYSTEM_AND_TECH_STACK.md](docs/01_SYSTEM_AND_TECH_STACK.md) | System purpose, tech stack, folder responsibilities, container architecture, **≤15 simulation container budget**, integration patterns |
| [docs/02_DATA_MODELS_AND_ERD.md](docs/02_DATA_MODELS_AND_ERD.md) | Domain entity catalogue, Mermaid ERD, state transitions, indexing & concurrency patterns |
| [docs/03_WORKFLOWS_AND_API_PATTERNS.md](docs/03_WORKFLOWS_AND_API_PATTERNS.md) | Booking workflow, seat-lock concurrency, pricing, loyalty, QR tickets, webhooks, POS, RBAC, REST API patterns |
| [docs/04_UI_AND_MOCKUP_BLUEPRINT.md](docs/04_UI_AND_MOCKUP_BLUEPRINT.md) | Design-system architecture, screen inventory, mockups/ scaffold standard, breakpoints, design-to-code mapping |
| [ARCHITECTURE_REFERENCE.md](ARCHITECTURE_REFERENCE.md) | Master architectural synthesis: decisions, bounded simulation containers, adaptation blueprints for other domains |
| [LICENSE](LICENSE) | MIT License (Copyright (c) 2026 Daniel) |

---

## 3. System Architecture at a Glance

```mermaid
flowchart TB
    subgraph Client
        WEB[Public website]
        ADM[Management suite]
        POS[POS kiosk]
        CC[Control center]
        SIG[Signage display]
    end

    subgraph App["Application (modular monolith, MVC)"]
        FC[Front controller / router]
        CTRL[Controllers]
        DOM[Domain services: booking, pricing, loyalty, tickets, webhooks]
        API[REST API v1]
        CLI[CLI ops & seeds]
    end

    subgraph Data
        DB[(MariaDB — single idempotent schema)]
    end

    subgraph Infra["Dev/Test infrastructure (Docker Compose profiles)"]
        CORE[core: web + db]
        ID[identity: LDAP + SSO]
        GW[groupware / office / mail]
        ERP[ERP / invoicing]
        SIM[Simulation fleet — <=15 containers, functionally grouped]
    end

    WEB --> FC
    ADM --> FC
    POS --> FC
    CC --> FC
    SIG --> FC
    FC --> CTRL --> DOM --> DB
    API --> DOM
    CLI --> DOM
    DOM -. optional, flag-guarded .-> ID
    DOM -. optional, flag-guarded .-> GW
    DOM -. optional, flag-guarded .-> ERP
    DOM -. simulation/live mode .-> SIM
```

**Architectural pillars:**
- Modular monolith with front-controller routing + MVC split — no framework, no build step
- Single idempotent schema file; DML-only app DB user; UNIQUE constraints carry concurrency safety
- Every integration switchable (flag file → env → OFF) with uniform never-throw clients
- Simulation fleet as first-class dev infrastructure, bounded to **≤ 15 containers**

---

## 4. Simulation Container Strategy (≤ 15 Budget)

**Hard rule:** at most **15 simulation containers in total**. New simulation
capabilities are integrated into existing containers or the fleet is
reorganized by functional cohesion — never a 16th container.

**Reference grouping (6 multi-function containers):**

| Group container | Domain cohesion |
|---|---|
| `sim-hardware-av` | cinema control, screen masking, 3D rig, VIP seating, projector thermals, hall CCTV |
| `sim-pos-payments` | TSE printer, POS hardware, customer display, tip jar, cash recycler, POS simulator, paypal/stripe/credit-card |
| `sim-gate-access` | NFC tap, gate turnstile, wallet pass |
| `sim-chaos-resilience` | webhook race, overflow trigger, chaos engine, split brain |
| `sim-foyer-media` | signage, trailer stream, PA intercom, captive WiFi, concessions IoT, dispenser, a11y sims |
| `sim-data-finance` | SEPA bank, DATEV validator, DSFinV-K validator, ticket bot, floor staff, year timelapse, mail |

Plus one shared support service (MQTT bus). One process per group runs all
member sims in parallel (thread-per-sim pool + shared registry; path routing
`/s/<name>/...`; legacy root endpoints kept as aliases). Details:
[docs/01_SYSTEM_AND_TECH_STACK.md](docs/01_SYSTEM_AND_TECH_STACK.md) §5.

---

## 5. UI Mockup Strategy Summary

- **Token-based custom design system** (`ch-*` classes, CSS tokens, scope-class themes) — no CDN, no bundler
- **`mockups/` scaffold:** `wireframes/`, `screens/`, `components/`, `assets/` + `README.md` with naming conventions
- **Design-to-code mapping:** screen mockup → `ch-*` component + tokens only; every screen links to its route/template
- **Governance rule:** inspect `mockups/` and design docs before implementing any UI feature
- Details: [docs/04_UI_AND_MOCKUP_BLUEPRINT.md](docs/04_UI_AND_MOCKUP_BLUEPRINT.md)

---

## 6. How to Reuse This Reference for a New Project

1. **Read the four docs in order** (01 → 04) — they are short and sequential.
2. **Adapt the data model first:** map your resources (seats/tables/slots) to the
   `catalogue → schedule → reservation → reservation_seats/items → payment/invoice` chain.
3. **Copy the concurrency pattern:** TTL lock table + permanent allocation table,
   identical UNIQUE constraint in both.
4. **Define your simulation needs by functional domain** and map them onto the
   ≤15-container grouping blueprint before writing any compose file.
5. **Decide your integrations and their OFF-default flags** up front.
6. **Set up the docs + governance structure:** ≤2 `.md` files per root, active vs
   completed feature lifecycle (`docs/completed/`), AGENT.md/AGENTS.md rules
   (see `ARCHITECTURE_REFERENCE.md` §5 and the template library).
7. **Scaffold `mockups/`** before the first UI slice.
8. **Reuse the template library** for roles, skills, blueprints and workflows:
   https://github.com/daniel3110-IT/AI_PROJECT_TEMPLATES

---

## 7. Related Resources

- **Template library (GitHub):** https://github.com/daniel3110-IT/AI_PROJECT_TEMPLATES
- **Master synthesis:** [ARCHITECTURE_REFERENCE.md](ARCHITECTURE_REFERENCE.md)

---

## 8. License

MIT — see [LICENSE](LICENSE). Free for commercial and private use, modification,
distribution and sublicensing.

