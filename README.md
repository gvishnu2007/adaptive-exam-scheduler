# AI-Powered Adaptive Exam Scheduler: Personalized Study Planning and Time Optimization

A full-stack web application built with **FastAPI**, **SQLAlchemy (PostgreSQL / SQLite)**, **scikit-learn / NumPy**, and **React + Vite**.

## Core AI Modules
1. **Module 1: Student Performance Analysis** — Linear regression score forecasting, weakness classification, class average benchmarking, consistency score, and syllabus progress correlation.
2. **Module 2: Subject Priority Optimization** — Multi-factor priority engine (Weakness Deficit 40%, Exam Proximity 30%, Syllabus Gap 20%, Difficulty & Credits 10%) solving proportional weekly & daily study allocations.
3. **Module 3: Adaptive Study Schedule Generation** — Conflict-free personalized daily timetables with spaced repetition, exam-eve revision boosting, missed-session auto-rescheduling, and downloadable PDF study plans.

## 16 Relational Database Tables (`backend/schema.sql` & `backend/app/models.py`)
`users`, `teachers`, `students`, `parents`, `parent_student_relationships`, `classes`, `subjects`, `chapters`, `topics`, `study_materials`, `examination_schedules`, `student_marks`, `study_time_allocation`, `personalized_timetables`, `study_progress`, `ai_recommendations`.

## Security & Operations
- **Multi-Device JWT Authentication** (`PBKDF2-HMAC-SHA256` passwords + Bearer JWT tokens).
- **Role-Based Access Control** (`admin`, `teacher`, `student`, `parent`).
- **Secure PDF Vault**: `.pdf` extension, `%PDF-` magic-byte verification, max upload size enforcement, UUID filenames, SHA-256 checksums, and authorized download/preview.
- **Database Backups**: On-demand Admin UI/API backup + CLI script `backend/scripts/backup_db.py`.
- **Environment-Based Secrets**: Configured via `.env` (`SECRET_KEY`, `DATABASE_URL`, `CORS_ORIGINS`, `PUBLIC_BASE_URL`).

## Local / Cloud Deployment
### 1. Docker Compose (PostgreSQL + Full-Stack App)
```bash
docker compose up --build -d
```

### 2. Cloud PaaS (Render / Railway / Fly.io)
- Connect this folder to **Render** (`render.yaml` included) or **Railway** (`railway.toml` included).
- Set `DATABASE_URL` to a managed PostgreSQL instance (Supabase, Neon, Render Postgres, or Railway Postgres) and `SECRET_KEY` to a strong random string.
- Set `CORS_ORIGINS=*` (or your frontend origin). The container serves both the React SPA and FastAPI `/api/*` on a single public HTTPS URL.

## Demo Accounts (Seeded Automatically)
| Role | Email | Password |
|---|---|---|
| Student | `student@adaptiveprep.ai` | `Student@123` |
| Teacher | `teacher@adaptiveprep.ai` | `Teacher@123` |
| Parent | `parent@adaptiveprep.ai` | `Parent@123` |
| Admin | `admin@adaptiveprep.ai` | `Admin@123` |
