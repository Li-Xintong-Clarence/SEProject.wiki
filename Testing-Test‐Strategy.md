# Testing Strategy

## Levels of Testing

- **Unit Tests**: Test individual functions/classes (pytest for Python, Jest for React).
- **Integration Tests**: Test API endpoints with a test database.
- **Acceptance Tests**: End‑to‑end scenarios covering user stories (using Selenium or Cypress).

## Tools

- Backend: pytest, coverage.py
- Frontend: Jest, React Testing Library
- CI: GitHub Actions (automated test runs on push)

## Test Data

- Use a separate test database (SQLite in‑memory) for unit/integration tests.
- Seed data: sample users, scooters, bookings.

## Continuous Integration

- GitHub Actions workflow: runs all tests on every push to `main` and pull requests.
- Test reports are uploaded as artifacts.

## Test Coverage Goal

- Aim for at least 80% code coverage.
- Critical paths (authentication, payment) must have 100% coverage.

See [Test Cases](Testing/Test-Cases) for detailed scenarios.