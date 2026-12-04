# Alderbrook Financial - Multi-Agent BFSI Operating Platform & Governed Trade-Execution Control Plane

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Google+Cloud&color=4285F4&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect+%28H1%29+%E2%86%92+FDE+Lead+%28H2%29&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=18+Months+%28Nov+2024+-+Apr+2026%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=18+Members+%7C+4+Workstreams&color=475569&style=flat-square)
![Compliance](https://img.shields.io/static/v1?label=Audit+Coverage&message=100%25+Pre-Trade+%7C+SEC+17a-4+WORM&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *Alderbrook Financial* is an anonymized codename for a regulated BFSI wealth and brokerage platform programme. All metrics reflect verified programme outcomes; illustrative patterns contain zero proprietary client code, credentials, or confidential client financial records.

---

## Executive Overview

Architected in H1 and forward-deployed in H2 a vertically integrated, AI-native **BFSI wealth and brokerage operating platform** on **Google Cloud** unifying 8 front-to-back office modules—portfolio analytics & direct indexing, execution desk, tax-loss harvesting (TLH), multi-agent advisor copilot, CRM/prospecting, voice telephony, compliance supervision, and client reporting—embedded at the custodial clearing layer across **10,000+ AI-scored financial instruments**.

Enforced a strict **models propose, deterministic services decide** boundary where AI surfaces research, rebalance plans, and TLH pairs while zero financial transactions execute without deterministic pre-trade suitability/wash-sale policy checks and explicit human approval.

- **Full Architecture Monograph (12-Page PDF):** [`docs/Alderbrook_Financial_Principal_AI_Architect.pdf`](docs/02_Alderbrook_Financial_Principal_AI_Architecture_Monograph.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes

| Metric | Production Outcome | Architectural Driver |
|---|---|---|
| **Household Digital Onboarding** | **~30-second** onboarding | Custodial clearing-layer integration on GKE/Cloud Run over Private Service Connect |
| **Pre-Trade Supervisory Audit** | **100%** pre-trade coverage | Stage-1 OPA/Rego suitability/concentration/wash-sale gates + SEC 17a-4 WORM archive |
| **Unauthorized / Wash-Sale Executions** | **Zero** unauthorized or wash-sale breaches | Zero write/trade keys on LangGraph/MCP + 30-day cross-account wash-sale blocks + Tier-0/1/2 HITL |
| **Instrument Intelligence Coverage** | **10,000+** AI-scored instruments | Bitemporal PostgreSQL 16+ tax-lot ledger + Vertex AI Vector Search + BigQuery/BigLake |

---

## High-Level Architecture (Governed Trade-Execution Control Plane)

```mermaid
flowchart TB
    subgraph Desk["BFSI Advisory Desk & Channels"]
        ADV["Advisor Copilot · Execution Desk · Softphone Voice · Compliance Supervision"]
    end

    subgraph Perimeter["Google Cloud Perimeter (Apigee + VPC-SC + SPIFFE/mTLS)"]
        API["FastAPI Control Plane on GKE / Cloud Run"]
    end

    subgraph Agents["Probabilistic Proposal Plane (Zero Trade/Write Keys)"]
        LG["Bounded LangGraph StateGraph Agents (<=6 Tool Calls)<br/>Portfolio · Trading/Tax · CRM · Compliance"]
        MCP["SHA-256-Pinned Read-Only MCP Servers (RFC 8693 OAuth) & Signed A2A"]
        VAI["Vertex AI (Gemini, Vector Search, Document AI, Speech-to-Text)<br/>+ vLLM/SGLang on GKE GPU Escape Hatch"]
        CFG["CFG-Constrained JSON (XGrammar/Outlines) + Span Verifier"]
    end

    subgraph Control["Deterministic Pre-Trade & Execution Control Plane"]
        OPA["Stage-1 OPA/Rego Pre-Trade Gate<br/>Suitability · Concentration · Restricted Lists · 30-Day Wash-Sale"]
        TMP["Temporal Durable Workflows + Tier-0/1/2 Supervisory Sign-Off Signals"]
        OUT["Temporal-Fenced Outbox (Monotonic order_epoch + Custodial Ack Reconciliation)"]
    end

    subgraph Data["Bitemporal Ledger & SEC 17a-4 Audit Tier"]
        PG["Cloud SQL PostgreSQL 16+ (RLS, pgvector, CMEK)<br/>Bitemporal Holdings & Tax-Lot Ledger (valid_at vs. known_at)"]
        BQ["BigQuery / BigLake + Cloud DLP"]
        WORM["GCS Bucket Lock (SEC 17a-4 WORM) & OTel GenAI -> ClickHouse/Langfuse"]
    end

    ADV --> API --> LG
    LG <--> MCP
    MCP --> VAI
    MCP --> PG
    LG --> CFG --> OPA --> TMP --> OUT
    OUT --> PG
    OUT --> WORM
    PG --> BQ
```

---

## 4-Phase Delivery Timeline (Nov 2024 – Apr 2026)

1. **Phase 1 — Custodial Connectivity, Bitemporal Ledger & Zero-Trust Foundations [Architecture] *(Nov 2024 – Feb 2025)*:** Multi-protocol custodial ingestion & digital onboarding on GKE/Cloud Run over Private Service Connect; bitemporal Cloud SQL PostgreSQL 16+ (RLS + CMEKs) holdings/tax-lot ledger; BigQuery/BigLake; Vertex AI Vector Search across 10,000+ securities and IPS corpora.
2. **Phase 2 — Tax-Overlay, Drift Scoring & Deterministic Pre-Trade Policy Core [Architecture] *(Mar – Jun 2025)*:** Quantitative drift-detection, TLH pair-selection, and prospect-scoring models alongside Stage-1 OPA/Rego pre-trade compliance engine calibrated against CCO-adjudicated supervisory test suites.
3. **Phase 3 — Multi-Agent Copilot, Voice & MCP/A2A Rollout [FDE] *(Jul – Dec 2025)*:** Embedded with BFSI advisory desks and compliance teams to deploy Temporal workflows, bounded LangGraph specialist agents over SHA-256-pinned read-only MCP servers & signed A2A Cards, Cloud Speech-to-Text coaching, and deterministic citation-span verification.
4. **Phase 4 — Live Cutover, Concurrency Fencing & FinOps [FDE] *(Jan – Apr 2026)*:** Hardened live desk cutovers with Temporal-fenced outboxes, monotonic `order_epoch` tokens & custodial ack reconciliation (VWAP/TWAP/Limit/IS), Tier-0/1/2 supervisory sign-off, immutable SEC 17a-4 WORM archiving, and OTel GenAI → BigQuery/ClickHouse + Langfuse EV-gated routing & context caching.

---

## Key Architecture Decisions & Trade-Offs

- **Two-Stage Trade-Authority Boundary:** Stripped all order-routing and custodial write keys from AI agents—accepting deterministic Stage-1 OPA/Rego latency to eliminate autonomous-trade risk, prompt-injected order manipulation, and wash-sale breaches.
- **Temporal Outer Loop + Bounded LangGraph (`≤6` Tool Calls) + Signed A2A:** Separated crash-resilient multi-day supervisory waits from bounded single-step reasoning.
- **Bitemporal PostgreSQL Tax-Lot/Policy Retrieval + Span Verification over LLM Fine-Tuning:** Ensured immediate regulatory and market-data currency with deterministic citation provenance.
- **Interactive vs. Overnight Batch Pool Isolation + EV-Gated Routing:** Protected live advisor-copilot and softphone latency from book-wide drift/TLH sweeps while pairing Vertex AI context caching with a `vLLM`/`SGLang` GKE GPU escape hatch.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **AI, Voice & Serving** | Vertex AI (Gemini, Model Garden, Vector Search, Document AI), Cloud Speech-to-Text, `vLLM` / `SGLang`, `XGrammar` / `Outlines` |
| **Orchestration & Policy** | Python, FastAPI, Temporal, LangGraph (`StateGraph`), SHA-256-Pinned MCP, A2A, OPA/Rego |
| **Data, Streaming & Audit** | Cloud SQL PostgreSQL 16+ (RLS, `pgvector`), Pub/Sub / Kafka, BigQuery / BigLake, GCS Bucket Lock (SEC 17a-4 WORM) |
| **Platform, Security & LLMOps** | GKE / Cloud Run, Apigee, VPC-SC, Private Service Connect, Cloud DLP, Cloud KMS (CMEK), SPIFFE/SPIRE, Terraform, OTel GenAI, Cloud Trace, ClickHouse, Langfuse, Promptfoo / DeepEval |

---

## Programme Leadership & Team Topology (18 Members, 4 Workstreams)

- **Role:** Principal AI Architect *(H1: Nov 2024 – Jun 2025)* → Forward Deployed Engineering (FDE) Lead *(H2: Jul 2025 – Apr 2026)* partnering directly with BFSI desk operations, execution-desk leads, and the Chief Compliance Officer.
- **Workstreams:** *Custodial Connectivity & Ledger · Quant/TLH & Compliance Policy Core · Multi-Agent Copilot & Voice Runtime · Platform SRE & Regulatory Governance* (1 Principal AI Architect & FDE Lead, 2 Tech Leads, 3 AI/Agent, 2 ML/Quant, 2 Data, 3 Backend/Custodial, 2 Platform/SRE, 1 Security/Compliance, 1 QA/Eval, 1 Engineering Manager).

---

## Repository Structure

```text
alderbrook-financial-bfsi-ai/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── 02_Alderbrook_Financial_Principal_AI_Architecture_Monograph.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect & FDE Lead
