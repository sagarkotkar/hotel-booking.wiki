# Concurrency and Locking

Many people use the app at the same time. Two classic problems can happen when two requests touch the same data at once:

| Problem | Example | Solution used |
|---|---|---|
| **Double booking** | Two guests book room 101 for the same night at the same moment | **Pessimistic locking** |
| **Lost update** | Two admins edit room 102's price; the second save silently overwrites the first | **Optimistic locking** |

---

## Pessimistic locking: booking a room

### The problem

`BookingService.book` checks for overlaps and then inserts. Without a lock, two transactions can interleave like this:

```
Guest A: check overlap → none        Guest B: check overlap → none
Guest A: INSERT booking               Guest B: INSERT booking      ❌ double booking
```

### The solution

Lock the room's row **before** checking. `RoomRepository`:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "5000"))
@Query("select r from Room r where r.id = :id")
Optional<Room> findByIdForUpdate(@Param("id") Long id);
```

Hibernate generates `SELECT … FROM rooms WHERE id = ? FOR UPDATE`. The row stays locked until the `@Transactional` method commits or rolls back, so a second booking for the **same room** waits:

```mermaid
sequenceDiagram
    participant A as Guest A
    participant DB as Database
    participant B as Guest B
    A->>DB: SELECT room 101 FOR UPDATE (lock acquired)
    B->>DB: SELECT room 101 FOR UPDATE
    Note right of B: waits (up to 5 s)
    A->>DB: overlap? none, INSERT booking
    A->>DB: COMMIT (lock released)
    DB-->>B: lock acquired
    B->>DB: overlap? YES (sees A's booking)
    B-->>B: BookingException, 409 "already booked"
```

Points to note:
- Only bookings for the **same room** wait for each other. Different rooms never block.
- If the lock isn't acquired within **5 seconds**, a `PessimisticLockingFailureException` is thrown. It becomes `409 "The room is busy being booked by someone else. Please retry."`
- The lock is on the **room** row, not on bookings, because there is no booking row to lock yet when you're about to create one.
- You can see the lock in the console log (`show-sql: true`) as `... for update`.

**Why pessimistic here?** Popular rooms really do get booked at the same time, and a conflict is costly: a guest would be told "confirmed" and then lose the room. Waiting a few milliseconds is cheaper.

---

## Optimistic locking: editing a room

### The problem (lost update)

```
Admin A reads room 102: price 4000, version 0
Admin B reads room 102: price 4000, version 0
Admin A saves price 4500       → version 1
Admin B saves price 3800       → overwrites A's change without knowing ❌
```

### The solution

`Room` (and `Booking`) have a version column:

```java
@Version
private Long version;
```

Hibernate then writes every update as:

```sql
UPDATE rooms SET price_per_night = ?, type = ?, version = version + 1
WHERE id = ? AND version = ?
```

If another transaction changed the row first, 0 rows match and Hibernate throws `ObjectOptimisticLockingFailureException`.

`RoomService.update` adds an explicit check, because the client may have read the room minutes ago:

1. The client sends the `version` it last read (`RoomUpdateRequest.version`).
2. If it doesn't equal the current DB version, the update is rejected immediately.
3. If two requests pass step 2 at the same instant, the `WHERE version = ?` clause still lets only one of them win.

```mermaid
sequenceDiagram
    participant A as Admin A
    participant API
    participant B as Admin B
    A->>API: GET /api/rooms (102 is at version 0)
    B->>API: GET /api/rooms (102 is at version 0)
    A->>API: PUT /api/rooms/2 {price 4500, version 0}
    API-->>A: 200, now at version 1
    B->>API: PUT /api/rooms/2 {price 3800, version 0}
    API-->>B: 409 "changed by someone else, reload"
```

Both conflict cases map to `409 Conflict` "This record was changed by someone else. Reload it and try again."

**Why optimistic here?** Admin edits are rare and conflicts are unlikely. Optimistic locking holds no database locks while a person is thinking, and it detects the rare conflict instead of preventing it.

**On `Booking`:** cancel doesn't take a version from the client, so `@Version` there only protects against two cancel transactions running at the very same moment.

---

## Comparison

| | Pessimistic | Optimistic |
|---|---|---|
| Mechanism | DB row lock (`FOR UPDATE`) | Version column checked on `UPDATE` |
| When conflicts are… | likely | rare |
| Second request | **waits**, then proceeds or fails | **fails immediately** with 409 |
| Holds DB locks? | Yes, for the whole transaction | No |
| Risk | Waiting and deadlocks if overused | Users must retry |
| Used for | `POST /api/bookings` | `PUT /api/rooms/{id}`, booking cancel |

## Try it yourself

- **Optimistic:** read a room's `version`, send two `PUT` requests with that same version, and watch the second one get 409.
- **Pessimistic:** fire about 10 identical `POST /api/bookings` requests in parallel, for example with a small script, JMeter or k6. Exactly one gets 201 and the rest get 409.
- In the H2 console, `SELECT * FROM rooms` shows `version` going up after each update.

> **Database note:** H2 supports `FOR UPDATE`, but other databases lock differently. PostgreSQL and MySQL behave as described. Before production, test the locking with the real database (for example with Testcontainers).
