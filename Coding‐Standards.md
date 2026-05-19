# 📐 Coding Standards

This document defines the coding conventions and practices for the E‑Scooter Hire System.

## General Principles

- Write self‑documenting, readable code.
- Keep functions/methods small and single‑purpose.
- Comment only when logic is non‑obvious or contains business rules.
- Use meaningful variable and method names (e.g., `calculateTotalCost` not `calc`).

---

## Backend (Java / Spring Boot)

We follow **Google Java Style Guide** with minor adaptations.

### Naming Conventions

| Element          | Convention                     | Example                     |
|------------------|--------------------------------|-----------------------------|
| Packages         | lower‑case, no underscores     | `com.team16.escooter`       |
| Classes          | UpperCamelCase                 | `BookingController`         |
| Interfaces       | UpperCamelCase (no prefix)     | `AuthService`               |
| Methods          | lowerCamelCase                 | `createBooking()`           |
| Constants        | UPPER_SNAKE_CASE               | `MAX_BOOKING_HOURS`         |
| Variables        | lowerCamelCase                 | `totalCost`                 |

### Code Structure

- **Controller**: only handles HTTP requests, validation, and calls service.
- **Service**: contains business logic; use `@Transactional` where needed.
- **Mapper**: MyBatis interfaces; keep SQL in XML files.
- **DTO / VO**: use for request/response data; never expose entities directly.

### Formatting & Linting

- Use **IntelliJ IDEA** default formatter with Google Java Style.
- Line length: **100 characters**.
- Indentation: **2 spaces** (or 4 – pick one, be consistent).
- Use **Checkstyle** or **Spotless** plugin to enforce rules.
- Run `mvn spotless:apply` before committing.

### Java Best Practices

- Use **Lombok** (`@Data`, `@Builder`, `@Slf4j`) to reduce boilerplate.
- Prefer `java.time` (LocalDateTime) over `Date`/`Calendar`.
- Use `Optional` for nullable return types.
- Throw custom business exceptions (e.g., `BookingException`).
- Always log errors with meaningful context (`log.error("Failed to book scooter {} for user {}", scooterId, userId, e)`).

### Testing (Backend)

- Unit tests: **JUnit 5** + **Mockito**.
- Integration tests: **@SpringBootTest** + **TestRestTemplate** or **MockMvc**.
- Test class naming: `{ClassName}Test` (e.g., `BookingServiceTest`).

---

## Frontend (Vue 3 + JavaScript/TypeScript)

We follow the **Vue Style Guide** (essential + strongly recommended rules).

### Naming Conventions

| Element               | Convention                     | Example                     |
|-----------------------|--------------------------------|-----------------------------|
| Components            | PascalCase                     | `BookingCard.vue`           |
| Composables           | camelCase, prefixed with `use` | `useBooking.js`             |
| Variables / functions | camelCase                      | `totalPrice`, `fetchScooters` |
| Constants             | UPPER_SNAKE_CASE               | `API_BASE_URL`              |

### Vue 3 Specifics

- Use **Composition API** with `<script setup>` syntax.
- Keep components small; extract reusable logic into **composables**.
- Use **Pinia** for global state; do not use `emit` for deep propagation.

### Formatting & Linting

- Use **ESLint** with `plugin:vue/vue3-recommended` and `@vue/eslint-config-airbnb` (or prettier).
- Use **Prettier** for automatic formatting.
- Indentation: **2 spaces**.
- Run `npm run lint` before committing.

### Best Practices

- Use **TypeScript** if possible (strongly recommended).
- Prefer `ref` over `reactive` for most state.
- Use `defineProps` and `defineEmits` with runtime validation.
- Always handle async errors with `try/catch`.
- Do not mutate props directly.

### API Calls

- All HTTP requests go through **Axios** instance with interceptors.
- Store API endpoints in separate modules (e.g., `api/booking.js`).

### Testing (Frontend)

- Unit tests: **Vitest** + **Vue Test Utils**.
- E2E tests: **Playwright** (or Cypress).
- Test file naming: `{ComponentName}.spec.js`.

---

## Git & Commit Conventions

### Commit Message Format

We follow **Conventional Commits** (simplified):
<type>(<scope>): <subject>

[optional body]

[optional footer]

**Types**:
- `feat`: new feature
- `fix`: bug fix
- `docs`: documentation only
- `style`: code style (formatting, missing semicolons, etc.)
- `refactor`: code change that neither fixes a bug nor adds a feature
- `test`: adding/updating tests
- `chore`: build process, tooling

**Examples**:
feat(booking): add booking extension endpoint
fix(auth): correct JWT expiration handling
docs(wiki): update meeting minutes for sprint 2

### Branch Naming

| Branch type   | Pattern                         | Example                        |
|---------------|---------------------------------|--------------------------------|
| Feature       | `feature/<issue-id>-short-desc` | `feature/5-book-scooter`       |
| Bug fix       | `bugfix/<issue-id>-desc`        | `bugfix/12-cancel-booking`     |
| Hotfix (urgent) | `hotfix/<short-desc>`          | `hotfix/login-timeout`         |
| Documentation | `docs/<page-name>`              | `docs/update-test-plan`        |

### Pull Request Process

1. Create branch from `develop` (or `main` for hotfixes).
2. Implement changes, write tests, update documentation.
3. Run all tests locally (`mvn test` + `npm run test`).
4. Open PR with clear description, linking the issue (e.g., `Closes #12`).
5. At least **one other team member** must approve.
6. CI (GitHub Actions) must pass.
7. Squash and merge into `develop` (or `main`).

---

## Additional Tools

- **Git hooks**: Use `husky` (frontend) or pre-commit hooks (backend) to run linters before commit.
- **CI check**: GitHub Actions runs ESLint + Spotless + tests on every PR.

*Last updated: 2026-05-19*