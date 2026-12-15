<div align="center">

# Yash Sharma
### AI Systems & Distributed Runtime Engineer

[![Portfolio](https://img.shields.io/badge/Portfolio-yashsharma01.vercel.app-38BDF8?style=for-the-badge&logo=vercel&logoColor=white&labelColor=09090B)](https://yashsharma01.vercel.app)
[![y-stack](https://img.shields.io/badge/y--stack-Controller-38BDF8?style=for-the-badge&logo=github&logoColor=white&labelColor=09090B)](https://github.com/yashh-stack/y-stack)
[![PyPI](https://img.shields.io/badge/PyPI-video--mcp-38BDF8?style=for-the-badge&logo=pypi&logoColor=white&labelColor=09090B)](https://pypi.org/project/video-mcp/)

> **"LLMs advise. The deterministic state machine decides."**

</div>

---

## Systems Telemetry Matrix

| System | Role | Verified Benchmark | Live Endpoint |
| :--- | :--- | :--- | :--- |
| **[TraceOps AI](https://github.com/yashh-stack/traceops-ai)** | Runtime Circuit-Breaker | `0.0267 ms` Tier-1 loop guard · `4.73 ms p95` (`2.77 ms p50`) pgvector drift · `0 ms` hot-path OTLP · `<15 ms` SLO · `24/24` pytest | [Cloud Run](https://traceops-ai-engine-5l2wymqnga-el.a.run.app/) |
| **[CaseOps](https://github.com/yashh-stack/caseops-escalation-system)** | Statutory Evidence Vault | Client-side SHA-256 chain · DPDP PII redactor · `10/10` vitest · `7/7` pytest · `0` RLS errors | [Cloud Run](https://caseops-escalation-system-5l2wymqnga-el.a.run.app/) |
| **[Trace-RAG](https://github.com/yashh-stack/trace-rag)** | Citation-Gated RAG | Hybrid BM25 + `pgvector` (HNSW) · ACL isolation · `100%` `no_answer` citation gate | [Vercel](https://trace-rag-system-yashsh101s-projects.vercel.app) |
| **[RedRob Ranker](https://github.com/yashh-stack/redrob-ranker)** | CPU Candidate Reranker | `100,000` JSONL ranked in `71.8s` on CPU (vs. `300s` SLA) · `1.85 GB` RSS ceiling | [Vercel](https://redrob-ranker-delta.vercel.app) |
| **[video-mcp](https://github.com/yashh-stack/video-mcp)** | Multimodal MCP Server | Published PyPI package (`pip install video-mcp`) unifying Kling, ElevenLabs, Hailuo, Veo | [PyPI](https://pypi.org/project/video-mcp/) |
| **[y-stack](https://github.com/yashh-stack/y-stack)** | Agentic Skill Controller | 4-tier zero-touch skill router + `web-scraper` v3.0 (`3/3` pytest) | [GitHub](https://github.com/yashh-stack/y-stack) |

---

## Top 4 Flagship Architectures

### 1. TraceOps AI
- **Failure Mode:** Autonomous agent tool loops and semantic drift burning API budgets and violating latency SLAs.
- **Architectural Bet:** 3-tier synchronous CPU circuit-breaker (`SHADOW -> ENFORCE`) with zero LLM calls on the hot path and async OTLP telemetry.
- **Verified Benchmark:** `0.0267 ms` Tier-1 loop interception, `4.73 ms p95` (`2.77 ms p50`) cached `pgvector` drift guard, `0 ms` hot-path OTLP overhead, `<15 ms` SLO (`24/24` pytest).
- **Live Proof:** [Cloud Run](https://traceops-ai-engine-5l2wymqnga-el.a.run.app/) · [Repo](https://github.com/yashh-stack/traceops-ai)

### 2. CaseOps Escalation System
- **Failure Mode:** Tampered financial fraud evidence, leaked PII in statutory filings, and missed 30-day RBI Ombudsman SLAs.
- **Architectural Bet:** Client-side SHA-256 evidence chain, deterministic DPDP Act 2023 PII redaction, Supabase RLS, and `SAMPLE_SCENARIO` offline fallback.
- **Verified Benchmark:** `10/10` vitest, `7/7` pytest security boundaries, `0` Supabase RLS errors.
- **Live Proof:** [Cloud Run](https://caseops-escalation-system-5l2wymqnga-el.a.run.app/) · [Repo](https://github.com/yashh-stack/caseops-escalation-system)

### 3. Trace-RAG
- **Failure Mode:** Uncited LLM hallucinations and cross-tenant document leakage in enterprise retrieval.
- **Architectural Bet:** Hybrid BM25 + `pgvector` (HNSW) with Reciprocal Rank Fusion, document-level ACLs, and strict `no_answer` gating.
- **Verified Benchmark:** `100%` citation-gated fallback with automated golden-QA CI gates.
- **Live Proof:** [Vercel](https://trace-rag-system-yashsh101s-projects.vercel.app) · [Repo](https://github.com/yashh-stack/trace-rag)

### 4. RedRob Ranker
- **Failure Mode:** Slow GPU/LLM rerankers missing batch SLAs and exhausting memory on large candidate pools.
- **Architectural Bet:** CPU-first BM25 + dense embeddings + cross-encoder neural reranking pipeline.
- **Verified Benchmark:** `100,000` JSONL candidates ranked in `71.8s` on CPU (`4.1x` vs. `300s` SLA) under a `1.85 GB` RSS ceiling (Solo Finalist, India Runs 2026).
- **Live Proof:** [Vercel](https://redrob-ranker-delta.vercel.app) · [Repo](https://github.com/yashh-stack/redrob-ranker)

---

## Core Stack

```text
Languages & Runtimes : Python 3.12+ · TypeScript · FastAPI · Next.js · Node.js
Retrieval & Storage  : PostgreSQL · pgvector (HNSW) · BM25 · FAISS · Supabase RLS
Agents & Reliability : LangGraph · FastMCP · OpenTelemetry · Docker · Cloud Run · Pytest
```
