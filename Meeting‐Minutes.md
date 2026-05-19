# 📝 Meeting Minutes

This page records all Scrum events: Sprint Planning, Sprint Review, and weekly Daily Standups.  
All meetings are facilitated by Scrum Master (LI Xintong). Meeting notes are taken by the Scrum Master.
Detailed notes for each sprint can be found below:

- [Sprint 1 Meeting Notes](Meeting‐Notes‐sprint1)
- [Sprint 2 Meeting Notes](Meeting‐Notes‐sprint2)
- [Sprint 3 Meeting Notes](Meeting-Notes-sprint3)
- [Sprint 4 Meeting Notes](Meeting-Notes-sprint4)

---

## Sprint 1 (20 Mar – 2 Apr)

### Sprint 1 Planning

- **Date:** 20 Mar 2026  
- **Time:** 14:00 – 15:00  
- **Location:** Teams (online)  
- **Attendees:** LI Xintong (SM), ZHONG Yuanxi (Backend), YANG Chengyi (Frontend), SHOU Qihan (Test)  
- **Absent:** None  

**Agenda:**  
- Review product backlog priorities.  
- Select PBIs for Sprint 1.  
- Identify tasks and assign owners.  

**Selected PBIs (Priority 1):**  
- ID1: User accounts & login  
- ID4: View hire options & costs  
- ID5: Book e-scooter  
- ID6: Simulated card payment  
- ID23: Support multiple clients (partial, concurrency setup)  

**Task Breakdown & Allocation:**  

| Task | Owner | Estimate (h) | Notes |
|------|-------|--------------|-------|
| Setup Spring Boot project + MySQL | ZHONG | 4 | |
| Create User entity, repository, service | ZHONG | 3 | |
| Implement registration & login API (JWT) | ZHONG | 5 | |
| Basic frontend (Vue 3 + Vite) scaffold | YANG | 3 | |
| Login & registration UI | YANG | 4 | |
| Scooter entity & API skeleton | ZHONG | 2 | |
| Booking UI (scooter list, hire period selection) | YANG | 5 | |
| Payment simulation (mock) | YANG | 2 | |
| Unit test setup (JUnit + Mockito) | SHOU | 3 | |
| Concurrency test script | SHOU | 2 | |
| Wiki initial pages (Home, Backlog, Team Process) | LI | 2 | |
| Setup GitHub Actions for CI | SHOU | 2 | |

**Acceptance Criteria:**  
- Customer can register/login.  
- After login, see 4 hire options with prices.  
- Can book a scooter (select ID, hire period).  
- Simulated payment returns success.  
- System can handle at least 2 concurrent bookings (tested).  

**Sprint Goal:** *Establish core rental flow with authentication and payment simulation.*

---

### Daily Stand-ups (Weekly Summary)

**Week 1 (20–27 Mar)**  

| Date | Attendees | What was done | Plan next | Issues |
|------|-----------|---------------|-----------|--------|
| 20 Mar | All | (planning meeting) | - | - |
| 23 Mar | LI, ZHONG, SHOU | ZHONG: user API skeleton; LI: wiki setup; SHOU: test structure | YANG: start frontend; ZHONG: finish auth | YCG: absent (sick) |
| 25 Mar | LI, ZHONG, SHOU | ZHONG: JWT login working; SHOU: unit test for user service | YANG: UI login page | YCG: absent (still sick) |
| 27 Mar | All except YCG | ZHONG: booking API started; LI: backlog page done | SHOU: concurrency test; YCG: catch up frontend | YCG confirmed back on 30 Mar |

**Week 2 (30 Mar – 2 Apr)**  

| Date | Attendees | What was done | Plan next | Issues |
|------|-----------|---------------|-----------|--------|
| 30 Mar | All | YANG: login UI completed and integrated; ZHONG: booking API ready | Integration of booking UI | - |
| 1 Apr | All | YANG: payment simulation frontend; SHOU: wrote first 3 integration tests | Final testing | - |
| 2 Apr | All | (Sprint Review – see below) | - | - |

---

### Sprint 1 Review

- **Date:** 2 Apr 2026  
- **Time:** 15:00 – 16:00  
- **Location:** Teams + in-person demo  
- **Attendees:** All team members + PO (simulated)  

