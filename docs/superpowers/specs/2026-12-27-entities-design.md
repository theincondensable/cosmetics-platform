# Cosmetics Platform — Entity Design

- Date: 2026-12-27
- Status: approved (2026-12-29)
- Context: design sessions in Claude Code (home project). No codebase exists yet.

## Intent and why

A booking platform for cosmetics/beauty services. A customer books a service at a Center — a Salon, SPA, or beauty clinic — or with an independent Stylist who rents a chair inside a salon and works on their own. The model must handle one person in many roles (customer at one salon, employee at another, independent stylist at two salons at once) and two booking modes: the customer picks the operator, or the salon allocates a seat from its operators' schedules.

## Goals

- One CENTER entity whose type covers Salon, SPA, beauty clinic, and Stylist.
- One USER account per person; every role is a membership, never a duplicate account.
- Both booking modes: **by_customer** (the customer picks the operator) and **by_center** (seat allocation) — named by the partner.
- Employee operators vs independent chair-renters; renters at 1+ salons with self-owned schedules tagged per salon.
- Lifecycle: operator → independent stylist → salon owner without losing the account; removal via deactivation/soft-delete.

## Non-goals (this design)

- Payments, notifications, reviews, marketing, frontend — later designs.
- The seat-allocation *algorithm* (which employee gets the seat) — left to the builder.

## Anti-goals

- Stylist as a separate account type (forces identity migration later).
- Per-salon duplicate profiles of the same person.
- A booking model that cannot express "no operator choice".

## Constraints

- None stated by the partner yet (stack, deployment, locale specifics undecided).
- Prior art discussed: Fresha, Booksy.

## Approaches

The overall entity split was settled in conversation (User / Center / Operator / Membership / Service). The seat-mode fork for independent renters is settled (2026-12-28):

**A — The stylist's chair is hers. (settled — the partner's pick)**
One global calendar per operator. A renter's schedule blocks are tagged with the salon they belong to (2 days Salon A, 2 days Salon B). Her chair is never part of a salon's seat pool; customers always book her directly, at her own prices. Seat allocation fills only the salon's employed operators' seats.
Trade-off: the salon cannot fill her gaps; that chair's utilization is hers to manage.

**B — Her chair joins the pool on her days there. (considered, dropped)**
During blocks tagged for a salon, her capacity also becomes bookable through that salon's seat allocation.
Trade-off: higher chair utilization, but it blurs who the customer booked with and the seat pool must handle renter-vs-employee filling rules.

A keeps the "works independently" promise intact and the pool simple. Reopening B is a one-flag change in the model.

## The model

Decisions the partner made are stated as such; everything else is my call, marked `[my call]`.

### Entities

**USER** — one account per person. Every Operator is a User; a person can be a customer at some centers and an operator at others. `[my call]` fields: name, phone, email, auth, account status (ACTIVE | DEACTIVATED). Deactivation is the soft-delete the partner asked for; reactivation possible.

