# Final Backlog Status

This table shows the status of every backlog item at the end of the project.

| ID | Description | Status | Notes |
|----|--------------------------------------------------|--------|-------|
| 1 | Support user accounts and user login | ✅ Done | Implemented in Sprint 1 |
| 2 | Option to store customer's card details for quicker bookings | ⚠️ Partial | Stored but not encrypted (not required for simulation) |
| 3 | If ID 2: good security for user accounts | ✅ Done | Passwords hashed, rate limiting |
| 4 | View hire options and cost: 1hr, 4hrs, 1day, 1week | ✅ Done | |
| 5 | Book an e-scooter; select e-scooter ID and hire period | ✅ Done | |
| 6 | Handle card payment for booking (simulated) | ✅ Done | |
| 7 | Send booking confirmation via email | ❌ Not done | Out of scope due to time |
| 8 | Store booking confirmation and display on demand | ✅ Done | |
| 9 | (Staff) Take bookings for unregistered users (req ID 7) | ❌ Not done | Not required for MVP |
| 10 | ID5: Update e-scooter status from available to unavailable | ⚠️ Partial | Manual status update only |
| 11 | ID5: Option to extend current booking | ❌ Not done | Postponed to future release |
| 12 | Cancel booking | ✅ Done | |
| 13 | Send short feedback for issues/faults | ✅ Done | |
| 14 | if ID13: Prioritise feedback - escalate to high priority, resolve for low priority | ❌ Not done | Feedback captured but prioritisation not implemented |
| 15 | if ID14: View high priority issues | ❌ Not done | Dependent on ID14 |
| 16 | Configure e-scooter details and costs | ✅ Done | Admin interface available |
| 17 | Display scooter list availability: availability/location if available | ✅ Done | |
| 18 | Display the five scooter locations on a visual map (see sheet 2) | ✅ Done | Map view integrated |
| 19 | View weekly income for rental options: 1hr, 4hr, day, week (tracking popular hire length) | ✅ Done | |
| 20 | View combined daily income over a week duration (tracking popular hire days- include 1hr, 4hr, 1day, discount 1week hire period in this statistic) | ✅ Done | |
| 21 | If ID 19, 20: plot weekly income graphically | ✅ Done | Chart view implemented |
| 22 | Discount applied for frequent users (8+hrs per week), students, senior citizens | ❌ Not done | Business logic not finalised |
| 23 | Support usage by multiple clients simultaneously | ✅ Done | Handled by backend concurrency |
| 24 | Provide a responsive user interface | ⚠️ Partial | Desktop optimised; mobile layout limited |
| 25 | Address issues of accessibility (colour & font choices, etc) | ⚠️ Partial | Basic contrast and font sizing applied, not fully WCAG compliant |

**Legend**  
✅ Done – fully implemented and tested  
⚠️ Partial – partially implemented (e.g., missing some AC)  
❌ Not done – not implemented