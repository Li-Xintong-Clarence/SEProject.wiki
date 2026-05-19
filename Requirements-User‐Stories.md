# 👥 User Stories

All user stories are derived from the product backlog and requirements report.  
Each story follows the format: **As a... I want... so that...**  
Acceptance criteria are written as checklists for testing.

## Legend

- **Priority**: P1 (Must-have), P2 (Should-have), P3 (Nice-to-have)
- **Story Points**: Estimated effort (Fibonacci-like)
- **Status**: ✅ Done / 🚧 In progress / ⬜ Not started

---

## Customer Stories

### US‑01: User Registration (ID 1)
**As a** new customer  
**I want** to register for an account with my email and password  
**so that** I can use the e‑scooter rental service.

**Acceptance Criteria**
- [x] Registration form requires email, password, password confirmation.
- [x] Email must be unique.
- [x] Password stored as salted hash (bcrypt).
- [x] On success, user is logged in and redirected to home.
- [x] On failure, clear error messages shown.

**Priority**: P1 | **Story Points**: 3 | **Sprint**: 1 | **Status**: ✅ Done

---

### US‑02: User Login (ID 1)
**As a** registered customer  
**I want** to log in with my credentials  
**so that** I can access my account and make bookings.

**Acceptance Criteria**
- [x] Login form with email and password.
- [x] Successful login redirects to dashboard.
- [x] Failed login shows error ("Invalid email or password").
- [x] Session persists across pages (until logout).

**Priority**: P1 | **Story Points**: 2 | **Sprint**: 1 | **Status**: ✅ Done

---

### US‑03: Store Card Details for Quicker Bookings (ID 2)
**As a** customer  
**I want** to save my card details after a successful payment  
**so that** I don’t have to re-enter them for future bookings.

**Acceptance Criteria**
- [x] After payment, user is asked "Save card for next time?".
- [x] Only last 4 digits and expiry month/year are stored.
- [x] Saved card is pre‑filled on the next booking page.
- [x] User can delete saved card from profile.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 3 | **Status**: ✅ Done

---

### US‑04: View Hire Options and Costs (ID 4)
**As a** customer  
**I want** to see all hire periods (1hr, 4hrs, 1 day, 1 week) with their prices  
**so that** I can choose the most suitable and affordable option.

**Acceptance Criteria**
- [x] Logged‑in user sees four options with current prices.
- [x] Prices are retrieved from database (manager‑configurable).
- [x] Each option shows total cost and implied hourly rate.

**Priority**: P1 | **Story Points**: 2 | **Sprint**: 1 | **Status**: ✅ Done

---

### US‑05: Book an E‑Scooter (ID 5)
**As a** customer  
**I want** to select a scooter by its ID and choose a hire period  
**so that** I can reserve it for my desired time.

**Acceptance Criteria**
- [x] Only scooters marked "available" are selectable.
- [x] User picks start time (default = now, can choose future).
- [x] Booking confirmation shows scooter ID, period, total cost.
- [x] Scooter status changes to "unavailable" immediately.
- [x] Booking appears in "My Bookings".

**Priority**: P1 | **Story Points**: 5 | **Sprint**: 1 | **Status**: ✅ Done

---

### US‑06: Simulate Card Payment (ID 6)
**As a** customer  
**I want** to enter card details and complete a payment  
**so that** my booking is confirmed (without real money).

**Acceptance Criteria**
- [x] Payment form accepts any test card number (e.g., 4111 1111 1111 1111).
- [x] No real gateway call – system simulates success.
- [x] After "success", booking is finalised and confirmation shown.
- [x] On "failure" (if simulated), user can retry.

**Priority**: P1 | **Story Points**: 3 | **Sprint**: 1 | **Status**: ✅ Done

---

### US‑07: Receive Booking Confirmation by Email (ID 7)
**As a** customer  
**I want** to receive an email after successful booking  
**so that** I have a record of my reservation.

**Acceptance Criteria**
- [x] Email is sent to registered email address.
- [x] Content includes scooter ID, hire period, total cost, booking ID.
- [x] In development, email is logged to console (simulated SMTP).
- [x] (Optional) Real SMTP can be configured.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑08: Store and View Booking History (ID 8)
**As a** customer  
**I want** to see all my past and active bookings on demand  
**so that** I can track my usage and costs.

**Acceptance Criteria**
- [x] "My Bookings" page lists all bookings (active, completed, cancelled).
- [x] Each entry shows dates, scooter ID, total cost, status.
- [x] Active bookings have options to cancel or extend.

**Priority**: P1 | **Story Points**: 2 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑09: Cancel a Booking (ID 12)
**As a** customer  
**I want** to cancel an active booking before its start time  
**so that** I can free the scooter and avoid being charged.

**Acceptance Criteria**
- [x] Cancel button visible only for future bookings.
- [x] Confirmation dialog before cancellation.
- [x] After cancellation, booking status becomes "cancelled".
- [x] Scooter status returns to "available".
- [x] User receives cancellation confirmation (email or on‑screen).

**Priority**: P1 | **Story Points**: 3 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑10: Extend Current Booking (ID 11)
**As a** customer  
**I want** to extend my ongoing or future booking by adding more time  
**so that** I don’t have to create a new booking.

