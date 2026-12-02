# Architecture
 
CareerConnect is a **client–server** web application:
 
- a **React single-page app** (the client) running in the browser,
- a **FastAPI REST API** (the server) with a layered design,
- a **PostgreSQL** database,
- **Google** services for sign-in (Google Identity) and AI (Gemini).
```mermaid
flowchart LR
    U[Browser] --> FE[React + TypeScript SPA<br/>Vite dev server :5173]
    FE -- "REST / JSON<br/>JWT in Authorization header" --> API[FastAPI backend<br/>:5000 /api]
    API --> DB[(PostgreSQL)]
    API --> G[Google Gemini<br/>AI features]
    API --> GI[Google Identity<br/>verify sign-in token]
    API --> SMTP[SMTP server<br/>password reset email]
    FE -. "Sign in with Google button" .-> GI
```
 
---
 
## Backend: layered design
 
Every request goes through the same layers, top to bottom. Each layer only talks to the one below it.
 
```mermaid
flowchart TD
    R["routers/<br/>HTTP endpoints, auth check, input/output"] --> S["services/<br/>business logic, AI, email, Google"]
    R --> SC["schemas/<br/>Pydantic validation"]
    S --> M["models/ + database.py<br/>SQLAlchemy tables"]
    R --> M
    M --> DB[(PostgreSQL)]
```
 
| Layer | Folder | Responsibility |
| --- | --- | --- |
| **Entry point** | `app.py` | Creates the FastAPI app, enables CORS for the dev frontend, mounts every router under `/api`, creates tables on startup |
| **Routers** | `routers/` | One file per feature area. Define the endpoints, check the logged-in user and ownership, call services, return schemas |
| **Schemas** | `schemas/` | Pydantic models that validate request bodies and shape responses |
| **Services** | `services/` | Logic shared by routers, with no HTTP code: AI calls, resume parsing, cover letter building, email, Google token checks, notifications |
| **Models** | `models/` | SQLAlchemy table definitions |
| **Database** | `database.py` | Engine and session setup from `DATABASE_URL` |
| **Security** | `security.py` | Password hashing (bcrypt) and JWT creation/verification |
| **Matching engine** | `matching/` | Self-contained module for qualification matching (catalog, search, rules, standing, resume scan) with its own router |
 
### Backend folder map
```
Sprint 4/backend/
├── app.py                # FastAPI app + router registration
├── database.py           # SQLAlchemy engine/session
├── security.py           # bcrypt + JWT
├── routers/              # auth, profile, resume, job, job_search, application,
│                         # notification, resume_feedback, study_partner,
│                         # cover_letter, saved_jobs
├── services/             # ai_client, resume_parser, resume_feedback, study_partner,
│                         # certifications, cover_letter, docx_letter,
│                         # google_auth, email_service, notifications
├── models/               # user, profile, resume, job, application, notification,
│                         # resume_feedback, study_chat, cover_letter,
│                         # saved_job, password_reset
├── schemas/              # Pydantic request/response models
├── matching/             # qualification catalog, search, rules, standing, resume scan
└── tests/                # pytest suite (one test_*.py per feature)
```
 
---
 
## Frontend
 
A React 19 + TypeScript single-page app built with Vite.
 
| Part | Location | Role |
| --- | --- | --- |
| **Routing** | `src/App.tsx` | React Router routes: `/login`, `/register`, `/forgot-password`, `/dashboard` (protected) |
| **API clients** | `src/api.ts`, `src/*Api.ts` | Small typed wrappers around `fetch` that call `http://localhost:5000/api` and attach the JWT |
| **Screens** | `src/components/` | Login, Register, Google sign-in, Forgot password, Dashboard, resume manager, AI panels |
| **Dashboard tabs** | `src/components/tabs/` | Job dashboard, My applications, Saved jobs, Notifications, Profile, and the recruiter tabs (postings, applicants, profile) |
| **Matching UI** | `src/features/matching/` | Qualification picker, requirements editor, resume import, standing panel, "qualified only" toggle |
| **Theme** | `src/theme.ts`, `src/styles/` | Light/dark theme and shared styles |
 
The dashboard shows different tabs depending on the user's role (job seeker or recruiter).
 
---
 
## Data model
 
Main tables and how they relate:
 
```mermaid
erDiagram
    USER ||--o| PROFILE : has
    USER ||--o{ RESUME : uploads
    USER ||--o{ JOB : "posts (recruiter)"
    USER ||--o{ APPLICATION : "submits (seeker)"
    JOB ||--o{ APPLICATION : receives
    APPLICATION ||--o{ STATUS_HISTORY : tracks
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ SAVED_JOB : saves
    JOB ||--o{ SAVED_JOB : "saved as"
    RESUME ||--o{ RESUME_FEEDBACK : "gets AI feedback"
    USER ||--o{ STUDY_CHAT : "chats per job"
    USER ||--o{ COVER_LETTER_TEMPLATE : uploads
    USER ||--o{ PASSWORD_RESET : requests
    JOB ||--o{ REQUIREMENT : lists
    USER ||--o{ SEEKER_QUALIFICATION : claims
```
 
---
 
## Security
 
| Concern | How it's handled |
| --- | --- |
| **Passwords** | Hashed with bcrypt, never stored in plain text |
| **Sessions** | Stateless JWTs (HS256) that expire after 24 hours, sent in the `Authorization: Bearer` header |
| **Google sign-in** | The backend verifies the Google ID token's signature, audience (our client ID) and expiry, and only accepts Google-verified emails |
| **Password reset** | 6-digit code sent by email, stored only as a hash, expires after 15 minutes, limited number of attempts, same response whether or not the email exists |
| **Authorization** | Every protected endpoint loads the current user from the token and checks ownership (e.g. a recruiter can only edit their own postings) |
| **Uploads** | File type (PDF/DOCX) and size (max 5 MB) checked; files are only served to their owner or the recruiter of the job applied to |
| **Secrets** | Kept in `backend/.env`, never committed |
 
---
 
## AI integration
 
All AI features use **Google Gemini**, but only one file talks to it: `services/ai_client.py`. Everything else calls its `generate_json()` function.
 
Why this matters:
- **Testable:** tests replace that one function, so CI never needs an API key or internet.
- **Swappable:** changing the model or provider only touches one file.
- **Safe errors:** any Gemini failure becomes one error with a user-friendly message; the real error is logged.
Where the AI is deliberately **not** used: the certification list and the qualification catalog are curated by hand, so the app never shows a made-up course link or qualification.
 
---
 
## Testing and CI
 
GitHub Actions (`.github/workflows/ci.yml`) runs on every push to `main` and every pull request into `main`. Three jobs run in parallel:
 
| Job | What it checks |
| --- | --- |
| **Backend tests** | Starts a throwaway PostgreSQL 16 database and runs the full pytest suite |
| **Frontend** | `npm ci`, ESLint, and a production Vite build |
| **Static analysis** | ruff and bandit (backend) and ESLint (frontend). Blocking: any new finding fails the build. Reports are uploaded as an artifact |
 
Static analysis findings and how each was resolved are documented in `Sprint 4/docs/static-analysis/`.
 
`main` is branch-protected: changes land through pull requests, one branch per user story.
 