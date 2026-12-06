# Domain Model

Three entities in the `entity` package. Hibernate creates the tables automatically (`ddl-auto: update`).

```mermaid
erDiagram
    APP_USERS ||--o{ BOOKINGS : "makes"
    ROOMS ||--o{ BOOKINGS : "is booked in"

    APP_USERS {
        bigint id PK
        varchar username UK "unique login name"
        varchar password "BCrypt hash"
        varchar role "USER or ADMIN"
    }
    ROOMS {
        bigint id PK
        varchar room_number UK "e.g. 101"
        varchar type "SINGLE, DOUBLE, SUITE"
        decimal price_per_night
        bigint version "optimistic lock"
    }
    BOOKINGS {
        bigint id PK
        bigint room_id FK
        bigint user_id FK
        date check_in "first night, inclusive"
        date check_out "departure day, exclusive"
        varchar status "CONFIRMED or CANCELLED"
        bigint version "optimistic lock"
    }
```

## `AppUser` → table `app_users`

| Field | Type | Rules |
|---|---|---|
| `id` | `Long` | Generated (identity) |
| `username` | `String` | Not null, **unique** |
| `password` | `String` | Not null. Always a **BCrypt hash**, never plain text |
| `role` | `Role` enum | Not null, stored as text (`USER` / `ADMIN`) |

It's called `AppUser` (table `app_users`) because `USER` is a reserved word in H2 and many other databases, and to avoid clashing with Spring Security's `User` class.

## `Room` → table `rooms`

| Field | Type | Rules |
|---|---|---|
| `id` | `Long` | Generated |
| `roomNumber` | `String` | Not null, **unique**, can't be changed after creation |
| `type` | `String` | Not null. Free text; the UI offers `SINGLE`, `DOUBLE`, `SUITE` |
| `pricePerNight` | `BigDecimal` | Not null, must be > 0 (validated in the DTOs) |
| `version` | `Long` | `@Version`, managed by Hibernate. See [[Concurrency and Locking|Concurrency-and-Locking]] |

## `Booking` → table `bookings`

| Field | Type | Rules |
|---|---|---|
| `id` | `Long` | Generated |
| `room` | `Room` | `@ManyToOne(fetch = LAZY)`, required |
| `user` | `AppUser` | `@ManyToOne(fetch = LAZY)`, required |
| `checkIn` | `LocalDate` | First night (inclusive) |
| `checkOut` | `LocalDate` | Departure day (exclusive) |
| `status` | `BookingStatus` | `CONFIRMED` when created, `CANCELLED` after cancel |
| `version` | `Long` | `@Version` |

## Enums

- **`Role`:** `USER` (guests: browse, book, manage their own bookings) and `ADMIN` (hotel staff: also manage rooms and all bookings). Spring Security exposes them as `ROLE_USER` and `ROLE_ADMIN`.
- **`BookingStatus`:** `CONFIRMED` (blocks the room for its dates) and `CANCELLED` (no longer blocks it).

## Booking rules

**Date range.** A stay is the half-open range `[checkIn, checkOut)`. A guest who checks out on the 12th frees the room for a guest who checks in on the 12th.

**Overlap.** Two stays overlap when:

```
existing.checkIn < new.checkOut  AND  existing.checkOut > new.checkIn
```

This is the `BookingRepository.existsOverlap` query. It only considers `CONFIRMED` bookings.

```
Existing:          |10 ======== 12)
New 12 → 14:                     |12 ==== 14)   ✅ allowed (back-to-back)
New 11 → 13:            |11 ======== 13)        ❌ overlaps
New  8 → 10:   |8 ==== 10)                      ✅ allowed
```

**Validation:**
- `checkIn` must be today or later (`@FutureOrPresent`).
- `checkOut` must be in the future (`@Future`).
- `checkOut` must be after `checkIn`. This cross-field check is in `BookingService.book` and returns 409.

**Lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> CONFIRMED: POST /api/bookings
    CONFIRMED --> CANCELLED: POST /api/bookings/{id}/cancel (owner or ADMIN)
    CANCELLED --> [*]
```

Cancelling an already-cancelled booking returns `409 Conflict`. Bookings are never deleted.
