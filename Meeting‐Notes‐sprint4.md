# Sprint Planning Meeting – Sprint 4

**Meeting Type:** Sprint Planning Meeting  
**Date:** 27 April 2026  
**Time:** 16:30 – 17:15 (immediately after Sprint 3 Review)  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong (Scrum Master)  
**Note taker:** Yang Chengyi  

## Agenda
1. Review remaining issues and technical debt from previous sprints  
2. Define Sprint 4 goal (final polish and demonstration)  
3. Break down tasks for bug fixes, testing, documentation, and demo preparation  
4. Assign ownership and create timeline  

## Discussion Points

### 1. Sprint Goal Definition
- **Summary:** Sprint 4 is the final sprint before submission. No new features are added. Focus on fixing any remaining bugs, completing technical testing (concurrency, performance), finalising all wiki pages, and producing the demonstration video.  
- **Decisions:** Sprint Goal: “Deliver a fully tested, documented, and demonstrable system with no critical defects.”

### 2. Backlog Items for Sprint 4 (Non-feature tasks)
- **Summary:** No new PBIs from product backlog (all 25 items already completed). Instead, the team selected technical tasks:  
  - Resolve all open issues from issue tracker (see table below).  
  - Run full regression test suite (manual + automated).  
  - Conduct performance/concurrency test (10 users).  
  - Complete missing wiki pages (ensure all links work, add final content).  
  - Record and edit Sprint 4 demo video (5–7 minutes).  
  - Prepare final submission package (wiki export, source code tag).  

### 3. Issue Tracker Review (Open Issues at Start of Sprint 4)

The team reviewed the GitHub issue tracker. The following issues were still open (simulated for completeness):

| Issue # | Description | Priority | Assigned to | Status |
|---------|-------------|----------|-------------|--------|
| #23 | Map markers not updating after scooter location change in DB | Medium | Yang Chengyi | Open |
| #27 | JWT token expiry too short (1 hour) – user logs out unexpectedly | High | Zhong Yuanxi | Open |
| #31 | Discount combination: student + senior should not stack (only highest applies) | Low | Zhong Yuanxi | Open |
| #35 | Console error when AMap API rate limit exceeded (fallback not working) | Low | Yang Chengyi | Open |
| #38 | Some wiki internal links broken (spaces in page names) | Medium | Li Xintong | Open |

**Decision:** All issues above will be fixed during Sprint 4. Priority: #27 (high) first, then #23, #38, #31, #35.

### 4. Development Timeline (Gantt Chart – Text Representation)

The team created a high‑level timeline for Sprint 4 (27 Apr – 11 May):

| Week | Dates | Focus | Key tasks |
|------|-------|-------|------------|
| Week 1 | 27 Apr – 3 May | Bug fixes & technical testing | Fix #27, #23; run concurrency test; update wiki structure |
| Week 2 | 4 May – 10 May | Documentation & demo preparation | Complete wiki; record demo video; final regression test |
| 11 May | 11 May | Submission day | Tag release; export wiki; upload final materials |

**Resource allocation (person‑days):**  
- Zhong Yuanxi: 5 days (backend bug fixes, discount logic adjustment)  
- Yang Chengyi: 4 days (map fix, AMap fallback, UI tweaks)  
- Li Xintong: 5 days (wiki completion, link fixes, video recording coordination)  
- Shou Qihan: 6 days (regression testing, performance test, test report finalisation)

### 5. Role Assignment and Task Breakdown

| Task | Assigned to | Due date | Notes |
|------|-------------|----------|-------|
| Fix JWT expiry (increase to 24h) | Zhong Yuanxi | 28 Apr 2026 | |
| Fix discount combination (highest only) | Zhong Yuanxi | 29 Apr 2026 | |
| Update map markers to read from DB on each load | Yang Chengyi | 30 Apr 2026 | |
| Implement AMap fallback (text list if API fails) | Yang Chengyi | 2 May 2026 | |
| Run concurrency test (10 users, 5 minutes) | Shou Qihan | 29 Apr 2026 | Log results |
| Run full regression E2E suite (Playwright) | Shou Qihan | 6 May 2026 | |
| Produce final test report with coverage screenshots | Shou Qihan | 8 May 2026 | |
| Fix all wiki internal links (rename pages to no spaces) | Li Xintong | 3 May 2026 | |
| Complete Technical Decisions page (final version) | Li Xintong | 5 May 2026 | |
| Record and edit demo video (5–7 min) | Li Xintong (lead) | 9 May 2026 | All members contribute |
| Create GitHub release tag `v1.0` | Li Xintong | 11 May 2026 | |
| Final wiki review and export | Li Xintong | 11 May 2026 | |

