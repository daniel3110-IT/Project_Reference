# 11 — Project Planning Roadmap Index

> Mirror of the active project hub (`docs/project_planning/`): topic domains,
> wave registers, requirement folders and the Phase I future roadmap.
> Index-only. Date: 2026-12-31.

---

## 1. Hub collections

| Folder | Content |
|---|---|
| `topics/` | the 9-domain documentation hub + wave registers in `00_OPEN_TOPICS/` |
| `requirements/` | requirement folders (management center redesign, web-admin RBAC, full-stack waves, …) |
| `refactor_media_data_separation/` | wave register — media/data separation, clean schema, demo_data encapsulation, pluggable modules (8 `.md` files) |
| `future_roadmap/` | Phase I future roadmap — 200 feature specs F-001…F-200 across 6 files (incl. design-only Multi-Tenancy reference) |

---

## 2. The 9 topic domains

| # | Domain | Scope |
|---|---|---|
| 01 | `topics/01_Vision_and_Concept/` | vision, business model, personas, roadmap |
| 02 | `topics/02_Architecture_and_SystemDesign/` | C4, stack, ADRs, slice blueprints |
| 03 | `topics/03_Database_and_DataModels/` | ERD, schemas, indexing |
| 04 | `topics/04_Backend_and_API/` | API, auth & RBAC, webhooks |
| 05 | `topics/05_Frontend_and_UI_UX/` | UI architecture, design system |
| 06 | `topics/06_AI_and_Automation/` | AI use cases, dynamic pricing |
| 07 | `topics/07_Cinema_Domain_and_Features/` | ticketing, POS, gastronomy |
| 08 | `topics/08_DevOps_Security_and_Deployment/` | infra, CI/CD, security |
| 09 | `topics/09_Testing_QA_and_Operations/` | testing, QA, runbooks |

---

## 3. Key entry points

| Need | Read |
|---|---|
| Hub portal | `topics/README.md` |
| Implementation status tracker | `topics/09_Testing_QA_and_Operations/04_implementation_status_tracker.md` |
| Wave spec | `topics/_New_Topics.md` |
| Open topics & execution plans | `topics/00_OPEN_TOPICS/` |
| Implementation status | `topics/IMPLEMENTATION_STATUS.md` |
| Slice blueprints | `topics/02_Architecture_and_SystemDesign/slice_blueprints/_INDEX.md` |
| Wave master plan | `refactor_media_data_separation/00_MASTER_PLAN.md` |
| Future roadmap | `future_roadmap/01_TICKETING_POS_AND_GASTRO_ROADMAP.md` |

---

## 4. Future roadmap — Phase I (F-001 … F-200)

- **200 feature specs across 6 files** in `future_roadmap/`.
- Includes the design-only **Multi-Tenancy reference**
  (`05_ARCHITECTURE_PLATFORM_AND_MULTITENANCY_REFERENCE.md`) — notes that
  per-tenant stacks would breach the ≤15 sim budget and FinOps caps.
- Roadmap entries are specifications only — nothing implemented by default.

---

## 5. Lifecycle rules

| Rule | Statement |
|---|---|
| Active vs completed | active folders (`planning/`, `features/`, `processes/`, `design/`) hold ongoing work only; finished features move to `docs/completed/` |
| ≤ 2 `.md` files per root | details live in subfolders |
| Wave register | multi-wave task status lives in ONE register (`00_OPEN_TOPICS/`) |
| Naming | lowercase kebab-case / snake_case, English, revision prefix when revision-bound |

---

## 6. Related docs

- [09_DIRECTORY_STRUCTURE.md](09_DIRECTORY_STRUCTURE.md) — docs/ tree
- [05_ARCHITECTURE_MAP.md](05_ARCHITECTURE_MAP.md) — architecture map
