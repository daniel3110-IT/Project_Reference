# 03 — Workflows & API Patterns (Reference Blueprint)

> Conceptual workflow and API design patterns of a cinema booking/management
> platform. Pure architecture — zero raw source code, zero secrets.
> Date: 2026-12-29

---

## 1. Core Booking & Reservation Workflow

### 1.1 End-to-end flow (happy path)

```mermaid
sequenceDiagram
    actor Guest
    participant UI as Web UI (seat map)
    participant APP as Application layer
    participant DB as Database
    participant PAY as Payment provider/sim
    participant MAIL as Mail queue

    Guest->>UI: pick screening
    UI->>APP: load seat map + taken seats + active holds
    APP->>DB: SELECT reservation_seats + non-expired seat_locks
    Guest->>UI: select seats (+ snacks, voucher)
    UI->>APP: create seat holds
    APP->>DB: INSERT seat_locks (UNIQUE guard, TTL 5 min)
    APP->>APP: price = seat class price × dynamic pricing rule
    Guest->>UI: confirm checkout (contact data, payment choice)
    UI->>APP: create reservation
    APP->>DB: INSERT reservations + reservation_seats + reservation_items (snapshot prices)
    APP->>DB: DELETE own seat_locks (converted)
    APP->>PAY: authorize payment (provider abstraction; simulation or live)
    PAY-->>APP: status (confirmed / failed / pending)
    APP->>DB: INSERT payments row (status transition)
    APP->>DB: INSERT invoices row + build PDF (pure PHP)
    APP->>DB: INSERT mail_outbox (confirmation + PDF)
    APP->>DB: loyalty points grant + audit log entry
    APP->>DB: enqueue webhook (reservation changed)
    APP-->>UI: booking number + QR e-ticket payload
```

### 1.2 Design rules (reusable)
| Rule | Rationale |
|---|---|
| Hold-then-book: `seat_locks` (TTL 5 min) → `reservation_seats` | Prevents checkout races without long transactions |
| UNIQUE(screening,row,column) in BOTH tables | The database — not app code — rejects the loser of a race |
| All prices computed server-side at checkout | Client-supplied prices are never trusted |
| Payment via provider abstraction with `mode` = simulation / live | Same code path in dev and prod |
| Booking never blocks on mail/webhook delivery | Outbox/queue tables absorb external failures |
| Every state change writes an audit entry | Traceability requirement |
| Cancellation allowed until a cutoff before showtime (policy: 30 min) | Business rule kept in configuration, not hard-coded |

---

## 2. Concurrency & Seat-Locking Pattern

1. **Hold acquisition:** try INSERT into `seat_locks` — a UNIQUE violation means another guest already holds that seat (fail fast, show "seat taken").
2. **TTL expiry:** rows older than the TTL (5 minutes) are treated as expired (purged lazily or by cron); the seat re-enters the pool.
3. **Conversion:** on successful checkout the hold row is deleted and a permanent `reservation_seats` row is inserted — the UNIQUE key there is the final authority.
4. **Pessimistic vs optimistic:** the platform chose a pessimistic hold (explicit lock row with expiry) over optimistic re-check, because seat conflicts are frequent and user-visible.
5. **Reusable takeaway:** any time-boxed resource allocation (seats, tables, equipment, appointment slots) can use this three-part shape: short-lived lock table + permanent allocation table + identical UNIQUE constraint on (resource, slot).

---

## 3. Dynamic Pricing Engine

| Element | Design |
|---|---|
| Rule storage | `pricing_rules`: optional film_id, optional hall_id, weekday, time_from/time_to, multiplier (e.g. 1.20), optional discount_amount, is_active |
| Evaluation | At price computation time: base seat-class price → apply matching active rules (multiplier / discount) → couple-seat surcharge from configuration |
| Ordering | Multipliers and discounts compose in a deterministic chain; every ticket price goes through ONE pricing function (single entry point, no ad-hoc price math) |
| Examples (seed) | Weekend +20 % (Sat/Sun), late-night +10 % (22:00–23:59) |
| Reusable takeaway | Keep pricing rules as data rows (not code branches); funnel ALL price computations through one engine function so audits stay possible |

