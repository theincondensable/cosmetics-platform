# Cosmetics Platform — Entities, in Detail

Every entity in the design, what it carries, how it connects, and **why it is shaped the way it is**.

> Source: `docs/superpowers/specs/2026-12-27-entities-design.md` · design state 2026-12-29 · **approved** · no code yet.
> Markers: **decided** = settled with the owner in our design sessions · **proposal** = added by Claude, pending the owner's veto (see the 12-item calls list in the spec).
> The account-creation & membership flows (invite/request directions, visibility tiers) were agreed 2026-12-28.
> Seat mode for renters is settled as **Approach A** (2026-12-28): her chair never joins a salon's seat pool.

---

## USER — *decided*

The account. One per person, for the person's whole life on the platform.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| name | string | | |
| phone | string | | |
| email | string | | |
| auth | string | | credentials handle |
| status | string | | ACTIVE \| DEACTIVATED |

**Relationships**
- 1 ↔ 0..1 OPERATOR (*has profile*)
- 1 ↔ N MEMBERSHIP (*joined as*)
- 1 ↔ N BOOKING (*customer books*)
- 1 ↔ N ROLE_CHANGE_REQUEST (*requests*)

**Why this shape**
One account per person regardless of role. The same person books as a customer at one salon and works as an operator at another, so role can never live on the account — it lives on memberships. Deactivation is the soft-delete you asked for: a salon owner can remove someone, but that person's account can come back for a new business instead of being recreated.

---

## OPERATOR — *decided*

The service-performing identity: the person customers book, with a bio, photo, and skills.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| user_id | int | FK → USER, unique | 1:1 — every operator is a User |
| bio | string | | profile |
| photo | string | | profile |

**Relationships**
- 1 ↔ 1 USER (*has profile*)
- 1 ↔ N SCHEDULE_BLOCK (*calendar*)
- 0..N ↔ 0..1 BOOKING (*performs* — chosen or hidden-assigned)

**Why this shape**
A separate entity rather than a field on USER because operators carry bookable data (profile, skills) that customers browse. 1:1 with USER because you said "every Operator should be a User" — one account, one operator identity, no duplicate logins. A **Stylist is not a separate entity**: independence is a way of working, expressed by the membership kind (RENTER) and by owning a Stylist-type CENTER. `OPERATOR.kind` (EMPLOYEE/INDEPENDENT) is *derived* from those memberships **[proposal]** — one person could in principle be employed at one salon while renting at another, which a single stored kind cannot express. The OPERATOR page is created when a person declares herself a stylist and completes her profile; until then she is only a USER (agreed 2026-12-28).

---

## CENTER — *decided*

The bookable business unit. One entity whose type covers your four kinds: Salon, SPA, beauty clinic, and Stylist.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| name | string | | |
| type | string | | SALON \| SPA \| BEAUTY_CLINIC \| STYLIST |
| default_booking_mode | string | | BY_CUSTOMER \| BY_CENTER — fallback for the per-service mode |

**Relationships**
- 1 ↔ N MEMBERSHIP (*has*)
- 1 ↔ N OFFERING (*offers*)
- 1 ↔ N BOOKING (*at*)

**Why this shape**
A type enum instead of four subclasses because all four types share the same machinery — offerings, memberships, bookings — and only differ in which roles apply. The **Stylist type** gives an independent professional her own bookable storefront, so "book the stylist" and "book the salon" run through one code path. There is **no owner_id FK**: ownership is an OWNER membership, matching the lifecycle you described — when an operator creates her own salon, you remove the old membership and create a CENTER plus an OWNER membership. Nothing else to maintain. **[proposal]** An independent operator's direct-booking channel is her own Stylist-type CENTER, auto-created when she goes independent; even while renting at salons, direct bookings route through it.

---

## MEMBERSHIP — *decided*

The edge between a User and a Center. Everything that differs *per salon* lives here.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| user_id | int | FK → USER, nullable | null while INVITED, until the invitee claims it |
| center_id | int | FK → CENTER | |
| kind | string | | OWNER \| EMPLOYEE \| RENTER \| CUSTOMER |
| status | string | | ACTIVE \| INVITED \| REQUESTED \| REMOVED \| REJECTED \| DEACTIVATED |