**Demo Highlights:**  
- User registration and login (JWT stored in localStorage).  
- Hire options (1h,4h,1d,1w) displayed with prices from database.  
- Booking a scooter: select ID, choose period, confirm.  
- Simulated payment: any test card (e.g., 4111 1111 1111 1111) → success message.  
- Concurrency test: two browsers booked different scooters simultaneously – no conflict.  

**Feedback from PO:**  
- Good progress on P1 features.  
- Need **email confirmation** (ID7) – add to Sprint 2.  
- Need **cancel booking** (ID12) – add to Sprint 2.  
- Frontend styling is basic – improve responsiveness.  

**Retrospective (What went well / What can improve):**  

| What went well | What can improve |
|----------------|------------------|
| Early DB schema and API structure | YCY’s absence caused frontend delay |
| Good test coverage (unit tests passing) | Need more frequent integration testing |
| Concurrency handled correctly | UI/UX should be discussed earlier |

**Action Items for Sprint 2:**  
- Implement email confirmation (simulated) – ZHONG  
- Implement cancel booking API + UI – YANG (frontend) & ZHONG (backend)  
- Improve responsiveness – YANG  
- Add more integration tests – SHOU  

---

## Sprint 2 (2 Apr – 13 Apr)

### Sprint 2 Planning

- **Date:** 2 Apr 2026 (after review)  
- **Time:** 16:00 – 17:00  
- **Attendees:** All  

**Selected PBIs (Priority 1 + Priority 2 core):**  
- ID7: Send booking confirmation via email (simulated)  
- ID8: Store & display booking confirmation  
- ID12: Cancel booking  
- ID16: Configure scooter details & costs (manager)  
- ID19: View weekly income by rental length (manager)  
- ID21: Plot weekly income graphically  
- ID10: Update scooter status on booking  
- ID17: Display scooter list with availability  
- ID18: Display five locations on a map (AMap)  

**Task Allocation (Next Sprint Plan – led by SHOU Qihan):**  

| Task | Owner | Notes |
|------|-------|-------|
| Email simulation (console log) | ZHONG | |
| Cancel booking API | ZHONG | |
| Manager login & role-based access | ZHONG | |
| Configure scooter pricing UI (manager) | YANG | |
| Weekly income API (group by hire period) | ZHONG | |
| Frontend income chart (ECharts) | YANG | |
| Map integration (AMap) | YANG | |
| Scooter list with status (customer view) | YANG | |
| Integration tests for new endpoints | SHOU | |
| E2E tests (Playwright) for manager flows | SHOU | |
| Update backlog coverage matrix | LI | |
| Continue wiki (Technical Decisions page) | LI | |

**Sprint Goal:** *Enable manager configuration, income statistics, map view, and complete core customer flows (cancel, email).*

---

### Daily Stand-ups (Weekly Summary)

**Week 3 (5–9 Apr)**  

| Date | Attendees | What was done | Plan next | Issues |
|------|-----------|---------------|-----------|--------|
| 5 Apr | All | ZHONG: email simulation done; SHOU: set up Playwright | YANG: start manager login UI | - |
| 7 Apr | All | YANG: manager dashboard skeleton; ZHONG: pricing config API | Integration | - |
| 9 Apr | All | SHOU: wrote integration tests for cancel; YANG: map markers placed | Continue | - |

**Week 4 (10–13 Apr)**  

| Date | Attendees | What was done | Plan next | Issues |
|------|-----------|---------------|-----------|--------|
| 10 Apr | All | ZHONG: weekly income query (SQL group by); YANG: income chart (bar) | Final polish | - |
| 12 Apr | All | SHOU: E2E test for manager price update passes | Review prep | - |
| 13 Apr | All | (Sprint Review) | - | - |

---

### Sprint 2 Review

- **Date:** 13 Apr 2026  
- **Time:** 15:00 – 16:00  
- **Attendees:** All + peer feedback from two other groups  

**Demo Highlights:**  
- Customer can cancel booking → scooter returns to available.  
- Email confirmation logged to console after booking.  
- Manager login (admin/admin123) → dashboard with:  
  - Scooter list editor (change price per period)  
  - Weekly income bar chart (1h/4h/1d/1w)  
  - Map with five scooter markers (AMap)  
