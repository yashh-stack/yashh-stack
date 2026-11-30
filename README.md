<div align="center">

# Yash Sharma
### AI/ML & Distributed Systems Engineer · TraceOps AI

[![Portfolio](https://img.shields.io/badge/Portfolio-yashsharma01.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white&labelColor=09090B)](https://yashsharma01.vercel.app)
[![y-stack](https://img.shields.io/badge/y--stack-v1.0.0-3B82F6?style=for-the-badge&logo=github&logoColor=white&labelColor=09090B)](https://github.com/yashh-stack/y-stack)
[![PyPI](https://img.shields.io/badge/PyPI-video--mcp-3B82F6?style=for-the-badge&logo=pypi&logoColor=white&labelColor=09090B)](https://pypi.org/project/video-mcp/)
[![Cloud Run](https://img.shields.io/badge/Cloud%20Run-Deployed%20Engines-10B981?style=for-the-badge&logo=googlecloud&logoColor=white&labelColor=09090B)](https://traceops-ai-engine-5l2wymqnga-el.a.run.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yash%20Sharma-3B82F6?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=09090B)](https://www.linkedin.com/in/yash-sharma-ai/)

<p align="center">
  <b>Architecting deterministic runtime circuit-breakers for multi-agent systems, citation-gated hybrid retrieval, and verifiable evaluation harnesses.</b><br>
  Built from strict operational constraints backwards · Shipped with sub-15ms latency budgets and empirical proof.
</p>

</div>

---

## ⚡ Verified Systems Telemetry & Benchmarks

| Metric / Boundary | Target System | Engineering Verification | Status |
| :--- | :--- | :--- | :---: |
| **`< 15ms` CPU Hot-Path** | **[TraceOps AI Engine](https://github.com/yashh-stack/traceops-ai)** | `7.11 ms` p95 CPU latency; `<0.35 ms` Tier-1 loop interception vs. `152 ms` GPU SLM baseline | ![Live](https://img.shields.io/badge/Live-Production-10B981?style=flat-square&labelColor=09090B) |
| **`71.8s` vs `300s` SLA** | **[Redrob Ranker](https://github.com/yashh-stack/redrob-ranker)** | 100k JSONL candidates ranked in `71.8s` with `1.85 GB` RSS ceiling (Solo Finalist, India Runs 2026) | ![Finalist](https://img.shields.io/badge/Solo-Finalist-3B82F6?style=flat-square&labelColor=09090B) |
| **`-16.0°C` Modeled $T_{mrt}$** | **[AeroBaori OS](https://huggingface.co/spaces/Yashsh101/baori-parasol)** | Baori thermodynamic energy solver with SHT31 Stull wet-bulb gating (SEVA First '26 & Google Top 50) | ![National](https://img.shields.io/badge/National-Prototype-10B981?style=flat-square&labelColor=09090B) |
| **`93%+` Macro F1** | **[Customer Inquiry NLP](https://github.com/yashh-stack/customer-inquiry-classifier)** | 7-class calibrated support-ticket classifier with automated confidence queue routing | ![Live](https://img.shields.io/badge/Production-Calibrated-10B981?style=flat-square&labelColor=09090B) |
| **`100%` Citation Gating** | **[TraceRAG Platform](https://github.com/yashh-stack/trace-rag)** | Hybrid BM25 + pgvector (HNSW) retrieval with ACL filtering and strict `no_answer` fallback | ![Live](https://img.shields.io/badge/Verified-Citation--Gated-3B82F6?style=flat-square&labelColor=09090B) |
| **`Published PyPI Engine`** | **[video-mcp](https://pypi.org/project/video-mcp/)** | Native Model Context Protocol server orchestrating Kling AI, ElevenLabs, Hailuo, and Veo | ![PyPI](https://img.shields.io/badge/PyPI-v0.1.1-3B82F6?style=flat-square&labelColor=09090B) |

---

## 🏛️ Deterministic Systems Topology

```mermaid
flowchart LR
    subgraph HotPath ["1. Synchronous Runtime Hot-Path (<15ms SLO)"]
        REQ["Agent Action Request"] --> VAL["Pydantic V2 Schema Validation (<0.45ms)"]
        VAL --> SM{"Circuit State"}
        SM -- "SHADOW" --> PASS["Pass-Through & Async Tap"]
        SM -- "ENFORCE" --> CB{"Tier-1 Interception (<0.35ms)"}
        CB -- "Invariant Valid" --> EXEC["Dispatch Tool Execution"]
        CB -- "Loop / Policy Breach" --> TRIP["Trip Circuit & Emit Fallback"]
    end

    subgraph ColdPath ["2. Asynchronous SRE Telemetry & Evals"]
        PASS -.-> OT["OTel Trace Buffer"]
        TRIP -.-> OT
        OT --> BG["Async Celery/Worker Queue"]
        BG --> EVAL["Tier-3 Gemini Flash Eval & Langfuse Span Audit"]
    end

    subgraph Retrieval ["3. Citation-Gated Hybrid Retrieval"]
        Q["User Query"] --> HYB["BM25 (Sparse) + pgvector (Dense)"]
        HYB --> RRF["Reciprocal Rank Fusion (k=60)"]
        RRF --> CE["Cross-Encoder Neural Rerank"]
        CE --> GATE{"Citation Grounding Check"}
        GATE -- "Sufficient Evidence" --> CITED["Verified Context [S1, S2]"]
        GATE -- "Uncertain Evidence" --> NOANS["Deterministic no_answer State"]
    end
```

---

## 🚀 Flagship Systems & Production Architectures

### 1. [TraceOps AI](https://github.com/yashh-stack/traceops-ai)
> **Synchronous Runtime Circuit-Breaker (<15ms CPU SLO) & Async Gemini Evaluation Engine**
* **Core Doctrine:** *"LLMs advise; the deterministic state machine decides."*
* Non-autoregressive CPU circuit-breaker intercepting rogue multi-agent loops in `<0.35 ms` (vs. `152 ms` GPU SLM guardrails) and enforcing strict `SHADOW → ENFORCE` transitions.
* **Stack:** `Python 3.12` · `FastAPI` · `OpenTelemetry` · `Gemini API` · `Google Cloud Run` · `Pydantic V2`
* **Live Deployment:** [traceops-ai-engine-5l2wymqnga-el.a.run.app](https://traceops-ai-engine-5l2wymqnga-el.a.run.app)

### 2. [Redrob Ranker](https://github.com/yashh-stack/redrob-ranker)
> **Deterministic Candidate Discovery Engine — Solo Finalist, India Runs 2026**
* Offline ranking pipeline combining structured attribute parsing, sparse BM25 indexing, dense vector similarity, and cross-encoder neural reranking.
* **Verified Benchmark:** Processed 100,000 candidate profiles in `71.8s` (vs. `300s` competition SLA) with a rigid `1.85 GB` RSS memory ceiling.
* **Stack:** `Python` · `BM25` · `Sentence-Transformers` · `Cross-Encoder` · `FastAPI` · `Click`

### 3. [AeroBaori OS](https://huggingface.co/spaces/Yashsh101/baori-parasol)
> **Zero-Grid Passive Urban Cooling Canopy — DTU SEVA First 2026 & Google Top 50**
* Autonomous evaporative microclimate parasol pairing Rajasthani Baori stepwell convective downdrafts with deterministic thermodynamic energy solvers (`R_n - G = H + \lambda E`) and dual SHT31 Stull wet-bulb lockout fail-safes.
* **Socioeconomic Velocity:** Prototype BoM sub-₹3,500; amortizes in **11 working days** based on ₹300/day preserved street vendor income.
* **Stack:** `Python` · `Gradio` · `OpenSCAD` · `ESP32 / FreeRTOS` · `Hugging Face Spaces`

### 4. [TraceRAG Platform](https://github.com/yashh-stack/trace-rag)
> **Production Citation-Gated RAG Platform with Golden-QA Evaluation Gates**
* Hybrid search (BM25 + pgvector HNSW), reciprocal rank fusion ($k=60$), document ACL access control, and strict citation gating preventing hallucinations.
* **Stack:** `FastAPI` · `Next.js App Router` · `PostgreSQL / pgvector` · `BM25` · `Docker`
* **Live Deployment:** [trace-rag-system.vercel.app](https://trace-rag-system-yashsh101s-projects.vercel.app)

### 5. [video-mcp](https://github.com/yashh-stack/video-mcp) — Published on PyPI
> **Native Model Context Protocol Server Orchestrating Short-Form Video Engines**
* Production MCP server enabling Claude Desktop and Gemini CLI agents to script, voice, animate, and composite vertical reels in a single prompt across Kling AI, ElevenLabs, Hailuo, and Google Veo.
* **Distribution:** [pypi.org/project/video-mcp](https://pypi.org/project/video-mcp/) · `pip install video-mcp`

### 6. [CaseOps Escalation System](https://github.com/yashh-stack/caseops-escalation-system)
> **Evidence-Grounded Statutory Escalation Platform for Digital Financial Fraud in India**
* Resolves India's 1.1M annual financial cyber fraud reporting crisis: SHA-256 tamper-evident evidence chains, DPDP Act 2023 PII redactor (Aadhaar, PAN, Card, UPI), 30-day RBI Ombudsman statutory SLA tracker, and session-proof grievance dossier builder (22/22 tests passing).
* **Stack:** `TypeScript` · `PostgreSQL / Supabase RLS` · `Node.js` · `Vite`

### 7. [TraceOps SRE Engine](https://github.com/yashh-stack/traceops-sre-engine)
> **Autonomous Multimodal SRE & Incident Intelligence Engine on Google Cloud Run**
* Official submission for **Google Cloud AI Builder Cup 2026** (Enterprise Productivity Track). Dual-engine reliability: suppresses 74% of healthy telemetry noise, escalating verified incidents to Gemini 1.5 Pro for automated runbook correlation.
* **Stack:** `FastAPI` · `Gemini 1.5 Pro` · `Cloud Trace` · `Cloud Firestore` · `Cloud Run`

---

## 🏆 Honors & Verified Milestones

* **Google Startup Buildathon (Nov 2026):** Built TraceOps AI Engine, a deterministic sub-15ms non-autoregressive CPU circuit-breaker for LLM runtimes (Google DeepMind × Cloud India 2026).
* **Google Cloud AI Builder Cup 2026 (Oct 2026):** Official Submission for TraceOps Multimodal SRE Engine (Enterprise Productivity & Future of Work track) on Cloud Run.
* **Get Unstoppable on LinkedIn (Oct 2026):** Active Ranked Competitor (Unstop × LinkedIn) recognized nationwide for continuous engineering milestones and autonomous system delivery.
* **DTU SEVA First Innovation Challenge (Sep 2026):** Stage 2 National Prototype (`REG-004-OP`) & Google "Fund My Crazy Idea" 2.0 Top 50 recognition for AeroBaori OS microclimate canopy.
* **India Runs 2026 (Sep 2026):** Solo Finalist · Redrob AI × Hack2Skill Track 1 Data & AI Challenge (RedRob Ranker: 71.8s vs 300s SLA, 4.1x speedup on CPU).
* **Google Gen AI Exchange:** Top National Submission for AI Trip Planner (Gemini orchestration + RAG).
* **PyPI Package Author:** Published production package `video-mcp` for agentic video workflows.
* **Handshake AI Fellow (Sep 2026–Present):** Benchmark and evaluation task designer for frontier lab partners.
* **Academic Foundation:** MCA in Computer Science, 7.7 CGPA (2024–26, RTU) · BCA in Computer Science, 7.0 CGPA (2020–23, Singhania University).

---

## 🛠️ Canonical Engineering Stack

```text
Languages & Frameworks : Python 3.12+ · TypeScript · FastAPI · Next.js · React 19 · Node.js
RAG & Systems Storage  : PostgreSQL · pgvector (HNSW) · BM25 · FAISS · Supabase · Firestore
AI, Agents & Evals     : LangGraph · Temporal · FastMCP · Sentence-Transformers · Cross-Encoder · Gemini API
Reliability & DevOps   : OpenTelemetry · Google Cloud Run · Docker Multi-Stage · GitHub Actions · Pytest · Mypy
```

---

<div align="center">
  <p><b>Open to high-signal AI systems collaborations, B2B RAG/eval audits, and deterministic runtime engineering.</b></p>
  <a href="mailto:syash2297@gmail.com">syash2297@gmail.com</a> · <a href="https://yashsharma01.vercel.app">Portfolio</a> · <a href="https://www.linkedin.com/in/yash-sharma-ai/">LinkedIn</a>
</div>
