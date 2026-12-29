# 02 — Data Models & ERD (Reference Blueprint)

> Conceptual data architecture of a cinema booking/management platform.
> Abstracted from the real schema — zero raw DDL, zero seed data, zero secrets.
> Baseline: ~89 tables (Rev. 85 era) · Date: 2026-12-29

---

## 1. Schema Conventions (reusable)

| Pattern | Rule |
|---|---|
| Single schema file | ONE consolidated, **idempotent** schema file (`CREATE TABLE IF NOT EXISTS` + guarded `ALTER`s via `information_schema` checks) — no separate migration files |
| Engine / charset | InnoDB, `utf8mb4` everywhere |
| App DB user | DML-only (no DDL) — schema changes only via root import |
| Money | `DECIMAL(10,2)` (never float) |
| Soft delete | `is_active tinyint(1)` flags on catalogue tables |
| Timestamps | `created_at` default `CURRENT_TIMESTAMP`; `updated_at` auto-update where sync needs it |
| Bilingual content | `*_de` / `*_en` column pairs with DE fallback |
| Naming | Legacy German table/column names kept for compatibility; new identifiers English |
| Snapshot pricing | Order line items store `unit_price` at booking time (later price changes never rewrite history) |
| Uniqueness = concurrency guard | UNIQUE keys enforce double-booking protection at DB level, not only app validation |

---

## 2. Domain Entity Catalogue

### 2.1 Catalogue & programme
| Entity | Purpose | Key attributes |
|---|---|---|
| `films` | Film master | title, genre, age_rating, duration, price, loge_price, format (2D/3D), language (DE/OV), is_active, is_classic, series_id, release_year, director, poster_url, trailer_url, DE/EN texts |
| `film_series` | Franchise/series grouping | name, description |
| `cast_crew` | People (cast & crew) | name (+EN), role, description, birth_year, country, is_active |
| `film_cast_crew` / `special_cast_crew` | n:m joins film/special ↔ person | composite PK, sort_order |
| `halls` | Auditorium master | name, type (`gross`, `klein`, `imax`, `lounge`, `club`), formats (`2D`, `2D+3D`) |
| `seat_classes` | Price categories | name, price, color_hex |
| `seats` | Physical seat map | PK (seat_row, seat_column, hall_id), seat_class_id, seat_type (`normal`, `paar`), pair_group |
| `specials` | Deals / events | category (`special`, `deal`, `event`), film_id, season, target_group, is_active |
| `screenings` | Showtimes | date, screening_time, hall_id → halls, film_id → films, special_id → specials |

### 2.2 Booking & ticketing (core)
| Entity | Purpose | Key attributes |
|---|---|---|
| `reservations` | Booking header | screening_id, member_id, name, mail, quantity, status (`reserviert`, `abgeholt`, `storniert`), total_price, voucher_id, booking_number (unique), qr_hash, updated_at |
| `reservation_seats` | Occupied seats per booking | reservation_id, screening_id, seat_row, seat_column — **UNIQUE(screening_id, seat_row, seat_column)** prevents double booking |
| `reservation_items` | Snack/menu lines | reservation_id, snack_id, quantity, unit_price (price snapshot), UNIQUE(reservation_id, snack_id) |
| `seat_locks` | Pessimistic seat holds (TTL 5 min) | screening_id, seat_row, seat_column, member_id, created_at — UNIQUE(screening_id, seat_row, seat_column) |
| `vouchers` | Gift vouchers | code (unique), type (`betrag`, `prozent`), value, status (`offen`, `eingeloest`, `gesperrt`), redeemed_at, member_id, reservation_id |

### 2.3 Commerce & finance
| Entity | Purpose | Key attributes |
|---|---|---|
| `snacks` | Concessions catalogue | category enum (drink/snack/food/sweet/ice/menu/bar/fingerfood), size_label, volume_ml, weight_grams, price, allergens, is_active, combinable, is_sold_out |
| `payments` | Payment attempts | reservation_id, provider (`paypal`, `stripe`, `kreditkarte`, `offline`), mode (`simulation`, `live`), transaction_id, amount, currency, status (`ausstehend`, `offen`, `bestätigt`, `fehlgeschlagen`, `erstattet`) |
| `invoices` | Invoices & confirmations | invoice_number (unique), reservation_id, type (`rechnung`, `buchungsbestaetigung`), net/tax/gross, status (`offen`, `bezahlt`, `storniert`), pdf_path |
| `subscriptions` | Membership billing | member_id, type (`monat`, `jahr`), status (`aktiv`, `gekuendigt`, `abgelaufen`), valid_until, price |
| `pos_sessions` | Cash-register shift | member_id, opened_at, closed_at, opening_balance, actual_balance, difference, status |
| `pos_transactions` | Register sale | pos_session_id, reservation_id, type (`ticket`, `snack`, `combo`, `storno`), gross_amount |
| `pos_payments` | Tender per transaction | payment_method (`bar`, `karte`), amount, amount_given, change_returned, status (`simuliert`, `bestaetigt`, `fehlgeschlagen`) |

