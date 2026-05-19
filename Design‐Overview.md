# 🏗️ Design Overview – E‑Scooter Hire System

## 1. System Overview

### 1.1 Project Background

The E‑Scooter Hire System is a client‑server application for city‑centre electric scooter rental.  
It serves two main user types: **customers** (register, book, pay, view history, report faults) and **managers** (configure prices, view revenue statistics, handle issues).

The system adopts a **front‑end and back‑end separation architecture** using modern frameworks.

### 1.2 System Objectives

- Provide customers with a complete rental workflow (registration, login, booking, payment, cancellation, extension).
- Enable managers to configure scooter details, manage pricing, view revenue statistics, and handle feedback.
- Offer a responsive web interface accessible on various devices.
- Ensure data security and integrity with simulated payment and email confirmation.

### 1.3 Technology Stack

| Layer | Technology | Description |
|-------|------------|-------------|
| Frontend Framework | Vue 3 + Vite | Composition API, component‑based |
| Backend Framework | Spring Boot 3.2.0 | REST APIs, enterprise‑grade |
| Database | MySQL 8.x | Relational, supports transactions |
| ORM | MyBatis 3.0.3 | Flexible SQL mapping |
| Map Service | AMap (高德地图) | Display scooter locations |
| Email Service | Simulated SMTP | Booking confirmations (simulated) |
| Deployment | Alibaba Cloud ECS (optional) | Local or cloud |

## 2. Four‑Tier Architecture

The system uses a **four‑tier architecture** with front‑end/back‑end separation:

- **Controller Layer** – Handles HTTP requests, parameter validation, calls Service layer.
- **Service Layer** – Implements business logic, transaction management.
- **Mapper Layer** – Database operations, SQL execution (MyBatis).
- **Entity Layer** – Data models corresponding to database tables.
<img width="892" height="1060" alt="image" src="https://github.com/user-attachments/assets/3c6718c4-3ed5-4aab-9dbf-b0e7c976783a" />

## 3. Layer Responsibilities

| Layer | Responsibility | Key Annotations / Tools |
|-------|----------------|--------------------------|
| Controller | Receive requests, validate, return responses | `@RestController`, `@RequestMapping` |
| Service | Business logic, transactions | `@Service`, `@Transactional` |
| Mapper | Data access, SQL mapping | `@Mapper`, MyBatis XML |
| Entity | Data model definition | `@Entity`, `@Table` (or POJO) |

## 4. Backend Project Structure (Key Modules)

| Module | Responsibility | Examples |
|--------|----------------|----------|
| config | Configuration classes | Security config, CORS |
| controller | REST endpoints | AuthController, BookingController |
| service | Business logic interfaces | AuthService, BookingService |
| service/impl | Service implementations | AuthServiceImpl |
| mapper | MyBatis mappers | UserMapper, BookingMapper |
| entity | Data entities | User, Booking, Scooter |
| dto | Data transfer objects | LoginRequestDTO |
| vo | View objects returned to frontend | BookingVO |
| util | Helpers | JwtUtil, PasswordUtil |

## 5. Core Modules

| Module | Responsibility | Key Components |
|--------|----------------|----------------|
| Authentication | Registration, login, JWT | AuthController, AuthService, JwtUtil |
| Booking | Create, cancel, extend bookings | BookingController, BookingService, BookingMapper |
| Payment | Simulated payment, discounts | PaymentController, PaymentService, DiscountService |
| Map | Provide scooter locations & status | ScooterController, ScooterService |
| Management | Pricing config, statistics | AdminController, PricingService, ReportService |

## 6. Security Design

- **Authentication**: JWT (JSON Web Token). Frontend sends token in `Authorization` header; backend interceptors validate.
- **Password Security**: BCrypt hashing with random salt.
- **Interface Security**: CORS configuration, request interception, input validation.

*Last updated: 2026-05-19*