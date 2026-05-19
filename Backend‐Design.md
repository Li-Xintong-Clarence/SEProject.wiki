# 🔧 Backend Detailed Design

## 1. Request Flow

A typical backend request follows this layered flow:

1. **Controller** receives HTTP request and validates parameters.
2. Controller calls **Service** layer to execute business logic.
3. Service calls **Mapper** layer if persistence is needed.
4. Mapper executes SQL against **MySQL** database.
5. Result propagates back to client as JSON response.
<img width="524" height="656" alt="image" src="https://github.com/user-attachments/assets/b6598ebe-71b5-4c61-9757-1fe19c0aa466" />

## 2. Authentication Module

**Function**: User registration, login, JWT token management.

**Components**: `AuthController`, `AuthService`, `JwtUtil`.

**Process**:
- **Registration**: Receive user data → password BCrypt encryption → save to database → return success.
- **Login**: Verify credentials → generate JWT token → return token to client.

## 3. Booking Module

**Function**: Create, cancel, and extend scooter bookings.

**Components**: `BookingController`, `BookingService`, `BookingMapper`.

**Processes**:
- **Create Booking**: Select scooter → choose rental duration → simulate payment → create booking record → send confirmation email → return booking info.
- **Cancel Booking**: Validate status → update booking to "cancelled" → release scooter (status back to available) → return result.
- **Extend Booking**: Select extension option → calculate additional cost → simulate additional payment → update end time → return updated booking.

## 4. Payment Module

**Function**: Simulated payment processing.

**Components**: `PaymentController`, `PaymentService`, `DiscountService`.

**Features**:
- No real financial transaction – simulation only.
- Supports discount strategies (student, senior, frequent user).
- Payment results communicated via email simulation or console log.

## 5. Map Module

**Function**: Provide scooter location and availability data to frontend.

**Implementation**:
- Backend exposes REST endpoints (`/api/scooters`) with latitude, longitude, and status.
- Frontend uses AMap JavaScript API to render markers based on backend data.

## 6. Security Implementation

- **JWT Interceptor**: Validates token on each protected endpoint.
- **Password Storage**: BCrypt hash (e.g., `BCryptPasswordEncoder` in Spring Security).
- **CORS**: Configured to allow frontend origin (e.g., `http://localhost:5173`).
- **Input Validation**: `@Valid` annotations and custom validation.

*Last updated: 2026-05-19*