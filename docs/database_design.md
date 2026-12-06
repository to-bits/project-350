# SUST Achieve — Database Design

**Project:** SUST Achieve — Competition and Achievement Management Platform  
**Course:** CSE 350  
**Database:** PostgreSQL  
**Design version:** 1.0  
**Source:** SUST Achieve Project Proposal (submitted 6 December 2026)

---

## 1. Design overview

This database supports the proposal's core workflows: SUST student accounts and profiles, competition discovery and student-submitted opportunities, saved competitions, achievement verification, the Hall of Fame, competition-based team formation, AI-assistant inputs, and notifications/reminders.

The design uses a relational model with primary keys, foreign keys, uniqueness rules, and status fields. It is intentionally limited to the first-version scope in the proposal. It does not assume automatic web scraping, public multi-university support, or AI authority over official eligibility and deadlines.

### Main design decisions

1. **One account table:** `users` stores authentication and account-level information. `role` distinguishes `STUDENT` and `ADMIN`.
2. **Student-specific information:** `student_profiles` extends a student account with department and academic details.
3. **Controlled vocabularies:** departments, skills, and competition categories are stored separately to avoid repeated text and inconsistent spelling.
4. **Competition suggestion workflow:** a competition can be entered by an administrator or suggested by a student. `status`, `suggested_by`, and `reviewed_by` support the proposal's review-before-publication process.
5. **Achievement verification:** an achievement submission remains pending until an administrator approves or rejects it. Hall of Fame queries include approved records only.
6. **Evidence is separate:** certificates and official result links are stored as rows in `achievement_evidence`, allowing more than one evidence item per achievement.
7. **Competition-specific teams:** every team belongs to one competition. Join requests and membership are tracked separately.
8. **Calendar and reminders:** competition deadlines are read from competition records; scheduled reminders and platform updates are represented by `notifications`. A separate calendar-event table is unnecessary for the stated scope.
9. **AI assistant:** the assistant can use a student's profile, skills, interests, and competition eligibility information. The proposal does not require storing AI chat history or recommendation logs, so those are not included in the core schema.

---

## 2. Entity relationship diagram

The companion file `database_design.jpg` contains the visual ER diagram. The diagram shows the main entities and their relationships; the table definitions below are the implementation reference.

![SUST Achieve database ER diagram](database_design.jpg)

---

## 3. Tables and attributes

Types below are PostgreSQL types. `PK` = primary key, `FK` = foreign key, `UQ` = unique, and `NN` = not null.

### 3.1 `departments`

Stores SUST academic departments used by student profiles and Hall of Fame filtering.

| Column | Type | Constraints / purpose |
|---|---|---|
| `department_id` | BIGINT | PK |
| `name` | VARCHAR(120) | NN, UQ |
| `short_name` | VARCHAR(30) | UQ, optional |

### 3.2 `users`

Stores login credentials, account role, and SUST email verification state.

| Column | Type | Constraints / purpose |
|---|---|---|
| `user_id` | BIGINT | PK |
| `full_name` | VARCHAR(150) | NN |
| `email` | VARCHAR(255) | NN, UQ; application should require the approved SUST email domain for student registration |
| `password_hash` | TEXT | NN; never store plaintext passwords |
| `role` | VARCHAR(10) | NN; `STUDENT` or `ADMIN` |
| `email_verified` | BOOLEAN | NN, default FALSE |
| `email_verified_at` | TIMESTAMPTZ | Nullable |
| `account_status` | VARCHAR(12) | NN; `ACTIVE`, `PENDING`, or `DISABLED` |
| `created_at` | TIMESTAMPTZ | NN, default now() |
| `updated_at` | TIMESTAMPTZ | NN, default now() |

Email verification tokens should be short-lived and stored securely if implemented; the proposal requires email verification but does not prescribe a token workflow. They can be added as a separate `email_verification_tokens` table when the authentication implementation is finalized.

### 3.3 `student_profiles`

One-to-one extension of `users` for student-only profile data.

