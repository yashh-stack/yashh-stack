<div align="center">

# Yash Sharma
### AI/ML Systems Engineer · Built TraceOps AI & AeroBaori OS

[![Portfolio](https://img.shields.io/badge/Portfolio-yashsharma01.vercel.app-38BDF8?style=for-the-badge&logo=vercel&logoColor=white&labelColor=09090B)](https://yashsharma01.vercel.app)
[![TraceOps Live](https://img.shields.io/badge/TraceOps_AI-Cloud_Run_Live-38BDF8?style=for-the-badge&logo=googlecloud&logoColor=white&labelColor=09090B)](https://traceops-ai-engine-5l2wymqnga-el.a.run.app/)
[![PyPI](https://img.shields.io/badge/PyPI-video--mcp-38BDF8?style=for-the-badge&logo=pypi&logoColor=white&labelColor=09090B)](https://pypi.org/project/video-mcp/)
[![y-stack](https://img.shields.io/badge/y--stack-Controller-38BDF8?style=for-the-badge&logo=github&logoColor=white&labelColor=09090B)](https://github.com/yashh-stack/y-stack)

> **"LLMs advise. The deterministic state machine decides."**

</div>

---

## Deterministic Control-Plane Architecture (`TraceOps AI`)

```mermaid
flowchart LR
    A["Agent Tool Call"] --> B["Tier 1: CPU Loop Guard (0.0267 ms)"]
    B -->|Pass| C["Tier 2: Cached pgvector Drift (4.73 ms p95)"]
    B -->|Violation| D["SHADOW / ENFORCE Gate"]
    C --> D
    D -->|ENFORCE| E["HALT / 403 CIRCUIT_BREAKER_HALT"]
    D -.->|0 ms Hot-Path| F["Tier 3: Async OTLP Telemetry"]
```

---

## Flagship Projects

| System | Role | Verified Benchmark | Status | Live |
| :--- | :--- | :--- | :---: | :---: |
| **[TraceOps AI](https://github.com/yashh-stack/traceops-ai)** | Runtime Circuit-Breaker | `0.0267 ms` loop guard · `4.73 ms p95` (`2.77 ms p50`) pgvector drift · `0 ms` OTLP · `<15 ms` SLO | `deployed` | [Cloud Run](https://traceops-ai-engine-5l2wymqnga-el.a.run.app/) |
| **[AeroBaori OS](https://huggingface.co/spaces/Yashsh101/baori-parasol)** | Urban Microclimate System | `-16.0°C` modeled $T_{mrt}$ · Stull wet-bulb ESP32/SHT31 gating · 11-day payback | `Top 50 Shortlisted` | [HF Space](https://huggingface.co/spaces/Yashsh101/baori-parasol) |
| **[Trace-RAG](https://github.com/yashh-stack/trace-rag)** | Citation-Gated RAG | Hybrid BM25 + `pgvector` (HNSW) · ACL isolation · `100%` `no_answer` gate | `deployed` | [Vercel](https://trace-rag-system-yashsh101s-projects.vercel.app) |
| **[RedRob Ranker](https://github.com/yashh-stack/redrob-ranker)** | CPU Candidate Reranker | `100k` JSONL ranked in `71.8s` on CPU (`4.1x` vs `300s` SLA) · `1.85 GB` RSS | `finalist` | [Vercel](https://redrob-ranker-delta.vercel.app) |
| **[video-mcp](https://github.com/yashh-stack/video-mcp)** | Multimodal MCP Server | `pip install video-mcp` unifying Kling, ElevenLabs, Hailuo, Veo | `deployed` | [PyPI](https://pypi.org/project/video-mcp/) |
| **[Customer Inquiry Classifier](https://github.com/yashh-stack/customer-inquiry-classifier)** | Calibrated Support NLP | `93%+` macro F1 · `4.99 ms` inference · zero-pickle `skops` serialization | `deployed` | [Vercel](https://customer-inquiry-classifier.vercel.app/api/health) |

---

## Secondary Projects (Lab)

| System | Role | Verified Benchmark | Status | Live |
| :--- | :--- | :--- | :---: | :---: |
| **[Tomato AI Platform](https://github.com/yashh-stack/tomato-ai-platform)** | India AI Open Gateway | `14.76 ms` 384-dim ONNX cache · EN/HI Verhoeff PII · Redis Lua `micro_inr` · FastMCP | `deployed` | [Control Plane](https://web-five-ruddy-46.vercel.app) |
| **[y-stack](https://github.com/yashh-stack/y-stack)** | Agentic Skill Controller | 4-tier zero-touch skill router + `web-scraper` v3.0 (`3/3` pytest) | `built` | [GitHub](https://github.com/yashh-stack/y-stack) |
| **[CaseOps](https://github.com/yashh-stack/caseops-escalation-system)** | Statutory Evidence Vault | SHA-256 chain · DPDP PII redactor · `10/10` vitest · `7/7` pytest · `0` RLS errors | `deployed` | [Cloud Run](https://caseops-escalation-system-5l2wymqnga-el.a.run.app/) |
| **[TraceOps SRE Engine](https://github.com/yashh-stack/traceops-sre-engine)** | Cloud Run SRE | `8.01 ms p95` telemetry filter · `-74%` token burn | `deployed` | [Cloud Run](https://traceops-sre-engine-5l2wymqnga-uc.a.run.app/) |
| **[DocuMind Copilot](https://github.com/yashh-stack/documind-ai-copilot)** | Zero-Pickle RAG | HyDE + BM25 + FAISS + SSE streaming | `deployed` | [Cloud Run](https://documind-ai-copilot-5l2wymqnga-el.a.run.app/docs) |
| **[Doc Clustering & Topic Modeling](https://github.com/yashh-stack/document-clustering-topic-modeling)** | Unsupervised NLP | LDA + K-Means with `skops`/`.npz` artifacts | `deployed` | [Cloud Run](https://document-clustering-topic-modeling-599823169215.asia-south1.run.app/) |

---

## Startup Momentum & National Recognitions

- **India AI Open (`deployed`):** Built **Tomato AI Platform** — deterministic LLM gateway, 384-dim ONNX semantic cache (`14.76 ms` warm), EN/HI Verhoeff PII guardrails, Redis Lua `micro_inr` billing, and FastMCP server.
- **DTU SEVA First 2026 (`prototype`) & Google "Fund My Crazy Idea" 2.0 (`Top 50 Shortlisted`):** Top 50 national recognition for *AeroBaori OS* (`-16.0°C` modeled $T_{mrt}$, 11-day payback).
- **India Runs 2026 (`finalist`):** Solo Finalist in RedRob AI × Hack2Skill Track 1 (*RedRob Ranker*, `71.8s` vs `300s` SLA).
- **Google Cloud AI Builder Cup 2026 (`deployed`):** Official submission for *TraceOps SRE Engine* (`74%` telemetry noise suppression).

---

## Core Stack

```text
Languages & Runtimes : Python 3.12+ · TypeScript · FastAPI · Next.js · Node.js
Retrieval & Storage  : PostgreSQL · pgvector (HNSW) · BM25 · FAISS · Supabase RLS
Agents & Reliability : LangGraph · FastMCP · OpenTelemetry · Docker · Cloud Run · Pytest
```
