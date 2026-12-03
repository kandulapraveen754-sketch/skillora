# CareerPilot AI

**Tagline:** *Your Personal AI Career Development Companion.*  
**Slogan:** *Discover your path. Develop your skills. Achieve your career.*

---

## 1. Project Introduction

**CareerPilot AI** is a full-stack AI-powered career development platform built to guide university and early-career technology students from career confusion to a structured, measurable professional growth journey.

Instead of generic static advice, CareerPilot AI combines a persistent SQLite **AI Career Twin**, local LLM intelligence via **Ollama (`qwen3:4b`)**, transparent rule-based fallbacks, interactive visualizations, adaptive roadmaps, and an integrated **Hackathon Self-Evaluation System**.

---

## 2. Problem Statement

Students frequently struggle to:
- Identify which technology career best aligns with their education, skills, and interests.
- Measure their actual proficiency and pinpoint critical skill gaps.
- Follow a realistic, structured learning roadmap that adapts when life or difficult topics slow them down.
- Select practical portfolio projects and practice technical interviews with constructive feedback.

---

## 3. Proposed Solution

CareerPilot AI unifies assessment, discovery, planning, portfolio execution, and mentorship in one dark-navy SaaS application:
1. **Smart Student Profile & Onboarding** — Captures academic background, skills, interests, learning style, and weekly study capacity in SQLite.
2. **AI Career Discovery** — Evaluates profile fit across 6+ tech careers (AI/ML Engineer, Data Scientist, Full Stack Developer, Software Engineer, Cybersecurity Analyst, Cloud Engineer), compares paths, and sets a target career.
3. **Intelligent Skill Analyzer & Skill Gap Analysis** — Generates 5-question MCQ diagnostics, scores proficiency, detects topic weaknesses, and visualizes skill gaps against role benchmarks.
4. **AI Roadmap Generator & PDF Export** — Creates weekly/monthly learning plans with persistent task tracking and downloadable PDF roadmaps.
5. **Smart Project Finder & Portfolio Intelligence** — Recommends Beginner, Intermediate, and Advanced projects with step-by-step tracking and portfolio scoring.
6. **Career Progress Dashboard** — Tracks task completion, milestones, XP, streaks, achievements, and chronological timeline.

---

## 4. Six Signature AI Innovations

1. **AI Career Twin** — Continuously synchronized student career snapshot aggregating skills, assessments, projects, roadmap progress, and AI synthesis.
2. **Self-Adaptive Roadmap** — Detects overdue tasks and repeated assessment struggles, reprioritizes pending work, injects targeted revision sprints, and explains every change.
3. **What-If Career Simulator** — Lets students compare two career paths and adjust weekly study hours to simulate learning durations (explicitly labeled as educational pacing simulations, never job/salary guarantees).
4. **Skill Dependency Graph** — Interactive layered prerequisite tree (e.g., `Python -> Data Analysis -> Machine Learning -> Deep Learning`) highlighting completed, in-progress, missing, and next-unlocked skills.
5. **AI Mock Interviewer** — Generates role-specific questions, evaluates written answers, provides per-question strengths/improvements, and persists session history.
6. **Explainable Career Readiness Predictor** — Computes a transparent 0–100 score from Skills (30%), Assessments (20%), Projects (20%), Roadmap Execution (20%), and Mock Interviews (10%) with full formula explanations.

---

## 5. Additional Supporting Features

- **Weakness Detector** (integrated into Skill Analyzer & Skill Gap Analysis)
- **Daily AI Career Missions** (daily XP quests tied to student gaps)
- **Learning Streaks & Achievements** (8 milestone badges unlocked from real DB activity)
- **Career Growth Timeline** (chronological XP & activity log)
- **Portfolio Intelligence** (difficulty balance & repo-link scoring)
- **Opportunity Matcher** (clearly labeled *sample* internships, fellowships, and hackathons — never fabricated live job openings)
- **Smart Resource Recommender** (curated sample study tracks + AI study tips)
- **AI Career Mentor** (conversational coach backed by live Career Twin context)
- **Hackathon Evaluation System** (automated verification + official weighted category scoring + PDF export)

---

## 6. Technology Stack

