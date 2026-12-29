# Cosmetics Platform — What We've Covered So Far

> Coverage summary · last updated 2026-12-29 · **status: design approved, zero implementation code yet**
> Companion to [`superpowers/specs/2026-12-27-entities-design.md`](superpowers/specs/2026-12-27-entities-design.md) and [`erd/erd.md`](erd/erd.md).

---

## 1. The vision

A booking platform for cosmetics/beauty services. A customer books a service at a **Center** — a Salon, SPA, or beauty clinic — or with an independent **Stylist** who rents a chair inside a salon and works on their own. Reference products discussed: **Fresha, Booksy**.

## 2. Sessions so far

| Session | What happened |
|---|---|
| Design session (home project) | Brainstormed the domain model in conversation. You settled the core entities and the two booking modes. |
| Design-shaping session | Produced the design spec + a readable HTML page with diagrams. A builder check caught one real modeling bug (duplicated `kind`) and settled three gaps. Ended with two questions for you. |
| ERD session | Generated the four ERD deliverables (`.mmd`, `.md`, `.svg`, entities detail `.md`). Verified: **10 entities, 15 relationships, nothing orphaned**. Final visual validation of the SVG was cut off — still pending. |
| Business-logic session (2026-12-28) | You spotted the bug in "the owner creates the account". We settled the account-creation & membership flows (invite + request directions, jobless-stylist visibility tiers), updated the spec and every ERD deliverable, and produced `business-logic.html`. |
| Seat-mode settlement (2026-12-28) | You picked **A**: a renter's chair never joins the salon's seat pool. Also chose **GitHub Pages** for the project webpage — the site skeleton now lives in `docs/` (index + nav + sections). |
| Checklist pass (2026-12-29) | You went through all 16 calls: renamed the booking modes to **by_customer / by_center**, added the salon's **center-scoped read** over bookings, **overlap validation** at set-time on the global calendar, and the **removal-first** independence sequence. **Design approved.** |

## 3. The domain model (10 entities)

| Entity | Kind | What it is |
|---|---|---|
| **USER** | decided | One account per person, for life. Roles never live here. Soft-delete via ACTIVE \| DEACTIVATED. |
| **OPERATOR** | decided | The bookable service-performing identity. 1:1 with USER. A **Stylist is a kind of Operator, not a separate entity**. |
| **CENTER** | decided | The bookable business unit. One entity whose `type` covers SALON \| SPA \| BEAUTY_CLINIC \| STYLIST. No owner FK — ownership is an OWNER membership. |
| **MEMBERSHIP** | decided | The User ↔ Center edge. Everything per-salon lives here: kind (OWNER \| EMPLOYEE \| RENTER \| CUSTOMER), status (ACTIVE \| INVITED \| REQUESTED \| REMOVED \| REJECTED \| DEACTIVATED), offered skills, prices. |
| **SERVICE** | decided | Global catalog entry (nails, hair, facial, …) — one referenceable thing across all centers. |
| **OFFERING** | proposal | Center × Service with price, duration, and the `booking_mode` (BY_CUSTOMER \| BY_CENTER, per service, center default as fallback). |
| **OPERATOR_SERVICE** | proposal | Which services an operator offers at a specific center, with optional own price. |
| **SCHEDULE_BLOCK** | proposal | One calendar entry on an operator's **one global calendar**, tagged with the salon it belongs to (renter's "2 days Salon A, 2 days Salon B"). |
| **BOOKING** | proposal | Customer × center × service × operator × time slot. `operator_id` nullable at creation — hidden-but-assigned in seat mode. |
| **ROLE_CHANGE_REQUEST** | proposal | The lifecycle materialized: operator → independent stylist or salon owner, reviewable, account persists. |

**Derived, not stored:** the **seat pool** (a center's employed operators' WORKING blocks with gaps), the **visibility tiers** (active / jobless-searchable / plain, from memberships + own Stylist CENTER), and **`OPERATOR.kind`** (INDEPENDENT iff a RENTER membership or own Stylist CENTER, else EMPLOYEE).

## 4. Decisions you made

