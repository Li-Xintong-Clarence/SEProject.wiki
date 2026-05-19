# Sprint Planning Meeting – Sprint 2

**Meeting Type:** Sprint Planning Meeting  
**Date:** 2 April 2026  
**Time:** 16:30 – 17:30 (immediately after Sprint 1 Review)  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong (Scrum Master)  
**Note taker:** Yang Chengyi  

## Agenda
1. Review feedback from Sprint 1 Review  
2. Select Sprint 2 backlog items (Priority 1 remaining + Priority 2 core)  
3. Define Sprint Goal  
4. Break down tasks and assign ownership  

## Discussion Points

### 1. Sprint Goal Definition
- **Summary:** Based on PO feedback, Sprint 2 will add manager features (configuration, income statistics), map display, email confirmation, cancel booking, and responsive improvements.  
- **Decisions:** Sprint Goal: “Deliver manager configuration and income analytics, plus customer email confirmation, cancellation, and map view.”

### 2. Backlog Selection and Task Breakdown
- **Summary:** Selected items:  
  - ID7: Send booking confirmation via email (simulated)  
  - ID8: Store & display booking confirmation  
  - ID12: Cancel booking  
  - ID16: Configure e‑scooter details and costs (manager)  
  - ID19: View weekly income by rental length (manager)  
  - ID21: Plot weekly income graphically  
  - ID10: Update scooter status on booking (already partially done, ensure full)  
  - ID17: Display scooter list with availability/location  
  - ID18: Display five scooter locations on a visual map (AMap)  
- **Decisions:** Total estimated effort: 24 story points. Team capacity: 4 members × 10 days = 40 person‑days, feasible.

### 3. Role Assignment and Sprint Planning
- **Summary:** Task distribution:  
  - Zhong Yuanxi (Backend): Email simulation API, cancel booking API, weekly income query, pricing config API, scooter status update logic.  
  - Li Xintong (Scrum Master): Manager login UI, configuration pages (scooter list editor), income chart frontend integration, wiki updates.  
  - Yang Chengyi (Frontend): Cancel booking UI, map integration (AMap), scooter list with availability, responsive CSS improvements.  
  - Shou Qihan (Test Engineer): Integration tests for new endpoints, E2E tests for manager flows, concurrency test automation.  
- **Decisions:** All tasks recorded in issue tracker with labels “Sprint 2”. Daily stand‑ups scheduled for **7 April** and **10 April** (twice this sprint due to shorter duration? Actually Sprint 2 is 11 days, we keep weekly on Mondays: 7 April and 14 April? But sprint ends 13 Apr, so one stand-up on 7 Apr and final review on 13 Apr. Adjust accordingly.)

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Implement email confirmation (console log) | Zhong Yuanxi | 4 Apr 2026 |
| Create cancel booking API endpoint | Zhong Yuanxi | 5 Apr 2026 |
| Build weekly income SQL query (group by hire period) | Zhong Yuanxi | 6 Apr 2026 |
| Implement manager authentication & role filter | Zhong Yuanxi | 4 Apr 2026 |
| Create pricing configuration API (CRUD for hire costs) | Zhong Yuanxi | 7 Apr 2026 |
| Design manager dashboard UI (sidebar, tables) | Li Xintong | 6 Apr 2026 |
| Build scooter list editor (manager) – update prices | Li Xintong | 8 Apr 2026 |
| Integrate ECharts for weekly income bar chart | Li Xintong | 9 Apr 2026 |
| Implement cancel booking UI button + confirmation | Yang Chengyi | 5 Apr 2026 |
| Integrate AMap (高德地图) with five static markers | Yang Chengyi | 7 Apr 2026 |
| Create customer scooter list table (availability status) | Yang Chengyi | 6 Apr 2026 |
| Improve responsive CSS (mobile view) | Yang Chengyi | 10 Apr 2026 |
| Write integration tests for cancel, income, config | Shou Qihan | 8 Apr 2026 |
| Write Playwright E2E test for manager price update | Shou Qihan | 9 Apr 2026 |
| Automate concurrency test (10 users) | Shou Qihan | 10 Apr 2026 |
| Update wiki: add design subpages (Database, API) | Li Xintong | 10 Apr 2026 |

## Next Meeting
- **Date:** 7 April 2026 (Daily Stand‑up)  
- **Time:** 10:00 AM  

*Minutes approved by: Li Xintong*

---

# Daily Stand-up Meeting – Sprint 2 (Week 1)

**Meeting Type:** Daily Stand-up (Weekly)  
**Date:** 7 April 2026  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Updates from Each Member

- **Zhong Yuanxi**  
  - *Yesterday (6 Apr):* Completed email simulation (console log), cancel booking API, and weekly income query. Started pricing config API.  
  - *Today:* Finish pricing config API; implement manager role filter in security config.  
  - *Blockers:* None.

