# 🎟️ Race-Condition-Safe Ticket & Slot Booking Service (Spring Boot 3 + PostgreSQL)

> **Reference architecture & take-home assignment blueprint** demonstrating how to prevent overselling under high concurrency using database-level pessimistic locking (`SELECT ... FOR UPDATE`), schema constraints, and a true multithreaded integration test.

🇬🇧 **Get the Full Production Source Code & Interview Cheatsheet (EN):** [Download via Boosty](https://boosty.to) | [Alternative Checkout via Lava.top](https://lava.top)

🇷🇺 **[Скачать полный исходный код и шпаргалку для собеседования (RU)](https://boosty.to)**

---

## 🎯 The Problem: Overselling Under High Concurrency

In standard Spring Boot take-home assignments, candidates often write a naive check-then-act flow:
1. Read `availableSeats` from the database.
2. Check `if (availableSeats > 0)`.
3. Decrement and save.

When **20 concurrent requests** hit the endpoint at the exact same millisecond for **5 remaining seats**, standard `READ COMMITTED` isolation lets multiple threads read `availableSeats > 0` simultaneously — resulting in **overselling** (e.g., 12 bookings confirmed for 5 seats).

---

## 🛡️ Architecture & Defense-in-Depth Solution

This reference implementation solves concurrency issues at **three independent layers**:

1. **Application & Transaction Layer (`PESSIMISTIC_WRITE`)**:
   Acquires an exclusive row-level lock (`SELECT ... FOR UPDATE`) on the event row inside a short `@Transactional` boundary, serializing concurrent booking attempts for the same event without blocking other events.
2. **Database Schema Layer (Flyway + `CHECK` Constraint)**:
   Enforces `CHECK (available_seats >= 0)` directly in PostgreSQL so data corruption is physically impossible even if another service writes to the table.
3. **Automated Expiration Cleanup (`@Scheduled`)**:
   Releases seats from unpaid/expired reservations automatically via a background scheduler.

### Core Locking Pattern (`BookingService.java` Preview)

```java
@Transactional
public BookingResponse createBooking(CreateBookingRequest request) {
    // 1. Acquire row-level lock (SELECT ... FOR UPDATE)
    Event event = eventRepository.findByIdWithLock(request.eventId())
            .orElseThrow(() -> new EntityNotFoundException("Event not found"));

    // 2. Safe check inside locked transaction
    if (event.getAvailableSeats() < request.seatsCount()) {
        throw new InsufficientSeatsException("Not enough seats available");
    }

    // 3. Atomic decrement & persist reservation
    event.setAvailableSeats(event.getAvailableSeats() - request.seatsCount());
    Booking booking = Booking.createPending(event, request.userEmail(), request.seatsCount());
    
    return BookingMapper.toResponse(bookingRepository.save(booking));
}
```

### True Multithreaded Concurrency Test (`ExecutorService` + `CountDownLatch`)

Most candidates only write single-threaded MockMvc tests that never catch race conditions. The full kit includes a real concurrent test firing **20 simultaneous threads** at an event with **5 seats**:

```text
[TestRunner] Starting 20 concurrent booking threads for 5 available seats...
[pool-2-thread-4]  -> 201 CREATED (Seat reserved, remaining: 4)
[pool-2-thread-11] -> 201 CREATED (Seat reserved, remaining: 3)
[pool-2-thread-1]  -> 201 CREATED (Seat reserved, remaining: 2)
[pool-2-thread-18] -> 201 CREATED (Seat reserved, remaining: 1)
[pool-2-thread-7]  -> 201 CREATED (Seat reserved, remaining: 0)
[pool-2-thread-2]  -> 409 CONFLICT (Not enough seats available)
... (14 more threads safely rejected with HTTP 409) ...
[Assertion] Confirmed bookings: 5 | Rejected (409): 15 | Remaining seats in DB: 0 ✅
```

---

## 📦 What's Included in the Full Kit?

If you are preparing for a **Java Backend (Junior+ / Middle)** technical interview or need a clean Spring Boot 3 starter template, the full archive includes:

* ✅ **Complete Compilable Project**: Java 21, Spring Boot 3.5, Maven, PostgreSQL 16, Flyway migrations, Lombok, JUnit 5, and H2 test profile (runs out of the box with `mvn test`).
* ✅ **Global Exception Handling**: Clean RFC-standard error responses via `@RestControllerAdvice`.
* ✅ **True Multithreaded Test Suite**: Ready-to-run `ExecutorService` + `CountDownLatch` concurrency stress test.
* ✅ **Code Review Interview Cheatsheet (EN + RU)**: Detailed answers to the **8 hardest team-lead follow-up questions** (deadlock prevention, `OPTIMISTIC` vs `PESSIMISTIC` locking trade-offs, connection pool sizing, and horizontal scaling).

---

## 🚀 Download the Complete Archive

* 🌍 **International (USD / EUR / Card)**: [Get Full Kit on Boosty (EN)](https://boosty.to) or [Buy via Lava.top (Mirror)](https://lava.top)

* 🇷🇺 **Для пользователей из РФ (Карты РФ / СБП)**: [Получить полный комплект на Boosty (RU)](https://boosty.to)

---

### Tech Stack
`Java 21` • `Spring Boot 3.5` • `Spring Data JPA` • `PostgreSQL 16` • `Flyway` • `JUnit 5` • `Maven`
