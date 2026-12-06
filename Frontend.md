# Frontend

A single-page web UI served by Spring Boot from `src/main/resources/static/`. It's plain HTML, CSS and JavaScript, with no framework and no build step.

| File | Purpose |
|---|---|
| `index.html` | Layout: top bar, three views, and the login and booking dialogs (`<dialog>`) |
| `css/app.css` | Styles |
| `js/app.js` | All behaviour (~330 lines) |

Open http://localhost:8080/. These files are public (see [[Security]]); the API calls they make still need a login.

## Views

| Tab | Visible to | What it does |
|---|---|---|
| **Rooms** | Everyone | Room cards with type, number and price per night (₹). **Book** opens the booking dialog, or the login dialog if you aren't logged in. |
| **My bookings** | Logged-in users | Table of your bookings, with **Cancel** for confirmed ones |
| **Admin** | `ROLE_ADMIN` only | Add a room, edit type and price of existing rooms, list all bookings |

**Booking dialog.** Pick check-in and check-out dates. The dialog shows the total (`nights × price`), calculated in the browser. The minimum dates are today and tomorrow.

**Login dialog.** Has two tabs, **Log in** and **Register**. Register calls `POST /api/auth/register` and then logs you in.

## How it talks to the API

Every call goes through one helper, `api(path, { method, body, auth })`, which:
- adds `Authorization: Basic …` when logged in,
- adds `X-Requested-With: XMLHttpRequest`, so a 401 doesn't trigger the browser's own login pop-up,
- parses the JSON response and, on error, throws an `Error` with the server's `detail` message (or a friendly text for 401 and 403).

## Login state

- "Logging in" means calling `GET /api/auth/me` with the entered credentials. A 200 means they're valid, and the response gives the roles.
- The Base64 `username:password` string is kept in **`sessionStorage`**, so closing the tab logs you out.
- Elements with `data-auth="user"` or `data-auth="admin"` are shown or hidden based on the roles from `/me`.

> Base64 isn't encryption. Anyone with access to the browser tab can decode the stored credentials. That's acceptable for a demo; a production app should use short-lived tokens. See [[Known Issues and Roadmap|Known-Issues-and-Roadmap]].

## Optimistic locking in the UI

When an admin clicks **Save** on a room, the UI sends the `version` it loaded with the list. If another admin saved first, the API returns 409 and the UI shows the message in a red toast. The table then reloads with the fresh version.

## Safety

All server data is HTML-escaped with the `esc()` helper before it goes into `innerHTML`, which prevents XSS through room numbers or usernames.