- **Li Xintong**  
  - *Yesterday (6 Apr):* Designed manager dashboard UI mockups; started Vue router for admin pages.  
  - *Today:* Build manager login page and scooter list editor (display scooters, edit prices).  
  - *Blockers:* Need pricing API to test updates – expected tomorrow.

- **Yang Chengyi**  
  - *Yesterday (6 Apr):* Created customer scooter list table (shows ID, status, location). Started AMap integration.  
  - *Today:* Finish map with five markers; add cancel booking button to booking history.  
  - *Blockers:* None.

- **Shou Qihan**  
  - *Yesterday (6 Apr):* Wrote integration tests for cancel booking API; set up Playwright.  
  - *Today:* Write integration tests for weekly income and pricing config; start E2E test for manager login.  
  - *Blockers:* None.

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Provide pricing API endpoint for frontend | Zhong Yuanxi | 8 Apr 2026 |
| Complete responsive CSS improvements | Yang Chengyi | 10 Apr 2026 |
| Finish E2E test for manager price update | Shou Qihan | 9 Apr 2026 |

## Next Meeting
- **Date:** 13 April 2026 (Sprint Review – no separate stand‑up before review)  
- **Note:** Next weekly stand‑up would be 14 April but sprint ends 13 April. Instead, team will coordinate async.

*Minutes approved by: Li Xintong*

---

# Sprint 2 Review Meeting

**Meeting Type:** Sprint Review  
**Date:** 13 April 2026  
**Time:** 15:00 – 16:30  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Agenda
1. Demo of completed Sprint 2 features  
2. Review against Sprint Goal  
3. Collect feedback from Product Owner and peer groups  
4. Retrospective (what went well, what can improve)  
5. Identify action items for Sprint 3

## Demo Highlights

The team demonstrated the following working features:

- **Email confirmation (ID7):**  
  - After successful booking, email (simulated) printed to console: “Booking confirmed for user@example.com”.  

- **Store & display booking confirmation (ID8):**  
  - “My Bookings” page shows all user bookings with status (active, cancelled, completed).  

- **Cancel booking (ID12):**  
  - User clicks “Cancel” on active booking → confirmation dialog → booking status changes to “cancelled” → scooter becomes available again.  

- **Configure scooter details & costs (ID16 – manager):**  
  - Manager logs in (admin/admin123) → sees list of scooters with editable price fields (1h,4h,1d,1w).  
  - Changes saved to database and instantly reflected in customer hire options.  

- **View weekly income by rental length (ID19) + graphical plot (ID21):**  
  - Manager selects date range (default last 7 days) → bar chart (ECharts) shows total income for 1h,4h,1d,1w.  
  - Data aggregates completed bookings.  

- **Update scooter status (ID10):**  
  - Fully integrated: booking changes status to “unavailable”; cancellation sets back to “available”.  

- **Display scooter list with availability (ID17):**  
  - Customer sees table: scooter ID, status (green/red badge), location (text).  

- **Map with five locations (ID18):**  
  - AMap (高德地图) loads with five markers corresponding to scooters’ latitude/longitude from database.  

- **Responsive UI (ID24 – part of NF):**  
  - Layout adapts to mobile screen (CSS Grid/Flexbox).  

## Feedback from Product Owner and Peer Groups

- **Strengths:**  
  - Manager dashboard is intuitive; price update works in real time.  
  - Map integration adds visual value.  
  - Test coverage improved (integration tests added).  

- **Suggestions for Sprint 3:**  
  - Add **extend booking** (ID11) – useful for users.  
  - Implement **discounts** (ID22) for frequent users, students, seniors.  
  - Add **feedback/issues** system (ID13,14,15).  
  - Improve accessibility (ID25) – colour contrast, ARIA labels.  
  - Add daily income line chart (ID20).  

## Retrospective

### What went well
- Manager features completed without major bugs.  
- Map integration worked first time.  
- Integration tests caught API contract issues early.

### What can improve
- Yang Chengyi still had some frontend delays (responsive CSS took longer).  
- Need more automated E2E tests for customer journeys.  
- Documentation (wiki) needs technical decisions page.

### Action Items for Sprint 3

| Action | Owner | Due |
|--------|-------|-----|
| Implement extend booking API + UI | Zhong + Yang | Sprint 3 |
| Implement discount logic (student, senior, frequent) | Zhong Yuanxi | Sprint 3 |
| Build feedback submission API and manager view | Zhong + Yang | Sprint 3 |
| Add daily income line chart (ID20) | Zhong + Yang | Sprint 3 |
| Accessibility audit and fixes (contrast, font, ARIA) | Yang Chengyi | Sprint 3 |
| Complete Technical Decisions wiki page | Li Xintong | Sprint 3 |
| Write unit tests for extend and discount | Shou Qihan | Sprint 3 |
| Run regression test suite (Playwright) | Shou Qihan | Sprint 3 |

## Next Steps

- **Sprint 3 Planning Meeting:** 13 April 2026, immediately after this review (16:30).  
- **Sprint 3 Start:** 13 April 2026.

*Minutes approved by: Li Xintong*