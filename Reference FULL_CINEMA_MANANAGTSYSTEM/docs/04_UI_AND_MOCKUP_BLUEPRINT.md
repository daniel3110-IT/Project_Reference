# 04 — UI & Mockup Blueprint (Reference)

> Abstract UI/design-system and mockup-scaffolding blueprint for a cinema
> booking/management platform. Zero raw code, zero secrets. Date: 2026-12-29

---

## 1. UI Architecture Overview

| Aspect | Choice |
|---|---|
| Rendering | Server-rendered templates (PHP views) — no SPA framework |
| Styling | Custom **`ch-*` design system** (CSS tokens + component classes) — no CDN, no build step |
| Scripting | Vanilla ES modules for progressive enhancement (seat map, filters, tabs) |
| Theming | Base theme + luxury scope class (`.ch-scope-lux`) + per-brand CSS layer |
| Localization | DE default, EN switch; every UI string via a bilingual translation helper |
| App modes | Same design system across modes: public website, management suite, POS kiosk, control center, signage display |
| Accessibility | Contrast-safe tokens, semantic landmarks, keyboard-operable seat map, screen-reader-friendly labels |

---

## 2. Design Tokens & Visual Identity (abstracted)

| Token group | Reference values (as patterns) |
|---|---|
| Canvas | Obsidian dark canvas (#090A0F base, #12141D surface) |
| Brand accent | Crimson → amber gradient as primary brand accent |
| Luxury scope | Champagne-toned override scope for premium areas (lounges, membership) |
| Seat classes | Per-class colour hex (e.g. blue = Standard, green = Comfort, orange = Loge, gold = Lounge) |
| Typography | System/self-hosted font stack (no external font CDN) |
| Spacing / radius | Tokenised spacing scale + consistent card/panel radii |
| States | success / warning / danger semantic colours used for booking + payment states |

**Reusable rule:** define colours ONLY as tokens; components reference tokens, never raw hex — the luxury scope then works as a pure token override.

---

## 3. Screen Inventory (route families)

### 3.1 Public website
| Screen family | Content |
|---|---|
| Home | Hero, current programme teasers, news ticker |
| Programme / schedule | Date tabs, collapsible day groups, live filter |
| Film detail | Poster, metadata, showtimes, trailer link, rating aggregate |
| Seat selection | Interactive seat map per hall, seat-class legend, couple-seat markers |
| Checkout / combo builder | Snacks & menus, voucher field, loyalty redemption, price summary |
| Account | Profile tabs, bookings, vouchers, membership status |
| Info pages | News, FAQ, gastronomy/bar, contact, knowledge-driven FAQ |
| Member area | Membership benefits (RBAC-scoped: staff never see membership offers) |

### 3.2 Management suite (admin)
| Screen family | Content |
|---|---|
| Dashboard shell | Panel navigation (accordion/collapsible), permission-mapped sub-pages |
| Programme admin | Films, screenings, halls, seat plans, specials |
| Booking admin | Reservations list, check-in/scan, cancellations |
| Pricing & loyalty admin | Pricing rules, loyalty ledger views |
| POS workspace | Film select, seat map, cart, tender, receipts, shift/Z-report |
| System & settings | Configurations, integrations, registry pages (POS terminals, displays) |
| Infrastructure views | Container status (read-only), simulation fleet, webhook queue |

### 3.3 Other app modes
| Mode | Screen |
|---|---|
| POS kiosk | Touch-first sales flow (lockable kiosk mode, offline fallback) |
| Control center | Stack/container control (desktop GUI counterpart) |
| Signage display | Foyer split layout, box-office columns, auditorium door, concession board (landscape/portrait) |
| Digital signage admin | Screens (pairing code), playlists, per-hall doors-open state |

---

## 4. Mockup Scaffolding Standard (`mockups/`)

### 4.1 Folder layout (create once per project)
```
mockups/
├── README.md          # naming conventions, screen inventory, breakpoints, mapping
├── wireframes/        # low-fidelity layout sketches (per screen family)
├── screens/           # high-fidelity screen mockups (final states)
├── components/        # reusable component mockups (buttons, cards, seat map cells)
└── assets/            # images, icons, colour swatches used by mockups
```

### 4.2 Naming conventions
| Artefact | Pattern | Example |
|---|---|---|
| Wireframe | `<area>_<screen>_<state>.png` | `public_seatmap_default.png` |
| Screen | `<area>_<screen>_<viewport>.png` | `admin_pos_desktop.png` |
| Component | `cmp_<component>_<variant>.png` | `cmp_seat_occupied.png` |
| Asset | `<kind>_<name>.<ext>` | `icon_ticket.svg` |

`area` ∈ public · admin · pos · control · signage · shared

### 4.3 Responsive breakpoints
| Breakpoint | Width | Use |
|---|---|---|
| Mobile | ≤ 640 px | single column, stacked programme list |
| Tablet | 641–1024 px | two columns, condensed admin shell |
| Desktop | 1025–1440 px | full layout, side panels |
| Wide | > 1440 px | POS/control layouts, signage previews |

### 4.4 Design-to-code implementation mapping
1. Mockup in `mockups/screens/` → implement with `ch-*` component classes + tokens only.
2. Component mockup in `mockups/components/` → shared partial/component, no page-specific styles.
3. Every implemented screen links back: screen name → route name → template file.
4. Before implementing any UI/frontend feature: inspect `mockups/` and `docs/design/` first (governance rule).

---

## 5. Accessibility Blueprint

| Area | Pattern |
|---|---|
| Seat map | Keyboard-operable grid (arrow keys + enter), ARIA labels per seat (row, column, class, state) |
| Contrast | Contrast-safe token pairs; dedicated contrast-stress simulation scenario in dev |
| Screen readers | Semantic landmarks, skip links, labelled form controls; screen-reader simulation scenario |
| Focus | Visible focus rings on all interactive elements (never outline: none without replacement) |
| Motion | Respect prefers-reduced-motion for animations |
| Reusable rule | A11y is verified via dedicated simulation scenarios (screenreader, contrast-stress, accessibility persona) — not only manual review |

---

## 6. UI Governance Rules (binding for future projects)

1. **Mockups first:** before implementing any UI/frontend feature, inspect `mockups/` and the design docs — implement against the mockup, not from memory.
2. **Tokens only:** no raw hex/px values in components; use the design-token layer (theme scope = token override).
3. **One design system:** all app modes (public, admin, POS, control, signage) use the same `ch-*` classes and tokens.
4. **No external UI dependencies:** no CDN, no CSS framework, no bundler — vanilla CSS/ES modules.
5. **Bilingual strings:** every visible string goes through the translation helper (DE default, EN switch).
6. **RBAC-aware UI:** hide membership offers from staff; permission-mapped navigation in the admin shell.
7. **Mockup lifecycle:** draft wireframes live in `mockups/wireframes/`; approved screens in `mockups/screens/`; finished design docs are archived per the docs lifecycle.

---

## 7. Reusable Takeaways

- A token-based custom CSS design system (`ch-*`) scales across 5+ app modes without a framework.
- Scope classes (e.g. luxury scope) implement theme variants as pure token overrides.
- Mockup folder conventions + naming patterns make design-to-code traceable (screen → route → template).
- Accessibility simulation scenarios keep a11y verifiable in CI-like dev flows.
- Documented UI governance prevents design drift when multiple AI agents implement UI slices.

