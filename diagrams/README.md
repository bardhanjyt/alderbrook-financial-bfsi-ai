# Alderbrook Financial — Companion Architecture Diagrams
## Principal AI Architecture & Forward Deployed Engineering Case Study
### Detailed Diagram Explanations

These diagrams accompany the Alderbrook Financial monograph and follow the same dense, color-coded, icon-rich enterprise architecture standard approved for Veridian Clinical. Each includes a bottom LEGEND row defining flow types, states, policy decisions, and isolation boundaries.

---

## 01. BFSI System Context Diagram (C4 Level 1)
**Pairs with Chapters 1–2 (Problem Statement & Project Overview)**

Establishes the system boundary of Alderbrook Financial as a regulated BFSI agentic AI execution platform on Google Cloud.

**Actors (left)**:
- Advisory Desks / Portfolio Managers: interactive copilot and softphone workflows during market hours.
- Chief Compliance Officers: supervisory sign-off on Tier-1/Tier-2 trade authority.
- Household Clients: multi-account linked holdings subject to cross-account wash-sale and restricted-list rules.

**External Systems (right)**:
- Custodial Clearing Systems: VWAP / TWAP / Limit / Implementation Shortfall execution with ack reconciliation.
- Market-Data Feeds: real-time quotes and corporate actions feeding pre-trade checks.
- Partner Ecosystems: signed A2A edges for external agent interoperability.

**Compliance & Audit Consumers (bottom)**:
- Cloud Storage Bucket Lock under SEC Rule 17a-4 WORM.
- Cloud DLP scrubbing of email, voice, and AI chat transcripts.
- OpenTelemetry GenAI → Cloud Trace / ClickHouse / Langfuse lineage.

**Legend**:
- Primary Flow — advisory interaction and trade proposal
- Compliance Flow — CCO sign-off and WORM consumption
- External Integration Flow — custodial execution and market data

Central invariants: Two-Stage Trade Authority, dual-runtime orchestration, and zero-trust GCP perimeter.

---

## 02. 5-Tier + 2-Plane GCP Reference Architecture (C4 Level 2)
**Pairs with Chapters 5–6 (Reference Architecture)**

Maps the platform as five tiers plus two cross-cutting planes on Google Cloud.

**Tiers**:
- T1 Edge: Apigee, VPC Service Controls, Cloud Armor.
- T2 API & Command: FastAPI, SPIFFE/mTLS, Two-Stage Trade Authority.
- T3 Orchestration: Temporal (multi-day crash-resilient approval lifecycles) + bounded LangGraph specialist subgraphs (≤6 tool calls).
- T4 Intelligence: Vertex AI (Gemini, Vector Search, Document AI, Speech-to-Text) with vLLM/SGLang GPU escape hatch.
- T5 Data & Knowledge: Cloud SQL PostgreSQL 16+ (RLS + bitemporal), Pub/Sub/Kafka, BigQuery/BigLake, Cloud Storage Bucket Lock (SEC 17a-4 WORM).

**Cross-cutting Planes**:
- Control Plane: OPA/Rego policy, Stage-1 wash-sale gate, order_epoch fencing.
- Governance Plane: supervisory sign-off, WORM attestation, FinOps routing.

**Legend** distinguishes control-plane policy evaluation, data-plane persistence, and governance attestation.

---

## 03. Two-Stage Trade-Authority & Supervisory Sign-Off Sequence
**Pairs with Chapters 6.1 & 7**

Traces a governed trade proposal through deterministic policy and human approval.

**Sequence**:
1. Read-only SHA-256-pinned MCP lookup.
2. CFG grammar-constrained JSON proposal from Vertex AI Gemini.
3. Deterministic byte-offset / SHA-256 citation check.
4. Stage-1 OPA/Rego suitability & 30-day wash-sale gate (hard block on violation).
5. Tier-0 / Tier-1 / Tier-2 Temporal human or CCO approval signal.
6. order_epoch fenced outbox → custodial VWAP/TWAP/Limit/IS execution-ack reconciliation.

**Legend** clarifies Stage-1 policy gate, Temporal approval tiers, and fenced execution path. Abort branch on wash-sale or restricted-list violation is explicit.

---

## 04. 30-Day Cross-Account Wash-Sale & Pre-Trade Policy Evaluation Flow
**Pairs with Chapters 4.1 & 7.2**

Shows how Stage-1 OPA/Rego evaluates bitemporal household holdings before any execution fencing.

**Flow**:
- Policy engine queries Cloud SQL PostgreSQL 16+ (RLS) across linked accounts.
- 30-day wash-sale window and restricted-list checks run as hard blocks.
- Suitability and other pre-trade rules evaluated deterministically.
- Only clean proposals proceed to Temporal approval and order_epoch fencing.

**Legend** marks policy evaluation path, hard-block abort, and pass-through to execution.

---

## 05. Dual-Runtime Orchestration Topology (Temporal + LangGraph + A2A)
**Pairs with Chapters 6 & 12**

Separates long-running durable workflows from short-lived bounded reasoning.

**Components**:
- Temporal: multi-day crash-resilient approval lifecycles, human/CCO signals, order_epoch fencing.
- Bounded LangGraph specialist subgraphs (≤6 tool calls): Portfolio, Trading/Tax, CRM/Planning, Compliance.
- Signed A2A partner edges for external agent interoperability.

**Legend** distinguishes Temporal durable runtime, LangGraph bounded subgraphs, and A2A edges.

---

## 06. Zero-Credential Document AI Sandbox & 8-Layer Prompt-Injection Defense
**Pairs with Chapter 10**

Isolates untrusted client PDFs and statements from trading credentials.

**Flow & Layers**:
- Untrusted documents enter Vertex AI Document AI sandbox behind VPC-SC (zero trading credentials).
- SHA-256 MCP pinning.
- CFG grammar-constrained JSON proposals.
- OPA/Rego policy evaluation.
- Cloud DLP scrubbing.
- Deterministic citation verification.
- No direct write path to execution systems.

**Legend** maps sandbox isolation, each defense layer, and trusted egress.

---

## 07. Interactive Desk vs. Overnight Batch Inference & FinOps Routing Topology
**Pairs with Chapter 9**

Workload isolation and cost-aware routing between market-hours and overnight processing.

**Pools**:
- Market-hours Interactive Desk: advisor copilot and softphone pools using low-latency Vertex AI Gemini with context caching.
- Overnight Batch: book-wide drift and tax-loss harvesting sweeps with EV-gated Gemini routing and vLLM/SGLang GPU fallback.

**Legend** separates interactive latency path, batch throughput path, and FinOps optimization levers.

---

## 08. SEC Rule 17a-4 WORM Archiving & Data Exfiltration Boundary
**Pairs with Chapters 10.2 & 11**

Enforces immutable retention and closes exfiltration paths for regulated communications.

**Controls**:
- Cloud DLP scrubbing of email, voice, and AI chat transcripts.
- Per-tenant Cloud KMS CMEK encryption.
- Immutable Cloud Storage Bucket Lock archiving under SEC Rule 17a-4 WORM.
- OpenTelemetry GenAI → Cloud Trace / ClickHouse / Langfuse lineage for audit reconstruction.

**Legend** identifies scrubbing, encryption, WORM retention, and observability boundaries.

---

*All diagrams are constructed from the technical specifications provided for Alderbrook Financial and follow the exact visual and density standard approved for the Veridian Clinical companion set.*
