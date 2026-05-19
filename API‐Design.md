# 📡 API Design

All endpoints return JSON. Authentication uses JWT token in `Authorization: Bearer <token>` header.

## 1. Authentication Interfaces

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | `/auth/register` | User registration | No |
| POST | `/auth/login` | Customer login | No |
| POST | `/auth/admin/login` | Manager login | No |

## 2. User Interfaces

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/users` | Get all users | Yes |
| GET | `/api/users/{id}` | Get specific user | Yes |
| POST | `/api/users` | Create user | Yes |
| PUT | `/api/users/{id}` | Update user info | Yes |
| DELETE | `/api/users/{id}` | Delete user | Yes |

## 3. Scooter Interfaces

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/scooters` | Get scooter list | Yes |
| GET | `/api/scooters/{id}` | Get scooter details | Yes |
| POST | `/api/scooters` | Add a scooter | Yes |
| PUT | `/api/scooters/{id}` | Update scooter info | Yes |
| PUT | `/api/scooters/{id}/status` | Update scooter status | Yes |
| DELETE | `/api/scooters/{id}` | Delete scooter | Yes |

## 4. Booking Interfaces

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | `/api/bookings` | Create a booking | Yes |
| GET | `/api/bookings` | Get user's bookings | Yes |
| GET | `/api/bookings/{id}` | Get booking details | Yes |
| PUT | `/api/bookings/{id}/extend` | Extend a booking | Yes |
| DELETE | `/api/bookings/{id}/cancel` | Cancel a booking | Yes |

## 5. Management Interfaces (Admin)

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | `/api/admin/bookings` | Create booking for unregistered user (guest) | Yes (manager) |
| GET | `/api/admin/feedback` | Get all feedback/issues | Yes (manager) |
| GET | `/api/admin/issues` | Get high‑priority issues only | Yes (manager) |
| PUT | `/api/admin/feedback/{id}` | Update feedback priority/resolution | Yes (manager) |
| GET | `/api/admin/reports/income/weekly` | Get weekly income by rental length | Yes (manager) |
| GET | `/api/admin/reports/income/daily` | Get daily income for last 7 days | Yes (manager) |
| GET | `/api/admin/pricing` | Get current pricing config | Yes (manager) |
| PUT | `/api/admin/pricing` | Update pricing | Yes (manager) |

*Last updated: 2026-05-19*