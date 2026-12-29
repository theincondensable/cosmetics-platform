# Core Service — Foundations Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the foundations slice of the Cosmetics Platform core service: accounts, stylist profiles, centers, memberships (invite/request/removal), the service catalog, offerings, operator skills, the global calendar with overlap validation, and derived visibility tiers — a REST API with fa/en i18n and Jalali support, backed by PostgreSQL.

**Architecture:** One Spring Boot service (the "Core" of a multi-service platform) exposing a JSON REST API. Phone + OTP authentication with JWT (the SMS sender is a future service, hidden behind an interface). Spring Data JPA + Flyway for the 10-entity model; PostgreSQL exclusion constraints enforce calendar integrity at the DB level. Bookings (both modes) are Plan 2; the role-change lifecycle is Plan 3; payments/SMS/notifications/frontend are separate future services.

**Tech Stack:** Java 25 (LTS), Spring Boot 4.0.x, Spring Data JPA, Spring Security (JWT), Flyway, PostgreSQL 18 + btree_gist, ICU4J (Persian calendar/i18n), JUnit 5 + Testcontainers, Maven 3.9. Library pins: jjwt 0.12.6, icu4j 77.1, testcontainers postgres image `postgres:18-alpine` (latest patch acceptable).

**Spec:** `docs/superpowers/specs/2026-12-27-entities-design.md` · flows: `docs/business-logic.html` · ERD: `docs/erd/erd.md`

## Global Constraints

- All PKs/FKs are UUID (v4). All timestamps stored UTC; wire format ISO-8601. Jalali is display-only via a shared `JalaliUtil` (ICU4J).
- i18n from day one: message catalogs `messages.properties` (en) + `messages_fa.properties` (fa); default locale fa; `Accept-Language` honored. Every error response is `{"code": "...", "message": "...", "details": {...}?}` with the message localized.
- Exact enum values (strings, uppercase): `CENTER.type` SALON | SPA | BEAUTY_CLINIC | STYLIST · `MEMBERSHIP.kind` OWNER | EMPLOYEE | RENTER | CUSTOMER · `MEMBERSHIP.status` ACTIVE | INVITED | REQUESTED | REMOVED | REJECTED | DEACTIVATED · `OFFERING.booking_mode` BY_CUSTOMER | BY_CENTER · `SCHEDULE_BLOCK.kind` WORKING | BOOKED | UNAVAILABLE · `USER.status` ACTIVE | DEACTIVATED.
- Prices are `decimal(12,2)` + a 3-letter currency code; every center has a currency, default `IRT`; offerings and own-prices inherit the center's currency when omitted.
- Accounts are self-created: no endpoint creates a USER for someone else. Invites carry only a phone number.
- A MEMBERSHIP becomes ACTIVE only after both parties act (invite + claim, or request + accept). Employees are invite-only; renters flow either direction. If INVITED and REQUESTED rows exist for the same pair, the first acceptance settles both (the other → REJECTED).
- A USER holds at most one ACTIVE EMPLOYEE membership at a time ("belongs to exactly one salon").
- Overlap validation: any calendar edit is checked against the operator's global calendar; overlapping intervals are rejected with `SCHEDULE_OVERLAP` naming the conflicting block and its salon. Touching intervals (ends_at == starts_at) are allowed.
- Visibility tiers are derived, never stored: ACTIVE (≥1 ACTIVE RENTER membership, or an OWNER membership on a STYLIST-type CENTER) → shown in the stylist list; JOBLESS (OPERATOR exists, no active seat) → searchable, not listed; PLAIN (no OPERATOR) → no profile. Deactivated users are excluded from both.
- Seat mode is settled as A: renter blocks never join a seat pool; no `joins_seat_pool` anywhere.
- Package root: `ir.cosmetics.core`. API prefix `/api/v1`. Status codes: 201 create, 200 get, 204 no-content, 401 unauthenticated, 403 forbidden, 404 missing, 409 state conflict, 422 validation.

## Review Focus

