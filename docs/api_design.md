# SUST Achieve — REST API Design

> **Discover Opportunities. Showcase Achievements.**  
> **Course:** CSE 350 | **Base URL:** `/api/v1` | **AI Service:** separate FastAPI service

## 1. API Overview

SUST Achieve exposes a REST/JSON API for React student and administrator clients. The Node.js and Express.js API is the only public application API; the Python FastAPI service is internal and is reached through the backend AI gateway.

- **Authentication:** JWT bearer tokens
- **Authorization:** Role-based access control (`student`, `admin`)
- **Content types:** `application/json` and `multipart/form-data`
- **Dates:** ISO 8601 UTC strings, for example `2026-12-31T23:59:59Z`
- **Pagination:** `page`, `limit`, `sort`, and `order`
- **SUST access:** Student accounts must use and verify a SUST email address

**Module boundaries**

| Module | Resources |
| :--- | :--- |
| Authentication | Registration, SUST email verification, login, sessions |
| Profiles | Department, interests, skills, public profile |
| Competitions | Listings, filters, saves, student suggestions |
| Achievements | Submissions, certificate evidence, verification |
| Hall of Fame | Public approved achievement records |
| Teams | Competition teams, membership, join requests |
| AI Assistant | Profile recommendations and eligibility explanations |
| Notifications | In-app notifications and reminder updates |
| Administration | Moderation queues and dashboard summaries |

![SUST Achieve API architecture](design/api_architecture.png)

---

## 2. Common Conventions

### Request headers

```http
Authorization: Bearer <jwt>
Content-Type: application/json
X-Request-ID: <optional-client-request-id>
```

### Pagination response

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

### Standard success responses

| Status | Meaning |
| :--- | :--- |
| `200 OK` | Resource retrieved or action completed |
| `201 Created` | Resource created |
| `204 No Content` | Resource deleted or action completed without a response body |

### Standard error response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields are invalid.",
    "details": [
      { "field": "email", "message": "A valid SUST email address is required." }
    ]
  }
}
```

| Status | Code | Usage |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Invalid request fields |
| `401` | `UNAUTHENTICATED` | Missing or invalid JWT |
| `403` | `FORBIDDEN` | Authenticated user lacks permission |
| `404` | `NOT_FOUND` | Resource does not exist |
| `409` | `CONFLICT` | Duplicate or conflicting state |
| `422` | `UNPROCESSABLE_ENTITY` | Semantically invalid action |
| `429` | `RATE_LIMITED` | Too many requests |
| `500` | `INTERNAL_ERROR` | Unexpected server error |

No private certificate URLs or internal database identifiers should be included in public list responses.

---

## 3. Authentication and User Profile

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register with SUST email and password |
| `POST` | `/auth/login` | Public | Authenticate and receive a JWT |
| `POST` | `/auth/verify-email` | Public | Verify a SUST email token |
| `POST` | `/auth/resend-verification` | Public | Resend a verification email |
| `POST` | `/auth/logout` | Student/Admin | Revoke the current session or token |
| `GET` | `/auth/me` | Student/Admin | Get the current user and profile summary |
| `GET` | `/users/:id` | Public/Student | Get a public student profile |
| `PATCH` | `/users/me/profile` | Student | Update department, bio, interests, and skills |

### Registration

```http
POST /api/v1/auth/register
```

```json
{
  "name": "Example Student",
  "email": "student@sust.edu",
  "password": "StrongPassword123!",
  "department": "CSE"
}
```

- Registration requires an accepted SUST email domain.
- Password policy: at least 12 characters with an uppercase letter, lowercase letter, number, and symbol.
- Passwords must be hashed with a strong adaptive algorithm.
- A verification email is created only after successful registration.
- The account remains unverified until the verification token is consumed.

### Profile fields

```json
{
  "department": "CSE",
  "year": 3,
  "bio": "Interested in machine learning and robotics.",
  "skills": ["Python", "Machine Learning", "React"],
  "interests": ["AI/ML", "Robotics"]
}
```

---

## 4. Competitions

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/competitions` | Public | Browse and filter published competitions |
| `GET` | `/competitions/:id` | Public | Get competition details |
| `POST` | `/competitions/:id/save` | Student | Save a competition |
| `DELETE` | `/competitions/:id/save` | Student | Remove a saved competition |
| `GET` | `/competitions/saved/me` | Student | List saved competitions |
| `POST` | `/competitions/suggestions` | Student | Submit a competition suggestion |
| `GET` | `/competitions/suggestions/me` | Student | Track personal suggestions |

