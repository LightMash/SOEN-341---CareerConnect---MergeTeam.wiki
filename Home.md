# CareerConnect Wiki
 
**CareerConnect** is a web platform that puts a job seeker's whole job search in one place, and gives recruiters a simple way to post jobs and review candidates.
 
Built by Team MergeTeam for **SOEN 341 – Software Process** (Concordia University, Fall 2026).
 
---
 
## Project overview
 
### The problem
Job seekers usually spread their search across tools that don't talk to each other: job boards, spreadsheets, email threads and a folder of resume versions. There's no single place to see where you applied, what stage each application is at, or which jobs you actually qualify for. Deadlines get missed and time goes into applications that were never a match.
 
Recruiters have the opposite problem: no simple, central place to post openings and see relevant candidates without going through a third-party platform.
 
### Our solution
One account, one dashboard, for the whole workflow:
 
- **Job seekers** build a profile, manage resumes, search and filter jobs, apply, and track every application (Applied → Interview → Offered / Rejected).
- **Recruiters** post and manage listings, review applicants and update their status.
- **AI-assisted features** on top of that core workflow cut down the manual work: resume/job matching, resume feedback, a study partner for missing qualifications, and cover letters generated from the user's own Word template.
### Users
| Role | What they do |
| --- | --- |
| **Job seeker** | Profile, resumes, job search, applications, saved jobs, AI tools |
| **Recruiter** | Job postings, requirements, applicant review, status updates |
 
---
 
## Wiki pages
 
| Page | What's in it |
| --- | --- |
| [[Architecture]] | How the system is built: layers, folders, data model, security, AI integration, CI |
| [[Setup Instructions]] | How to install, configure and run the app and its tests |
| [[Features]] | Every feature, what it does, and the user stories behind it |
 
---
 
## Team
 
| Member | GitHub |
| --- | --- |
| Diego Chidiac | `dc905` |
| Essam | `essamamiri` |
| Ethan | `Eitanius` |
| Ismail | `icherfa` |
| Mamadou | `LightMash` |
 
## Tech stack at a glance
- **Frontend:** React 19, TypeScript, Vite, React Router v7
- **Backend:** Python, FastAPI, SQLAlchemy, Pydantic v2
- **Database:** PostgreSQL (shared development database on Supabase)
- **AI:** Google Gemini
- **Quality:** pytest, Vitest, ESLint, ruff, bandit, GitHub Actions CI
## Links
- **Repository:** https://github.com/LightMash/SOEN-341---CareerConnect---MergeTeam
- **Work plan:** https://docs.google.com/spreadsheets/d/1NvdVNPcXiwHXQwLHTXiUjov4u6uQEXXQDxeHuQ1j4xc/edit?usp=sharing