**Relationships**
- N ↔ 1 USER (*joined as*)
- N ↔ 1 CENTER (*has*)
- 1 ↔ N OPERATOR_SERVICE (*offers here*)
- 1 ↔ N SCHEDULE_BLOCK (*renter block tagged*)

**Why this shape**
The edge table carries the per-salon operator data you specified — which skills are offered at that salon, the prices there (the salon's list or the operator's own), and employee vs chair-renter. Putting kind here (EMPLOYEE \| RENTER) instead of on the operator **[proposal]** is what lets one person be employed at Salon A while renting at Salon B. Status implements removal without destroying history, plus the two pending directions agreed 2026-12-28: **INVITED** (owner sent an invite, person hasn't accepted) and **REQUESTED** (stylist asked for a seat, owner hasn't accepted). A membership becomes ACTIVE only when both parties have acted — the owner can never mint an account for someone, and a stylist can never attach herself to a salon uninvited. **[proposal]** CUSTOMER memberships are optional, created implicitly (history, favorites) — a BOOKING references user and center directly and needs no membership.

---

## SERVICE — *decided*

The global catalog entry: nails, hair, facial, …

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| name | string | | |
| category | string | | |

**Relationships**
- 1 ↔ N OFFERING (*offered as*)
- 1 ↔ N OPERATOR_SERVICE (*performed as*)
- 1 ↔ N BOOKING (*for*)

**Why this shape**
A global catalog so "nails" is one referenceable thing across centers — you said both Salon and Stylist have their own services, which is exactly what OFFERING expresses: the same catalog item, priced and configured differently per center.

---

## OFFERING — *proposal*

A Center × Service with the price, duration, and booking-mode switch.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| center_id | int | FK → CENTER | |
| service_id | int | FK → SERVICE | |
| price | decimal | | |
| duration_minutes | int | | |
| booking_mode | string | | BY_CUSTOMER \| BY_CENTER — the two booking modes, per service |

**Relationships**
- N ↔ 1 CENTER (*offers*)
- N ↔ 1 SERVICE (*offered as*)

**Why this shape**
Price and duration belong to the pairing, not to either side alone. The `booking_mode` lives *here* (not only on the center) because your 3-nailists scenario says the salon decides per service whether customers may pick an operator — **BY_CUSTOMER**: the customer picks her operator, then a time; **BY_CENTER**: the customer picks service + time and the system assigns from the seat pool. Per-service granularity, with the center's `default_booking_mode` as fallback. (The names are yours, 2026-12-29.)

---

## OPERATOR_SERVICE — *proposal*

Which services a specific operator offers at a specific center, with an optional own price.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| membership_id | int | FK → MEMBERSHIP | scopes to one salon |
| service_id | int | FK → SERVICE | |
| own_price | decimal | nullable | when the operator prices herself |

**Relationships**
- N ↔ 1 MEMBERSHIP (*offers here*)
- N ↔ 1 SERVICE (*performed as*)

**Why this shape**
It ties skills to a *membership* rather than to the operator globally, because "which services you offer" and "at which price" can differ per salon — a renter prices herself; an employee follows the salon's list. **[proposal]** Pricing precedence: when a customer explicitly picks an operator, the booking prices at the operator's own price; in seat mode the salon's OFFERING price applies.

---

## SCHEDULE_BLOCK — *proposal*

One calendar entry on an operator's global calendar.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| operator_id | int | FK → OPERATOR | |
| membership_id | int | FK → MEMBERSHIP, nullable | renter blocks tagged with their salon |
| booking_id | int | FK → BOOKING, nullable | BOOKED blocks point at a booking |
| starts_at / ends_at | datetime | | |
| kind | string | | WORKING \| BOOKED \| UNAVAILABLE |

**Relationships**
- N ↔ 1 OPERATOR (*calendar*)
- N ↔ 1 MEMBERSHIP (*renter block tagged*)
- N ↔ 1 BOOKING (*reserved as*)

