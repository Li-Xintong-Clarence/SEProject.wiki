# ⚙️ Technical Decisions

This document records the key technical choices made during the development of the E‑Scooter Hire System, including rationale and trade‑offs.

---

## 1. Backend Framework: Spring Boot over Node.js / Flask

**Decision:** Use **Spring Boot 3.2.0** as the backend framework.

**Alternatives considered:** Node.js + Express, Python Flask.

**Rationale:**
- **Team expertise:** All members have completed Java courses and are familiar with Spring ecosystem.
- **Built‑in features:** Spring Boot provides out‑of‑the‑box dependency injection, transaction management, security (Spring Security integration), and REST support.
- **Stability and performance:** Well‑suited for concurrent request handling (ID 23 – multiple clients simultaneously).
- **Type safety:** Java’s static typing reduces runtime errors compared to Node.js/Python.

**Trade‑off:** Slightly heavier startup time, but acceptable for this scale.

---

## 2. ORM: MyBatis over JPA / Hibernate

**Decision:** Use **MyBatis 3.0.3** as the persistence layer.

**Alternatives considered:** Hibernate (JPA), Spring Data JDBC.

**Rationale:**
- **Complex queries needed:** Income statistics (ID 19, 20) require grouping, joins, and date ranges – MyBatis gives full SQL control.
- **Team familiarity:** Previous experience with MyBatis in coursework.
- **Performance:** Direct SQL mapping avoids Hibernate’s N+1 issues for reporting.

**Trade‑off:** More boilerplate XML/mapper code than JPA, but predictable and easy to tune.

---

## 3. Database: MySQL 8.x over SQLite

**Decision:** Use **MySQL 8.x** for production data storage.

**Alternatives considered:** SQLite (embedded).

**Rationale:**
- **Concurrent access support:** ID 23 requires multiple simultaneous clients; MySQL handles concurrent writes better than SQLite.
- **Realistic deployment:** Although marking runs locally, MySQL is standard for real‑world systems.
- **Data integrity:** ACID compliance and stronger transaction isolation.

**Trade‑off:** Requires local MySQL installation (but brief allows embedded DB alternatives; we provide setup scripts).

---

## 4. Frontend Framework: Vue 3 + Composition API over React

**Decision:** Use **Vue 3** with **Composition API** and **Vite**.

**Alternatives considered:** React, Angular.

**Rationale:**
- **Learning curve:** Team member familiar with Vue 3; can be productive quickly.
- **Composition API:** More organised code for complex features (booking flow, maps, charts).
- **Performance:** Vite provides fast hot‑reload during development.
- **Integration:** Works seamlessly with Axios, Element Plus, ECharts, and AMap.

**Trade‑off:** Smaller ecosystem than React, but sufficient for requirements.

---

## 5. State Management: Pinia over Vuex

**Decision:** Use **Pinia** for global state.

**Rationale:**
- **Official recommendation:** Pinia is now the default for Vue 3.
- **TypeScript support:** Better type inference.
- **Simplicity:** Less boilerplate than Vuex.

---

## 6. Authentication: JWT (stateless) over Session

**Decision:** Use **JWT** (JSON Web Token) for user authentication.

**Alternatives considered:** Traditional server‑side sessions (with `HttpSession`).

**Rationale:**
- **Scalability:** No session storage needed on server – easy to scale horizontally (though not required for marking).
- **Frontend simplicity:** Token stored in `localStorage` and attached to every request via Axios interceptor.
- **Separation of concerns:** Backend remains stateless.

**Trade‑off:** Tokens cannot be invalidated easily before expiry (we set short expiry – 24 hours).

---

## 7. Payment and Email: Simulation over Real Integration

**Decision:** Implement **simulated payment** and **simulated email** (console/log).

**Rationale (as per project brief):**
- The brief explicitly states: *“Your solution will not be a real system”* and *“Payment handling for booking (simulated)”* (ID 6).
- Real payment integration (Stripe, PayPal) requires business accounts and adds complexity without academic value.
- Real email (SMTP) would require external credentials; console logging meets acceptance criteria.

