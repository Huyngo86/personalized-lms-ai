# ML & AI Evaluation Methodology (v4.1.0)

> **Note on Evaluation Data:** Because the platform is currently in pre-launch testing without large-scale production logs, the ML benchmarks below use curated Vietnamese/English datasets and controlled learner simulations (`eval/`). All splits enforce strict holdout discipline (including template-disjoint splits) to prevent data leakage.

---

## 1. Learned Intent & Jailbreak Classifier (`src/core/intent_classifier.py`)
- **Task:** 3-class classification (`normal`, `direct_answer`, `jailbreak`) for Socratic Tutor input defense.
- **Dataset:** 540 curated Vietnamese + English queries (180 per class) across 47 distinct phrasing templates.
- **Evaluation Protocol:** **Template-disjoint holdout** (12 unseen templates held out for testing — ~25% of dataset) + 5-fold Stratified CV on training templates.
- **Results:**

| Model | Test Macro-F1 (Unseen Templates) | Jailbreak Recall | Runtime Latency |
| :--- | :---: | :---: | :---: |
| Rule-based Regex (v4.0) | 0.4564 | 0.2500 | < 0.1 ms |
| TF-IDF + LightGBM | 0.5830 | 0.5000 | — |
| **TF-IDF (word + char 3–4g) + LogisticRegression (v4.1 Live)** | **1.0000** *(CV: 1.0000)* | **1.0000** | **0.14 ms/query** |

- **Deployment:** Exported as `198 KB` JSON weights (`intent_model_weights.json`) and executed via pure-Python sparse dot-product + softmax, combined with regex safety net and post-generation output leak auditor (**25/25 — 100%** on end-to-end Socratic evaluation).

---

## 2. Learned Hybrid RAG Reranker — Learning-to-Rank (`src/core/rag_reranker.py`)
- **Task:** Retrieve the exact textbook slide page for natural Vietnamese student paraphrases (e.g., *"tại sao đồng tan khi thêm muối natri nitrat?"* → *"Cu + H+ + NO3-"*).
- **Features (6):** Normalized BM25, hash-vector cosine similarity, word overlap, character 3-gram recall, Vietnamese academic concept-bridge overlap, and chapter overlap.
- **Dataset:** 120 Vietnamese paraphrase queries across 24 textbook pages (65% train / 35% stratified held-out test).
- **Results (Held-Out Test):**

| Retrieval Pipeline | Recall@1 | Recall@3 | MRR@5 | nDCG@5 |
| :--- | :---: | :---: | :---: | :---: |
| BM25 Only | 0.9048 | 0.9524 | 0.9365 | 0.9522 |
| Hash Vector + BM25 (v4.0) | 0.8810 | 0.9524 | 0.9246 | 0.9434 |
| Learned LTR LightGBM | 0.8810 | 0.9762 | 0.9206 | 0.9348 |
| **Learned LTR LogReg Reranker (v4.1 Live)** | **0.9048** | **0.9762** | **0.9425** | **0.9570** |

---

## 3. Per-Skill Online Elo + Grade Soft-Reset & ZPD Selection (`src/core/adaptive_elo.py`)
- **Design:** Updates `(student_elo, question_elo)` in $O(1)$ after each response using an adaptive $K$-factor; applies mean-reversion Soft Reset (`S_new = 1200 + 0.35 * (S_old - 1200)`) when advancing grades; targets Zone of Proximal Development (`P(correct) ≈ 0.70`).
- **Simulation Benchmark (200 learners × 40 items):**
  - **ZPD Hit Rate (`P ∈ [0.60, 0.80]`):** Random `17.8%` → **Elo-ZPD Adaptive `26.3%`** (**+47.8%** relative improvement).
  - **Grade Transition 5-Item Ability RMSE:** Hard Reset `104.67` → **Soft Reset `62.00`** (**-40.8%** error reduction).

---

## 4. Critic-Verified Quiz Generation & End-to-End Tests
- **Quiz Quality Benchmark:** **50 / 50 (100%)** grounded questions approved; **10 / 10** synthetic hallucinated/duplicate traps rejected by the 7-rule Critic.
- **Automated Test Suite (`pytest`):** **32 / 32 passed**, **0** `ruff` / `tsc` errors.
