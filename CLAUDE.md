# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

The Cosmetics Platform — a booking platform for cosmetics/beauty services (a customer books a service at a Center: Salon, SPA, beauty clinic — or with an independent Stylist who rents a chair in a salon). Reference products: Fresha, Booksy.

The repo holds two things:
1. **Design documentation** (`docs/`) — the source of truth for the product, and also the GitHub Pages site (site root = `docs/`; it rebuilds automatically on every push to `master`).
2. **The Core service** (from Plan 1 onward) — a Java/Spring Boot REST API. **As of 2026-12-29 no implementation code exists yet.** Do not assume a codebase; check the plan first.

The owner is non-technical and product-minded: they decide *what* (locale, flows, mode names, scope); you decide *how* and record every decision in the spec.

## Read first, in this order

1. `docs/coverage.md` — session history and every decision so far
2. `docs/superpowers/specs/2026-12-27-entities-design.md` — the approved design (16 settled calls)
3. `docs/superpowers/plans/2026-12-29-core-foundations.md` — Plan 1: 13 TDD tasks for the Core foundations. **Bookings = Plan 2, role-change lifecycle = Plan 3 (not yet written).**
4. `docs/business-logic.html` — the account/membership flows (invite + request directions, visibility tiers, removal)
5. `docs/erd/erd.md` — the entity-relationship diagram

The website is at https://theincondensable.github.io/cosmetics-platform/ (`docs/index.html` is the hub; one page per design "era", shared nav + berry design tokens).

## Domain model in one breath

10 entities: USER, OPERATOR (1:1 with USER; the page is created when someone declares herself a stylist), CENTER (one entity, `type` covers SALON | SPA | BEAUTY_CLINIC | STYLIST; owned via an OWNER membership, no owner FK), MEMBERSHIP (the user↔center edge, all per-salon data), SERVICE (global catalog), OFFERING (center × service with price/duration/booking mode), OPERATOR_SERVICE (per-membership skills + own price), SCHEDULE_BLOCK (one **global** calendar per operator, nullable membership tag), BOOKING (Plan 2), ROLE_CHANGE_REQUEST (Plan 3).

**Derived, never stored:** the seat pool, the visibility tiers (active / jobless-searchable / plain), and `OPERATOR.kind`.

Exact enum strings are pinned in the plan's **Global Constraints** (booking modes `BY_CUSTOMER | BY_CENTER`, membership statuses incl. `INVITED | REQUESTED`, etc.). Copy values from there — never invent or rename them.

Key settled rules: accounts are self-created (invites carry only a phone); a membership becomes ACTIVE only after both parties act; employees are invite-only, renters flow either direction; seat mode is A (renter chairs never join a seat pool); independence comes after employment ends (REMOVED); salon owners read all bookings at their center, read-only; calendar edits are validated against the global calendar (overlaps rejected at set-time).

## Stack & environment (decided 2026-12-29)

- Core service: **Java 25** (installed), **Spring Boot 4.0.x**, **Maven 3.9.12** (installed), **PostgreSQL 18** (installed; tests use Testcontainers `postgres:18-alpine`), Spring Data JPA + Flyway, Spring Security (JWT, HMAC), **ICU4J** for Jalali/Persian, i18n **fa + en from day one** (default fa), prices `decimal(12,2)` + currency (default `IRT`), API-first JSON under `/api/v1`, package root `ir.cosmetics.core`. Payments/SMS/notifications/frontend are **separate future services**.
- Docker is available; `gh` CLI is **not** (network blocks its download) — `git push` works via HTTPS with stored credentials (`credential.helper store`).
- Branch is **`master`** (matches the GitHub Pages config). Remote: `origin`.

## Commands (once Plan 1 Task 1 exists)

```bash
mvn test                      # all tests
mvn test -Dtest=HealthIT      # single test — the per-task pattern in the plan
mvn spring-boot:run           # run the API
```

App config: `DB_URL` / `DB_USER` / `DB_PASSWORD` (localhost defaults), dev OTP code `app.otp.dev-code=12345`, JWT secret/ttl in `app.jwt.*`.

## Repo workflow

- Design sessions write specs to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and plans to `docs/superpowers/plans/`. Implementations follow the plan task-by-task (see the plan header for the required execution skill).
- Every design decision is folded into **all** of: the spec, `docs/erd/*`, `docs/coverage.md`, and the readable HTML pages (nav + home cards). A new design era = a new page + a nav entry + a card on `index.html`, reusing the existing berry design tokens.
- Commit and push after each task/change; commit messages end with `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
- The owner approves designs and major scope choices before implementation — don't start building something undecided.
