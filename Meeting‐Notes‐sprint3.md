# Sprint Planning Meeting – Sprint 3

**Meeting Type:** Sprint Planning Meeting  
**Date:** 13 April 2026  
**Time:** 16:30 – 17:30 (immediately after Sprint 2 Review)  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong (Scrum Master)  
**Note taker:** Yang Chengyi  

## Agenda
1. Review feedback from Sprint 2 Review and peer groups  
2. Select Sprint 3 backlog items (remaining Priority 2 + Priority 3)  
3. Define Sprint Goal  
4. Break down tasks and assign ownership  

## Discussion Points

### 1. Sprint Goal Definition
- **Summary:** Based on PO and peer feedback, Sprint 3 will complete all remaining features: extend booking, discounts, feedback system (including prioritisation), daily income graph, and accessibility improvements.  
- **Decisions:** Sprint Goal: “Complete all remaining backlog items (extend booking, discounts, feedback, daily income, accessibility) and deliver a fully functional system.”

### 2. Backlog Selection and Task Breakdown
- **Summary:** Selected items:  
  - ID11: Option to extend current booking  
  - ID13: Send short feedback for issues/faults  
  - ID14: Prioritise feedback – escalate high priority, resolve low priority  
  - ID15: View high priority issues  
  - ID20: View combined daily income over a week duration (graphical)  
  - ID22: Discount applied for frequent users (8+ hrs per week), students, senior citizens  
  - ID25: Address issues of accessibility (colour & font choices, etc.)  
- **Decisions:** Total estimated effort: 20 story points. Team capacity sufficient (4 members × 14 days = 56 person‑days). All tasks feasible within sprint.

### 3. Role Assignment and Sprint Planning
- **Summary:** Task distribution:  
  - Zhong Yuanxi (Backend): Extend booking API (calculate extra cost, update end time), discount logic (student, senior, frequent user), feedback submission API, daily income query (group by date), priority escalation API.  
  - Li Xintong (Scrum Master): Frontend for daily income line chart, feedback manager view (list with priority toggle), wiki finalisation (Technical Decisions page, backlog status).  
  - Yang Chengyi (Frontend): Extend booking UI (button on active booking), feedback submission form (customer), accessibility fixes (contrast, font sizes, ARIA labels, keyboard navigation).  
  - Shou Qihan (Test Engineer): Unit tests for extend, discount, feedback; integration tests for daily income; regression E2E tests for all customer journeys; update test report.  
- **Decisions:** All tasks recorded in issue tracker with labels “Sprint 3”. Daily stand‑ups scheduled for **20 April** (weekly) and final review on **27 April**.

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Implement extend booking API (cost recalculation, end time update) | Zhong Yuanxi | 16 Apr 2026 |
| Create discount logic (student 10%, senior 15%, frequent 5%) | Zhong Yuanxi | 17 Apr 2026 |
| Build feedback submission API (store issue, user ID, scooter ID) | Zhong Yuanxi | 18 Apr 2026 |
| Implement priority escalation API (manager marks high/low/resolved) | Zhong Yuanxi | 19 Apr 2026 |
| Write daily income SQL query (group by date for last 7 days) | Zhong Yuanxi | 18 Apr 2026 |
| Design extend booking UI button + duration picker | Yang Chengyi | 16 Apr 2026 |
| Create customer feedback form (text + optional scooter ID) | Yang Chengyi | 18 Apr 2026 |
| Accessibility audit and fixes (WCAG 2.1 AA) | Yang Chengyi | 22 Apr 2026 |
| Integrate daily income line chart (ECharts) on manager dashboard | Li Xintong | 20 Apr 2026 |
| Build manager feedback view (list, priority toggle, resolve) | Li Xintong | 21 Apr 2026 |
| Complete Technical Decisions wiki page | Li Xintong | 23 Apr 2026 |
| Update Product Backlog status (all done) | Li Xintong | 24 Apr 2026 |
| Write unit tests for extend booking, discount, feedback | Shou Qihan | 19 Apr 2026 |
| Write integration tests for daily income API | Shou Qihan | 20 Apr 2026 |
| Run full regression E2E suite (Playwright) | Shou Qihan | 24 Apr 2026 |
| Generate final test report with coverage | Shou Qihan | 25 Apr 2026 |

## Next Meeting
- **Date:** 20 April 2026 (Daily Stand‑up)  
- **Time:** 10:00 AM  

*Minutes approved by: Li Xintong*

---

# Daily Stand-up Meeting – Sprint 3 (Week 1)

**Meeting Type:** Daily Stand-up (Weekly)  
**Date:** 20 April 2026  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Updates from Each Member

- **Zhong Yuanxi**  
  - *Last week (13–19 Apr):* Completed extend booking API, discount logic (all three types), feedback submission API, priority escalation API, and daily income query.  
  - *Today:* Final integration of discount logic with payment flow; ensure discounts combine correctly.  
  - *Blockers:* None.

- **Li Xintong**  
  - *Last week (13–19 Apr):* Built manager feedback view (list, priority buttons, resolve). Started daily income line chart integration. Updated wiki partially.  
  - *Today:* Finish daily income line chart; complete Technical Decisions page.  
  - *Blockers:* None.