- **Two booking modes**: customers pick their operator, *or* the salon runs **seat mode** — the customer books an available seat at a time and the system silently assigns an operator (your 3-nailists example).
- **Every Operator is a User** — one account, many roles across salons (operator at Salon A, customer at Salon B).
- **Two kinds of operator, split by who owns the calendar**:
  - **Employee** — belongs to exactly one salon; salon manages hours; part of that salon's seat pool.
  - **Independent (chair-renter)** — owns her schedule; may rent at 1+ salons; one global calendar prevents double-booking across salons automatically.
- **Role-change lifecycle**: operator → independent stylist → salon owner, without losing the account. Removal = membership status change / soft-delete, so comebacks are easy. Employment ends first (removal or leaving), *then* the independence request is filed (agreed 2026-12-29).
- **Booking modes named by you**: **by_customer** (she picks her operator) vs **by_center** (the system assigns from the seat pool, hidden), per service with a center default.
- **Center-scoped read**: a salon's owner sees every booking at her center — including her renters' chairs — read-only; other centers stay invisible.
- **Overlap validation**: every calendar edit is checked against the operator's global calendar; overlapping intervals are rejected at set-time with a message naming the conflict — same-day, non-overlapping intervals are fine.

## 5. Account creation & membership flows (agreed 2026-12-28)

You spotted the bug: if the owner created the User record for an employee or renter, the owner would *own* that identity — removing a renter over gossip could destroy her account. The fix we agreed:

- **Accounts are self-created.** No one ever creates a User for someone else. The owner creates *invitations*; the person signs up herself and accepts.
- **Relationships are two-sided.** A MEMBERSHIP becomes ACTIVE only after both parties act: invite + accept (owner → person) or request + accept (person → salon). Employees are invite-only; **renters flow either way** (you: the stylist may have made the deal offline already — the request just records it on the platform).
- **Visibility is derived.** Active stylist (≥1 accepted seat or own Stylist CENTER) → lists + map. **Jobless stylist** (profile done, no seat) → hidden from lists and map, but searchable and her profile viewable; she gets the "profile completed, but you won't be shown until a salon accepts you" notice. Plain user → nothing shown.
- **Removal is a status change.** The owner can take the chair away, never the person: the removed renter keeps her account, calendar, and history, and can accept an invite elsewhere or go independent (ROLE_CHANGE_REQUEST).
- **The fake-stylist case is closed:** a random signup is just a customer. She cannot appear under a salon without that salon's accepted invite or request. Verification for independent storefronts is deferred to a later design.

Full details: [`business-logic.html`](business-logic.html).

## 6. Seat mode for renters — settled (A)

You picked **A (2026-12-28)**: a renter's chair never joins a salon's seat pool; customers always book her directly, at her own prices. The seat pool stays employees-only. (B — her chair joins the pool on her tagged days — was considered and dropped; reopening it is a one-flag change.)

## 7. Explicitly out of scope (this design)

Payments, notifications, reviews, marketing, frontend — later designs. The seat-allocation *algorithm* (which employee gets the seat) is left to the builder. The independent-storefront verification gate is deferred to a later design. Stack, deployment, and locale are still undecided.

## 8. Deliverables on disk

```
~/projects/cosmetics-platform/docs/
├── coverage.md                                        ← this file
├── index.html                                         ← the project webpage: home + nav + section cards
├── entities-design.html                                ← readable page: ER + entity cards + booking-mechanism + seat-mode comparison
├── business-logic.html                                 ← readable page: the flows, short version first, then in full
├── erd.html                                            ← readable ERD page (diagram + notes; sources in erd/)
├── superpowers/specs/2026-12-27-entities-design.md     ← the full design spec (intent, goals, anti-goals, model, flows, 16-call checklist)
└── erd/
    ├── erd.mmd                                         ← standalone Mermaid source
    ├── erd.md                                          ← summary + Mermaid diagram + notes
    ├── erd.svg                                         ← hand-rendered diagram (mermaid-cli unavailable: no Node)
    └── entities.md                                     ← every entity in detail, with the reasoning behind its shape
```

## 9. What's next

1. **The design is approved (2026-12-29).** Next step: the **implementation plan** — stack and locale choices come first.
2. The independent-storefront verification gate needs its own design later.
3. Finish the visual validation of the site pages (Firefox snap lock blocked the screenshot approach last time).
