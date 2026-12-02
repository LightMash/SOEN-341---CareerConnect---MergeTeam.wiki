# Setup Instructions
 
How to get CareerConnect running on your machine.
 
## 1. Prerequisites
- **Python 3.11+** (CI uses 3.13)
- **Node.js 22** and npm
- **Git**
- **Docker** (only to run the backend tests locally)
- From a teammate: the shared **`DATABASE_URL`**. Optional: the Google client ID and a Gemini API key if you want Google sign-in and the AI features.
## 2. Clone the repository
```bash
git clone https://github.com/LightMash/SOEN-341---CareerConnect---MergeTeam.git
cd "SOEN-341---CareerConnect---MergeTeam/Sprint 4"
```
 
## 3. Install everything
Run once, and again after pulling changes to `requirements.txt` or `package.json`:
```bash
chmod +x setup.sh run.sh   # first time only
./setup.sh
```
This creates a Python virtual environment in `backend/venv`, installs the backend packages, and installs the frontend packages with npm. It warns you if `backend/.env` is still missing a real database URL.
 
## 4. Configure environment variables
 
### `backend/.env`
| Variable | Required? | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | **Yes** | PostgreSQL connection string (shared Supabase database for development) |
| `SECRET_KEY` | **Yes** | Secret used to sign login tokens (JWT) |
| `GOOGLE_CLIENT_ID` | For Google sign-in | OAuth client ID from Google Cloud Console |
| `GEMINI_API_KEY` | For AI features | Google Gemini API key |
| `GEMINI_MODEL`, `GEMINI_FALLBACK_MODEL` | Optional | Override the default Gemini models |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Optional | Email server for password reset codes. **If not set, the code is printed in the backend terminal**, so the reset flow still works locally |
 
### `frontend/.env`
| Variable | Purpose |
| --- | --- |
| `VITE_GOOGLE_CLIENT_ID` | Same Google client ID as the backend, to show the "Sign in with Google" button |
 
> Never commit `.env` files. Get the values from a teammate.
 
## 5. Run the app
```bash
./run.sh
```
This starts both servers in one terminal. Press **Ctrl+C** once to stop both.
 
| What | URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000/api |
| Interactive API docs (Swagger) | http://localhost:5000/docs |
| Health check | http://localhost:5000/api/health |
 
### Running the servers separately
```bash
# Terminal 1 – backend
cd "Sprint 4/backend"
source venv/bin/activate        # Windows: venv\Scripts\activate
uvicorn app:app --reload --port 5000
 
# Terminal 2 – frontend
cd "Sprint 4/frontend"
npm run dev
```
 
## 6. Run the tests
 
### Backend (pytest)
The tests create many fake users, so they **refuse to run against anything except a local database**. Start a throwaway Postgres with Docker:
```bash
docker run -d --name cc-test-db -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=careerconnect_test postgres:16
 
cd "Sprint 4/backend"
source venv/bin/activate
pip install -r requirements-dev.txt
DATABASE_URL=postgresql+pg8000://postgres:postgres@localhost:5432/careerconnect_test pytest -v
 
docker rm -f cc-test-db         # clean up afterwards
```
 
### Frontend (Vitest)
```bash
cd "Sprint 4/frontend"
npm test
```
 
### Lint and static analysis
```bash
cd "Sprint 4/backend"  && ruff check . && bandit -r . -c .bandit -ll
cd "Sprint 4/frontend" && npm run lint
```
 
## Troubleshooting
| Problem | Fix |
| --- | --- |
| `REMINDER: backend/.env still needs a real DATABASE_URL` | Add the shared `DATABASE_URL` to `backend/.env` |
| Frontend loads but every request fails | Check the backend is running on port **5000** |
| No "Sign in with Google" button | Set `VITE_GOOGLE_CLIENT_ID` in `frontend/.env` and restart `npm run dev` |
| AI features show an error | Set `GEMINI_API_KEY` in `backend/.env` and restart the backend |
| Didn't receive a reset code by email | Without SMTP settings, look for the code in the backend terminal |
| `./setup.sh: Permission denied` | Run `chmod +x setup.sh run.sh` |
 