**Trade‑off:** Not production‑ready, but sufficient for marking and demo.

---

## 8. Map Service: AMap (高德地图) over Leaflet / Google Maps

**Decision:** Use **AMap (高德地图) JavaScript API**.

**Alternatives considered:** Leaflet (with OpenStreetMap), Google Maps.

**Rationale:**
- **Local relevance:** System targets a city centre in China (Leeds is placeholder; AMap works well for Chinese demos).
- **Free tier:** No API key restrictions for basic usage.
- **Ease of integration:** AMap provides rich documentation and marker support.

**Trade‑off:** Requires internet connection to load; we provide a fallback list display (ID 17).

---

## 9. Charting Library: ECharts over Chart.js

**Decision:** Use **ECharts 6.x** for income graphs (ID 21).

**Alternatives considered:** Chart.js, D3.js.

**Rationale:**
- **Rich features:** ECharts supports bar/line charts with tooltips and legends out of the box.
- **Responsiveness:** Automatically adapts to container size.
- **Team familiarity:** One member had used ECharts before.

**Trade‑off:** Larger bundle size than Chart.js, but acceptable.

---

## 10. Architecture: Monolithic (Four‑Tier) over Microservices

**Decision:** Build a **single Spring Boot application** (monolith) with clear controller‑service‑mapper‑entity layers.

**Alternatives considered:** Microservices (e.g., separate auth, booking, payment services).

**Rationale:**
- **Complexity:** Microservices would add network calls, service discovery, and distributed transactions – overkill for this scope.
- **Cohesion:** All features are tightly coupled (booking needs payment, scooter status, user data).
- **Deployment simplicity:** One JAR file to run.

**Trade‑off:** Not as scalable for very large teams, but meets course requirements (brief allows monolithic or microservices).

---

## 11. Deployment: Local Execution over Cloud

**Decision:** Run the system **locally** (no permanent cloud deployment).

**Rationale (as per project brief):**
- The brief states: *“We do NOT expect you to deploy the server‑side components … to real servers in the cloud. … For marking purposes, we will require any solution to be runnable locally.”*
- Avoids ongoing costs and security risks.

**What we provide:**
- Single commands to start backend (`./mvnw spring-boot:run`) and frontend (`npm run dev`).
- SQL init script for MySQL.

**Extra credit:** Not pursued (Docker container optional) but documented in `Deployment-Design`.

---

## 12. Security Choices (Non‑functional ID 3)

| Aspect | Decision | Reason |
|--------|----------|--------|
| Password storage | BCrypt hashing (with salt) | Prevents plain‑text leaks |
| JWT secret | Environment variable (not hardcoded) | Avoids token forgery |
| Input validation | Controller‑level `@Valid` + manual checks | Blocks malformed requests |
| CORS | Configured to allow only frontend origin (`http://localhost:5173`) | Prevents unauthorised cross‑origin calls |
| Card details | Only last 4 digits stored | PCI compliance simulation (no full PAN) |

---

## 13. API Design Decisions

- **RESTful conventions:** Use nouns for resources (`/api/scooters`, `/api/bookings`), HTTP methods for actions.
- **Versioning:** No explicit versioning (simplified for marking).
- **Error responses:** Standard HTTP status codes (200, 400, 401, 403, 404, 409) with JSON error body.
- **Authentication:** JWT passed in `Authorization: Bearer <token>` header.
- **Role‑based access:** Manager endpoints under `/api/admin/**` require manager role.

---

## 14. Why Not Use Real‑Time GPS / Push Notifications?

**Decision:** Out of scope.

**Rationale:** The product backlog and project brief do not require real‑time GPS tracking or push notifications. Focus on core rental and management features.

---

## Summary

All technical decisions aim to balance **course requirements**, **team skills**, **development speed**, and **demonstration reliability**. The chosen stack (Spring Boot + MySQL + MyBatis + Vue 3) successfully delivered all 25 backlog items with 100% test pass rate.

*Last updated: 2026-05-19*