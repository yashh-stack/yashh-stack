<div align="center">

# Yash Sharma — Systems & AI/ML Engineer
### Deterministic Systems · Verifiable Telemetry · Relentless Momentum

[![Live Portfolio](https://img.shields.io/badge/Portfolio-yashsharma01.vercel.app-c9ff5a?style=for-the-badge&logo=vercel&logoColor=black)](https://yashsharma01.vercel.app)
[![GitHub Repos](https://img.shields.io/badge/GitHub-yashh--stack-101218?style=for-the-badge&logo=github)](https://github.com/yashh-stack)
[![PyPI video-mcp](https://img.shields.io/badge/PyPI-video--mcp-3775A9?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/video-mcp/)
[![Google Cloud Run](https://img.shields.io/badge/Cloud%20Run-Live%20Engines-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://traceops-ai-engine-5l2wymqnga-el.a.run.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yash-sharma-ai/)

<p align="center">
  <b>Architecting deterministic runtimes for autonomous AI systems, incident intelligence, and citation-gated retrieval pipelines.</b><br>
  Built from strict operational constraints backwards · Shipped with bounded latency and empirical proof.
</p>

</div>

---

## ⚡ Verified Systems Telemetry

| Metric / Boundary | Target System | Engineering Verification | Status |
|---|---|---|---|
| **`< 15ms` CPU Hot-Path** | **[TraceOps AI Engine](https://github.com/yashh-stack/traceops-ai)** | Deterministic non-autoregressive circuit breaker on Cloud Run | ![Live](https://img.shields.io/badge/Live-Production-brightgreen) |
| **`-74%` Token Burn** | **[TraceOps SRE Engine](https://github.com/yashh-stack/traceops-sre-engine)** | Span suppression filter eliminates downstream LLM context saturation | ![Verified](https://img.shields.io/badge/Verified-AI%20Builder%20Cup-blue) |
| **`100%` Citation Gating** | **[TraceRAG Platform](https://github.com/yashh-stack/trace-rag)** | Grounded chunk validation with strict `no_answer` fallbacks | ![Live](https://img.shields.io/badge/Live-Vercel-success) |
| **`22 / 22` Tests Passing** | **[CaseOps Escalation](https://github.com/yashh-stack/caseops-escalation-system)** | SHA-256 evidence chain, DPDP PII redactor & RBI Ombudsman SLA engine | ![Verified](https://img.shields.io/badge/Statutory-DPDP%20%7C%20RBI-orange) |
| **`Published PyPI Engine`** | **[video-mcp](https://pypi.org/project/video-mcp/)** | Native Model Context Protocol server orchestrating Kling AI, ElevenLabs, Hailuo, Veo | ![PyPI](https://img.shields.io/pypi/v/video-mcp?color=blue) |
| **`Solo Finalist`** | **[RedRob Ranker](https://github.com/yashh-stack/redrob-ranker)** | India Runs 2026 (Redrob AI × Hack2Skill Track 1 Data & AI Challenge) | ![Award](https://img.shields.io/badge/Honor-Solo%20Finalist-yellow) |
| **`Stage 2 National Proto`** | **[AeroBaori OS](https://huggingface.co/spaces/Yashsh101/baori-parasol)** | DTU SEVA First 2026 (`REG-004-OP`) & Google Fund My Crazy 2.0 Top 50 | ![Space](https://img.shields.io/badge/HuggingFace-ZeroGPU-purple) |

---

## 🏗️ Core Architecture Topology

```mermaid
flowchart LR
    subgraph Observability ["1. Autonomous SRE & Telemetry"]
        OT["OpenTelemetry Span Waterfall"] --> JG["Tier-1 Jev Telemetry Guard"]
        JG -->|"Suppressed (<15ms)"| S200["HTTP 200 / Suppressed 74% Token Burn"]
        JG -->|"Anomaly Breached"| GPRO["Tier-2 Gemini 1.5 Pro Multimodal RCA"]
        GPRO --> FS[("Cloud Firestore & Vector Runbooks")]
    end

    subgraph Retrieval ["2. Citation-Gated Hybrid RAG"]
        UQ["User Query / Ingestion"] --> HYB["BM25 + pgvector Hybrid Search"]
        HYB --> RRF["Reciprocal Rank Fusion"]
        RRF --> CE["Cross-Encoder Neural Reranker"]
        CE --> CG{"Citation Gate & ACL Filter"}
        CG -->|"Valid Grounding"| ANS["Verified Answer [S1, S2]"]
        CG -->|"Uncertain Evidence"| NOG["Deterministic no_answer State"]
    end

    subgraph Agentic ["3. Agentic MCP & Media"]
        AGT["Claude / Gemini Agent"] --> FMCP["FastMCP video-mcp Server"]
        FMCP --> CC["Persistent Checkpoint Cache"]
        CC --> MOD["Kling AI / ElevenLabs / Hailuo / Veo"]
        MOD --> VID["Autonomous 9:16 Composite Video"]
    end
```

---

## 🚀 Flagship Systems & Production Repositories

### 1. [TraceOps AI Engine](https://github.com/yashh-stack/traceops-ai)
> **Deterministic Agent Circuit-Breaker (<15ms CPU hot-path) & Async Gemini Runtime Evals Engine**
* Built for **Google DeepMind x Cloud Startup Buildathon India 2026**.
* Sub-15ms non-autoregressive guard protecting production agents against infinite loops, runaway tool calling, and toxic prompt injections.
* **Stack:** `Python` · `FastAPI` · `OpenTelemetry` · `Gemini API` · `Google Cloud Run`
* **Live Deployment:** [traceops-ai-engine-5l2wymqnga-el.a.run.app](https://traceops-ai-engine-5l2wymqnga-el.a.run.app)

### 2. [TraceOps SRE Engine](https://github.com/yashh-stack/traceops-sre-engine)
> **Autonomous Multimodal SRE & Incident Intelligence Engine on Google Cloud Run**
* Official submission for **Google Cloud AI Builder Cup 2026** (Enterprise Productivity Track).
* Dual-engine reliability: suppresses 74% of healthy telemetry noise, escalating verified incidents to Gemini 1.5 Pro for automated runbook correlation.
* **Stack:** `FastAPI` · `Gemini 1.5 Pro` · `Cloud Trace` · `Cloud Firestore` · `Cloud Run`
* **Live Endpoint:** [traceops-sre-engine-5l2wymqnga-uc.a.run.app/docs](https://traceops-sre-engine-5l2wymqnga-uc.a.run.app/docs)

### 3. [CaseOps Escalation System](https://github.com/yashh-stack/caseops-escalation-system)
> **Evidence-Grounded Statutory Escalation Platform for Digital Financial Fraud in India**
* Resolves the 1.1M Indian cyber fraud reporting crisis: SHA-256 evidence chain verification, DPDP Act 2023 compliant PII redactor (Aadhaar, PAN, Card, UPI), 30-day RBI Ombudsman statutory SLA tracker, and session-proof dossier builder.
* **Verification:** 22/22 unit and cryptographic integrity tests passing.
* **Stack:** `TypeScript` · `PostgreSQL / Supabase RLS` · `Node.js` · `Vite`

### 4. [video-mcp](https://github.com/yashh-stack/video-mcp) — Published on PyPI
> **Native Model Context Protocol Server Orchestrating Short-Form Video Engines**
* Published package enabling Claude Desktop and Gemini CLI agents to script, voice, animate, and composite vertical reels in a single prompt.
* **Stack:** `Python` · `FastMCP` · `PyPI` · `ElevenLabs` · `Kling AI` · `Google Veo`
* **Distribution:** [pypi.org/project/video-mcp](https://pypi.org/project/video-mcp/)

### 5. [TraceRAG Platform](https://github.com/yashh-stack/trace-rag)
> **Production Citation-Gated RAG Platform with Golden-QA Evaluation Gates**
* Hybrid search (BM25 + pgvector), reciprocal rank fusion, document ACL access control, and strict citation gating preventing LLM hallucination.
* **Live Deployment:** [trace-rag-system.vercel.app](https://trace-rag-system-yashsh101s-projects.vercel.app)
* **Stack:** `FastAPI` · `Next.js App Router` · `PostgreSQL` · `pgvector` · `BM25`

### 6. [RedRob Ranker](https://github.com/yashh-stack/redrob-ranker)
> **Deterministic Candidate Discovery Engine — Solo Finalist, India Runs 2026**
* Offline ranking pipeline combining structured attribute parsing, sparse BM25 indexing, dense vector similarity, and cross-encoder neural reranking.
* **Stack:** `Python` · `Sentence-Transformers` · `Cross-Encoder` · `BM25` · `FastAPI`

---

## 🏆 Verified Milestones & Honors

* **Google Startup Buildathon (Nov 2026):** Built TraceOps AI Engine, a deterministic sub-15ms non-autoregressive CPU circuit-breaker for LLM runtimes (Google DeepMind x Cloud India 2026).
* **Google Cloud AI Builder Cup 2026 (Oct 2026):** Official Submission for TraceOps Multimodal SRE Engine (Enterprise Productivity Track) on Cloud Run.
* **Unstop x LinkedIn Get Unstoppable (Oct 2026):** Active Ranked Competitor recognized nationwide for continuous high-velocity engineering and autonomous system delivery.
* **DTU SEVA First Innovation Challenge (Sep 2026):** Stage 2 National Prototype (`REG-004-OP`) for AeroBaori OS microclimate canopy.
* **India Runs 2026 (Sep 2026):** Solo Finalist · Redrob AI × Hack2Skill Track 1 Data & AI Challenge.
* **Google Fund My Crazy 2.0 (Sep 2026):** Top 50 National Recognition for AeroBaori OS climate tech.
* **Google Gen AI Exchange:** Top National Submission for AI Trip Planner (Gemini orchestration + RAG).
* **PyPI Package Author:** Published production package `video-mcp`.
* **Handshake AI Fellow (Sep 2026–Present):** Benchmark and evaluation task designer for frontier lab partners.
* **Academic Foundation:** MCA in Computer Science, 7.7 CGPA (2024–26, RTU) · BCA in Computer Science, 7.0 CGPA (2020–23, Singhania University).

---

## 🛠️ Production Stack

```text
Languages & Frameworks : Python · TypeScript · JavaScript · FastAPI · Next.js · React
Reliability & Ops       : OpenTelemetry · Google Cloud Run · Docker · PostgreSQL / pgvector · Firestore
AI & Retrieval          : Gemini 1.5 Pro · FastMCP · Sentence-Transformers · BM25 · FAISS · Chroma · LangGraph
Classical ML & Testing  : scikit-learn · XGBoost · Pandas · NumPy · Pytest · Vitest · GitHub Actions
```

---

<div align="center">
  <p><b>Interested in high-signal collaborations, autonomous AI engineering, or freelance advisory?</b></p>
  <a href="mailto:syash2297@gmail.com">syash2297@gmail.com</a> · <a href="https://yashsharma01.vercel.app">Portfolio</a> · <a href="https://www.linkedin.com/in/yash-sharma-ai/">LinkedIn</a>
</div>