---

## 4. Loyalty Points Engine

| Aspect | Design |
|---|---|
| Ledger table | `loyalty_points` (append-only: member_id, points signed, source booking/refund/bonus/redeem/signup, reservation_id, note) |
| Balance | Denormalized cache column `members.loyalty_points_balance` updated in the same transaction as the ledger insert |
| Earning | Points per EUR spent (configurable, e.g. 10 pts/€) granted on completed booking |
| Redemption | At checkout: points → EUR (configurable conversion, e.g. 5 € per 100 pts); redemption is itself a ledger row (source redeem) |
| Reusable takeaway | Always pair an append-only points ledger with a cached balance column; never update balances without a ledger row |

---

## 5. QR E-Ticket & Admission

| Aspect | Design |
|---|---|
| Payload | Signed JSON stored in `reservations.qr_hash` (signature over booking id + screening + seat facts) |
| Delivery | Rendered into the confirmation PDF / e-mail; verified at the door |
| Validation | Scan route (permission `tickets.scan`) → verify signature → check screening date/window → mark admission (reservation status `abgeholt`) |
| One-time use | Admission state change is idempotent-guarded (second scan reports "already admitted") |
| Reusable takeaway | Sign (HMAC) ticket payloads server-side; the QR is a pointer + signature, never the sole truth |

---

## 6. Outbound Webhooks (Queue + Retry)

```mermaid
sequenceDiagram
    participant APP as Booking flow
    participant Q as webhook_queue
    participant CRON as cron worker (every 5 min)
    participant TGT as External target

    APP->>Q: enqueue payload for active webhooks (event reservation_changed)
    CRON->>Q: SELECT due rows (next_attempt_at <= now)
    CRON->>TGT: POST payload + HMAC signature header
    alt 2xx
        TGT-->>CRON: OK
        CRON->>CRON: log success (webhook_logs)
    else failure
        TGT-->>CRON: error
        CRON->>Q: attempts+1, exponential backoff (next_attempt_at)
        Note over Q: after max attempts (5) the row is dropped
    end
```

| Rule | Rationale |
|---|---|
| Events emitted from the domain layer, delivery decoupled via queue | Booking path never waits on external systems |
| HMAC signature header (secret from env) | Receivers can verify authenticity |
| Exponential backoff, capped attempts | Self-healing without infinite retries |
| Delivery log per target | Observability + debugging |

---

## 7. POS (Cash Register) Workflow

1. **Open shift:** `pos_sessions` row (opening balance, member = cashier, status `offen`).
2. **Sale:** scan/select tickets & snacks → `pos_transactions` (type ticket/snack/combo/storno, gross amount) → tender rows `pos_payments` (bar or card; amount_given / change_returned for cash; terminal_ref for card).
3. **Card terminal:** payment simulator (dev) or real terminal via provider abstraction; `status` = simuliert / bestaetigt / fehlgeschlagen.
4. **Receipt:** pure-PHP PDF receipt; optional mail via outbox.
5. **Close shift (Z-report):** `actual_balance` entered → `difference` computed → status `geschlossen`; the Z-report aggregates by payment method and transaction type.
6. **Reusable takeaway:** session → transaction → tender as three tables; never mix "who sold" (session) with "what was sold" (transaction) or "how it was paid" (tender).

---

## 8. Authentication, Roles & Permission Boundaries