| Column | Type | Constraints / purpose |
|---|---|---|
| `user_id` | BIGINT | PK and FK → `users.user_id` |
| `department_id` | BIGINT | NN, FK → `departments.department_id` |
| `student_id` | VARCHAR(40) | UQ, optional |
| `batch_year` | SMALLINT | Optional |
| `bio` | TEXT | Optional |
| `interests` | TEXT | Optional; free-text interests for profile-based discovery |
| `profile_updated_at` | TIMESTAMPTZ | NN, default now() |

### 3.4 `skills`

Canonical skill list used by student profiles and Team Finder.

| Column | Type | Constraints / purpose |
|---|---|---|
| `skill_id` | BIGINT | PK |
| `name` | VARCHAR(100) | NN, UQ |

### 3.5 `student_skills`

Many-to-many mapping between student profiles and skills.

| Column | Type | Constraints / purpose |
|---|---|---|
| `user_id` | BIGINT | PK part, FK → `student_profiles.user_id` |
| `skill_id` | BIGINT | PK part, FK → `skills.skill_id` |
| `proficiency_level` | VARCHAR(20) | Optional; e.g. `BEGINNER`, `INTERMEDIATE`, `ADVANCED` |
| `added_at` | TIMESTAMPTZ | NN, default now() |

Composite primary key: (`user_id`, `skill_id`).

### 3.6 `competition_categories`

Categories such as Programming, AI/ML, Robotics, Research, Business, Debate, and Design.

| Column | Type | Constraints / purpose |
|---|---|---|
| `category_id` | BIGINT | PK |
| `name` | VARCHAR(100) | NN, UQ |
| `description` | TEXT | Optional |

### 3.7 `competitions`

Central competition/opportunity catalogue. It supports administrator-created records and student suggestions.

| Column | Type | Constraints / purpose |
|---|---|---|
| `competition_id` | BIGINT | PK |
| `category_id` | BIGINT | NN, FK → `competition_categories.category_id` |
| `title` | VARCHAR(220) | NN |
| `description` | TEXT | NN |
| `organizer` | VARCHAR(180) | Optional |
| `competition_type` | VARCHAR(60) | Optional; e.g. hackathon, contest, research competition |
| `location_scope` | VARCHAR(15) | NN; `BANGLADESH` or `INTERNATIONAL` |
| `location_name` | VARCHAR(180) | Optional |
| `eligibility_description` | TEXT | Optional; display and explain eligibility requirements |
| `required_skills_description` | TEXT | Optional |
| `registration_url` | TEXT | Optional |
| `official_source_url` | TEXT | NN; official source used to confirm details |
| `start_date` | DATE | Optional |
| `deadline` | TIMESTAMPTZ | Optional |
| `event_end_date` | DATE | Optional |
| `source_type` | VARCHAR(20) | NN; `ADMIN_ADDED` or `STUDENT_SUGGESTED` |
| `created_by` | BIGINT | FK → `users.user_id`; administrator who entered the record |
| `suggested_by` | BIGINT | FK → `users.user_id`; student who suggested it |
| `status` | VARCHAR(20) | NN; `DRAFT`, `PENDING_REVIEW`, `PUBLISHED`, `REJECTED`, `ARCHIVED` |
| `reviewed_by` | BIGINT | FK → `users.user_id`; administrator reviewer |
| `reviewed_at` | TIMESTAMPTZ | Optional |
| `review_note` | TEXT | Optional |
| `created_at` | TIMESTAMPTZ | NN, default now() |
| `updated_at` | TIMESTAMPTZ | NN, default now() |

**Workflow:** student suggestions are saved with `source_type = STUDENT_SUGGESTED` and `status = PENDING_REVIEW`. An administrator reviews the record and changes its status to `PUBLISHED` or `REJECTED`. Administrator-entered records can be published directly. Only published records should appear in the student-facing Competition Explorer.

### 3.8 `saved_competitions`

Associates students with competitions they want to follow.