### Competition filters

`GET /api/v1/competitions`

```text
?search=robotics
&category=Robotics
&country=Bangladesh
&type=team
&eligibility=university
&deadlineFrom=2026-12-01
&deadlineTo=2027-02-28
&status=upcoming
&page=1&limit=20
&sort=deadline&order=asc
```

Supported fields include `title`, `category`, `type`, `format`, `country`, `eligibility`, `deadline`, `officialSourceUrl`, `registrationUrl`, and `status`.

### Competition resource

```json
{
  "id": "cmp_123",
  "title": "National AI Challenge",
  "description": "A university-level AI competition.",
  "category": "AI/ML",
  "type": "team",
  "format": "hybrid",
  "country": "Bangladesh",
  "eligibility": "Current university students",
  "deadline": "2027-01-31T23:59:59Z",
  "officialSourceUrl": "https://example.org/rules",
  "registrationUrl": "https://example.org/register",
  "status": "published",
  "isSaved": true
}
```

AI output and cached details must never replace the official source. Responses that include AI-derived text must include a disclaimer and the source URL.

### Student competition suggestion

```json
{
  "title": "Example University Competition",
  "category": "Programming",
  "deadline": "2027-03-15T23:59:59Z",
  "officialSourceUrl": "https://official.example.org/competition",
  "description": "A short description.",
  "eligibility": "University students",
  "note": "I found this announcement on the official page."
}
```

Suggestions remain `pending` and are not publicly browseable until an administrator approves them.

---

## 5. Achievements and Hall of Fame

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/achievements` | Student | Submit an achievement for review |
| `GET` | `/achievements/me` | Student | List the student's submissions |
| `GET` | `/achievements/:id` | Owner/Admin/Public approved | Get an achievement |
| `DELETE` | `/achievements/:id` | Owner pending only | Withdraw a pending achievement |
| `GET` | `/hall-of-fame` | Public | Browse approved achievements |

### Achievement submission

```http
POST /api/v1/achievements
Content-Type: multipart/form-data
```

Form fields:

```text
title=Champion
competitionId=cmp_123
achievementType=Winner
year=2026
officialResultUrl=https://official.example.org/result
certificate=<PDF, PNG, or JPG file>
```

Allowed certificate types are PDF, PNG, and JPG/JPEG. Upload size is limited by server configuration and must be validated on both file type and size.

Achievement states:

| State | Visibility |
| :--- | :--- |
| `pending` | Student and administrators only |
| `approved` | Student, administrators, and Hall of Fame |
| `rejected` | Student and administrators; rejection reason is returned |

### Hall of Fame filters

```text
GET /hall-of-fame
  ?department=CSE
  &year=2026
  &category=AI/ML
  &achievementType=Winner
  &page=1&limit=20
```

Approved records may expose the student's name, department, achievement title, year, category, and achievement type. Full private profile fields and internal moderation notes are excluded.

---

## 6. Team Finder

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/competitions/:competitionId/teams` | Student | Create a team |
| `GET` | `/competitions/:competitionId/teams` | Public/Student | Browse open teams |
| `GET` | `/teams/:id` | Public/Student | Get team details |
| `PATCH` | `/teams/:id` | Team owner | Update team details |
| `DELETE` | `/teams/:id` | Team owner | Disband a team |
| `POST` | `/teams/:id/members/search` | Student | Search students with required skills |
| `POST` | `/teams/:id/join-requests` | Student | Request to join a team |
| `PATCH` | `/teams/:id/join-requests/:requestId` | Team owner | Accept or reject a request |
| `DELETE` | `/teams/:id/members/:userId` | Team owner | Remove a member |

Team creation example:

```json
{
  "name": "SUST Innovators",
  "description": "Building an explainable AI prototype.",
  "requiredSkills": ["Python", "Machine Learning", "UI/UX"],
  "maxMembers": 4
}
```

Team join request states are `pending`, `accepted`, or `rejected`. Accepted users become team members. Duplicate pending requests and joining more than once must be rejected with `409 Conflict`.