- Scooter list shows availability status.  

**Peer Feedback Received:**  
- “Nice income chart – could add tooltips.”  
- “Map markers are static – consider dynamic from DB.”  
- “Responsive design works well on mobile.”  
- “Good test coverage visible in CI.”  

**Retrospective:**  

| What went well | What can improve |
|----------------|------------------|
| Completed all P1 + many P2 features | Some UI components need better error messages |
| Integration tests caught bugs early | Concurrency testing not fully automated yet |
| Peer feedback positive overall | Need to prioritise remaining P2 items (discounts, extend booking) |

**Action Items for Sprint 3:**  
- Add dynamic map markers (read from DB) – YANG  
- Implement **extend booking** (ID11) – ZHONG + YANG  
- Implement **discounts** (ID22) – ZHONG  
- Implement **feedback system** (ID13,14,15) – ZHONG (backend) + YANG (UI)  
- Daily income graph (ID20) – ZHONG + YANG  
- Accessibility improvements (ID25) – YANG  
- Complete test coverage report – SHOU  

---

## Sprint 3 (13 Apr – 27 Apr)

### Sprint 3 Planning

- **Date:** 13 Apr 2026 (after review)  
- **Time:** 16:00 – 17:00  
- **Attendees:** All  

**Selected PBIs (remaining Priority 2 + Priority 3):**  
- ID11: Extend current booking  
- ID13: Send short feedback for issues/faults  
- ID14: Prioritise feedback (escalate high priority)  
- ID15: View high priority issues  
- ID20: View combined daily income over a week  
- ID22: Discounts (frequent users, students, seniors)  
- ID25: Accessibility (colour, font)  

**Task Allocation:**  

| Task | Owner | Notes |
|------|-------|-------|
| Extend booking API (calculate extra cost) | ZHONG | |
| Extend booking UI (button on active booking) | YANG | |
| Discount logic (student, senior, frequent) | ZHONG | Apply during payment |
| Feedback submission API & table | ZHONG | |
| Manager feedback view with priority toggle | YANG | |
| Daily income API (group by date) | ZHONG | |
| Daily income line chart (ECharts) | YANG | |
| Accessibility audit (colour contrast, ARIA) | YANG | Use Lighthouse |
| Write unit tests for discount & extend | SHOU | |
| Regression test suite (Playwright) | SHOU | |
| Complete Technical Decisions page | LI | |
| Update backlog status (all items done) | LI | |

**Sprint Goal:** *Finish all remaining backlog items (including Priority 3) and deliver fully functional system.*

---

### Daily Stand-ups (Weekly Summary)

**Week 5 (14–20 Apr)**  

| Date | Attendees | What was done | Plan next | Issues |
|------|-----------|---------------|-----------|--------|
| 14 Apr | All | ZHONG: extend API half done; LI: updated wiki | Continue | - |
| 16 Apr | All | YANG: extend UI + discount checkbox (student/senior); ZHONG: discount logic | Combine | - |
| 18 Apr | All | SHOU: wrote tests for discount; YANG: feedback form UI | Finalise | - |

**Week 6 (21–27 Apr)**  

| Date | Attendees | What was done | Plan next | Issues |
|------|-----------|---------------|-----------|--------|
| 21 Apr | All | ZHONG: daily income API ready; YANG: line chart | Integration | - |
| 23 Apr | All | YANG: accessibility fixes (contrast, font rem); SHOU: regression tests passing | Review | - |
| 25 Apr | All | All features integrated; final testing | Prepare demo | - |
| 27 Apr | All | (Sprint Review) | - | - |

---

### Sprint 3 Review

- **Date:** 27 Apr 2026  
- **Time:** 15:00 – 16:30  
- **Location:** Teams (final demo for PO)  

**Demo Highlights:**  
- Customer can extend active booking (price recalculated).  
- Discounts: student 10%, senior 15%, frequent user (≥8h/week) 5% – shown before payment.  
- Feedback system: customer submits issue; manager sees list, can mark high priority, resolve.  
- Daily income line chart (last 7 days, combined).  
- Accessibility: colour contrast 4.5:1, relative font sizes, keyboard navigable.  
- All 25 backlog items completed.  

