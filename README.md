# cosmetics-platform

Design documentations for the Cosmetics Platform — a booking platform for cosmetics and beauty services. A customer books a service at a **Center** (a Salon, SPA, or beauty clinic) or with an **independent Stylist** who rents a chair inside a salon and works on her own.

> Documentations here only — **no implementation code yet**.

## The webpage

The project webpage is hosted on GitHub Pages:

**https://theincondensable.github.io/cosmetics-platform/**

- **Business Logic** — account creation & membership flows ([docs/business-logic.html](docs/business-logic.html))
- **Entities** — the 10-entity model, the two booking modes, and the calls checklist ([docs/entities-design.html](docs/entities-design.html))
- **ERD** — the entity-relationship diagram with notes ([docs/erd.html](docs/erd.html))

## Repository layout

- `docs/superpowers/specs/` — the design specs (source of truth)
- `docs/erd/` — ERD sources (`.mmd`, `.svg`, `.md`)
- `docs/coverage.md` — summary of everything decided so far

New design eras (payments, notifications, reviews, …) will each get their own page in `docs/` and a card on the homepage.
