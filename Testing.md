# Testing

## Current state

The repository has one test: `HotelBookingApplicationTests`, which checks that the Spring context starts. Run it with:

```bash
./mvnw test
```

or right-click `src/test/java` in IntelliJ and choose **Run 'All Tests'**.

The test dependencies are already in `pom.xml`: JUnit 5, Mockito, AssertJ, Spring Security Test, and the Data JPA and WebMVC test slices.

## Manual testing

| Tool | How |
|---|---|
| **Web UI** | http://localhost:8080. Log in as `admin` in one browser and as a user in another. |
| **Swagger UI** | http://localhost:8080/swagger-ui.html. Click **Authorize**, enter the credentials, then **Try it out** on any endpoint. |
| **curl** | See the examples in [[REST API Reference|REST-API-Reference]]. |
| **Postman** | Import the OpenAPI spec from http://localhost:8080/v3/api-docs (*Import → Link*). |
| **H2 console** | http://localhost:8080/h2-console to inspect `rooms`, `bookings` and `app_users`. |

### Manual checklist

- [ ] Anonymous user can list rooms but gets 401 on `/api/bookings/me`
- [ ] Register with a password shorter than 6 characters returns 400
- [ ] USER gets 403 on `POST /api/rooms` and `GET /api/admin/bookings`
- [ ] Booking the same room for overlapping dates returns 409
- [ ] Back-to-back booking (check in on the previous guest's check-out day) succeeds
- [ ] USER can't cancel another user's booking (403); ADMIN can
- [ ] Cancelling twice returns 409
- [ ] Room update with an old `version` returns 409
- [ ] 10 parallel bookings for the same room and dates: exactly one returns 201

## Recommended automated tests

Spring Boot 4 moved the test annotations into per-technology modules. Use these imports.

| Level | Annotation | Import |
|---|---|---|
| Unit | `@ExtendWith(MockitoExtension.class)` | `org.mockito.junit.jupiter.MockitoExtension` |
| Repository | `@DataJpaTest` | `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest` |
| Web and security | `@WebMvcTest` | `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest` |
| Mock a bean | `@MockitoBean` | `org.springframework.test.context.bean.override.mockito.MockitoBean` |
| Fake login | `@WithMockUser(roles = "ADMIN")` | `org.springframework.security.test.context.support.WithMockUser` |

### Unit test: overlap is rejected

```java
@ExtendWith(MockitoExtension.class)
class BookingServiceTest {
    @Mock BookingRepository bookings;
    @Mock RoomRepository rooms;
    @Mock AppUserRepository users;
    @InjectMocks BookingService service;

    @Test
    void rejectsOverlappingBooking() {
        var in = LocalDate.now().plusDays(5);
        var out = in.plusDays(2);
        var room = new Room("101", "SINGLE", new BigDecimal("2500"));
        ReflectionTestUtils.setField(room, "id", 1L);
        when(rooms.findByIdForUpdate(1L)).thenReturn(Optional.of(room));
        when(bookings.existsOverlap(1L, in, out)).thenReturn(true);

        assertThatThrownBy(() -> service.book(new BookingRequest(1L, in, out), "sagar"))
                .isInstanceOf(BookingException.class);
        verify(bookings, never()).save(any());
    }
}
```

### Security test: USER can't create rooms

```java
@WebMvcTest(controllers = RoomController.class)
@Import(SecurityConfig.class)
class RoomSecurityTest {
    @Autowired MockMvc mvc;
    @MockitoBean RoomService roomService;

    @Test
    @WithMockUser(roles = "USER")
    void userGets403() throws Exception {
        mvc.perform(post("/api/rooms").contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"roomNumber":"9","type":"SINGLE","pricePerNight":1}"""))
           .andExpect(status().isForbidden());
    }
}
```

### Concurrency test: no double booking

Use `@SpringBootTest`, register 10 users, start 10 threads that all call `bookingService.book(...)` for the same room and dates behind a `CountDownLatch`, then assert that exactly one succeeded and nine threw `BookingException`.

### Real database

H2's locking isn't identical to production databases. Run the locking tests against PostgreSQL with **Testcontainers** (needs Docker).