### 2.4 Identity, roles & audit
| Entity | Purpose | Key attributes |
|---|---|---|
| `members` | Users & staff | email (nullable, unique), name, password_hash, role (`kunde`, `mitarbeiter`, `mgmt`), is_active, customer_number, profile fields, membership_type, loyalty_points_balance, ldap_uid, auth_source (`lokal`, `ldap`) |
| `roles` / `role_permissions` / `member_roles` | Fine-grained RBAC | role key, permission strings, member↔role (source `lokal`/`ldap`) |
| `login_attempts` | Login rate limiting | email, ip_address, success, created_at |
| `audit_log` | Audit trail of state changes | member_id, action, object, detail, created_at |

### 2.5 Pricing & loyalty
| Entity | Purpose | Key attributes |
|---|---|---|
| `pricing_rules` | Dynamic pricing | film_id, hall_id, weekday, time_from, time_to, multiplier, discount_amount, is_active |
| `loyalty_points` | Points ledger | member_id, points, source (`booking`, `refund`, `bonus`, `redeem`, `signup`), reservation_id, note |

### 2.6 Content, knowledge & AI
| Entity | Purpose | Key attributes |
|---|---|---|
| `news` | Mini-CMS news | title_de/en, text_de/en, summary_de/en, tags, published_at, valid_until, is_active |
| `wiki_articles` / `ai_chunks` | RAG knowledge base | bilingual content; chunks with float32 embedding BLOB (brute-force cosine in app — no vector DB) |
| `reviews` | Ratings & moderation | film_id, member_id, rating, status (`pending`, `approved`, `rejected`), UNIQUE(film_id, member_id) |
| `contact_requests` | Chat-widget handover | session_id, name, email, message, status |
| `chat_messages` | Chatbot transcript | session_id, member_id, role, content |
| `ai_logs` | AI usage/cost log | purpose, model, tokens_in/out, duration_ms |

### 2.7 Operations & integrations
| Entity | Purpose |
|---|---|
| `webhooks` / `webhook_queue` / `webhook_logs` | Outbound webhook targets, retry queue (attempts, next_attempt_at), delivery log |
| `api_access_logs` / `api_idempotency` | API rate-limit log; Idempotency-Key store (24 h TTL) |
| `mail_outbox` | Mail queue when SMTP/simulator unreachable (status, attempts, last_error) |
| `external_links` | SaaS link registry (url_template, ldap_group, sort_order) |
| `signage_screens` / `signage_playlist_items` / `signage_screen_playlists` / `signage_admission_state` / `brand_craft_assets` | Digital signage: screens (pairing code, layout mode, orientation), playlists, per-hall doors-open state, brand assets |
| `configurations` | Central admin-editable key/value settings (secrets referenced only by env-var NAME) |
| Rev. 84/85 expansion (gastronomy, org, hub) | MenuItem/MenuPlan, DiningTable/TableReservation, BarDrink/BarPreorder, Holiday, TipPool, OpsZone; Department/DepartmentRecht (permission union); ServiceIntegrationInstance/ServiceEndpoint/ServiceSyncLog (multi-instance hub) |

---

## 3. Entity-Relationship Diagram (core)

```mermaid
erDiagram
    films ||--o{ screenings : "shown in"
    halls ||--o{ screenings : "hosts"
    specials ||--o{ screenings : "optional"
    halls ||--o{ seats : contains
    seat_classes ||--o{ seats : prices
    screenings ||--o{ reservations : "booked for"
    members ||--o{ reservations : places
    reservations ||--|{ reservation_seats : holds
    reservations ||--o{ reservation_items : adds
    snacks ||--o{ reservation_items : "ordered as"
    screenings ||--o{ seat_locks : "held on"
    members ||--o{ seat_locks : "holds"
    members ||--o{ vouchers : owns
    vouchers ||--o| reservations : "redeemed in"
    reservations ||--o{ payments : paid
    reservations ||--o{ invoices : billed
    members ||--o{ subscriptions : has
    members ||--o{ loyalty_points : earns
    films ||--o{ pricing_rules : "priced by"
    halls ||--o{ pricing_rules : "priced by"
    members ||--o{ reviews : writes
    films ||--o{ reviews : receives
    wiki_articles ||--o{ ai_chunks : chunks
    members ||--o{ member_roles : has
    roles ||--o{ member_roles : assigned
    roles ||--o{ role_permissions : grants
    pos_sessions ||--o{ pos_transactions : records
    pos_transactions ||--o{ pos_payments : tendered
```