**CENTER** — the bookable business unit. `type`: SALON | SPA | BEAUTY_CLINIC | STYLIST (the partner's four types). A Stylist-type Center is an independent professional's own storefront. `[my call]` fields: name, type, profile, `default_booking_mode` (BY_CUSTOMER | BY_CENTER, overridable per offering). Ownership is a MEMBERSHIP of kind OWNER — no separate owner FK (settled: "remove membership at salon A, create Center + owner membership"). `[my call]` An independent operator's direct-booking channel is their own Stylist-type CENTER, auto-created when they become independent; even while renting at salons, direct bookings route through it.

**OPERATOR** — the service-performing identity, 1:1 with USER (settled: "A Stylist is an Operator after all, and every Operator should be a User"). Profile: name, photo, bio. Skills: services they can perform (nails, hair, …). A **Stylist is an Operator who works independently**, not a separate entity. The employee/renter kind lives on MEMBERSHIP `[my call]` — one person could be employed at one salon and rent at another — and `OPERATOR.kind` is derived: INDEPENDENT when they hold a RENTER membership or their own Stylist-type CENTER, else EMPLOYEE. The OPERATOR page is created when a person declares herself a stylist and completes the profile; until then she is only a USER (agreed 2026-12-28).
- EMPLOYEE: belongs to exactly one salon; the salon manages their hours; part of the salon's seat pool.
- INDEPENDENT: self-owned schedule; may rent chairs at 1+ salons; blocks tagged per salon.

**MEMBERSHIP** — the edge between User and Center. `kind`: OWNER | EMPLOYEE | RENTER | CUSTOMER. `status`: ACTIVE | INVITED | REQUESTED | REMOVED | REJECTED | DEACTIVATED — INVITED and REQUESTED are the two pending directions of the flows below (agreed 2026-12-28); `user_id` is nullable until an invitee claims the row. Per-salon operator data (settled): which of their skills are offered at that salon, their prices there (the salon's price list, or their own), their kind (employee or chair-renter). `[my call]` CUSTOMER memberships are optional, created implicitly (history, favorites); BOOKING references user and center directly and needs no membership.

**SERVICE** — global catalog entry (nails, hair, …). Per-center reality lives in offerings.

**OFFERING** `[my call]` — Center × Service with price and duration. The `booking_mode` (BY_CUSTOMER | BY_CENTER) lives here (my call) so a salon can set the mode per service, with the center's `default_booking_mode` as fallback.

**OPERATOR_SERVICE** `[my call, naming]` — which services a specific operator offers at a specific center, with optional own price when it differs from the salon's list. Ties a MEMBERSHIP to SERVICES. `[my call]` When a customer explicitly picks an operator, the booking prices at the operator's own price; in seat mode the salon's OFFERING price applies.

**SCHEDULE_BLOCK** `[my call]` — an operator's calendar entry: starts_at, ends_at, kind (WORKING | BOOKED | UNAVAILABLE), and a nullable `membership_id` that tags which salon a renter's block belongs to. Employees have one membership, so the salon manages those blocks. BOOKED blocks point at a BOOKING.

**BOOKING** `[my call]` — customer books: center, offering/service, customer (user_id), `operator_id` (nullable at creation; in seat mode the system fills it — the "hidden-but-assigned operator" from the conversation), status, starts_at, ends_at.

**ROLE_CHANGE_REQUEST** `[my call]` — the lifecycle the partner described: an operator requests to become an independent Stylist or a Salon Owner. On approval, membership kind and schedule ownership change; the User account persists.

**Seat pool** — a derived concept, not an entity `[my call]`: the set of a center's EMPLOYEE operators with WORKING gaps. Seat-allocation mode = `booking_mode` BY_CENTER; the system assigns `BOOKING.operator_id` from the pool and the customer never sees a choice (the partner's 3-nailists example).

### Relationships

```mermaid
erDiagram
    USER ||--o| OPERATOR : "has operator profile"
    USER ||--o{ MEMBERSHIP : "joined as"
    CENTER ||--o{ MEMBERSHIP : "has"
    CENTER ||--o{ OFFERING : "offers"
    SERVICE ||--o{ OFFERING : "offered as"
    MEMBERSHIP ||--o{ OPERATOR_SERVICE : "offers at this center"
    SERVICE ||--o{ OPERATOR_SERVICE : ""
    OPERATOR ||--o{ SCHEDULE_BLOCK : "calendar"
    MEMBERSHIP ||--o{ SCHEDULE_BLOCK : "renter block tagged per salon"
    USER ||--o{ BOOKING : "customer books"
    CENTER ||--o{ BOOKING : "at"
    SERVICE ||--o{ BOOKING : "for"
    OPERATOR ||--o{ BOOKING : "performs (chosen or assigned)"
    USER ||--o{ ROLE_CHANGE_REQUEST : "requests"
```

(Seat mode settled as A: renter-tagged blocks never join a salon's seat pool.)

## Account creation & membership flows (added 2026-12-28, agreed in conversation)

Three rules settle who creates what:

1. **Accounts are self-created.** A USER record is only ever created by the person herself signing up — never by a salon owner for an employee or renter. The owner creates *invitations*, not accounts.
2. **Relationships are two-sided.** A MEMBERSHIP becomes ACTIVE only after both parties act: invite + accept (owner → person) or request + accept (person → salon). Employees are invite-only; renters flow either way (the partner's call: the stylist may have made the deal offline already — the request just records it on the platform).
3. **Visibility is derived.** Where an operator appears (lists, map, search) is computed from her memberships and own CENTER — never stored.

Flows:

- **Customer**: signs up → USER only, no membership (CUSTOMER memberships stay optional/implicit).
- **Salon owner**: signs up → creates her Salon page → MEMBERSHIP kind OWNER, ACTIVE (founder, no invitation needed).
- **Employee**: owner sends an invite → MEMBERSHIP kind EMPLOYEE, status INVITED, `user_id` null → the person signs up (her own USER) and accepts → ACTIVE. Declined or revoked → REJECTED.
- **Renter — owner invites**: same as the employee flow, with kind RENTER.
- **Renter — stylist requests**: a stylist with a completed profile sends a seat request to a salon → MEMBERSHIP kind RENTER, status REQUESTED → owner accepts → ACTIVE. Declined or cancelled → REJECTED. If an INVITED and a REQUESTED row exist for the same pair, the first acceptance settles it and the other row is dropped.
- **Stylist onboarding**: a person declares herself a stylist and completes her profile → her OPERATOR page is created (1:1 with USER). She is asked which salon she works for now; answering creates a REQUESTED row to that salon. Skipping shows the notice: profile completed, but she will not appear in the Stylists List until a salon accepts her seat — she is an inactive/jobless stylist. She can send a request any time later.
- **Removal**: owner removes someone → MEMBERSHIP status REMOVED. The person keeps her USER, OPERATOR page, global calendar, and booking history; her chair disappears from the salon's page. She can accept an invite elsewhere, request a seat elsewhere, or request independence (ROLE_CHANGE_REQUEST → her own Stylist CENTER). The owner can take the chair away, never the person. Her future SCHEDULE_BLOCKs tagged to that membership become void.
- **Visibility tiers** (derived, like the seat pool): **active** — at least one ACTIVE RENTER membership or her own Stylist CENTER → shown in lists and on the map; **jobless** — OPERATOR page exists but no active seat → hidden from lists and the map, searchable by name, profile viewable; **plain user** — no OPERATOR page → nothing shown. A removed employee lands in the jobless tier by the same rule. A random signup is therefore just a customer: she cannot appear under a salon without that salon's accepted invite or request. The verification gate for independent storefronts is deferred to a later design.

## What's left to the builder

- The seat-allocation algorithm (earliest gap, round-robin, …).
- ID/audit strategy, soft-delete mechanics, auth and role enforcement.
- Timezone handling for schedule blocks and bookings.
- Whether BOOKING snapshots price/duration at booking time (my lean: yes).

## Calls I made (check these while reading)

1. Seat mode for renters: Approach A (her chair is not in the salon's pool) — settled with the partner, 2026-12-28.
2. `booking_mode` BY_CUSTOMER | BY_CENTER on OFFERING, `default_booking_mode` on CENTER (named by the partner, 2026-12-29).
3. BOOKING carries a hidden assigned `operator_id` in seat mode. Center-scoped read visibility (agreed): a salon's owner sees every booking at her center — including her renters' bookings on her chairs — read-only; bookings at other centers stay invisible.
4. SCHEDULE_BLOCK has a nullable membership tag for renter blocks. Overlap validation (agreed): any calendar edit is checked against the operator's global calendar; overlapping intervals are rejected with a message naming the conflict — same-day, non-overlapping intervals are fine.
5. OPERATOR_SERVICE join for per-center offered skills and own prices.
6. ROLE_CHANGE_REQUEST entity for the lifecycle. Sequence (agreed): employment ends first (owner removes / person leaves → REMOVED), then the request to become INDEPENDENT (or OWNER) is reviewed and approved.
7. Ownership is a MEMBERSHIP of kind OWNER; no separate owner FK on CENTER.
8. The seat pool is derived from employee schedules, never stored.
9. Employee/renter kind lives on MEMBERSHIP; `OPERATOR.kind` is derived.
10. An independent operator's direct bookings route through their own Stylist-type CENTER, auto-created when they become independent.
11. Explicit operator choice prices at the operator's own price; seat mode at the salon's OFFERING price.
12. CUSTOMER memberships are optional and created implicitly.
13. MEMBERSHIP gains INVITED | REQUESTED | REJECTED and a nullable `user_id` until claimed (agreed 2026-12-28).
14. Accounts are self-created; memberships form by invite+accept or request+accept — employees invite-only, renters both directions (agreed 2026-12-28).
15. Operator visibility tiers (active / jobless-searchable / plain) are derived, never stored (agreed 2026-12-28).
16. Independent-storefront verification is deferred to a later design (agreed 2026-12-28).