1. **Second ACTIVE EMPLOYEE membership** — a user claims an EMPLOYEE invite while holding an ACTIVE EMPLOYEE membership at another center → 409 `MEMBERSHIP_EMPLOYEE_TAKEN` (Task 8).
2. **Overlap across salons** — a renter's block for Salon B overlapping a block tagged Salon A → 409 `SCHEDULE_OVERLAP` whose details name the conflicting block and salon; touching intervals accepted (Task 12).
3. **Mode fallback** — an OFFERING created without `booking_mode` resolves to the CENTER's `default_booking_mode`; an explicit mode wins (Task 10).
4. **Invite claimed from the wrong phone** — claim by a user whose phone ≠ the invite's phone → 409 `MEMBERSHIP_INVITE_PHONE_MISMATCH` (Task 6).
5. **Jobless stylist visibility** — a stylist with only a REMOVED membership is absent from the list but present in search with a viewable profile; a deactivated user's operator appears in neither (Task 13).

---

### Task 1: Scaffold & test infrastructure

**Files:**
- Create: `pom.xml`, `src/main/java/ir/cosmetics/core/CoreApplication.java`, `src/main/resources/application.yml`, `src/test/java/ir/cosmetics/core/HealthIT.java`, `src/test/resources/application-test.yml`

**Interfaces:**
- Produces: runnable app with `/actuator/health`; a `Clock` bean (UTC) for all time handling; the Testcontainers Postgres pattern every later test reuses; Maven commands `mvn test` / `mvn spring-boot:run`.

- [ ] **Step 1: Write the failing test**

```java
// HealthIT.java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@Testcontainers
class HealthIT {
  @Container static PostgreSQLContainer<?> PG = new PostgreSQLContainer<>("postgres:18-alpine");
  // @DynamicPropertySource maps spring.datasource.* to PG
  @Test void contextStartsAndHealthReportsUp() {
    // GET /actuator/health → 200, body contains "UP"
  }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -Dtest=HealthIT`
Expected: FAIL — no sources.

- [ ] **Step 3: Implement scaffold**

`pom.xml`: parent `spring-boot-starter-parent` 4.0.x; deps: web, data-jpa, security, actuator, flyway-core + flyway-database-postgresql, postgresql, validation, icu4j 77.1, jjwt 0.12.6 (api/impl/jackson), lombok; test: spring-boot-testcontainers, junit-jupiter, spring-security-test. `application.yml`: datasource from env (`DB_URL/DB_USER/DB_PASSWORD` with localhost defaults), `app.timezone: UTC`, `app.jwt.secret` + `app.jwt.ttl-days: 30`, `app.otp.dev-code: "12345"`. `CoreApplication` with `@SpringBootApplication` and a `Clock` bean (`Clock.systemUTC()`).

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -Dtest=HealthIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): spring boot scaffold with testcontainers postgres"
```

### Task 2: USER entity, registration, i18n & error envelope

**Files:**
- Create: `common/ApiError.java`, `common/ErrorCode.java`, `common/MessageResolver.java`, `common/JalaliUtil.java`, `common/GlobalExceptionHandler.java`, `user/User.java`, `user/UserRepository.java`, `user/UserService.java`, `user/UserController.java`, `src/main/resources/messages.properties`, `src/main/resources/messages_fa.properties`, `src/main/resources/db/migration/V1__users.sql`, tests `user/UserServiceTest.java`, `common/JalaliUtilTest.java`, `user/UserApiIT.java`
- Modify: `application.yml` (default locale fa)

**Interfaces:**
- Produces: `UserService.register(String phone, String name): User` — creates USER with status ACTIVE, throws 409 `USER_PHONE_TAKEN` on duplicate phone. `User` fields: `UUID id`, `String phone` (unique, `+98`-style), `String name`, `String email` (nullable), `UserStatus status`. `UserService.findByPhone(String phone): Optional<User>`. `MessageResolver.get(String code, Locale locale, Object... args)`. `JalaliUtil.format(Instant utc): String` (e.g. `1404/10/08`).

- [ ] **Step 1: Write failing tests**

`UserApiIT`: `registerCreatesActiveUser` — POST `/api/v1/users` `{"phone":"+989121234567","name":"Sara"}` → 201, body has `id`, `status:"ACTIVE"`; `duplicatePhoneConflicts` — same phone again → 409 with `code:"USER_PHONE_TAKEN"` and a Persian message when `Accept-Language: fa`. `JalaliUtilTest`: a pinned UTC instant formats to its Jalali date.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=UserApiIT,JalaliUtilTest`
Expected: FAIL — no endpoints.

