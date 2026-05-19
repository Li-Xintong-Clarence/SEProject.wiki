# Sprint Planning Meeting – Sprint 1

**Meeting Type:** Sprint Planning Meeting  
**Date:** 20 March 2026  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong (Scrum Master)  
**Note taker:** Yang Chengyi  

## Agenda
1. Review product backlog and select Sprint 1 items  
2. Define Sprint Goal  
3. Break down tasks and estimate effort  
4. Confirm team capacity and assign ownership  

## Discussion Points

### 1. Sprint Goal Definition
- **Summary:** The team agreed that Sprint 1 should focus on establishing the project foundation: setting up the development environment (Spring Boot + Vue + MySQL), defining the core module structure, and implementing a minimal viable feature (user authentication + basic booking flow).  
- **Decisions:** Sprint Goal: “Establish project infrastructure and deliver working user authentication and scooter booking (P1 items).”

### 2. Backlog Selection and Task Breakdown
- **Summary:** From the product backlog, the team selected Priority 1 items:  
  - ID1: User accounts & login  
  - ID4: View hire options & costs  
  - ID5: Book e-scooter (select ID, hire period)  
  - ID6: Simulated card payment  
  - ID23: Multiple clients support (concurrency foundation)  
- **Decisions:** Each story was split into technical tasks (Vue frontend, Spring Boot API, MySQL schema, unit tests). Effort estimated in story points (Fibonacci). Total estimated effort: 21 story points, matching team capacity (4 members × 5 days = 20 ideal points).

### 3. Role Assignment and Sprint Planning
- **Summary:** Task distribution:  
  - Shou Qihan (Test Engineer): Backend authentication logic, CI configuration, concurrency test setup.  
  - Li Xintong (Scrum Master): Frontend UI (login, registration), team coordination, wiki setup.  
  - Yang Chengyi (Frontend Developer): Booking UI, payment simulation frontend, documentation.  
  - Zhong Yuanxi (Backend Developer): Database schema, booking API, unit tests.  
- **Decisions:** All tasks recorded in issue tracker with labels “Sprint 1” and priority “High”. Daily stand-ups scheduled at 10:00 AM every Monday (weekly).

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Set up Spring Boot project + MySQL | Zhong Yuanxi | 22 Mar 2026 |
| Create User entity, repository, service | Zhong Yuanxi | 23 Mar 2026 |
| Implement registration & login API (JWT) | Shou Qihan | 24 Mar 2026 |
| Frontend scaffold (Vue + Vite) | Yang Chengyi | 22 Mar 2026 |
| Login & registration UI | Li Xintong | 24 Mar 2026 |
| Scooter entity & API skeleton | Zhong Yuanxi | 23 Mar 2026 |
| Booking UI (scooter list, hire period) | Yang Chengyi | 26 Mar 2026 |
| Payment simulation (mock) | Yang Chengyi | 27 Mar 2026 |
| Unit test setup (JUnit + Mockito) | Shou Qihan | 23 Mar 2026 |
| Concurrency test script | Shou Qihan | 28 Mar 2026 |
| Wiki initial pages (Home, Backlog, Team Process) | Li Xintong | 22 Mar 2026 |
| Setup GitHub Actions for CI | Shou Qihan | 23 Mar 2026 |

## Next Meeting
- **Date:** 23 March 2026 (Daily Stand‑up)  
- **Time:** 10:00 AM  

*Minutes approved by: Li Xintong*

---

# Daily Stand-up Meeting – Sprint 1 (Week 1)

**Meeting Type:** Daily Stand-up (Weekly)  
**Date:** 23 March 2026  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None (Yang Chengyi had prior leave on 21–22 Mar but returned)  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Updates from Each Member

- **Zhong Yuanxi**  
  - *Yesterday (22 Mar):* Created database schema (User, Scooter tables) and migration script.  
  - *Today:* Will implement booking API endpoints (create booking, check scooter availability).  
  - *Blockers:* None.

- **Li Xintong**  
  - *Yesterday (22 Mar):* Designed login UI mockups; started Vue component for login.  
  - *Today:* Continue frontend login page; integrate with backend API once available.  
  - *Blockers:* Waiting for API endpoint (expected by 24 Mar).

