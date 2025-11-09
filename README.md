# RMC Concrete ERP — Monolo Plant Limited

**Author:** Jusking Adjei Nyarko  
**Stack:** React + Vite (Frontend), NestJS + TypeScript (Backend), PostgreSQL, Docker  

---

## Table of Contents

- [RMC Concrete ERP — Monolo Plant Limited](#rmc-concrete-erp--monolo-plant-limited)
  - [Table of Contents](#table-of-contents)
  - [Project Overview](#project-overview)
  - [System Modules](#system-modules)
  - [Tech Stack](#tech-stack)
  - [Folder Structure](#folder-structure)
  - [Setup \& Installation](#setup--installation)
    - [Prerequisites](#prerequisites)
    - [Backend Setup](#backend-setup)

---

## Project Overview

The RMC Concrete ERP is a full-stack enterprise system for **Monolo Plant Limited (MPL)**. It manages:

- Production & batching
- Orders & dispatch scheduling
- Inventory & material tracking
- Fleet & mixer management
- Quality control
- Finance & analytics

This system is designed to improve operational efficiency, reduce waste, and provide real-time visibility across all MPL operations.

---

## System Modules

- **Production & Batching** — Manage concrete batches, mix codes, and quantities.  
- **Orders & Dispatch** — Track customer orders and dispatch status.  
- **Inventory & Materials** — Monitor cement, aggregates, and other materials.  
- **Fleet Management** — Track mixers and vehicles; integrate GPS/IoT later.  
- **Users & Authentication** — Role-based access control.  
- **Reports & Dashboards** — Visualize production, costs, and inventory.

---

## Tech Stack

- **Frontend:** React + Vite + Tailwind CSS  
- **Backend:** NestJS + TypeScript + TypeORM  
- **Database:** PostgreSQL  
- **Containerization:** Docker & Docker Compose  
- **Authentication:** JWT-based role management

---

## Folder Structure

rmc-erp/
├─ backend/ # NestJS backend
│ ├─ src/
│ │ ├─ main.ts
│ │ ├─ app.module.ts
│ │ └─ modules/
│ │ ├─ auth/
│ │ ├─ users/
│ │ ├─ production/
│ │ ├─ orders/
│ │ └─ fleet/
│ ├─ package.json
│ └─ tsconfig.json
├─ frontend/ # React + Vite frontend
│ ├─ src/
│ │ ├─ main.tsx
│ │ ├─ App.tsx
│ │ ├─ pages/
│ │ └─ components/
│ ├─ package.json
│ └─ vite.config.ts
├─ infra/
│ ├─ docker-compose.yml
│ └─ .env.example
├─ scripts/
│ └─ init-db.sql
└─ README.md

yaml
Copy code

---

## Setup & Installation

### Prerequisites

- Node.js >= 20.x (includes npm)
- PostgreSQL >= 15 (or via Docker)
- Docker & Docker Compose (optional but recommended)

---

### Backend Setup

```bash
cd backend
npm install
npm run start:dev
Runs backend server on http://localhost:4000

CORS enabled for frontend

Frontend Setup
bash
Copy code
cd frontend
npm install
npm run dev
Runs frontend on http://localhost:5173

Calls backend API at http://localhost:4000/api (configured via .env)

Docker Setup (Optional)
bash
Copy code
cd infra
docker-compose up -d
Services:

PostgreSQL database

Backend API

Frontend development server (optional)

Environment variables configured in .env.example

Database
Initial database setup is provided in scripts/init-db.sql:

sql
Copy code
CREATE TABLE IF NOT EXISTS users (
    id UUID PRIMARY KEY,
    name TEXT,
    email TEXT UNIQUE
);

CREATE TABLE IF NOT EXISTS batches (
    id UUID PRIMARY KEY,
    mix_code TEXT,
    quantity NUMERIC,
    status TEXT
);
Use TypeORM or Prisma to connect backend to PostgreSQL.

Future migrations will handle new modules and schema changes.

Development Workflow
Implement features module by module:

Production → Orders → Inventory → Fleet

Use Git branches for feature development:

bash
Copy code
git checkout -b feature/production-module
Test API endpoints with Postman or Insomnia.

Integrate frontend pages after backend endpoints are stable.

Future Enhancements
Mobile App (React Native) for field staff and drivers

IoT integration for batching controllers and GPS tracking

Finance module with cost analytics and reporting

Advanced dashboards using Grafana/Metabase

Prepared by: Jusking Adjei Nyarko — Software Developer & Consultant