## Next Meeting
- **Date:** 4 May 2026 (Daily Stand‑up)  
- **Time:** 10:00 AM  

*Minutes approved by: Li Xintong*

---

# Daily Stand-up Meeting – Sprint 4

**Meeting Type:** Daily Stand-up (Weekly)  
**Date:** 4 May 2026  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Updates from Each Member

- **Zhong Yuanxi**  
  - *Last week (27–30 Apr):* Fixed JWT expiry (now 24h). Fixed discount combination logic (only highest applies, no double stacking).  
  - *Today:* Assist with any remaining backend issues; verify that all APIs work with frontend after fixes.  
  - *Blockers:* None.

- **Li Xintong**  
  - *Last week (27–30 Apr):* Fixed wiki internal links (renamed pages to use hyphens). Started writing Technical Decisions page.  
  - *Today:* Complete Technical Decisions page; draft demo video script; coordinate recording schedule.  
  - *Blockers:* Need final confirmation from all members for video recording on 8 May.

- **Yang Chengyi**  
  - *Last week (27–30 Apr):* Fixed map markers to read from DB on page load (no manual refresh needed). Implemented AMap fallback: if API fails, shows text list of locations.  
  - *Today:* Test map fallback behaviour; ensure responsive UI still works after changes.  
  - *Blockers:* None.

- **Shou Qihan**  
  - *Last week (27–30 Apr):* Ran concurrency test with 10 users – all bookings succeeded, no deadlock. Average response time 450ms. Logs saved.  
  - *Today:* Run full regression E2E suite (Playwright) on latest code; begin final test report.  
  - *Blockers:* None.

## Action Items

| Task | Assigned to | Due date |
|------|-------------|----------|
| Complete Technical Decisions page | Li Xintong | 5 May 2026 |
| Record demo video (all members) | Li Xintong (lead) | 8 May 2026 |
| Finish final test report with coverage | Shou Qihan | 8 May 2026 |
| Tag release `v1.0` on GitHub | Li Xintong | 11 May 2026 |

## Next Meeting
- **Date:** 11 May 2026 (Sprint Review / Final Demo)  
- **Time:** 14:00 PM  

*Minutes approved by: Li Xintong*

---

# Sprint 4 Review Meeting (Final Demo)

**Meeting Type:** Sprint Review / Final Demonstration  
**Date:** 11 May 2026  
**Time:** 14:00 – 15:30  
**Attendees:** Zhong Yuanxi, Li Xintong, Yang Chengyi, Shou Qihan (plus simulated PO)  
**Absentees:** None  
**Meeting called by:** Li Xintong  
**Note taker:** Yang Chengyi  

## Agenda
1. Demo of entire system (end‑to‑end customer and manager journeys)  
2. Showcase resolved issues from issue tracker  
3. Present test report and coverage summary  
4. Confirm wiki completion and documentation quality  
5. Final Q&A and submission readiness

## Demo Highlights

The team presented a 7‑minute recorded video (and live demonstration) covering:

**Customer journey:**  
1. Register new account (email/password).  
2. Log in → view dashboard.  
3. Browse scooter list (availability, location) and map view (5 markers).  
4. Select scooter ID, choose hire period (1h/4h/1d/1w).  
5. Apply discount (student/senior checkbox, or automatic frequent user).  
6. Simulated card payment (test card 4111 1111 1111 1111).  
7. Receive email confirmation (console log).  
8. View “My Bookings” – active booking displayed.  
9. Extend booking (add 1h) → additional payment → end time updated.  
10. Cancel booking → scooter returns to available.  
11. Submit fault feedback (description).  

