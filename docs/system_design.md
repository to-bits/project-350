# SUST Achieve — System Architecture & Design

> **Discover Opportunities. Showcase Achievements.**  
> **Course:** CSE 350 | **Project:** Competition and Achievement Management Platform

---

## 📋 Project Overview

| Attribute | Details |
| :--- | :--- |
| **Platform Name** | SUST Achieve |
| **Target Users** | SUST Students (all departments) & Platform Administrators |
| **Frontend** | React, Tailwind CSS |
| **Backend API** | Node.js, Express.js |
| **Database** | PostgreSQL |
| **AI Microservice** | Python, FastAPI |
| **Version Control** | Git, GitHub |

---

## 🏗️ Overall System Architecture

SUST Achieve follows a **modular 3-tier client–server architecture** augmented by a dedicated **Python AI microservice** and **scheduled background automation**:

1. **Clients & Presentation Layer (`React` + `Tailwind CSS`)** — Role-based SPA for Students and Administrators.
2. **Application / API Layer (`Node.js` + `Express.js`)** — RESTful API, SUST email verification, JWT/RBAC, business logic, file uploads, and cron-based deadline reminders.
3. **AI Microservice Layer (`Python` + `FastAPI`)** — Decoupled AI Competition Assistant for profile-based recommendations and plain-language eligibility explanations.
4. **Data & External Services Layer** — PostgreSQL relational database, certificate file storage, and SMTP email delivery.

![SUST Achieve System Architecture](design/system_architecture.jpg)

---

## 🔄 Interactive Architecture Diagram

```mermaid
flowchart TB
    subgraph Clients["1. Clients Layer"]
        Student["SUST Student<br/>(Web Browser)"]
        Admin["Administrator<br/>(Web Browser)"]
    end

    subgraph Frontend["2. Presentation Layer — React + Tailwind CSS SPA"]
        UI_Explorer["Competition Explorer<br/>& Calendar"]
        UI_HOF["Hall of Fame<br/>& Student Profiles"]
        UI_Team["Team Finder"]
        UI_AI["AI Assistant UI"]
        UI_Admin["Admin Dashboard<br/>& Verification Queue"]
    end

    subgraph Backend["3. Application Layer — Node.js + Express.js API"]
        Auth["Auth & SUST Email<br/>Verification (JWT / RBAC)"]
        CompSvc["Competition &<br/>Suggestion Service"]
        AchSvc["Achievement &<br/>Verification Service"]
        TeamSvc["Team Finder<br/>Service"]
        NotifSvc["Notification &<br/>Cron Scheduler"]
        AIGateway["AI Gateway"]
    end

    subgraph AIService["4. AI Microservice — Python + FastAPI"]
        RecEngine["Profile-Based<br/>Recommender"]
        Explainer["Eligibility & Skill<br/>Explainer"]
    end

    subgraph DataLayer["5. Data & External Services"]
        PG[("PostgreSQL<br/>Database")]
        Files[("Certificate &<br/>File Storage")]
        SMTP["SMTP Email<br/>Service"]
    end

    Student -->|HTTPS| Frontend
    Admin -->|HTTPS| Frontend

    Frontend -->|REST API / JSON + JWT| Auth
    Auth --> CompSvc
    Auth --> AchSvc
    Auth --> TeamSvc
    Auth --> AIGateway

    CompSvc -->|SQL / ORM| PG
    AchSvc -->|SQL / ORM| PG
    AchSvc -->|Uploads| Files
    TeamSvc -->|SQL / ORM| PG
    NotifSvc -->|SQL / ORM| PG
    NotifSvc -->|Verification & Reminders| SMTP

    AIGateway -->|Internal HTTP / JSON| AIService
    RecEngine -->|Read-only Context| PG
```

---

## 🧩 Layer-by-Layer Component Design

### 1. Presentation Layer (`React` + `Tailwind CSS`)

| Module | Primary Users | Core Responsibilities |
| :--- | :--- | :--- |
| **Auth & Onboarding** | Student, Admin | SUST email registration, verification status, login, and role-based route guards. |
| **Competition Explorer** | Student | Browse, search, and filter local/international competitions by category, deadline, eligibility, and type; save competitions; suggest new competitions. |
| **Student Profile & Calendar** | Student | Manage department, skills, and interests; view saved competitions and upcoming deadlines on a calendar. |
| **Hall of Fame** | Student, Public | Explore administrator-verified achievements filtered by department, year, category, and achievement type. |
| **Team Finder** | Student | Create competition-specific teams, search members by required skills, and send/manage join requests. |
| **AI Assistant UI** | Student | Request personalized competition recommendations and simplified eligibility/skill breakdowns. |
| **Admin Dashboard** | Admin | View platform summaries (students, competitions, achievements, pending items) and moderate suggestions/achievements. |

---

### 2. Application Layer (`Node.js` + `Express.js`)

- **Auth & RBAC Middleware:**
  - Validates SUST email addresses on sign-up and issues signed email verification tokens.
  - Issues JWTs on login and enforces `student` vs. `admin` permissions across all API routes.
- **Competition & Suggestion Service:**
  - Admins can create, edit, publish, and remove official competition listings.
  - Student-submitted competition suggestions enter a `pending` queue and are published only after admin approval.