| Column | Type | Constraints / purpose |
|---|---|---|
| `saved_competition_id` | BIGINT | PK |
| `user_id` | BIGINT | NN, FK → `users.user_id` |
| `competition_id` | BIGINT | NN, FK → `competitions.competition_id` |
| `saved_at` | TIMESTAMPTZ | NN, default now() |
| `reminder_enabled` | BOOLEAN | NN, default TRUE |

Unique constraint: (`user_id`, `competition_id`) so a student cannot save the same competition more than once.

### 3.9 `achievements`

Stores student-submitted participation or achievement records and their administrator verification state. Approved records are the source for the Hall of Fame.

| Column | Type | Constraints / purpose |
|---|---|---|
| `achievement_id` | BIGINT | PK |
| `user_id` | BIGINT | NN, FK → `users.user_id`; student owner |
| `competition_id` | BIGINT | FK → `competitions.competition_id`; nullable if the record is not linked to a listed competition |
| `title` | VARCHAR(220) | NN |
| `achievement_type` | VARCHAR(80) | NN; e.g. participation, finalist, winner, runner-up |
| `description` | TEXT | Optional |
| `achievement_date` | DATE | Optional |
| `status` | VARCHAR(12) | NN; `PENDING`, `APPROVED`, or `REJECTED` |
| `submitted_at` | TIMESTAMPTZ | NN, default now() |
| `reviewed_by` | BIGINT | FK → `users.user_id`; administrator reviewer |
| `reviewed_at` | TIMESTAMPTZ | Optional |
| `review_note` | TEXT | Optional |

**Hall of Fame rule:** display only rows where `status = 'APPROVED'`. Department is obtained through `student_profiles`; year can be derived from `achievement_date` or the relevant academic year policy.

### 3.10 `achievement_evidence`

Stores supporting certificates and official result links for an achievement.

| Column | Type | Constraints / purpose |
|---|---|---|
| `evidence_id` | BIGINT | PK |
| `achievement_id` | BIGINT | NN, FK → `achievements.achievement_id` |
| `evidence_type` | VARCHAR(15) | NN; `CERTIFICATE` or `OFFICIAL_LINK` |
| `file_url` | TEXT | Optional; stored file location |
| `external_url` | TEXT | Optional; official result/certificate URL |
| `file_name` | VARCHAR(255) | Optional |
| `uploaded_at` | TIMESTAMPTZ | NN, default now() |

Application validation should require the appropriate location field for the selected evidence type. Actual certificate files should live in file/object storage; the database stores their reference, not the binary file.

### 3.11 `teams`

A team formed by students for a particular competition.

| Column | Type | Constraints / purpose |
|---|---|---|
| `team_id` | BIGINT | PK |
| `competition_id` | BIGINT | NN, FK → `competitions.competition_id` |
| `team_name` | VARCHAR(150) | NN |
| `description` | TEXT | Optional |
| `created_by` | BIGINT | NN, FK → `users.user_id` |
| `team_status` | VARCHAR(12) | NN; `OPEN`, `FULL`, or `CLOSED` |
| `created_at` | TIMESTAMPTZ | NN, default now() |

### 3.12 `team_members`

Confirmed members of a team.

| Column | Type | Constraints / purpose |
|---|---|---|
| `team_id` | BIGINT | PK part, FK → `teams.team_id` |
| `user_id` | BIGINT | PK part, FK → `users.user_id` |
| `member_role` | VARCHAR(15) | NN; `LEADER` or `MEMBER` |
| `joined_at` | TIMESTAMPTZ | NN, default now() |

Composite primary key: (`team_id`, `user_id`). A student should not be added twice to the same team. The application should ensure that a team has one leader and that only eligible student accounts can join.

### 3.13 `team_join_requests`

Tracks a student's request to join a competition team.

