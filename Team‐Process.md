# 👥 Team Members & Process

## Team Overview

| Name | GitHub Username | Role | Responsibilities | Contact |
|------|----------------|------|------------------|---------|
| LI Xintong | [@Li-Xintong-Clarence](https://github.com/Li-Xintong-Clarence) | Scrum Master | Facilitate Scrum events, manage backlog, maintain Wiki & issue tracker, coordinate communication, remove impediments | 417972152@qq.com |
| ZHONG Yuanxi | [@zhongyuanxi](https://github.com/zhongyuanxi) | Backend Developer | Design backend (Spring Boot), MySQL database, MyBatis ORM, REST APIs for bookings/payments/statistics, authentication | 18990007788@189.cn |
| YANG Chengyi | [@CoTToin](https://github.com/CoTToin) | Frontend Developer | Build Vue 3 frontend (Composition API), Element Plus UI, integrate AMap & ECharts, payment simulation, responsive design | 3388958887@qq.com |
| SHOU Qihan | [@sakabanjiayu6](https://github.com/sakabanjiayu6) | Test Engineer | Write tests (JUnit, MockMvc, Playwright), CI/CD pipeline, test reports, code quality & concurrency testing | (provided upon request) |

## Role Descriptions

### Scrum Master (LI Xintong)
- Facilitates sprint planning, daily stand‑ups, sprint reviews, and retrospectives.
- Ensures Scrum practices are followed and meetings stay on track.
- Manages GitHub Wiki and ensures complete, up‑to‑date documentation.
- Tracks attendance and deadlines; investigates missed deadlines.
- This role involves slightly less development work than other team members (as per project brief).

### Backend Developer (ZHONG Yuanxi)
- Develops server‑side logic using **Spring Boot 3.2.0** and **Java 17**.
- Designs and maintains **MySQL 8.x** database schema; uses **MyBatis 3.0.3** as ORM.
- Implements RESTful API endpoints for booking, payment simulation, income statistics, scooter configuration.
- Handles authentication (session or JWT) and security (password hashing).
- Collaborates with frontend on API contracts; builds with **Maven**.

### Frontend Developer (YANG Chengyi)
- Builds responsive web interfaces using **Vue 3 (Composition API)**, **Vite**, and **Element Plus**.
- Manages state with **Pinia** and routing with **Vue Router**.
- Integrates third‑party libraries: **ECharts** for income graphs, **高德地图 (AMap)** for scooter locations.
- Implements payment simulation form and client‑side validation (Axios for HTTP).
- Ensures UI meets WCAG 2.1 AA accessibility standards.

### Test Engineer (SHOU Qihan)
- Defines testing strategy (unit, integration, end‑to‑end).
- Writes and maintains automated tests: **JUnit 5** & **MockMvc** for backend, **Playwright** for UI.
- Sets up **GitHub Actions** for continuous integration – runs tests on every push.
- Measures test coverage and produces test reports for each sprint.
- Performs concurrency and performance testing.

## Technology Stack

| Layer       | Technology                                                          |
|-------------|---------------------------------------------------------------------|
| Backend     | Spring Boot 3.2.0, Java 17, MySQL 8.x, MyBatis 3.0.3, Maven         |
| Frontend    | Vue 3 (Composition API), Vite, Element Plus, Pinia, Vue Router, Axios |
| Charts      | ECharts 6.x                                                         |
| Map         | 高德地图 (AMap)                                                     |
| Testing     | JUnit 5, MockMvc, Playwright                                        |
| CI/CD       | GitHub Actions                                                      |
| Version control | Git + GitHub                                                     |
| Project tracking | GitHub Issues + Projects (Kanban)                              |
| Documentation | GitHub Wiki                                                      |

## Communication Channels

| Channel | Purpose | Link / Access |
|---------|---------|----------------|
| Wechat Group | Daily messaging, video calls, quick questions | |
| GitHub Issues | Task tracking, bug reports, feature requests | [Issues](https://github.com/Li-Xintong-Clarence/SEProject.git) |
| GitHub Wiki | Permanent documentation (meeting minutes, design, test plans) | [Wiki Home](Home) |
| Email | Official communication with Product Owner and module staff | Individual emails above |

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

*See [Coding Standards](Coding-Standards) for more information

## Tools Summary

- **Version control**: Git + GitHub
- **Project tracking**: GitHub Issues + Projects (Kanban)
- **CI/CD**: GitHub Actions (runs tests on push to `develop` and `main`)
- **Documentation**: GitHub Wiki
- **Local development**: IntelliJ IDEA (backend), VS Code (frontend), MySQL Workbench, Maven, Vite

*Last updated: 2026-05-19*