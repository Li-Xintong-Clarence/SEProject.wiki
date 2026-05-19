# 👥 Team Members & Process

## Team Overview

| Name | GitHub Username | Role | Responsibilities | Contact |
|------|----------------|------|------------------|---------|
| LI Xintong | [@li-xintong](https://github.com/li-xintong) | Scrum Master | Facilitate Scrum events, manage product backlog, maintain Wiki & issue tracker, coordinate team communication, remove impediments | xintong.li@student.leeds.ac.uk |
| ZHONG Yuanxi | [@zhongyuanxi](https://github.com/zhongyuanxi) | Backend Developer | Design and implement backend (Node.js/Express), SQLite database schema and queries, API endpoints for rentals/payments/statistics, authentication logic | yuanxi.zhong@student.leeds.ac.uk |
| YANG Chengyi | [@yangchengyi](https://github.com/yangchengyi) | Frontend Developer | Build customer and manager UI (EJS/HTML/CSS), integrate map (AMap/Leaflet), implement payment simulation, ensure responsive design and accessibility | chengyi.yang@student.leeds.ac.uk |
| SHOU Qihan | [@shouqihan](https://github.com/shouqihan) | Test Engineer | Write automated tests (Jest, Supertest, Playwright), set up CI/CD pipeline (GitHub Actions), produce test reports, perform code quality and concurrency testing | qihan.shou@student.leeds.ac.uk |

> **Note**: GitHub usernames are placeholders – replace with actual usernames if different.

## Role Descriptions

### Scrum Master (LI Xintong)
- Facilitates sprint planning, daily stand‑ups, sprint reviews, and retrospectives.
- Ensures the team follows Scrum practices and keeps meetings on track.
- Manages the GitHub Wiki and ensures all documentation is complete and up‑to‑date.
- Tracks meeting attendance and task deadlines; investigates missed deadlines.
- This role involves slightly less development work than other team members (as per project brief).

### Backend Developer (ZHONG Yuanxi)
- Develops server‑side logic using Node.js and Express.
- Designs and maintains SQLite database schema and writes queries.
- Implements RESTful API endpoints for booking, payment simulation, income statistics, and configuration.
- Handles authentication and session management.
- Collaborates with frontend on API contracts.

### Frontend Developer (YANG Chengyi)
- Builds responsive web interfaces for customers and managers using EJS, Tailwind CSS, and vanilla JavaScript.
- Integrates third‑party libraries: Chart.js for income graphs, Leaflet/AMap for scooter locations.
- Implements payment simulation form and client‑side validation.
- Ensures UI meets accessibility standards (WCAG 2.1 AA).

### Test Engineer (SHOU Qihan)
- Defines testing strategy (unit, integration, end‑to‑end).
- Writes and maintains automated tests using Jest, Supertest (API), and Playwright (UI).
- Sets up GitHub Actions for continuous integration – runs tests on every push.
- Measures test coverage and produces test reports for each sprint.
- Performs concurrency and performance testing.

## Communication Channels

| Channel | Purpose | Link / Access |
|---------|---------|----------------|
| Microsoft Teams | Daily messaging, video calls for planning/reviews, quick questions | [Team‑16 E‑Scooter Channel](https://teams.microsoft.com/l/channel/...) |
| GitHub Issues | Task tracking, bug reports, feature requests | [Issues](https://github.com/your-repo/issues) |
| GitHub Wiki | Permanent documentation (meeting minutes, design, test plans) | [Wiki Home](Home) |
| Email | Official communication with Product Owner and module staff | Individual email addresses above |

## Meeting Schedule (Sprint 1–3)

| Meeting Type | Day | Time | Duration | Location | Artifact |
|--------------|-----|------|----------|----------|----------|
| Sprint Planning | Monday (start of sprint) | 14:00 – 15:00 | 1 hour | Teams / In‑person | Sprint backlog |
| Daily Stand‑up | Tuesday–Friday | 11:00 – 11:15 | 15 min | Teams (async allowed) | Status update |
| Sprint Review | Friday (end of sprint) | 15:00 – 16:00 | 1 hour | Teams (demo to PO) | Demo + feedback |
| Retrospective | Immediately after review | 16:00 – 16:30 | 30 min | Teams | Retro notes |

All meeting minutes are available in [Meeting Minutes](Meeting-Minutes).

## Team Availability

| Name | Time zone | Core working hours (UK time) | Off‑days |
|------|-----------|------------------------------|----------|
| LI Xintong | BST (UTC+1) | Mon–Fri 09:00 – 18:00 | Saturday, Sunday |
| ZHONG Yuanxi | BST (UTC+1) | Mon–Fri 10:00 – 19:00 | Weekends |
| YANG Chengyi | BST (UTC+1) | Mon–Fri 10:00 – 19:00 | Weekends |
| SHOU Qihan | BST (UTC+1) | Mon–Fri 09:00 – 17:00 | Weekends |

## Git Workflow & Conventions

We follow the **feature branch workflow**:

- `main` – production‑ready code (only updated via pull requests).
- `develop` – integration branch; CI runs on every push.
- `feature/<issue-id>-short-description` – individual branches (e.g., `feature/1-user-login`).

**Rules**:
- Each commit must reference an issue number (e.g., `#12`).
- Pull requests require at least one approval and all CI checks to pass before merging.
- The Scrum Master or lead developer handles merging and conflict resolution.

## Tools

- **Version control**: Git + GitHub
- **Project tracking**: GitHub Issues + Projects (Kanban)
- **CI/CD**: GitHub Actions (runs tests on push to `develop` and `main`)
- **Documentation**: GitHub Wiki
- **Local development**: Node.js, SQLite, npm scripts

*Last updated: 2026-05-19*