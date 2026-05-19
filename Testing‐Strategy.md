# 🧪 Testing Strategy

This document defines the **testing approach**, **tools**, **environments**, and **quality goals** for the E‑Scooter Hire System.  
See more details[test(1).docx](https://github.com/user-attachments/files/28005123/test.1.docx)

---

## 1. Testing Levels (Test Pyramid)

We follow the **test pyramid** principle: many unit tests, fewer integration tests, and a small number of end‑to‑end tests.

| Level              | Scope                                      | Target Ratio |
|--------------------|--------------------------------------------|--------------|
| **Unit Tests**     | Individual methods / functions (isolated)  | 70%          |
| **Integration Tests** | API endpoints + database (real interactions) | 20%      |
| **End‑to‑End (E2E)** | Full user journeys (UI + backend + DB)    | 10%          |

---

## 2. Testing Tools

| Test Level | Backend (Spring Boot)         | Frontend (Vue 3)            |
|------------|-------------------------------|-----------------------------|
| Unit       | JUnit 5, Mockito              | Vitest + Vue Test Utils     |
| Integration| @SpringBootTest, TestRestTemplate, MockMvc, Testcontainers (optional) | N/A (integration via API) |
| E2E        | Playwright (or Cypress) – against running full stack | same |
| Coverage   | JaCoCo (or Maven Surefire)    | Vitest coverage (c8)        |
| CI         | GitHub Actions                | GitHub Actions              |

---

## 3. Test Environments

We maintain three environments to ensure isolation and reproducibility:

| Environment  | Purpose                          | Database          | Deployment                     |
|--------------|----------------------------------|-------------------|--------------------------------|
| **Local**    | Developer testing                | In‑memory H2 / local MySQL | `npm run dev` + `mvn spring-boot:run` |
| **CI**       | Automated test runs (GitHub Actions) | In‑memory H2 / test MySQL container | GitHub Actions runner |
| **Staging**  | Manual acceptance / regression   | Separate MySQL instance | Local full stack (same as production profile) |

- **No production environment** – system runs locally for marking.
- All tests are **stateless** and can be run in any order.

---

## 4. Test Data Management

- **Unit tests**: Use mock objects (Mockito / Vitest mocks). No real database.
- **Integration tests**: Use a **separate test database** (in‑memory H2 or dedicated MySQL schema) that is reset before each test class.
- **E2E tests**: Use a **test database with known seed data** (e.g., 2 users, 3 scooters, 1 active booking). The database is cleared and re‑seeded before each E2E run.
- **Seeding script**: `src/test/resources/test-data.sql` (backend) and `cypress/fixtures` (frontend).

**Example seed data (minimal):**

| Table         | Rows                                      |
|---------------|-------------------------------------------|
| User          | customer1@test.com (password: pass), manager@test.com |
| Scooter       | S001 (available, lat/lng), S002 (unavailable) |
| Booking       | 1 active booking for customer1 on S002    |
| Pricing_Config | 1h=£5, 4h=£15, 1d=£25, 1w=£80           |

---

## 5. Test Automation Strategy

### 5.1 Unit Tests

- **Run on every commit** (locally before push, and in CI).
- Must be **fast** (< 1 second per test).
- No external dependencies (database, network, file system).
- Use **AAA pattern**: Arrange, Act, Assert.

**Example (backend)**:  
`BookingServiceTest` – test `calculateTotalCost()` with different hire periods and discounts.

**Example (frontend)**:  
`BookingForm.spec.js` – test form validation messages without rendering real API.

### 5.2 Integration Tests

- **Run on every push to `develop` and `main`** via CI.
- Use **`@DataJpaTest`** for repository layer, **`@WebMvcTest`** for controllers, or **`@SpringBootTest`** for full context.
- Test API endpoints with `MockMvc` or `TestRestTemplate`.
- Database state is rolled back after each test (`@Transactional`).

**Examples**:
- `POST /auth/login` – correct credentials → 200 + token; wrong → 401.
- `POST /api/bookings` – booking an available scooter → 201; already booked → 409.

### 5.3 End‑to‑End Tests

- **Run nightly** or before each sprint review.
- Use **Playwright** (cross‑browser, supports mobile emulation).
- Tests simulate real user behaviour: register → login → book → pay → cancel → check map.
- E2E tests use a **dedicated test database** with predictable data.

**Critical user journeys (priority P1):**
1. Customer registration and login.
2. View scooters and book an available scooter.
3. Simulated payment and email confirmation.
4. Cancel booking and verify scooter status returns to available.
5. Manager login → configure price → verify new price in customer view.
6. Manager view weekly income chart.

---

## 6. Continuous Integration (CI)

We use **GitHub Actions** for automated testing on every push and pull request.

**Workflow file**: `.github/workflows/test.yml`

**Steps**:
1. Checkout code.
2. Set up JDK 17 and Node.js 18.
3. Cache Maven and npm dependencies.
4. Start MySQL test container (or use H2).
5. Run backend unit + integration tests (`mvn test`).
6. Run frontend unit tests (`npm run test:unit`).
7. (Optional) Run E2E tests against a local staging server.
8. Upload test reports as artifacts.

**Branch triggers**:
- `push` to `develop`, `main`
- `pull_request` to `main`

**Failure policy**: If any test fails, the workflow is marked as failed and the PR cannot be merged.

---

## 7. Code Coverage Goals

| Module           | Minimum coverage | Target coverage |
|------------------|------------------|------------------|
| Backend core (service + controller) | 80% | 85% |
| Backend mapper (DAO) | 70% | 80% |
| Frontend components (critical) | 70% | 75% |
| Frontend stores (Pinia) | 80% | 90% |

**Exclusions**:
- Configuration classes (`@Configuration`, `WebConfig`).
- DTOs / VOs (getters/setters only).
- Exception classes (no logic).
- `main()` methods.

Coverage reports generated by:
- Backend: `mvn jacoco:report` (HTML in `target/site/jacoco/`)
- Frontend: `npm run test:coverage` (HTML in `coverage/`)

---

## 8. Non‑Functional Testing

| Type               | Approach                                      | When                      |
|--------------------|-----------------------------------------------|---------------------------|
| **Performance**    | Simulate 10 concurrent users (K6 or JMeter)   | Before final sprint       |
| **Responsiveness** | Manual test on Chrome DevTools (mobile/tablet) | Each sprint               |
| **Accessibility**  | Lighthouse CI (colour contrast, ARIA)         | Automated in CI (optional)|
| **Security**       | Basic: JWT + BCrypt, input validation         | Code review + OWASP scan (optional) |

---

## 9. Regression Testing

- Run **full test suite** (unit + integration + E2E) before each sprint demo.
- Any bug fix must include a **new test** that would have caught the bug.
- Maintain a **regression test suite** (subset of E2E covering all P1 user stories).

---

## 10. Test Deliverables

The following artefacts are produced and stored in the GitHub Wiki:

| Artefact                          | Location                                      |
|-----------------------------------|-----------------------------------------------|
| **Testing Strategy** (this document) | `Testing-Strategy` page                     |
| **Test Cases** (by user story)     | `Test-Report` page (or separate table)       |
| **Test Execution Records**         | `Test-Report` page (with dates, pass/fail)   |
| **Coverage Reports** (HTML)        | Archived in GitHub Actions artifacts         |
| **CI Logs**                        | GitHub Actions run history                   |

*Last updated: 2026-05-19*

