# Getting Started

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | **25** or newer | IntelliJ can download one: *File → Project Structure → SDK → Download JDK* (e.g. Eclipse Temurin 25). |
| Git | any | On macOS: `xcode-select --install` |
| Maven | none needed | The project ships the Maven wrapper (`mvnw`), which downloads Maven on first use. |
| Database | none needed | H2 runs inside the app and stores its data in a file. |

## Run it

```bash
git clone https://github.com/sagarkotkar/hotel-booking.git
cd hotel-booking
./mvnw spring-boot:run
```

**From IntelliJ IDEA:** *File → Open* → select the `hotel-booking` folder, wait for Maven to import, then click the green ▶ next to `main` in `HotelBookingApplication.java`.

The app is ready when the console shows `Started HotelBookingApplication`.

## What's running

| URL | What |
|---|---|
| http://localhost:8080/ | Web UI ([[Frontend]]) |
| http://localhost:8080/api/** | REST API ([[REST API Reference|REST-API-Reference]]) |
| http://localhost:8080/swagger-ui.html | Swagger UI: click **Authorize** to log in, then **Try it out** |
| http://localhost:8080/v3/api-docs | OpenAPI spec (JSON) |
| http://localhost:8080/h2-console | H2 database console. JDBC URL `jdbc:h2:file:./data/hoteldb`, user `sa`, empty password |

## Seed data

On first start, `DataSeeder` creates:

- **Admin account:** username `admin`. The password comes from the `app.admin.password` property and falls back to `admin123` when it isn't set.
- **Three rooms:** `101` SINGLE ₹2,500 · `102` DOUBLE ₹4,000 · `201` SUITE ₹9,000

Both steps are idempotent: restarting the app doesn't create duplicates, and rooms are only seeded into an empty table.

Any other account you register gets role `USER`. There is no way to register as `ADMIN`.

## Configuration

All settings live in `src/main/resources/application.yaml`:

| Property | Value | Meaning |
|---|---|---|
| `spring.datasource.url` | `jdbc:h2:file:./data/hoteldb` | H2 database stored in `./data/` (git-ignored) |
| `spring.h2.console.enabled` | `true` | Enables `/h2-console` |
| `spring.jpa.hibernate.ddl-auto` | `update` | Hibernate creates or updates tables from the entities |
| `spring.jpa.show-sql` | `true` | Prints every SQL statement, handy for watching `for update` locks |
| `spring.jpa.open-in-view` | `false` | Lazy relations must be loaded inside service transactions |
| `springdoc.swagger-ui.path` | `/swagger-ui.html` | Swagger UI location |
| `app.admin.password` | *(not set)* | Seeded admin password; defaults to `admin123` |

Override any property on the command line, for example to set a different admin password:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--app.admin.password=MyStrongPass"
```

> The admin password is only used when the `admin` user is **first** created. To change it later, delete the `data/` folder (this wipes all data) and restart.

## Reset the database

Stop the app and delete the `data/` folder. The next start recreates the tables and the seed data.

## Build a runnable JAR

```bash
./mvnw clean package
java -jar target/hotel-booking-0.0.1-SNAPSHOT.jar
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `Port 8080 was already in use` | Another copy is running. Stop it, or start with `--server.port=8081`. |
| `release version 25 not supported` | The project JDK is older than 25. Change it in *File → Project Structure*. |
| `Database may be already in use` | Two app instances share `./data/hoteldb`. Stop the other one. |
