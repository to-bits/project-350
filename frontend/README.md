# SUST Achieve — Frontend

The web client for **SUST Achieve**, built with **React** and **Tailwind CSS**, providing responsive interfaces for both **SUST Students** and **Administrators**.

---

## Core UI Modules

- **Authentication & SUST Email Verification:** Registration, login, email verification flow, and role-based route protection (`Student` vs. `Admin`).
- **Student Profile & Calendar:** Manage department, skills, interests, saved competitions, and upcoming deadline calendar views.
- **Competition Explorer:** Browse, search, and filter competitions by category, deadline, eligibility, and type; submit competition suggestions.
- **Achievement Submission & Hall of Fame:** Upload certificates/official links for verification and browse verified achievements filtered by department, year, category, and type.
- **Team Finder:** Create competition-based teams, search for members with required skills, and manage join requests.
- **AI Competition Assistant UI:** Interactive assistant for profile-based competition suggestions and simplified eligibility explanations.
- **Admin Dashboard:** Summary metrics, competition CRUD, suggestion review queue, and achievement verification queue.

---

## Planned Folder Structure

```text
frontend/
├── public/                 # Static assets
├── src/
│   ├── components/         # Reusable UI components (Navbar, Cards, Modals)
│   ├── pages/              # Route views (Explorer, HallOfFame, TeamFinder, Admin, etc.)
│   ├── services/           # Axios/Fetch API client modules
│   ├── context/            # Auth & notification context providers
│   ├── hooks/              # Custom React hooks
│   └── utils/              # Formatting & validation helpers
├── .env.example            # Frontend environment variables template
├── package.json
└── README.md
```

---

## Environment Variables

Create a `.env` file inside `frontend/` (never commit `.env` to Git):

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

---

## Local Development

```bash
cd frontend
npm install
npm run dev
```

### Build for Production

```bash
npm run build
```

---

## Primary Maintainer

- **Faisal Mahamud** — Frontend Development & UI/UX Integration