**Cardinality notes (reusable):**
- A seat is identified by the natural composite key (row, column, hall) — no surrogate seat id.
- `reservation_seats` and `seat_locks` both carry UNIQUE(screening_id, row, column) → the DB itself rejects double-booking and double-hold races.
- `reservation_items` snapshots `unit_price` at booking time (immutable history).
- Circular FK pattern (reservations.voucher_id ↔ vouchers.reservation_id) resolved via nullable columns + guarded ALTER after both tables exist.

---

## 4. State Transitions

### 4.1 Reservation lifecycle
```mermaid
stateDiagram-v2
    [*] --> reserviert : booking created
    reserviert --> abgeholt : ticket picked up / scanned
    reserviert --> storniert : cancelled
    abgeholt --> [*]
    storniert --> [*]
```

### 4.2 Seat hold (TTL) lifecycle
- `seat_locks` row created on seat selection → valid for **5 minutes** (TTL).
- Expired locks are purged/ignored; the seat returns to the pool.
- On successful checkout, the hold converts into a `reservation_seats` row (UNIQUE guard stays authoritative).

### 4.3 Payment status
`ausstehend` → `offen` (offline pay-at-desk) → `bestätigt` | `fehlgeschlagen` | `erstattet`

### 4.4 Voucher status
`offen` → `eingeloest` (redeemed_at set) · `offen` → `gesperrt` (admin lock) — redeemed vouchers are non-transferable.

### 4.5 Review moderation
`pending` → `approved` | `rejected` — only `approved` rows feed the public rating aggregate.


---

## 5. Indexing, Integrity & Concurrency Patterns

| Pattern | Where | Why (reusable) |
|---|---|---|
| Booking-uniqueness UNIQUE key | `reservation_seats` UNIQUE(screening_id, seat_row, seat_column) | DB-level double-booking guard — safe under simultaneous requests |
| Hold-uniqueness UNIQUE key | `seat_locks` UNIQUE(screening_id, seat_row, seat_column) | One active hold per seat; TTL purge frees expired rows |
| Hot-path composite indexes | screenings(date), screenings(hall_id), reservation_seats(screening_id), reservations(status, updated_at) | Programme listing + booking lookups + webhook sync scans |
| One-rating-per-user UNIQUE | reviews UNIQUE(film_id, member_id) | Idempotent rating submission |
| Order-line UNIQUE | reservation_items UNIQUE(reservation_id, snack_id) | No duplicate positions per booking |
| Natural composite PK | seats PK(seat_row, seat_column, hall_id) | Seat map rebuilds stay deterministic |
| Guarded idempotent DDL | `CREATE TABLE IF NOT EXISTS` + `information_schema`-checked ALTER/INDEX/FK | Single-file schema safe to re-import any number of times |
| FK delete semantics | ON DELETE CASCADE for owned children, SET NULL for soft links | History survives parent deletion where needed |
| Snapshot columns | reservation_items.unit_price, invoices amounts, pricing at booking | Price changes never rewrite past documents |
| Append-only ledgers | loyalty_points, audit_log, pos_transactions | Traceability without updates |
| Retry queue table | webhook_queue (attempts, next_attempt_at) + mail_outbox | Decouples delivery from request path; cron processes due rows |
| Idempotency store | api_idempotency (key_name PK, response_body, 24 h TTL) | Safe client retries of POST endpoints |

---

## 6. Reusable Takeaways for Future Booking/Management Systems

1. **Model the resource graph first:** catalogue (what is shown/sold) → schedule (when/where) → reservation (who) → reservation seats/items (what exactly) → payment/invoice (money) → post-booking ledgers (loyalty, audit).
2. **Let UNIQUE constraints carry the concurrency guarantee** — application validation alone is never enough for seat/resource allocation.
3. **Separate "hold" from "booking":** short-TTL lock table + permanent allocation table with the same UNIQUE shape.
4. **Snapshot all money** on line items and documents; never join live prices into history.
5. **One idempotent schema file with guarded ALTERs** is viable for small teams — no migration framework needed when every statement is re-runnable.
6. **Keep RBAC in join tables** (role catalogue + permission strings + member↔role) so directory (LDAP) and local assignments can coexist via a `source` column.
7. **Queue anything that leaves the system** (mail, webhooks) with attempts/next_attempt_at; never block the booking path on external delivery.
8. **Bilingual content as column pairs** (`*_de` / `*_en`) with DE fallback — simple, indexable, no join overhead.

