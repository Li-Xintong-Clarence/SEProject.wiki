# 🚀 Deployment Design

## 1. Deployment Overview

The system runs **locally** for marking (no cloud deployment required).  
Frontend and backend are started as two independent services.  
All components can be executed with simple commands.
<img width="810" height="676" alt="image" src="https://github.com/user-attachments/assets/d425e4a9-3a7d-4c43-af7c-2b2b7a7bdb36" />

## 2. Environment Configuration

| Component | Requirement |
|-----------|-------------|
| Operating System | Windows / Linux / macOS |
| Java | JDK 17+ |
| Node.js | 18+ |
| Database | MySQL 8.x |
| Build Tool | Maven 3.6+ |
| Backend IDE | IntelliJ IDEA (optional) |
| Frontend IDE | VS Code (optional) |

## 3. Service Ports

| Service | Port | Description |
|---------|------|-------------|
| Frontend (Vite) | 5173 | Serves Vue 3 UI |
| Backend (Spring Boot) | 8080 | REST API |
| MySQL | 3306 | Database |

## 4. Local Run Instructions

### Backend (Spring Boot)

bash
cd backend
mvn clean install
mvn spring-boot:run

### Frontend (Vue 3)

bash
cd frontend
npm install
npm run dev

### Database Setup

Install MySQL 8.x locally.
Create database escooter_db.
Run SQL scripts from db/init.sql to create tables and seed data.

### Access Points

Customer app: http://localhost:5173
Manager app: http://localhost:5173/admin/login
Backend API: http://localhost:8080

## 5. Notes

Though no cloud deployment required – everything runs locally, we still have the cloud deployment, but no funding so this is just temporary.http://47.108.188.221:8081/login
Email confirmation is simulated (printed to console or logged).
Payment is simulated (no real gateway).
Map uses AMap API – an internet connection is required to load the map.

*Last updated: 2026-05-19*
