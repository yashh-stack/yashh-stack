<div align="center">

# Yash Sharma
### AI Systems & Distributed Runtime Engineer

[![Portfolio](https://img.shields.io/badge/Portfolio-yashsharma01.vercel.app-38BDF8?style=for-the-badge&logo=vercel&logoColor=white&labelColor=09090B)](https://yashsharma01.vercel.app)
[![y-stack](https://img.shields.io/badge/y--stack-Controller-38BDF8?style=for-the-badge&logo=github&logoColor=white&labelColor=09090B)](https://github.com/yashh-stack/y-stack)
[![PyPI](https://img.shields.io/badge/PyPI-video--mcp-38BDF8?style=for-the-badge&logo=pypi&logoColor=white&labelColor=09090B)](https://pypi.org/project/video-mcp/)

> **"LLMs advise. The deterministic state machine decides."**

</div>

---

## Systems Telemetry

| System | Role | Verified Benchmark | Live |
| :--- | :--- | :--- | :---: |
| **[TraceOps AI](https://github.com/yashh-stack/traceops-ai)** | Runtime Circuit-Breaker | `0.0267 ms` loop guard · `4.73 ms p95` pgvector drift · `0 ms` OTLP · `<15 ms` SLO | [Cloud Run](https://traceops-ai-engine-5l2wymqnga-el.a.run.app/) |
| **[CaseOps](https://github.com/yashh-stack/caseops-escalation-system)** | Statutory Evidence Vault | SHA-256 chain · DPDP PII redactor · `10/10` vitest · `7/7` pytest · `0` RLS errors | [Cloud Run](https://caseops-escalation-system-5l2wymqnga-el.a.run.app/) |
| **[Trace-RAG](https://github.com/yashh-stack/trace-rag)** | Citation-Gated RAG | Hybrid BM25 + `pgvector` (HNSW) · ACL isolation · `100%` `no_answer` gate | [Vercel](https://trace-rag-system-yashsh101s-projects.vercel.app) |
| **[RedRob Ranker](https://github.com/yashh-stack/redrob-ranker)** | CPU Candidate Reranker | `100k` JSONL ranked in `71.8s` on CPU (vs. `300s` SLA) · `1.85 GB` RSS | [Vercel](https://redrob-ranker-delta.vercel.app) |
| **[video-mcp](https://github.com/yashh-stack/video-mcp)** | Multimodal MCP Server | `pip install video-mcp` unifying Kling, ElevenLabs, Hailuo, Veo | [PyPI](https://pypi.org/project/video-mcp/) |
| **[Topic Modeling](https://github.com/yashh-stack/document-clustering-topic-modeling)** | Unsupervised NLP | TF-IDF, KMeans, LDA across 50k+ records (`90%` accuracy, `40%` triage reduction) | [Cloud Run](https://document-clustering-topic-modeling-599823169215.asia-south1.run.app/) |
| **[y-stack](https://github.com/yashh-stack/y-stack)** | Agentic Skill Controller | 4-tier zero-touch skill router + `web-scraper` v3.0 (`3/3` pytest) | — |

---

## Core Stack

```text
Languages & Runtimes : Python 3.12+ · TypeScript · FastAPI · Next.js · Node.js
Retrieval & Storage  : PostgreSQL · pgvector (HNSW) · BM25 · FAISS · Supabase RLS
Agents & Reliability : LangGraph · FastMCP · OpenTelemetry · Docker · Cloud Run · Pytest
```