| Column | Type | Constraints / purpose |
|---|---|---|
| `request_id` | BIGINT | PK |
| `team_id` | BIGINT | NN, FK → `teams.team_id` |
| `user_id` | BIGINT | NN, FK → `users.user_id`; requesting student |
| `message` | TEXT | Optional |
| `status` | VARCHAR(12) | NN; `PENDING`, `ACCEPTED`, or `REJECTED` |
| `requested_at` | TIMESTAMPTZ | NN, default now() |
| `responded_at` | TIMESTAMPTZ | Optional |
| `responded_by` | BIGINT | FK → `users.user_id`; team leader or authorized manager |

A uniqueness rule or application check should prevent multiple active pending requests from the same student to the same team. Accepting a request creates a `team_members` row.

### 3.14 `team_required_skills`

Skills a team is looking for, enabling Team Finder to compare requirements with student skills.

| Column | Type | Constraints / purpose |
|---|---|---|
| `team_id` | BIGINT | PK part, FK → `teams.team_id` |
| `skill_id` | BIGINT | PK part, FK → `skills.skill_id` |

Composite primary key: (`team_id`, `skill_id`).

### 3.15 `notifications`

Stores platform updates and scheduled deadline reminders for a student.

| Column | Type | Constraints / purpose |
|---|---|---|
| `notification_id` | BIGINT | PK |
| `user_id` | BIGINT | NN, FK → `users.user_id`; recipient |
| `competition_id` | BIGINT | FK → `competitions.competition_id`; optional related competition |
| `achievement_id` | BIGINT | FK → `achievements.achievement_id`; optional related achievement |
| `notification_type` | VARCHAR(30) | NN; e.g. `DEADLINE_REMINDER`, `COMPETITION_UPDATE`, `ACHIEVEMENT_REVIEW`, `TEAM_REQUEST` |
| `title` | VARCHAR(180) | NN |
| `message` | TEXT | NN |
| `scheduled_for` | TIMESTAMPTZ | Optional; when a reminder should be delivered |
| `sent_at` | TIMESTAMPTZ | Optional |
| `read_at` | TIMESTAMPTZ | Optional; NULL means unread |
| `created_at` | TIMESTAMPTZ | NN, default now() |

A scheduled task can find due reminders using `scheduled_for <= now()` and `sent_at IS NULL`. The proposal assigns deadline-reminder and notification automation to the database/automation workstream; delivery itself is application logic.

---

## 4. Relationship summary

| Parent | Child | Relationship |
|---|---|---|
| `departments` | `student_profiles` | One department has many student profiles |
| `users` | `student_profiles` | One user has zero or one student profile |
| `student_profiles` | `student_skills` | One student profile has many skill mappings |
| `skills` | `student_skills` | One skill can belong to many students |
| `competition_categories` | `competitions` | One category has many competitions |
| `users` | `competitions` | Users can create, suggest, or review competition records |
| `users` | `saved_competitions` | One student can save many competitions |
| `competitions` | `saved_competitions` | One competition can be saved by many students |
| `users` | `achievements` | One student can submit many achievements |
| `competitions` | `achievements` | One competition can be referenced by many achievement records |
| `achievements` | `achievement_evidence` | One achievement can have many evidence items |
| `competitions` | `teams` | One competition can have many teams |
| `teams` | `team_members` | Many-to-many between teams and users |
| `teams` | `team_join_requests` | One team can receive many join requests |
| `skills` | `team_required_skills` | Skills can be requested by many teams |
| `teams` | `team_required_skills` | One team can request many skills |
| `users` | `notifications` | One user can receive many notifications |

---

## 5. Important constraints and validation

These rules should be enforced through database constraints where possible and application-level authorization/validation where necessary.

- Student registration must use a valid SUST email address and complete email verification before accessing student-only features.
- Only administrators can publish, edit, or remove official competition listings and review student suggestions.
- A student suggestion must not be visible in Competition Explorer until approved and published.
- Competition deadlines and eligibility must be checked against the official source URL. AI suggestions are assistance only.
- Only the owner can submit an achievement for their account; only an administrator can approve or reject it.
- Only approved achievements appear in the Hall of Fame.
- A team must be associated with a competition. Only students can create or join teams.
- A join request must be accepted before the requester is added to `team_members`.
- Prevent duplicate saved competitions, duplicate team membership, and duplicate student-skill mappings with unique/composite primary keys.
- Use `ON DELETE RESTRICT` for referenced departments, categories, competitions, and users where historical records must remain. Prefer soft status changes over deleting published competitions or verified achievements.
- Store password hashes, not passwords. Protect uploaded evidence through private storage and controlled access.