**PO Final Feedback:**  
- “Very complete system – all P1 and P2 done, even P3 features.”  
- “Documentation (wiki) is thorough – easy to navigate.”  
- “Good use of CI and test automation.”  
- “Minor: email simulation only console – acceptable per brief.”  

**Retrospective (Final):**  

| What went well | What can improve for future projects |
|----------------|--------------------------------------|
| Consistent sprint goals achieved | Frontend development should start earlier |
| High test coverage (100% pass rate) | Better communication when someone is absent |
| Clear wiki and issue tracking | Use more pair programming for complex features |

**No Sprint 4 (final demo sprint) – system ready for submission.**

---

## Sprint 4 (27 Apr – 11 May) – Final Polish & Demonstration

### Sprint 4 Planning

- **Date:** 27 Apr 2026 (after Sprint 3 review)  
- **Time:** 16:30 – 17:00  
- **Attendees:** All  

**Goal:** Prepare final deliverable, fix any remaining bugs, complete all documentation, and record demo video.

**Task Allocation:**  

| Task | Owner | Notes |
|------|-------|-------|
| Bug fixes from issue tracker (see table below) | ZHONG / YANG | Priority: high |
| Technical testing (concurrency, load) | SHOU | Simulate 10 users |
| Complete `Test-Report` page with coverage screenshots | SHOU | |
| Finalise `Technical Decisions` page | LI | |
| Create Sprint 4 demo video (5 min) | LI (coordinate) | |
| Update `Home` page with final quick start | LI | |
| Review all wiki pages for consistency | LI | |

### Bug Fixes & Technical Testing (Issue Tracker)

The following issues were resolved during Sprint 4:

| Issue # | Description | Priority | Status | Resolution |
|---------|-------------|----------|--------|-------------|
| #8 | Map markers not updating after DB change | High | ✅ Fixed | Changed to read from DB on page load |
| #12 | Discount not applying for frequent users correctly | Medium | ✅ Fixed | Fixed weekly hours calculation |
| #15 | JWT expiry not refreshed | Medium | ✅ Fixed | Increased expiry to 24h |
| #19 | CI sometimes fails due to port conflict | Low | ✅ Fixed | Used random port in tests |

**Technical Test Results (SHOU Qihan):**
- Concurrency test: 10 simulated users booking simultaneously – no deadlock, all bookings unique.  
- Response time: average < 500ms for API calls.  
- All 38 unit tests + 8 manual tests passed.  

### Final Demo (Sprint 4 Review)

- **Date:** 11 May 2026  
- **Time:** 14:00 – 15:00  
- **Recording:** Uploaded to Teams (link in wiki)  

**Demo Content:**  
- Customer flow: register → login → view map/scooters → book → pay (simulated) → receive email (console) → extend → cancel.  
- Manager flow: login → configure pricing → view weekly/daily income charts → see feedback → prioritise issues.  
- Responsive design on mobile.  

**Conclusion:** System meets all functional and non‑functional requirements. Ready for final submission.

---

## Attendance Records (All Sprints)

| Name | Sprint Planning 1 | Sprint Review 1 | Daily (avg) | Sprint Planning 2 | Sprint Review 2 | Sprint Planning 3 | Sprint Review 3 | Sprint Planning 4 |
|------|------------------|----------------|-------------|------------------|----------------|------------------|----------------|------------------|
| LI Xintong (SM) | ✅ | ✅ | 90% | ✅ | ✅ | ✅ | ✅ | ✅ |
| ZHONG Yuanxi | ✅ | ✅ | 100% | ✅ | ✅ | ✅ | ✅ | ✅ |
| YANG Chengyi | ✅ | ✅ | 60% (sick/leave) | ✅ | ✅ | ✅ | ✅ | ✅ |
| SHOU Qihan | ✅ | ✅ | 100% | ✅ | ✅ | ✅ | ✅ | ✅ |

*Note: YANG Chengyi’s absences were communicated in advance; catch‑up sessions were held.*

---

*Last updated: 2026-05-19*