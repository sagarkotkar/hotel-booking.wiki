# Security

Implemented with **Spring Security 7** in the `security` package.

## Authentication: stateless HTTP Basic

- No login form, no session, no cookies (`SessionCreationPolicy.STATELESS`).
- The client sends `Authorization: Basic base64(username:password)` with **every** request.
- On each request Spring Security:
  1. decodes the header,
  2. calls `AppUserDetailsService.loadUserByUsername()` to load the user's BCrypt hash and role from `app_users`,
  3. checks the password against the hash with the `BCryptPasswordEncoder` bean.
- Wrong or missing credentials on a protected URL return **401**.

**Passwords** are hashed with **BCrypt** (salted and deliberately slow) on registration and seeding. Plain-text passwords are never stored.

**Browser pop-up.** Normally a 401 makes the browser show its own login dialog. The web UI sends `X-Requested-With: XMLHttpRequest`, which makes Spring Security leave out the `WWW-Authenticate` header, so the UI can show its own dialog instead.

## Roles

| Role | Authority | How you get it | Can do |
|---|---|---|---|
| `USER` | `ROLE_USER` | `POST /api/auth/register` | Browse rooms, book, list and cancel **own** bookings |
| `ADMIN` | `ROLE_ADMIN` | Only the seeded `admin` account | Everything a USER can, plus create and update rooms and see and cancel **all** bookings |

`AppUserDetailsService` maps the `role` column to an authority with `.roles(role.name())`, which adds the `ROLE_` prefix that `hasRole('ADMIN')` checks.

## Authorization: three layers

### 1. URL rules (`SecurityConfig.filterChain`)

These are checked before any controller runs. **The first matching rule wins**, so the order matters.

| # | Matcher | Rule |
|---|---|---|
| 1 | `/api/auth/register`, `/h2-console/**` | `permitAll` |
| 2 | `/swagger-ui.html`, `/swagger-ui/**`, `/v3/api-docs/**` | `permitAll` |
| 3 | `/`, `/index.html`, `/css/**`, `/js/**`, `/favicon.ico`, `/error` | `permitAll` |
| 4 | `GET /api/rooms/**` | `permitAll` |
| 5 | `/api/rooms/**` (any other method) | `hasRole("ADMIN")` |
| 6 | `/api/admin/**` | `hasRole("ADMIN")` |
| 7 | `/api/bookings/**` | `hasAnyRole("USER", "ADMIN")` |
| 8 | anything else (e.g. `/api/auth/me`) | `authenticated()` |

> ⚠️ Rule 4 must stay **above** rule 5. Otherwise browsing rooms would require admin rights.

### 2. Method rules (`@EnableMethodSecurity` + `@PreAuthorize`)

`RoomController.create`, `RoomController.update` and `BookingController.all` carry `@PreAuthorize("hasRole('ADMIN')")`. This is defence in depth: if a URL rule is changed by mistake, the method is still protected.

### 3. Ownership checks (service layer)

URL rules can't know who owns a booking, so `BookingService.cancel` checks it:

```java
if (!isAdmin && !b.getUser().getUsername().equals(username)) {
    throw new AccessDeniedException("You can only cancel your own bookings"); // → 403
}
```

Booking creation and "my bookings" always use `auth.getName()` from the login, so there is no way to act as another user.

## Other settings

| Setting | Value | Why |
|---|---|---|
| CSRF | Disabled | Safe for a stateless API that uses an `Authorization` header instead of cookies |
| Frame options | `sameOrigin` | Lets the H2 console (which uses frames) render |

## Access matrix

| Endpoint | Anonymous | USER | ADMIN |
|---|---|---|---|
| `GET /api/rooms` | ✅ | ✅ | ✅ |
| `POST /api/auth/register` | ✅ | ✅ | ✅ |
| `GET /api/auth/me` | 401 | ✅ | ✅ |
| `POST /api/rooms`, `PUT /api/rooms/{id}` | 401 | 403 | ✅ |
| `POST /api/bookings`, `GET /api/bookings/me` | 401 | ✅ | ✅ |
| `POST /api/bookings/{id}/cancel` | 401 | own only (else 403) | ✅ any |
| `GET /api/admin/bookings` | 401 | 403 | ✅ |

## Production notes

This setup is fine for learning and local use. Before deploying anywhere public:
- Serve over **HTTPS only**. Basic auth sends credentials on every request.
- **Disable the H2 console** (`spring.h2.console.enabled=false`). It's currently reachable without logging in to the app.
- Set a strong `app.admin.password` instead of relying on the default.
- Consider token-based auth (JWT or OAuth2) instead of Basic auth.

See [[Known Issues and Roadmap|Known-Issues-and-Roadmap]].
