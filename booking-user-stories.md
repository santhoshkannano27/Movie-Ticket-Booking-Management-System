# Movie Ticket Booking Management System — User Stories

## US-008: Notify Booking Confirmation

**As a** customer
**I want** to receive a confirmation notification after my booking succeeds
**So that** I have proof of booking and my ticket details on hand

**Acceptance Criteria**
- Given a booking's status becomes `confirmed` after successful payment, the system sends an email and SMS containing: booking ID, movie title, theater/screen, show date & time, seat numbers, amount paid, and a QR/barcode ticket
- Notification is dispatched within 30 seconds of payment confirmation (see US-009)
- If email/SMS delivery fails, the system retries up to 3 times with exponential backoff, then falls back to an in-app notification
- The confirmed ticket is always viewable in "My Bookings" regardless of notification delivery status
- Notification events are logged (sent/failed/retried) for support and audit purposes

**Notes**
- Delivered asynchronously via the message queue so payment confirmation isn't blocked by notification latency

---

## US-009: Define Booking SLA

**As a** business stakeholder / system operator
**I want** defined service-level agreements for each stage of the booking lifecycle
**So that** users get timely, predictable service and breaches are measurable

**Acceptance Criteria**
| Stage | SLA Target |
|---|---|
| Seat hold duration | Auto-expires after 5 minutes if payment isn't completed |
| Payment confirmation processing | ≤ 10 seconds after gateway responds |
| Booking confirmation notification | ≤ 30 seconds after payment success (US-008) |
| Seat map load | ≤ 1 second |
| Cancellation/refund initiation | ≤ 1 minute after cancellation request |

- SLA thresholds are configurable per show type (e.g., premiere/high-demand shows may use tighter holds to increase turnover)
- Any SLA breach is logged and triggers an alert to the ops/monitoring channel
- SLA compliance is reportable (e.g., % of bookings confirmed within target) for admin dashboards

---

## US-010: Route Booking Request by Show Type

**As a** system
**I want** to route incoming booking requests based on the show's type
**So that** the correct business rules, pricing tier, and capacity handling are applied automatically

**Acceptance Criteria**
- Each show record carries a `show_type` attribute (e.g., `regular`, `premiere`, `3D`, `IMAX`, `special_event`)
- Routing rules apply per type, for example:
  | Show Type | Routing Behavior |
  |---|---|
  | Regular | Standard booking flow, standard SLA |
  | Premiere / Special Event | Additional validation (e.g., 1 booking per user), premium pricing tier, tighter seat-hold SLA |
  | 3D / IMAX | Standard flow + surcharge pricing rule applied |
- Routing rules are configurable by an admin (via config/admin panel) without requiring a code deployment
- Each booking request logs which routing rule/show type was applied, for auditing and troubleshooting
- Invalid or missing `show_type` defaults to the `regular` route and is flagged for data-quality review
