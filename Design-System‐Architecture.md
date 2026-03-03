# System Architecture

We follow a **client‑server architecture** with a monolithic server (can later be split into microservices if needed).

## High‑Level Diagram

![Architecture Diagram](https://via.placeholder.com/600x400?text=Insert+your+diagram+here)

## Components

- **Client (Web App)**: React single‑page application, responsive design.
- **Server**: Python Flask (or other) REST API.
- **Database**: SQLite (development), can be replaced with PostgreSQL for production.
- **External Services**: (simulated) Payment gateway, email service.

## Communication

- Client ↔ Server: JSON over HTTPS.
- Server ↔ Database: SQLAlchemy ORM.

## Deployment

- All components run locally for marking.  
- Dockerised version available (see [Implementation/Build-and-Deployment](Implementation/Build-and-Deployment)).