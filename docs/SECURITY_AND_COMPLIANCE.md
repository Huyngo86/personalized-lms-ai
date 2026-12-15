# Security & Legal Compliance Overview

## 1. Application Security Controls
- **No External OAuth / Email Coupling:** Accounts use `username + password` only, avoiding third-party email account compromise blast radius.
- **Password & Token Hygiene:** Salted `scrypt` key derivation (`hashlib.scrypt`), HMAC-SHA256 signed tokens with expiration, and per-IP/username brute-force rate limiting.
- **Safe Expression Evaluation:** The 2D math grapher uses a custom recursive-descent parser in TypeScript and the backend math grader uses `ast` + `fractions.Fraction` — `eval()` and `Function()` are strictly avoided.
- **Sandboxed Code Tracer:** The Informatics studio validates Python AST nodes and blocks dangerous imports/builtins before step-by-step tracing.
- **3-Layer AI Guardrails:** Intent classification + Socratic prompt framing + post-generation answer-leak auditor.

## 2. Copyright & Data Protection Compliance (Vietnam)
- **Vietnam IP Law Alignment:** Public curriculum packs provide concise original summaries and practice exercises aligned to GDPT 2018 — full textbooks or copyrighted university syllabi are never published.
- **Private Study Workspace:** University learners store personal study notes in a private workspace isolated from public sharing.
- **Community Attribution & Reporting:** Shared community resources require copyright confirmation, optional source citation, and expose copyright-violation reporting.
- **Official Digital Literacy Sources:** Digital safety modules reference official Vietnamese government initiatives (`binhdanhocvuso.gov.vn`, `khonggianmang.vn`, and Decree `13/2023/NĐ-CP`).