**Manager journey:**  
1. Login as admin/admin123.  
2. Configure scooter prices (change 1h rate from £5 to £6) → save.  
3. View weekly income bar chart (by rental length).  
4. View daily income line chart (last 7 days).  
5. See customer feedback list – mark an issue as high priority, then resolve.  
6. Verify high‑priority issues view shows only unresolved high items.  

**Responsive & accessibility checks:**  
- UI tested on mobile (Chrome DevTools) – no horizontal scroll.  
- Colour contrast verified (Lighthouse score 92 for accessibility).  

## Resolved Issues (from issue tracker)

| Issue # | Description | Resolution |
|---------|-------------|------------|
| #23 | Map markers not updating after DB change | Fixed – markers now load from DB on every page refresh. |
| #27 | JWT expiry too short (1h) | Increased to 24 hours. |
| #31 | Discount stacking (student + senior) | Fixed – only highest discount applies. |
| #35 | AMap API fallback missing | Added text list fallback when map fails to load. |
| #38 | Wiki links broken due to spaces | Renamed all pages to use hyphens; updated navigation. |

All issues closed. No open critical bugs remain.

## Test Report Summary (presented by Shou Qihan)

- **Total automated tests:** 38 (unit + integration) – 100% pass rate.  
- **Manual system tests:** 8 critical journeys – 100% pass.  
- **Concurrency test:** 10 simultaneous users – no errors, avg response <500ms.  
- **Code coverage:** ~90% (core services 100%).  
- **CI pipeline:** GitHub Actions – all tests passed on latest commit.  

Full test report available on [Test Report](Test-Report) wiki page.

## Wiki Documentation Status (presented by Li Xintong)

| Page | Status | Notes |
|------|--------|-------|
| Home | ✅ Complete | Quick start, tech stack, navigation |
| Product Backlog | ✅ Complete | All 25 items with status |
| User Stories | ✅ Complete | 25 user stories with acceptance criteria |
| Design Documents (and subpages) | ✅ Complete | Architecture, backend, frontend, database, API, deployment |
| Test Plan | ✅ Complete | Testing strategy, pyramid, CI, coverage goals |
| Test Report | ✅ Complete | Execution results, coverage, manual tests |
| Team Members & Process | ✅ Complete | Roles, communication, Git workflow |
| Meeting Minutes | ✅ Complete | Sprint 1–4 planning, daily, review notes |
| Technical Decisions | ✅ Complete | 14 technical decisions with rationale |
| Coding Standards | ✅ Complete | Java, Vue, Git conventions |

All wiki pages are linked correctly and have no broken URLs.

## Feedback from Product Owner (Simulated)

- **Final verdict:** “The system fulfills all requirements in the product backlog (ID 1–25). The implementation is robust, well‑tested, and well‑documented. The team followed Scrum practices diligently. Congratulations – ready for submission.”

## Retrospective (Sprint 4)

### What went well
- All bugs fixed before deadline.  
- Test coverage and CI gave confidence.  
- Wiki became a comprehensive project document.  
- Demo video clearly showed all features.

### What could be improved (lessons for future)
- Start technical documentation earlier (e.g., Technical Decisions could be written in Sprint 2).  
- Use a shared test environment to avoid last‑minute integration surprises.  
- Automate more E2E tests to catch UI regressions faster.

## Final Deliverables Checklist

| Item | Status |
|------|--------|
| Source code (GitHub repo) with `v1.0` tag | ✅ |
| All wiki pages complete and linked | ✅ |
| Demo video (recorded, uploaded to Teams or shared drive) | ✅ |
| Test report with coverage | ✅ |
| Meeting minutes for all sprints | ✅ |
| Product backlog fully implemented | ✅ |

## Submission Confirmation

The team confirms that the system is ready for final assessment. All artefacts are available in the GitHub repository and wiki.

*Meeting adjourned. Minutes approved by: Li Xintong*

---

*End of Sprint 4 and final project meeting minutes.*