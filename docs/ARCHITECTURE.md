# High-Level System Architecture

## 1. Design Principles
- **Zero-Cost Default Operation:** Core RAG retrieval, deterministic mastery scoring (`M1–M4`), SM-2 spaced repetition, math equivalence grading, and all 8 interactive subject studios operate without mandatory paid LLM API calls.
- **Low-Bandwidth & Offline Resilience:** Frontend studios use lazy code-splitting; `2G Lite` mode disables heavy animations/parallax; quiz attempts queue locally in `localStorage` and sync once connectivity returns.
- **Role-Filtered Workspace:** Single platform adapts navigation and capabilities across **Student**, **Teacher**, and **Parent** views.

## 2. Conceptual Data Model (ER Overview)

```mermaid
erDiagram
    LEARNER_PROFILE ||--o{ COURSE : owns
    COURSE ||--o{ SLIDE_PAGE : indexes
    COURSE ||--o{ QUIZ : generates
    QUIZ ||--o{ ATTEMPT : records
    ATTEMPT ||--o{ ERROR_NOTEBOOK : logs_mistakes
    CLASSROOM ||--o{ CLASSROOM_ASSIGNMENT : assigns
    CLASSROOM ||--o{ PARENT_FEED : publishes
    STUDY_ROADMAP ||--o{ ROADMAP_ITEM : schedules
```

## 3. Layered Overview
1. **Presentation Layer (React 19 + TypeScript + Tailwind CSS):**
   - `Style A` Pastel Notebook workspace with Focus Mode and Chalkboard/Pastel themes.
   - `Style B` 3-layer SVG/CSS parallax onboarding.
   - Client-side interactive simulations (`Canvas` 3D projection, `SVG` physics & math plotters, `window.getSelection()` PDF-style highlighting, Web Speech `TTS/STT`).
2. **API & Domain Layer (FastAPI + Modular Routers):**
   - **Identity & Access:** Stateless HMAC-SHA256 tokens paired with salted `scrypt` password hashes.
   - **Assessment & Diagnostic Engine:** 5-question-type pipeline + transparent 24-hour Error Notebook resolution rules.
   - **AI Socratic Pipeline:** Hybrid BM25 + deterministic hash-embedding retrieval with 3-layer input/prompt/output anti-leak guardrails.
   - **Classroom & Parent Sync:** Join-code classrooms (`VN-XXXX`), per-student progress & error-patching analytics, and real-time Parent Electronic Contact Book feed with RSVP.
3. **Persistence & Deployment:**
   - Relational SQLite store with automatic serverless `/tmp` adaptation on Vercel and persistent volume + ARM64 Docker Compose support for self-hosted Oracle Cloud VPS.
