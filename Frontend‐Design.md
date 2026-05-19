# 🎨 Frontend Detailed Design

## 1. Technical Architecture

- **Core Framework**: Vue 3 with Composition API + Vite (build tool)
- **State Management**: Pinia
- **Routing**: Vue Router
- **HTTP Client**: Axios (interceptors for JWT)
- **UI Library**: Element Plus
- **Charts**: ECharts
- **Map**: AMap (高德地图) JavaScript API

## 2. Frontend Project Structure
(below is the login page of this app)
<img width="832" height="684" alt="image" src="https://github.com/user-attachments/assets/53557232-77b3-4c5c-93f9-70f428582607" />
| Directory | Responsibility |
|-----------|----------------|
| `views/` | Page-level components (Login, Register, Booking, AdminDashboard) |
| `components/` | Reusable UI components (forms, tables, navbar) |
| `router/` | Route configuration and access control |
| `api/` | Encapsulated HTTP requests to backend |
| `assets/` | Static resources (images, icons, styles) |
| `utils/` | Helper functions (token handling, formatting) |
| `App.vue` | Root component |
| `main.js` | Application entry point |

## 3. Page Designs

### 3.1 Customer Pages

| Page | Function | Main Components |
|------|----------|-----------------|
| Login | User login | Email input, password input, login button |
| Register | User registration | Email, password, confirm password |
| Profile | Profile centre | Personal info display/edit |
| Booking | Booking management | Scooter selection, duration picker, payment form |
| ScooterList | Scooter list | Table with availability & location |
| MapView | Map view | AMap instance, location markers |


### 3.2 Admin Pages

| Page | Function | Main Functions |
|------|----------|----------------|
| AdminLogin | Admin authentication | Separate login for managers |
| AdminDashboard | Dashboard | Revenue charts, scooter management, user management, issue queue |

## 4. Route Design

| Path | Component | Guard |
|------|-----------|-------|
| `/` | Home / MapView | Public |
| `/login` | Login | Public |
| `/register` | Register | Public |
| `/user/profile` | Profile | Requires auth |
| `/user/bookings` | BookingHistory | Requires auth |
| `/user/scooters` | ScooterList | Requires auth |
| `/admin/login` | AdminLogin | Public |
| `/admin/dashboard` | AdminDashboard | Requires admin role |

## 5. Key Frontend Features

- **Axios interceptor**: Automatically attach JWT token to all requests.
- **Unified error handling**: Show Element Plus notifications for API errors.
- **Responsive layout**: Uses Element Plus responsive grid and custom CSS.
- **Map integration**: AMap with markers from backend `/api/scooters`.

*Last updated: 2026-05-19*