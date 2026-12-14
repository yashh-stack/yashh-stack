<div align="center">

# Yash Sharma
### AI/ML & Distributed Systems Engineer · Handshake AI Fellow · TraceOps AI

[![Portfolio](https://img.shields.io/badge/Portfolio-yashsharma01.vercel.app-38BDF8?style=for-the-badge&logo=vercel&logoColor=white&labelColor=09090B)](https://yashsharma01.vercel.app)
[![y-stack](https://img.shields.io/badge/y--stack-v1.0.0-38BDF8?style=for-the-badge&logo=github&logoColor=white&labelColor=09090B)](https://github.com/yashh-stack/y-stack)
[![PyPI](https://img.shields.io/badge/PyPI-video--mcp-38BDF8?style=for-the-badge&logo=pypi&logoColor=white&labelColor=09090B)](https://pypi.org/project/video-mcp/)
[![Cloud Run](https://img.shields.io/badge/Cloud%20Run-Deployed%20Engines-38BDF8?style=for-the-badge&logo=googlecloud&logoColor=white&labelColor=09090B)](https://traceops-ai-engine-5l2wymqnga-el.a.run.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yash%20Sharma-38BDF8?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=09090B)](https://www.linkedin.com/in/yash-sharma-ai/)

<p align="center">
  <b>4 yrs SLA escalations &amp; RCAs (TaskUs · Concentrix · Urban Company · Teleperformance) → Handshake AI Fellow → Deterministic AI Systems Engineer.</b><br>
  Architecting sub-15ms runtime circuit-breakers, citation-gated hybrid retrieval, and verifiable evaluation harnesses.
</p>

</div>

---

## ⚡ Verified Systems Telemetry & Benchmarks

| Metric / Boundary | Target System | Engineering Verification | Live Proof |
| :--- | :--- | :--- | :---: |
| **`7.11 ms` p95 CPU** | **[TraceOps AI](https://github.com/yashh-stack/traceops-ai)** | `<0.35 ms` Tier-1 loop interception vs. `152 ms` GPU SLM baseline (`<15ms` SLO) | [Cloud Run](https://traceops-ai-engine-5l2wymqnga-el.a.run.app) |
| **`10/10` + `7/7` Tests** | **[CaseOps Escalation System](https://github.com/yashh-stack/caseops-escalation-system)** | SHA-256 evidence vaults, DPDP PII redactor, 30-day RBI SLA, zero-500 fallback | [Live](https://caseops-escalation-system-5l2wymqnga-el.a.run.app/) · [GitHub](https://github.com/yashh-stack/caseops-escalation-system) |
| **`100%` Citation Gating** | **[Trace-RAG](https://github.com/yashh-stack/trace-rag)** | BM25 + `pgvector` HNSW + RRF (`k=60`) + ACLs + deterministic `no_answer` | [Vercel UI](https://frontend-theta-weld-99.vercel.app) |
| **`71.8s` vs `300s` SLA** | **[RedRob Ranker](https://github.com/yashh-stack/redrob-ranker)** | 100k JSONL candidates in `71.8s` (`1.85 GB` RSS ceiling; Solo Finalist '26) | [Cloud Run API](https://redrob-ranker-599823169215.asia-south1.run.app/docs) |
| **`-74%` Token Burn** | **[TraceOps SRE Engine](https://github.com/yashh-stack/traceops-sre-engine)** | `8.01 ms` p95 CPU guard filtering healthy OTel spans before Gemini 1.5 Pro | [Cloud Run](https://traceops-sre-engine-5l2wymqnga-uc.a.run.app/) |
| **`PyPI` Published** | **[Video-MCP](https://github.com/yashh-stack/video-mcp)** | Native FastMCP server orchestrating Kling AI, ElevenLabs, Hailuo, and Veo | [PyPI](https://pypi.org/project/video-mcp/) |
| **`93%+` Macro F1** | **[Customer Inquiry Classifier](https://github.com/yashh-stack/customer-inquiry-classifier)** | 7-class TF-IDF + Calibrated SVC (`skops.io`, `4.8ms` Cloud Run `POST /api/predict` 200) | [Cloud Run](https://customer-inquiry-classifier-599823169215.asia-south1.run.app) |
| **`HTTP 200` Live API** | **[Fraud Detection](https://github.com/yashh-stack/fraud-detection-model)** | Reproducible scikit-learn pipeline on Cloud Run (`/health`, `/docs`, `/predict`) | [Cloud Run API](https://fraud-detection-model-599823169215.asia-south1.run.app/docs) |

---

## 🚀 Flagship Case Studies

### 1. TraceOps AI
* **Failure Mode:** Multi-agent workflows enter infinite tool-call loops and burn token budgets before ~152ms GPU guardrail models can react.
* **Architectural Bet:** Synchronous CPU circuit-breaker enforcing *"LLMs advise; the deterministic state machine decides"* via Pydantic V2 validation, `SHADOW → ENFORCE` transitions, and async Gemini Flash telemetry.
* **Verified Benchmark:** `7.11 ms` p95 CPU hot-path (`< 15 ms` SLO); `< 0.35 ms` Tier-1 loop interception vs. `152 ms` GPU SLM baseline.
* **Live Proof:** [Cloud Run Live](https://traceops-ai-engine-5l2wymqnga-el.a.run.app) · [GitHub](https://github.com/yashh-stack/traceops-ai)

### 2. CaseOps Escalation System
* **Failure Mode:** Digital financial fraud victims face fragmented evidence, DPDP PII exposure, missed 30-day RBI Ombudsman SLAs, and 500 errors when backends drop.
* **Architectural Bet:** SHA-256 tamper-evident evidence vaults, DPDP Act 2023 PII redactor, 30-day RBI SLA tracker, Supabase RLS, and deterministic in-memory sample fallback on `503`.
* **Verified Benchmark:** `10/10` Vitest frontend tests + `7/7` Pytest backend security boundary tests passing; zero-500 offline resilience.
* **Live Proof:** [Cloud Run](https://caseops-escalation-system-5l2wymqnga-el.a.run.app/) · [GitHub](https://github.com/yashh-stack/caseops-escalation-system)

### 3. Trace-RAG
* **Failure Mode:** Enterprise RAG pipelines hallucinate ungrounded claims or leak cross-tenant context when dense-only search lacks lexical precision and ACLs.
* **Architectural Bet:** BM25 sparse + `pgvector` HNSW dense retrieval with Reciprocal Rank Fusion (`k=60`), document ACL filtering, and deterministic `no_answer` fallback.
* **Verified Benchmark:** `100%` citation gating with golden-QA eval regression gates (`Faithfulness >= 0.85`, `Recall@K >= 0.85`).
* **Live Proof:** [Vercel Live UI](https://frontend-theta-weld-99.vercel.app) · [GitHub](https://github.com/yashh-stack/trace-rag)

### 4. RedRob Ranker
* **Failure Mode:** Ranking 100,000 JSONL candidate profiles breaches `300s` SLAs and OOMs CPU workers under naive neural scoring.
* **Architectural Bet:** Multi-stage CPU pipeline pairing structured parsing, BM25 + dense retrieval, and cross-encoder reranking behind a FastAPI Cloud Run API (`/health`, `/docs`, `/rank`).
* **Verified Benchmark:** `71.8s` vs `300s` SLA (`4.1x` speedup) under `1.85 GB` RSS ceiling; Solo Finalist, India Runs 2026; Cloud Run `POST /rank` HTTP 200.
* **Live Proof:** [Cloud Run Swagger /docs](https://redrob-ranker-599823169215.asia-south1.run.app/docs) · [GitHub](https://github.com/yashh-stack/redrob-ranker)

---

## 🛠️ Production Systems & ML Utilities

* **5. TraceOps SRE Engine** — *Failure Mode:* Naive AIOps forwards healthy OTel span waterfalls to multimodal LLMs. *Architectural Bet:* Sub-15ms Tier-1 telemetry guard filters healthy spans before Tier-2 Gemini 1.5 Pro RCA. *Verified Benchmark:* `-74%` token burn; `8.01ms` p95 CPU hot-path; Builder Cup '26. *Live Proof:* [Cloud Run](https://traceops-sre-engine-5l2wymqnga-uc.a.run.app/) · [GitHub](https://github.com/yashh-stack/traceops-sre-engine)
* **6. Video-MCP** — *Failure Mode:* Agentic video pipelines break across fragmented APIs and unsafe local bindings. *Architectural Bet:* FastMCP server unifying Kling AI, ElevenLabs, Hailuo, and Google Veo with `127.0.0.1` loopback isolation and disk caching. *Verified Benchmark:* Published on PyPI (`video-mcp`) orchestrating 4 providers. *Live Proof:* [PyPI](https://pypi.org/project/video-mcp/) · [GitHub](https://github.com/yashh-stack/video-mcp)
* **7. Customer Inquiry Classifier** — *Failure Mode:* Uncalibrated classifiers misroute ambiguous tickets, while pickle artifacts risk CWE-502. *Architectural Bet:* TF-IDF + Calibrated SVC serialized via `skops.io` with confidence-gated human-review routing. *Verified Benchmark:* `93%+` macro F1 (`0.938`) at `<15ms` p95 latency (`4.8ms` Cloud Run `POST /api/predict` HTTP 200). *Live Proof:* [Cloud Run](https://customer-inquiry-classifier-599823169215.asia-south1.run.app) · [Vercel](https://customer-inquiry-classifier.vercel.app/) · [GitHub](https://github.com/yashh-stack/customer-inquiry-classifier)
* **8. AI Trip Planner** — *Failure Mode:* Itinerary generators stall on upstream API timeouts, cold starts, and uncapped LLM spend. *Architectural Bet:* Circuit-broken Node.js/TypeScript backend on Cloud Run + Render with SSE streaming, Redis caching, and Gemini fallback. *Verified Benchmark:* Google Gen AI Exchange Top Submission; `/api/health` HTTP 200. *Live Proof:* [Cloud Run](https://ai-trip-planner-backend-599823169215.asia-south1.run.app/api/health) · [Render](https://ai-planner-backend-i37s.onrender.com/api/health) · [GitHub](https://github.com/yashh-stack/ai-trip-planner-backend)
* **9. Creator RAG** — *Failure Mode:* Cross-platform creator analytics queries lose conversational state and emit unattributed claims. *Architectural Bet:* LangGraph stateful RAG with ChromaDB hybrid retrieval, balanced reranking, ACL enforcement, and citation streaming. *Verified Benchmark:* Pytest suite across ACLs, chunking, citations, checkpointer, and eval gates. *Live Proof:* [GitHub](https://github.com/yashh-stack/creator-rag-system)
* **10. DocuMind Copilot** — *Failure Mode:* Document copilots using pickle persistence expose CWE-502 RCE risks. *Architectural Bet:* Native FAISS vector indexing with JSON chunk persistence (zero-pickle), Pydantic upload validation, and FastAPI streaming. *Verified Benchmark:* CWE-502 eliminated; upload route pytest coverage verified. *Live Proof:* [Cloud Run](https://documind-ai-copilot-5l2wymqnga-el.a.run.app/docs) · [GitHub](https://github.com/yashh-stack/documind-ai-copilot)
* **11. Fraud Detection** — *Failure Mode:* Imbalanced transaction streams cause naive classifiers to miss rare fraud without review thresholds. *Architectural Bet:* Reproducible scikit-learn pipeline in `python:3.12-slim` Cloud Run container with calibrated `manual_review` gating. *Verified Benchmark:* Cloud Run `/health`, `/docs`, and `POST /predict` HTTP 200 (`threshold: 0.5`). *Live Proof:* [Cloud Run /docs](https://fraud-detection-model-599823169215.asia-south1.run.app/docs) · [GitHub](https://github.com/yashh-stack/fraud-detection-model)
* **12. Topic Modeling** — *Failure Mode:* Unsupervised topic explorers rely on unsafe pickle dumps and lack cluster quality gates. *Architectural Bet:* TF-IDF + K-Means + LDA pipeline with `skops`/`npz` serialization, Streamlit caching, and silhouette/Davies-Bouldin scoring. *Verified Benchmark:* Live Streamlit app (HTTP 200) + pytest suite. *Live Proof:* [Streamlit](https://document-clustering-topic-modeling-fckmphgfctfun5zxdxuor3.streamlit.app/) · [GitHub](https://github.com/yashh-stack/document-clustering-topic-modeling)

---

## 🧭 CS-Ops-to-AI-Engineer Edge

Before building AI runtimes, I spent **4 years in frontline SLA escalations and root-cause analyses (RCAs)** at **TaskUs, Concentrix, Urban Company, and Teleperformance**, followed by Data Science at **Celebal Technologies** and serving as an **AI Fellow at Handshake AI**. That operational rigor is why every system I ship enforces bounded latency, deterministic fallback states, and auditable human-in-the-loop escalation paths.

---

<div align="center">
  <p><b>Open to high-signal AI systems collaborations, B2B RAG/eval audits, and deterministic runtime engineering.</b></p>
  <a href="mailto:syash2297@gmail.com">syash2297@gmail.com</a> · <a href="https://yashsharma01.vercel.app">Portfolio</a> · <a href="https://www.linkedin.com/in/yash-sharma-ai/">LinkedIn</a>
</div>
