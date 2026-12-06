# Error Handling

Errors are turned into HTTP responses in one place: `exception/GlobalExceptionHandler` (`@RestControllerAdvice`). Every handler returns Spring's **`ProblemDetail`**, the standard error format from RFC 9457 (`Content-Type: application/problem+json`).

## Response shape

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Room 101 is already booked for these dates",
  "instance": "/api/bookings"
}
```

The web UI shows the `detail` field to the user.

## Exception → status mapping

| Exception | Thrown when | Status | `detail` |
|---|---|---|---|
| `MethodArgumentNotValidException` | A `@Valid` request body breaks a validation rule | **400** | List of field errors, e.g. `[password: size must be between 6 and 2147483647]` |
| `NotFoundException` | Room, booking or user doesn't exist | **404** | e.g. `Room not found: 42` |
| `BookingException` | Business rule broken: overlapping dates, `checkOut` not after `checkIn`, already cancelled, username taken | **409** | The exception message |
| `ObjectOptimisticLockingFailureException` | Stale `version` on a room update, or a concurrent update | **409** | "This record was changed by someone else. Reload it and try again." |
| `PessimisticLockingFailureException` | The room's row lock wasn't acquired within 5 s | **409** | "The room is busy being booked by someone else. Please retry." |

## Handled by Spring itself

| Situation | Status | Who |
|---|---|---|
| Missing or wrong credentials | **401** | Spring Security (empty body) |
| Logged in but wrong role, or cancelling someone else's booking (`AccessDeniedException`) | **403** | Spring Security |
| Malformed JSON body | **400** | Spring MVC |
| Unknown URL | **404** | Spring MVC |
| Wrong HTTP method | **405** | Spring MVC |
| Anything unhandled, e.g. a database constraint violation | **500** | Spring Boot default error handling |

## Custom exceptions

```java
public class BookingException extends RuntimeException { … }   // → 409
public class NotFoundException extends RuntimeException { … }  // → 404
```

Both are unchecked (`RuntimeException`), so throwing one inside a `@Transactional` method also **rolls back** the transaction.

## Adding a new error type

1. Create an exception class in `exception/`.
2. Throw it from the service.
3. Add a handler method:

```java
@ExceptionHandler(MyNewException.class)
public ProblemDetail myNew(MyNewException ex) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
}
```

## Known gaps

Database unique-constraint violations (`DataIntegrityViolationException`) aren't handled yet, so creating a room with an existing room number returns **500** instead of 409. See [[Known Issues and Roadmap|Known-Issues-and-Roadmap]].
