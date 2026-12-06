# SUST Achieve — Backend & Automation

The core REST API server for **SUST Achieve**, built with **Node.js** and **Express.js**, backed by **PostgreSQL**, scheduled **cron automation**, and integration with the **Python + FastAPI AI Service**.

---

## Core Responsibilities

- **Auth & RBAC Middleware:** SUST email domain validation, verification tokens, JWT authentication, and Student/Admin role authorization.
- **Competition & Suggestion Service:** Full CRUD for competitions (Admin), plus student-submitted competition suggestions awaiting admin approval.
- **Achievement & Verification Service:** Handles achievement submissions, certificate file uploads / official links, admin verification (`pending` → `approved` / `rejected`), and Hall of Fame queries.
- **Team Finder Service:** Competition-based team creation, skill-based member discovery, join requests, and team roster management.
- **Notification & Cron Scheduler:** Scheduled background jobs (`node-cron`) for saved competition deadline reminders and event-driven email/in-app notifications.
- **AI Gateway:** Authenticates requests and communicates with the Python/FastAPI AI Competition Assistant service.

---

## Planned Folder Structure

```text
backend/
├── src/
│   ├── config/             # DB connection, env config, SMTP setup
│   ├── middleware/         # JWT auth, RBAC, file upload (multer), error handler
│   ├── routes/             # Express route definitions (/auth, /competitions, /achievements, /teams, /ai, /admin)
│   ├── controllers/        # Request/response handlers
│   ├── services/           # Business logic & AI service client
│   ├── jobs/               # Scheduled cron tasks (deadline reminders)
│   └── app.js              # Express app entry point
├── uploads/                # Local certificate storage (gitignored)
├── .env.example            # Backend environment variables template
├── package.json
└── README.md
```

---

## API Route Groups (Planned)

| Prefix | Purpose |
| :--- | :--- |
| `/api/auth` | Registration, SUST email verification, login, current user |
| `/api/profile` | Student profile, skills, interests, saved competitions |
| `/api/competitions` | Browse/search/filter competitions, submit suggestions |
| `/api/achievements` | Submit achievements, view verified Hall of Fame |
| `/api/teams` | Create teams, search members, handle join requests |
| `/api/notifications` | In-app notifications & read status |
| `/api/ai` | Proxy to FastAPI AI Competition Assistant |
| `/api/admin` | Admin dashboard stats, suggestion & achievement moderation |

---

## Environment Variables

Create a `.env` file inside `backend/` (never commit `.env` to Git):

```env
PORT=5000
DATABASE_URL=postgresql://postgres:password@localhost:5432/sust_achieve
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRES_IN=7d

# SMTP Email Service
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# AI Microservice (Python + FastAPI)
AI_SERVICE_URL=http://localhost:8000
```

---

## Local Development

```bash
cd backend
npm install
npm run dev
```

---

## Primary Maintainers

- **Sajib Kumar Roy** — Backend APIs, Auth/RBAC, Business Logic & Integrations
- **Tonoy Sen** — PostgreSQL Database Design & Notification/Reminder Automation
- **Ridoy Baidya** — System Architecture & FastAPI AI Service Integration