**Acceptance Criteria**
- [x] Extension option available for active (not cancelled/completed) bookings.
- [x] User can add 1h, 4h, 1d, or 1w.
- [x] System recalculates total cost (original + extra).
- [x] No double‑booking conflict – scooter remains assigned to user.
- [x] Updated end time shown in booking details.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 3 | **Status**: ✅ Done

---

### US‑11: Submit Fault Feedback (ID 13)
**As a** customer  
**I want** to report an issue or fault with a scooter  
**so that** the manager can fix it and improve service.

**Acceptance Criteria**
- [x] Feedback form includes scooter ID (optional) and description.
- [x] After submission, user sees confirmation.
- [x] Feedback stored in database with timestamp and user ID.
- [x] Manager can view all feedback in management interface.

**Priority**: P2 | **Story Points**: 2 | **Sprint**: 3 | **Status**: ✅ Done

---

### US‑12: View Scooter List with Availability & Location (ID 17)
**As a** customer  
**I want** to see a list of all scooters showing whether each is available and where it is located  
**so that** I can choose a nearby free scooter.

**Acceptance Criteria**
- [x] Table shows scooter ID, status (Available/Unavailable), location.
- [x] Status updates in real time after booking/cancellation.
- [x] Can filter by availability (optional).

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑13: View Scooter Locations on a Map (ID 18)
**As a** customer  
**I want** to see the five scooter locations on a visual map  
**so that** I can quickly find the nearest pickup point.

**Acceptance Criteria**
- [x] Map loads using 高德地图 (AMap) API (or Leaflet fallback).
- [x] Five markers correspond to scooter locations stored in DB.
- [x] Clicking a marker shows scooter ID and status.
- [x] Map is responsive and works on mobile.

**Priority**: P2 | **Story Points**: 5 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑14: Apply Discounts for Frequent Users, Students, Seniors (ID 22)
**As a** customer  
**I want** to receive an automatic discount if I am a student, senior, or ride more than 8 hours per week  
**so that** I pay less for my rentals.

**Acceptance Criteria**
- [x] Student discount (10%) applied if user ticks "I am a student".
- [x] Senior discount (15%) applied if user ticks "Senior citizen".
- [x] Frequent user discount (5%) applied if user’s total booked hours in last 7 days ≥ 8.
- [x] Discounts combine where applicable (e.g., student + frequent = 15%).
- [x] Discount shown in booking summary before payment.

**Priority**: P2 | **Story Points**: 5 | **Sprint**: 3 | **Status**: ✅ Done

---

## Manager Stories

### US‑15: Take Bookings for Unregistered Users (ID 9)
**As a** manager  
**I want** to create a booking on behalf of a guest (unregistered user)  
**so that** people without an account can still hire a scooter.

**Acceptance Criteria**
- [x] Manager interface has "Guest Booking" form.
- [x] Fields: guest name, email, scooter ID, hire period.
- [x] After creation, a booking record is stored with guest email.
- [x] Confirmation email sent to guest (simulated or real).
- [x] Scooter status updates to unavailable.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 3 | **Status**: ✅ Done

---

### US‑16: Update Scooter Status (ID 10)
**As a** manager (or system)  
**I want** the scooter status to automatically change to unavailable when booked, and back to available when cancelled or after end time  
**so that** double bookings are prevented.

**Acceptance Criteria**
- [x] After booking, scooter.status = 'unavailable'.
- [x] After cancellation, scooter.status = 'available'.
- [x] (Optional) After end time passes, system resets status (cron job or on‑access).

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑17: Configure Scooter Details and Costs (ID 16)
**As a** manager  
**I want** to edit scooter models, locations, and prices for each hire period  
**so that** I can adjust offers without changing code.

**Acceptance Criteria**
- [x] Management page shows all scooters with editable fields.
- [x] Can change price for 1h, 4h, 1d, 1w independently.
- [x] Changes are saved to database and instantly visible to customers.
- [x] Validation: prices must be positive numbers.

**Priority**: P1 | **Story Points**: 5 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑18: View Weekly Income by Rental Length (ID 19)
**As a** manager  
**I want** to see total income for the past week grouped by hire period (1h, 4h, 1d, 1w)  
**so that** I can identify which rental length is most popular.

**Acceptance Criteria**
- [x] Table shows: | Hire Period | Total Income | Number of Bookings |.
- [x] Data covers last 7 days (configurable date range).
- [x] Only completed (paid) bookings included.

**Priority**: P1 | **Story Points**: 3 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑19: View Combined Daily Income Over a Week (ID 20)
**As a** manager  
**I want** to see total income per day for the last 7 days (all hire periods combined)  
**so that** I can see daily revenue trends.

**Acceptance Criteria**
- [x] Table or chart shows each day (e.g., Mon–Sun) and total income.
- [x] Includes all rental types (1h,4h,1d,1w, including discounted weeks).
- [x] Can select different week ranges.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 3 | **Status**: ✅ Done

---

### US‑20: Plot Weekly Income Graphically (ID 21)
**As a** manager  
**I want** to see a bar or line chart of weekly income (by rental length or by day)  
**so that** I can quickly grasp trends visually.