**Why this shape**
One global calendar per operator, not per salon, so a booking at Salon A automatically blocks availability at Salon B — no double-booking between two salons that share a renter. The nullable `membership_id` tags which salon a renter's block belongs to, implementing your "2 days Salon A, 2 days Salon B" schedule. Employees have one membership, and the salon manages those blocks. **Overlap validation (agreed 2026-12-29):** any calendar edit is checked against the operator's global calendar, and overlapping intervals are rejected with a message naming the conflict — same-day, non-overlapping intervals are fine (10:00–16:00 at Salon A, 18:00–21:00 at Clinic A is legal). Seat mode is settled as A, so renter blocks never join a salon's seat pool and this entity needs no extra flag; reopening B would add a `joins_seat_pool` flag on renter-tagged blocks.

---

## BOOKING — *proposal*

A customer books a service at a center, with or without a chosen operator.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| user_id | int | FK → USER | the customer |
| center_id | int | FK → CENTER | |
| service_id | int | FK → SERVICE | |
| operator_id | int | FK → OPERATOR, nullable | null at creation; hidden in seat mode |
| starts_at / ends_at | datetime | | |
| status | string | | |

**Relationships**
- N ↔ 1 USER (*customer books*)
- N ↔ 1 CENTER (*at*)
- N ↔ 1 SERVICE (*for*)
- N ↔ 0..1 OPERATOR (*performs*)
- 1 ↔ N SCHEDULE_BLOCK (*reserved as*)

**Why this shape**
It references customer, center, and service directly — no customer membership required. `operator_id` is nullable at creation because of your two modes: in **by_customer** the customer fills it by picking; in **by_center** the system fills it from the pool and the customer never sees who — the "hidden-but-assigned operator" you described. A BOOKING reserves the BOOKED schedule blocks it occupies. **Center-scoped read visibility (agreed 2026-12-29):** a salon's owner sees every booking at her center — including her renters' bookings on her chairs — read-only, so she knows what happens on her chair; she never sees a renter's bookings at other centers.

---

## ROLE_CHANGE_REQUEST — *proposal*

The lifecycle you described, materialized: an employee asks to become an independent stylist or a salon owner.

| Attribute | Type | Constraint | Note |
|---|---|---|---|
| id | int | PK | |
| user_id | int | FK → USER | |
| from_kind | string | | |
| to_kind | string | | INDEPENDENT \| OWNER |
| status | string | | |

**Relationships**
- N ↔ 1 USER (*requests*)

**Why this shape**
A request entity rather than an instant mutation: the transition is reviewable, and on approval it changes membership kind and schedule ownership — remove the old membership, create a Stylist CENTER or an OWNER membership — while the User account persists, exactly as you described ("the User still exists, before that, the recent Salon Owner removed her as the Operators of that Salon"). **Sequence (agreed 2026-12-29):** employment ends first — the owner removes her, or she leaves (membership → REMOVED) — and *then* the independence request is filed and reviewed. The exit agreement between the two sides is a later policy design; the model records the end.

---

## Derived, not stored

- **Seat pool** — a center's fillable capacity: its *employed* operators' WORKING blocks with gaps. Computed on demand; storing it would mean keeping an entity in sync with schedules for no reason.
- **OPERATOR.kind** — derived from memberships (RENTER membership or own Stylist CENTER ⇒ INDEPENDENT, else EMPLOYEE).
- **Visibility tiers** (agreed 2026-12-28) — where an operator appears is computed, never stored: **active** (≥1 ACTIVE RENTER membership or her own Stylist CENTER) ⇒ in lists and on the map; **jobless** (OPERATOR page exists, no active seat) ⇒ hidden from lists and the map, searchable by name, profile viewable; **plain user** (no OPERATOR page) ⇒ nothing shown. A removed employee lands in the jobless tier by the same rule.

## Settled

**Seat mode for renters — A (2026-12-28).** Her chair is never in the salon's pool; customers always book her directly, at her own prices. B (her chair joins the pool on her tagged days) was considered and dropped; reopening it is a one-flag change (`joins_seat_pool` on renter-tagged SCHEDULE_BLOCKs).