| Layer | Design |
|---|---|
| Base roles | `customer` ⊂ `staff` ⊂ `management` (legacy column on the user row, kept for compatibility) |
| Fine-grained RBAC | `roles` catalogue + `role_permissions` (permission strings, e.g. `bookings.checkin`, `pricing.manage`) + `member_roles` (source: local or directory) |
| Permission union | Department-based permission union: effective permissions = union of direct role permissions and department permissions |
| Guards | Route-level `require_role(...)` / `require_permission(key)`; admin sub-pages map route → permission |
| Directory sync | `auth_source` = local | ldap; `ldap_uid` links the DB row to the directory; local + LDAP assignments coexist |
| Audit | Every state change calls an audit helper (action, object, detail) |
| Reusable takeaway | Keep a coarse role for compatibility and a permission-key layer for growth; never hard-code role checks in views — map route → permission in one place |


---

## 9. REST API v1 Patterns

| Pattern | Rule |
|---|---|
| Router | Own router inside the app (single entry point); endpoint selected by query parameter; OpenAPI spec versioned alongside the code |
| Authentication | **Header token only** (`X-API-Token`); query-string tokens rejected (401) — they leak into logs/proxies/browser history |
| Rate limiting | Per-IP request budget (300 req/min); over-limit → 429 + Retry-After |
| Brute-force lockout | N invalid tokens within a window → temporary IP block (429 + Retry-After) |
| Error envelope | `{error: {code, message}}` for all failures (legacy keys kept for v1 compatibility) |
| Idempotency | `Idempotency-Key` header for POST endpoints; stored responses replayed within TTL (24 h) |
| Access log | Every call logged (IP, endpoint, success) — feeds rate limiting + analytics |
| Versioning | Path/version namespaces (`/v1/...` path variants); breaking changes → new spec file, old version stays |
| Reusable takeaway | Token in header only + rate limit + lockout + idempotency keys + uniform error envelope = the minimum viable hardening for any internal REST API |

---

## 10. Integration Flags & Graceful Degradation

Resolution chain for every optional integration (directory, groupware, payment sim, mail, LLM, POS):

```
integrations flag file  →  environment variable  →  OFF (safe default)
```

| Rule | Rationale |
|---|---|
| OFF is the default for every integration | Core system must run fully with all integrations disabled (e2e-tested "core only") |
| External clients return a uniform result envelope (`ok`/`data`/`error`) and never throw | One failure cannot crash a booking flow |
| Callers guard with an integration-guard helper before use | Explicit degradation path per feature |
| Mode switches: `simulation` vs `live` (payments/mail) | Dev/Test runs against local simulators; production flips the mode |

---

## 11. Simulation Container Workflows (dev/test)

| Workflow | Pattern |
|---|---|
| Uniform contract | Every fleet sim exposes `GET /health`, `GET /state`, `POST /event`, `POST /reset` — identical HTTP surface, personality via env (name/port/group) |
| On-demand lifecycle | Ephemeral host mocks start/stop via controller script (`docker run --rm`); nothing runs when not needed |
| State engine | Simulation state persisted in a state file (sim_state.json) so scenarios survive restarts |
| Grouped containers (≤15 budget) | Multi-function container per functional domain: one process runs all member sims in parallel (thread-per-sim pool + shared registry), path routing `/s/<name>/...`, legacy root endpoints kept as aliases |
| Trigger integration | App → sim via HTTP events (`POST /event`) driven by integration flags; sim never reaches into the app DB |
| Reusable takeaway | Same contract for all mocks + functional-cohesion grouping keeps the simulation fleet bounded (≤15 containers) and uniform to operate |

---

## 12. Workflow Quick Reference (reusable checklist for new projects)

1. Booking: hold → allocate (UNIQUE) → price (server-side) → pay (provider abstraction) → invoice → notify (queue).
2. Concurrency: TTL lock table + permanent table, identical UNIQUE key in both.
3. Pricing: rules as rows, one computation function.
4. Loyalty: append-only ledger + cached balance.
5. Tickets: signed payload + idempotent scan state.
6. Webhooks: queue + backoff + HMAC + logs.
7. POS: session → transaction → tender → Z-report.
8. Auth: coarse role + permission keys + route→permission map + audit.
9. API: header token, rate limit, lockout, idempotency, error envelope.
10. Integrations: flags with OFF default, never-throw clients, simulation/live mode switch.