- **Yang Chengyi**  
  - *Last week (13–19 Apr):* Implemented extend booking UI (button on active booking, duration selector). Created customer feedback form.  
  - *Today:* Begin accessibility fixes: colour contrast check, font rem units, ARIA labels for buttons.  
  - *Blockers:* None.

- **Shou Qihan**  
  - *Last week (13–19 Apr):* Wrote unit tests for extend, discount, feedback (all passing). Started integration tests for daily income.  
  - *Today:* Finish integration tests; prepare regression E2E test script.  
  - *Blockers:* None.

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Complete discount integration with payment | Zhong Yuanxi | 21 Apr 2026 |
| Finish daily income line chart | Li Xintong | 21 Apr 2026 |
| Complete accessibility fixes (contrast, ARIA) | Yang Chengyi | 22 Apr 2026 |
| Run regression E2E tests | Shou Qihan | 24 Apr 2026 |
| Finalise Test Report with coverage data | Shou Qihan | 25 Apr 2026 |

## Next Meeting
- **Date:** 27 April 2026 (Sprint Review)  
- **Note:** No additional stand‑up before review; team will coordinate async for remaining minor tasks.

*Minutes approved by: Li Xintong*

---

# Sprint 3 Review Meeting

**Meeting Type:** Sprint Review  
**Date:** 27 April 2026  
**Time:** 15:00 – 16:30  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Agenda
1. Demo of completed Sprint 3 features (all remaining backlog items)  
2. Review against Sprint Goal  
3. Collect final feedback from Product Owner (simulated)  
4. Retrospective (what went well, what can improve for future projects)  
5. Confirm system readiness for final submission

## Demo Highlights

The team demonstrated all remaining features:

- **Extend current booking (ID11):**  
  - Customer with active booking clicks “Extend” → chooses additional duration (1h,4h,1d,1w) → price recalculated → payment simulation (additional cost) → booking end time updated.

- **Send short feedback for issues/faults (ID13):**  
  - Customer submits feedback form (description + optional scooter ID). Submission stored in database.

- **Prioritise feedback – escalate high priority (ID14) & view high priority issues (ID15):**  
  - Manager sees list of feedback items; can mark as “high priority” (red highlight) or “resolved”. Separate view shows only high‑priority unresolved issues.

- **View combined daily income over a week (ID20) + graphical (ID21 already done):**  
  - Manager dashboard now includes line chart (ECharts) showing total income per day for last 7 days (all rental types combined).

- **Discounts for frequent users, students, seniors (ID22):**  
  - During booking, if user ticks “Student” → 10% off; “Senior citizen” → 15% off; if user’s total booked hours in past 7 days ≥ 8 → additional 5% off. Discounts combine (e.g., student + frequent = 15% off). Displayed before payment.

- **Accessibility (ID25):**  
  - Colour contrast ratio ≥ 4.5:1 (checked with Lighthouse). Font sizes in rem (minimum 12px). All interactive elements have ARIA labels or descriptive text. Keyboard navigable (Tab, Enter). Error messages not colour‑dependent.

- **All other previously completed features** (login, booking, payment, cancel, map, income charts, configuration) still functional and regression‑tested.

## Feedback from Product Owner (Simulated)

- **Strengths:**  
  - All 25 backlog items completed (including Priority 3).  
  - Discount logic is comprehensive and works correctly.  
  - Feedback system with priority escalation is professional.  
  - Accessibility improvements show attention to detail.  
  - Documentation (wiki) is thorough and well‑structured.  

- **Final remarks:**  
  - “The system meets all requirements specified in the product backlog and project brief.”  
  - “Ready for final submission and demonstration.”

## Retrospective

### What went well
- All features delivered on time.  
- High test coverage (100% pass rate on 38 automated tests).  
- Effective collaboration between backend and frontend.  
- CI/CD pipeline ensured no regression.

### What can improve (for future projects)
- More upfront UI prototyping to reduce frontend adjustments late in sprint.  
- Pair programming for complex features (e.g., discount combination logic) could catch issues earlier.  
- Start documentation (wiki) earlier to avoid last‑minute updates.

## Final System Status

| Area | Status |
|------|--------|
| Product Backlog (25 items) | ✅ All completed |
| Functional requirements (P1, P2, P3) | ✅ Fully implemented |
| Non‑functional requirements (security, responsive, accessibility) | ✅ Satisfied |
| Automated tests (38 unit + integration) | ✅ 100% pass |
| Manual tests (8 system flows) | ✅ 100% pass |
| Documentation (wiki) | ✅ Complete |
| Demo video | ✅ Recorded (Sprint 4) |

## Next Steps

- **Sprint 4 (Final Polish & Demonstration):** 27 April – 11 May 2026  
  - Focus on bug fixes, final testing, demo video recording, and wiki finalisation.  
- **Sprint 4 Planning Meeting:** 27 April 2026, immediately after this review (16:30).

*Minutes approved by: Li Xintong*