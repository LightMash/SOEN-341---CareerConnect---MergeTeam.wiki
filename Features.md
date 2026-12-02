# Features
 
Everything CareerConnect does, grouped by area. Each feature lists who uses it, what it does, and its main API endpoints (all under `/api`; full interactive docs at `http://localhost:5000/docs`).
 
**Contents**
1. [Accounts and sign-in](#1-accounts-and-sign-in)
2. [Profile](#2-profile)
3. [Resume management](#3-resume-management)
4. [Job postings (recruiters)](#4-job-postings-recruiters)
5. [Job search and filtering](#5-job-search-and-filtering)
6. [Saved jobs](#6-saved-jobs)
7. [Applications and tracking](#7-applications-and-tracking)
8. [Notifications](#8-notifications)
9. [AI resume/job matching](#9-ai-resumejob-matching)
10. [AI resume feedback](#10-ai-resume-feedback)
11. [AI job study partner](#11-ai-job-study-partner)
12. [AI cover letter generator](#12-ai-cover-letter-generator)
---
 
## 1. Accounts and sign-in
**For:** everyone
 
- **Register and log in** with email and password, choosing a role: job seeker or recruiter.
- **Sign in with Google:** one click with a Google account. New users pick their role once; an existing account with the same email just logs in. The backend verifies Google's token itself and only trusts verified emails.
- **Forgot password:** enter your email, receive a 6-digit code (valid 15 minutes), then set a new password. The page gives the same answer whether or not the email exists, so it can't be used to discover accounts.
| Endpoint | Purpose |
| --- | --- |
| `POST /register`, `POST /login` | Create an account / log in |
| `POST /auth/google` | Sign in or sign up with Google |
| `POST /auth/password-reset/request` | Send a reset code |
| `POST /auth/password-reset/confirm` | Check the code and set the new password |
 
## 2. Profile
**For:** job seekers and recruiters
 
Headline, skills, education, experience, links and a profile photo, with a **live completeness score** that shows how much of the profile is filled in.
 
| Endpoint | Purpose |
| --- | --- |
| `GET` / `PUT /profile/me` | Read / update the profile |
| `GET` / `PUT` / `DELETE /profile/photo` | Manage the profile photo |
 
## 3. Resume management
**For:** job seekers
 
Upload, replace, download and delete PDF or Word resumes (max 5 MB), and mark one as **primary**, the default used when applying.
 
| Endpoint | Purpose |
| --- | --- |
| `POST /resume/upload` | Upload a resume |
| `GET /resume/mine` | List my resumes |
| `PUT /resume/{id}` | Replace a resume file |
| `POST /resume/{id}/primary` | Make it the primary resume |
| `GET /resume/{id}/download`, `DELETE /resume/{id}` | Download / delete |
 
## 4. Job postings (recruiters)
**For:** recruiters
 
Create, edit, close, reopen and delete job listings. Each listing can have **structured requirements** (degrees, skills, certifications) picked from a standard catalog, which powers the matching features.
 
| Endpoint | Purpose |
| --- | --- |
| `POST /jobs`, `GET /jobs/mine` | Create a posting / list my postings |
| `GET` / `PUT` / `DELETE /jobs/{id}` | Read / edit / delete |
| `POST /jobs/{id}/close`, `POST /jobs/{id}/reopen` | Stop or resume accepting applications |
| `GET` / `PUT /listings/{id}/requirements` | Read / set structured requirements |
 
## 5. Job search and filtering
**For:** job seekers
 
Search open jobs by keyword and filter the results. The **"Qualified only"** toggle hides jobs whose requirements the seeker doesn't meet.
 
| Endpoint | Purpose |
| --- | --- |
| `GET /jobs` | Search and filter open postings |
| `POST /match` | Which listings the seeker qualifies for |
 
## 6. Saved jobs
**For:** job seekers
 
Save a job with one click and find it later in the **Saved jobs** tab.
 
| Endpoint | Purpose |
| --- | --- |
| `POST` / `DELETE /jobs/{id}/save` | Save / unsave a job |
| `GET /saved-jobs` | List saved jobs |
 
## 7. Applications and tracking
**For:** job seekers and recruiters
 
- **Seekers** apply with a chosen resume (and optionally a cover letter), then follow every application from the **My applications** dashboard: Applied → Interview → Offered / Rejected, with the full status history and summary stats.
- **Recruiters** see the applicants for each posting, open their resume and cover letter, and update their status.
| Endpoint | Purpose |
| --- | --- |
| `POST /applications` | Apply to a job |
| `GET /applications/mine`, `GET /applications/mine/stats` | My applications and stats |
| `GET /jobs/{id}/applications` | Applicants for a posting (recruiter) |
| `PATCH /applications/{id}/status` | Change status (recruiter) |
| `GET /applications/{id}/history` | Status history |
| `GET /applications/{id}/resume`, `GET /applications/{id}/cover-letter` | Documents sent with the application |
 
## 8. Notifications
**For:** job seekers and recruiters
 
In-app notifications for application events, such as a new applicant or a status change, with an unread counter. A notification is saved in the same database transaction as the change it reports, so you never get one without the other.
 
| Endpoint | Purpose |
| --- | --- |
| `GET /notifications`, `GET /notifications/unread-count` | List / count unread |
| `POST /notifications/{id}/read`, `POST /notifications/read-all` | Mark as read |
| `DELETE /notifications/{id}` | Delete |
 
## 9. AI resume/job matching
**For:** job seekers and recruiters
 
- Seekers build a list of their **qualifications**, either by picking from a standard catalog (with typo-tolerant search) or by **importing their resume**, which is scanned for qualifications they then confirm.
- Each listing's requirements are compared with the seeker's qualifications to show **which requirements are met or missing**.
- **"Your standing"** shows where a qualified seeker ranks among the other qualified applicants, based only on listed qualifications. The UI makes clear this is not a hiring probability.
| Endpoint | Purpose |
| --- | --- |
| `GET /qualifications/search` | Search the catalog |
| `GET` / `PUT /me/qualifications` | My qualifications |
| `POST /me/qualifications/extract` | Import qualifications from a resume |
| `GET /listings/{id}/standing` | My standing for a listing |
 
## 10. AI resume feedback
**For:** job seekers
 
Gemini reads an uploaded resume, optionally against a specific job posting, and returns concrete suggestions to improve it. Feedback is saved so it can be viewed again without calling the AI.
 
| Endpoint | Purpose |
| --- | --- |
| `POST /resume/{id}/feedback` | Generate feedback |
| `GET /resume/{id}/feedback` | Read the saved feedback |
 
## 11. AI job study partner
**For:** job seekers
 
A chat assistant tied to a specific job posting. When the seeker is missing a requirement, it helps them plan how to get it and points to legitimate resources. Certifications come from a **hand-checked list with official links** rather than from the AI, so links are never made up.
 
| Endpoint | Purpose |
| --- | --- |
| `GET` / `DELETE /jobs/{id}/study-chat` | Read / reset the conversation |
| `POST /jobs/{id}/study-chat/messages` | Send a message |
| `GET /jobs/{id}/certifications` | Relevant certifications for the posting |
 
## 12. AI cover letter generator
**For:** job seekers
 
The seeker uploads their own **Word (.docx) cover letter template**. For a given job, Gemini rewrites the body paragraphs using the posting, the seeker's profile and their resume. The seeker reviews and edits the text, and the app builds a new .docx that **keeps the template's exact look** (logo, header, fonts, spacing). The letter can then be attached to an application.
 
| Endpoint | Purpose |
| --- | --- |
| `POST /cover-letter-templates/upload`, `GET /cover-letter-templates/mine` | Upload / list templates |
| `POST /cover-letter-templates/{id}/primary` | Set the default template |
| `POST /jobs/{id}/cover-letter/generate` | Generate the letter text |
| `POST /jobs/{id}/cover-letter/build` | Build the final .docx |
| `GET /cover-letter-drafts/{id}/file` | Download the letter |
 
---
 
## Feature status by sprint
 
| Sprint | Features delivered |
| --- | --- |
| **Sprint 1** | Registration and login, profile, resume upload and management |
| **Sprint 2** | Job search and filtering, job posting management, application submission and status tracking |
| **Sprint 3** | Recruiter dashboard, application analytics, notifications, resume/job matching, AI resume feedback, AI job study partner |
| **Sprint 4** | Sign in with Google, password reset, AI cover letter generator, saved jobs, static analysis in CI |
 