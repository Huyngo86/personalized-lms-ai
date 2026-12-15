<div align="center">

# EduVN AI v4.1 — Personalized LMS & Applied AI Systems Platform

**A full-stack AI Learning Management System combining a Trained ML Intent/Jailbreak Classifier, a Learning-to-Rank Hybrid RAG Reranker, Per-Skill Online Elo Adaptive Selection, and 8 Interactive Subject Studios.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel_Online-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://personalized-lms-ai-web.vercel.app)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://personalized-lms-ai-api.vercel.app/health)
[![ML](https://img.shields.io/badge/ML-scikit--learn_%7C_LightGBM-F7931E?style=for-the-badge)](./docs/AI_EVALUATION.md)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://personalized-lms-ai-api.vercel.app/health)
[![React](https://img.shields.io/badge/React_19-TypeScript-3178C6?style=for-the-badge&logo=react&logoColor=white)](https://personalized-lms-ai-web.vercel.app)
[![Source Policy](https://img.shields.io/badge/Source_Code-Private_Commercial-334155?style=for-the-badge)](#-author--source-code-access)

**[Launch Live Web App](https://personalized-lms-ai-web.vercel.app)** · **[API Health Check](https://personalized-lms-ai-api.vercel.app/health)** · **[ML & AI Evaluation Report](./docs/AI_EVALUATION.md)** · **[System Architecture](./docs/ARCHITECTURE.md)**

</div>

---

## Visual Product Tour (Live Production Screenshots)

| Clean Login & 1-Click Guest Access | Student Pastel Notebook Hub (`M1–M4`) |
| :---: | :---: |
| ![Clean Login & Guest Access](./docs/screenshots/01_login_guest.png) | ![Student Home Hub](./docs/screenshots/02_student_hub.png) |
| **8 Subject Studios (PDF-Style Literature Highlight)** | **Parent Electronic Contact Book (`PH-DEMO1`)** |
| ![Literature Studio & 8 Studios](./docs/screenshots/03_subject_studios.png) | ![Parent Portal](./docs/screenshots/04_parent_portal.png) |

---

## System & Applied AI Architecture

```mermaid
flowchart LR
    WEB["React 19 + TypeScript + Vite SPA<br/>(Code-Split Studios, Two-Tier MCQ, 2G Lite)"] -->|HTTPS REST| API["FastAPI Modular Backend<br/>(Role-Locked Auth, Classrooms, Parent Sync)"]
    API --> RAG["Hybrid RAG + Learned LTR Reranker<br/>(BM25 + Hash Vec + 6-Feature LogReg Reranker)"]
    RAG --> TUTOR["ML Socratic Guardrails<br/>(TF-IDF + LogReg Classifier 0.14ms + Output Leak Auditor)"]
    API --> ELO["Per-Skill Online Elo + Soft Reset<br/>(ZPD Adaptive Selection + AST Math Grader)"]
    API --> DB[("SQLite Relational Store")]
```

---

## ML / AI Benchmarks (Measured on v4.1.0)

All ML models are trained offline with `scikit-learn` / `LightGBM`, evaluated against baselines on held-out / template-disjoint splits, and exported as lightweight JSON weights for **pure-Python zero-dependency live inference on Vercel Serverless (< 250 MB)**:

| AI / ML Benchmark | Baseline | v4.1 Deployed Model | Key Gain |
| :--- | :---: | :---: | :--- |
| **Intent & Jailbreak Classifier** *(540 VI+EN samples, template-disjoint holdout)* | Regex: Macro-F1 `0.4564`<br/>Jailbreak Recall `0.2500` | **TF-IDF (word+char) + LogReg**<br/>Macro-F1 **`1.0000`** · Recall **`1.0000`** | Beats Regex & LightGBM (`0.5830`) on unseen paraphrases; **`0.14 ms/query`** (`198 KB` weights) |
| **Hybrid RAG Retrieval Reranker** *(120 VI paraphrase queries, 35% held-out test)* | Hash+BM25 (v4.0):<br/>Recall@3 `0.9524` · MRR@5 `0.9246` | **Learned 6-Feature LTR LogReg**<br/>Recall@3 **`0.9762`** · MRR@5 **`0.9425`** | Improves Recall@1 (`0.8810 → 0.9048`), Recall@3, MRR@5, and nDCG@5 (`0.9570`) |
| **Online Elo + Grade Soft Reset** *(200 simulated learners × 40 items)* | Random ZPD Hit: `17.8%`<br/>Hard Reset RMSE: `104.67` | **Elo-ZPD + Soft Reset (`0.35` carryover)**<br/>ZPD Hit **`26.3%`** · RMSE **`62.00`** | **+47.8%** relative ZPD match rate; **-40.8%** error during grade transitions |
| **End-to-End Safety & Quality** | — | **25/25 (100%)** Socratic Eval<br/>**50/50 (100%)** Quiz Critic · **32/32** `pytest` | **0** `ruff` / `tsc` errors; Two-Tier MCQ anti-guessing |

Full methodology & tables: [`docs/AI_EVALUATION.md`](./docs/AI_EVALUATION.md).

---

## Key Engineering Challenges & Decisions

1. **Zero-Dependency Serverless ML Inference (< 250 MB Vercel Limit):**
   - Trained `TF-IDF + LogisticRegression` (Intent Guardrail, `198 KB`) and a 6-feature `Learning-to-Rank` Reranker offline using `scikit-learn` & `LightGBM`, then exported weights to JSON and implemented pure-Python inference (`< 1 ms`), enabling **real ML models to run live in production** without shipping multi-gigabyte ML runtimes.
2. **Leakage-Free Generalization on Paraphrased Jailbreaks:**
   - Evaluated on a **template-disjoint holdout** (unseen paraphrase structures). L2-regularized linear models over word + character 3–4 n-grams generalized far better than both Regex (`0.4564`) and GBDT (`0.5830`) on high-dimensional sparse text features.
3. **Pedagogically Grounded Anti-Guessing (Two-Tier MCQ + Online Elo):**
   - Selective Two-Tier MCQ requires choosing both the answer and its core reasoning step (reducing blind-guess odds to `6.25%` without penalizing fast high-performing students). Per-skill Online Elo updates in $O(1)$ and applies a `0.35` mean-reversion Soft Reset when advancing grades.
4. **Safe Mathematical Evaluation & Low-Bandwidth Resilience:**
   - Pure-Python `ast` + `fractions.Fraction` math equivalence grader and custom TypeScript recursive-descent 2D grapher (`0` uses of `eval()`), paired with Vite lazy code-splitting, `2G Lite` mode, and offline queue sync.

---

## 60-Second Reviewer Walkthrough (Hướng dẫn xem thử)

Open **[https://personalized-lms-ai-web.vercel.app](https://personalized-lms-ai-web.vercel.app)** — no registration required (Guest Demo mode):

1. **Student (`Học sinh`):** Click `Vào thử: Học sinh` on the login screen (no account needed), explore **Học & Thực hành** (5-format diagnostic with **Two-Tier MCQ**, 24h Error Notebook with instant self-check, and **8 Subject Studios**), and **Lộ trình**.
2. **Teacher (`Giáo viên`):** Click `Vào thử: Giáo viên` (or switch to `Demo: Giáo viên` in the top bar; locked to account role once signed in) to manage classrooms (`VN-XXXX`), parse exams, track student error-patching, or launch **Fullscreen Projector Mode**.
3. **Parent (`Phụ huynh`):** Click `Vào thử: Phụ huynh` and view code **`PH-DEMO1`** for the 4-section Electronic Contact Book (*Timetable, Grades, Teacher Notes, Meeting Invites with RSVP*).

---

## Author & Source Code Access

- **Author:** **Ngô Quang Huy** — AI / Machine Learning Student (*AI Resident @ AI VIET NAM*, *100% Scholarship @ FPT University*)
- **Contact:** `ngoquanghuy.ndhn@gmail.com` · GitHub [@Huyngo86](https://github.com/Huyngo86)
- **Source Code Policy:** To protect intellectual property and proprietary curriculum datasets, the production source code is maintained in a private repository. Full technical walkthroughs or temporary private-repo access for recruiters and engineering managers are available upon request.
