# AI Resume Analyzer & Career Assistant

Premium SaaS for AI-powered resume analysis, ATS scoring, JD matching, and interview preparation.

**Stack:** FastAPI · MySQL · SQLAlchemy · JWT · Google Gemini · React · Vite · TypeScript · TailwindCSS · React Router · Axios · React Hook Form

---

## Project structure

```
ai-resume-analyzer/
├── backend/         FastAPI + MySQL + Gemini
│   ├── app/
│   │   ├── api/         REST route modules
│   │   ├── core/        security, deps, config
│   │   ├── models/      SQLAlchemy ORM models
│   │   ├── schemas/     Pydantic schemas
│   │   ├── services/    Gemini, parser, ATS scoring
│   │   ├── database.py
│   │   └── main.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/        React + Vite + TS + Tailwind
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── lib/
│   │   └── main.tsx
│   ├── package.json
│   └── .env.example
└── README.md
```

## Prerequisites

- Python 3.11+
- Node.js 20+
- MySQL 8+
- Google Gemini API key: <https://aistudio.google.com/app/apikey>

## Backend setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                # then edit DB creds + GEMINI_API_KEY + JWT_SECRET
# create the MySQL database first:
#   mysql -u root -p -e "CREATE DATABASE resume_ai CHARACTER SET utf8mb4;"
uvicorn app.main:app --reload --port 8000
```

Tables are auto-created on first run (SQLAlchemy `create_all`). Swap for Alembic in production.

Docs: http://localhost:8000/docs

## Frontend setup

```bash
cd frontend
npm install
cp .env.example .env                # VITE_API_URL=http://localhost:8000
npm run dev
```

Open http://localhost:5173

## Deployment

- **Frontend → Vercel**: connect the `frontend/` folder, set `VITE_API_URL` env var to your Render backend URL.
- **Backend → Render**: create a Web Service from the `backend/` folder, build command `pip install -r requirements.txt`, start command `uvicorn app.main:app --host 0.0.0.0 --port $PORT`. Add env vars from `.env.example`. Provision a MySQL add-on (PlanetScale, Railway, or Aiven) and set `DATABASE_URL`.

## Features

- JWT auth (register, login, forgot-password stub)
- Resume upload (PDF/DOCX), parsing to structured fields
- ATS scoring engine (keyword density, formatting, section coverage)
- Gemini-powered improvement suggestions
- Job Description matching (% match, missing skills)
- Career recommendation
- Interview question generation (HR, technical, behavioral, project)
- Admin dashboard (users, resumes, avg ATS, popular skills)
- Dark/light mode, responsive, professional Stratos design system

## License

MIT