**Acceptance Criteria**
- [x] Graph generated using Chart.js (or similar).
- [x] Two views: "By rental length" (bar chart) and "By day" (line chart).
- [x] Graph updates when date range changes.
- [x] Hover shows exact values.

**Priority**: P2 | **Story Points**: 5 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑21: Prioritise Feedback – Escalate High Priority (ID 14)
**As a** manager  
**I want** to mark a feedback item as "high priority" or "resolved"  
**so that** I can focus on urgent issues.

**Acceptance Criteria**
- [x] Manager sees list of feedback items.
- [x] Each item has buttons: "Mark High Priority", "Resolve".
- [x] High‑priority items appear highlighted (red border).
- [x] Resolved items are archived (not shown in active list by default).

**Priority**: P3 | **Story Points**: 2 | **Sprint**: 3 | **Status**: ✅ Done

---

### US‑22: View High Priority Issues (ID 15)
**As a** manager  
**I want** to see a filtered list of only high‑priority feedback  
**so that** I can address critical faults first.

**Acceptance Criteria**
- [x] Separate tab or filter "High Priority Only".
- [x] Shows all items marked as high priority (unresolved).
- [x] Can resolve directly from this view.

**Priority**: P3 | **Story Points**: 2 | **Sprint**: 3 | **Status**: ✅ Done

---

## Technical / Non‑functional Stories

### US‑23: Support Multiple Clients Simultaneously (ID 23)
**As a** system  
**I want** to handle several concurrent users making bookings  
**so that** no data is corrupted and no double bookings occur.

**Acceptance Criteria**
- [x] System tested with 5 concurrent browser sessions.
- [x] All requests complete without errors.
- [x] Database transactions prevent overlapping bookings for same scooter.
- [x] Response time < 2 seconds for 90% of requests.

**Priority**: P2 | **Story Points**: 5 | **Sprint**: 1 (partial) + 3 | **Status**: ✅ Done

---

### US‑24: Provide Responsive User Interface (ID 24)
**As a** user  
**I want** the website to work well on my phone, tablet, and desktop  
**so that** I can book a scooter from anywhere.

**Acceptance Criteria**
- [x] Layout uses CSS Grid/Flexbox with Tailwind CSS.
- [x] No horizontal scroll on screen widths ≥ 320px.
- [x] Navigation collapses to hamburger menu on mobile.
- [x] Touch targets are at least 44×44px.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 2 | **Status**: ✅ Done

---

### US‑25: Address Accessibility (ID 25)
**As a** user with visual or motor impairments  
**I want** the interface to have good colour contrast and readable fonts  
**so that** I can use the service comfortably.

**Acceptance Criteria**
- [x] Colour contrast ratio ≥ 4.5:1 for normal text (WCAG 2.1 AA).
- [x] Font sizes use relative units (rem), minimum 12px.
- [x] All images have alt text.
- [x] Keyboard navigable (tab order, focus indicators).
- [x] Error messages not conveyed by colour alone.

**Priority**: P2 | **Story Points**: 3 | **Sprint**: 3 | **Status**: ✅ Done

---

## Summary of Stories by Backlog ID

| Backlog ID | Story ID | Description | Priority | Status |
|------------|----------|-------------|----------|--------|
| 1 | US‑01, US‑02 | User accounts & login | P1 | ✅ |
| 2 | US‑03 | Store card details | P2 | ✅ |
| 3 | (covered by US‑01 password hashing) | Security | P2 | ✅ |
| 4 | US‑04 | View hire options | P1 | ✅ |
| 5 | US‑05 | Book scooter | P1 | ✅ |
| 6 | US‑06 | Simulated payment | P1 | ✅ |
| 7 | US‑07 | Email confirmation | P2 | ✅ |
| 8 | US‑08 | Store/display booking | P1 | ✅ |
| 9 | US‑15 | Staff booking for unregistered | P2 | ✅ |
| 10 | US‑16 | Update scooter status | P2 | ✅ |
| 11 | US‑10 | Extend booking | P2 | ✅ |
| 12 | US‑09 | Cancel booking | P1 | ✅ |
| 13 | US‑11 | Submit fault feedback | P2 | ✅ |
| 14 | US‑21 | Prioritise feedback | P3 | ✅ |
| 15 | US‑22 | View high priority issues | P3 | ✅ |
| 16 | US‑17 | Configure scooter details | P1 | ✅ |
| 17 | US‑12 | Scooter list availability | P2 | ✅ |
| 18 | US‑13 | Map locations | P2 | ✅ |
| 19 | US‑18 | Weekly income by rental length | P1 | ✅ |
| 20 | US‑19 | Daily income over week | P2 | ✅ |
| 21 | US‑20 | Graphical income | P2 | ✅ |
| 22 | US‑14 | Discounts | P2 | ✅ |
| 23 | US‑23 | Multiple clients | P2 | ✅ |
| 24 | US‑24 | Responsive UI | P2 | ✅ |
| 25 | US‑25 | Accessibility | P2 | ✅ |

*Last updated: 2026-05-19*