- **Yang Chengyi**  
  - *Yesterday (22 Mar):* Set up Vue router and basic layout; created placeholder pages.  
  - *Today:* Work on booking form UI (scooter selector, hire period dropdown).  
  - *Blockers:* None.

- **Shou Qihan**  
  - *Yesterday (22 Mar):* Completed Spring Boot security config and JWT utility class.  
  - *Today:* Finish registration/login API; write unit tests for auth service.  
  - *Blockers:* None.

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Provide API endpoint URL for frontend | Shou Qihan | 24 Mar 2026 |
| Update Sprint 1 task board with current progress | Li Xintong | 23 Mar 2026 |
| Prepare test data for booking tests | Zhong Yuanxi | 24 Mar 2026 |

## Next Meeting
- **Date:** 30 March 2026 (next weekly stand‑up)  
- **Time:** 10:00 AM  

*Minutes approved by: Li Xintong*

---

# Sprint 1 Review Meeting

**Meeting Type:** Sprint Review  
**Date:** 2 April 2026  
**Time:** 15:00 – 16:30  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Agenda
1. Demo of completed Sprint 1 features  
2. Review against Sprint Goal  
3. Collect feedback from Product Owner (simulated)  
4. Retrospective (what went well, what can improve)  
5. Identify action items for Sprint 2

## Demo Highlights

The team demonstrated the following working features (all Priority 1):

- **User registration & login** (ID1):  
  - New user can register with email/password.  
  - Passwords hashed with BCrypt.  
  - Login returns JWT token stored in localStorage.

- **View hire options & costs** (ID4):  
  - Logged‑in user sees four hire periods (1h, 4h, 1d, 1w) with prices fetched from database.

- **Book an e‑scooter** (ID5):  
  - User selects scooter ID from dropdown (only available scooters shown).  
  - Chooses hire period and start time (default = now).  
  - Booking record created; scooter status changes to “unavailable”.

- **Simulated card payment** (ID6):  
  - Payment form accepts any test card (e.g., 4111 1111 1111 1111).  
  - No real gateway – always returns success.  
  - Booking confirmation displayed.

- **Concurrency support** (ID23 – partial):  
  - Tested with two browsers simultaneously booking different scooters – no conflict.  
  - Basic database transaction isolation implemented.

## Feedback from Product Owner (Simulated)

- **Strengths:**  
  - Core rental flow works end‑to‑end.  
  - Good separation of frontend/backend.  
  - CI pipeline shows all tests passing.

- **Improvements requested for Sprint 2:**  
  - Add **email confirmation** (ID7) after booking.  
  - Implement **cancel booking** (ID12).  
  - Improve UI responsiveness (mobile view).  
  - Add **manager interface** for configuring scooter details (ID16) and viewing income (ID19, ID21).

## Retrospective

### What went well
- Early setup of database and API allowed parallel frontend work.  
- Unit tests caught several bugs before demo.  
- Daily stand‑ups (weekly) kept everyone aligned.

### What can improve
- Yang Chengyi’s absence in first week caused slight delay in frontend – need better catch‑up plan.  
- Concurrency testing could be more automated (manual for now).  
- More frequent integration testing between frontend and backend would help.

### Action Items for Sprint 2

| Action | Owner | Due |
|--------|-------|-----|
| Implement email confirmation (simulated) | Zhong Yuanxi | Sprint 2 |
| Implement cancel booking API + UI | Zhong + Yang | Sprint 2 |
| Improve responsive CSS (mobile) | Yang Chengyi | Sprint 2 |
| Manager login & configuration UI | Li Xintong | Sprint 2 |
| Weekly income API and chart | Zhong + Yang | Sprint 2 |
| Write integration tests for new endpoints | Shou Qihan | Sprint 2 |
| Update wiki with Sprint 1 retrospective | Li Xintong | 3 Apr 2026 |

## Next Steps

- **Sprint 2 Planning Meeting:** 2 April 2026, immediately after this review (16:30).  
- **Sprint 2 Start:** 2 April 2026.

*Minutes approved by: Li Xintong*