---

## 6. Recommended indexes

| Table | Index | Why |
|---|---|---|
| `users` | unique index on `email` | Login and duplicate-account prevention |
| `student_profiles` | index on `department_id` | Department-based Hall of Fame/profile filtering |
| `competitions` | (`status`, `deadline`) | Published competition lists and upcoming deadlines |
| `competitions` | (`category_id`, `status`) | Category filtering |
| `competitions` | (`location_scope`, `status`) | Local/international filtering |
| `saved_competitions` | unique (`user_id`, `competition_id`) | Saved list and duplicate prevention |
| `achievements` | (`status`, `achievement_date`) | Verification queue and Hall of Fame |
| `achievements` | (`user_id`, `status`) | Student achievement history |
| `team_join_requests` | (`team_id`, `status`) | Team request management |
| `notifications` | (`user_id`, `read_at`) | Unread notification list |
| `notifications` | (`scheduled_for`, `sent_at`) | Due reminder processing |

---

## 7. Hall of Fame query concept

The Hall of Fame is a filtered view over verified achievement records; it does not need a separate duplicated table.

```sql
SELECT
    a.achievement_id,
    a.title,
    a.achievement_type,
    a.achievement_date,
    u.user_id,
    u.full_name,
    d.name AS department,
    c.title AS competition
FROM achievements a
JOIN users u
    ON u.user_id = a.user_id
JOIN student_profiles sp
    ON sp.user_id = u.user_id
JOIN departments d
    ON d.department_id = sp.department_id
LEFT JOIN competitions c
    ON c.competition_id = a.competition_id
WHERE a.status = 'APPROVED'
ORDER BY a.achievement_date DESC NULLS LAST;
```

Department, year, category, and achievement-type filters can be added to this query. The proposal specifies these filters; the exact meaning of “year” (achievement year, batch year, or academic year) should be agreed by the team before implementation.

---

## 8. Scope alignment and items to confirm

The proposal defines the required product behavior but does not specify every field or policy. The following are implementation decisions, not additional promised features:

- **Student identifier and batch:** `student_id` and `batch_year` are optional until the team confirms the SUST data format.
- **Email verification storage:** the proposal requires verification, but token lifetime and resend policy are not specified.
- **Competition eligibility:** stored as descriptive text in this version. Structured eligibility rules can be introduced later if reliable, consistently formatted data becomes available.
- **Team size and membership policy:** maximum team size and whether a student may join multiple teams for the same competition need a product decision.
- **Achievement year filter:** confirm whether the Hall of Fame's year filter means achievement year or academic batch year.
- **Reminder timing:** the team should define default reminder intervals (for example, a configurable number of days before the deadline).
- **AI recommendation history/chat history:** not included because it is not explicitly required by the proposal's first-version scope.

---

## 9. Suggested implementation order

1. Create `departments`, `users`, and `student_profiles`; implement registration, SUST email verification, login, and role-based access.
2. Create `skills`, `student_skills`, `competition_categories`, and `competitions`; implement competition publishing and suggestion review.
3. Create `saved_competitions` and `notifications`; implement saved lists, scheduled reminders, and calendar deadline display.
4. Create `achievements` and `achievement_evidence`; implement submission review and the approved-only Hall of Fame.
5. Create `teams`, `team_members`, `team_join_requests`, and `team_required_skills`; implement Team Finder.
6. Connect profile/skill/competition data to the AI Competition Assistant, while continuing to treat official sources as authoritative.

**Design principle:** keep verified data, user-submitted data, and administrator decisions distinguishable. This makes the platform easier to maintain and helps prevent unverified competitions or achievements from appearing as official records.