- **Frontend:** React 18, Vite, JavaScript, Tailwind CSS, React Router v6, Lucide React, Recharts
- **Backend:** Python 3.12, FastAPI, Pydantic, SQLAlchemy 2.0
- **Database:** SQLite (`backend/careerpilot.db`, auto-initialized on startup)
- **AI Engine:** Local Ollama HTTP API (`OLLAMA_BASE_URL=http://localhost:11434`, `OLLAMA_MODEL=qwen3:4b`) with deterministic rule-based fallback and honest `ai_source` attribution (`ollama_qwen3` vs `rule_based_fallback`)
- **Testing:** `pytest` + FastAPI `TestClient`, FastAPI Swagger UI (`/docs`), `vite build`

---

## 7. Architecture & Folder Structure

```text
learnmate-ai/
├── backend/
│   ├── app/
│   │   ├── routes/          # 20 modular FastAPI routers
│   │   ├── services/        # ai_service.py, twin_service.py, auth_service.py, pdf_service.py, domain_data.py
│   │   ├── config.py        # Environment configuration
│   │   ├── database.py      # SQLAlchemy engine & session setup
│   │   └── models.py        # 19 SQLite ORM models
│   ├── tests/
│   │   └── test_careerpilot.py
│   ├── main.py              # FastAPI entrypoint
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/      # Shared UI primitives & badges
│   │   ├── hooks/           # Auth & AI status context
│   │   ├── layouts/         # Responsive dark-navy sidebar layout
│   │   ├── pages/           # All 22 application pages
│   │   ├── services/        # Typed API client & PDF download helper
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── .gitignore
└── README.md
```

---

## 8. Setup & Run Instructions (Windows PowerShell)

### Prerequisites
- Python 3.12+
- Node.js 20+ and npm
- [Ollama](https://ollama.com/) installed locally

### Step 1: Configure Ollama (`qwen3:4b`)
```powershell
ollama pull qwen3:4b
ollama serve
```
*(If Ollama is offline, CareerPilot AI transparently switches to deterministic rule-based fallbacks and labels responses accordingly.)*

### Step 2: Backend Setup & Run
```powershell
cd backend
copy .env.example .env
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```
Backend runs at `http://localhost:8000` (Swagger UI at `http://localhost:8000/docs`).

### Step 3: Frontend Setup & Run
Open a second PowerShell terminal:
```powershell
cd frontend
copy .env.example .env
npm install
npm run dev
```
Frontend runs at `http://localhost:5173`.

---

## 9. API Documentation

Interactive OpenAPI / Swagger documentation is automatically served at:
- `http://localhost:8000/docs`
- `http://localhost:8000/redoc`

Key route groups:
- `/health`, `/api/ai/status`, `/api/ai/retry`
- `/api/auth/register`, `/api/auth/login`, `/api/auth/demo`, `/api/auth/me`
- `/api/profiles`, `/api/careers/*`, `/api/skills`, `/api/assessments/*`, `/api/skill-gaps`
- `/api/roadmaps/*`, `/api/projects/*`, `/api/progress`, `/api/achievements`
- `/api/career-twin/*`, `/api/simulator/run`, `/api/skill-graph`
- `/api/interviews/*`, `/api/missions/*`, `/api/opportunities`, `/api/resources`, `/api/mentor/*`
- `/api/evaluation/run`, `/api/evaluation/latest`, `/api/evaluation/{id}/pdf`

---

## 10. Testing Instructions

### Automated Backend Tests
```powershell
cd backend
.\venv\Scripts\python.exe -m pytest tests/test_careerpilot.py -v
```

### Frontend Production Build Verification
```powershell
cd frontend
npm run build
```

---

## 11. AI Tools, APIs & Models Used

- **Local LLM:** `qwen3:4b` served via local **Ollama HTTP API** (`/api/chat`, `/api/version`, `/api/tags`).
- **No paid external LLM APIs** are required.
- Built with **Antigravity**, **FastAPI**, **SQLAlchemy**, **React**, **Tailwind CSS**, **Recharts**, and **Lucide React**.

---

## 12. Screenshots

*(Add screenshots of your running Dashboard, Career Twin, Skill Graph, Roadmap, and Hackathon Evaluation pages here before submission.)*

---

## 13. Working Demonstration Recording

- **Google Drive Demo Recording Link:** `[ADD_YOUR_GOOGLE_DRIVE_DEMO_LINK_HERE]`
  *(Upload your 3–5 minute walkthrough recording to Google Drive, set sharing to "Anyone with the link can view", and paste the URL above. The Hackathon Evaluation page automatically checks this section for a valid link.)*

---

## 14. Future Improvements

- GitHub OAuth & live repository commit analyzer for automatic Portfolio Intelligence updates.
- Richer multi-student mentor cohort mode and exportable resume builder.
- Voice-based mock interview mode using Web Speech API.
