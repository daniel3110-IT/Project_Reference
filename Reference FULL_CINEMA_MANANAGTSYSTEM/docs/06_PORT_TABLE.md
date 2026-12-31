# 06 — Port Table (Finalized State)

> Complete endpoint map of the finalized dev/test stack: **34 services —
> 7 Core · 17 Management · 10 Simulation bundles** (registry v2).
> Date: 2026-12-31 · Dev/Test only — loopback ports; no `.env` secrets here.

---

## 1. Core group — 7 services (start without any profile)

| Service | Endpoint | Notes |
|---|---|---|
| db | internal only (no published port) | MariaDB 11.4 |
| core-api | http://localhost:8097 | internal service API |
| public-web | http://localhost:8081 | public website |
| admin-suite | http://localhost:8098 | Management Center (`CINEHAUS_APP_MODE=admin`) |
| pos-kiosk | http://localhost:8099 | POS / kiosk routes only |
| cinema-control | http://localhost:8100 | standalone dark shell |
| kiosk-display | http://localhost:8101 | pairs via 6-char code; ad rotation + offline mode |

Start: `docker compose up -d --build db core-api public-web admin-suite pos-kiosk cinema-control kiosk-display` (from `dev_and_test/docker_containers`).

---

## 2. Management group — 17 services (profile-gated)

| Profile | Services | Endpoint |
|---|---|---|
| `sso` | authentik-server · -worker · -db · -redis | http://localhost:9000 |
| `nextcloud` | nextcloud · nextcloud-db · redis | http://localhost:8080 |
| `erp` | erp-db · dolibarr · invoice-ninja | Dolibarr :8092 · Invoice Ninja :8093 |
| `identity` | ldap · lam | LAM http://localhost:8085 · LDAP internal |
| `office` | collabora | internal (via nextcloud) |
| `tools` | phpmyadmin | http://localhost:8082 (pulls db) |
| `mail` | stalwart-mail | http://localhost:8091 |
| `talk` | talk-turn | udp 3478 (coturn) |
| `sim-bus` | mqtt | ws :8096 |

Start one profile at a time: `docker compose --profile <name> up -d`.

---

## 3. Simulation group — 10 bundles (profile `sim`, no dependencies)

| Bundle | Loopback ports (127.0.0.1) |
|---|---|
| sim-bundle-hardware | :9033 · :9001–:9005 |
| sim-bundle-pos | :9006–:9010 |
| sim-bundle-gate | :9011 · :9016 · :9021 |
| sim-bundle-chaos | :9012 · :9025 · :9026 · :9028 |
| sim-bundle-foyer | :9017 … (foyer/media range) |
| sim-bundle-a11y | a11y sim range |
| sim-bundle-data | data/finance range |
| sim-bundle-transit | :9034 |
| sim-bundle-payment | payment sim range |
| sim-bundle-mail | mail sim range |

- Fleet port window: 127.0.0.1:9001–9034.
- Start: `docker compose --profile sim up -d` (file `docker-compose.sim-bundles.yml`);
  requires the external network `cinemagsys_integration`.

---

## 4. Host payment simulators (ephemeral)

| Simulator | Endpoint |
|---|---|
| paypal | http://localhost:8181 |
| stripe | http://localhost:8182 |
| credit_card | http://localhost:8183 |
| mail | http://localhost:8184 (SMTP 2525) |

Started/stopped on demand via the controller script — nothing runs when not needed.

---

## 5. Production compose

| Stack | Endpoint |
|---|---|
| Production web | http://127.0.0.1:8090 |

Production is human-operated (AI-free). Dev/Test → Production handover only via a
frozen, checksummed handover package.

---

## 6. Gating rules (why Core never pulls Management/Simulation)

- Core services carry `profile: null` + `core_preset: true` → a Core start emits
  **zero** `--profile` flags.
- Management profiles start only when explicitly enabled (`--profile <name>` or
  `COMPOSE_PROFILES`).
- Simulation bundles use `profile: sim`, `stack: sim`, and declare no dependencies —
  fully independent of Core and Management.
- Cross-group dependency: `phpmyadmin` (tools) depends on Core `db` (auto-pulled).

See [05_ARCHITECTURE_MAP.md](05_ARCHITECTURE_MAP.md) §8 for the full group table.
