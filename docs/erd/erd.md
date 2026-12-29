# Cosmetics Platform — Entity Relationship Diagram

> Design state · 2026-12-29 (**approved**) · generated from `docs/superpowers/specs/2026-12-27-entities-design.md`
> No implementation code exists yet — this ERD documents the design as written.
> Legend: entities marked **[proposal]** were added by Claude; the others were decided with the owner.
> Agreed 2026-12-28: membership invite/request directions, visibility tiers (derived). Settled: seat mode for renters = A.
> Approved 2026-12-29: booking_mode BY_CUSTOMER/BY_CENTER, center-scoped read, overlap validation, removal-first sequence.

## Summary

Ten entities describe the platform. Every person is one USER; their relationship with a business is a MEMBERSHIP (owner, employee, renter, or customer). CENTERs offer SERVICES through OFFERINGs; an operator's calendar is a set of SCHEDULE_BLOCKs; a BOOKING lands on a customer, center, and service, and optionally on an operator; ROLE_CHANGE_REQUEST records lifecycle transitions. All entities are connected — nothing is orphaned — and the seat pool is deliberately *not* an entity (it is derived from employees' schedules).

## Diagram

```mermaid
erDiagram
    USER ||--o| OPERATOR : "has profile"
    USER ||--o{ MEMBERSHIP : "joined as"
    CENTER ||--o{ MEMBERSHIP : "has"
    CENTER ||--o{ OFFERING : "offers"
    SERVICE ||--o{ OFFERING : "offered as"
    MEMBERSHIP ||--o{ OPERATOR_SERVICE : "offers here"
    SERVICE ||--o{ OPERATOR_SERVICE : "performed as"
    OPERATOR ||--o{ SCHEDULE_BLOCK : "calendar"
    MEMBERSHIP ||--o{ SCHEDULE_BLOCK : "renter block tagged"
    BOOKING ||--o{ SCHEDULE_BLOCK : "reserved as"
    USER ||--o{ BOOKING : "customer books"
    CENTER ||--o{ BOOKING : "at"
    SERVICE ||--o{ BOOKING : "for"
    OPERATOR ||--o{ BOOKING : "performs"
    USER ||--o{ ROLE_CHANGE_REQUEST : "requests"

    USER {
        int id PK
        string name
        string phone
        string email
        string auth
        string status "ACTIVE | DEACTIVATED"
    }
    OPERATOR {
        int id PK
        int user_id FK "1:1 to USER"
        string bio
        string photo
    }
    CENTER {
        int id PK
        string name
        string type "SALON | SPA | BEAUTY_CLINIC | STYLIST"
        string default_booking_mode "BY_CUSTOMER | BY_CENTER"
    }
    MEMBERSHIP {
        int id PK
        int user_id FK "nullable until claimed"
        int center_id FK
        string kind "OWNER | EMPLOYEE | RENTER | CUSTOMER"
        string status "ACTIVE | INVITED | REQUESTED | REMOVED | REJECTED | DEACTIVATED"
    }
    SERVICE {
        int id PK
        string name
        string category
    }
    OFFERING {
        int id PK
        int center_id FK
        int service_id FK
        decimal price
        int duration_minutes
        string booking_mode "BY_CUSTOMER | BY_CENTER"
    }
    OPERATOR_SERVICE {
        int id PK
        int membership_id FK
        int service_id FK
        decimal own_price "nullable"
    }
    SCHEDULE_BLOCK {
        int id PK
        int operator_id FK
        int membership_id FK "nullable - renter salon tag"
        int booking_id FK "nullable - BOOKED blocks"
        datetime starts_at
        datetime ends_at
        string kind "WORKING | BOOKED | UNAVAILABLE"
    }
    BOOKING {
        int id PK
        int user_id FK "customer"
        int center_id FK
        int service_id FK
        int operator_id FK "nullable - hidden in seat mode"
        datetime starts_at
        datetime ends_at
        string status
    }
    ROLE_CHANGE_REQUEST {
        int id PK
        int user_id FK
        string from_kind
        string to_kind "INDEPENDENT | OWNER"
        string status
    }
```

## Notes

- **BOOKING ↔ SCHEDULE_BLOCK** comes from the design's prose ("BOOKED blocks point at a BOOKING"), not from the design doc's own diagram — it is included here for completeness.
- **Disconnected entities: none.** Every entity is reachable from USER or CENTER. ROLE_CHANGE_REQUEST connects only to USER, by design.
- **Membership directions (agreed 2026-12-28)**: a MEMBERSHIP becomes ACTIVE only when both parties act — INVITED (owner sent an invite, `user_id` null until the invitee claims it) or REQUESTED (stylist asked for a seat), accepted by the other side. Employees are invite-only; renters flow either way. Removal is a status change (REMOVED): the person keeps her USER, OPERATOR page, calendar, and history.
- **The seat pool is derived**, not stored: a center's pool is its employed operators' WORKING blocks with gaps. Seat mode is settled as A: renter blocks never join the pool.
- **Visibility tiers are derived** (agreed 2026-12-28): active (an ACTIVE RENTER membership or her own Stylist CENTER) → lists + map; jobless (OPERATOR page, no active seat) → searchable only; plain user → nothing shown.
- **Booking modes (approved 2026-12-29):** `booking_mode` BY_CUSTOMER (the customer picks her operator) | BY_CENTER (the system assigns from the seat pool, hidden), per OFFERING with CENTER's `default_booking_mode` as fallback.
- **Center-scoped read (approved 2026-12-29):** a salon's owner sees every booking at her center — including her renters' chairs — read-only; other centers' bookings stay invisible.
- **Overlap validation (approved 2026-12-29):** any calendar edit is checked against the operator's global calendar; overlapping intervals are rejected with a message naming the conflict — same-day, non-overlapping intervals are fine.
- **Seat mode for renters — settled (2026-12-28):** A — an independent stylist's chair stays out of the salon's seat pool; customers always book her directly, at her own prices. B (her chair joins the pool on her tagged days) was considered and dropped.

## Files

| File | Content |
|---|---|
| `erd.mmd` | Standalone Mermaid source |
| `erd.md` | This document (summary + Mermaid) |
| `erd.svg` | Rendered diagram |
| `entities.md` | Every entity in detail, with the reasoning behind its shape |