- **Achievement & Verification Service:**
  - Handles achievement submissions along with certificate file uploads or official result URLs.
  - Stores submissions as `pending` until reviewed by an administrator (`approved` / `rejected`). Only `approved` achievements appear in the **Hall of Fame**.
- **Team Finder Service:**
  - Manages competition-linked teams, required skill tags, join requests, and team membership rosters.
- **Notification & Cron Scheduler (Automation):**
  - Runs scheduled background jobs (e.g., `node-cron`) to detect approaching deadlines on saved competitions and dispatch in-app notifications + SMTP email reminders.
  - Emits event-driven notifications for achievement approvals/rejections, competition suggestion reviews, and team join requests.
- **AI Gateway:**
  - Authenticates student requests, attaches relevant profile/competition context, and forwards requests to the FastAPI AI service.

---

### 3. AI Microservice Layer (`Python` + `FastAPI`)

Isolating the AI Competition Assistant in FastAPI keeps the Node.js API responsive and allows native use of Python ML/NLP tooling:

- **Profile-Based Recommender (`/ai/recommend`):** Matches a student's `department`, `skills`, and `interests` against active competition categories, tags, and eligibility criteria.
- **Eligibility & Skill Explainer (`/ai/explain`):** Translates complex competition rules, eligibility criteria, and required skills into clear, beginner-friendly language.

> [!IMPORTANT]
> **AI Authority Boundary:** AI suggestions and explanations are advisory only. The UI and API responses always remind students to verify official deadlines, rules, and eligibility on the competition's official source.

---

### 4. Data & External Services Layer

- **PostgreSQL Database:** Stores all relational data—`users`, `student_profiles`, `competitions`, `competition_suggestions`, `saved_competitions`, `achievements`, `teams`, `team_members`, `team_join_requests`, and `notifications`.
- **Certificate / File Storage:** Stores uploaded achievement certificates (PDF/PNG/JPG) with strict MIME-type and file-size validation (local disk in development; S3-compatible object storage in production).
- **SMTP Email Service:** Sends SUST email verification links and scheduled deadline reminder alerts.

---

## 🔀 Core Workflow Sequences

### 1. Achievement Submission & Verification

```mermaid
sequenceDiagram
    actor S as SUST Student
    participant UI as React SPA
    participant API as Express.js API
    participant Store as Certificate Storage
    participant DB as PostgreSQL
    actor A as Administrator

    S->>UI: Submit achievement + certificate/link
    UI->>API: POST /api/achievements (JWT + multipart)
    API->>Store: Save certificate file
    API->>DB: Insert achievement (status = 'pending')
    API-->>UI: 201 Created (Pending Review)

    A->>UI: Open Admin Verification Queue
    UI->>API: PATCH /api/admin/achievements/:id (approve)
    API->>DB: Update status = 'approved' + create notification
    API-->>UI: 200 OK (Published to Hall of Fame)
```

### 2. AI Competition Assistant

```mermaid
sequenceDiagram
    actor S as SUST Student
    participant UI as React SPA
    participant API as Express.js API
    participant AI as FastAPI AI Service
    participant DB as PostgreSQL

    S->>UI: Ask for recommendations / rule explanation
    UI->>API: POST /api/ai/assist (JWT)
    API->>DB: Fetch student profile (dept, skills, interests)
    API->>AI: POST /ai/recommend or /ai/explain
    AI->>DB: Read active competitions
    AI-->>API: Ranked suggestions + official-source disclaimer
    API-->>UI: JSON response
```

### 3. Automated Deadline Reminders

```mermaid
sequenceDiagram
    participant Cron as Node Cron Scheduler
    participant DB as PostgreSQL
    participant SMTP as SMTP Email Service

    Cron->>DB: Query saved_competitions with upcoming deadlines
    DB-->>Cron: Matching student + competition records
    Cron->>DB: Insert in-app notification records
    Cron->>SMTP: Send deadline reminder emails
```

---

## 🔒 Security, Guardrails & Scope Boundaries

- **SUST-Focused Access:** Registration is gated by SUST email verification; multi-university support is out of scope for v1.
- **Role-Based Access Control (RBAC):** Strict middleware separation between Student endpoints and Admin moderation endpoints.
- **Upload & Query Safety:** Parameterized SQL queries to prevent SQL injection; strict file-type and size limits on certificate uploads.
- **Moderation Before Publication:** Neither student-suggested competitions nor student-submitted achievements become public until explicitly approved by an administrator.
- **Branding Compliance:** Presented clearly as a student project unless official university permission is obtained for official logos or university data.

---

## 👥 Team Responsibility Matrix

| Team Member | Primary Role | Architectural Ownership |
| :--- | :--- | :--- |
| **Ridoy Baidya** | System Architecture & AI | Overall architecture, module contracts, Python/FastAPI AI Competition Assistant |
| **Tonoy Sen** | Database & Automation | PostgreSQL schema & relationships, cron deadline reminders, notification automation |
| **Sajib Kumar Roy** | Backend Development | Express.js REST APIs, SUST email auth/JWT/RBAC, frontend & AI integration |
| **Faisal Mahamud** | Frontend Development | React + Tailwind CSS UI, Student/Admin dashboards, Explorer, Hall of Fame, Team Finder |
