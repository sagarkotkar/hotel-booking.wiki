# 🏨 Hotel Booking

A **Spring Boot 4** REST API with a small single-page web UI for browsing hotel rooms, registering, and booking rooms **without double-booking**.

The project is a hands-on demo of three backend topics:

| Topic | How it is used here |
|---|---|
| **Pessimistic locking** | `SELECT … FOR UPDATE` on the room row while a booking is created, so two guests can never book the same room for overlapping dates. |
| **Optimistic locking** | `@Version` on `Room` and `Booking`, so two admins editing the same room can't silently overwrite each other ("lost update"). |
| **Role-based security** | Spring Security with stateless HTTP Basic auth, BCrypt passwords and two roles: `USER` and `ADMIN`. |

## Features

- Browse rooms without logging in
- Register an account (always gets role `USER`) and log in
- Book a room for a date range, see your bookings, cancel them
- **Admin:** add rooms, change type/price, see and cancel everyone's bookings
- Swagger UI for trying the API, H2 console for looking at the data

## Tech stack

| Layer | Technology |
|---|---|
| Language / runtime | Java 25 |
| Framework | Spring Boot 4.2.0 (Spring Framework 7, Spring Security 7) |
| Persistence | Spring Data JPA, Hibernate 7, H2 file database |
| Validation | Jakarta Bean Validation |
| API docs | springdoc-openapi 3 (Swagger UI) |
| Frontend | Plain HTML, CSS and JavaScript (no build step), served by Spring Boot |
| Build | Maven (via the `mvnw` wrapper) |

## Wiki pages

1. [[Getting Started|Getting-Started]]: run the app locally
2. [[Architecture]]: layers, packages and request flow
3. [[Domain Model|Domain-Model]]: entities and database tables
4. [[REST API Reference|REST-API-Reference]]: every endpoint with examples
5. [[Security]]: authentication, roles and access rules
6. [[Concurrency and Locking|Concurrency-and-Locking]]: pessimistic and optimistic locking explained
7. [[Error Handling|Error-Handling]]: how errors become HTTP responses
8. [[Frontend]]: the single-page web UI
9. [[Testing]]: how to test the app
10. [[Known Issues and Roadmap|Known-Issues-and-Roadmap]]

## Quick start

```bash
git clone https://github.com/sagarkotkar/hotel-booking.git
cd hotel-booking
./mvnw spring-boot:run
```

Then open http://localhost:8080. See [[Getting Started|Getting-Started]] for details.