- [ ] **Step 3: Implement**

V1 migration: `users` table (uuid PK default gen_random_uuid(), phone text unique not null, name, email null, status text not null default 'ACTIVE'). `ApiError` record + `ErrorCode` enum (start: `USER_PHONE_TAKEN`, `USER_NOT_FOUND`) + `MessageResolver` reading both bundles + `GlobalExceptionHandler` (`@RestControllerAdvice`) mapping service exceptions → the error envelope. `JalaliUtil` via ICU4J `PersianCalendar`. `UserController`: POST `/users` (unauthenticated — accounts are self-created). Deactivation is authenticated and lands in Task 3 (auth is its prerequisite).

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=UserApiIT,JalaliUtilTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): user registration, i18n envelope, jalali util"
```

### Task 3: OTP + JWT authentication

**Files:**
- Create: `auth/OtpSender.java`, `auth/DevOtpSender.java`, `auth/JwtService.java`, `auth/AuthController.java`, `auth/SecurityConfig.java`, `auth/CurrentUser.java`, tests `auth/AuthApiIT.java`

**Interfaces:**
- Consumes: `UserService` (lookup by phone), the dev-code config.
- Produces: `JwtService.issue(UUID userId): String` (HMAC-SHA256, ttl from config); `CurrentUser` record resolved from the bearer token by a `HandlerMethodArgumentResolver`; `SecurityConfig` — stateless; permits POST `/users` (register) and `/auth/**`; all GET endpoints are public (the directory is browsable); everything else authenticated. `UserService.deactivate(UUID id)` — only the account holder (CurrentUser equality, else 403). `OtpSender.send(String phone, String code)` — `DevOtpSender` logs the code; the real SMS sender is a future service implementing the same interface.

- [ ] **Step 1: Write failing tests**

`AuthApiIT`: `otpRequestSucceeds` — POST `/auth/otp` `{"phone":"+989121234567"}` → 204; `loginWithDevCodeIssuesToken` — POST `/auth/login` with `"12345"` → 200, token; `wrongCodeFails` → 401 `AUTH_INVALID_CODE`; `deactivatedAccountCannotLogin` (deactivate first) → 403 `AUTH_ACCOUNT_DEACTIVATED`; `meEndpointReturnsCurrentUser` — GET `/me` with token → 200, the registered user; `selfDeactivationWorks` — POST `/users/{id}/deactivate` with the same user's token → 200, status DEACTIVATED; `otherUserCannotDeactivate` — another user's token → 403.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=AuthApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

`DevOtpSender` (logs code, verifies against `app.otp.dev-code`), `JwtService` with jjwt, `AuthController` (`/auth/otp`, `/auth/login`), `SecurityConfig` filter chain + `CurrentUser` resolver (decodes subject UUID, rejects tampered tokens with 401). Deactivation endpoint moves here: POST `/users/{id}/deactivate`, authenticated, caller must be the account holder (403 otherwise) — sets status DEACTIVATED; a deactivated account cannot authenticate.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=AuthApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): otp + jwt authentication"
```

### Task 4: OPERATOR — declare stylist & profile

**Files:**
- Create: `operator/Operator.java`, `operator/OperatorRepository.java`, `operator/OperatorService.java`, `operator/OperatorController.java`, migration `V2__operators.sql`, tests `operator/OperatorApiIT.java`

**Interfaces:**
- Consumes: `CurrentUser` (Task 3).
- Produces: `OperatorService.declare(UUID userId, String bio, String photo): Operator` — 1:1 with USER (unique `user_id`), throws 409 `OPERATOR_EXISTS` on a second declaration. `Operator` fields: `UUID id`, `UUID userId`, `String bio`, `String photo`. Public GET `/operators/{id}` returns the profile (the page a customer views).

- [ ] **Step 1: Write failing tests**

`OperatorApiIT`: `declaringCreatesProfile` — authenticated POST `/operators` `{"bio":"...","photo":"..."}` → 201, `user_id` = current user; `secondDeclarationConflicts` → 409 `OPERATOR_EXISTS`; `publicProfileViewable` — unauthenticated GET `/operators/{id}` → 200 with bio/photo.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=OperatorApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V2 migration: `operators` (uuid PK, user_id uuid unique not null FK → users, bio, photo). Entity + service + controller as specified. Declaring is what creates the searchable page — the jobless tier starts applying here (consumed by Task 13).

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=OperatorApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): operator declaration and profile"
```

### Task 5: CENTER creation + OWNER membership

**Files:**
- Create: `center/Center.java`, `center/CenterRepository.java`, `center/CenterService.java`, `center/CenterController.java`, `membership/Membership.java`, `membership/MembershipRepository.java`, migration `V3__centers.sql`, `V4__memberships.sql`, tests `center/CenterApiIT.java`

**Interfaces:**
- Consumes: `CurrentUser`.
- Produces: `CenterService.create(UUID ownerUserId, String name, CenterType type, BookingMode defaultBookingMode, String currency): Center` — in one transaction creates the CENTER plus a MEMBERSHIP (kind OWNER, status ACTIVE) for the caller; currency defaults to `IRT`. `Center` fields: `UUID id`, `String name`, `CenterType type`, `BookingMode defaultBookingMode`, `String currency`. `Membership` fields: `UUID id`, `UUID userId` (nullable), `UUID centerId`, `MembershipKind kind`, `MembershipStatus status`, `String invitedPhone` (nullable). Enums `CenterType`, `BookingMode`, `MembershipKind`, `MembershipStatus` in `common/` with the Global-Constraint values.

- [ ] **Step 1: Write failing tests**

`CenterApiIT`: `createSalonMintsOwnerMembership` — authenticated POST `/centers` `{"name":"Salon A","type":"SALON","default_booking_mode":"BY_CUSTOMER"}` → 201, and GET `/centers/{id}/memberships` (authenticated as creator) shows one OWNER, ACTIVE row for the caller; `currencyDefaultsToIrt`; `unauthenticatedCreateForbidden` → 401.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=CenterApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

Migrations V3 (`centers`: uuid PK, name, type, default_booking_mode, currency char(3) default 'IRT') and V4 (`memberships`: uuid PK, user_id null FK, center_id FK, kind, status default 'ACTIVE', invited_phone null). `CenterService.create` is `@Transactional` — membership kind OWNER and status ACTIVE. Controller: POST `/centers`, GET `/centers/{id}`, GET `/centers/{id}/memberships` (owner-only → 403 `FORBIDDEN` otherwise).

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=CenterApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): center creation with owner membership"
```

### Task 6: Membership invites (owner → employee/renter)

**Files:**
- Create: `membership/MembershipService.java`, `membership/MembershipController.java`, migration `V5__membership_invited_phone.sql`, tests `membership/InviteApiIT.java`

**Interfaces:**
- Consumes: `Center`, `Membership` (Task 5), `CurrentUser`, `UserService`.
- Produces: `MembershipService.invite(UUID centerId, UUID ownerUserId, String phone, MembershipKind kind): Membership` — kind EMPLOYEE or RENTER only (else 422 `MEMBERSHIP_INVITE_KIND`); status INVITED, `user_id` null, `invitedPhone` set; only the center's OWNER may invite (403). `MembershipService.claim(UUID membershipId, UUID claimantUserId): Membership` — the claimant's phone must equal `invitedPhone` (else 409 `MEMBERSHIP_INVITE_PHONE_MISMATCH`); row must be INVITED (else 409 `MEMBERSHIP_ALREADY_ACTIVE`); sets user_id and status ACTIVE. Endpoints: POST `/centers/{id}/invites`, POST `/invites/{id}/claim`.

- [ ] **Step 1: Write failing tests**

`InviteApiIT`: `ownerInvitesRenter` → 201, `status:"INVITED"`, `user_id: null`; `nonOwnerInviteForbidden` → 403; `claimSetsActive` — the invited phone's user claims → 200 `ACTIVE` with her `user_id`; `claimFromWrongPhoneConflicts` → 409 `MEMBERSHIP_INVITE_PHONE_MISMATCH`; `claimTwiceConflicts` → 409 `MEMBERSHIP_ALREADY_ACTIVE`; `inviteWithKindCustomerRejected` → 422.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=InviteApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V5 migration: `memberships.invited_phone` column (nullable). `MembershipService` + `MembershipController` as specified. Ownership check helper `MembershipService.requireOwner(UUID centerId, UUID userId)` (reused by Tasks 7–8).

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=InviteApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): membership invites with phone-verified claim"
```

### Task 7: Membership requests (stylist → salon) + settle rule

**Files:**
- Modify: `membership/MembershipService.java`, `membership/MembershipController.java`
- Test: `membership/RequestApiIT.java`

**Interfaces:**
- Consumes: `Membership` (Task 5), `Operator` (Task 4).
- Produces: `MembershipService.request(UUID centerId, UUID stylistUserId): Membership` — the caller must hold an OPERATOR (else 403 `MEMBERSHIP_STYLIST_REQUIRED`); kind RENTER, status REQUESTED, user_id set. `MembershipService.accept(UUID membershipId, UUID ownerUserId)` — owner of the row's center only; INVITED or REQUESTED → ACTIVE; and if another pending row exists for the same user+center pair, it → REJECTED (settle rule). `MembershipService.decline(UUID membershipId, UUID ownerUserId)` → REJECTED. Endpoints: POST `/centers/{id}/requests`, POST `/memberships/{id}/accept`, POST `/memberships/{id}/decline`.

- [ ] **Step 1: Write failing tests**

`RequestApiIT`: `stylistRequestsSeat` → 201 `REQUESTED` with her user_id; `plainUserRequestForbidden` (no OPERATOR) → 403 `MEMBERSHIP_STYLIST_REQUIRED`; `ownerAccepts` → `ACTIVE`; `nonOwnerAcceptForbidden` → 403; `declineRejects` → `REJECTED`; `firstAcceptanceSettlesBoth` — create an INVITED row and a REQUESTED row for the same pair, accept one → the other is `REJECTED`.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=RequestApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

Extend `MembershipService`/controller per the interfaces; the settle rule is one transactional method: find all pending (INVITED|REQUESTED) rows for the pair, flip the accepted one to ACTIVE and the rest to REJECTED.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=RequestApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): seat requests, acceptance, and the settle rule"
```

### Task 8: Removal, employee exclusivity, status guards

**Files:**
- Modify: `membership/MembershipService.java`, `membership/MembershipController.java`
- Create: migration `V6__employee_exclusivity.sql`, test `membership/RemovalApiIT.java`

**Interfaces:**
- Produces: `MembershipService.remove(UUID membershipId, UUID actorUserId)` — actor must be OWNER of the row's center; ACTIVE → REMOVED; nothing is deleted (the gossip-scenario guarantee). Endpoint: POST `/memberships/{id}/remove`.

- [ ] **Step 1: Write failing tests**

`RemovalApiIT`: `ownerRemovesRenter` → 200, status `REMOVED`, and the renter's USER and OPERATOR rows still exist (GET them); `nonOwnerRemoveForbidden` → 403; `employeeExclusivityEnforced` — user with ACTIVE EMPLOYEE at Salon A claims an EMPLOYEE invite at Salon B → 409 `MEMBERSHIP_EMPLOYEE_TAKEN`; `renterMayHoldMultipleActive` — a second ACTIVE RENTER membership for the same user succeeds (only EMPLOYEE is exclusive).

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=RemovalApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V6 migration: partial unique index `one_active_employee_per_user` on `memberships(user_id) WHERE kind='EMPLOYEE' AND status='ACTIVE'`; service check throws `MEMBERSHIP_EMPLOYEE_TAKEN` before the DB backstop trips. Claim path (Task 6) now runs this check for EMPLOYEE claims. `remove` as specified.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=RemovalApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): removal, employee exclusivity, status guards"
```

### Task 9: SERVICE catalog (global reference data)

**Files:**
- Create: `catalog/Service.java`, `catalog/ServiceRepository.java`, `catalog/ServiceController.java`, migration `V7__services.sql` (with seeds), test `catalog/ServiceApiIT.java`

**Interfaces:**
- Produces: `Service` fields: `UUID id`, `String name` (en), `String nameFa`, `String category`. Public GET `/services` and GET `/services?q=` (name or nameFa contains). Catalog management (create/update) belongs to the future admin service — foundations is read-only over seeded data.

- [ ] **Step 1: Write failing tests**

`ServiceApiIT`: `listReturnsSeededCatalog` — GET `/services` → 200, contains "Nails" with a Persian `name_fa`; `searchMatchesPersian` — `?q=ناخن` returns the same row.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=ServiceApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V7 migration creates `services` and seeds five rows: Nails/ناخن, Hair/مو, Facial/فیشیال, Massage/ماساژ, Makeup/میکاپ. Controller with list + search (case-insensitive `contains`).

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=ServiceApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): seeded service catalog with fa/en names"
```

### Task 10: OFFERING — center × service with booking mode

**Files:**
- Create: `offering/Offering.java`, `offering/OfferingRepository.java`, `offering/OfferingService.java`, `offering/OfferingController.java`, migration `V8__offerings.sql`, test `offering/OfferingApiIT.java`

**Interfaces:**
- Consumes: `Center`, `catalog.Service` (Task 9).
- Produces: `OfferingService.create(UUID centerId, UUID serviceId, BigDecimal price, String currency, int durationMinutes, BookingMode mode /*nullable*/): Offering` — owner-only; duplicate center+service → 409 `OFFERING_DUPLICATE`; price/duration must be positive (422); currency defaults to the center's. `OfferingService.resolveMode(Offering o): BookingMode` — explicit mode wins, else the center's `defaultBookingMode`. Fields: `UUID id`, `UUID centerId`, `UUID serviceId`, `BigDecimal price`, `String currency`, `int durationMinutes`, `BookingMode bookingMode` (nullable column). Endpoints: POST `/centers/{id}/offerings`, GET `/centers/{id}/offerings`.

- [ ] **Step 1: Write failing tests**

`OfferingApiIT`: `createOffering` → 201; `duplicateConflicts` → 409 `OFFERING_DUPLICATE`; `negativePriceRejected` → 422; `currencyDefaultsToCenter` — create without currency → stored as the center's; `nullModeResolvesToCenterDefault` — center default BY_CUSTOMER, offering mode null → `resolveMode` = BY_CUSTOMER; `explicitModeWins` — mode BY_CENTER → resolved BY_CENTER; `nonOwnerForbidden` → 403.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=OfferingApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V8 migration: `offerings` (uuid PK, center_id FK, service_id FK, price numeric(12,2), currency char(3), duration_minutes int, booking_mode text null; unique(center_id, service_id)). Service + controller + `resolveMode` as specified.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=OfferingApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): offerings with booking mode and center-default resolution"
```

