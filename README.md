# K P Abhishek Sri Saai

**AI Engineer — LLM systems, RAG & full-stack AI products** · Bengaluru, India

Final-year B.Tech Electronics & Computer Engineering student at VIT Chennai (graduating May 2027). I build production-style AI applications end to end: async FastAPI + React services over SQL and vector databases, with Docker/CI deploys, pytest evaluation gates, and human-review safeguards. Available immediately for internships; seeking full-time AI/software engineering roles from May 2027.

## Featured projects

### [Capital Screener](https://github.com/abhisheksrisaai/capital-screener) — private-markets deal screening & RAG
[Live demo](https://capital-screener-emp27.vercel.app/) · FastAPI · React · SQLite · Qdrant · Groq LLMs · pytest · Docker

Full-stack platform screening 18 BSE-listed SMEs with an explainable 40/30/30 growth-scale-risk engine, KPI dashboards, and cited RAG Q&A over 943 pages of real annual reports (1,259 chunks). Weekday GitHub Actions ingestion runs unattended (~4.5 min/run). A 30-question citation eval gated in CI scored 15/15 on generated filing summaries but 3/15 on real annual reports — the failure analysis behind the next fix: SQL-first answers for numerical questions.

### [ContractGuard](https://github.com/abhisheksrisaai/contractguard) — AI contract risk analysis
[Live demo](https://contractguard-beryl.vercel.app) · FastAPI · React · Groq LLMs · RAG · Qdrant · WeasyPrint

Clause-level contract risk analyzer with dual-parser PDF ingestion (PyMuPDF + pdfplumber), RAG over a curated fair-clause library, cited Q&A, and PDF reports in ~45 seconds per contract. Measured on 30 hand-labeled clauses: 1.00 high-risk recall against a ≥0.85 gate, with human-review flags below 60% confidence.

### [AutoHeal QA](https://github.com/abhisheksrisaai/autoheal-qa) — multi-agent self-healing tests
TypeScript · Playwright · multi-agent LLM orchestration

A 3-agent (Planner / Executor / Healer) framework that repairs broken Playwright locators from live DOM snapshots: 38/48 strict recoveries vs 0/48 baseline on a 48-run matrix, with A/B evaluation across three LLM providers (latency, confidence, cost) and heal-depth caps in CI.

### [Job-alert-bot](https://github.com/abhisheksrisaai/Job-alert-bot) — automated job alerts
Python · Groq ranking · Telegram digest

Personal automation in daily use: fetches openings from multiple sources, ranks them with an LLM against fixed eligibility rules, and delivers a deduplicated digest.

## Research

Co-authored **[Resource-Efficient Transformer Architecture (arXiv:2501.00042)](https://arxiv.org/abs/2501.00042)** — 52% memory reduction and 33% faster execution via embedding halving, parameter pruning, and quantization, benchmarked against MobileBERT and DistilBERT.

## Experience

**Software Development Intern — Procify Innovations** (May–Jun 2026): shipped an internal transport-request application on an in-house low-code platform from design to deployment; built 25+ Playwright E2E tests and Python validation scripts across two Agile sprints with root-cause reporting; worked through Git/Bitbucket reviews and CI/CD with AI-assisted tooling, critically validated.

## Technical stack

- **Languages:** Python, Java, JavaScript, TypeScript
- **AI / LLM:** RAG, LLM agents (LangChain/LangGraph patterns), embeddings & vector search, prompt engineering, tool calling, LLM evaluation
- **Backend & data:** FastAPI, REST APIs, React, PostgreSQL, SQLite, Qdrant, PyTorch, scikit-learn, pandas, NumPy
- **DevOps & testing:** Docker, GitHub Actions, pytest, Playwright, Git/Bitbucket, Render, Vercel

## Connect

[Portfolio](https://abhisheksrisaai.github.io/) · [LinkedIn](https://www.linkedin.com/in/abhisheksrisaai) · [Email](mailto:abhishek.srisaai@gmail.com)