---

## 7. AI Competition Assistant

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/ai/assist/recommend` | Student | Recommend competitions using the student's profile |
| `POST` | `/ai/assist/explain` | Student | Explain rules or requirements in simple language |

### Recommendation request

```json
{
  "limit": 10,
  "includeInternational": true
}
```

### Recommendation response

```json
{
  "data": [
    {
      "competitionId": "cmp_123",
      "matchScore": 0.92,
      "reason": "Matches your AI/ML interest and Python skills.",
      "officialSourceUrl": "https://official.example.org/rules"
    }
  ],
  "disclaimer": "AI suggestions are advisory. Verify deadlines, eligibility, and rules using the official source."
}
```

Internal FastAPI contracts:

```http
POST /ai/recommend
POST /ai/explain
```

The Express.js gateway fetches only the minimum profile context and active competition context required for each request. The AI service must not store student profiles or use another source as the final authority on official rules.

---

## 8. Notifications and Calendar

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/notifications` | Student | List in-app notifications |
| `PATCH` | `/notifications/:id/read` | Student | Mark a notification as read |
| `POST` | `/notifications/read-all` | Student | Mark all notifications as read |
| `GET` | `/calendar/saved` | Student | Get saved competition deadline events |

Notification types include `deadline_reminder`, `achievement_approved`, `achievement_rejected`, `suggestion_reviewed`, `team_join_request`, and `team_request_result`.

A scheduled job compares saved competitions with approaching deadlines and creates an in-app notification and optional email reminder. A notification must not be duplicated for the same student, competition, and reminder interval.

---

## 9. Administrator APIs

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/admin/dashboard` | Admin | Summaries of users, competitions, achievements, and pending items |
| `GET` | `/admin/competitions/suggestions` | Admin | List pending competition suggestions |
| `PATCH` | `/admin/competitions/suggestions/:id` | Admin | Approve or reject a competition suggestion |
| `POST` | `/admin/competitions` | Admin | Create a competition |
| `PATCH` | `/admin/competitions/:id` | Admin | Edit a competition |
| `DELETE` | `/admin/competitions/:id` | Admin | Remove a competition |
| `GET` | `/admin/achievements` | Admin | List achievement submissions |
| `PATCH` | `/admin/achievements/:id` | Admin | Approve or reject an achievement |
| `PATCH` | `/admin/users/:id/status` | Admin | Suspend or reactivate an account |

### Competition moderation

```json
{
  "decision": "approved",
  "reason": "Official source verified."
}
```

Approving a student suggestion creates a published competition. Rejecting it stores the reason and sends a notification to the student.

### Achievement moderation

```json
{
  "decision": "approved",
  "reason": "Certificate and official result match."
}
```

Only approved achievements may appear in the Hall of Fame.

---

## 10. Security and Operational Requirements

- Enforce HTTPS and short-lived JWT access tokens.
- Store refresh/session state server-side or use secure, HTTP-only cookies if refresh tokens are implemented.
- Apply bcrypt or Argon2 password hashing.
- Validate SUST email address domains at registration and verification.
- Enforce route-level authentication and role middleware.
- Use parameterized database queries or a safe ORM.
- Apply rate limits to login, registration, verification, AI, join-request, and public search endpoints.
- Validate multipart MIME types, extension, and size; scan or quarantine uploads in production.
- Generate certificate links with time-limited signed URLs when using object storage.
- Add `X-Request-ID` propagation, structured logs, and request duration metrics.
- Return sanitized error messages; never expose stack traces or internal configuration.
- Audit all administrator moderation decisions, competition changes, and account status changes.
- Use official competition URLs as the source of truth for deadlines and eligibility.

---

## 11. Testing Requirements

Minimum API test coverage:

1. SUST email registration, duplicate email, verification, and login failures.
2. Student-only and administrator-only route authorization.
3. Competition filtering, pagination, saving, and removing saves.
4. Student suggestion approval/rejection and public visibility rules.
5. Achievement upload validation and pending/approved/rejected visibility.
6. Hall of Fame filters returning only approved records.
7. Team creation, duplicate join requests, accept, reject, and member removal.
8. AI gateway handling, timeout behavior, and required disclaimer propagation.
9. Duplicate deadline reminder prevention.
10. Dashboard totals matching database state.