### Task 11: OPERATOR_SERVICE — per-membership skills & own price

**Files:**
- Create: `operatorservice/OperatorService.java` (entity), `operatorservice/OperatorServiceRepository.java`, `operatorservice/OperatorServiceController.java`, migration `V9__operator_services.sql`, test `operatorservice/OperatorServiceApiIT.java`

**Interfaces:**
- Consumes: `Membership` (Tasks 5–8), `catalog.Service`, `Center`.
- Produces: `OperatorService` fields: `UUID id`, `UUID membershipId`, `UUID serviceId`, `BigDecimal ownPrice` (nullable), `String currency` (the center's). Endpoints: POST `/memberships/{id}/skills` `{service_id, own_price?}` — actor must be the membership's user or the center's OWNER (else 403); duplicate membership+service → 409 `OPERATOR_SERVICE_DUPLICATE`; negative own_price → 422. GET `/memberships/{id}/skills`.

- [ ] **Step 1: Write failing tests**

`OperatorServiceApiIT`: `renterAddsSkillWithOwnPrice` → 201, currency = center's `IRT`; `ownerMayAddForEmployee` (center owner adds for an EMPLOYEE membership) → 201; `strangerForbidden` → 403; `duplicateConflicts` → 409; `negativeOwnPriceRejected` → 422.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=OperatorServiceApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V9 migration: `operator_services` (uuid PK, membership_id FK, service_id FK, own_price numeric(12,2) null, currency char(3); unique(membership_id, service_id)). Entity + repository + controller as specified.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=OperatorServiceApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): operator skills with own prices"
```

### Task 12: SCHEDULE_BLOCK — global calendar & overlap validation

**Files:**
- Create: `schedule/ScheduleBlock.java`, `schedule/ScheduleBlockRepository.java`, `schedule/ScheduleService.java`, `schedule/ScheduleController.java`, migration `V10__schedule_blocks.sql`, test `schedule/ScheduleApiIT.java`

**Interfaces:**
- Consumes: `Operator` (Task 4), `Membership` (Tasks 5–8).
- Produces: `ScheduleService.addBlock(UUID operatorId, UUID membershipId /*nullable*/, Instant startsAt, Instant endsAt, BlockKind kind): ScheduleBlock` — kind WORKING | UNAVAILABLE (BOOKED belongs to Plan 2); overlap against the operator's global calendar → 409 `SCHEDULE_OVERLAP` with details `{conflicting_block_id, salon}`; touching intervals allowed; startsAt < endsAt (422). Permission: a RENTER's blocks are edited only by herself; an EMPLOYEE's blocks by herself or her center's OWNER (else 403). `ScheduleBlock` fields: `UUID id`, `UUID operatorId`, `UUID membershipId` (nullable), `Instant startsAt`, `Instant endsAt`, `BlockKind kind`. Endpoints: POST `/operators/{id}/blocks`, GET `/operators/{id}/blocks`.

- [ ] **Step 1: Write failing tests**

`ScheduleApiIT`: `renterAddsTaggedBlock` → 201, membership tag set; `overlapAcrossSalonsRejected` — block B (Salon B tag) overlapping block A (Salon A tag) → 409 `SCHEDULE_OVERLAP`, details name Salon A's block; `touchingIntervalsAllowed` — ends_at == starts_at → 201; `reversedIntervalRejected` → 422; `ownerEditsEmployeeBlocks` (center owner adds a block for her EMPLOYEE) → 201; `strangerCannotEditRenterBlocks` → 403; `overlapFromConcurrentInsertStillRejected` — two inserts in parallel for the same operator and interval: exactly one succeeds (DB exclusion backstop).

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=ScheduleApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

V10 migration: `CREATE EXTENSION IF NOT EXISTS btree_gist;` then `schedule_blocks` (uuid PK, operator_id FK, membership_id null FK, starts_at timestamptz, ends_at timestamptz, kind text) with `EXCLUDE USING gist (operator_id WITH =, tstzrange(starts_at, ends_at) WITH &&)`. Service checks overlap first for the friendly named-conflict error, the constraint is the concurrency backstop (map its violation to `SCHEDULE_OVERLAP` too). Controller as specified.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=ScheduleApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): global calendar with overlap validation"
```

### Task 13: Visibility tiers (derived)

**Files:**
- Create: `visibility/VisibilityService.java`, `visibility/VisibilityController.java`, test `visibility/VisibilityApiIT.java`

**Interfaces:**
- Consumes: `Operator` (Task 4), `Membership` (Tasks 5–8), `Center`, `User`.
- Produces: `VisibilityService.tier(UUID userId): VisibilityTier` — ACTIVE | JOBLESS | PLAIN per the Global-Constraint rules (ACTIVE = any ACTIVE RENTER membership OR an OWNER membership on a STYLIST-type CENTER; JOBLESS = OPERATOR exists and not ACTIVE; PLAIN = no OPERATOR; a DEACTIVATED USER's operator is excluded from list and search). Endpoints: GET `/stylists` (ACTIVE only), GET `/stylists/search?q=` (ACTIVE + JOBLESS, matches name), GET `/stylists/{id}` (any operator's profile, public).

- [ ] **Step 1: Write failing tests**

`VisibilityApiIT`: `renterWithActiveSeatIsListed`; `removedRenterHiddenButSearchable` — after removal: absent from `/stylists`, present in search, profile 200; `plainUserInvisible` — a registered user without an OPERATOR appears in neither list nor search and has 404 profile; `deactivatedOperatorExcluded` — deactivate the USER → absent from list and search; `stylistCenterOwnerIsActive` — seed a STYLIST-type CENTER with an OWNER membership → she is listed.

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -Dtest=VisibilityApiIT`
Expected: FAIL.

- [ ] **Step 3: Implement**

`VisibilityService.tier` derives from the repositories in one query set (no stored state, no new table). Controller implements the three endpoints; search matches USER.name and OPERATOR bio. The jobless-notice copy lives in the future frontend — the API exposes the tier, and the frontend renders the notice.

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -Dtest=VisibilityApiIT`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(core): derived visibility tiers"
```
