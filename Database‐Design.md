# 🗄️ Database Design

## 1. ER Diagram

<img width="688" height="930" alt="image" src="https://github.com/user-attachments/assets/18532ef1-6442-484f-93f7-090f40edb78a" />

The database consists of the following main tables.

## 2. Table Structures

### User Table
Stores account information for both customers and managers.

| Column | Type | Description |
|--------|------|-------------|
| user_id | BIGINT (PK) | Auto‑increment |
| email | VARCHAR(100) | Unique, login credential |
| password_hash | VARCHAR(255) | BCrypt hash |
| role | VARCHAR(20) | 'customer' or 'manager' |
| created_at | TIMESTAMP | Registration time |

### Customer Table (extends User)
Stores customer‑specific details.

| Column | Type | Description |
|--------|------|-------------|
| customer_id | BIGINT (PK, FK to user_id) | References user |
| card_last4 | VARCHAR(4) | Last 4 digits of saved card (optional) |
| discount_category | VARCHAR(20) | 'student', 'senior', 'none' |

### Manager Table (extends User)
Stores manager‑specific permissions (can be minimal).

| Column | Type | Description |
|--------|------|-------------|
| manager_id | BIGINT (PK, FK to user_id) | References user |
| permissions | TEXT | JSON or comma‑separated (optional) |

### Scooter Table

| Column | Type | Description |
|--------|------|-------------|
| scooter_id | BIGINT (PK) | Unique identifier |
| model | VARCHAR(50) | Scooter model name |
| status | VARCHAR(20) | 'available' or 'unavailable' |
| latitude | DECIMAL(10,8) | For map display |
| longitude | DECIMAL(11,8) | For map display |
| hourly_rate | DECIMAL(10,2) | Price per hour (base) |
| four_hour_rate | DECIMAL(10,2) | Price for 4 hours |
| daily_rate | DECIMAL(10,2) | Price for 1 day |
| weekly_rate | DECIMAL(10,2) | Price for 1 week |

### Booking Table

| Column | Type | Description |
|--------|------|-------------|
| booking_id | BIGINT (PK) | Auto‑increment |
| user_id | BIGINT (FK) | References user (or guest email) |
| scooter_id | BIGINT (FK) | References scooter |
| start_time | DATETIME | Booking start |
| end_time | DATETIME | Booking end |
| hire_period | VARCHAR(10) | '1h','4h','1d','1w' |
| total_cost | DECIMAL(10,2) | Cost after discounts |
| status | VARCHAR(20) | 'active','completed','cancelled' |
| created_at | TIMESTAMP | Booking creation time |

### Payment Table

| Column | Type | Description |
|--------|------|-------------|
| payment_id | BIGINT (PK) | Auto‑increment |
| booking_id | BIGINT (FK) | References booking |
| amount | DECIMAL(10,2) | Amount paid |
| payment_date | DATETIME | When simulated payment occurred |
| status | VARCHAR(20) | 'success' (simulated) |

### Pricing_Config Table

| Column | Type | Description |
|--------|------|-------------|
| config_id | BIGINT (PK) | Auto‑increment |
| hire_type | VARCHAR(10) | '1h','4h','1d','1w' |
| cost | DECIMAL(10,2) | Current price |
| updated_by | BIGINT (FK) | Manager user_id |
| updated_at | TIMESTAMP | Last update |

### Issue_Fault Table

| Column | Type | Description |
|--------|------|-------------|
| issue_id | BIGINT (PK) | Auto‑increment |
| user_id | BIGINT (FK) | Customer who reported |
| scooter_id | BIGINT (FK) | Optional – scooter involved |
| description | TEXT | Issue description |
| priority | VARCHAR(10) | 'high', 'low' (default 'low') |
| status | VARCHAR(20) | 'open', 'resolved' |
| manager_feedback | TEXT | Optional resolution notes |
| created_at | TIMESTAMP | Submission time |

## 3. Relationships

- **User** (1) ── (0..1) **Customer** or **Manager** (inheritance pattern)
- **User** (1) ── (0..*) **Booking**
- **Scooter** (1) ── (0..*) **Booking**
- **Booking** (1) ── (0..1) **Payment**
- **Manager** (1) ── (0..*) **Pricing_Config**
- **User** (1) ── (0..*) **Issue_Fault**

*Last updated: 2026-05-19*