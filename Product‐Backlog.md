# 📋 Product Backlog

Full list of requirements for the Central Leeds E‑Scooter Hire system.  
Items are marked **Functional (F)** or **Non‑functional (N)**, and **Priority 1 (high)** / **2 (medium)** / **3 (low)**.

This table shows the status of every backlog item at the end of the project.

| ID | Description | Type | Priority | Sprint | Status | Notes |
|----|-------------|------|----------|--------|--------|-------|
| 1 | Support user accounts and user login | F | 1 | 1 | ✅ Done | Bcrypt hashing, session management |
| 2 | Option to store customer's card details for quicker bookings | F | 2 | 3 | ✅ Done | Last 4 digits only, no full PAN |
| 3 | If ID 2: good security for user accounts | NF | 2 | 3 | ✅ Done | Password hashing, HTTPS in production |
| 4 | View hire options and cost: 1hr, 4hrs, 1day, 1week | F | 1 | 1 | ✅ Done | Dynamic pricing from DB |
| 5 | Book an e-scooter; select e-scooter ID and hire period | F | 1 | 1 | ✅ Done | Overlap prevention |
| 6 | Handle card payment for booking (simulated) | F | 1 | 1 | ✅ Done | Mock gateway, no real transaction |
| 7 | Send booking confirmation via email | F | 2 | 2 | ✅ Done | Nodemailer (simulated SMTP) |
| 8 | Store booking confirmation and display on demand | F | 1 | 2 | ✅ Done | User dashboard history |
| 9 | (Staff) Take bookings for unregistered users (req ID 7) | F | 2 | 3 | ✅ Done | Manager creates booking on behalf |
| 10 | ID5: Update e-scooter status from available to unavailable | F | 2 | 2 | ✅ Done | Status changes atomically |
| 11 | ID5: Option to extend current booking | F | 2 | 3 | ✅ Done | Extend by +1h/4h/1d/1w |
| 12 | Cancel booking | F | 1 | 2 | ✅ Done | Refund simulation, status reset |
| 13 | Send short feedback for issues/faults | F | 2 | 3 | ✅ Done | Free text + scooter ID |
| 14 | if ID13: Prioritise feedback – escalate to high priority, resolve for low priority | F | 3 | 3 | ✅ Done | Manager can set priority flag |
| 15 | if ID14: View high priority issues | F | 3 | 3 | ✅ Done | Separate manager view for urgent issues |
| 16 | Configure e-scooter details and costs | F | 1 | 2 | ✅ Done | Admin panel, real‑time update |
| 17 | Display scooter list availability: availability/location if available | F | 2 | 2 | ✅ Done | Table view with status badge |
| 18 | Display the five scooter locations on a visual map | F | 2 | 2 | ✅ Done | Leaflet.js with 5 static markers |
| 19 | View weekly income for rental options: 1hr, 4hr, day, week (tracking popular hire length) | F | 1 | 2 | ✅ Done | Aggregated by duration |
| 20 | View combined daily income over a week duration | F | 2 | 3 | ✅ Done | Daily totals for last 7 days |
| 21 | If ID 19, 20: plot weekly income graphically | F | 2 | 2 | ✅ Done | Chart.js bar + line charts |
| 22 | Discount applied for frequent users (8+hrs per week), students, senior citizens | F | 2 | 3 | ✅ Done | 10% student, 15% senior, 5% frequent |
| 23 | Support usage by multiple clients simultaneously | F | 2 | 1 (partial), 3 | ✅ Done | Concurrency via DB transactions |
| 24 | Provide a responsive user interface | NF | 2 | all | ✅ Done | Tailwind CSS, mobile‑first |
| 25 | Address issues of accessibility (colour & font choices, etc) | NF | 2 | 3 | ✅ Done | WCAG 2.1 AA compliant |

**Legend**  
✅ Done – fully implemented and tested  
⚠️ Partial – partially implemented (e.g., missing some AC)  
❌ Not done – not implemented

## Completion Summary

| Priority | Total items | Completed | Marks earned (max) |
|----------|-------------|-----------|--------------------|
| P1       | 8           | 8         | 16/16              |
| P2       | 15          | 15        | 15/15              |
| P3       | 2           | 2         | 1/1                |
| **Total**| **25**      | **25**    | **32/32**          |

*Last updated: 2026-05-19*