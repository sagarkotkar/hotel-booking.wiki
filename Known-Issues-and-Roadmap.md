# Known Issues and Roadmap

Findings from a review of the code (Spring Boot 4.2.0, December 2026).

## Bugs and gaps

| # | Issue | Impact | Suggested fix |
|---|---|---|---|
| 1 | **Duplicate room number returns 500.** `RoomService.create` relies on the DB unique constraint, and `DataIntegrityViolationException` isn't handled. | Admin sees a generic server error | Check `existsByRoomNumber` first (409), and/or handle `DataIntegrityViolationException` → 409 in `GlobalExceptionHandler` |
| 2 | **Same username registered twice at the same moment returns 500.** `existsByUsername` passes for both requests, then the unique constraint fails. | Rare 500 | Same as #1: map `DataIntegrityViolationException` to 409 |
| 3 | **H2 console is public** (`/h2-console/**` is `permitAll`, user `sa` with an empty password). | Anyone who can reach the server can read or modify the database | Development only: turn it off for other profiles (`spring.h2.console.enabled=false`) |
| 4 | **Default admin password** falls back to `admin123`. | Weak credentials if `app.admin.password` isn't set | Require the property outside development, or generate a random one and log it once |
| 5 | **Only a context-load test.** Locking and security rules aren't covered by automated tests. | Regressions go unnoticed | Add the tests described in [[Testing]] |
| 6 | **"Username already taken" uses `BookingException`.** | Naming only; the 409 is still correct | Add e.g. `ConflictException` or `DuplicateUsernameException` |
| 7 | **Booking cancel isn't version-checked against the client.** `@Version` on `Booking` only protects simultaneous transactions. | Low | Fine for cancel; add a client version if bookings ever become editable |
| 8 | **Browser time zone.** The UI computes "today" with `toISOString()` (UTC). In India (UTC+5:30), between 00:00 and 05:30 the minimum check-in date shows yesterday. | Cosmetic; the server still validates | Build the date from local `getFullYear()`, `getMonth()` and `getDate()` |

## Build and housekeeping

| # | Item | Suggestion |
|---|---|---|
| 9 | `pom.xml` contains the **Kotlin plugin, `kotlin-stdlib` and `kotlin-test`**, but there are no Kotlin sources. The Kotlin plugin is set to `jvmTarget 1.8`. | Remove the Kotlin dependencies and plugin |
| 10 | **Lombok** is declared but never used. On recent JDKs it prints `sun.misc.Unsafe` deprecation warnings during the build. | Remove it, or start using it |
| 11 | `maven-compiler-plugin` has duplicate executions (`default-compile` and `compile`, `default-testCompile` and `testCompile`), which usually come with the Kotlin setup. | Remove them with the Kotlin plugin |
| 12 | `.mcp.json` (a local IntelliJ tool config) is committed. It contains no secrets. | Add it to `.gitignore` if it's only for your machine |
| 13 | No README in the repository. | Add a short README that links to this wiki |

## Roadmap ideas

**Features**
- `GET /api/rooms/available?checkIn=…&checkOut=…`: search for free rooms
- `GET /api/rooms/{id}` and `DELETE /api/rooms/{id}` (soft delete)
- Server-side price calculation stored on the booking (`totalPrice`)
- Pagination and sorting for booking lists (`Pageable`)
- An admin endpoint to create more admins

**Security**
- JWT or OAuth2 login instead of HTTP Basic
- Rate limiting on login and registration
- HTTPS-only deployment

**Infrastructure**
- PostgreSQL with Flyway migrations instead of H2 with `ddl-auto: update`
- Spring profiles: `dev` (H2, console on) and `prod` (PostgreSQL, console off)
- Dockerfile and `docker-compose.yml` (app plus PostgreSQL)
- GitHub Actions CI: `./mvnw verify` on every pull request
- Testcontainers-based integration tests for locking
- Actuator health endpoint
