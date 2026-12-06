# REST API Reference

- **Base URL:** `http://localhost:8080`
- **Format:** JSON in and out. Errors use `application/problem+json` (see [[Error Handling|Error-Handling]]).
- **Auth:** HTTP Basic. Send `Authorization: Basic base64(username:password)` on every request that needs a login. There is no login endpoint and no session (see [[Security]]).
- **Interactive docs:** http://localhost:8080/swagger-ui.html

## Endpoint summary

| Method | Path | Access | Success | Description |
|---|---|---|---|---|
| `POST` | `/api/auth/register` | Public | 201 | Create a `USER` account |
| `GET` | `/api/auth/me` | Any logged-in user | 200 | Who am I and what are my roles |
| `GET` | `/api/rooms` | Public | 200 | List all rooms |
| `POST` | `/api/rooms` | ADMIN | 201 | Create a room |
| `PUT` | `/api/rooms/{id}` | ADMIN | 200 | Update type and price (optimistic locking) |
| `POST` | `/api/bookings` | USER, ADMIN | 201 | Book a room (pessimistic locking) |
| `GET` | `/api/bookings/me` | USER, ADMIN | 200 | My bookings |
| `POST` | `/api/bookings/{id}/cancel` | Owner or ADMIN | 200 | Cancel a booking |
| `GET` | `/api/admin/bookings` | ADMIN | 200 | All bookings |

---

## Auth

### `POST /api/auth/register`

Creates an account with role `USER`. The request has no `role` field, so nobody can make themselves an admin.

**Request**
```json
{ "username": "sagar", "password": "pass123" }
```

| Field | Rules |
|---|---|
| `username` | Required, not blank, must be unique |
| `password` | Required, at least 6 characters |

**Response 201**
```json
{ "message": "Registered sagar" }
```

**Errors:** `400` validation failed · `409` username already taken

```bash
curl -X POST localhost:8080/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"sagar","password":"pass123"}'
```

### `GET /api/auth/me`

Checks credentials and returns the caller's roles. The web UI uses it to "log in" and to decide whether to show the Admin tab.

**Response 200**
```json
{ "username": "sagar", "roles": ["ROLE_USER"] }
```

**Errors:** `401` missing or wrong credentials

```bash
curl -u sagar:pass123 localhost:8080/api/auth/me
```

---

## Rooms

### `GET /api/rooms`

Public. The response includes `version`, which a client must send back to update the room.

**Response 200**
```json
[
  { "id": 1, "roomNumber": "101", "type": "SINGLE", "pricePerNight": 2500.00, "version": 0 },
  { "id": 2, "roomNumber": "102", "type": "DOUBLE", "pricePerNight": 4000.00, "version": 0 }
]
```

### `POST /api/rooms` (ADMIN)

**Request**
```json
{ "roomNumber": "301", "type": "SINGLE", "pricePerNight": 3000 }
```

| Field | Rules |
|---|---|
| `roomNumber` | Required, not blank, unique |
| `type` | Required, not blank |
| `pricePerNight` | Required, > 0 |

**Response 201**
```json
{ "id": 4, "roomNumber": "301", "type": "SINGLE", "pricePerNight": 3000, "version": 0 }
```

**Errors:** `400` validation · `401` not logged in · `403` not an admin · `500` duplicate room number (see [[Known Issues and Roadmap|Known-Issues-and-Roadmap]])

```bash
curl -u admin:admin123 -X POST localhost:8080/api/rooms \
  -H 'Content-Type: application/json' \
  -d '{"roomNumber":"301","type":"SINGLE","pricePerNight":3000}'
```

### `PUT /api/rooms/{id}` (ADMIN)

Updates `type` and `pricePerNight`. The room number can't be changed. Send the `version` you last read; if someone changed the room since then, you get `409` (see [[Concurrency and Locking|Concurrency-and-Locking]]).

**Request**
```json
{ "type": "DOUBLE", "pricePerNight": 4500, "version": 0 }
```

**Response 200**: the updated room with its new version
```json
{ "id": 2, "roomNumber": "102", "type": "DOUBLE", "pricePerNight": 4500, "version": 1 }
```

**Errors:** `400` validation · `401` · `403` · `404` room not found · `409` stale version

---

## Bookings

### `POST /api/bookings` (USER, ADMIN)

Books a room for the logged-in user. The owner always comes from the login, never from the request body.

**Request**
```json
{ "roomId": 1, "checkIn": "2027-01-10", "checkOut": "2027-01-12" }
```

| Field | Rules |
|---|---|
| `roomId` | Required |
| `checkIn` | Required, today or later |
| `checkOut` | Required, in the future, after `checkIn` |

**Response 201**
```json
{
  "id": 1, "roomId": 1, "roomNumber": "101", "username": "sagar",
  "checkIn": "2027-01-10", "checkOut": "2027-01-12", "status": "CONFIRMED"
}
```

**Errors:** `400` validation · `401` · `404` room not found · `409` dates overlap an existing booking, `checkOut` isn't after `checkIn`, or the room lock timed out (5 s)

```bash
curl -u sagar:pass123 -X POST localhost:8080/api/bookings \
  -H 'Content-Type: application/json' \
  -d '{"roomId":1,"checkIn":"2027-01-10","checkOut":"2027-01-12"}'
```

### `GET /api/bookings/me` (USER, ADMIN)

Returns the caller's bookings, both confirmed and cancelled, as an array of booking objects.

### `POST /api/bookings/{id}/cancel` (owner or ADMIN)

No request body. Sets the booking's status to `CANCELLED` and returns it.

**Errors:** `401` · `403` not your booking (and you're not an admin) · `404` booking not found · `409` already cancelled

### `GET /api/admin/bookings` (ADMIN)

Returns every booking in the system. Protected by both the `/api/admin/**` URL rule and `@PreAuthorize("hasRole('ADMIN')")`.
