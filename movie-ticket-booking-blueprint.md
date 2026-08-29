# Movie Ticket Booking Management System — Blueprint

## 1. Overview
A platform that lets users browse movies, view showtimes, select seats, and book tickets online, while admins/theater staff manage movies, shows, screens, and pricing.

## 2. Actors
- **Customer** — browses movies, books/cancels tickets, makes payments, views booking history
- **Theater Admin** — manages screens, shows, pricing, seat layouts
- **Super Admin** — manages theaters, movies, admins, reports
- **Payment Gateway** — external service for transactions

## 3. Functional Requirements
- User registration/login (email, phone, OAuth)
- Browse movies by city/theater/genre/language/date
- View showtimes and seat availability (real-time)
- Seat selection with temporary hold/lock (avoid double booking)
- Payment processing and ticket generation (QR/barcode)
- Booking cancellation & refund
- Notifications (email/SMS) for booking confirmation
- Admin: CRUD for movies, theaters, screens, shows, seat pricing
- Reports: revenue, occupancy, popular shows

## 4. Non-Functional Requirements
- Handle concurrent seat booking without conflicts (concurrency control)
- High availability during peak booking windows
- Sub-second seat-map load time
- Secure payment handling (PCI-DSS compliant gateway, no card storage)
- Scalability for multiple cities/theaters

## 5. High-Level Architecture
```
[Client: Web/Mobile App]
        |
   [API Gateway]
        |
 -------------------------------
 |        |         |          |
[Auth] [Booking] [Catalog]  [Payment]
Service  Service   Service   Service
 |        |         |          |
        [Message Queue] (booking hold expiry, notifications)
        |
      [Database(s)] + [Cache (Redis - seat locks)]
        |
   [Notification Service] -> Email/SMS
```
- **Catalog Service**: movies, theaters, screens, shows
- **Booking Service**: seat selection, locking, order creation
- **Payment Service**: integrates with gateway (Stripe/Razorpay/PayPal)
- **Redis**: short-lived seat locks (e.g., 5–10 min hold) to prevent double booking
- **Message Queue** (Kafka/RabbitMQ): async notification, lock-expiry cleanup

## 6. Database Schema (Core Tables)

**users**
`id, name, email, phone, password_hash, role, created_at`

**theaters**
`id, name, city, address, total_screens`

**screens**
`id, theater_id, name, total_seats, seat_layout_json`

**movies**
`id, title, genre, language, duration_min, release_date, rating`

**shows**
`id, movie_id, screen_id, start_time, end_time, base_price`

**seats**
`id, screen_id, seat_number, seat_type (regular/premium/recliner)`

**show_seats** (per-show seat status)
`id, show_id, seat_id, status (available/locked/booked), price`

**bookings**
`id, user_id, show_id, booking_time, status (pending/confirmed/cancelled), total_amount`

**booking_seats**
`id, booking_id, show_seat_id`

**payments**
`id, booking_id, amount, status, gateway_txn_id, paid_at`

## 7. Key API Endpoints
```
GET  /movies?city=&date=&genre=
GET  /movies/{id}/shows?date=
GET  /shows/{id}/seats
POST /bookings/hold          { show_id, seat_ids }   -> temp lock
POST /bookings/confirm       { booking_id, payment_token }
POST /bookings/{id}/cancel
GET  /users/{id}/bookings

# Admin
POST /admin/movies
POST /admin/shows
PUT  /admin/shows/{id}/pricing
GET  /admin/reports/revenue?theater_id=&range=
```

## 8. Booking Flow (Sequence)
1. User selects show → fetches live seat map
2. User selects seats → `POST /bookings/hold` locks seats in Redis (TTL ~5 min) and marks `show_seats.status = locked`
3. User proceeds to payment → payment gateway call
4. On success → `POST /bookings/confirm`: booking status = confirmed, seats = booked, ticket + QR generated, confirmation sent via queue
5. On failure/timeout → lock expires, seats auto-release back to available

## 9. Concurrency & Consistency
- Use Redis `SETNX`/distributed lock per seat during hold phase
- Final booking write wrapped in a DB transaction with row-level locking on `show_seats`
- Idempotency key on payment confirmation to prevent duplicate bookings

## 10. Suggested Tech Stack
| Layer | Options |
|---|---|
| Frontend | React / Flutter (mobile) |
| Backend | Node.js (NestJS) / Java (Spring Boot) / Django |
| Database | PostgreSQL (transactional core) |
| Cache/Locking | Redis |
| Queue | Kafka / RabbitMQ |
| Payments | Stripe / Razorpay |
| Hosting | AWS/GCP with auto-scaling, CDN for static assets |

## 11. Future Enhancements
- Loyalty points / offers engine
- Dynamic pricing based on demand
- Multi-language support
- Seat recommendation (best available)
