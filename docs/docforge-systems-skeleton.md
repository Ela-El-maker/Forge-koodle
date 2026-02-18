# DocForge Development Roadmap
## The Complete Blueprint for Building, Scaling, and Operating a Production-Grade File Conversion Platform

**Version:** 1.0  
**Date:** February 2026  
**Classification:** Internal — Engineering & Leadership  
**Authors:** DocForge Architecture Team  
**Prior Documents:** DocForge_Product_Architecture.md, DocForge_Systems_Skeleton.md  

---

> This document is the authoritative stage-by-stage development plan for DocForge. It covers every aspect of building the platform from concept to global-scale production — including system architecture evolution, team structure, quality gates, risk management, and week-by-week implementation guidance. It is designed to be followed directly by engineering teams as an operational blueprint.

---

## TABLE OF CONTENTS

1. Executive Summary & Roadmap Overview
2. Stage 0 — Foundation & Planning (Weeks 1-3)
3. Stage 1 — Core Infrastructure & Single-Engine MVP (Weeks 4-10)
4. Stage 2 — Multi-Engine & Job Queue System (Weeks 11-17)
5. Stage 3 — API Gateway, Auth & Billing (Weeks 18-24)
6. Stage 4 — Dashboard, CLI & Developer Experience (Weeks 25-31)
7. Stage 5 — Production Hardening, Security & Compliance (Weeks 32-38)
8. Stage 6 — Scale, Multi-Region & Enterprise Features (Weeks 39-48+)
9. Progress Tracking, Quality Control & Risk Management
10. Team Structure, Staffing & Organization
11. System Architecture Evolution Per Stage
12. Appendices — Checklists, Templates & Reference

---

# DocForge Development Roadmap
## Section 1: Executive Summary & Roadmap Overview

---

## 1. Document Purpose & Scope

This roadmap is the authoritative planning and execution document for DocForge — a production-grade, multi-engine file conversion platform designed to serve developers, enterprises, and platform integrators at scale. It covers the full lifecycle from zero infrastructure to a globally distributed, SOC 2 Type II-compliant SaaS product generating meaningful recurring revenue.

**Who this document is for:**

| Audience | How to Use This Document |
|---|---|
| Engineering Leadership (CTO, VPE) | Strategic planning, resource allocation, stage gate decisions, risk escalation |
| Engineering Managers | Sprint planning, team topology, dependency management across squads |
| Individual Contributors | Week-by-week implementation guidance, code patterns, configuration templates |
| Product Managers | Feature scope per stage, milestone definitions, acceptance criteria |
| Investors / Board | Timeline-to-revenue, hiring plan, capital deployment schedule |
| DevOps / Platform Engineers | Infrastructure provisioning, K8s configuration, observability stack |

**What this roadmap covers:**

- Complete technical implementation across 8+ microservices (API Gateway, Auth, Conversion Orchestrator, Engine Manager, Worker Pool, Storage, Webhook, Billing)
- Infrastructure-as-code for Kubernetes-native deployment with gVisor sandboxing
- Multi-engine conversion pipeline (Chromium/Puppeteer, WeasyPrint, Paged.js, wkhtmltopdf, LibreOffice)
- PostgreSQL + Redis + S3 + RabbitMQ data plane
- Kong API Gateway, mTLS service mesh, Prometheus/Grafana/ELK observability
- Security hardening, compliance (SOC 2, GDPR), and enterprise feature development
- Go-to-market enablement: developer dashboard, CLI tooling, SDK generation, documentation portal

**What this roadmap does NOT cover:**

- Sales and marketing execution (covered in GTM strategy document)
- Investor relations and fundraising mechanics
- Legal entity formation and employment contracts
- Customer success playbooks (covered in CS runbook)

**Document conventions:**

Each stage section contains: objectives, team composition, week-by-week task breakdown, deliverables, acceptance criteria, risk register, and stage-gate exit criteria. Code snippets, CLI commands, and configuration examples are included inline. This document assumes the reader has reviewed the Product Architecture, Systems Skeleton, Pricing, API, and Infrastructure documents summarized above.

---

## 2. Roadmap Philosophy

### 2.1 Incremental Delivery Over Big-Bang Releases

DocForge follows a **progressive elaboration** model: each stage delivers independently deployable, customer-observable value. No stage is a pure "infrastructure" stage — even Stage 0 produces artifacts (ADRs, runbooks, terraform modules) that reduce future risk and accelerate later stages.

The core philosophy is captured in three principles:

**Principle 1: Working Software Over Comprehensive Planning**
By Week 10, real conversion jobs must run in a real Kubernetes cluster with real S3 storage. No stage gate is passed by a design document alone — every gate requires deployed, observable, tested software.

**Principle 2: Risk Front-Loading**
The hardest technical problems — engine sandboxing, queue reliability, storage lifecycle, distributed tracing — are tackled in Stages 1 and 2 before the platform is customer-facing. Security and compliance work begins in Stage 1 (not Stage 5), with Stage 5 being hardening and certification, not discovery.

**Principle 3: Reversible Decisions Early, Irreversible Decisions Late**
Early stages favor speed and simplicity (single-region, minimal redundancy, shared namespaces). Architectural commitments that are expensive to reverse (multi-region data replication strategy, customer data isolation model, authentication protocol) are made with full information in Stage 3 after Stage 1-2 learnings.

### 2.2 Stage Gate Model

Each stage concludes with a formal stage gate review. Gate criteria are binary — pass/fail, not percentage-based. A stage does not close until ALL criteria are met. Stages may overlap (Stage N+1 planning begins while Stage N is in execution), but no production traffic routes to capabilities until the originating stage gate is cleared.

```
Stage Gate Review Checklist Template:
[ ] All P0/P1 tickets closed (no carry-over of blocking items)
[ ] E2E test suite passing at >= 95% on CI/CD pipeline
[ ] Performance benchmarks met (defined per-stage)
[ ] Security scan clean (Trivy, SAST, DAST as applicable)
[ ] Runbooks written and reviewed by on-call engineer
[ ] Rollback procedure tested in staging environment
[ ] Architecture Decision Records (ADRs) filed for all significant choices
[ ] Observability: dashboards live, alerts firing correctly on synthetic failures
```

### 2.3 MVP-First, Optimize Second

The Chromium/Puppeteer engine is the MVP engine — highest demand, fastest integration, clearest correctness criteria. Stage 1 ships this engine and nothing else. Additional engines (WeasyPrint, Paged.js, wkhtmltopdf, LibreOffice) are additive capabilities in Stage 2. This prevents the common failure mode of building a perfectly architected system for five engines before validating that customers want one engine.

---

## 3. Overall Timeline: Stage 0 Through Stage 6

### 3.1 Gantt-Style Timeline Overview

```
WEEK:  1    5    9   13   17   21   25   29   33   37   41   45   48
       |    |    |    |    |    |    |    |    |    |    |    |    |
STAGE 0: FOUNDATION & PLANNING
       [====]                                                         Wks 1-3

STAGE 1: CORE INFRA & SINGLE-ENGINE MVP
            [=================]                                        Wks 4-10

STAGE 2: MULTI-ENGINE & JOB QUEUE
                         [=================]                          Wks 11-17

STAGE 3: API GATEWAY, AUTH & BILLING
                                  [==================]                Wks 18-24

STAGE 4: DASHBOARD, CLI & DX
                                             [==================]     Wks 25-31

STAGE 5: PRODUCTION HARDENING & COMPLIANCE
                                                      [===========]  Wks 32-38

STAGE 6: SCALE, MULTI-REGION & ENTERPRISE
                                                               [====>>Wks 39-48+

KEY MILESTONES:
       |              |              |         |    |         |
       W1             W10            W17       W24  W28       W38
       Kickoff        MVP Internal   Multi-Eng  Billing  Public Closed  SOC2
                      Demo           Complete   Live   Beta    Type II

PARALLEL WORKSTREAMS (running across multiple stages):
       [-- Security & Compliance Baseline (continuous) --------------------]
       [-- Observability & Alerting (continuous) --------------------------]
       [-- Documentation & SDK (Stage 3 onward) ---------------------------]
       [-- Performance Testing (Stage 2 onward) ---------------------------]
       [-- Customer Development Interviews (continuous) -------------------]
```

### 3.2 Stage Descriptions

#### Stage 0: Foundation & Planning (Weeks 1–3)

**Objective:** Establish the non-negotiable foundations that everything else builds on. Every day spent here prevents weeks of rework later.

**Deliverables:**
- Monorepo structure initialized with toolchain (Go workspaces, Node.js, Python, Makefile, Taskfile)
- All Architecture Decision Records (ADRs) for major technology choices filed and reviewed
- Development environment: Docker Compose stack (all services, locally runnable in < 5 minutes)
- CI/CD pipeline skeleton: GitHub Actions or GitLab CI with build, test, lint, security scan stages
- Cloud account structure: Production, Staging, and Development AWS accounts with IAM boundaries
- Terraform module library: VPC, EKS cluster, RDS, ElastiCache, S3, all parameterized
- Kubernetes cluster (staging): EKS 1.29 with node groups for system, workers, and data workloads
- Secrets management: AWS Secrets Manager + External Secrets Operator configured
- Team access controls: GitHub org, AWS SSO, 1Password Teams, Slack workspace
- Definition of Done, PR review standards, branching strategy (trunk-based with short-lived feature branches)

**Exit Criteria:**
```bash
# Every engineer can run the full local stack with:
make dev-up
# Expected: All containers healthy within 90 seconds

# CI pipeline runs on every PR:
# - Build: < 4 minutes
# - Test: < 6 minutes  
# - Lint + Security: < 2 minutes
# Total CI time budget: < 12 minutes

# Staging cluster is accessible:
kubectl get nodes -n docforge-system
# Expected: >= 3 nodes Ready
```

---

#### Stage 1: Core Infrastructure & Single-Engine MVP (Weeks 4–10)

**Objective:** Ship a working, observable, reliable HTML-to-PDF conversion service using Chromium/Puppeteer. Real jobs, real storage, real queuing. Internal demo-ready by Week 10.

**Deliverables:**
- PostgreSQL 15 on RDS Multi-AZ with PgBouncer connection pooling (pool_mode=transaction)
- Redis 7 cluster (3-node) on ElastiCache with sentinel failover
- RabbitMQ 3.12 quorum queues: `conversions.priority.high`, `conversions.priority.normal`, `conversions.priority.low`
- S3 bucket structure with lifecycle policies (hot/warm/cold tiering)
- API Gateway service (Kong 3.4): rate limiting, request validation, TLS termination
- Auth Service: API key issuance, JWT validation, basic RBAC
- Conversion Orchestrator: job submission, status tracking, 10-state worker state machine
- Worker: Chromium/Puppeteer in gVisor sandbox, single worker type
- Storage Service: upload, download, signed URL generation, metadata indexing
- Webhook Service: delivery, retry with exponential backoff (1s→16s, max 3 retries)
- Prometheus + Grafana: 15 core metrics dashboards, 8 critical alerts
- ELK stack: structured log ingestion, job lifecycle log correlation by `job_id`
- E2E test suite: 50+ test cases covering happy path, error cases, timeouts

**Exit Criteria:**
```
- Chromium worker converts HTML→PDF in < 5s p95 for documents < 100KB
- System handles 50 concurrent conversions without job loss
- RabbitMQ quorum queue survives single node failure with zero message loss
- PostgreSQL failover completes in < 30s with automatic reconnection
- All conversion state transitions emit metrics and structured logs
- Security: no HIGH or CRITICAL CVEs in any container image
```

---

#### Stage 2: Multi-Engine & Job Queue System (Weeks 11–17)

**Objective:** Expand to all five conversion engines, implement intelligent engine routing, and harden the job queue for production-scale throughput.

**Deliverables:**
- Worker: WeasyPrint (Python-based, separate container image, gVisor sandboxed)
- Worker: Paged.js (Node.js, headless Chrome, gVisor sandboxed)
- Worker: wkhtmltopdf (compiled binary, statically linked, gVisor sandboxed)
- Worker: LibreOffice (UNO API interface, separate JVM-free binary, gVisor sandboxed)
- Engine Manager: capability matrix, engine health scoring, load-aware routing
- Conversion Orchestrator: engine selection API, fallback chain configuration
- HPA configuration: scale on queue depth (target: < 10 jobs/worker) and CPU (target: 70%)
- Priority queue lanes: Free tier → normal queue, Starter+ → high queue, Enterprise → dedicated queue
- Job deduplication: content hash-based caching of identical jobs (Redis, 1-hour TTL)
- Batch conversion API: `POST /v1/conversions/batch` (up to 50 jobs per batch)
- Conversion output formats: PDF/A-1b, PDF/A-2b, PDF/UA validation
- Performance benchmark suite: automated nightly runs, regression detection

**Exit Criteria:**
```
- All 5 engines convert their primary format successfully (>= 99.5% success rate in testing)
- Engine failover: if primary engine fails, secondary engine activates in < 2s
- Throughput: 500 jobs/minute sustained for 30 minutes without queue depth growth
- No engine process escapes gVisor sandbox (validated via syscall audit)
- Batch API: 50-job batch submits in < 200ms, all jobs tracked independently
```

---

#### Stage 3: API Gateway, Auth & Billing (Weeks 18–24)

**Objective:** Close the revenue loop. Real customers can sign up, get an API key, consume the service, and be billed correctly. Quota enforcement is production-hardened.

**Deliverables:**
- Kong API Gateway: full plugin suite (rate-limit, key-auth, jwt, request-transformer, cors, ip-restriction)
- Auth Service: OAuth 2.0 with PKCE (GitHub, Google SSO), API key rotation, service-to-service mTLS
- Billing Service: Stripe integration (subscription creation, usage metering, invoice generation)
- Quota Enforcement: Redis-backed sliding window counters, hard limits per tier, soft-limit warnings
- Billing webhooks: Stripe→DocForge event processing (subscription.updated, invoice.paid, invoice.payment_failed)
- Customer provisioning flow: signup → email verification → API key issuance → Stripe customer creation
- Plan upgrade/downgrade: immediate quota adjustment, prorated billing, audit log
- Metering pipeline: conversion event → Kafka-lite (Redis Streams) → billing aggregator → Stripe usage records
- Developer portal (basic): API key management, usage graphs, plan selection
- Rate limit headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` on all responses

**Exit Criteria:**
```
- End-to-end: new user signs up, gets API key, submits conversion, sees usage counted, can upgrade plan
- Stripe test mode: subscription lifecycle (create → upgrade → cancel → reactivate) executes correctly
- Rate limiting: Free tier blocked at conversion #101 in a rolling 30-day window
- mTLS: service-to-service calls without valid client cert return 503 within 100ms
- Billing accuracy: metered usage matches actual conversion count within 0.1%
```

---

#### Stage 4: Dashboard, CLI & Developer Experience (Weeks 25–31)

**Objective:** Transform DocForge from an API into a platform. Developers should be delighted by the tooling, documentation, and self-service capabilities.

**Deliverables:**
- React/TypeScript developer dashboard: conversion history, real-time job status, webhook management
- CLI tool (`docforge`): written in Go, cross-platform (macOS, Linux, Windows), distributed via Homebrew and apt
- OpenAPI 3.1 specification: auto-generated from code annotations, versioned in monorepo
- SDK generation: TypeScript, Python, Go — auto-generated from OpenAPI spec via `openapi-generator`
- Developer documentation portal: Mintlify or Docusaurus, with interactive API playground (Swagger UI)
- Webhook testing tool: UI-based inspector showing delivery attempts, payloads, response codes
- API changelog: semantic versioning, deprecation notices, migration guides
- Conversion preview: dashboard shows PDF thumbnail within 30s of job completion
- Team management: organization accounts, member roles (Admin, Developer, Viewer), API key per-member
- Integration guides: Zapier, Make (formerly Integromat), n8n, Bubble

**Exit Criteria:**
```
- New developer: from landing page to first successful API call in < 10 minutes (measured via user testing)
- CLI: `docforge convert --file document.html --output result.pdf` works on macOS and Linux
- SDK: TypeScript SDK publishes to npm, Python SDK to PyPI, Go module to pkg.go.dev
- Dashboard: conversion history loads 100 most recent jobs in < 500ms p95
- Documentation: 100% of API endpoints documented with request/response examples
```

---

#### Stage 5: Production Hardening, Security & Compliance (Weeks 32–38)

**Objective:** Achieve SOC 2 Type II readiness, GDPR compliance, and the operational maturity required to hold enterprise SLAs.

**Deliverables:**
- SOC 2 Type II audit preparation: 90-day evidence collection period begins Week 32
- GDPR: data residency controls, right-to-erasure API, DPA template, consent tracking
- Penetration test: external red team engagement (Weeks 33-34), remediation (Weeks 35-36)
- Secrets rotation: automated 90-day rotation for all database credentials, API keys, TLS certs
- Disaster recovery: cross-region S3 replication, RDS automated snapshots to secondary region, DR runbook tested
- SLA enforcement: 99.9% uptime SLA with automated breach detection and customer notification
- Chaos engineering: weekly scheduled chaos experiments (pod failure, network partition, disk full)
- WAF: AWS WAF with custom rules for API abuse patterns, SQLi, XSS, path traversal
- SIEM: CloudTrail + GuardDuty → centralized security event pipeline → PagerDuty alerting
- Incident response: runbooks for all P0/P1 scenarios, on-call rotation, 15-minute response SLA
- Data classification: tagging all storage with sensitivity labels (PII, CONFIDENTIAL, PUBLIC)
- Vulnerability management: daily Trivy scans, weekly Grype scans, automated PR block on CRITICAL CVEs

**Exit Criteria:**
```
- Penetration test: all CRITICAL findings remediated, all HIGH findings remediated or accepted with plan
- DR test: full restore from backup completes in < 4 hours RTO, < 1 hour RPO demonstrated
- Chaos: system recovers to healthy state within 5 minutes of any single-service failure
- SOC 2 auditor engaged and evidence collection confirmed started
- GDPR: erasure request processed end-to-end in < 72 hours in staging
```

---

#### Stage 6: Scale, Multi-Region & Enterprise Features (Weeks 39–48+)

**Objective:** Cross $100K ARR, support enterprise contracts, and establish the architectural foundation for global scale.

**Deliverables:**
- Multi-region deployment: primary (us-east-1), secondary (eu-west-1), with latency-based Route 53 routing
- Aurora Global Database: cross-region read replicas, < 1s replication lag
- Enterprise features: private cloud deployment option (BYOC), VPC peering for enterprise customers
- Advanced SLA dashboard: per-customer SLA tracking, automated breach credits
- Conversion analytics: per-customer dashboards, engine performance breakdown, cost-per-conversion
- Enterprise SSO: SAML 2.0 IdP integration (Okta, Azure AD, PingFederate)
- Audit log API: structured, tamper-evident audit trail for all API operations
- Advanced engine features: custom fonts, header/footer templates, PDF/UA accessibility
- Dedicated worker pools: enterprise customers get isolated worker namespaces (K8s namespace isolation)
- SLA: 99.95% uptime for enterprise tier, 99.9% for Business tier
- CDN: CloudFront distribution for PDF delivery, signed URLs with 1-hour expiry

**Exit Criteria:**
```
- Multi-region: us-east-1 full failure results in automatic failover to eu-west-1 in < 5 minutes
- Enterprise SSO: SAML authentication flow works with Okta in staging
- Aurora Global: cross-region replication lag < 1s under production-equivalent load
- Dedicated pools: enterprise customer jobs never share compute with other customers
- ARR >= $100K (validated by Stripe dashboard)
```

---

## 4. Stage Dependency Graph

```
                    ┌─────────────────────────────────────────────────────────────────┐
                    │              CRITICAL PATH DEPENDENCY GRAPH                     │
                    └─────────────────────────────────────────────────────────────────┘

  ┌──────────┐
  │ STAGE 0  │  Foundation & Planning
  │  Wk 1-3  │  [Terraform, ADRs, Monorepo, Local Dev, CI/CD]
  └────┬─────┘
       │ MUST COMPLETE FULLY
       │ (no parallel start on Stage 1 until cluster + CI are green)
       ▼
  ┌──────────┐         ┌─────────────────────────────────────────┐
  │ STAGE 1  │────────▶│  PARALLEL: Security Baseline (Wk 4+)   │
  │  Wk 4-10 │         │  - Trivy scanning in CI                 │
  │  [Core   │         │  - Secrets management configured        │
  │  Infra + │         │  - Network policies enforced            │
  │  Chrom.] │         └─────────────────────────────────────────┘
  └────┬─────┘
       │ GATE: MVP conversion working, observable, resilient
       │ (Stage 2 engine work can begin W9 for engine images)
       ▼
  ┌──────────┐         ┌─────────────────────────────────────────┐
  │ STAGE 2  │         │  PARALLEL: Auth Service Design (Wk 11+) │
  │  Wk11-17 │────────▶│  - OAuth provider research              │
  │  [Multi- │         │  - Stripe account + webhook config      │
  │  Engine +│         │  - Kong plugin evaluation               │
  │  Queue]  │         └─────────────────────────────────────────┘
  └────┬─────┘
       │ GATE: All 5 engines operational, routing logic proven
       │
       ▼
  ┌──────────┐         ┌─────────────────────────────────────────┐
  │ STAGE 3  │         │  PARALLEL: Dashboard Wireframes (Wk18+) │
  │  Wk18-24 │────────▶│  - UX design for developer portal       │
  │  [Auth + │         │  - CLI UX research                      │
  │  Billing]│         │  - SDK language priorities              │
  └────┬─────┘         └─────────────────────────────────────────┘
       │ GATE: Revenue loop closed, billing accurate
       │
       ▼
  ┌──────────┐         ┌─────────────────────────────────────────┐
  │ STAGE 4  │         │  PARALLEL: Compliance Gap Analysis(W25+)│
  │  Wk25-31 │────────▶│  - SOC 2 readiness assessment           │
  │  [DX +   │         │  - GDPR gap analysis                    │
  │  Dashboard         │  - Pen test vendor selection            │
  │  + CLI]  │         └─────────────────────────────────────────┘
  └────┬─────┘
       │ GATE: Developer experience validated (< 10min to first call)
       │
       ▼
  ┌──────────┐         ┌─────────────────────────────────────────┐
  │ STAGE 5  │         │  PARALLEL: Multi-Region Architecture    │
  │  Wk32-38 │────────▶│  - Aurora Global DB evaluation          │
  │  [Hard-  │         │  - Route 53 latency routing design      │
  │  ening + │         │  - eu-west-1 infra provisioning begins  │
  │  Comply] │         └─────────────────────────────────────────┘
  └────┬─────┘
       │ GATE: Pen test remediated, DR validated, SOC 2 in progress
       │
       ▼
  ┌──────────┐
  │ STAGE 6  │  Scale, Multi-Region, Enterprise
  │  Wk39-48+│  [Aurora Global, SAML, Dedicated Pools, $100K ARR]
  └──────────┘

  LEGEND:
  ════  Critical path dependency (blocking)
  ────  Parallel workstream (non-blocking)
  GATE  Stage gate (explicit pass/fail review)
```

### 4.1 Non-Obvious Dependencies

Several dependencies are not immediately obvious from the stage sequence:

```
┌────────────────────────────────────────────────────────────────────────┐
│ HIDDEN DEPENDENCIES THAT BITE TEAMS                                    │
├─────────────────────────┬──────────────────────────────────────────────┤
│ Dependency              │ Why It Matters                               │
├─────────────────────────┼──────────────────────────────────────────────┤
│ gVisor syscall audit    │ Must validate BEFORE any engine goes to prod │
│ (Stage 1) →             │ Adding engines in Stage 2 without validated  │
│ Stage 2 engine work     │ sandbox = security debt that's hard to repay │
├─────────────────────────┼──────────────────────────────────────────────┤
│ Metering schema         │ Billing in Stage 3 requires the metering     │
│ (Stage 2) →             │ event schema from Stage 2 queue. Design the  │
│ Billing (Stage 3)       │ event envelope in Stage 2, not Stage 3.      │
├─────────────────────────┼──────────────────────────────────────────────┤
│ OpenAPI spec            │ SDKs in Stage 4 are generated from the spec. │
│ (Stage 3) →             │ Spec must be machine-readable and versioned  │
│ SDKs (Stage 4)          │ from the first public endpoint in Stage 3.   │
├─────────────────────────┼──────────────────────────────────────────────┤
│ Audit log schema        │ SOC 2 evidence requires audit logs from Day 1│
│ (Stage 1) →             │ of customer activity. Design the schema in   │
│ SOC 2 (Stage 5)         │ Stage 1, even if the SOC 2 audit is Stage 5. │
├─────────────────────────┼──────────────────────────────────────────────┤
│ K8s namespace isolation │ Enterprise dedicated pools (Stage 6) require │
│ (Stage 1) →             │ namespace-based isolation designed from the  │
│ Dedicated Pools (Stg 6) │ start. Retrofitting is a 4-week effort.      │
└─────────────────────────┴──────────────────────────────────────────────┘
```

---

## 5. Staffing Overview

### 5.1 Team Composition by Stage

```
┌──────────┬────────┬─────────────────────────────────────────────────────────┐
│ Stage    │ Total  │ Roles                                                   │
│          │ FTEs   │                                                         │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 0  │  3     │ CTO/Lead Architect (1), Senior Backend Eng (1),         │
│ Wk 1-3   │        │ DevOps/Platform Eng (1)                                 │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 1  │  5     │ + Backend Eng x2 (conversion pipeline, storage)         │
│ Wk 4-10  │        │ Core team: CTO, Sr Backend, DevOps, BE1, BE2            │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 2  │  7     │ + Python Eng (WeasyPrint worker)                        │
│ Wk 11-17 │        │ + QA/Performance Eng (benchmark suite, chaos)           │
│          │        │ Core + Python Eng + QA                                  │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 3  │  9     │ + Backend Eng (Auth/Billing specialist)                 │
│ Wk 18-24 │        │ + Security Eng (part-time → full-time from Stage 5)     │
│          │        │ All previous + Auth/Billing Eng + Security Eng          │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 4  │ 12     │ + Frontend Eng x2 (dashboard, portal)                   │
│ Wk 25-31 │        │ + Technical Writer (docs, API reference)                │
│          │        │ All previous + FE1 + FE2 + Tech Writer                  │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 5  │ 13     │ + Security Eng goes full-time                           │
│ Wk 32-38 │        │ (Security was part-time from Stage 3)                   │
│          │        │ Compliance consultant (contract, external)               │
├──────────┼────────┼─────────────────────────────────────────────────────────┤
│ Stage 6  │ 16+    │ + Platform Eng (multi-region infra)                     │
│ Wk 39-48+│        │ + Enterprise Sales Eng (solutions architecture)         │
│          │        │ + Backend Eng (enterprise features)                     │
│          │        │ Hiring driven by revenue and enterprise contract growth  │
└──────────┴────────┴─────────────────────────────────────────────────────────┘
```

### 5.2 Hiring Timeline and Budget Implications

```yaml
# Hiring plan with lead times
hiring_plan:
  pre_stage_0:  # Before Week 1
    - role: CTO / Lead Architect
      status: Founder or first hire — must be in place at Day 0
    - role: Senior Backend Engineer (Go)
      status: Hire 6-8 weeks before kickoff
    - role: DevOps / Platform Engineer (K8s, Terraform)
      status: Hire 6-8 weeks before kickoff

  pre_stage_1:  # By Week 3 (parallel with Stage 0)
    - role: Backend Engineer x2
      status: Begin recruiting Week 1, target start Week 4
      note: 4-week typical close time for senior engineers

  pre_stage_2:  # By Week 10
    - role: Python Engineer (conversion engine specialist)
      status: Begin recruiting Week 6, target start Week 11
    - role: QA / Performance Engineer
      status: Begin recruiting Week 7, target start Week 11

  pre_stage_3:  # By Week 17
    - role: Backend Engineer (Auth/Billing)
      status: Begin recruiting Week 12, target start Week 18
    - role: Security Engineer (part-time contractor)
      status: Begin recruiting Week 13, engage by Week 18

  pre_stage_4:  # By Week 24
    - role: Frontend Engineer x2 (React/TypeScript)
      status: Begin recruiting Week 18, target start Week 25
    - role: Technical Writer
      status: Begin recruiting Week 20, target start Week 25

  pre_stage_5:  # By Week 31
    - role: Security Engineer (convert to full-time)
      status: Conversion from contractor or new hire
    - role: Compliance Consultant (external, SOC 2 specialist)
      status: Engage Week 30 for Week 32 evidence collection start

  pre_stage_6:  # By Week 38
    - role: Platform Engineer (multi-region)
      status: Begin recruiting Week 33, target start Week 39
    - role: Enterprise Solutions Engineer
      status: Begin recruiting Week 35, target start Week 40
```

### 5.3 Contractor vs. Full-Time Strategy

```
┌─────────────────────────────┬──────────────┬──────────────────────────────┐
│ Function                    │ Model        │ Rationale                    │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ Core backend engineering    │ Full-time    │ Platform IP, institutional   │
│                             │              │ knowledge critical           │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ DevOps / Platform           │ Full-time    │ 24/7 operational ownership   │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ Security engineering        │ Contractor   │ Stage 3, then FT in Stage 5  │
│                             │ → Full-time  │                              │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ SOC 2 compliance consultant │ Contract     │ Specialized, time-bounded    │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ Technical writing           │ Full-time    │ Documentation is product     │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ Frontend engineering        │ Full-time    │ Dashboard is ongoing product │
├─────────────────────────────┼──────────────┼──────────────────────────────┤
│ Penetration testing         │ Contract     │ One-time + annual engagement │
│                             │ (external)   │                              │
└─────────────────────────────┴──────────────┴──────────────────────────────┘
```

---

## 6. Key Assumptions and Constraints

### 6.1 Technical Assumptions

```
┌────────┬──────────────────────────────────────────────────────┬──────────────────────────────────────┐
│ ID     │ Assumption                                           │ Risk if Wrong                        │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-01  │ AWS is the cloud provider. EKS 1.29+ with managed    │ Multi-cloud refactor: 6-8 week delay │
│        │ node groups. us-east-1 primary.                      │ per stage if switching providers.    │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-02  │ gVisor (runsc) provides adequate sandbox security     │ Replace with Kata Containers or      │
│        │ for all 5 conversion engines without performance      │ Firecracker: 3-4 week spike to re-  │
│        │ degradation > 20% vs. runc.                          │ evaluate and re-benchmark.           │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-03  │ RabbitMQ quorum queues provide sufficient throughput  │ Migrate to Apache Kafka: 4-6 week    │
│        │ at target scale (500 jobs/min).                       │ migration effort, schema changes.    │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-04  │ PostgreSQL 15 with PgBouncer (transaction mode)       │ Connection saturation at scale:      │
│        │ handles connection load at 12 services × 50 max       │ Migrate to Pgpool-II or evaluate     │
│        │ connections each.                                     │ CockroachDB (8-week effort).         │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-05  │ Chromium/Puppeteer version compatibility with gVisor  │ Pin to specific Chromium version,    │
│        │ remains stable across minor version updates.          │ add update validation pipeline.      │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-06  │ S3 provides sufficient throughput for storage service │ Evaluate Cloudflare R2 or min.io     │
│        │ (3,500 PUT/s, 5,500 GET/s per prefix).                │ at scale if S3 limits hit.           │
├────────┼──────────────────────────────────────────────────────┼──────────────────────────────────────┤
│ TA-07  │ Kong OSS (not Kong Enterprise) is sufficient through  │ Kong Enterprise license: ~$50K/yr.   │
│        │ Stage 5. Enterprise features evaluate in Stage 6.     │ Build custom plugin instead.         │
└────────┴──────────────────────────────────────────────────────┴──────────────────────────────────────┘
```

### 6.2 Business Constraints

```
┌────────┬──────────────────────────────────────────────────────────────────────────────────┐
│ ID     │ Constraint                                                                       │
├────────┼──────────────────────────────────────────────────────────────────────────────────┤
│ BC-01  │ Infrastructure budget: < $8,000/month through Stage 3. Scale budget with revenue │
│        │ thereafter. Target: infra cost < 20% of MRR at Stage 6.                          │
├────────┼──────────────────────────────────────────────────────────────────────────────────┤
│ BC-02  │ Public beta launch no later than Week 28. Board/investor commitment.             │
├────────┼──────────────────────────────────────────────────────────────────────────────────┤
│ BC-03  │ SOC 2 Type II report in hand before signing any enterprise contract > $50K ARR. │
├────────┼──────────────────────────────────────────────────────────────────────────────────┤
│ BC-04  │ EU data residency must be available for European enterprise prospects by Stage 6.│
├────────┼──────────────────────────────────────────────────────────────────────────────────┤
│ BC-05  │ No open-source license with copyleft (GPL) in the conversion pipeline itself.   │
│        │ LibreOffice (LGPL) acceptable with dynamic linking strategy.                     │
└────────┴──────────────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Explicit Non-Assumptions (Things We Are NOT Assuming)

- **We do NOT assume** the team has existing K8s operational experience. Stage 0 includes a mandatory 2-day K8s operations workshop.
- **We do NOT assume** Stripe handles all billing edge cases. Custom metering aggregation is required for the usage-based pricing model.
- **We do NOT assume** gVisor is pre-configured correctly in any managed K8s offering. Stage 1 includes explicit gVisor RuntimeClass validation.
- **We do NOT assume** the conversion engines produce pixel-identical output across versions. The test suite must include visual regression testing from Stage 2 onward.

---

## 7. Success Metrics and OKRs

### 7.1 Program-Level OKRs (12-Month Horizon)

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ OBJECTIVE 1: Deliver a production-grade conversion platform by Month 9              │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ KR1.1: All 5 conversion engines operational in production by Week 17                │
│ KR1.2: p95 conversion latency < 5s for HTML→PDF (< 100KB) in production            │
│ KR1.3: System availability >= 99.9% measured over any 30-day window from Week 25   │
│ KR1.4: Zero P0 incidents resulting in data loss in production                       │
│ KR1.5: DR failover validated: RTO < 4 hours, RPO < 1 hour                          │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ OBJECTIVE 2: Establish developer trust and adoption                                 │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ KR2.1: Time-to-first-conversion (new signup) < 10 minutes (measured Week 28+)      │
│ KR2.2: SDK published for TypeScript, Python, and Go by Week 31                     │
│ KR2.3: 100% of API endpoints documented with working code examples                 │
│ KR2.4: Developer NPS >= 40 at public beta launch                                   │
│ KR2.5: 500 active API keys within 60 days of public beta                           │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ OBJECTIVE 3: Close the revenue loop and reach initial ARR targets                  │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ KR3.1: Billing system live with Stripe by Week 24                                  │
│ KR3.2: >= 50 paying customers within 30 days of billing launch                     │
│ KR3.3: $10K MRR within 60 days of public beta                                      │
│ KR3.4: $100K ARR by end of Stage 6 (Week 48)                                       │
│ KR3.5: Churn rate < 5% monthly for paying customers                                │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ OBJECTIVE 4: Achieve security and compliance maturity                               │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ KR4.1: Zero CRITICAL CVEs in production container images (continuous from Stage 1) │
│ KR4.2: External penetration test completed with all CRITICAL findings remediated   │
│ KR4.3: SOC 2 Type II audit initiated by Week 32 (90-day window)                   │
│ KR4.4: GDPR erasure request processed within 72 hours (automated pipeline)        │
│ KR4.5: MTTR for P1 incidents < 30 minutes from detection to resolution            │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Stage-Level Health Metrics Dashboard

The following metrics are tracked in real-time from Stage 1 onward. All metrics are exposed via Prometheus and visualized in Grafana. The table below defines the target values at the end of each stage.

```
METRIC                          │ Stage 1  │ Stage 2  │ Stage 3  │ Stage 4  │ Stage 5  │ Stage 6
────────────────────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┼──────────
Conversion success rate         │ > 99.0%  │ > 99.5%  │ > 99.5%  │ > 99.7%  │ > 99.9%  │ > 99.9%
p95 latency (HTML→PDF, <100KB) │ < 8s     │ < 6s     │ < 5s     │ < 5s     │ < 4s     │ < 3s
Queue depth (normal queue)      │ < 100    │ < 50     │ < 30     │ < 20     │ < 10     │ < 10
Worker utilization (target)     │ 60-70%   │ 60-70%   │ 65-75%   │ 65-75%   │ 70-80%   │ 70-80%
System availability (30-day)    │ N/A      │ > 99.0%  │ > 99.5%  │ > 99.9%  │ > 99.9%  │ > 99.95%
MTTR P1 incident               │ < 2hr    │ < 60min  │ < 45min  │ < 30min  │ < 20min  │ < 15min
CI/CD pipeline duration        │ < 15min  │ < 12min  │ < 12min  │ < 15min  │ < 15min  │ < 15min
Test coverage (unit)           │ > 60%    │ > 70%    │ > 75%    │ > 80%    │ > 85%    │ > 85%
Security scan: HIGH CVEs       │ 0        │ 0        │ 0        │ 0        │ 0        │ 0
Infra cost / conversion        │ $0.012   │ $0.009   │ $0.007   │ $0.006   │ $0.005   │ $0.004
```

### 7.3 Weekly Cadence and Reporting

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ WEEKLY OPERATING RHYTHM                                                      │
├──────────────┬───────────────────────────────────────────────────────────────┤
│ Monday 9AM   │ Engineering standup: blockers, stage progress, hiring updates  │
├──────────────┼───────────────────────────────────────────────────────────────┤
│ Wednesday    │ Architecture review: ADR proposals, spike results, tech debt   │
├──────────────┼───────────────────────────────────────────────────────────────┤
│ Friday 4PM   │ Weekly metrics review: Grafana dashboards, OKR progress,       │
│              │ security scan results, on-call incident summary                │
├──────────────┼───────────────────────────────────────────────────────────────┤
│ Monthly      │ Stage gate review (when applicable), investor/board update,    │
│              │ hiring pipeline review, cost/budget review                     │
└──────────────┴───────────────────────────────────────────────────────────────┘
```

---

## 8. How to Use This Roadmap

This document is structured to be read sequentially for first-time readers and used as a reference for execution teams. Each subsequent section of this roadmap drills into a single stage with week-by-week task breakdowns, code templates, configuration files, and acceptance test specifications.

**For Engineering Managers:** Read Stage N's section at the start of that stage. Use the weekly breakdown as a sprint planning input. Do not treat it as a fixed schedule — adjust based on velocity — but treat the gate criteria as non-negotiable.

**For Individual Contributors:** Jump to the week you're executing. Each task specifies the service, the file, the expected output, and in most cases, a starter code pattern or configuration snippet. If a task references an ADR, that ADR is in `docs/adr/` in the monorepo.

**For the CTO / Lead Architect:** Your primary job is to maintain stage gate integrity, resolve cross-service API contract disputes before they create rework, and ensure the parallel workstreams (security, compliance, observability) are not treated as second-class citizens relative to feature work.

**Living Document Protocol:**

```bash
# All roadmap changes require a PR with:
# 1. Reason for change (business or technical driver)
# 2. Impact assessment (which stages and KRs are affected)
# 3. Approval from CTO + Engineering Manager
# 4. Update to CHANGELOG.md in docs/roadmap/

git log --oneline docs/roadmap/
# Every significant change is traceable
```

> **The single most important principle in this roadmap:** No stage gate is a bureaucratic checkpoint. Each gate exists because the next stage has a dependency on the previous stage's work being correct, observable, and resilient. Cutting corners at a gate means carrying hidden debt into the next stage, where it compounds. Ship clean, gate hard, move fast.

---

*End of Section 1: Executive Summary & Roadmap Overview*

*Next: Section 2 — Stage 0: Foundation & Planning (Weeks 1–3) — Monorepo structure, CI/CD pipeline, Terraform module library, Kubernetes cluster bootstrap, team onboarding, ADR catalog.*

---

# Stage 0 — Foundation & Planning (Weeks 1–3)

## Overview

Stage 0 is the most leveraged investment the DocForge team will make. Every hour spent here eliminates ten hours of rework downstream. The goal is not to write production code — it is to establish the conditions under which production code can be written safely, consistently, and at velocity. By the end of Week 3, every engineer must be able to clone the repository, run `make dev-up`, and have a fully functional local environment with all services, queues, and databases running. Every architectural decision must be documented with its reasoning and rejected alternatives. Every external dependency must be threat-modeled.

This is a zero-tolerance zone for ambiguity. Vague decisions made in Stage 0 become expensive bugs in Stage 3.

---

## 1. Purpose & Goals

### Primary Objectives

1. **Eliminate decision debt** — Make all major architectural, language, framework, and tooling decisions now, document them as ADRs, and lock them. Reopening these decisions in Stage 2 carries a 3x cost multiplier.
2. **Standardize the development experience** — Every engineer, regardless of local OS, must have an identical, reproducible development environment. "Works on my machine" is not acceptable.
3. **Establish quality gates** — Define what "done" means at every level: commit, PR, merge, release. Enforce these automatically.
4. **Design before building** — Complete the OpenAPI spec, database schema, and message queue topology before any service code is written. These are contracts. Breaking them later means breaking teams.
5. **Bootstrap infrastructure foundations** — Terraform modules, container registry, CI/CD skeleton, and secret management must be operational before Stage 1 begins.
6. **Security from day zero** — The threat model and dependency scanning must be in place before the first line of application code is committed.

### Success Definition

Stage 0 is complete when:
- All ADRs are written, reviewed, and merged
- `make dev-up` brings up 100% of local services in under 5 minutes
- CI pipeline runs in under 8 minutes on a cold cache
- OpenAPI 3.1 spec passes validation with zero errors
- ERD is reviewed and signed off by two senior engineers
- RabbitMQ topology is documented and provisioned via Terraform
- All team members have passed a local environment smoke test

---

## 2. Staffing & Team Structure

### Headcount (Weeks 1–3)

| Role | Count | FTE | Primary Accountability |
|------|-------|-----|------------------------|
| Engineering Manager / Tech Lead | 1 | 1.0 | ADRs, architecture, unblocking |
| Backend Engineer (Senior) | 1 | 1.0 | Repo setup, coding standards, schema design |
| Backend Engineer (Mid) | 1 | 1.0 | Tech stack POCs, message queue topology |
| Frontend / UI Engineer | 1 | 1.0 | Design system, component POC, dashboard wireframes |
| DevOps / Platform Engineer | 1 | 1.0 | IaC, CI/CD, container registry, dev environment |
| Product Manager | 1 | 1.0 | PRDs, user stories, acceptance criteria |
| QA Engineer | 1 | 1.0 | Test framework selection, test plan, quality gates |
| Security Consultant | 1 | 0.5 | Threat model, secret management, dependency scanning |

**Total: 7.5 FTE for 3 weeks**

### RACI Matrix for Stage 0 Deliverables

| Deliverable | Responsible | Accountable | Consulted | Informed |
|-------------|-------------|-------------|-----------|----------|
| Technology selection matrix | Tech Lead | Tech Lead | All Eng | PM |
| Repository structure | Sr. Backend | Tech Lead | DevOps | All |
| CI/CD pipeline | DevOps | DevOps | Sr. Backend | All |
| Dev environment | DevOps | DevOps | All Eng | All |
| ADRs | Tech Lead + Sr. Backend | Tech Lead | All Eng | PM, QA |
| OpenAPI spec | Sr. Backend | Tech Lead | PM, Frontend | QA |
| Database schema | Sr. Backend | Tech Lead | Mid Backend | QA |
| MQ topology | Mid Backend | Tech Lead | DevOps | Sr. Backend |
| IaC bootstrap | DevOps | DevOps | Tech Lead | All |
| Threat model | Security | Security | Tech Lead, DevOps | All |
| Test strategy | QA | QA | Tech Lead | PM |
| PRDs / User stories | PM | PM | Tech Lead, Frontend | All |

---

## 3. Technology Selection Matrix

### Language & Runtime Decisions

| Component | Language | Runtime | Framework | Rationale |
|-----------|----------|---------|-----------|----------|
| API Gateway Service | TypeScript | Node.js 20 LTS | Fastify 4.x | Low-latency I/O, rich ecosystem, Kong plugin compatibility |
| Auth Service | Go 1.22 | Native | Chi router + jwt-go | Single binary, low memory footprint, crypto stdlib |
| Conversion Orchestrator | Go 1.22 | Native | Chi + RabbitMQ amqp091-go | Goroutine concurrency model maps perfectly to job orchestration |
| Engine Manager | Go 1.22 | Native | Chi | Same rationale; manages engine lifecycle |
| Worker Pool (all engines) | Go 1.22 | Native | Custom | Workers are long-running processes; Go goroutines + channels |
| Webhook Service | Go 1.22 | Native | Chi | Outbound HTTP fan-out, Go http.Client with retry |
| Billing Service | TypeScript | Node.js 20 LTS | Fastify + Stripe SDK | Stripe SDK is TypeScript-native; type safety for financial logic |
| Storage Service | Go 1.22 | Native | Chi + aws-sdk-go-v2 | S3 streaming via Go io.Reader without buffering |
| Dashboard (Frontend) | TypeScript | Node.js 20 LTS | Next.js 14 (App Router) | SSR for SEO on marketing pages, React for dashboard |
| IaC | HCL | Terraform 1.7 | — | Industry standard, provider ecosystem |
| Container Orchestration | — | Kubernetes 1.29 | Helm 3.14 | Existing architecture decision |

### Framework Deep-Dive: Fastify vs Express vs Hono

```
Benchmark results (req/sec, Node.js 20, MacBook M2):
┌─────────────┬──────────┬─────────┬──────────┐
│ Framework   │ req/sec  │ Latency │ Memory   │
├─────────────┼──────────┼─────────┼──────────┤
│ Hono        │ 312,000  │ 0.32ms  │ 18MB     │
│ Fastify 4   │ 298,000  │ 0.33ms  │ 22MB     │
│ Express 4   │ 89,000   │ 1.12ms  │ 31MB     │
│ Koa 2       │ 116,000  │ 0.86ms  │ 26MB     │
└─────────────┴──────────┴─────────┴──────────┘
Decision: Fastify — mature plugin ecosystem (auth, rate-limit, swagger),
JSON Schema validation built-in, better than Hono for our use case.
```

### Database Driver Decisions

- **Go services → pgx v5** (not database/sql wrapper) — native PostgreSQL protocol, prepared statement caching, COPY support
- **TypeScript services → Drizzle ORM** (not Prisma) — zero-runtime overhead, SQL-first, schema as code, no code generation step
- **Redis client → go-redis v9** (Go), **ioredis** (TypeScript)
- **Schema migrations → golang-migrate** with embedded SQL files

---

## 4. Repository Structure

### Decision: Monorepo with Turborepo

**ADR-001: Monorepo over Polyrepo**

Rationale:
- Single source of truth for all API contracts (OpenAPI spec, Protobuf if needed later)
- Atomic commits across service boundaries (schema migration + consumer code in one PR)
- Shared tooling configuration (ESLint, Prettier, golangci-lint) with single version pinning
- Simplified dependency graph visibility via Turborepo's `--affected` flag
- Easier onboarding (one clone, one `make dev-up`)

Rejected: Polyrepo — excessive overhead for a team of 7, cross-repo PRs are painful, versioning shared libraries becomes a job in itself at this stage.

### Complete Repository Layout

```
docforge/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                    # Main CI pipeline
│   │   ├── security-scan.yml         # Trivy + Snyk on PRs
│   │   ├── release.yml               # Tag-triggered release pipeline
│   │   └── dependabot.yml            # Automated dependency updates
│   ├── CODEOWNERS                    # Auto-assign reviewers
│   ├── pull_request_template.md
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── .devcontainer/
│   ├── devcontainer.json             # VSCode Dev Container config
│   └── Dockerfile                    # Dev container image
├── apps/
│   ├── api-gateway/                  # TypeScript/Fastify
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   ├── plugins/
│   │   │   ├── middleware/
│   │   │   └── index.ts
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── auth-service/                 # Go
│   │   ├── cmd/server/main.go
│   │   ├── internal/
│   │   │   ├── handlers/
│   │   │   ├── repository/
│   │   │   ├── domain/
│   │   │   └── middleware/
│   │   ├── Dockerfile
│   │   └── go.mod
│   ├── orchestrator/                 # Go
│   ├── engine-manager/               # Go
│   ├── worker-chromium/              # Go
│   ├── worker-weasyprint/            # Go
│   ├── worker-pagedjs/               # Go
│   ├── worker-libreoffice/           # Go
│   ├── webhook-service/              # Go
│   ├── billing-service/              # TypeScript/Fastify
│   ├── storage-service/              # Go
│   └── dashboard/                   # Next.js 14
│       ├── app/
│       ├── components/
│       ├── lib/
│       └── package.json
├── packages/
│   ├── openapi-spec/
│   │   ├── docforge-api-v1.yaml      # Canonical OpenAPI 3.1 spec
│   │   └── validate.sh               # Spectral linting script
│   ├── db-migrations/
│   │   ├── migrations/
│   │   │   ├── 000001_init_schema.up.sql
│   │   │   ├── 000001_init_schema.down.sql
│   │   │   └── ...
│   │   └── migrate.sh
│   ├── shared-go/                    # Shared Go library
│   │   ├── pkg/
│   │   │   ├── logger/               # Zerolog wrapper
│   │   │   ├── tracing/              # OpenTelemetry setup
│   │   │   ├── errors/               # Domain error types
│   │   │   ├── health/               # Health check handler
│   │   │   └── rabbitmq/             # AMQP client wrapper
│   │   └── go.mod
│   ├── shared-ts/                    # Shared TypeScript library
│   │   ├── src/
│   │   │   ├── types/                # Generated from OpenAPI spec
│   │   │   ├── errors/
│   │   │   └── logger/
│   │   └── package.json
│   └── ui-components/               # Shared React component library
│       ├── src/
│       ├── stories/                  # Storybook
│       └── package.json
├── infra/
│   ├── terraform/
│   │   ├── modules/
│   │   │   ├── eks/                  # AWS EKS cluster
│   │   │   ├── rds/                  # PostgreSQL on RDS
│   │   │   ├── elasticache/          # Redis cluster
│   │   │   ├── s3/                   # Storage buckets
│   │   │   ├── rabbitmq/             # Amazon MQ or self-hosted
│   │   │   ├── ecr/                  # Container registries
│   │   │   └── vpc/                  # Network topology
│   │   ├── environments/
│   │   │   ├── dev/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   └── terraform.tfvars
│   │   │   ├── staging/
│   │   │   └── prod/
│   │   └── shared/
│   │       └── backend.tf            # S3 remote state
│   ├── helm/
│   │   ├── docforge/                 # Umbrella chart
│   │   └── charts/                   # Per-service charts
│   ├── k8s/
│   │   ├── namespaces/
│   │   ├── rbac/
│   │   └── network-policies/
│   └── docker/
│       └── docker-compose.yml        # Local development
├── docs/
│   ├── adr/
│   │   ├── ADR-001-monorepo.md
│   │   ├── ADR-002-language-choices.md
│   │   ├── ADR-003-message-queue.md
│   │   ├── ADR-004-database-orm.md
│   │   ├── ADR-005-api-gateway.md
│   │   └── ADR-006-auth-strategy.md
│   ├── threat-model/
│   │   └── STRIDE-analysis.md
│   ├── runbooks/
│   ├── architecture/
│   │   └── system-diagram.md
│   └── testing/
│       └── test-strategy.md
├── scripts/
│   ├── setup.sh                      # First-time developer setup
│   ├── seed-db.sh                    # Seed local database
│   ├── generate-types.sh             # OpenAPI → TypeScript types
│   └── check-tools.sh               # Verify required tools installed
├── turbo.json                        # Turborepo pipeline config
├── Makefile                          # Top-level developer commands
├── .golangci.yml                     # Go linter config
├── .eslintrc.js                      # ESLint config (shared)
├── .prettierrc                       # Prettier config
├── commitlint.config.js              # Conventional commits
├── pnpm-workspace.yaml               # PNPM workspaces
└── go.work                           # Go workspace file
```

### Makefile Targets

```makefile
# Makefile — DocForge Monorepo
.PHONY: help dev-up dev-down dev-logs build test lint fmt migrate-up migrate-down

SHELL := /bin/bash
DOCKER_COMPOSE := docker compose -f infra/docker/docker-compose.yml
MIGRATE := docker run --rm --network docforge-local \
  -v $(PWD)/packages/db-migrations/migrations:/migrations \
  migrate/migrate

help: ## Show this help message
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

dev-up: ## Start all local development services
	@echo "→ Starting DocForge local stack..."
	$(DOCKER_COMPOSE) up -d --build
	@echo "→ Waiting for services to be healthy..."
	@./scripts/wait-healthy.sh
	@make migrate-up
	@echo "✓ Stack ready. API at http://localhost:3000"

dev-down: ## Stop all local development services
	$(DOCKER_COMPOSE) down -v

dev-logs: ## Tail logs from all services
	$(DOCKER_COMPOSE) logs -f --tail=100

dev-logs-svc: ## Tail logs from specific service: make dev-logs-svc SVC=orchestrator
	$(DOCKER_COMPOSE) logs -f --tail=100 $(SVC)

build: ## Build all Docker images
	pnpm turbo run build

test: ## Run all tests
	pnpm turbo run test
	go test ./... -race -count=1

test-unit: ## Run unit tests only
	go test ./... -short -race -count=1

test-integration: ## Run integration tests (requires dev stack)
	go test ./... -run Integration -race -count=1

lint: ## Run all linters
	golangci-lint run ./...
	pnpm turbo run lint

fmt: ## Format all code
	gofmt -w -s ./
	goimports -w ./
	pnpm prettier --write .

migrate-up: ## Run all pending database migrations
	$(MIGRATE) -path=/migrations -database \
	"postgres://docforge:secret@localhost:5432/docforge?sslmode=disable" up

migrate-down: ## Rollback last migration
	$(MIGRATE) -path=/migrations -database \
	"postgres://docforge:secret@localhost:5432/docforge?sslmode=disable" down 1

migrate-create: ## Create new migration: make migrate-create NAME=add_webhook_table
	$(MIGRATE) create -ext sql -dir packages/db-migrations/migrations -seq $(NAME)

generate: ## Run all code generators
	@./scripts/generate-types.sh
	sqlc generate
	go generate ./...

setup: ## First-time developer setup
	@./scripts/check-tools.sh
	@./scripts/setup.sh

security-scan: ## Run security scanners
	trivy fs --exit-code 1 --severity HIGH,CRITICAL .
	gosec ./...

ci-check: lint test security-scan ## Run full CI check suite locally
```

---

## 5. Docker Compose Local Environment

```yaml
# infra/docker/docker-compose.yml
version: "3.9"

networks:
  docforge-local:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

volumes:
  postgres-data:
  redis-data:
  rabbitmq-data:
  minio-data:

services:
  # ─── Data Layer ───────────────────────────────────────────────────────────
  postgres:
    image: postgres:16.2-alpine
    container_name: docforge-postgres
    environment:
      POSTGRES_USER: docforge
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: docforge
      POSTGRES_INITDB_ARGS: "--auth-host=scram-sha-256"
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-scripts/postgres:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
    networks:
      - docforge-local
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U docforge -d docforge"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7.2-alpine
    container_name: docforge-redis
    command: >
      redis-server
      --requirepass secret
      --maxmemory 512mb
      --maxmemory-policy allkeys-lru
      --appendonly yes
    volumes:
      - redis-data:/data
    ports:
      - "6379:6379"
    networks:
      - docforge-local
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "secret", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

  rabbitmq:
    image: rabbitmq:3.13-management-alpine
    container_name: docforge-rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: docforge
      RABBITMQ_DEFAULT_PASS: secret
      RABBITMQ_DEFAULT_VHOST: docforge
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      - ./rabbitmq/definitions.json:/etc/rabbitmq/definitions.json:ro
      - ./rabbitmq/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf:ro
    ports:
      - "5672:5672"
      - "15672:15672"  # Management UI
    networks:
      - docforge-local
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      timeout: 10s
      retries: 10

  minio:
    image: minio/minio:RELEASE.2024-03-15T01-07-19Z
    container_name: docforge-minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin123
    volumes:
      - minio-data:/data
    ports:
      - "9000:9000"
      - "9001:9001"  # Console UI
    networks:
      - docforge-local
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ─── Application Services ─────────────────────────────────────────────────
  api-gateway:
    build:
      context: ../../apps/api-gateway
      dockerfile: Dockerfile
      target: development
    container_name: docforge-api-gateway
    environment:
      NODE_ENV: development
      PORT: 3000
      DATABASE_URL: postgres://docforge:secret@postgres:5432/docforge
      REDIS_URL: redis://:secret@redis:6379
      RABBITMQ_URL: amqp://docforge:secret@rabbitmq:5672/docforge
      AUTH_SERVICE_URL: http://auth-service:8081
      LOG_LEVEL: debug
    ports:
      - "3000:3000"
    volumes:
      - ../../apps/api-gateway/src:/app/src  # Hot reload
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - docforge-local
    restart: unless-stopped

  auth-service:
    build:
      context: ../../apps/auth-service
      dockerfile: Dockerfile
      target: development
    container_name: docforge-auth-service
    environment:
      PORT: 8081
      DATABASE_URL: postgres://docforge:secret@postgres:5432/docforge
      REDIS_URL: redis://:secret@redis:6379
      JWT_SECRET: dev-jwt-secret-change-in-prod
      JWT_EXPIRY: 15m
      REFRESH_EXPIRY: 7d
    ports:
      - "8081:8081"
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - docforge-local

  orchestrator:
    build:
      context: ../../apps/orchestrator
      dockerfile: Dockerfile
      target: development
    container_name: docforge-orchestrator
    environment:
      PORT: 8082
      DATABASE_URL: postgres://docforge:secret@postgres:5432/docforge
      REDIS_URL: redis://:secret@redis:6379
      RABBITMQ_URL: amqp://docforge:secret@rabbitmq:5672/docforge
      ENGINE_MANAGER_URL: http://engine-manager:8083
      STORAGE_SERVICE_URL: http://storage-service:8084
    ports:
      - "8082:8082"
    depends_on:
      postgres:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    networks:
      - docforge-local

  # ─── Observability ────────────────────────────────────────────────────────
  prometheus:
    image: prom/prometheus:v2.51.0
    container_name: docforge-prometheus
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"
    networks:
      - docforge-local

  grafana:
    image: grafana/grafana:10.4.0
    container_name: docforge-grafana
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    ports:
      - "3001:3000"
    networks:
      - docforge-local

  jaeger:
    image: jaegertracing/all-in-one:1.56
    container_name: docforge-jaeger
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
    ports:
      - "16686:16686"  # UI
      - "4317:4317"    # OTLP gRPC
      - "4318:4318"    # OTLP HTTP
    networks:
      - docforge-local
```

---

## 6. CI/CD Pipeline

### Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        GitHub Actions CI Pipeline                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  git push / PR ──► TRIGGER                                               │
│                        │                                                 │
│                        ▼                                                 │
│              ┌─────────────────┐                                         │
│              │   VALIDATION    │  ~90s                                   │
│              │  - Commit lint  │                                         │
│              │  - Branch name  │                                         │
│              │  - PR template  │                                         │
│              └────────┬────────┘                                         │
│                       │                                                  │
│          ┌────────────┼────────────┐                                     │
│          ▼            ▼            ▼                                     │
│   ┌─────────────┐ ┌──────────┐ ┌──────────────┐                         │
│   │ LINT & FMT  │ │ SECURITY │ │ STATIC ANAL. │  (parallel) ~2min       │
│   │ golangci    │ │ Trivy FS │ │ go vet       │                         │
│   │ ESLint      │ │ Snyk     │ │ staticcheck  │                         │
│   │ Prettier    │ │ gosec    │ │ TypeScript   │                         │
│   └──────┬──────┘ └────┬─────┘ └──────┬───────┘                        │
│          └─────────────┼──────────────┘                                  │
│                        ▼                                                 │
│              ┌─────────────────┐                                         │
│              │   UNIT TESTS    │  ~3min                                  │
│              │  go test -race  │                                         │
│              │  jest --ci      │                                         │
│              │  Coverage >80%  │                                         │
│              └────────┬────────┘                                         │
│                       │                                                  │
│              ┌─────────────────┐                                         │
│              │  BUILD IMAGES   │  ~2min (cache hit) / ~8min (cold)       │
│              │  docker buildx  │                                         │
│              │  multi-platform │                                         │
│              │  amd64 + arm64  │                                         │
│              └────────┬────────┘                                         │
│                       │                                                  │
│          ┌────────────┴────────────┐                                     │
│          ▼                         ▼                                     │
│   ┌─────────────┐       ┌──────────────────┐                            │
│   │ PUSH TO ECR │       │ INTEGRATION TEST  │  (main branch only)       │
│   │ :sha tag    │       │ docker-compose up  │                           │
│   │ :latest tag │       │ API smoke tests    │                           │
│   └─────────────┘       └────────┬─────────┘                            │
│                                  │                                       │
│                         ┌────────▼─────────┐                            │
│                         │  DEPLOY TO DEV   │  (main branch only)        │
│                         │  helm upgrade    │                             │
│                         │  --atomic        │                             │
│                         └──────────────────┘                            │
│                                                                          │
│  Total target: < 8 minutes on cache hit                                 │
└─────────────────────────────────────────────────────────────────────────┘
```

### GitHub Actions Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

env:
  GO_VERSION: "1.22"
  NODE_VERSION: "20"
  PNPM_VERSION: "9"
  REGISTRY: ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com

jobs:
  validate:
    name: Validate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Validate commit messages
        uses: wagoid/commitlint-github-action@v6
        with:
          configFile: commitlint.config.js

      - name: Validate OpenAPI spec
        run: |
          npm install -g @stoplight/spectral-cli@6
          spectral lint packages/openapi-spec/docforge-api-v1.yaml \
            --ruleset packages/openapi-spec/.spectral.yaml \
            --fail-severity error

  lint:
    name: Lint & Format
    runs-on: ubuntu-latest
    needs: validate
    steps:
      - uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: true

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: ${{ env.PNPM_VERSION }}

      - name: Install Node dependencies
        run: pnpm install --frozen-lockfile

      - name: Go lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: v1.57
          args: --timeout 5m
          working-directory: .

      - name: TypeScript lint
        run: pnpm turbo run lint --filter='./apps/*' --filter='./packages/*'

      - name: Check formatting
        run: |
          gofmt -l . | grep -q . && echo 'Go files not formatted' && exit 1 || true
          pnpm prettier --check .

  security:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: validate
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          scan-ref: .
          exit-code: 1
          severity: HIGH,CRITICAL
          format: sarif
          output: trivy-results.sarif

      - name: Upload Trivy results
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: trivy-results.sarif

      - name: Run gosec
        uses: securego/gosec@master
        with:
          args: ./...

  test:
    name: Tests
    runs-on: ubuntu-latest
    needs: [lint, security]
    services:
      postgres:
        image: postgres:16.2-alpine
        env:
          POSTGRES_USER: docforge
          POSTGRES_PASSWORD: secret
          POSTGRES_DB: docforge_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7.2-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: true

      - name: Run migrations
        run: |
          go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest
          migrate -path packages/db-migrations/migrations \
            -database "postgres://docforge:secret@localhost:5432/docforge_test?sslmode=disable" up

      - name: Run Go tests
        run: |
          go test ./... -race -count=1 -timeout 10m \
            -coverprofile=coverage.out \
            -covermode=atomic
          go tool cover -func=coverage.out | tail -1

      - name: Enforce coverage threshold
        run: |
          COVERAGE=$(go tool cover -func=coverage.out | tail -1 | awk '{print $3}' | sed 's/%//')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80% threshold"
            exit 1
          fi

      - name: Run TypeScript tests
        run: pnpm turbo run test --filter='./apps/*' -- --ci --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: coverage.out
          token: ${{ secrets.CODECOV_TOKEN }}

  build:
    name: Build Images
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
    strategy:
      matrix:
        service:
          - api-gateway
          - auth-service
          - orchestrator
          - engine-manager
          - worker-chromium
          - worker-weasyprint
          - webhook-service
          - billing-service
          - storage-service
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1

      - name: Login to ECR
        uses: aws-actions/amazon-ecr-login@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: apps/${{ matrix.service }}
          push: true
          platforms: linux/amd64,linux/arm64
          tags: |
            ${{ env.REGISTRY }}/docforge/${{ matrix.service }}:${{ github.sha }}
            ${{ env.REGISTRY }}/docforge/${{ matrix.service }}:latest
          cache-from: type=gha,scope=${{ matrix.service }}
          cache-to: type=gha,mode=max,scope=${{ matrix.service }}
          labels: |
            org.opencontainers.image.revision=${{ github.sha }}
            org.opencontainers.image.created=${{ steps.meta.outputs.created }}
```

---

## 7. Database Schema Design

### Entity Relationship Diagram

```
┌──────────────┐     ┌──────────────────┐     ┌────────────────┐
│    users     │────<│   api_keys       │     │  organizations │
│──────────────│     │──────────────────│     │────────────────│
│ id (uuid)    │     │ id (uuid)        │     │ id (uuid)      │
│ org_id (fk)  │>────│ user_id (fk)     │     │ name           │
│ email        │     │ key_hash         │     │ slug           │
│ password_hash│     │ key_prefix       │     │ plan_id (fk)   │
│ role         │     │ name             │     │ created_at     │
│ created_at   │     │ scopes[]         │     └────────┬───────┘
└──────┬───────┘     │ last_used_at     │              │
       │             │ expires_at       │              │
       │             └──────────────────┘     ┌────────▼───────┐
       │                                      │     plans      │
       │             ┌──────────────────┐     │────────────────│
       │             │   conversions    │     │ id (uuid)      │
       └────────────<│──────────────────│     │ name           │
                     │ id (uuid)        │     │ monthly_limit  │
                     │ user_id (fk)     │     │ price_cents    │
                     │ org_id (fk)      │     │ features jsonb │
                     │ status           │     └────────────────┘
                     │ engine           │
                     │ input_format     │     ┌────────────────┐
                     │ output_format    │     │    webhooks    │
                     │ input_url        │     │────────────────│
                     │ output_url       │     │ id (uuid)      │
                     │ options jsonb    │     │ user_id (fk)   │
                     │ priority (0-10)  │     │ url            │
                     │ attempts         │     │ secret_hash    │
                     │ error_message    │     │ events[]       │
                     │ started_at       │     │ is_active      │
                     │ completed_at     │     └────────┬───────┘
                     │ created_at       │              │
                     │ expires_at       │     ┌────────▼───────┐
                     └──────────────────┘     │ webhook_events │
                                              │────────────────│
                     ┌──────────────────┐     │ id (uuid)      │
                     │  usage_records   │     │ webhook_id(fk) │
                     │──────────────────│     │ conversion_id  │
                     │ id (uuid)        │     │ event_type     │
                     │ user_id (fk)     │     │ payload jsonb  │
                     │ org_id (fk)      │     │ status         │
                     │ period_start     │     │ attempts       │
                     │ period_end       │     │ next_retry_at  │
                     │ conversion_count │     │ created_at     │
                     │ created_at       │     └────────────────┘
                     └──────────────────┘
```

### Core DDL

```sql
-- 000001_init_schema.up.sql

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Organizations (tenants)
CREATE TABLE organizations (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(100) NOT NULL UNIQUE,
    plan_id     UUID,
    stripe_customer_id VARCHAR(100),
    settings    JSONB NOT NULL DEFAULT '{}',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ
);

-- Users
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member')),
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_users_org_id ON users(org_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_email ON users(email) WHERE deleted_at IS NULL;

-- API Keys
CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    key_hash        VARCHAR(255) NOT NULL UNIQUE,  -- SHA-256 of the raw key
    key_prefix      VARCHAR(10) NOT NULL,           -- First 8 chars (df_live_xxxx)
    scopes          TEXT[] NOT NULL DEFAULT '{conversions:write,conversions:read}',
    rate_limit_rpm  INTEGER NOT NULL DEFAULT 60,
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at      TIMESTAMPTZ
);

CREATE INDEX idx_api_keys_hash ON api_keys(key_hash) WHERE revoked_at IS NULL;
CREATE INDEX idx_api_keys_user ON api_keys(user_id);

-- Conversion jobs
CREATE TYPE conversion_status AS ENUM (
    'pending', 'queued', 'routing', 'assigned',
    'downloading', 'converting', 'uploading',
    'completed', 'failed', 'cancelled', 'expired'
);

CREATE TYPE conversion_engine AS ENUM (
    'chromium', 'weasyprint', 'pagedjs', 'wkhtmltopdf', 'libreoffice', 'auto'
);

CREATE TABLE conversions (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id         UUID NOT NULL REFERENCES users(id),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    api_key_id      UUID REFERENCES api_keys(id),
    status          conversion_status NOT NULL DEFAULT 'pending',
    engine          conversion_engine NOT NULL DEFAULT 'auto',
    engine_used     conversion_engine,             -- Actual engine after routing
    input_format    VARCHAR(20) NOT NULL,
    output_format   VARCHAR(20) NOT NULL DEFAULT 'pdf',
    input_url       TEXT,                          -- Pre-signed URL or raw URL
    input_size_bytes BIGINT,
    output_url      TEXT,                          -- S3 pre-signed URL
    output_size_bytes BIGINT,
    options         JSONB NOT NULL DEFAULT '{}',   -- Engine-specific options
    priority        SMALLINT NOT NULL DEFAULT 5 CHECK (priority BETWEEN 0 AND 10),
    attempts        SMALLINT NOT NULL DEFAULT 0,
    max_attempts    SMALLINT NOT NULL DEFAULT 3,
    worker_id       VARCHAR(255),                  -- Which worker processed this
    error_code      VARCHAR(100),
    error_message   TEXT,
    idempotency_key VARCHAR(255) UNIQUE,
    metadata        JSONB NOT NULL DEFAULT '{}',   -- User-provided metadata
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL DEFAULT NOW() + INTERVAL '48 hours'
);

CREATE INDEX idx_conversions_user_status ON conversions(user_id, status, created_at DESC)
    WHERE status NOT IN ('completed', 'failed', 'cancelled', 'expired');
CREATE INDEX idx_conversions_org_created ON conversions(org_id, created_at DESC);
CREATE INDEX idx_conversions_expires ON conversions(expires_at)
    WHERE status NOT IN ('completed', 'failed', 'cancelled');
CREATE INDEX idx_conversions_idempotency ON conversions(idempotency_key)
    WHERE idempotency_key IS NOT NULL;

-- Partial index for active job monitoring
CREATE INDEX idx_conversions_active ON conversions(status, created_at)
    WHERE status IN ('pending', 'queued', 'routing', 'assigned', 'converting');

-- Webhooks
CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    url             TEXT NOT NULL,
    secret_hash     VARCHAR(255) NOT NULL,
    events          TEXT[] NOT NULL DEFAULT '{conversion.completed,conversion.failed}',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    last_success_at TIMESTAMPTZ,
    last_failure_at TIMESTAMPTZ,
    failure_count   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Plans
CREATE TABLE plans (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name            VARCHAR(100) NOT NULL UNIQUE,
    slug            VARCHAR(50) NOT NULL UNIQUE,
    monthly_limit   INTEGER NOT NULL,
    price_cents     INTEGER NOT NULL,
    features        JSONB NOT NULL DEFAULT '{}',
    stripe_price_id VARCHAR(100),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Seed default plans
INSERT INTO plans (name, slug, monthly_limit, price_cents, features) VALUES
    ('Free',       'free',       100,    0,     '{"max_file_size_mb": 10, "sync_mode": false, "priority": 0}'),
    ('Starter',    'starter',    5000,   2900,  '{"max_file_size_mb": 50, "sync_mode": true, "priority": 3}'),
    ('Pro',        'pro',        25000,  9900,  '{"max_file_size_mb": 100, "sync_mode": true, "priority": 5}'),
    ('Business',   'business',   100000, 29900, '{"max_file_size_mb": 250, "sync_mode": true, "priority": 8}');
```

---

## 8. Message Queue Topology

### RabbitMQ Exchange & Queue Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     RabbitMQ Topology (VHost: docforge)                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  EXCHANGES:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ docforge.conversions  (topic, durable)                          │    │
│  │   Routing key pattern: {engine}.{priority}                      │    │
│  │   e.g.: chromium.high, weasyprint.normal, libreoffice.low      │    │
│  └────────────────────────────┬────────────────────────────────────┘    │
│                               │                                          │
│     ┌─────────────────────────┼──────────────────────────┐              │
│     │                         │                          │              │
│     ▼                         ▼                          ▼              │
│  ┌──────────────────┐  ┌─────────────────┐  ┌──────────────────────┐   │
│  │ q.chromium.high  │  │q.weasyprint.high│  │  q.libreoffice.high  │   │
│  │ (quorum, x-prio) │  │(quorum, x-prio) │  │  (quorum, x-prio)   │   │
│  │ TTL: 300s        │  │ TTL: 300s       │  │  TTL: 300s           │   │
│  │ Max-len: 500     │  │ Max-len: 500    │  │  Max-len: 500        │   │
│  └────────┬─────────┘  └────────┬────────┘  └──────────┬───────────┘   │
│           │                     │                       │               │
│     ┌─────▼──────┐        ┌─────▼──────┐        ┌──────▼──────┐        │
│     │q.chromium  │        │q.weasyprint│        │q.libreoffice│        │
│     │  .normal   │        │  .normal   │        │   .normal   │        │
│     └────────────┘        └────────────┘        └─────────────┘        │
│                                                                          │
│  DEAD LETTER EXCHANGE:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ docforge.dlx  (fanout, durable)                                 │    │
│  │   → q.dead-letters (quorum, no-expiry, manual review)           │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  EVENTS EXCHANGE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ docforge.events  (topic, durable)                               │    │
│  │   → q.webhook-delivery  (conversion.*)                         │    │
│  │   → q.billing-events    (conversion.completed)                 │    │
│  │   → q.audit-log         (#)                                    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

### RabbitMQ Definitions JSON (for provisioning)

```json
{
  "vhosts": [{"name": "docforge"}],
  "exchanges": [
    {
      "name": "docforge.conversions",
      "vhost": "docforge",
      "type": "topic",
      "durable": true,
      "auto_delete": false
    },
    {
      "name": "docforge.dlx",
      "vhost": "docforge",
      "type": "fanout",
      "durable": true,
      "auto_delete": false
    },
    {
      "name": "docforge.events",
      "vhost": "docforge",
      "type": "topic",
      "durable": true,
      "auto_delete": false
    }
  ],
  "queues": [
    {
      "name": "q.chromium.high",
      "vhost": "docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-dead-letter-exchange": "docforge.dlx",
        "x-message-ttl": 300000,
        "x-max-length": 500,
        "x-overflow": "reject-publish"
      }
    },
    {
      "name": "q.chromium.normal",
      "vhost": "docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-dead-letter-exchange": "docforge.dlx",
        "x-message-ttl": 600000,
        "x-max-length": 2000
      }
    },
    {
      "name": "q.dead-letters",
      "vhost": "docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum"
      }
    },
    {
      "name": "q.webhook-delivery",
      "vhost": "docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-message-ttl": 3600000
      }
    }
  ],
  "bindings": [
    {"source": "docforge.conversions", "destination": "q.chromium.high",
     "routing_key": "chromium.high", "vhost": "docforge"},
    {"source": "docforge.conversions", "destination": "q.chromium.normal",
     "routing_key": "chromium.normal", "vhost": "docforge"},
    {"source": "docforge.conversions", "destination": "q.chromium.normal",
     "routing_key": "auto.#", "vhost": "docforge"},
    {"source": "docforge.events", "destination": "q.webhook-delivery",
     "routing_key": "conversion.*", "vhost": "docforge"}
  ]
}
```

---

## 9. Architecture Decision Records (ADRs)

All ADRs follow this template and are stored in `docs/adr/`:

```markdown
# ADR-NNN: [Title]

**Date:** YYYY-MM-DD
**Status:** [Proposed | Accepted | Deprecated | Superseded]
**Deciders:** [names]

## Context
[Problem statement and constraints]

## Decision
[What we decided]

## Consequences
### Positive
- ...
### Negative
- ...
### Neutral
- ...

## Rejected Alternatives
### Alternative A: [Name]
**Reason rejected:** ...
```

### ADRs to Complete in Week 1

| ADR # | Title | Owner | Deadline |
|-------|-------|-------|----------|
| ADR-001 | Monorepo with Turborepo | Tech Lead | Day 2 |
| ADR-002 | Go for backend services | Tech Lead | Day 2 |
| ADR-003 | RabbitMQ over Kafka for job queuing | Mid Backend | Day 3 |
| ADR-004 | Drizzle ORM over Prisma for TypeScript | Sr. Backend | Day 3 |
| ADR-005 | Kong API Gateway over custom proxy | Tech Lead | Day 3 |
| ADR-006 | JWT + refresh token over session auth | Sr. Backend | Day 4 |
| ADR-007 | pgx v5 over database/sql for Go | Sr. Backend | Day 4 |
| ADR-008 | gVisor sandbox for conversion workers | Tech Lead + Security | Day 5 |
| ADR-009 | Quorum queues over classic in RabbitMQ | Mid Backend | Day 5 |
| ADR-010 | S3-compatible storage with MinIO local | DevOps | Day 5 |

---

## 10. Security Threat Model (STRIDE)

```
STRIDE Analysis — DocForge API Surface

Component: POST /v1/conversions (public API endpoint)

┌───────────────┬────────────────────────────────────────┬─────────────────────────────────┐
│ Threat Type   │ Threat Scenario                        │ Mitigation                      │
├───────────────┼────────────────────────────────────────┼─────────────────────────────────┤
│ Spoofing      │ Attacker forges API key                │ SHA-256 key hash storage;       │
│               │                                        │ timing-safe comparison          │
├───────────────┼────────────────────────────────────────┼─────────────────────────────────┤
│ Tampering     │ Malicious file upload bypasses engine  │ gVisor isolation; file type     │
│               │ sandbox; SSRF via input_url            │ validation; URL allowlist       │
├───────────────┼────────────────────────────────────────┼─────────────────────────────────┤
│ Repudiation   │ User denies making conversion request  │ Signed audit log in append-only │
│               │                                        │ table; API key logged per req   │
├───────────────┼────────────────────────────────────────┼─────────────────────────────────┤
│ Info Disclosure│ Converted docs accessible by others   │ Pre-signed S3 URLs (TTL 1hr);   │
│               │                                        │ org-scoped row-level security   │
├───────────────┼────────────────────────────────────────┼─────────────────────────────────┤
│ DoS           │ Large file upload exhausts workers;    │ File size limits; rate limiting │
│               │ queue flooding by single tenant        │ per API key; queue max-length   │
├───────────────┼────────────────────────────────────────┼─────────────────────────────────┤
│ Elevation     │ Worker escapes gVisor sandbox          │ Read-only rootfs; no-network    │
│               │                                        │ policy for workers; seccomp     │
└───────────────┴────────────────────────────────────────┴─────────────────────────────────┘

High-Priority Security Controls for Stage 0:
1. Vault/SOPS for secret management — no secrets in environment variables
2. Trivy + Snyk on every PR — block merges on HIGH/CRITICAL CVEs  
3. SAST with gosec and ESLint security plugin
4. All inter-service communication via mTLS (Istio or Linkerd sidecar)
5. Network policies: workers cannot make outbound connections
6. PostgreSQL RLS: every query scoped to org_id
```

### Secret Management Setup (SOPS + Age)

```bash
# Install SOPS and Age key generation
brew install sops age  # macOS
apt install sops age   # Ubuntu

# Generate Age key pair for dev environment
age-keygen -o ~/.config/sops/age/keys.txt

# .sops.yaml in repo root
creation_rules:
  - path_regex: infra/.*\.secrets\.yaml$
    age: >-
      age1xxxxxxx...  # Dev key
  - path_regex: infra/environments/prod/.*\.secrets\.yaml$
    age: >-
      age1yyyyyyy...  # Prod key (only CI has this)

# Encrypt a secrets file
sops --encrypt --in-place infra/environments/dev/secrets.yaml

# Decrypt for local use (CI uses SOPS_AGE_KEY env var)
sops --decrypt infra/environments/dev/secrets.yaml
```

---

## 11. Week-by-Week Execution Plan

### Week 1: Foundations (Days 1–5)

**Day 1–2:**
- Tech Lead: Create GitHub organization, repository, branch protection rules. Write ADR-001 through ADR-003.
- DevOps: Initialize Terraform state backend (S3 + DynamoDB lock). Create ECR repositories for all 9 services.
- Sr. Backend: Initialize Go workspace (`go work init`), scaffold first service (`auth-service`) with directory structure. Set up `golangci-lint` config.
- PM: Begin PRD for Stage 1 user stories. Set up Linear/Jira project with epics.
- QA: Research and select test frameworks. Draft test strategy document skeleton.
- Security: Begin STRIDE analysis. Set up Snyk organization and link to GitHub.

**Day 3–4:**
- Tech Lead + Sr. Backend: Complete all 10 ADRs. OpenAPI spec first draft (all endpoints defined, request/response schemas).
- Mid Backend: Document RabbitMQ topology. Write `rabbitmq/definitions.json`. Set up local RabbitMQ and validate topology.
- DevOps: Write `docker-compose.yml` (all infrastructure services). Write `Makefile`. Write `.devcontainer/devcontainer.json`.
- Frontend: Select and bootstrap design system (Shadcn/UI + Tailwind). Create component library skeleton with Storybook.
- PM: Complete PRD for Auth, API Key Management, and Basic Conversion API.

**Day 5:**
- All engineers: Local environment smoke test. Clone repo, `make dev-up`, verify all services healthy.
- Sr. Backend: Complete database schema DDL. Write migration `000001_init_schema.up.sql`.
- DevOps: CI pipeline skeleton live (lint + build jobs working). All engineers trigger first CI run.

### Week 2: Design Completion (Days 6–10)

**Day 6–7:**
- Sr. Backend: Complete OpenAPI 3.1 spec. Generate TypeScript types from spec (`scripts/generate-types.sh` using `openapi-typescript`).
- DevOps: Terraform modules for VPC, EKS cluster, RDS, ElastiCache drafted. `terraform plan` on dev environment passing.
- QA: Test strategy document finalized. Define quality gates: 80% unit coverage, zero HIGH security findings, all integration tests passing.
- Security: Threat model document complete. SOPS setup documented. Dependency scanning integrated in CI.

**Day 8–9:**
- Mid Backend: Implement shared Go library (`packages/shared-go`): logger (zerolog), tracing (OTEL), health check handler, AMQP client wrapper.
- Frontend: Wireframes for dashboard complete: conversion history table, API key management page, usage metrics page. Review with PM.
- All: ADR review session — all 10 ADRs reviewed and merged.

**Day 10:**
- Milestone review: All Stage 0 acceptance criteria verified. Go/no-go decision for Stage 1.

### Week 3: Hardening & Handoff (Days 11–15)

**Day 11–12:**
- DevOps: CI pipeline fully operational — all jobs (lint, security, test, build, deploy-dev) passing.
- Sr. Backend: Coding standards document written and reviewed. `golangci-lint` config finalized. ESLint rules locked.
- QA: Test framework operational: Go testify + httptest for Go, Vitest for TypeScript, Playwright scaffolded for E2E.

**Day 13–14:**
- All: Integration test harness for local stack. `make test-integration` passes against docker-compose stack.
- PM: Stage 1 PRDs finalized with acceptance criteria for all user stories.
- Tech Lead: Architecture review session with full team. Sign off on all designs.

**Day 15:**
- Stage 0 retrospective. Update risk register. Formal handoff to Stage 1 execution.
- All acceptance criteria verified by QA. Stage 0 declared complete.

---

## 12. Milestones & Acceptance Criteria

| Milestone | Due | Acceptance Criteria | Owner |
|-----------|-----|---------------------|-------|
| M0.1: Repo Live | Day 2 | Repo exists, branch protection on main/develop, CODEOWNERS set, all engineers have access | Tech Lead |
| M0.2: ADRs Complete | Day 7 | All 10 ADRs written, reviewed by 2 engineers, merged to main | Tech Lead |
| M0.3: Dev Env Operational | Day 7 | `make dev-up` brings all 6 infra services healthy in < 5 min on a clean Ubuntu 22.04 VM | DevOps |
| M0.4: CI Pipeline Live | Day 10 | All CI jobs run on every PR; pipeline completes in < 8 min on cache hit | DevOps |
| M0.5: Schema Finalized | Day 10 | ERD reviewed, DDL written, migration runs clean, reviewed by 2 senior engineers | Sr. Backend |
| M0.6: OpenAPI Spec Approved | Day 10 | Spec validates with Spectral (0 errors), TypeScript types generated, PM sign-off | Sr. Backend |
| M0.7: Threat Model Complete | Day 10 | STRIDE doc in `docs/threat-model/`, all HIGH/CRITICAL threats have mitigations, security sign-off | Security |
| M0.8: IaC Bootstrap | Day 12 | Terraform state backend operational, all modules drafted, `terraform plan` on dev passes | DevOps |
| M0.9: Test Framework Ready | Day 12 | `make test` runs unit tests with > 0% coverage on skeleton code, Playwright scaffold opens browser | QA |
| M0.10: Stage 0 Complete | Day 15 | All above milestones met, Stage 1 PRDs signed off, team retrospective held | Tech Lead + PM |

---

## 13. Risk Register

| # | Risk | Probability | Impact | Severity | Mitigation | Owner |
|---|------|-------------|--------|----------|------------|-------|
| R1 | Key engineer unavailable during Week 1 (critical ADR work) | Medium | High | High | Pair on all ADRs; no single-person dependencies; Tech Lead as backup writer | PM |
| R2 | Docker Compose local env incompatible with Windows developer machines | Medium | Medium | Medium | Use Dev Containers (VSCode + Docker Desktop); test on Win11 Day 3 | DevOps |
| R3 | OpenAPI spec scope creep — trying to design all future endpoints | High | Medium | High | PM enforces v1.0 scope boundary; future endpoints go to parking lot doc | PM |
| R4 | Terraform state corruption (two engineers running plan simultaneously) | Low | High | Medium | DynamoDB state locking enforced; CI is only entity running `apply` | DevOps |
| R5 | ADR disagreements blocking decisions (language wars) | Medium | High | High | Tech Lead has final decision authority, 48hr max debate window, then decide | Tech Lead |
| R6 | Security consultant only 0.5 FTE — threat model incomplete by deadline | High | High | High | Scope threat model to top-10 attack surfaces; schedule dedicated review day | Security |
| R7 | gVisor sandbox unfamiliar — too complex to design in Stage 0 | Medium | Low | Low | ADR documents decision; implementation deferred to Stage 2 worker sprint | Tech Lead |
| R8 | CI pipeline too slow due to cold Docker build cache | High | Medium | Medium | Enable GHA cache for Docker layers from day 1; use multi-stage Dockerfiles | DevOps |
| R9 | Database schema changes required after Stage 1 begins | Medium | High | High | Schema review with 3+ engineers; design for forward-compatibility (nullable cols, JSONB options field) | Sr. Backend |
| R10 | Monorepo tooling (Turborepo) learning curve slows team | Low | Low | Low | DevOps creates `turbo.json` config and documents it; two-hour onboarding session Day 1 | DevOps |

---

## 14. Dev Container Configuration

```json
// .devcontainer/devcontainer.json
{
  "name": "DocForge Dev",
  "dockerComposeFile": ["../infra/docker/docker-compose.yml", "docker-compose.devcontainer.yml"],
  "service": "devcontainer",
  "workspaceFolder": "/workspace",
  "features": {
    "ghcr.io/devcontainers/features/go:1": { "version": "1.22" },
    "ghcr.io/devcontainers/features/node:1": { "version": "20" },
    "ghcr.io/devcontainers/features/docker-in-docker:2": {},
    "ghcr.io/devcontainers/features/kubectl-helm-minikube:1": {}
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "golang.go",
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "ms-azuretools.vscode-docker",
        "hashicorp.terraform",
        "42crunch.vscode-openapi",
        "eamodio.gitlens",
        "yzhang.markdown-all-in-one"
      ],
      "settings": {
        "go.lintTool": "golangci-lint",
        "go.lintOnSave": "workspace",
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "[go]": { "editor.defaultFormatter": "golang.go" }
      }
    }
  },
  "postCreateCommand": "make setup",
  "remoteUser": "vscode"
}
```

---

## 15. Turbo Pipeline Configuration

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": [".env"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"],
      "cache": true
    },
    "lint": {
      "dependsOn": [],
      "outputs": [],
      "cache": true
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": ["coverage/**"],
      "cache": true,
      "env": ["DATABASE_URL", "REDIS_URL"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "generate": {
      "dependsOn": ["^generate"],
      "cache": true,
      "outputs": ["src/generated/**"]
    }
  }
}
```

---

## Stage 0 Completion Checklist

```
□ Repository created with branch protection, CODEOWNERS, PR template
□ All 10 ADRs written, reviewed by 2+ engineers, merged
□ Technology selection matrix signed off by Tech Lead
□ docker-compose.yml boots all infra services; `make dev-up` < 5 minutes
□ Dev Container tested on macOS, Ubuntu 22.04, Windows 11
□ CI pipeline live: lint → security → test → build jobs all passing
□ OpenAPI 3.1 spec complete, Spectral validation passing, PM sign-off
□ Database schema DDL complete, migration runs clean up and down
□ RabbitMQ topology documented, definitions.json provisioning local MQ
□ Terraform state backend operational (S3 + DynamoDB)
□ Terraform modules drafted for VPC, EKS, RDS, ElastiCache, ECR
□ STRIDE threat model complete, security consultant sign-off
□ SOPS secret management setup documented and operational
□ Trivy + Snyk + gosec integrated in CI, blocking on HIGH/CRITICAL
□ Go coding standards: golangci-lint config, import grouping, error wrapping
□ TypeScript coding standards: ESLint config, Prettier, strict mode
□ Commit convention enforced: commitlint with conventional-commits
□ Test framework operational: go test, Vitest, Playwright scaffold
□ 80% coverage gate enforced in CI
□ Shared Go library scaffolded: logger, tracing, health, AMQP client
□ TypeScript types generated from OpenAPI spec
□ Stage 1 PRDs complete with acceptance criteria
□ Risk register reviewed and owners assigned
□ Team retrospective held, action items logged
□ Tech Lead formal sign-off: Stage 0 complete, Stage 1 authorized to begin
```

---

*Stage 0 is complete when every item on this checklist is checked. No exceptions. The discipline established here is the foundation everything else is built on. A team that ships clean code fast in Stage 3 does so because they did Stage 0 right.*

---

# Stage 1 — Core Infrastructure & Single-Engine MVP (Weeks 4–10)

## 1. Purpose & Goals

Stage 1 is the foundation on which every subsequent feature, engine, and scaling capability will be built. The objective is ruthlessly narrow: **deliver a working HTML→PDF conversion pipeline that accepts a request, converts it using Chromium/Puppeteer, stores the result in S3, and returns a presigned download URL.** Nothing more.

This is not a prototype. Every architectural decision made in Weeks 4–10 must be production-grade from the start — proper database schemas, structured logging with correlation IDs, health endpoints that Kubernetes actually respects, and a local Docker Compose stack that mirrors production topology. Technical debt introduced here compounds exponentially.

**Stage 1 Success Criteria:**
- A single `POST /v1/conversions` call with HTML payload returns a PDF download URL within 10 seconds (P95)
- The system handles 20 concurrent synchronous conversions without errors
- All services have structured JSON logs with `correlation_id`, `service`, `level`, `timestamp`
- PostgreSQL schema is migration-managed (no manual DDL ever)
- Zero hardcoded secrets — all config via environment variables or Vault
- 80%+ integration test coverage on the happy path and top 5 error scenarios

---

## 2. System Architecture at This Stage

### 2.1 Services: Exists vs. Planned

```
╔══════════════════════════════════════════════════════════════════════╗
║                    DOCFORGE — STAGE 1 ARCHITECTURE                   ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  ┌─────────────────────────────────────────────────────────────┐    ║
║  │                     PUBLIC ZONE                              │    ║
║  │                                                              │    ║
║  │  ┌──────────────────┐                                        │    ║
║  │  │   API Gateway    │  ← nginx (Stage 1, Kong in Stage 3)   │    ║
║  │  │   [ACTIVE]       │                                        │    ║
║  │  └────────┬─────────┘                                        │    ║
║  └───────────┼──────────────────────────────────────────────────┘    ║
║              │                                                        ║
║  ┌───────────┼──────────────────────────────────────────────────┐    ║
║  │           │          APPLICATION ZONE                         │    ║
║  │           ▼                                                   │    ║
║  │  ┌──────────────────┐     ┌──────────────────┐               │    ║
║  │  │  Auth Service    │     │   Orchestrator   │               │    ║
║  │  │  [STUB — API key │◄────│   Service (Go)   │               │    ║
║  │  │   header check]  │     │   [ACTIVE]       │               │    ║
║  │  └──────────────────┘     └────────┬─────────┘               │    ║
║  │                                    │  gRPC                    │    ║
║  │  ┌─────────────────────────────────▼──────────────────────┐  │    ║
║  │  │              Engine Manager [STUB]                      │  │    ║
║  │  │   (Stage 1: direct worker call, no routing logic yet)   │  │    ║
║  │  └─────────────────────────────┬──────────────────────────┘  │    ║
║  │                                │  gRPC                        │    ║
║  │  ┌─────────────────────────────▼──────────────────────────┐  │    ║
║  │  │         Chromium/Puppeteer Worker [ACTIVE]              │  │    ║
║  │  │                (Node.js + puppeteer)                    │  │    ║
║  │  └─────────────────────────────┬──────────────────────────┘  │    ║
║  │                                │ HTTP (S3 SDK)                │    ║
║  │  ┌─────────────────────────────▼──────────────────────────┐  │    ║
║  │  │           Storage Service (Go) [ACTIVE]                 │  │    ║
║  │  └─────────────────────────────┬──────────────────────────┘  │    ║
║  │                                │                              │    ║
║  │  ┌─────────────────────────────▼──────────────────────────┐  │    ║
║  │  │              NOT YET ACTIVE (Planned)                   │  │    ║
║  │  │  • Webhook Service   • Billing Service                  │  │    ║
║  │  │  • Worker Pool Mgr   • RabbitMQ Queue                   │  │    ║
║  │  │  • WeasyPrint Worker • LibreOffice Worker               │  │    ║
║  │  └─────────────────────────────────────────────────────────┘  │    ║
║  └────────────────────────────────────────────────────────────────┘    ║
║                                                                        ║
║  ┌────────────────────────────────────────────────────────────────┐    ║
║  │                        DATA ZONE                                │    ║
║  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐   │    ║
║  │  │  PostgreSQL    │  │  Redis Single  │  │   MinIO (S3    │   │    ║
║  │  │  (single node) │  │  (Stage 1)     │  │   compatible)  │   │    ║
║  │  │  [ACTIVE]      │  │  [ACTIVE]      │  │  [ACTIVE]      │   │    ║
║  │  └────────────────┘  └────────────────┘  └────────────────┘   │    ║
║  └────────────────────────────────────────────────────────────────┘    ║
╚══════════════════════════════════════════════════════════════════════╝

LEGEND:
  [ACTIVE] = Built and functional in Stage 1
  [STUB]   = Minimal implementation, replaced in later stages
  [PLANNED]= Interface defined but not implemented
```

### 2.2 Data Flow: Synchronous Conversion

```
Client                  API GW    Orchestrator    Worker-Chromium    Storage    PostgreSQL    Redis
  │                       │            │                │               │            │           │
  │─── POST /v1/conv ────►│            │                │               │            │           │
  │                       │─── auth ──►│                │               │            │           │
  │                       │            │─── INSERT ────────────────────────────────►│           │
  │                       │            │   job row      │               │       (PENDING)        │
  │                       │            │─── SET ───────────────────────────────────────────────►│
  │                       │            │   status cache │               │            │      (TTL 300s)
  │                       │            │                │               │            │           │
  │                       │            │─── gRPC Convert►│              │            │           │
  │                       │            │                │─── render ───►│            │           │
  │                       │            │                │   (Chromium)  │            │           │
  │                       │            │                │◄── PDF bytes ─│            │           │
  │                       │            │                │               │            │           │
  │                       │            │                │── PutObject ─►│            │           │
  │                       │            │                │◄─ s3 key ─────│            │           │
  │                       │            │◄── ConvertResp─│               │            │           │
  │                       │            │─── UPDATE ────────────────────────────────►│           │
  │                       │            │   job COMPLETE │               │       (COMPLETE)       │
  │                       │            │─── SET ───────────────────────────────────────────────►│
  │                       │◄─ 200 JSON─│                │               │            │      (update)
  │◄──── 200 + URL ───────│            │                │               │            │           │
  │                       │            │                │               │            │           │
  │─── GET presigned ────────────────────────────────────────────────►│            │           │
  │◄─── PDF download ──────────────────────────────────────────────────│            │           │
```

---

## 3. Database Schema

### 3.1 Migration Setup (golang-migrate)

```bash
# Install golang-migrate
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest

# Project structure
migrations/
  000001_create_jobs_table.up.sql
  000001_create_jobs_table.down.sql
  000002_create_files_table.up.sql
  000002_create_files_table.down.sql
  000003_create_conversion_results_table.up.sql
  000003_create_conversion_results_table.down.sql
  000004_create_rate_limit_table.up.sql
  000004_create_rate_limit_table.down.sql
```

### 3.2 Migration 000001 — Jobs Table

```sql
-- 000001_create_jobs_table.up.sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TYPE job_status AS ENUM (
    'pending',
    'queued',
    'processing',
    'completed',
    'failed',
    'cancelled',
    'expired'
);

CREATE TYPE conversion_engine AS ENUM (
    'chromium',
    'weasyprint',
    'pagedjs',
    'wkhtmltopdf',
    'libreoffice'
);

CREATE TABLE jobs (
    id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    correlation_id      UUID NOT NULL DEFAULT uuid_generate_v4(),
    api_key_id          UUID,                              -- FK to api_keys (Stage 2)
    user_id             UUID,                              -- FK to users (Stage 2)
    status              job_status NOT NULL DEFAULT 'pending',
    engine              conversion_engine NOT NULL DEFAULT 'chromium',
    priority            SMALLINT NOT NULL DEFAULT 5        -- 1=highest, 10=lowest
        CHECK (priority BETWEEN 1 AND 10),
    input_format        VARCHAR(32) NOT NULL DEFAULT 'html',
    output_format       VARCHAR(32) NOT NULL DEFAULT 'pdf',
    options             JSONB NOT NULL DEFAULT '{}',       -- per-job engine options
    error_code          VARCHAR(64),
    error_message       TEXT,
    retry_count         SMALLINT NOT NULL DEFAULT 0,
    max_retries         SMALLINT NOT NULL DEFAULT 3,
    processing_started_at TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    expires_at          TIMESTAMPTZ NOT NULL
        DEFAULT (NOW() + INTERVAL '24 hours'),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_api_key_id ON jobs(api_key_id);
CREATE INDEX idx_jobs_created_at ON jobs(created_at DESC);
CREATE INDEX idx_jobs_expires_at ON jobs(expires_at)
    WHERE status NOT IN ('completed', 'failed', 'cancelled', 'expired');
CREATE INDEX idx_jobs_correlation_id ON jobs(correlation_id);

-- Auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_jobs_updated_at
    BEFORE UPDATE ON jobs
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

```sql
-- 000002_create_files_table.up.sql
CREATE TABLE files (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    job_id          UUID NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
    file_role       VARCHAR(32) NOT NULL CHECK (file_role IN ('input', 'output', 'asset')),
    s3_bucket       VARCHAR(256) NOT NULL,
    s3_key          VARCHAR(1024) NOT NULL,
    s3_region       VARCHAR(64) NOT NULL DEFAULT 'us-east-1',
    filename        VARCHAR(512),
    content_type    VARCHAR(128),
    size_bytes      BIGINT,
    checksum_sha256 CHAR(64),
    is_deleted      BOOLEAN NOT NULL DEFAULT FALSE,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_files_job_id ON files(job_id);
CREATE INDEX idx_files_s3_key ON files(s3_key);
CREATE INDEX idx_files_role ON files(file_role);
CREATE UNIQUE INDEX idx_files_job_role_unique
    ON files(job_id, file_role)
    WHERE file_role IN ('input', 'output');  -- one input, one output per job
```

```sql
-- 000003_create_conversion_results_table.up.sql
CREATE TABLE conversion_results (
    id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    job_id              UUID NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
    engine              conversion_engine NOT NULL,
    engine_version      VARCHAR(64),
    duration_ms         INTEGER NOT NULL,
    input_size_bytes    BIGINT,
    output_size_bytes   BIGINT,
    page_count          INTEGER,
    peak_memory_bytes   BIGINT,
    worker_id           VARCHAR(128),               -- pod name / container ID
    engine_metadata     JSONB NOT NULL DEFAULT '{}', -- engine-specific output
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_results_job_id ON conversion_results(job_id);
CREATE INDEX idx_results_engine ON conversion_results(engine);
CREATE INDEX idx_results_duration ON conversion_results(duration_ms);
```

```sql
-- 000004_create_rate_limit_table.up.sql
-- Persistent fallback for rate limiting (Redis-primary, PG-fallback)
CREATE TABLE rate_limit_events (
    id          BIGSERIAL PRIMARY KEY,
    key         VARCHAR(256) NOT NULL,  -- 'api_key:{uuid}' or 'ip:{addr}'
    window_start TIMESTAMPTZ NOT NULL,
    count       INTEGER NOT NULL DEFAULT 1,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_rle_key_window ON rate_limit_events(key, window_start);
```

### 3.3 Running Migrations

```bash
# Local development
export DATABASE_URL="postgres://docforge:secret@localhost:5432/docforge?sslmode=disable"
migrate -path ./migrations -database "$DATABASE_URL" up

# Verify current version
migrate -path ./migrations -database "$DATABASE_URL" version

# In Kubernetes init container (see Deployment section)
migrate -path /app/migrations -database "${DATABASE_URL}" up
```

---

## 4. Internal Communication: gRPC Decision

**Decision: gRPC for all internal service-to-service calls. REST only on the external API boundary.**

Rationale:
- Protobuf serialization is 3–10× smaller than JSON for repeated structures
- Strongly typed contracts via `.proto` files catch interface drift at compile time
- Bi-directional streaming opens the door for worker progress reporting in Stage 3
- HTTP/2 multiplexing eliminates head-of-line blocking under concurrency
- gRPC health protocol (`grpc.health.v1`) integrates directly with Kubernetes readiness probes

### 4.1 Proto Definitions

```protobuf
// proto/conversion/v1/conversion.proto
syntax = "proto3";
package conversion.v1;
option go_package = "github.com/docforge/platform/gen/conversion/v1";

import "google/protobuf/timestamp.proto";
import "google/protobuf/struct.proto";

message ConvertRequest {
    string  job_id         = 1;
    string  correlation_id = 2;
    string  input_format   = 3;  // "html"
    string  output_format  = 4;  // "pdf"
    bytes   input_data     = 5;  // raw HTML bytes (sync; S3 key for async)
    string  input_s3_key   = 6;  // alternative: pre-uploaded input
    google.protobuf.Struct options = 7; // engine-specific options
    int32   timeout_seconds = 8;
}

message ConvertResponse {
    string job_id       = 1;
    bool   success      = 2;
    string output_s3_key = 3;
    string error_code   = 4;
    string error_message = 5;
    int64  duration_ms  = 6;
    int64  output_size_bytes = 7;
    int32  page_count   = 8;
    string engine_version = 9;
    google.protobuf.Timestamp completed_at = 10;
}

service ConversionWorker {
    rpc Convert(ConvertRequest) returns (ConvertResponse);
    rpc HealthCheck(HealthCheckRequest) returns (HealthCheckResponse);
}

message HealthCheckRequest {}
message HealthCheckResponse {
    bool ready = 1;
    int32 active_conversions = 2;
    int32 max_concurrent = 3;
}
```

```bash
# Generate Go stubs
buf generate
# OR directly:
protoc --go_out=./gen --go-grpc_out=./gen \
  --go_opt=paths=source_relative \
  --go-grpc_opt=paths=source_relative \
  proto/conversion/v1/conversion.proto
```

---

## 5. Service Implementations

### 5.1 Orchestrator Service (Go) — main.go skeleton

```go
// cmd/orchestrator/main.go
package main

import (
    "context"
    "fmt"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/docforge/platform/internal/orchestrator"
    "github.com/docforge/platform/internal/db"
    "github.com/docforge/platform/internal/redis"
    "github.com/docforge/platform/internal/worker"
    "github.com/docforge/platform/internal/config"
    "go.uber.org/zap"
)

func main() {
    cfg := config.MustLoad() // panics on missing required env vars

    logger, _ := zap.NewProduction()
    defer logger.Sync()

    // Database pool
    pool, err := db.NewPool(cfg.DatabaseURL, db.PoolConfig{
        MaxConns:          int32(cfg.DBMaxConns),   // default: 25
        MinConns:          int32(cfg.DBMinConns),   // default: 5
        MaxConnLifetime:   30 * time.Minute,
        MaxConnIdleTime:   5 * time.Minute,
        HealthCheckPeriod: 1 * time.Minute,
    })
    if err != nil {
        logger.Fatal("failed to connect to database", zap.Error(err))
    }
    defer pool.Close()

    // Run migrations on startup
    if err := db.RunMigrations(cfg.DatabaseURL, "./migrations"); err != nil {
        logger.Fatal("migration failed", zap.Error(err))
    }

    // Redis client
    redisClient := redis.NewClient(cfg.RedisAddr, cfg.RedisPassword)

    // Worker gRPC client pool
    workerPool := worker.NewGRPCPool([]string{cfg.ChromiumWorkerAddr}, logger)

    // Build the HTTP server (external REST API)
    srv := orchestrator.NewServer(orchestrator.Deps{
        DB:         pool,
        Redis:      redisClient,
        Workers:    workerPool,
        Logger:     logger,
        Config:     cfg,
    })

    httpSrv := &http.Server{
        Addr:         fmt.Sprintf(":%d", cfg.HTTPPort),
        Handler:      srv.Router(),
        ReadTimeout:  30 * time.Second,
        WriteTimeout: 120 * time.Second, // allow for sync conversions
        IdleTimeout:  60 * time.Second,
    }

    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)

    go func() {
        logger.Info("orchestrator starting", zap.Int("port", cfg.HTTPPort))
        if err := httpSrv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            logger.Fatal("server error", zap.Error(err))
        }
    }()

    <-quit
    logger.Info("shutting down orchestrator")
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    if err := httpSrv.Shutdown(ctx); err != nil {
        logger.Error("shutdown error", zap.Error(err))
    }
}
```

### 5.2 Conversion Handler (POST /v1/conversions)

```go
// internal/orchestrator/handlers/convert.go
package handlers

import (
    "encoding/json"
    "net/http"
    "time"

    "github.com/google/uuid"
    convv1 "github.com/docforge/platform/gen/conversion/v1"
    "github.com/docforge/platform/internal/models"
    "go.uber.org/zap"
)

type ConvertRequest struct {
    HTML      string          `json:"html"`
    URL       string          `json:"url"`        // alternative input
    Options   ConvertOptions  `json:"options"`
    WebhookURL string         `json:"webhook_url"` // ignored in Stage 1
}

type ConvertOptions struct {
    Format      string  `json:"format"`       // "A4", "Letter"
    Orientation string  `json:"orientation"`  // "portrait", "landscape"
    MarginTop   string  `json:"margin_top"`
    MarginRight string  `json:"margin_right"`
    MarginBottom string `json:"margin_bottom"`
    MarginLeft  string  `json:"margin_left"`
    Scale       float64 `json:"scale"`
    PrintBackground bool `json:"print_background"`
}

type ConvertResponse struct {
    JobID       string    `json:"job_id"`
    Status      string    `json:"status"`
    DownloadURL string    `json:"download_url,omitempty"`
    ExpiresAt   time.Time `json:"expires_at,omitempty"`
    Error       *APIError `json:"error,omitempty"`
    DurationMs  int64     `json:"duration_ms,omitempty"`
    PageCount   int32     `json:"page_count,omitempty"`
}

type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

func (h *Handler) PostConversion(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    correlationID := r.Header.Get("X-Correlation-ID")
    if correlationID == "" {
        correlationID = uuid.New().String()
    }

    log := h.logger.With(
        zap.String("correlation_id", correlationID),
        zap.String("handler", "PostConversion"),
    )

    // Parse and validate
    var req ConvertRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        writeError(w, http.StatusBadRequest, "INVALID_JSON", "Request body is not valid JSON")
        return
    }
    if req.HTML == "" && req.URL == "" {
        writeError(w, http.StatusUnprocessableEntity, "MISSING_INPUT",
            "Either 'html' or 'url' must be provided")
        return
    }
    if len(req.HTML) > 50*1024*1024 { // 50MB limit
        writeError(w, http.StatusRequestEntityTooLarge, "INPUT_TOO_LARGE",
            "HTML input exceeds 50MB limit")
        return
    }

    // Check rate limit
    apiKeyID := r.Context().Value("api_key_id").(string)
    allowed, remaining, resetAt, err := h.rateLimiter.Check(ctx, "api_key:"+apiKeyID)
    if err != nil {
        log.Warn("rate limiter error, allowing request", zap.Error(err))
    }
    w.Header().Set("X-RateLimit-Remaining", fmt.Sprintf("%d", remaining))
    w.Header().Set("X-RateLimit-Reset", fmt.Sprintf("%d", resetAt.Unix()))
    if !allowed {
        writeError(w, http.StatusTooManyRequests, "RATE_LIMIT_EXCEEDED",
            "Monthly conversion limit reached")
        return
    }

    // Create job in DB
    jobID := uuid.New()
    job := &models.Job{
        ID:            jobID,
        CorrelationID: uuid.MustParse(correlationID),
        Status:        models.StatusPending,
        Engine:        models.EngineChromium,
        InputFormat:   "html",
        OutputFormat:  "pdf",
        Options:       req.Options,
        ExpiresAt:     time.Now().Add(24 * time.Hour),
    }
    if err := h.jobStore.Create(ctx, job); err != nil {
        log.Error("failed to create job", zap.Error(err))
        writeError(w, http.StatusInternalServerError, "DB_ERROR", "Failed to create job")
        return
    }

    // Cache initial status in Redis
    h.cache.SetJobStatus(ctx, jobID.String(), "pending", 300)

    // Invoke worker synchronously (Stage 1 — no queue)
    start := time.Now()
    job.Status = models.StatusProcessing
    h.jobStore.UpdateStatus(ctx, jobID, models.StatusProcessing, nil)

    grpcCtx, cancel := context.WithTimeout(ctx, 90*time.Second)
    defer cancel()

    resp, err := h.workerClient.Convert(grpcCtx, &convv1.ConvertRequest{
        JobId:         jobID.String(),
        CorrelationId: correlationID,
        InputFormat:   "html",
        OutputFormat:  "pdf",
        InputData:     []byte(req.HTML),
        Options:       optionsToStruct(req.Options),
        TimeoutSeconds: 85,
    })

    durationMs := time.Since(start).Milliseconds()

    if err != nil || !resp.Success {
        errCode := "CONVERSION_FAILED"
        errMsg := "Conversion engine returned an error"
        if err != nil {
            errMsg = err.Error()
        } else {
            errCode = resp.ErrorCode
            errMsg = resp.ErrorMessage
        }
        h.jobStore.UpdateStatus(ctx, jobID, models.StatusFailed, &models.JobError{
            Code: errCode, Message: errMsg,
        })
        h.cache.SetJobStatus(ctx, jobID.String(), "failed", 300)
        log.Error("conversion failed",
            zap.String("job_id", jobID.String()),
            zap.Int64("duration_ms", durationMs),
            zap.String("error", errMsg),
        )
        w.WriteHeader(http.StatusInternalServerError)
        writeJSON(w, ConvertResponse{
            JobID:  jobID.String(),
            Status: "failed",
            Error:  &APIError{Code: errCode, Message: errMsg},
        })
        return
    }

    // Generate presigned URL
    presignedURL, expiresAt, err := h.storage.PresignGet(ctx, resp.OutputS3Key, 1*time.Hour)
    if err != nil {
        log.Error("failed to generate presigned URL", zap.Error(err))
        writeError(w, http.StatusInternalServerError, "STORAGE_ERROR",
            "Failed to generate download URL")
        return
    }

    h.jobStore.UpdateStatus(ctx, jobID, models.StatusCompleted, nil)
    h.cache.SetJobStatus(ctx, jobID.String(), "completed", 300)

    log.Info("conversion successful",
        zap.String("job_id", jobID.String()),
        zap.Int64("duration_ms", durationMs),
        zap.Int64("output_bytes", resp.OutputSizeBytes),
    )

    writeJSON(w, ConvertResponse{
        JobID:       jobID.String(),
        Status:      "completed",
        DownloadURL: presignedURL,
        ExpiresAt:   expiresAt,
        DurationMs:  durationMs,
        PageCount:   resp.PageCount,
    })
}
```

### 5.3 Chromium Worker (Node.js)

```javascript
// worker-chromium/src/server.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
const puppeteer = require('puppeteer-core');
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
const { v4: uuidv4 } = require('uuid');
const crypto = require('crypto');

const MAX_CONCURRENT = parseInt(process.env.MAX_CONCURRENT_CONVERSIONS || '3');
const s3 = new S3Client({ region: process.env.AWS_REGION || 'us-east-1' });
const BUCKET = process.env.S3_OUTPUT_BUCKET;

let activeBrowser = null;
let activeConversions = 0;

async function getBrowser() {
    if (!activeBrowser || !activeBrowser.isConnected()) {
        activeBrowser = await puppeteer.launch({
            executablePath: process.env.CHROME_PATH || '/usr/bin/chromium',
            args: [
                '--no-sandbox',
                '--disable-setuid-sandbox',
                '--disable-dev-shm-usage',
                '--disable-gpu',
                '--run-all-compositor-stages-before-draw',
                '--font-render-hinting=none',
                `--js-flags=--max-old-space-size=${process.env.NODE_MAX_MEMORY || 512}`,
            ],
            headless: 'new',
        });
        console.log(JSON.stringify({
            level: 'info', service: 'worker-chromium',
            message: 'Browser instance launched',
        }));
    }
    return activeBrowser;
}

async function convertImpl(call, callback) {
    const { job_id, correlation_id, input_data, options, timeout_seconds } = call.request;
    const log = (level, msg, extra = {}) => console.log(JSON.stringify({
        level, service: 'worker-chromium', job_id, correlation_id,
        message: msg, timestamp: new Date().toISOString(), ...extra,
    }));

    if (activeConversions >= MAX_CONCURRENT) {
        return callback(null, {
            job_id, success: false,
            error_code: 'WORKER_BUSY',
            error_message: `Worker at capacity (${MAX_CONCURRENT} active)`,
        });
    }

    activeConversions++;
    const startMs = Date.now();
    let page = null;

    try {
        const browser = await getBrowser();
        page = await browser.newPage();

        // Security: block external resources for HTML input mode
        await page.setRequestInterception(true);
        page.on('request', (req) => {
            const blockedTypes = ['image', 'font', 'stylesheet']; // allow if needed
            // Stage 1: allow all for simplicity, block in Stage 2
            req.continue();
        });

        await page.setViewport({ width: 1280, height: 1024 });

        const html = Buffer.from(input_data).toString('utf8');
        await page.setContent(html, {
            waitUntil: ['load', 'networkidle0'],
            timeout: (timeout_seconds - 5) * 1000,
        });

        const pdfOptions = {
            format: options?.fields?.format?.stringValue || 'A4',
            landscape: options?.fields?.orientation?.stringValue === 'landscape',
            margin: {
                top: options?.fields?.margin_top?.stringValue || '1cm',
                right: options?.fields?.margin_right?.stringValue || '1cm',
                bottom: options?.fields?.margin_bottom?.stringValue || '1cm',
                left: options?.fields?.margin_left?.stringValue || '1cm',
            },
            printBackground: options?.fields?.print_background?.boolValue ?? true,
            scale: options?.fields?.scale?.numberValue || 1.0,
        };

        const pdfBuffer = await page.pdf(pdfOptions);
        const durationMs = Date.now() - startMs;

        // Upload to S3
        const s3Key = `outputs/${job_id}/result.pdf`;
        const checksum = crypto.createHash('sha256').update(pdfBuffer).digest('hex');

        await s3.send(new PutObjectCommand({
            Bucket: BUCKET,
            Key: s3Key,
            Body: pdfBuffer,
            ContentType: 'application/pdf',
            Metadata: {
                'job-id': job_id,
                'correlation-id': correlation_id,
                'checksum-sha256': checksum,
            },
        }));

        log('info', 'Conversion complete', { duration_ms: durationMs, output_bytes: pdfBuffer.length });

        callback(null, {
            job_id,
            success: true,
            output_s3_key: s3Key,
            duration_ms: durationMs,
            output_size_bytes: pdfBuffer.length,
            engine_version: await browser.version(),
        });
    } catch (err) {
        const durationMs = Date.now() - startMs;
        log('error', 'Conversion error', { error: err.message, duration_ms: durationMs });
        callback(null, {
            job_id,
            success: false,
            error_code: 'CONVERSION_ERROR',
            error_message: err.message,
        });
    } finally {
        if (page) await page.close().catch(() => {});
        activeConversions--;
    }
}

// gRPC server
const packageDef = protoLoader.loadSync('/app/proto/conversion/v1/conversion.proto', {
    keepCase: true, longs: String, enums: String, defaults: true, oneofs: true,
});
const proto = grpc.loadPackageDefinition(packageDef);
const server = new grpc.Server();

server.addService(proto.conversion.v1.ConversionWorker.service, {
    Convert: convertImpl,
    HealthCheck: (call, cb) => cb(null, {
        ready: true,
        active_conversions: activeConversions,
        max_concurrent: MAX_CONCURRENT,
    }),
});

const port = process.env.GRPC_PORT || '50051';
server.bindAsync(`0.0.0.0:${port}`, grpc.ServerCredentials.createInsecure(), (err, port) => {
    if (err) { console.error(err); process.exit(1); }
    server.start();
    console.log(JSON.stringify({ level: 'info', service: 'worker-chromium',
        message: `gRPC server listening on :${port}` }));
});

// Graceful shutdown
process.on('SIGTERM', async () => {
    server.tryShutdown(async () => {
        if (activeBrowser) await activeBrowser.close();
        process.exit(0);
    });
});
```

---

## 6. Dockerfiles

### 6.1 Orchestrator Dockerfile

```dockerfile
# Dockerfile.orchestrator
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags='-w -s -X main.Version=${VERSION}' \
    -o /bin/orchestrator ./cmd/orchestrator

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /bin/orchestrator /orchestrator
COPY --from=builder /src/migrations /migrations
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/orchestrator"]
```

### 6.2 Chromium Worker Dockerfile

```dockerfile
# Dockerfile.worker-chromium
FROM node:20-bookworm-slim

RUN apt-get update && apt-get install -y \
    chromium \
    fonts-liberation \
    fonts-noto \
    fonts-noto-cjk \
    --no-install-recommends && \
    rm -rf /var/lib/apt/lists/*

# Non-root user for security
RUN groupadd -r docforge && useradd -r -g docforge -G audio,video docforge

WORKDIR /app
COPY worker-chromium/package*.json ./
RUN npm ci --only=production

COPY worker-chromium/src ./src
COPY proto ./proto

ENV CHROME_PATH=/usr/bin/chromium
ENV NODE_ENV=production
ENV GRPC_PORT=50051
ENV MAX_CONCURRENT_CONVERSIONS=3

EXPOSE 50051
USER docforge
CMD ["node", "src/server.js"]
```

### 6.3 Docker Compose (Full Local Stack)

```yaml
# docker-compose.yml
version: '3.9'

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: docforge
      POSTGRES_USER: docforge
      POSTGRES_PASSWORD: docforge_dev_secret
    ports: ["5432:5432"]
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U docforge"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    ports: ["6379:6379"]
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin123
    ports: ["9000:9000", "9001:9001"]
    volumes:
      - minio_data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 10s
      timeout: 5s
      retries: 5

  minio-setup:
    image: minio/mc:latest
    depends_on:
      minio:
        condition: service_healthy
    entrypoint: >
      /bin/sh -c "
        mc alias set local http://minio:9000 minioadmin minioadmin123;
        mc mb local/docforge-inputs --ignore-existing;
        mc mb local/docforge-outputs --ignore-existing;
        mc anonymous set download local/docforge-outputs;
      "

  worker-chromium:
    build:
      context: .
      dockerfile: Dockerfile.worker-chromium
    environment:
      GRPC_PORT: "50051"
      AWS_REGION: us-east-1
      AWS_ACCESS_KEY_ID: minioadmin
      AWS_SECRET_ACCESS_KEY: minioadmin123
      AWS_ENDPOINT_URL: http://minio:9000
      S3_OUTPUT_BUCKET: docforge-outputs
      MAX_CONCURRENT_CONVERSIONS: "3"
    ports: ["50051:50051"]
    depends_on:
      minio:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e",
        "require('@grpc/grpc-js').credentials.createInsecure()"]
      interval: 10s
      retries: 3

  orchestrator:
    build:
      context: .
      dockerfile: Dockerfile.orchestrator
    environment:
      HTTP_PORT: "8080"
      DATABASE_URL: postgres://docforge:docforge_dev_secret@postgres:5432/docforge?sslmode=disable
      REDIS_ADDR: redis:6379
      CHROMIUM_WORKER_ADDR: worker-chromium:50051
      DB_MAX_CONNS: "25"
      DB_MIN_CONNS: "5"
      LOG_LEVEL: debug
    ports: ["8080:8080"]
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      worker-chromium:
        condition: service_started
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/healthz"]
      interval: 10s
      retries: 5

volumes:
  postgres_data:
  redis_data:
  minio_data:
```

---

## 7. Health Check Endpoints

```go
// internal/orchestrator/handlers/health.go
package handlers

func (h *Handler) Healthz(w http.ResponseWriter, r *http.Request) {
    // Liveness: is the process alive? Always 200 if we get here.
    w.Header().Set("Content-Type", "application/json")
    writeJSON(w, map[string]string{"status": "ok", "service": "orchestrator"})
}

func (h *Handler) Readyz(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
    defer cancel()

    checks := map[string]string{}
    healthy := true

    // Check DB
    if err := h.db.Ping(ctx); err != nil {
        checks["postgres"] = "unhealthy: " + err.Error()
        healthy = false
    } else {
        checks["postgres"] = "healthy"
    }

    // Check Redis
    if err := h.redis.Ping(ctx).Err(); err != nil {
        checks["redis"] = "unhealthy: " + err.Error()
        healthy = false
    } else {
        checks["redis"] = "healthy"
    }

    // Check worker gRPC
    resp, err := h.workerClient.HealthCheck(ctx, &convv1.HealthCheckRequest{})
    if err != nil || !resp.Ready {
        checks["worker_chromium"] = "unhealthy"
        healthy = false
    } else {
        checks["worker_chromium"] = fmt.Sprintf("healthy (%d/%d active)",
            resp.ActiveConversions, resp.MaxConcurrent)
    }

    status := http.StatusOK
    statusStr := "ready"
    if !healthy {
        status = http.StatusServiceUnavailable
        statusStr = "not_ready"
    }
    w.WriteHeader(status)
    writeJSON(w, map[string]interface{}{
        "status": statusStr,
        "checks": checks,
        "timestamp": time.Now().UTC(),
    })
}
```

---

## 8. Redis Rate Limiting (Fixed Window)

```go
// internal/ratelimit/fixed_window.go
package ratelimit

import (
    "context"
    "fmt"
    "time"

    "github.com/redis/go-redis/v9"
)

type FixedWindowLimiter struct {
    client     *redis.Client
    windowSize time.Duration
    limits     map[string]int64 // tier -> monthly limit (approximate via window)
}

func (l *FixedWindowLimiter) Check(ctx context.Context, key string, limit int64) (
    allowed bool, remaining int64, resetAt time.Time, err error,
) {
    now := time.Now().UTC()
    // Monthly window: key per calendar month
    windowKey := fmt.Sprintf("rl:%s:%d-%02d", key, now.Year(), now.Month())

    pipe := l.client.Pipeline()
    incr := pipe.Incr(ctx, windowKey)
    // Set expiry only on first call (EXPIRE only if > 1)
    pipe.ExpireNX(ctx, windowKey, 35*24*time.Hour) // slightly > 1 month
    _, err = pipe.Exec(ctx)
    if err != nil {
        return true, limit, now.AddDate(0, 1, 0), err // fail open
    }

    count := incr.Val()
    remaining = limit - count
    if remaining < 0 {
        remaining = 0
    }
    // Approximate reset: first day of next month
    resetAt = time.Date(now.Year(), now.Month()+1, 1, 0, 0, 0, 0, time.UTC)

    return count <= limit, remaining, resetAt, nil
}
```

---

## 9. API Request/Response Schemas

### POST /v1/conversions — Request
```json
{
  "html": "<!DOCTYPE html><html><body><h1>Hello DocForge</h1></body></html>",
  "options": {
    "format": "A4",
    "orientation": "portrait",
    "margin_top": "1cm",
    "margin_right": "1cm",
    "margin_bottom": "1cm",
    "margin_left": "1cm",
    "print_background": true,
    "scale": 1.0
  }
}
```

### POST /v1/conversions — Success Response (200)
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "download_url": "https://s3.us-east-1.amazonaws.com/docforge-outputs/outputs/550e8400/result.pdf?X-Amz-Expires=3600&...",
  "expires_at": "2025-01-15T15:30:00Z",
  "duration_ms": 1847,
  "page_count": 3
}
```

### GET /v1/conversions/{id} — Success Response
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "engine": "chromium",
  "created_at": "2025-01-15T14:30:00Z",
  "completed_at": "2025-01-15T14:30:01.847Z",
  "download_url": "https://...",
  "expires_at": "2025-01-15T15:30:00Z",
  "metadata": {
    "duration_ms": 1847,
    "page_count": 3,
    "output_size_bytes": 204800
  }
}
```

### Error Response Schema
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Monthly conversion limit reached. Upgrade your plan at docforge.io/pricing.",
    "docs_url": "https://docs.docforge.io/errors/RATE_LIMIT_EXCEEDED"
  },
  "job_id": null,
  "request_id": "req_abc123xyz"
}
```

---

## 10. Connection Pooling Configuration

### PostgreSQL (pgx pool)
```go
// internal/db/pool.go
func NewPool(dsn string, cfg PoolConfig) (*pgxpool.Pool, error) {
    config, err := pgxpool.ParseConfig(dsn)
    if err != nil {
        return nil, err
    }
    config.MaxConns = cfg.MaxConns
    config.MinConns = cfg.MinConns
    config.MaxConnLifetime = cfg.MaxConnLifetime
    config.MaxConnIdleTime = cfg.MaxConnIdleTime
    config.HealthCheckPeriod = cfg.HealthCheckPeriod
    // Statement cache per connection — reduces parse overhead
    config.ConnConfig.DefaultQueryExecMode = pgx.QueryExecModeCacheStatement
    config.ConnConfig.StatementCacheCapacity = 512

    return pgxpool.NewWithConfig(context.Background(), config)
}
```

**Stage 1 pool sizing rationale:**
| Parameter | Value | Reason |
|---|---|---|
| MaxConns | 25 | Orchestrator pods × 25 = PgBouncer input max |
| MinConns | 5 | Warm connections ready for burst |
| MaxConnLifetime | 30m | Prevents TCP/NAT timeout issues |
| MaxConnIdleTime | 5m | Release idle connections to pool |
| StatementCacheCapacity | 512 | Cache all prepared statements per conn |

### gRPC Worker Connection Pool
```go
// internal/worker/grpc_pool.go
func NewGRPCPool(addrs []string, logger *zap.Logger) *GRPCPool {
    conns := make([]*grpc.ClientConn, len(addrs))
    for i, addr := range addrs {
        conn, err := grpc.Dial(addr,
            grpc.WithTransportCredentials(insecure.NewCredentials()), // mTLS in Stage 3
            grpc.WithKeepaliveParams(keepalive.ClientParameters{
                Time:                10 * time.Second,
                Timeout:             5 * time.Second,
                PermitWithoutStream: true,
            }),
            grpc.WithDefaultCallOptions(
                grpc.MaxCallRecvMsgSize(100*1024*1024), // 100MB response
                grpc.MaxCallSendMsgSize(60*1024*1024),  // 60MB request
            ),
        )
        // ... error handling
        conns[i] = conn
    }
    return &GRPCPool{conns: conns}
}
```

---

## 11. Integration Test Suite

```go
// tests/integration/conversion_test.go
package integration

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
    "testing"
    "time"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

const baseURL = "http://localhost:8080"

func TestHappyPath_SimpleHTML(t *testing.T) {
    payload := map[string]interface{}{
        "html": "<html><body><h1>Test</h1><p>DocForge integration test</p></body></html>",
        "options": map[string]interface{}{"format": "A4"},
    }
    body, _ := json.Marshal(payload)
    resp, err := http.Post(baseURL+"/v1/conversions", "application/json", bytes.NewReader(body))
    require.NoError(t, err)
    defer resp.Body.Close()

    assert.Equal(t, http.StatusOK, resp.StatusCode)

    var result map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&result)
    assert.Equal(t, "completed", result["status"])
    assert.NotEmpty(t, result["job_id"])
    assert.NotEmpty(t, result["download_url"])
    assert.Greater(t, result["duration_ms"], float64(0))

    // Verify PDF is downloadable
    dlResp, err := http.Get(result["download_url"].(string))
    require.NoError(t, err)
    assert.Equal(t, http.StatusOK, dlResp.StatusCode)
    assert.Equal(t, "application/pdf", dlResp.Header.Get("Content-Type"))
}

func TestGetConversionStatus(t *testing.T) {
    jobID := createTestJob(t)
    resp, err := http.Get(fmt.Sprintf("%s/v1/conversions/%s", baseURL, jobID))
    require.NoError(t, err)
    assert.Equal(t, http.StatusOK, resp.StatusCode)
    var result map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&result)
    assert.Equal(t, jobID, result["job_id"])
    assert.Equal(t, "completed", result["status"])
}

func TestInvalidJSON_Returns400(t *testing.T) {
    resp, _ := http.Post(baseURL+"/v1/conversions", "application/json",
        bytes.NewReader([]byte("not json")))
    assert.Equal(t, http.StatusBadRequest, resp.StatusCode)
    var result map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&result)
    assert.Equal(t, "INVALID_JSON", result["error"].(map[string]interface{})["code"])
}

func TestMissingInput_Returns422(t *testing.T) {
    payload := map[string]interface{}{"options": map[string]interface{}{}}
    body, _ := json.Marshal(payload)
    resp, _ := http.Post(baseURL+"/v1/conversions", "application/json", bytes.NewReader(body))
    assert.Equal(t, http.StatusUnprocessableEntity, resp.StatusCode)
}

func TestOversizedInput_Returns413(t *testing.T) {
    bigHTML := make([]byte, 51*1024*1024)
    for i := range bigHTML { bigHTML[i] = 'A' }
    payload := map[string]interface{}{"html": string(bigHTML)}
    body, _ := json.Marshal(payload)
    resp, _ := http.Post(baseURL+"/v1/conversions", "application/json", bytes.NewReader(body))
    assert.Equal(t, http.StatusRequestEntityTooLarge, resp.StatusCode)
}

func TestNotFound_Returns404(t *testing.T) {
    resp, _ := http.Get(baseURL + "/v1/conversions/00000000-0000-0000-0000-000000000000")
    assert.Equal(t, http.StatusNotFound, resp.StatusCode)
}

func TestConcurrentConversions(t *testing.T) {
    const concurrency = 10
    results := make(chan int, concurrency)
    for i := 0; i < concurrency; i++ {
        go func() {
            payload := map[string]interface{}{
                "html": fmt.Sprintf("<html><body><p>Job %d</p></body></html>", i),
            }
            body, _ := json.Marshal(payload)
            resp, _ := http.Post(baseURL+"/v1/conversions", "application/json",
                bytes.NewReader(body))
            results <- resp.StatusCode
        }()
    }
    successCount := 0
    for i := 0; i < concurrency; i++ {
        if code := <-results; code == http.StatusOK { successCount++ }
    }
    assert.GreaterOrEqual(t, successCount, 8, "at least 80% of concurrent requests should succeed")
}
```

---

## 12. Week-by-Week Execution Plan

### Week 4: Database Foundation & Project Scaffolding
**Goal:** Repository structure, CI pipeline baseline, DB migrations running.

```bash
# Initialize Go module
go mod init github.com/docforge/platform
go get github.com/jackc/pgx/v5
go get github.com/redis/go-redis/v9
go get go.uber.org/zap
go get github.com/google/uuid
go get google.golang.org/grpc
go get google.golang.org/protobuf
go get github.com/golang-migrate/migrate/v4
```

- [ ] Monorepo layout: `cmd/`, `internal/`, `worker-chromium/`, `proto/`, `migrations/`, `tests/`
- [ ] All 4 migration files written and tested (`migrate up` / `migrate down` idempotent)
- [ ] pgx pool abstraction with retry logic on startup
- [ ] Docker Compose with postgres + redis + minio only (no apps yet)
- [ ] GitHub Actions: lint (golangci-lint), fmt, `go test ./...` on push
- [ ] Commit secret scanning (detect-secrets pre-commit hook)

### Week 5: Chromium Worker Service
**Goal:** Worker that accepts gRPC, converts HTML, uploads to S3.

- [ ] Protobuf compiled, Go stubs generated, checked into repo
- [ ] `worker-chromium/src/server.js` complete with graceful shutdown
- [ ] Dockerfile.worker-chromium builds and runs locally
- [ ] Manual test: `grpcurl` to verify Convert RPC
- [ ] S3 upload verified against MinIO, presigned URL retrievable
- [ ] Structured JSON logging with all required fields
- [ ] Unit tests for PDF option mapping logic

```bash
# Smoke test the gRPC worker directly
grpcurl -plaintext -proto proto/conversion/v1/conversion.proto \
  -d '{"job_id": "test-1", "input_format": "html", "output_format": "pdf",
       "input_data": "PGh0bWw+PGJvZHk+SGVsbG8hPC9ib2R5PjwvaHRtbD4="}' \
  localhost:50051 conversion.v1.ConversionWorker/Convert
```

### Week 6: Orchestrator Service Core
**Goal:** Go orchestrator with DB operations, gRPC client to worker.

- [ ] `cmd/orchestrator/main.go` with graceful shutdown
- [ ] `internal/orchestrator/handlers/convert.go` — POST handler
- [ ] `internal/orchestrator/handlers/status.go` — GET handler
- [ ] `internal/db/jobs.go` — Create, UpdateStatus, GetByID queries (pgx named queries)
- [ ] `internal/worker/grpc_pool.go` — gRPC client wrapper
- [ ] `/healthz` and `/readyz` endpoints
- [ ] Migration runs on startup via init in main.go
- [ ] Middleware: request ID injection, structured logging, panic recovery

### Week 7: Redis Integration & Rate Limiting
**Goal:** Job status caching, fixed-window rate limiter.

- [ ] `internal/ratelimit/fixed_window.go` complete and tested
- [ ] `internal/cache/job_status.go` — SetJobStatus, GetJobStatus
- [ ] Cache-aside pattern: GET /v1/conversions/{id} checks Redis first, falls back to PostgreSQL
- [ ] Correlation ID propagated from HTTP header through gRPC metadata to worker logs
- [ ] Rate limit headers on all responses (`X-RateLimit-Remaining`, `X-RateLimit-Reset`)
- [ ] `docker-compose up` brings up the full stack including orchestrator

### Week 8: Storage Service & Presigned URLs
**Goal:** Dedicated storage service (can start as internal package, promote to service in Stage 3).

- [ ] `internal/storage/s3.go` — PutObject, GetObject, PresignGet, Delete
- [ ] Presigned URL expiry = 1 hour (configurable via env `PRESIGN_TTL_SECONDS`)
- [ ] File record written to `files` table on every upload
- [ ] Checksum (SHA-256) computed and stored in file metadata
- [ ] `/v1/conversions/{id}/download` endpoint — redirects to presigned URL
- [ ] S3 lifecycle policy configured: delete outputs after 24h (matching `expires_at`)

### Week 9: Integration Tests, Error Handling, Polish
**Goal:** Test suite green, all error cases handled.

- [ ] All 7 integration tests in `tests/integration/conversion_test.go` passing
- [ ] Error propagation: worker timeout → orchestrator returns 504 with `CONVERSION_TIMEOUT`
- [ ] Malformed HTML handled (worker doesn't crash, returns structured error)
- [ ] `conversion_results` table populated on every completion
- [ ] Graceful shutdown: in-flight conversions complete before process exits
- [ ] Load test: `k6 run --vus 20 --duration 60s tests/load/basic.js` — P95 < 10s, 0% error rate
- [ ] All secrets moved to `.env` file (never committed), documented in `.env.example`

### Week 10: Quality Gates, Documentation, Stage Review
**Goal:** Stage 1 complete, handoff to Stage 2 approved.

- [ ] README with `docker-compose up` → working conversion in under 5 minutes
- [ ] OpenAPI 3.0 spec generated and validated against actual API behavior
- [ ] Postman collection with all endpoints and example payloads
- [ ] All quality gates below pass
- [ ] Architecture review session with full team
- [ ] Runbook: what to do when postgres is down, worker crashes, S3 unavailable

---

## 13. Team Responsibilities

| Role | Weeks 4-5 Tasks | Weeks 6-7 Tasks | Weeks 8-10 Tasks |
|---|---|---|---|
| **Backend Lead (Go)** | Repo scaffolding, go.mod, DB migrations, pgx pool | Orchestrator handlers, gRPC client pool, middleware | Storage package, presigned URLs, graceful shutdown |
| **Backend Eng #2 (Go)** | Schema review, index strategy, Flyway/migrate setup | Job model, CRUD operations, cache-aside pattern | Rate limiter, error handling, conversion_results writes |
| **Node.js / Puppeteer Eng** | Chromium worker gRPC server, PDF option mapping | Browser lifecycle mgmt (reuse vs. per-job), S3 upload | Worker health check, memory profiling, graceful shutdown |
| **DevOps / Platform** | Docker Compose, GitHub Actions CI, MinIO setup | Dockerfile.orchestrator multi-stage, .env.example | k6 load test, S3 lifecycle policies, local K8s (kind) |
| **QA Eng** | Test plan doc, happy-path manual testing | Integration test suite skeleton | All 7 test cases passing, edge case discovery |
| **Tech Lead** | Architecture review, proto definition sign-off | Code review: connection pooling, error handling | Quality gate sign-off, Stage 2 planning kickoff |

---

## 14. Quality Gates — Must Pass Before Stage 2

All of the following must be verified by the Tech Lead before Stage 2 begins:

### Functional Gates
- [ ] `POST /v1/conversions` with 1KB HTML → 200 + valid PDF download URL in < 3s P50
- [ ] `POST /v1/conversions` with 10MB HTML → 200 + valid PDF in < 15s P95
- [ ] `GET /v1/conversions/{known_id}` → correct job metadata from Redis cache
- [ ] `GET /v1/conversions/{unknown_id}` → 404 with error body
- [ ] Missing `html` field → 422 with `MISSING_INPUT` code
- [ ] Payload > 50MB → 413 with `INPUT_TOO_LARGE` code
- [ ] `/healthz` returns 200 always when process is alive
- [ ] `/readyz` returns 503 when postgres is stopped (`docker stop postgres`)

### Performance Gates
- [ ] k6: 20 concurrent users, 60s, P95 < 10s, error rate = 0%
- [ ] Worker memory: < 500MB RSS per Chromium instance under sustained load
- [ ] Orchestrator: < 50MB RSS at rest, < 200MB under 20 concurrent requests
- [ ] DB connection pool: no `pgx: pool exhausted` errors in logs under load test

### Code Quality Gates
- [ ] `golangci-lint run` exits 0 (errcheck, staticcheck, govet, ineffassign all enabled)
- [ ] `go test ./... -race` exits 0 (no data races detected)
- [ ] 80%+ line coverage on `internal/orchestrator/handlers/` package
- [ ] No `TODO: fix in prod` or hardcoded credentials in any file
- [ ] `docker-compose up` from clean state → working API in < 2 minutes

### Operational Gates
- [ ] All logs are structured JSON with `correlation_id`, `service`, `level`, `timestamp`, `job_id`
- [ ] Killing the orchestrator pod mid-conversion: worker completes, result is stored, status is queryable on restart
- [ ] S3 presigned URL is valid and downloadable for exactly 1 hour
- [ ] `migrate down 1` + `migrate up` produces identical schema (migration idempotency verified)
- [ ] `.env.example` documents every required environment variable with description and example value

---

## 15. Known Deferrals (Explicit Scope Exclusions)

These items are **intentionally excluded** from Stage 1 to preserve focus. Document them in the backlog now:

| Item | Target Stage | Notes |
|---|---|---|
| RabbitMQ async queue | Stage 2 | Direct gRPC is sufficient for sync-only MVP |
| Kong API Gateway | Stage 2 | nginx reverse proxy is sufficient for Stage 1 |
| Auth Service (JWT/OAuth) | Stage 2 | API key stub in middleware is acceptable |
| Webhook delivery | Stage 2 | No async mode yet |
| Multi-engine routing | Stage 3 | Only Chromium in Stage 1 |
| mTLS between services | Stage 3 | Insecure transport within Docker network |
| Kubernetes deployment | Stage 3 | Docker Compose only |
| Billing integration | Stage 4 | Rate limiting is enforced but not billed |
| gVisor sandboxing | Stage 3 | Standard Docker for Stage 1 |

This deferral list must be reviewed at the Stage 1 retrospective and backlog items created before Stage 2 planning begins.

---

# Stage 2 — Multi-Engine & Job Queue System (Weeks 11–17)

## 1. Purpose & Goals

Stage 1 delivered a synchronous single-engine conversion API. Stage 2 transforms DocForge into a production-grade asynchronous conversion platform capable of handling thousands of concurrent jobs across five discrete conversion engines, each sandboxed, independently scalable, and quality-scored. The fundamental architectural shift is decoupling HTTP ingestion from compute execution via a durable message queue — enabling the platform to absorb traffic spikes, survive transient failures, and optimize throughput per engine type.

**Strategic objectives for Weeks 11–17:**

- **Durability**: No job is lost. Every submitted conversion persists to PostgreSQL and RabbitMQ before the API returns. Quorum queues provide multi-node replication. If the entire cluster restarts, jobs resume automatically.
- **Heterogeneous engines**: Chromium/Puppeteer for JavaScript-heavy HTML, WeasyPrint for CSS-first documents, Paged.js for paginated layouts, wkhtmltopdf for legacy compatibility, LibreOffice for DOCX/XLSX/PPTX. Each engine runs in its own worker pool with a separate queue, resource profile, and concurrency limit.
- **Async-first API**: `POST /v1/conversions` returns `202 Accepted` with a job ID in under 50ms. Callers poll `GET /v1/conversions/{id}` or register a webhook endpoint. Sync mode (Stage 1) is preserved as an opt-in for jobs under 30 seconds.
- **Engine routing intelligence**: The Engine Manager evaluates request metadata, file type, declared preferences, account tier, and real-time engine health to route each job to the optimal engine.
- **Operational resilience**: Dead letter queues capture poison messages. Circuit breakers prevent engine cascade failures. Poison message detection halts repeated crash loops. gVisor isolates every engine subprocess.

---

## 2. RabbitMQ Cluster Deployment (Week 11)

### 2.1 Cluster Topology

Deploy a 3-node RabbitMQ cluster in the `docforge-data` namespace using the RabbitMQ Cluster Operator. All nodes must reach quorum for queue declarations to succeed, protecting against split-brain scenarios.

```yaml
# k8s/rabbitmq/cluster.yaml
apiVersion: rabbitmq.com/v1beta1
kind: RabbitmqCluster
metadata:
  name: docforge-rabbitmq
  namespace: docforge-data
spec:
  replicas: 3
  image: rabbitmq:3.13-management
  resources:
    requests:
      cpu: "2"
      memory: 4Gi
    limits:
      cpu: "4"
      memory: 8Gi
  persistence:
    storageClassName: fast-ssd
    storage: 50Gi
  rabbitmq:
    additionalConfig: |
      vm_memory_high_watermark.relative = 0.6
      vm_memory_high_watermark_paging_ratio = 0.75
      disk_free_limit.relative = 2.0
      channel_max = 2047
      consumer_timeout = 1800000
      heartbeat = 60
      log.console = true
      log.console.level = info
      management.load_definitions = /etc/rabbitmq/definitions.json
    additionalPlugins:
      - rabbitmq_management
      - rabbitmq_prometheus
      - rabbitmq_shovel
      - rabbitmq_shovel_management
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app.kubernetes.io/name: docforge-rabbitmq
          topologyKey: kubernetes.io/hostname
```

### 2.2 Queue Topology Declarations

Define all exchanges, queues, and bindings via a definitions JSON loaded at broker startup. Never rely on application-side queue declarations in production — topology is infrastructure.

```json
// k8s/rabbitmq/definitions.json
{
  "exchanges": [
    {
      "name": "conversion.direct",
      "vhost": "/docforge",
      "type": "direct",
      "durable": true,
      "auto_delete": false,
      "arguments": {}
    },
    {
      "name": "conversion.priority",
      "vhost": "/docforge",
      "type": "direct",
      "durable": true,
      "arguments": {}
    },
    {
      "name": "conversion.dead-letter",
      "vhost": "/docforge",
      "type": "fanout",
      "durable": true,
      "arguments": {}
    },
    {
      "name": "conversion.retry",
      "vhost": "/docforge",
      "type": "direct",
      "durable": true,
      "arguments": {}
    }
  ],
  "queues": [
    {
      "name": "conversion.chromium",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-delivery-limit": 3,
        "x-dead-letter-exchange": "conversion.dead-letter",
        "x-dead-letter-routing-key": "chromium",
        "x-max-length": 10000
      }
    },
    {
      "name": "conversion.weasyprint",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-delivery-limit": 3,
        "x-dead-letter-exchange": "conversion.dead-letter",
        "x-dead-letter-routing-key": "weasyprint",
        "x-max-length": 5000
      }
    },
    {
      "name": "conversion.pagedjs",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-delivery-limit": 3,
        "x-dead-letter-exchange": "conversion.dead-letter",
        "x-max-length": 5000
      }
    },
    {
      "name": "conversion.libreoffice",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-delivery-limit": 3,
        "x-dead-letter-exchange": "conversion.dead-letter",
        "x-max-length": 3000
      }
    },
    {
      "name": "conversion.chromium.priority",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-delivery-limit": 3,
        "x-dead-letter-exchange": "conversion.dead-letter"
      }
    },
    {
      "name": "conversion.dead-letter.chromium",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-message-ttl": 604800000
      }
    },
    {
      "name": "conversion.dead-letter.weasyprint",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-message-ttl": 604800000
      }
    },
    {
      "name": "conversion.retry.delay",
      "vhost": "/docforge",
      "durable": true,
      "arguments": {
        "x-queue-type": "quorum",
        "x-message-ttl": 16000,
        "x-dead-letter-exchange": "conversion.direct"
      }
    }
  ],
  "bindings": [
    {"source": "conversion.direct", "vhost": "/docforge", "destination": "conversion.chromium", "routing_key": "chromium", "arguments": {}},
    {"source": "conversion.direct", "vhost": "/docforge", "destination": "conversion.weasyprint", "routing_key": "weasyprint", "arguments": {}},
    {"source": "conversion.direct", "vhost": "/docforge", "destination": "conversion.pagedjs", "routing_key": "pagedjs", "arguments": {}},
    {"source": "conversion.direct", "vhost": "/docforge", "destination": "conversion.libreoffice", "routing_key": "libreoffice", "arguments": {}},
    {"source": "conversion.priority", "vhost": "/docforge", "destination": "conversion.chromium.priority", "routing_key": "chromium.priority", "arguments": {}},
    {"source": "conversion.dead-letter", "vhost": "/docforge", "destination": "conversion.dead-letter.chromium", "routing_key": "chromium", "arguments": {}},
    {"source": "conversion.dead-letter", "vhost": "/docforge", "destination": "conversion.dead-letter.weasyprint", "routing_key": "weasyprint", "arguments": {}}
  ]
}
```

### 2.3 ASCII Queue Topology Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                     RabbitMQ Cluster (3-node quorum)                │
│                                                                     │
│  EXCHANGES                        QUEUES                            │
│  ─────────                        ──────                            │
│                                                                     │
│  conversion.direct ──┬──────────► conversion.chromium              │
│  (direct)            ├──────────► conversion.weasyprint            │
│                      ├──────────► conversion.pagedjs               │
│                      └──────────► conversion.libreoffice           │
│                                                                     │
│  conversion.priority ──────────► conversion.chromium.priority      │
│  (direct)                                                           │
│                                                                     │
│  conversion.retry ─────────────► conversion.retry.delay            │
│  (direct)                         (TTL: 1s→16s, DLX→direct)       │
│                                                                     │
│  conversion.dead-letter ─┬──────► conversion.dead-letter.chromium  │
│  (fanout)                ├──────► conversion.dead-letter.weasyprint│
│                          └──────► conversion.dead-letter.pagedjs   │
│                                                                     │
│  All queues: x-queue-type=quorum, x-delivery-limit=3               │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.4 Quorum Queue Policy via CLI

```bash
# Apply after cluster is up
kubectl exec -n docforge-data docforge-rabbitmq-server-0 -- \
  rabbitmqctl set_policy quorum-all "^conversion\." \
  '{"ha-mode":"all","ha-sync-mode":"automatic"}' \
  --priority 1 --apply-to queues --vhost /docforge

# Verify
kubectl exec -n docforge-data docforge-rabbitmq-server-0 -- \
  rabbitmqctl list_queues name type state messages consumers --vhost /docforge
```

---

## 3. Worker Pool Architecture & State Machine (Weeks 11–13)

### 3.1 10-State Worker State Machine

```
                    ┌──────────────────────────────────────────┐
                    │           WORKER STATE MACHINE           │
                    └──────────────────────────────────────────┘

     ┌──────┐    msg arrives    ┌──────────┐  lock acquired  ┌─────────┐
     │ IDLE │──────────────────►│ CLAIMING │────────────────►│ CLAIMED │
     └──────┘                  └──────────┘                 └─────────┘
        ▲                           │                             │
        │                    lock failed                   download src
        │                    (nack,requeue)                       │
        │                           ▼                             ▼
        │                        IDLE                    ┌─────────────┐
        │                                                │ DOWNLOADING │
        │                                                └─────────────┘
        │                                                      │
        │                                               src ready
        │                                                      │
        │                                                      ▼
        │                                             ┌─────────────┐
        │                                             │  CONVERTING │
        │                                             └─────────────┘
        │                                                      │
        │                                            engine completes
        │                                                      │
        │                                                      ▼
        │                                             ┌──────────────┐
        │                                             │  UPLOADING   │
        │                                             └──────────────┘
        │                                                      │
        │                                             upload to S3
        │                                                      │
        │                                                      ▼
        │                                            ┌────────────────┐
        │                                            │  COMPLETING    │
        │                                            └────────────────┘
        │                                                      │
        │                                         update DB + emit event
        │                                                      │
        └──────────────────────────────────────────────────────┘

   ERROR STATES (from any state):
   ┌────────────┐    retry < 3    ┌──────────────┐    retry = 3    ┌─────────┐
   │   FAILED   │───────────────►│   RETRYING   │───────────────►│  DEAD   │
   └────────────┘                └──────────────┘                └─────────┘
                                  (nack, delay=2^n)               (nack, no requeue)
```

### 3.2 Worker Consumer Implementation (Go)

```go
// internal/worker/consumer.go
package worker

import (
    "context"
    "encoding/json"
    "fmt"
    "time"

    amqp "github.com/rabbitmq/amqp091-go"
    "go.uber.org/zap"
)

type WorkerState int

const (
    StateIdle WorkerState = iota
    StateClaiming
    StateClaimed
    StateDownloading
    StateConverting
    StateUploading
    StateCompleting
    StateFailed
    StateRetrying
    StateDead
)

type ConversionJob struct {
    JobID      string            `json:"job_id"`
    AccountID  string            `json:"account_id"`
    Engine     string            `json:"engine"`
    SourceURL  string            `json:"source_url"`
    Format     string            `json:"format"`
    Options    map[string]any    `json:"options"`
    RetryCount int               `json:"retry_count"`
    Priority   int               `json:"priority"`
    EnqueuedAt time.Time         `json:"enqueued_at"`
    Metadata   map[string]string `json:"metadata"`
}

type Worker struct {
    id          string
    engine      Engine
    channel     *amqp.Channel
    db          Repository
    storage     StorageClient
    events      EventPublisher
    logger      *zap.Logger
    state       WorkerState
    circuitOpen bool
    metrics     MetricsCollector
}

func (w *Worker) Start(ctx context.Context, queueName string) error {
    // prefetch=1 is CRITICAL — prevents one slow job from blocking others
    if err := w.channel.Qos(1, 0, false); err != nil {
        return fmt.Errorf("qos setup failed: %w", err)
    }

    deliveries, err := w.channel.ConsumeWithContext(
        ctx,
        queueName,
        w.id,    // consumer tag
        false,   // autoAck=false — manual acknowledgment required
        false,   // exclusive
        false,   // noLocal
        false,   // noWait
        nil,
    )
    if err != nil {
        return fmt.Errorf("consume failed: %w", err)
    }

    w.logger.Info("worker started", zap.String("id", w.id), zap.String("queue", queueName))

    for {
        select {
        case <-ctx.Done():
            return w.gracefulShutdown()
        case delivery, ok := <-deliveries:
            if !ok {
                return fmt.Errorf("delivery channel closed")
            }
            w.processDelivery(ctx, delivery)
        }
    }
}

func (w *Worker) processDelivery(ctx context.Context, d amqp.Delivery) {
    start := time.Now()
    w.setState(StateClaiming)

    var job ConversionJob
    if err := json.Unmarshal(d.Body, &job); err != nil {
        w.logger.Error("unmarshal failed — poison message", zap.Error(err))
        // Reject without requeue — goes to DLQ
        _ = d.Nack(false, false)
        w.setState(StateIdle)
        return
    }

    // Poison message detection: too many redeliveries
    if d.Redelivered && job.RetryCount >= 3 {
        w.logger.Warn("poison message detected", zap.String("job_id", job.JobID))
        _ = w.db.UpdateJobStatus(ctx, job.JobID, "failed", "max retries exceeded")
        _ = d.Nack(false, false)
        w.setState(StateIdle)
        return
    }

    jobCtx, cancel := context.WithTimeout(ctx, 10*time.Minute)
    defer cancel()

    if err := w.executeJob(jobCtx, &job); err != nil {
        w.logger.Error("job failed",
            zap.String("job_id", job.JobID),
            zap.Int("retry", job.RetryCount),
            zap.Error(err),
        )
        w.metrics.IncrCounter("job.failed", map[string]string{"engine": job.Engine})

        if job.RetryCount < 3 {
            // Nack without requeue — x-delivery-limit handles retry via quorum queue
            // The quorum queue's delivery limit triggers DLQ after 3 attempts
            _ = d.Nack(false, false)
        } else {
            _ = d.Nack(false, false) // Final nack — DLQ
        }
        w.setState(StateIdle)
        return
    }

    _ = d.Ack(false)
    w.metrics.Histogram("job.duration", time.Since(start).Seconds(), map[string]string{"engine": job.Engine})
    w.setState(StateIdle)
}

func (w *Worker) executeJob(ctx context.Context, job *ConversionJob) error {
    // CLAIMING → CLAIMED: optimistic lock in DB
    w.setState(StateClaimed)
    if err := w.db.ClaimJob(ctx, job.JobID, w.id); err != nil {
        return fmt.Errorf("claim failed (race condition): %w", err)
    }

    // CLAIMED → DOWNLOADING
    w.setState(StateDownloading)
    srcPath, err := w.storage.Download(ctx, job.SourceURL)
    if err != nil {
        _ = w.db.UpdateJobStatus(ctx, job.JobID, "failed", err.Error())
        return fmt.Errorf("download failed: %w", err)
    }
    defer w.storage.Cleanup(srcPath)

    // DOWNLOADING → CONVERTING
    w.setState(StateConverting)
    result, err := w.engine.Convert(ctx, srcPath, job.Options)
    if err != nil {
        _ = w.db.UpdateJobStatus(ctx, job.JobID, "failed", err.Error())
        return fmt.Errorf("conversion failed: %w", err)
    }

    // CONVERTING → UPLOADING
    w.setState(StateUploading)
    outputKey := fmt.Sprintf("outputs/%s/%s.pdf", job.AccountID, job.JobID)
    if err := w.storage.Upload(ctx, result.FilePath, outputKey); err != nil {
        return fmt.Errorf("upload failed: %w", err)
    }

    // UPLOADING → COMPLETING
    w.setState(StateCompleting)
    if err := w.db.CompleteJob(ctx, job.JobID, outputKey, result.Metrics); err != nil {
        return fmt.Errorf("completion failed: %w", err)
    }

    w.events.Emit(ctx, "job.completed", JobCompletedEvent{
        JobID:     job.JobID,
        AccountID: job.AccountID,
        OutputKey: outputKey,
        Metrics:   result.Metrics,
    })

    return nil
}

func (w *Worker) setState(s WorkerState) {
    w.state = s
    w.metrics.Gauge("worker.state", float64(s), map[string]string{"worker_id": w.id})
}
```

### 3.3 PostgreSQL Job Claim — Optimistic Locking

```sql
-- Atomic claim prevents two workers from processing the same job
UPDATE conversion_jobs
SET 
    status = 'claimed',
    worker_id = $2,
    claimed_at = NOW()
WHERE 
    job_id = $1 
    AND status = 'queued'
RETURNING job_id;
-- If 0 rows returned, another worker won the race — reject delivery
```

---

## 4. Engine Manager Service (Week 12)

### 4.1 Engine Capability Matrix

```go
// internal/engine-manager/capability.go

type EngineCapability struct {
    Name           string
    SupportedInputs []string
    OutputFormats  []string
    MaxFileSizeMB  int
    SupportsJS     bool
    SupportsCSSPaged bool
    QualityScore   float64  // 0.0–1.0, updated dynamically
    AvgLatencyMs   int64
    Healthy        bool
    ConcurrencyMax int
}

var EngineMatrix = map[string]EngineCapability{
    "chromium": {
        Name:            "chromium",
        SupportedInputs: []string{"html", "url"},
        OutputFormats:   []string{"pdf"},
        MaxFileSizeMB:   50,
        SupportsJS:      true,
        SupportsCSSPaged: false,
        QualityScore:    0.95,
        ConcurrencyMax:  4,
    },
    "weasyprint": {
        Name:            "weasyprint",
        SupportedInputs: []string{"html", "url"},
        OutputFormats:   []string{"pdf"},
        MaxFileSizeMB:   25,
        SupportsJS:      false,
        SupportsCSSPaged: true,
        QualityScore:    0.90,
        ConcurrencyMax:  8,
    },
    "pagedjs": {
        Name:            "pagedjs",
        SupportedInputs: []string{"html"},
        OutputFormats:   []string{"pdf"},
        MaxFileSizeMB:   30,
        SupportsJS:      true,
        SupportsCSSPaged: true,
        QualityScore:    0.92,
        ConcurrencyMax:  4,
    },
    "libreoffice": {
        Name:            "libreoffice",
        SupportedInputs: []string{"docx", "xlsx", "pptx", "odt", "rtf"},
        OutputFormats:   []string{"pdf"},
        MaxFileSizeMB:   100,
        SupportsJS:      false,
        SupportsCSSPaged: false,
        QualityScore:    0.85,
        ConcurrencyMax:  2,
    },
}
```

### 4.2 Engine Selection Algorithm

```go
// internal/engine-manager/router.go

func (em *EngineManager) SelectEngine(req *ConversionRequest) (string, error) {
    // Step 1: Honor explicit engine preference if healthy
    if req.Engine != "" && req.Engine != "auto" {
        cap, ok := EngineMatrix[req.Engine]
        if !ok {
            return "", fmt.Errorf("unknown engine: %s", req.Engine)
        }
        if !cap.Healthy {
            return "", fmt.Errorf("requested engine %s is unhealthy", req.Engine)
        }
        if !em.supportsInput(cap, req.InputFormat) {
            return "", fmt.Errorf("engine %s does not support %s input", req.Engine, req.InputFormat)
        }
        return req.Engine, nil
    }

    // Step 2: Filter candidates by capability
    var candidates []string
    for name, cap := range EngineMatrix {
        if !cap.Healthy {
            continue
        }
        if !em.supportsInput(cap, req.InputFormat) {
            continue
        }
        if req.FileSizeMB > float64(cap.MaxFileSizeMB) {
            continue
        }
        candidates = append(candidates, name)
    }

    if len(candidates) == 0 {
        return "", fmt.Errorf("no healthy engine available for %s", req.InputFormat)
    }

    // Step 3: Score candidates
    // score = (qualityWeight * qualityScore) + (latencyWeight * (1 - normalizedLatency))
    //       + (queueDepthWeight * (1 - normalizedQueueDepth))
    bestEngine := ""
    bestScore := -1.0

    for _, name := range candidates {
        cap := EngineMatrix[name]
        queueDepth := em.getQueueDepth(name)  // from RabbitMQ management API
        normalizedDepth := math.Min(float64(queueDepth)/1000.0, 1.0)
        normalizedLatency := math.Min(float64(cap.AvgLatencyMs)/30000.0, 1.0)

        score := 0.5*cap.QualityScore +
            0.3*(1.0-normalizedLatency) +
            0.2*(1.0-normalizedDepth)

        // Boost for JS requirement
        if req.RequiresJS && cap.SupportsJS {
            score += 0.15
        }

        // Boost for CSS Paged Media
        if req.UsesCSSPaged && cap.SupportsCSSPaged {
            score += 0.10
        }

        if score > bestScore {
            bestScore = score
            bestEngine = name
        }
    }

    em.logger.Info("engine selected",
        zap.String("engine", bestEngine),
        zap.Float64("score", bestScore),
        zap.String("input_format", req.InputFormat),
    )

    return bestEngine, nil
}
```

### 4.3 Engine Health Monitoring Loop

```go
// Every 30 seconds, probe each engine and update capability matrix
func (em *EngineManager) healthCheckLoop(ctx context.Context) {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            for name := range EngineMatrix {
                go em.probeEngine(ctx, name)
            }
        }
    }
}

func (em *EngineManager) probeEngine(ctx context.Context, name string) {
    start := time.Now()
    // Send a minimal HTML→PDF probe job directly (bypassing queue)
    probeCtx, cancel := context.WithTimeout(ctx, 15*time.Second)
    defer cancel()
    
    _, err := em.engineClients[name].ConvertProbe(probeCtx)
    latency := time.Since(start).Milliseconds()

    cap := EngineMatrix[name]
    cap.Healthy = err == nil
    cap.AvgLatencyMs = (cap.AvgLatencyMs*9 + latency) / 10  // EWMA
    EngineMatrix[name] = cap

    if err != nil {
        em.circuitBreaker[name].RecordFailure()
        em.logger.Warn("engine health check failed", zap.String("engine", name), zap.Error(err))
    } else {
        em.circuitBreaker[name].RecordSuccess()
    }
}
```

---

## 5. Engine Worker Implementations (Weeks 12–14)

### 5.1 Chromium Worker Dockerfile

```dockerfile
# engines/chromium/Dockerfile
FROM node:20-slim

RUN apt-get update && apt-get install -y \
    chromium \
    fonts-liberation \
    fonts-noto-cjk \
    --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile --production
COPY src/ ./src/

# Run as non-root
RUN groupadd -r docforge && useradd -r -g docforge -G audio,video docforge \
    && mkdir -p /home/docforge/Downloads /app \
    && chown -R docforge:docforge /home/docforge /app

USER docforge
EXPOSE 8080

CMD ["node", "src/server.js"]
```

```javascript
// engines/chromium/src/converter.js
const puppeteer = require('puppeteer-core');

async function convert(sourceHTML, options = {}) {
    const browser = await puppeteer.launch({
        executablePath: '/usr/bin/chromium',
        args: [
            '--no-sandbox',          // gVisor provides isolation
            '--disable-setuid-sandbox',
            '--disable-dev-shm-usage',
            '--disable-gpu',
            '--run-all-compositor-stages-before-draw',
            '--disable-extensions',
            '--font-render-hinting=medium',
        ],
        timeout: 30000,
    });

    const page = await browser.newPage();
    await page.setContent(sourceHTML, { waitUntil: 'networkidle0', timeout: 60000 });

    const pdf = await page.pdf({
        format: options.pageSize || 'A4',
        margin: options.margin || { top: '20mm', bottom: '20mm', left: '15mm', right: '15mm' },
        printBackground: options.printBackground !== false,
        displayHeaderFooter: !!options.headerTemplate,
        headerTemplate: options.headerTemplate || '',
        footerTemplate: options.footerTemplate || '',
    });

    await browser.close();
    return pdf;
}

module.exports = { convert };
```

### 5.2 WeasyPrint Worker Dockerfile

```dockerfile
# engines/weasyprint/Dockerfile
FROM python:3.12-slim

RUN apt-get update && apt-get install -y \
    libpango-1.0-0 \
    libpangoft2-1.0-0 \
    libffi-dev \
    shared-mime-info \
    fonts-liberation \
    fonts-noto \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ ./src/

RUN useradd -m -u 1001 docforge
USER docforge

EXPOSE 8080
CMD ["python", "-m", "uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

```python
# engines/weasyprint/src/main.py
from fastapi import FastAPI, HTTPException
from weasyprint import HTML, CSS
import tempfile, os

app = FastAPI()

@app.post("/convert")
async def convert(request: ConvertRequest):
    try:
        with tempfile.NamedTemporaryFile(suffix='.pdf', delete=False) as tmp:
            output_path = tmp.name

        html = HTML(string=request.html_content, base_url=request.base_url)
        stylesheets = [CSS(string=s) for s in (request.stylesheets or [])]

        html.write_pdf(
            output_path,
            stylesheets=stylesheets,
            presentational_hints=True,
            optimize_images=True,
        )

        with open(output_path, 'rb') as f:
            content = f.read()

        os.unlink(output_path)
        return {"pdf_bytes": content.hex(), "pages": count_pages(content)}

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### 5.3 LibreOffice Worker Dockerfile

```dockerfile
# engines/libreoffice/Dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    libreoffice \
    libreoffice-writer \
    libreoffice-calc \
    libreoffice-impress \
    fonts-liberation \
    fonts-noto \
    python3 python3-pip \
    && rm -rf /var/lib/apt/lists/*

# Disable hardware acceleration
RUN mkdir -p /etc/libreoffice && echo \
    'HWAcceleration=0' >> /etc/libreoffice/registrymodifications.xcu

WORKDIR /app
COPY src/ ./src/
RUN pip3 install fastapi uvicorn python-multipart

RUN useradd -m -u 1001 docforge
USER docforge

EXPOSE 8080
CMD ["python3", "-m", "uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

```python
# engines/libreoffice/src/converter.py
import subprocess, tempfile, os, shutil

def convert_to_pdf(input_path: str) -> str:
    out_dir = tempfile.mkdtemp()
    try:
        result = subprocess.run(
            [
                'soffice',
                '--headless',
                '--invisible',
                '--nodefault',
                '--nofirststartwizard',
                '--norestore',
                '--convert-to', 'pdf',
                '--outdir', out_dir,
                input_path,
            ],
            capture_output=True,
            timeout=120,
            check=True,
        )
        # LibreOffice outputs to outdir/inputname.pdf
        base = os.path.splitext(os.path.basename(input_path))[0]
        output_path = os.path.join(out_dir, f"{base}.pdf")
        if not os.path.exists(output_path):
            raise RuntimeError(f"Output not found. stderr: {result.stderr.decode()}")
        return output_path
    except subprocess.TimeoutExpired:
        raise RuntimeError("LibreOffice conversion timed out after 120s")
```

---

## 6. gVisor Sandboxing Configuration (Week 13)

### 6.1 gVisor Runtime Class

```yaml
# k8s/runtime/gvisor-runtimeclass.yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

```toml
# /etc/containerd/config.toml (node-level, applied via DaemonSet)
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"

[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc.options]
  TypeUrl = "io.containerd.runsc.v1.options"
  # Platform: systrap is preferred over ptrace for performance
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc.options.config]
    platform = "systrap"
    file_access = "exclusive"
    overlay = true
    network = "sandbox"
```

```yaml
# Apply gVisor to all engine worker pods
# k8s/workers/worker-chromium-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker-chromium
  namespace: docforge-workers
spec:
  replicas: 3
  selector:
    matchLabels:
      app: worker-chromium
  template:
    metadata:
      labels:
        app: worker-chromium
    spec:
      runtimeClassName: gvisor  # gVisor sandbox
      serviceAccountName: worker-chromium-sa
      containers:
        - name: worker
          image: docforge/worker-chromium:1.0.0
          resources:
            requests:
              cpu: "1"
              memory: 1Gi
            limits:
              cpu: "2"
              memory: 2Gi
          env:
            - name: RABBITMQ_URL
              valueFrom:
                secretKeyRef:
                  name: rabbitmq-creds
                  key: url
            - name: QUEUE_NAME
              value: conversion.chromium
            - name: WORKER_PREFETCH
              value: "1"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 30
          securityContext:
            runAsNonRoot: true
            runAsUser: 1001
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
```

---

## 7. Webhook Service with HMAC Signing & Retry (Week 14)

### 7.1 Webhook Delivery with Exponential Backoff

```go
// internal/webhook/delivery.go
package webhook

import (
    "bytes"
    "context"
    "crypto/hmac"
    "crypto/sha256"
    "encoding/hex"
    "fmt"
    "net/http"
    "time"
)

type DeliveryAttempt struct {
    AttemptNumber int
    Delay         time.Duration
    StatusCode    int
    Error         error
    Timestamp     time.Time
}

var retryDelays = []time.Duration{
    1 * time.Second,
    2 * time.Second,
    4 * time.Second,
    8 * time.Second,
    16 * time.Second,
}

func (ws *WebhookService) DeliverWithRetry(ctx context.Context, endpoint *WebhookEndpoint, payload []byte) error {
    signature := ws.sign(payload, endpoint.Secret)

    for attempt, delay := range retryDelays {
        attempt++ // 1-indexed for logging

        reqCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
        req, _ := http.NewRequestWithContext(reqCtx, "POST", endpoint.URL, bytes.NewReader(payload))
        req.Header.Set("Content-Type", "application/json")
        req.Header.Set("X-DocForge-Signature", "sha256="+signature)
        req.Header.Set("X-DocForge-Event", "conversion.completed")
        req.Header.Set("X-DocForge-Delivery", endpoint.DeliveryID)
        req.Header.Set("User-Agent", "DocForge-Webhooks/1.0")

        resp, err := ws.httpClient.Do(req)
        cancel()

        attempt_record := DeliveryAttempt{
            AttemptNumber: attempt,
            Delay:         delay,
            Timestamp:     time.Now(),
        }

        if err == nil && resp.StatusCode >= 200 && resp.StatusCode < 300 {
            resp.Body.Close()
            attempt_record.StatusCode = resp.StatusCode
            _ = ws.db.RecordDeliveryAttempt(ctx, endpoint.DeliveryID, attempt_record)
            return nil
        }

        if err != nil {
            attempt_record.Error = err
        } else {
            attempt_record.StatusCode = resp.StatusCode
            resp.Body.Close()
        }

        _ = ws.db.RecordDeliveryAttempt(ctx, endpoint.DeliveryID, attempt_record)
        ws.logger.Warn("webhook delivery failed",
            zap.String("url", endpoint.URL),
            zap.Int("attempt", attempt),
            zap.Duration("next_retry", delay),
        )

        // Exponential backoff with jitter before next attempt
        jitter := time.Duration(rand.Int63n(int64(delay / 4)))
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-time.After(delay + jitter):
        }
    }

    _ = ws.db.MarkDeliveryFailed(ctx, endpoint.DeliveryID, "max retries exhausted")
    return fmt.Errorf("webhook delivery failed after %d attempts", len(retryDelays))
}

func (ws *WebhookService) sign(payload []byte, secret string) string {
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(payload)
    return hex.EncodeToString(mac.Sum(nil))
}
```

### 7.2 Webhook Payload Schema

```json
{
  "event": "conversion.completed",
  "api_version": "2024-01",
  "delivery_id": "del_01HXYZ123",
  "created_at": "2024-01-15T10:30:00Z",
  "data": {
    "job_id": "job_01HXYZ456",
    "status": "completed",
    "engine": "chromium",
    "input_format": "html",
    "output_format": "pdf",
    "output_url": "https://api.docforge.io/v1/conversions/job_01HXYZ456/download",
    "metrics": {
      "pages": 12,
      "file_size_bytes": 245760,
      "conversion_ms": 1850
    }
  }
}
```

---

## 8. Dead Letter Queue Handling (Week 15)

### 8.1 DLQ Consumer & Analysis

```go
// internal/dlq/processor.go

func (dp *DLQProcessor) ProcessDeadLetter(ctx context.Context, d amqp.Delivery) {
    var job ConversionJob
    _ = json.Unmarshal(d.Body, &job)

    // Extract RabbitMQ death metadata
    death, _ := d.Headers["x-death"].([]interface{})
    var originalQueue string
    var deathCount int64
    if len(death) > 0 {
        deathTable := death[0].(amqp.Table)
        originalQueue, _ = deathTable["queue"].(string)
        deathCount, _ = deathTable["count"].(int64)
    }

    // Persist to dead_letter_jobs table for analysis
    _ = dp.db.InsertDeadLetterJob(ctx, DeadLetterRecord{
        JobID:         job.JobID,
        OriginalQueue: originalQueue,
        DeathCount:    int(deathCount),
        Body:          d.Body,
        Headers:       d.Headers,
        DeadAt:        time.Now(),
    })

    // Classify failure type
    failure := dp.classifyFailure(job, d.Headers)
    
    switch failure {
    case FailureTransient:
        // Engine was temporarily down — safe to retry manually later
        dp.metrics.IncrCounter("dlq.transient", map[string]string{"engine": job.Engine})
    case FailurePoisonMessage:
        // Job data is corrupt — alert engineering
        dp.alerting.Fire(Alert{Severity: "warning", Message: fmt.Sprintf("Poison message detected: %s", job.JobID)})
    case FailureTimeout:
        dp.metrics.IncrCounter("dlq.timeout", map[string]string{"engine": job.Engine})
    }

    // Always ack DLQ messages after processing
    _ = d.Ack(false)
}

// Manual retry endpoint: POST /internal/dlq/{job_id}/retry
func (dp *DLQProcessor) ManualRetry(ctx context.Context, jobID string) error {
    record, err := dp.db.GetDeadLetterJob(ctx, jobID)
    if err != nil {
        return err
    }

    // Reset retry count and republish to original queue
    var job ConversionJob
    _ = json.Unmarshal(record.Body, &job)
    job.RetryCount = 0

    body, _ := json.Marshal(job)
    return dp.channel.PublishWithContext(ctx, "conversion.direct", job.Engine, false, false,
        amqp.Publishing{
            ContentType:  "application/json",
            Body:         body,
            DeliveryMode: amqp.Persistent,
        },
    )
}
```

### 8.2 DLQ SQL Schema

```sql
CREATE TABLE dead_letter_jobs (
    id              BIGSERIAL PRIMARY KEY,
    job_id          VARCHAR(26) NOT NULL,
    original_queue  VARCHAR(64) NOT NULL,
    death_count     INTEGER NOT NULL DEFAULT 0,
    body            JSONB NOT NULL,
    headers         JSONB,
    failure_type    VARCHAR(32),  -- transient | poison | timeout | unknown
    dead_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    reviewed        BOOLEAN DEFAULT FALSE,
    retried_at      TIMESTAMPTZ,
    notes           TEXT
);

CREATE INDEX idx_dlj_job_id ON dead_letter_jobs(job_id);
CREATE INDEX idx_dlj_dead_at ON dead_letter_jobs(dead_at DESC);
CREATE INDEX idx_dlj_failure_type ON dead_letter_jobs(failure_type);
```

---

## 9. Async API Design (Week 14)

### 9.1 POST /v1/conversions — Async Response

```go
// internal/api/conversions.go

func (h *Handler) CreateConversion(c *gin.Context) {
    var req ConversionRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }

    // Validate and enrich
    account := c.MustGet("account").(*Account)
    if err := h.validator.Validate(req, account); err != nil {
        c.JSON(422, gin.H{"error": err.Error()})
        return
    }

    // Engine selection
    engine, err := h.engineManager.SelectEngine(&req)
    if err != nil {
        c.JSON(503, gin.H{"error": "no engine available", "detail": err.Error()})
        return
    }

    // Create job record
    jobID := ulid.Make().String()
    job := &ConversionJob{
        JobID:      jobID,
        AccountID:  account.ID,
        Engine:     engine,
        Status:     "queued",
        CreatedAt:  time.Now(),
        Options:    req.Options,
    }

    // Persist before enqueue — "write ahead" pattern
    if err := h.db.CreateJob(c.Request.Context(), job); err != nil {
        c.JSON(500, gin.H{"error": "failed to create job"})
        return
    }

    // Enqueue to RabbitMQ
    body, _ := json.Marshal(job)
    priority := 0
    if account.Tier == "enterprise" {
        priority = 10
    } else if account.Tier == "business" {
        priority = 5
    }

    err = h.mq.PublishWithContext(c.Request.Context(),
        "conversion.direct", engine, false, false,
        amqp.Publishing{
            ContentType:     "application/json",
            DeliveryMode:    amqp.Persistent,
            Priority:        uint8(priority),
            Body:            body,
            MessageId:       jobID,
            Timestamp:       time.Now(),
            Headers:         amqp.Table{"account_tier": account.Tier},
        },
    )
    if err != nil {
        // Compensate — mark job as failed
        _ = h.db.UpdateJobStatus(c.Request.Context(), jobID, "failed", "queue unavailable")
        c.JSON(503, gin.H{"error": "queue unavailable — try again"})
        return
    }

    // Return 202 immediately — target <50ms
    c.JSON(202, gin.H{
        "job_id":     jobID,
        "status":     "queued",
        "engine":     engine,
        "poll_url":   fmt.Sprintf("/v1/conversions/%s", jobID),
        "created_at": job.CreatedAt,
    })
}
```

### 9.2 Batch Conversion API Design

```json
// POST /v1/conversions/batch
{
  "jobs": [
    {"source_url": "https://example.com/doc1.html", "engine": "auto"},
    {"source_url": "https://example.com/report.docx", "engine": "libreoffice"},
    {"source_url": "https://example.com/invoice.html", "engine": "weasyprint",
     "options": {"page_size": "A4"}}
  ],
  "webhook_url": "https://yourapp.com/webhooks/docforge",
  "batch_webhook": true
}

// Response: 202
{
  "batch_id": "bat_01HXYZ789",
  "jobs": [
    {"job_id": "job_01HXYZ001", "status": "queued", "engine": "chromium"},
    {"job_id": "job_01HXYZ002", "status": "queued", "engine": "libreoffice"},
    {"job_id": "job_01HXYZ003", "status": "queued", "engine": "weasyprint"}
  ],
  "poll_url": "/v1/conversions/batch/bat_01HXYZ789"
}
```

---

## 10. Engine Quality Scoring System (Week 16)

### 10.1 Quality Metrics Collection

```go
// internal/quality/scorer.go

type QualityMetrics struct {
    JobID          string
    Engine         string
    PageCount      int
    FileSizeBytes  int64
    RenderTimeMs   int64
    HasTextLayer   bool   // PDF text selectable?
    FontEmbedded   bool
    ImagesRendered int
    ErrorsFound    []string
    Score          float64
}

func (qs *QualityScorer) Score(pdfPath string, job *ConversionJob) QualityMetrics {
    m := QualityMetrics{JobID: job.JobID, Engine: job.Engine}

    // Use pdfinfo (poppler) to extract metadata
    out, _ := exec.Command("pdfinfo", pdfPath).Output()
    m.PageCount = parsePDFInfoPages(out)

    stat, _ := os.Stat(pdfPath)
    m.FileSizeBytes = stat.Size()

    // Use pdftotext to verify text layer
    textOut, _ := exec.Command("pdftotext", pdfPath, "-").Output()
    m.HasTextLayer = len(strings.TrimSpace(string(textOut))) > 0

    // Scoring rubric:
    // +0.3 has text layer (accessibility)
    // +0.2 file size reasonable (< 5MB for typical docs)
    // +0.2 page count > 0
    // +0.3 no render errors
    score := 0.0
    if m.HasTextLayer     { score += 0.30 }
    if m.FileSizeBytes < 5*1024*1024 { score += 0.20 }
    if m.PageCount > 0    { score += 0.20 }
    if len(m.ErrorsFound) == 0 { score += 0.30 }
    m.Score = score

    // Feed back into engine capability matrix (EWMA)
    em := EngineMatrix[job.Engine]
    em.QualityScore = em.QualityScore*0.95 + score*0.05
    EngineMatrix[job.Engine] = em

    return m
}
```

---

## 11. Full System Architecture (Stage 2)

```
┌───────────────────────────────────────────────────────────────────────────┐
│                        PUBLIC ZONE                                        │
│  [Client Apps]  ──►  [Kong API Gateway]  ──►  [API Service]              │
└───────────────────────────────────────────┬───────────────────────────────┘
                                            │ POST /v1/conversions
                                            ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                        DMZ / SERVICE MESH                                 │
│                                                                           │
│  [Auth Service] ◄──────────────────────── [API Service]                  │
│  [Engine Manager] ◄────────────────────── [Orchestrator]                 │
│       │                                         │                         │
│  engine selection                          job create                     │
│       │                                         │                         │
│       └──────────────────────────────────►  [RabbitMQ Cluster]           │
│                                           [3-node quorum]                 │
│                                                │                          │
│              ┌─────────────────────────────────┼──────────────────────┐  │
│              ▼         ▼          ▼             ▼          ▼           │  │
│         [Chromium] [WeasyPrint] [PagedJS] [LibreOffice] [wkhtmltopdf] │  │
│          Workers    Workers     Workers    Workers       Workers       │  │
│              │         │          │             │          │           │  │
│              └────────────────────┴─────────────┘──────────┘          │  │
│                                        │                               │  │
│                                   [S3 Storage]                        │  │
│                                        │                               │  │
│                                   [Webhook Svc] ──► [Customer Endpoint]│  │
│                                                                        │  │
└───────────────────────────────────────────────────────────────────────┘  │
                                                                            │
┌───────────────────────────────────────────────────────────────────────────┤
│                        PRIVATE ZONE                                       │
│  [PostgreSQL + PgBouncer]  [Redis Cluster]  [DLQ Processor]              │
│  [Prometheus + Grafana]    [ELK Stack]       [Engine Manager]            │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Team Responsibilities, Milestones & Quality Gates

### Week-by-Week Execution Plan

| Week | Owner | Deliverable | Quality Gate |
|------|-------|-------------|---------------|
| **11** | Platform Eng | RabbitMQ 3-node cluster deployed, definitions.json loaded, all queues verified | `rabbitmqctl list_queues` shows all 8 queues in `running` state; quorum confirmed |
| **11** | Backend Eng | PostgreSQL `dead_letter_jobs` table; `conversion_jobs.worker_id` column; claim query | Migration passes, claim query returns 0 rows on race, atomicity confirmed with pgbench |
| **12** | Backend Eng | Engine Manager service: capability matrix, health check loop, routing algorithm | Engine selection returns correct engine for each test case in routing unit test suite (>50 cases) |
| **12** | Platform Eng | gVisor RuntimeClass deployed on all worker nodes; engine pods running with `runsc` | `kubectl get pods -o wide` shows `runtime=runsc`; `dmesg` shows gVisor kernel |
| **12** | Engine Team | Chromium worker: Dockerfile + converter.js + Go consumer wired to RabbitMQ | End-to-end test: submit HTML → receive PDF in S3 |
| **13** | Engine Team | WeasyPrint worker complete and deployed | CSS Paged Media test doc renders correctly (visual QA) |
| **13** | Engine Team | Paged.js worker complete | Book-format test renders with correct page numbers and running headers |
| **13** | Engine Team | LibreOffice worker complete | DOCX with table + image → PDF; PPTX → PDF both pass visual QA |
| **14** | Backend Eng | Async API: 202 response <50ms p99; poll endpoint; status propagation | Load test: 500 concurrent submissions, all return 202 in <100ms p99 |
| **14** | Backend Eng | Webhook Service: delivery + HMAC signing + retry logic | Webhook test harness: 5 consecutive 503 responses → 5 retries with correct delays; HMAC verified |
| **15** | Backend Eng | DLQ Processor: consume DLQ, persist to DB, classify, alert | Inject 3 poison messages → confirm DLQ receipt, classification, alert fires |
| **15** | Platform Eng | HPA policies: all worker deployments scale on RabbitMQ queue depth via KEDA | Scale test: inject 1000 messages → observe Chromium workers scale from 3→10 in <3 min |
| **16** | QA / Backend | Quality scorer: pdfinfo + pdftotext integration, EWMA feedback to Engine Manager | 50-job quality scoring run; verify EWMA updates capability matrix correctly |
| **16** | Backend Eng | Batch conversion API: POST /v1/conversions/batch, batch status poll | Batch of 10 jobs completes; `batch_webhook: true` fires single summary webhook |
| **17** | All teams | Performance testing, chaos testing, documentation | **Stage 2 Quality Gate (see below)** |

### Stage 2 Final Quality Gates

**Performance:**
- `POST /v1/conversions` p99 latency < 50ms under 1,000 RPS sustained
- Simple HTML→PDF (Chromium) < 3s p95, < 10s p99
- DOCX→PDF (LibreOffice) < 30s p95
- Queue throughput: ≥ 500 jobs/minute aggregate across all engines

**Reliability:**
- Zero job loss: Kill a RabbitMQ node mid-test → all queued jobs complete after recovery
- Kill a worker pod mid-conversion → job nacked, requeued, completed by another worker
- DLQ capture rate: 100% of 3x-failed jobs appear in `dead_letter_jobs` table

**Security:**
- All engine pods run under `gVisor` (`runsc`) — verified via `kubectl describe pod`
- HMAC signature on all webhook deliveries — verified by test receiver
- Engine workers have no direct database access — verified by network policy test

**Observability:**
- Grafana dashboard: queue depth per engine, worker state distribution, DLQ rate, job duration p50/p95/p99
- Alerts: queue depth > 500, DLQ rate > 10/min, engine health check failing > 2 consecutive

### Team Structure for Stage 2

```
Platform Engineering (2 engineers)
├── Week 11: RabbitMQ cluster, definitions.json, gVisor node config
├── Week 12-13: Worker K8s deployments, KEDA autoscaling config
└── Week 15-17: Chaos testing, network policies, performance tuning

Backend Engineering (3 engineers)
├── Engineer A: Engine Manager, routing algorithm, health loop
├── Engineer B: Worker consumer framework (Go amqp091), state machine, DLQ processor
└── Engineer C: Async API, webhook service, batch conversion API

Engine Integration Team (2 engineers)
├── Engineer A: Chromium worker, Paged.js worker
└── Engineer B: WeasyPrint worker, LibreOffice worker

QA Engineering (1 engineer)
├── Quality scoring harness
├── Visual QA framework (pixel-diff comparisons per engine)
└── Load testing scripts (k6), chaos injection (chaos-mesh)
```

### KEDA Autoscaling Configuration

```yaml
# k8s/scaling/keda-chromium.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-chromium-scaler
  namespace: docforge-workers
spec:
  scaleTargetRef:
    name: worker-chromium
  minReplicaCount: 2
  maxReplicaCount: 20
  cooldownPeriod: 60
  triggers:
    - type: rabbitmq
      metadata:
        host: amqp://docforge-rabbitmq.docforge-data.svc:5672
        vhostName: /docforge
        queueName: conversion.chromium
        mode: QueueLength
        value: "5"  # 1 worker per 5 queued messages
        activationValue: "1"
```

### Circuit Breaker Configuration

```go
// internal/engine-manager/circuit_breaker.go
// Using sony/gobreaker
breaker := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "engine-" + engineName,
    MaxRequests: 3,
    Interval:    60 * time.Second,
    Timeout:     30 * time.Second,
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
        return counts.Requests >= 10 && failureRatio >= 0.6
    },
    OnStateChange: func(name string, from, to gobreaker.State) {
        logger.Warn("circuit breaker state change",
            zap.String("engine", name),
            zap.String("from", from.String()),
            zap.String("to", to.String()),
        )
        if to == gobreaker.StateOpen {
            // Mark engine unhealthy in capability matrix immediately
            cap := EngineMatrix[name]
            cap.Healthy = false
            EngineMatrix[name] = cap
        }
    },
})
```

---

## 13. Observability Additions for Stage 2

### Prometheus Metrics to Instrument

```
docforge_queue_depth{engine="chromium"} — gauge, from RabbitMQ exporter
docforge_worker_state{worker_id, state} — gauge per worker
docforge_job_duration_seconds{engine, status} — histogram, buckets: .5,1,2,5,10,30,60
docforge_job_total{engine, status} — counter (completed|failed|dlq)
docforge_webhook_delivery_total{status} — counter (success|failed)
docforge_webhook_retry_count — histogram
docforge_engine_quality_score{engine} — gauge (EWMA)
docforge_dlq_depth{engine} — gauge
docforge_circuit_breaker_state{engine} — gauge (0=closed, 1=half-open, 2=open)
```

### Grafana Dashboard JSON (Key Panels)

Import panels covering:
1. **Queue depth over time** — per engine, with scaling event annotations
2. **Job throughput** — jobs/min aggregate and per engine
3. **Engine latency heatmap** — p50/p95/p99 per engine
4. **DLQ rate** — messages/min arriving in dead letter queues
5. **Worker state distribution** — stacked bar showing IDLE/CONVERTING/FAILED counts
6. **Circuit breaker status** — per engine, state timeline
7. **Webhook delivery success rate** — 95%+ SLA indicator

---

By the end of Week 17, DocForge will be a fully asynchronous, multi-engine conversion platform capable of processing thousands of concurrent jobs with engine-level isolation, durable queueing, and production-grade webhook delivery. The foundation is explicitly designed to support Stage 3's billing integration, advanced routing, and SLA tiers without architectural changes — every job carries account tier metadata, every engine emits quality metrics, and the DLQ system provides the operational visibility required for enterprise support contracts.

---

# Stage 3 — API Gateway, Auth & Billing (Weeks 18–24)

## 1. Purpose & Goals

Stage 3 transforms DocForge from a functional conversion platform into a production-grade, monetizable SaaS product. The core mandate is threefold: expose the conversion engine behind a hardened, observable API layer; implement airtight authentication and authorization with multi-tenancy isolation; and wire in a billing system that accurately tracks, meters, and charges for consumption.

By end of Week 24, every API call must be authenticated, rate-limited by tier, attributed to a specific tenant, billed accurately to the penny, and auditable via immutable logs. This stage is the commercial foundation — without it, the platform cannot go to market.

**Strategic Goals:**
- **Zero unauthorized access**: Every request validated within <2ms at gateway layer before touching internal services
- **Billing accuracy**: <0.1% discrepancy between tracked conversions and Stripe usage records
- **Tenant isolation**: No cross-tenant data bleed at DB, storage, or queue layer
- **Rate limiting**: Token bucket enforcement with <5ms overhead, backed by atomic Redis operations
- **Developer experience**: API key in hand within 60 seconds of signup; first conversion callable in <5 minutes

---

## 2. Key Deliverables

### 2.1 API Gateway — Kong Declarative Configuration

We deploy Kong in DB-less mode using declarative configuration (deck sync) to treat gateway config as code, enabling GitOps workflows and eliminating config drift.

```yaml
# kong/kong.yaml — declarative config, managed via deck
_format_version: "3.0"
_transform: true

services:
  - name: conversion-api
    url: http://orchestrator.docforge-system.svc.cluster.local:8080
    connect_timeout: 5000
    read_timeout: 120000
    write_timeout: 120000
    retries: 2
    routes:
      - name: conversions-v1
        paths:
          - /v1/conversions
        methods:
          - POST
          - GET
          - OPTIONS
        strip_path: false
        preserve_host: false
        plugins:
          - name: cors
            config:
              origins:
                - "https://app.docforge.io"
                - "https://dashboard.docforge.io"
              methods:
                - GET
                - POST
                - OPTIONS
              headers:
                - Authorization
                - Content-Type
                - X-API-Key
                - X-Idempotency-Key
              exposed_headers:
                - X-RateLimit-Limit
                - X-RateLimit-Remaining
                - X-RateLimit-Reset
                - Retry-After
              max_age: 3600
              credentials: true

  - name: auth-api
    url: http://auth-service.docforge-system.svc.cluster.local:8081
    routes:
      - name: auth-v1
        paths:
          - /v1/auth
          - /v1/oauth
        methods:
          - GET
          - POST
          - DELETE
        plugins:
          - name: rate-limiting
            config:
              minute: 20
              policy: redis
              redis_host: redis-master.docforge-data.svc.cluster.local
              redis_port: 6379
              redis_password: "${REDIS_PASSWORD}"
              fault_tolerant: true
              hide_client_headers: false

  - name: billing-api
    url: http://billing-service.docforge-system.svc.cluster.local:8082
    routes:
      - name: billing-v1
        paths:
          - /v1/billing
          - /v1/usage
          - /v1/invoices

plugins:
  # Global key-auth — applied to all routes except /v1/auth and /v1/oauth
  - name: key-auth
    config:
      key_names:
        - X-API-Key
        - apikey
      key_in_header: true
      key_in_query: true
      key_in_body: false
      hide_credentials: true
      anonymous: null
    enabled: true

  # Global request transformer — inject tenant context
  - name: request-transformer
    config:
      add:
        headers:
          - "X-DocForge-Version:3.0"
          - "X-Request-ID:$(uuid)"
      remove:
        headers:
          - X-Real-IP

  # Global response transformer
  - name: response-transformer
    config:
      add:
        headers:
          - "X-Powered-By:DocForge"
          - "Strict-Transport-Security:max-age=31536000; includeSubDomains"
          - "X-Content-Type-Options:nosniff"
          - "X-Frame-Options:DENY"

  # Global Prometheus metrics
  - name: prometheus
    config:
      per_consumer: true
      status_code_metrics: true
      latency_metrics: true
      bandwidth_metrics: true
      upstream_health_metrics: true

  # Global request size limit
  - name: request-size-limiting
    config:
      allowed_payload_size: 50
      size_unit: megabytes
      require_content_length: false

consumers:
  # Consumers are provisioned programmatically via auth-service
  # Template consumer for reference:
  - username: "tenant_template"
    custom_id: "tenant_template"
```

Deploy and sync:
```bash
# Install deck
brew install deck

# Validate config
deck validate --state kong/kong.yaml

# Diff against running instance
deck diff --state kong/kong.yaml --kong-addr http://kong-admin.docforge-system:8001

# Sync
deck sync --state kong/kong.yaml --kong-addr http://kong-admin.docforge-system:8001

# Pin in CI — fail if diff detected
deck diff --state kong/kong.yaml --non-zero-exit-code
```

### 2.2 Per-Tier Rate Limiting — Kong Plugin per Consumer Group

Because Kong's built-in rate-limiting plugin doesn't natively support tier-based limits, we layer it with our own Redis Lua script invoked via a custom Kong plugin (`docforge-rate-limiter`), while using Kong consumer groups as the tier mechanism:

```yaml
# Kong consumer group rate limits (Kong Enterprise) or custom plugin config
consumer_groups:
  - name: free-tier
    plugins:
      - name: rate-limiting-advanced
        config:
          limit: [100]
          window_size: [2592000]  # 30 days in seconds
          window_type: sliding
          retry_after_jitter_max: 0
          sync_rate: 10
  - name: starter-tier
    plugins:
      - name: rate-limiting-advanced
        config:
          limit: [5000, 200]
          window_size: [2592000, 86400]
          window_type: sliding
  - name: pro-tier
    plugins:
      - name: rate-limiting-advanced
        config:
          limit: [25000, 1000, 60]
          window_size: [2592000, 86400, 3600]
          window_type: sliding
  - name: business-tier
    plugins:
      - name: rate-limiting-advanced
        config:
          limit: [100000, 5000, 300]
          window_size: [2592000, 86400, 3600]
          window_type: sliding
```

### 2.3 Redis Lua Rate-Limiting Script (Token Bucket)

For our custom middleware (used in auth-service and as fallback), we implement a sliding window token bucket atomically in Lua:

```lua
-- rate_limit.lua — loaded into Redis via SCRIPT LOAD
-- KEYS[1] = rate limit key (e.g., "ratelimit:tenant:abc123:minute")
-- KEYS[2] = rate limit metadata key
-- ARGV[1] = max tokens (limit)
-- ARGV[2] = refill rate (tokens per second)
-- ARGV[3] = current timestamp (unix milliseconds)
-- ARGV[4] = cost (tokens consumed by this request, default 1)
-- Returns: {allowed (0|1), remaining, reset_ms, retry_after_ms}

local key = KEYS[1]
local limit = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local cost = tonumber(ARGV[4]) or 1

local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(bucket[1])
local last_refill = tonumber(bucket[2])

if tokens == nil then
  tokens = limit
  last_refill = now
end

-- Refill tokens based on elapsed time
local elapsed_ms = now - last_refill
local elapsed_s = elapsed_ms / 1000.0
local new_tokens = math.min(limit, tokens + (elapsed_s * refill_rate))

local allowed = 0
local remaining = 0
local retry_after_ms = 0

if new_tokens >= cost then
  new_tokens = new_tokens - cost
  allowed = 1
  remaining = math.floor(new_tokens)
else
  remaining = 0
  -- Time until enough tokens are available
  local deficit = cost - new_tokens
  retry_after_ms = math.ceil((deficit / refill_rate) * 1000)
end

-- TTL = time to fully refill from 0
local ttl_s = math.ceil(limit / refill_rate) + 10

redis.call('HMSET', key, 'tokens', new_tokens, 'last_refill', now)
redis.call('EXPIRE', key, ttl_s)

local reset_ms = now + math.ceil((limit - new_tokens) / refill_rate * 1000)

return {allowed, remaining, reset_ms, retry_after_ms}
```

```typescript
// rate-limiter.service.ts
import { createClient } from 'redis';
import { readFileSync } from 'fs';

const TIERS: Record<string, { limit: number; refillRate: number }> = {
  free:     { limit: 100,    refillRate: 0.0039 },  // ~100/month
  starter:  { limit: 5000,   refillRate: 0.193  },  // ~5K/month
  pro:      { limit: 25000,  refillRate: 0.965  },  // ~25K/month
  business: { limit: 100000, refillRate: 3.858  },  // ~100K/month
};

export class RateLimiterService {
  private scriptSha: string;

  async loadScript(): Promise<void> {
    const script = readFileSync('./rate_limit.lua', 'utf8');
    this.scriptSha = await this.redis.scriptLoad(script);
  }

  async checkLimit(tenantId: string, tier: string, cost = 1): Promise<RateLimitResult> {
    const config = TIERS[tier] ?? TIERS['free'];
    const key = `ratelimit:${tenantId}:monthly`;
    const now = Date.now();

    const [allowed, remaining, resetMs, retryAfterMs] = await this.redis.evalSha(
      this.scriptSha,
      { keys: [key, `${key}:meta`], arguments: [
        config.limit.toString(),
        config.refillRate.toString(),
        now.toString(),
        cost.toString()
      ]}
    ) as [number, number, number, number];

    return {
      allowed: allowed === 1,
      remaining,
      resetAt: new Date(resetMs),
      retryAfter: retryAfterMs > 0 ? Math.ceil(retryAfterMs / 1000) : null,
      limit: config.limit,
    };
  }
}
```

---

## 3. Auth Service — Implementation

### 3.1 API Key Management

API keys are prefixed, base58-encoded, and stored as HMAC-SHA256 hashes. We never store plaintext keys.

```typescript
// api-key.service.ts
import { createHmac, randomBytes } from 'crypto';
import * as base58 from 'bs58';

const KEY_PREFIX = 'dfk_';
const KEY_SECRET = process.env.API_KEY_HMAC_SECRET!; // 32-byte secret, rotated annually

export interface ApiKey {
  keyId: string;          // dfk_<12-char-id>  — publicly visible
  keyHash: string;        // HMAC-SHA256 of full key — stored in DB
  tenantId: string;
  tier: string;
  scopes: string[];       // ['conversions:write', 'conversions:read', 'usage:read']
  lastUsedAt: Date | null;
  expiresAt: Date | null;
  revokedAt: Date | null;
  createdAt: Date;
}

export class ApiKeyService {
  generate(tenantId: string): { fullKey: string; keyId: string; keyHash: string } {
    // 32 bytes random = 256 bits entropy
    const rawBytes = randomBytes(32);
    const encoded = base58.encode(rawBytes);          // ~44 chars
    const keyId = `dfk_${base58.encode(randomBytes(9))}`; // 12-char suffix
    const fullKey = `${keyId}_${encoded}`;
    const keyHash = createHmac('sha256', KEY_SECRET)
      .update(fullKey)
      .digest('hex');
    return { fullKey, keyId, keyHash };
  }

  hash(fullKey: string): string {
    return createHmac('sha256', KEY_SECRET).update(fullKey).digest('hex');
  }

  async validate(fullKey: string): Promise<ApiKey | null> {
    const keyHash = this.hash(fullKey);
    // Single indexed lookup — O(1)
    const key = await this.db.apiKeys.findOne({
      where: { keyHash, revokedAt: null },
      select: ['keyId', 'tenantId', 'tier', 'scopes', 'expiresAt'],
    });
    if (!key) return null;
    if (key.expiresAt && key.expiresAt < new Date()) return null;
    // Async update — don't block request path
    setImmediate(() => this.db.apiKeys.update({ keyId: key.keyId }, { lastUsedAt: new Date() }));
    return key;
  }
}
```

### 3.2 PostgreSQL Schema — Auth & Tenancy

```sql
-- migrations/003_auth_tenancy.sql

CREATE SCHEMA IF NOT EXISTS auth;
CREATE SCHEMA IF NOT EXISTS billing;

-- Tenants table
CREATE TABLE auth.tenants (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug          TEXT UNIQUE NOT NULL,
  name          TEXT NOT NULL,
  email         TEXT UNIQUE NOT NULL,
  tier          TEXT NOT NULL DEFAULT 'free'
                  CHECK (tier IN ('free', 'starter', 'pro', 'business', 'enterprise')),
  status        TEXT NOT NULL DEFAULT 'active'
                  CHECK (status IN ('active', 'suspended', 'delinquent', 'cancelled')),
  stripe_customer_id     TEXT UNIQUE,
  stripe_subscription_id TEXT UNIQUE,
  quota_conversions      INTEGER NOT NULL DEFAULT 100,
  quota_storage_gb       NUMERIC(10,2) NOT NULL DEFAULT 1.0,
  metadata      JSONB NOT NULL DEFAULT '{}',
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_tenants_stripe_customer ON auth.tenants(stripe_customer_id);
CREATE INDEX idx_tenants_status ON auth.tenants(status) WHERE status != 'active';

-- API Keys
CREATE TABLE auth.api_keys (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key_id        TEXT UNIQUE NOT NULL,   -- dfk_xxxxx (public identifier)
  key_hash      TEXT UNIQUE NOT NULL,   -- HMAC-SHA256, indexed for O(1) lookup
  tenant_id     UUID NOT NULL REFERENCES auth.tenants(id) ON DELETE CASCADE,
  name          TEXT NOT NULL DEFAULT 'Default',
  scopes        TEXT[] NOT NULL DEFAULT ARRAY['conversions:write','conversions:read'],
  expires_at    TIMESTAMPTZ,
  last_used_at  TIMESTAMPTZ,
  revoked_at    TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_api_keys_hash ON auth.api_keys(key_hash) WHERE revoked_at IS NULL;
CREATE INDEX idx_api_keys_tenant ON auth.api_keys(tenant_id);

-- OAuth clients (for dashboard)
CREATE TABLE auth.oauth_clients (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id       TEXT UNIQUE NOT NULL,
  client_secret   TEXT NOT NULL,       -- hashed
  tenant_id       UUID REFERENCES auth.tenants(id),
  redirect_uris   TEXT[] NOT NULL,
  grant_types     TEXT[] NOT NULL DEFAULT ARRAY['authorization_code', 'refresh_token'],
  scopes          TEXT[] NOT NULL,
  is_public       BOOLEAN NOT NULL DEFAULT false,  -- PKCE clients
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- OAuth tokens
CREATE TABLE auth.oauth_tokens (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES auth.tenants(id) ON DELETE CASCADE,
  client_id       TEXT NOT NULL,
  access_token    TEXT UNIQUE NOT NULL,   -- hashed
  refresh_token   TEXT UNIQUE,            -- hashed
  scopes          TEXT[] NOT NULL,
  expires_at      TIMESTAMPTZ NOT NULL,
  refresh_expires_at TIMESTAMPTZ,
  revoked_at      TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_oauth_tokens_access ON auth.oauth_tokens(access_token) WHERE revoked_at IS NULL;
CREATE INDEX idx_oauth_tokens_tenant ON auth.oauth_tokens(tenant_id);
```

### 3.3 Row-Level Security — Jobs Table

```sql
-- migrations/004_rls_policies.sql

-- Enable RLS on jobs table
ALTER TABLE conversions.jobs ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversions.jobs FORCE ROW LEVEL SECURITY;

-- Add tenant_id column if not present
ALTER TABLE conversions.jobs 
  ADD COLUMN IF NOT EXISTS tenant_id UUID NOT NULL REFERENCES auth.tenants(id);

CREATE INDEX idx_jobs_tenant_id ON conversions.jobs(tenant_id);
CREATE INDEX idx_jobs_tenant_created ON conversions.jobs(tenant_id, created_at DESC);

-- Policy: tenants can only see their own jobs
CREATE POLICY tenant_isolation_jobs ON conversions.jobs
  USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Service role bypasses RLS (for internal orchestrator)
CREATE ROLE docforge_service NOLOGIN;
GRANT ALL ON conversions.jobs TO docforge_service;
ALTER ROLE docforge_service BYPASSRLS;

-- API role enforces RLS
CREATE ROLE docforge_api NOLOGIN;
GRANT SELECT, INSERT ON conversions.jobs TO docforge_api;
-- RLS applies to docforge_api role

-- Function to set tenant context (called at start of each request)
CREATE OR REPLACE FUNCTION auth.set_tenant_context(p_tenant_id UUID)
RETURNS VOID
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  PERFORM set_config('app.current_tenant_id', p_tenant_id::TEXT, true);
END;
$$;

-- Billing usage records — also RLS protected
ALTER TABLE billing.usage_records ENABLE ROW LEVEL SECURITY;
ALTER TABLE billing.usage_records FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_usage ON billing.usage_records
  USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Audit log — append-only, no RLS (admins only)
CREATE TABLE auth.audit_log (
  id          BIGSERIAL PRIMARY KEY,
  tenant_id   UUID,
  actor_id    UUID,
  actor_type  TEXT,  -- 'api_key' | 'oauth_token' | 'system'
  action      TEXT NOT NULL,
  resource    TEXT,
  resource_id TEXT,
  ip_address  INET,
  user_agent  TEXT,
  metadata    JSONB,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Monthly partitions
CREATE TABLE auth.audit_log_2025_01 PARTITION OF auth.audit_log
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
CREATE TABLE auth.audit_log_2025_02 PARTITION OF auth.audit_log
  FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
-- Continue for each month...
```

### 3.4 JWT Token Structure

```typescript
// JWT payload structure for internal service-to-service auth
interface DocForgeJWT {
  // Standard claims
  iss: 'https://auth.docforge.io';  // issuer
  sub: string;                       // tenant_id (UUID)
  aud: string[];                     // ['api.docforge.io', 'orchestrator.internal']
  exp: number;                       // 15 minutes for access tokens
  iat: number;
  jti: string;                       // UUID — for revocation checking

  // DocForge custom claims
  'dfg/tenant_id': string;
  'dfg/tier': 'free' | 'starter' | 'pro' | 'business' | 'enterprise';
  'dfg/scopes': string[];            // ['conversions:write', 'conversions:read']
  'dfg/key_id': string;              // dfk_xxx — which API key authenticated
  'dfg/quota': {
    conversions_remaining: number;
    storage_gb_remaining: number;
    rate_limit_tier: string;
  };
}

// Token lifecycle:
// API Key → (auth-service validates) → short-lived JWT (15min)
// JWT cached in Redis with TTL matching exp
// Internal services validate JWT signature with public key (RS256)
// No DB lookup on hot path — only signature + Redis blacklist check

// Key rotation: RS256 keypair rotated every 90 days
// JWKS endpoint: GET /v1/auth/.well-known/jwks.json
// Overlap period: old key valid for 15 min after rotation
```

---

## 4. Billing Service — Stripe Integration

### 4.1 Billing Data Model

```sql
-- migrations/005_billing.sql

CREATE SCHEMA IF NOT EXISTS billing;

CREATE TABLE billing.subscriptions (
  id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id             UUID UNIQUE NOT NULL REFERENCES auth.tenants(id),
  stripe_customer_id    TEXT NOT NULL,
  stripe_subscription_id TEXT UNIQUE NOT NULL,
  stripe_price_id       TEXT NOT NULL,
  plan_tier             TEXT NOT NULL,
  status                TEXT NOT NULL,  -- active, past_due, cancelled, trialing
  current_period_start  TIMESTAMPTZ NOT NULL,
  current_period_end    TIMESTAMPTZ NOT NULL,
  cancel_at             TIMESTAMPTZ,
  cancelled_at          TIMESTAMPTZ,
  trial_end             TIMESTAMPTZ,
  created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE billing.usage_records (
  id              BIGSERIAL PRIMARY KEY,
  tenant_id       UUID NOT NULL REFERENCES auth.tenants(id),
  job_id          UUID NOT NULL REFERENCES conversions.jobs(id),
  billing_period  DATE NOT NULL,  -- First day of billing month
  resource_type   TEXT NOT NULL CHECK (resource_type IN (
    'conversion', 'storage_gb_day', 'bandwidth_gb', 'conversion_minutes'
  )),
  quantity        NUMERIC(20, 6) NOT NULL,
  unit_price      NUMERIC(10, 6),  -- In USD cents
  billed_at       TIMESTAMPTZ,
  stripe_usage_record_id TEXT,
  metadata        JSONB NOT NULL DEFAULT '{}',
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_usage_tenant_period ON billing.usage_records(tenant_id, billing_period);
CREATE INDEX idx_usage_unbilled ON billing.usage_records(tenant_id) 
  WHERE billed_at IS NULL;
CREATE INDEX idx_usage_job ON billing.usage_records(job_id);

CREATE TABLE billing.invoices (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id           UUID NOT NULL REFERENCES auth.tenants(id),
  stripe_invoice_id   TEXT UNIQUE NOT NULL,
  amount_due          INTEGER NOT NULL,  -- cents
  amount_paid         INTEGER NOT NULL DEFAULT 0,
  currency            TEXT NOT NULL DEFAULT 'usd',
  status              TEXT NOT NULL,  -- draft, open, paid, void, uncollectible
  period_start        TIMESTAMPTZ NOT NULL,
  period_end          TIMESTAMPTZ NOT NULL,
  due_date            TIMESTAMPTZ,
  paid_at             TIMESTAMPTZ,
  invoice_url         TEXT,
  invoice_pdf_url     TEXT,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE billing.payment_methods (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id           UUID NOT NULL REFERENCES auth.tenants(id),
  stripe_pm_id        TEXT UNIQUE NOT NULL,
  type                TEXT NOT NULL,  -- card, bank_account
  is_default          BOOLEAN NOT NULL DEFAULT false,
  last_four           TEXT,
  expires_at          TEXT,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Materialized view for real-time usage dashboard
CREATE MATERIALIZED VIEW billing.tenant_usage_summary AS
SELECT 
  ur.tenant_id,
  ur.billing_period,
  COUNT(*) FILTER (WHERE resource_type = 'conversion') AS total_conversions,
  COALESCE(SUM(quantity) FILTER (WHERE resource_type = 'storage_gb_day'), 0) AS storage_gb_days,
  COALESCE(SUM(quantity) FILTER (WHERE resource_type = 'bandwidth_gb'), 0) AS bandwidth_gb,
  COALESCE(SUM(quantity) FILTER (WHERE resource_type = 'conversion_minutes'), 0) AS conversion_minutes,
  COUNT(*) FILTER (WHERE billed_at IS NULL) AS unbilled_count,
  MAX(created_at) AS last_activity_at
FROM billing.usage_records ur
GROUP BY ur.tenant_id, ur.billing_period;

CREATE UNIQUE INDEX ON billing.tenant_usage_summary(tenant_id, billing_period);
-- Refresh every 5 minutes via pg_cron
SELECT cron.schedule('refresh-usage-summary', '*/5 * * * *',
  'REFRESH MATERIALIZED VIEW CONCURRENTLY billing.tenant_usage_summary');
```

### 4.2 Stripe Integration — Webhook Handler

```typescript
// billing/stripe-webhook.handler.ts
import Stripe from 'stripe';
import { createHmac, timingSafeEqual } from 'crypto';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-04-10',
  typescript: true,
});

export class StripeWebhookHandler {
  private readonly webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

  // HMAC signature verification — timing-safe comparison
  verifySignature(payload: Buffer, sigHeader: string): Stripe.Event {
    const parts = sigHeader.split(',');
    const timestamp = parts.find(p => p.startsWith('t='))?.split('=')[1];
    const signatures = parts
      .filter(p => p.startsWith('v1='))
      .map(p => p.split('=')[1]);

    if (!timestamp || signatures.length === 0) {
      throw new Error('Invalid Stripe signature header');
    }

    // Reject webhooks older than 5 minutes (replay protection)
    const ts = parseInt(timestamp, 10);
    if (Math.abs(Date.now() / 1000 - ts) > 300) {
      throw new Error('Webhook timestamp too old — possible replay attack');
    }

    const signedPayload = `${timestamp}.${payload.toString('utf8')}`;
    const expectedSig = createHmac('sha256', this.webhookSecret)
      .update(signedPayload)
      .digest('hex');

    const isValid = signatures.some(sig => {
      try {
        return timingSafeEqual(
          Buffer.from(sig, 'hex'),
          Buffer.from(expectedSig, 'hex')
        );
      } catch { return false; }
    });

    if (!isValid) throw new Error('Stripe signature verification failed');

    return JSON.parse(payload.toString('utf8')) as Stripe.Event;
  }

  async handle(event: Stripe.Event): Promise<void> {
    this.logger.info({ eventId: event.id, type: event.type }, 'Stripe webhook received');

    // Idempotency — deduplicate events
    const alreadyProcessed = await this.redis.set(
      `stripe:event:${event.id}`, '1', { NX: true, EX: 86400 }
    );
    if (!alreadyProcessed) {
      this.logger.warn({ eventId: event.id }, 'Duplicate Stripe event — skipping');
      return;
    }

    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated':
        await this.handleSubscriptionUpdate(event.data.object as Stripe.Subscription);
        break;

      case 'customer.subscription.deleted':
        await this.handleSubscriptionCancelled(event.data.object as Stripe.Subscription);
        break;

      case 'invoice.payment_succeeded':
        await this.handlePaymentSucceeded(event.data.object as Stripe.Invoice);
        break;

      case 'invoice.payment_failed':
        await this.handlePaymentFailed(event.data.object as Stripe.Invoice);
        break;

      case 'invoice.finalized':
        await this.handleInvoiceFinalized(event.data.object as Stripe.Invoice);
        break;

      case 'customer.subscription.trial_will_end':
        await this.handleTrialEnding(event.data.object as Stripe.Subscription);
        break;

      default:
        this.logger.debug({ type: event.type }, 'Unhandled Stripe event type');
    }
  }

  private async handleSubscriptionUpdate(sub: Stripe.Subscription): Promise<void> {
    const tenant = await this.billingRepo.findTenantByStripeCustomer(sub.customer as string);
    if (!tenant) throw new Error(`No tenant for Stripe customer ${sub.customer}`);

    const priceId = sub.items.data[0]?.price?.id;
    const tier = this.resolveTierFromPrice(priceId);

    await this.db.transaction(async (trx) => {
      // Update tenant tier
      await trx.tenants.update(
        { id: tenant.id },
        {
          tier,
          status: this.mapSubStatusToTenantStatus(sub.status),
          stripe_subscription_id: sub.id,
          quota_conversions: TIER_QUOTAS[tier].conversions,
          quota_storage_gb: TIER_QUOTAS[tier].storage_gb,
          updated_at: new Date(),
        }
      );

      // Update subscription record
      await trx.subscriptions.upsert({
        tenant_id: tenant.id,
        stripe_subscription_id: sub.id,
        stripe_customer_id: sub.customer as string,
        stripe_price_id: priceId,
        plan_tier: tier,
        status: sub.status,
        current_period_start: new Date(sub.current_period_start * 1000),
        current_period_end: new Date(sub.current_period_end * 1000),
        trial_end: sub.trial_end ? new Date(sub.trial_end * 1000) : null,
        updated_at: new Date(),
      });
    });

    // Update Kong consumer group for rate limiting
    await this.kongAdmin.updateConsumerGroup(tenant.id, tier);

    // Bust rate limit cache
    await this.redis.del(`ratelimit:${tenant.id}:monthly`);
    await this.redis.del(`tenant:config:${tenant.id}`);

    this.logger.info({ tenantId: tenant.id, tier, subStatus: sub.status }, 
      'Subscription updated');
  }

  private async handlePaymentFailed(invoice: Stripe.Invoice): Promise<void> {
    const tenant = await this.billingRepo.findTenantByStripeCustomer(
      invoice.customer as string
    );
    if (!tenant) return;

    const attemptCount = invoice.attempt_count;

    // Dunning logic
    if (attemptCount === 1) {
      await this.emailService.send(tenant.email, 'payment_failed_1', {
        amount: invoice.amount_due,
        nextRetry: new Date(invoice.next_payment_attempt! * 1000),
      });
    } else if (attemptCount === 2) {
      await this.emailService.send(tenant.email, 'payment_failed_2', {});
    } else if (attemptCount >= 3) {
      // Suspend account after 3 failures
      await this.db.tenants.update({ id: tenant.id }, { status: 'delinquent' });
      await this.emailService.send(tenant.email, 'account_suspended', {});
      // Reduce to free tier limits but keep data
      await this.kongAdmin.updateConsumerGroup(tenant.id, 'free');
    }
  }

  private resolveTierFromPrice(priceId: string): string {
    const PRICE_TO_TIER: Record<string, string> = {
      [process.env.STRIPE_PRICE_STARTER!]: 'starter',
      [process.env.STRIPE_PRICE_PRO!]: 'pro',
      [process.env.STRIPE_PRICE_BUSINESS!]: 'business',
    };
    return PRICE_TO_TIER[priceId] ?? 'free';
  }
}
```

### 4.3 Usage Tracking — Metered Billing Reporter

```typescript
// billing/usage-reporter.service.ts
// Runs every hour via Kubernetes CronJob

export class UsageReporterService {
  async reportUnbilledUsage(): Promise<void> {
    const unbilled = await this.db.query<{
      tenant_id: string;
      stripe_subscription_item_id: string;
      conversion_count: number;
      billing_period: Date;
    }>(`
      SELECT 
        ur.tenant_id,
        s.stripe_subscription_id,
        COUNT(*) AS conversion_count,
        ur.billing_period
      FROM billing.usage_records ur
      JOIN billing.subscriptions s ON s.tenant_id = ur.tenant_id
      WHERE ur.billed_at IS NULL
        AND ur.resource_type = 'conversion'
        AND s.status = 'active'
      GROUP BY ur.tenant_id, s.stripe_subscription_id, ur.billing_period
      HAVING COUNT(*) >= 1
    `);

    for (const record of unbilled) {
      try {
        // Get the subscription item id for metered usage
        const sub = await stripe.subscriptions.retrieve(record.stripe_subscription_id);
        const meteredItem = sub.items.data.find(
          item => item.price.recurring?.usage_type === 'metered'
        );
        if (!meteredItem) continue;

        // Report to Stripe
        const usageRecord = await stripe.subscriptionItems.createUsageRecord(
          meteredItem.id,
          {
            quantity: record.conversion_count,
            timestamp: Math.floor(Date.now() / 1000),
            action: 'increment',
          }
        );

        // Mark as billed
        await this.db.query(`
          UPDATE billing.usage_records
          SET billed_at = NOW(),
              stripe_usage_record_id = $1
          WHERE tenant_id = $2
            AND billing_period = $3
            AND resource_type = 'conversion'
            AND billed_at IS NULL
        `, [usageRecord.id, record.tenant_id, record.billing_period]);

        this.metrics.increment('billing.usage_reported', record.conversion_count);
      } catch (err) {
        this.logger.error({ err, tenantId: record.tenant_id }, 'Failed to report usage');
        // Continue processing other tenants
      }
    }
  }
}
```

---

## 5. Tenant Provisioning Flow

```
Signup Flow:

  Browser / Client
      │
      │  POST /v1/auth/signup { email, password, name }
      ▼
  Kong Gateway ─── (no auth required, rate-limited 20/min by IP)
      │
      ▼
  Auth Service
      ├── 1. Validate email uniqueness
      ├── 2. Create tenant record (status=pending_verification)
      ├── 3. Create Stripe Customer (stripe.customers.create)
      ├── 4. Generate API key (dfk_xxx...)
      ├── 5. Hash key → store in auth.api_keys
      ├── 6. Assign free tier → Kong consumer + consumer group
      ├── 7. Send verification email (w/ signed token)
      ├── 8. Return { tenant_id, api_key (ONE-TIME), key_id }
      │
      ▼
  Email Verification
      │
      │  GET /v1/auth/verify?token=<signed_jwt>
      ▼
  Auth Service
      ├── Verify JWT signature + expiry (1 hour TTL)
      ├── Update tenant status → active
      └── Redirect → dashboard

First Conversion:
      │
      │  POST /v1/conversions { engine: "chromium", ... }
      │  Header: X-API-Key: dfk_xxx...
      ▼
  Kong Gateway
      ├── key-auth plugin → lookup consumer by key hash
      ├── Rate limit check (consumer group: free-tier)
      ├── request-transformer → inject X-Tenant-ID header
      ▼
  Auth Service (JWT minting — cached per key_hash)
      ├── Validate key hash → fetch tenant config
      ├── Mint 15-min JWT with tenant/tier/quota claims
      └── Cache JWT in Redis (key: jwt:{key_hash}, TTL: 14min)
      ▼
  Orchestrator
      ├── Set PG session: SET LOCAL app.current_tenant_id = '{tenant_id}'
      ├── Insert job (RLS ensures tenant isolation)
      ├── Emit billing.usage_records INSERT (resource_type='conversion')
      ├── Decrement quota counter in Redis: DECRBY quota:{tenant_id} 1
      └── Return { job_id, status: 'queued' }
```

### 5.1 Rate Limit Exceeded Flow

```
  Client → POST /v1/conversions
      ▼
  Kong (Lua rate-limiter plugin)
      ├── Token bucket check → 0 tokens remaining
      ├── Return HTTP 429 Too Many Requests
      │   Headers:
      │     X-RateLimit-Limit: 100
      │     X-RateLimit-Remaining: 0
      │     X-RateLimit-Reset: 1735689600
      │     Retry-After: 847200
      │   Body: {
      │     "error": "rate_limit_exceeded",
      │     "code": "RATE_LIMIT_001",
      │     "message": "Monthly conversion limit reached (100/100)",
      │     "details": {
      │       "limit": 100,
      │       "used": 100,
      │       "resets_at": "2025-02-01T00:00:00Z",
      │       "upgrade_url": "https://app.docforge.io/billing/upgrade"
      │     }
      │   }
      ▼
  (Async) Notification Service
      ├── Check: has tenant been notified about limit in last 24h?
      ├── If not: POST to tenant webhook + send email
      └── Set Redis key: notified:ratelimit:{tenant_id} EX 86400
```

---

## 6. OAuth 2.0 PKCE Flow — Dashboard Auth

```
PKCE Authorization Code Flow:

  Dashboard SPA
      │
      │  1. Generate code_verifier (32 random bytes, base64url)
      │     code_challenge = BASE64URL(SHA256(code_verifier))
      │
      │  2. GET /v1/oauth/authorize
      │     ?client_id=dashboard
      │     &redirect_uri=https://app.docforge.io/callback
      │     &response_type=code
      │     &code_challenge=<hash>
      │     &code_challenge_method=S256
      │     &scope=profile+conversions:read+usage:read
      │     &state=<csrf_token>
      ▼
  Auth Service → Show login UI → Authenticate user
      │
      │  3. POST /v1/oauth/token
      │     { code, redirect_uri, code_verifier, grant_type=authorization_code }
      ▼
  Auth Service
      ├── Verify code_challenge: SHA256(code_verifier) == stored challenge
      ├── Issue access_token (JWT, 15 min) + refresh_token (opaque, 30 days)
      └── Return { access_token, refresh_token, expires_in: 900, token_type: 'Bearer' }
```

---

## 7. API Versioning Strategy

```typescript
// Versioning policy — enforced at gateway level

/**
 * Version lifecycle:
 * - Current:    /v1/ — active, fully supported
 * - Deprecated: /v0/ — sunset warning headers, removed 12 months after deprecation
 * - Sunset:     Returns 410 Gone with migration guide
 *
 * Headers returned on deprecated endpoints:
 * Deprecation: true
 * Sunset: Sat, 01 Feb 2026 00:00:00 GMT
 * Link: <https://docs.docforge.io/migration/v0-to-v1>; rel="deprecation"
 */

// Kong route for deprecated v0 — returns 410
// kong.yaml addition:
// routes:
//   - name: v0-sunset
//     paths: ["/v0"]
//     plugins:
//       - name: request-termination
//         config:
//           status_code: 410
//           message: '{"error":"gone","message":"API v0 was sunset 2026-02-01","docs":"https://docs.docforge.io/migration/v0-to-v1"}'
//           content_type: 'application/json'

// All v1 responses include version header
// X-DocForge-API-Version: 1.0
// X-DocForge-API-Latest: 1.0
```

---

## 8. Kubernetes CronJobs — Billing Automation

```yaml
# k8s/billing/cronjobs.yaml

apiVersion: batch/v1
kind: CronJob
metadata:
  name: usage-reporter
  namespace: docforge-system
spec:
  schedule: "0 * * * *"  # Every hour
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 24
  failedJobsHistoryLimit: 5
  jobTemplate:
    spec:
      backoffLimit: 3
      template:
        spec:
          restartPolicy: OnFailure
          serviceAccountName: billing-service
          containers:
            - name: usage-reporter
              image: docforge/billing-service:latest
              command: ["node", "dist/jobs/usage-reporter.js"]
              env:
                - name: STRIPE_SECRET_KEY
                  valueFrom:
                    secretKeyRef:
                      name: stripe-secrets
                      key: secret-key
                - name: DATABASE_URL
                  valueFrom:
                    secretKeyRef:
                      name: db-credentials
                      key: billing-service-url
              resources:
                requests:
                  memory: "128Mi"
                  cpu: "100m"
                limits:
                  memory: "256Mi"
                  cpu: "500m"
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: quota-reset
  namespace: docforge-system
spec:
  schedule: "0 0 1 * *"  # First of each month at midnight UTC
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: quota-reset
              image: docforge/billing-service:latest
              command: ["node", "dist/jobs/quota-reset.js"]
              # Resets Redis quota counters for all tenants at period start
```

---

## 9. Multi-Tenancy — S3 and Queue Isolation

```
S3 Bucket Structure (prefix-per-tenant):

  s3://docforge-prod/
  ├── tenants/
  │   ├── {tenant_id}/          ← IAM policy restricts to this prefix
  │   │   ├── inputs/
  │   │   │   └── {job_id}/source.html
  │   │   ├── outputs/
  │   │   │   └── {job_id}/output.pdf
  │   │   └── temp/
  │   │       └── {job_id}/     ← auto-deleted after 24h via lifecycle rule
  ├── system/
  │   ├── templates/
  │   └── fonts/

RabbitMQ Queue Priority:
  Exchange: docforge.conversions (topic)
  Routing keys:
    conversion.enterprise → enterprise_priority queue  (priority: 10)
    conversion.business   → business_priority queue    (priority: 7)
    conversion.pro        → pro_queue                  (priority: 5)
    conversion.starter    → starter_queue              (priority: 3)
    conversion.free       → free_queue                 (priority: 1)

  Worker pools consume from queues in priority order.
  Enterprise gets dedicated worker pool (no sharing).
```

```python
# Tenant-scoped S3 presigned URL generation
def generate_presigned_upload(tenant_id: str, job_id: str, filename: str) -> str:
    s3 = boto3.client('s3')
    key = f"tenants/{tenant_id}/inputs/{job_id}/{filename}"
    return s3.generate_presigned_url(
        'put_object',
        Params={
            'Bucket': 'docforge-prod',
            'Key': key,
            'ContentType': 'text/html',
            'ServerSideEncryption': 'AES256',
            'Metadata': {'tenant-id': tenant_id, 'job-id': job_id}
        },
        ExpiresIn=900  # 15 minutes
    )
```

---

## 10. Week-by-Week Execution Plan

### Week 18 — Kong Gateway Hardening
**Team: 2 backend engineers, 1 DevOps**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | Kong DB-less mode setup, deck pipeline | `deck sync` running in CI |
| Tue | key-auth, cors, request-size-limiting plugins | All global plugins active |
| Wed | Prometheus plugin + Grafana dashboard for Kong | Kong metrics in Grafana |
| Thu | Rate-limiting plugin config per tier | 429 responses verified by tier |
| Fri | Load test: 10K RPM through gateway | p99 latency <10ms at gateway |

**Quality Gate**: Kong must handle 500 RPS with <5ms median latency, all global plugins active, zero auth bypass possible.

### Week 19 — Auth Service Core
**Team: 2 backend engineers**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | API key generation + HMAC hashing | Key gen endpoint live |
| Tue | PostgreSQL auth schema + RLS policies | Schema deployed, RLS tested |
| Wed | JWT minting + JWKS endpoint | JWT lifecycle working |
| Thu | Key rotation + revocation endpoints | Full CRUD on keys |
| Fri | Integration tests: auth flow end-to-end | 100% path coverage |

**Quality Gate**: 10,000 concurrent key validation requests handled in <200ms p99. RLS policy prevents cross-tenant data access (verified by penetration test script).

### Week 20 — OAuth 2.0 + Redis Rate Limiting
**Team: 2 backend engineers**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | OAuth PKCE flow implementation | Auth code flow working |
| Tue | Refresh token rotation | Token refresh + rotation working |
| Wed | Redis Lua token bucket — load + unit test | Script SHA cached, atomic ops |
| Thu | Tier-based limit enforcement | All 4 tiers rate-limited correctly |
| Fri | 429 response formatting + Retry-After header | Client-facing error messages |

**Quality Gate**: OAuth PKCE tested with OIDC conformance tests. Rate limiting accuracy >99.9% (verified with 100K test requests).

### Week 21 — Billing Service + Stripe Wiring
**Team: 2 backend engineers, 1 QA**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | Billing DB schema + Stripe customer creation | New signup creates Stripe customer |
| Tue | Subscription creation + price mapping | Upgrade flow creates subscription |
| Wed | Stripe webhook handler + signature verification | All webhook types handled |
| Thu | Dunning logic: payment_failed → delinquent flow | Email + account suspension |
| Fri | Stripe webhook replay testing (stripe-cli) | All events replayed successfully |

```bash
# Test Stripe webhooks locally
stripe listen --forward-to localhost:8082/v1/billing/webhooks
stripe trigger customer.subscription.updated
stripe trigger invoice.payment_failed
```

**Quality Gate**: Webhook idempotency verified (duplicate events processed once). Payment failure → suspension flow tested end-to-end.

### Week 22 — Usage Tracking + Metered Billing
**Team: 2 backend engineers, 1 data engineer**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | usage_records INSERT on every job completion | Every job writes usage record |
| Tue | Hourly usage reporter CronJob | Stripe usage records populated |
| Wed | Materialized view + dashboard API | `/v1/usage` returns real-time data |
| Thu | Monthly quota reset CronJob | Redis counters reset correctly |
| Fri | Billing accuracy test: 1K conversions → Stripe | <0.1% discrepancy verified |

**Quality Gate**: Zero unbilled conversions after 2-hour window. Materialized view refresh <1 second.

### Week 23 — Multi-Tenancy Hardening + Provisioning Flow
**Team: Full team**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | Tenant provisioning: signup → API key in <60s | Full signup flow timed |
| Tue | S3 prefix isolation + IAM policies per tenant | Cross-tenant S3 access blocked |
| Wed | Queue priority wiring per tier | Priority routing verified |
| Thu | Penetration test: RLS, IDOR, key forgery | Zero findings |
| Fri | Load test: 100 concurrent tenant signups | No race conditions |

**Quality Gate**: Security audit sign-off. OWASP Top 10 verified clean. RLS bypass impossible.

### Week 24 — Integration, Performance, Launch Readiness
**Team: Full team + security review**

| Day | Task | Deliverable |
|-----|------|-------------|
| Mon | End-to-end signup → billing cycle test | Full happy path automated |
| Tue | API versioning headers + sunset policy | v0 returns 410 |
| Wed | Audit log completeness check | Every auth event logged |
| Thu | Runbook: billing incidents, account suspension | Ops runbook complete |
| Fri | Stage 3 demo: live signup → paid conversion | Stakeholder sign-off |

---

## 11. Observability — Billing & Auth Metrics

```yaml
# Prometheus alerting rules — billing and auth
groups:
  - name: billing_alerts
    rules:
      - alert: UnbilledUsageAccumulating
        expr: billing_unbilled_records_total > 10000
        for: 2h
        labels:
          severity: warning
        annotations:
          summary: "More than 10K unbilled usage records accumulated"

      - alert: StripeWebhookFailures
        expr: rate(stripe_webhook_failures_total[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Stripe webhooks failing — billing data may be stale"

      - alert: AuthKeyValidationLatency
        expr: histogram_quantile(0.99, rate(auth_key_validation_duration_seconds_bucket[5m])) > 0.01
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API key validation p99 >10ms — check Redis connectivity"

      - alert: RateLimitBypass
        expr: rate(kong_http_status{status='200'}[1m]) by (consumer)
          / on(consumer) rate(ratelimit_requests_total[1m]) by (consumer) > 1.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Possible rate limit bypass detected for consumer {{ $labels.consumer }}"
```

---

## 12. Team Responsibilities Summary

| Role | Primary Ownership | Week Focus |
|------|------------------|------------|
| Backend Lead | Auth service architecture, JWT/OAuth | Wk 19–20 |
| Backend Eng 1 | Billing service, Stripe integration | Wk 21–22 |
| Backend Eng 2 | Rate limiting, Kong config | Wk 18, 20 |
| DevOps/Platform | Kong deploy, CronJobs, K8s secrets | Wk 18, 22 |
| Data Engineer | Usage materialized views, audit log | Wk 22–23 |
| QA Engineer | Penetration testing, billing accuracy | Wk 21–24 |
| Security Reviewer | RLS audit, webhook sig verification | Wk 23 |

---

## 13. Definition of Done — Stage 3

- [ ] All API routes require valid API key or OAuth token — zero unauthorized access possible
- [ ] Rate limiting enforced per tier, atomic, with correct 429 + Retry-After response
- [ ] Every conversion creates a `billing.usage_records` row within 100ms of job completion
- [ ] Stripe usage records match DocForge records with <0.1% variance over 30-day test
- [ ] RLS policies prevent cross-tenant data access — verified by automated security test suite
- [ ] Kong declarative config managed via `deck sync` in CI — zero manual config changes
- [ ] Signup → first API key → first successful conversion flow completes in <90 seconds
- [ ] Payment failure → account suspension → email notification flow working end-to-end
- [ ] OAuth PKCE flow passes OIDC conformance test suite
- [ ] Audit log captures all auth events with immutable, partitioned storage
- [ ] API versioning headers present on all responses; v0 returns 410 Gone
- [ ] All Stripe webhook types handled idempotently — duplicate delivery safe
- [ ] Runbooks written and rehearsed for: billing incident, account suspension, key compromise
- [ ] Stage 3 load test: 500 RPS sustained for 30 minutes, zero auth errors, billing accuracy maintained

---

# Stage 4 — Dashboard, CLI & Developer Experience (Weeks 25–31)

## 1. Purpose & Goals

Stage 4 is the developer experience layer — the surface area through which every external user will interact with DocForge. The conversion engine, queuing infrastructure, and microservices built in Stages 1–3 are invisible to end users unless we wrap them in tooling that makes adoption frictionless. The purpose of this stage is to convert our technically complete backend into a product that developers *love* to use.

The thesis here is simple: **API quality is a function of the tools built around the API, not just the API itself.** A competitor with a slower conversion engine but a polished dashboard, a working CLI, and accurate SDK type definitions will win market share. We cannot afford to treat developer tooling as a post-launch concern.

**Primary Goals:**

- Reduce time-to-first-successful-conversion to under 5 minutes for a new developer signup
- Provide real-time observability into job status so developers can self-service debug failures without contacting support
- Distribute native binaries for every major platform so teams can embed DocForge into CI/CD pipelines without managing API keys in code
- Auto-generate and publish SDKs in Node.js/TypeScript, Python, and Go so integration requires < 10 lines of code in any major language
- Build and continuously deploy a documentation site that serves as the single source of truth for the platform
- Ship a browser-based conversion playground that removes the barrier between "reading the docs" and "seeing a result"

**Non-Goals for This Stage:**
- White-label dashboard embedding (Enterprise roadmap)
- Mobile-native apps
- GraphQL API layer (deferred to Stage 6)

---

## 2. Key Deliverables

### 2.1 Web Dashboard (Next.js)

The dashboard is a Next.js 14 application using the App Router. It communicates with a Backend-for-Frontend (BFF) service — a lightweight Node.js/Fastify layer that sits between the browser and the internal API Gateway, handles session management, and aggregates calls the dashboard needs that aren't worth exposing directly to the public API.

**Functional requirements by priority:**

| Priority | Feature | Acceptance Criteria |
|----------|---------|--------------------|
| P0 | Job History Table | Paginated list, filterable by status/engine/date, linkable rows |
| P0 | Job Detail View | Full metadata, error log, download button, retry action |
| P0 | API Key Management | Create/revoke keys, last-used timestamp, scope labels |
| P0 | Usage Charts | Conversions per day/month, by engine, by status |
| P1 | Conversion Playground | HTML editor, live PDF preview, shareable config URL |
| P1 | Billing / Plan Management | Current plan, usage gauge, upgrade CTA, invoice history |
| P1 | Real-time Job Status | WebSocket or SSE stream for active job progress |
| P2 | Webhook Management | Create/test/delete webhook endpoints |
| P2 | Team Management | Invite members, assign roles (Admin/Developer/Viewer) |

### 2.2 CLI Tool (Go Binary)

The CLI is a single static binary compiled for linux/amd64, linux/arm64, darwin/amd64, darwin/arm64, and windows/amd64. It is distributed via Homebrew (macOS/Linux), apt/deb packages (Ubuntu/Debian), scoop (Windows), and direct GitHub Releases downloads.

**Complete command tree:**

```
docforge
├── convert <input>            Convert a file or URL to PDF
│   ├── --output / -o          Output file path
│   ├── --engine               chromium | weasyprint | pagedjs | libreoffice
│   ├── --format               pdf | png | docx
│   ├── --wait                 Wait for async job completion
│   ├── --timeout              Max wait duration (default 120s)
│   ├── --webhook-url          Register webhook for this job
│   └── --options              JSON string of engine-specific options
│
├── jobs
│   ├── list                   List recent jobs (table output)
│   │   ├── --status           Filter: pending|processing|completed|failed
│   │   ├── --limit            Number of results (default 20)
│   │   └── --output / -o      table | json | yaml
│   ├── get <job-id>           Get full job details
│   ├── retry <job-id>         Retry a failed job
│   ├── cancel <job-id>        Cancel a pending job
│   └── download <job-id>      Download output file
│
├── config
│   ├── set <key> <value>      Set a config value
│   ├── get <key>              Get a config value
│   ├── list                   List all config values
│   └── reset                  Reset to defaults
│
├── keys
│   ├── list                   List API keys
│   ├── create                 Create a new API key
│   └── revoke <key-id>        Revoke an API key
│
├── usage                      Show usage statistics for current period
│
├── playground                 Open the web playground in browser
│
├── version                    Print version and build info
└── help                       Help for any command
```

### 2.3 SDKs (Auto-generated + Hand-tuned)

Three SDKs generated from the OpenAPI 3.1 spec using `openapi-generator-cli`, then augmented with hand-written retry logic, streaming support, and idiomatic error handling:

- **`@docforge/sdk`** — Node.js/TypeScript, published to npm
- **`docforge`** — Python, published to PyPI
- **`github.com/docforge/docforge-go`** — Go module, published to GitHub

### 2.4 Documentation Site

Docusaurus 3 site hosted on Cloudflare Pages. CI-deployed on every merge to `main`. Versioned per API major version.

### 2.5 Conversion Playground

Browser-based tool built into the dashboard with a split-pane layout: Monaco editor on the left, PDF.js preview on the right. Shareable via URL-encoded state or short links stored in Postgres.

---

## 3. System Architecture

### 3.1 Dashboard Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Browser (Next.js)                        │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────────┐ │
│  │  App Router │  │  SWR/TanStack│  │  WebSocket Client       │ │
│  │  Pages/Layouts│ │  Query Cache │  │  (job status stream)    │ │
│  └──────┬──────┘  └──────┬───────┘  └────────────┬────────────┘ │
└─────────┼────────────────┼───────────────────────┼─────────────┘
          │  HTTPS         │  HTTPS                │  WSS
          ▼                ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BFF (Fastify / Node.js)                        │
│  ┌──────────────┐  ┌─────────────┐  ┌──────────────────────────┐ │
│  │ Session Mgmt │  │ API Agg.    │  │  WS Proxy → Redis Sub    │ │
│  │ (iron-session│  │ (parallelizes│  │  (fan-out to browser)    │ │
│  │  / JWT)      │  │  requests)  │  │                          │ │
│  └──────┬───────┘  └──────┬──────┘  └──────────────────────────┘ │
└─────────┼────────────────┼─────────────────────────────────────┘
          │  mTLS          │  mTLS
          ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│              Kong API Gateway (Internal)                          │
│         Rate limiting / Auth / Routing                           │
└──────────────────────────┬──────────────────────────────────────┘
                           │
          ┌────────────────┼──────────────────┐
          ▼                ▼                  ▼
   ┌─────────────┐  ┌─────────────┐  ┌──────────────┐
   │ Auth Service│  │Orchestrator │  │Billing Svc   │
   └─────────────┘  └─────────────┘  └──────────────┘
```

### 3.2 Next.js App Router Page Structure

```
app/
├── (auth)/
│   ├── login/
│   │   └── page.tsx               # /login — NextAuth.js sign-in
│   ├── signup/
│   │   └── page.tsx               # /signup
│   └── layout.tsx                 # Unauthenticated layout
│
├── (dashboard)/
│   ├── layout.tsx                 # Sidebar nav, top bar, session guard
│   ├── page.tsx                   # /dashboard — overview metrics
│   │
│   ├── jobs/
│   │   ├── page.tsx               # /jobs — paginated job history
│   │   └── [jobId]/
│   │       └── page.tsx           # /jobs/:id — job detail + retry
│   │
│   ├── playground/
│   │   └── page.tsx               # /playground — Monaco + PDF preview
│   │
│   ├── keys/
│   │   └── page.tsx               # /keys — API key CRUD
│   │
│   ├── webhooks/
│   │   └── page.tsx               # /webhooks — endpoint management
│   │
│   ├── billing/
│   │   ├── page.tsx               # /billing — plan + invoices
│   │   └── upgrade/
│   │       └── page.tsx           # /billing/upgrade — plan selection
│   │
│   ├── settings/
│   │   └── page.tsx               # /settings — org/user settings
│   │
│   └── team/
│       └── page.tsx               # /team — member management
│
├── api/                           # BFF API Routes (Next.js route handlers)
│   ├── auth/[...nextauth]/
│   │   └── route.ts               # NextAuth handlers
│   ├── bff/
│   │   ├── jobs/
│   │   │   ├── route.ts           # GET /api/bff/jobs
│   │   │   └── [jobId]/
│   │   │       └── route.ts       # GET/POST /api/bff/jobs/:id
│   │   ├── usage/
│   │   │   └── route.ts
│   │   └── billing/
│   │       └── route.ts
│   └── ws/
│       └── route.ts               # WebSocket upgrade handler
│
├── layout.tsx                     # Root layout
└── globals.css
```

### 3.3 WebSocket Scaling with Redis Pub/Sub

Real-time job status updates flow from the Conversion Orchestrator through Redis pub/sub to all connected dashboard clients. This ensures horizontal scalability of the BFF — any BFF pod can serve any browser connection regardless of which pod processed the job.

**Redis channel naming convention:**
```
job:status:{org_id}:{job_id}    # Job-specific updates
org:activity:{org_id}           # All org activity (dashboard overview)
```

**Orchestrator publishes on job state change:**

```typescript
// orchestrator/src/events/jobStatusPublisher.ts
import { Redis } from 'ioredis';

interface JobStatusEvent {
  jobId: string;
  orgId: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  progress?: number;  // 0-100
  error?: string;
  outputUrl?: string;
  updatedAt: string;
}

export class JobStatusPublisher {
  constructor(private redis: Redis) {}

  async publish(event: JobStatusEvent): Promise<void> {
    const payload = JSON.stringify(event);
    const jobChannel = `job:status:${event.orgId}:${event.jobId}`;
    const orgChannel = `org:activity:${event.orgId}`;

    await Promise.all([
      this.redis.publish(jobChannel, payload),
      this.redis.publish(orgChannel, payload),
    ]);
  }
}
```

**BFF WebSocket handler subscribes and fans out to browser:**

```typescript
// app/api/ws/route.ts  (Next.js Route Handler with WebSocket upgrade)
import { Redis } from 'ioredis';
import { getServerSession } from 'next-auth';

export async function GET(request: Request) {
  const { socket, response } = Reflect.get(request, 'socket');
  const session = await getServerSession();
  if (!session) return new Response('Unauthorized', { status: 401 });

  const orgId = session.user.orgId;
  const sub = new Redis(process.env.REDIS_URL!);

  // Subscribe to all org activity
  await sub.subscribe(`org:activity:${orgId}`);

  sub.on('message', (_channel: string, message: string) => {
    if (socket.readyState === WebSocket.OPEN) {
      socket.send(message);
    }
  });

  socket.on('message', async (data: string) => {
    // Client can subscribe to specific job channels
    const msg = JSON.parse(data);
    if (msg.type === 'subscribe' && msg.jobId) {
      await sub.subscribe(`job:status:${orgId}:${msg.jobId}`);
    }
  });

  socket.on('close', () => {
    sub.unsubscribe();
    sub.quit();
  });

  return response;
}
```

**Client-side hook:**

```typescript
// hooks/useJobStatus.ts
import { useEffect, useRef, useCallback } from 'react';
import { useQueryClient } from '@tanstack/react-query';

export function useJobStatusStream(jobId?: string) {
  const wsRef = useRef<WebSocket | null>(null);
  const queryClient = useQueryClient();

  useEffect(() => {
    const ws = new WebSocket(`${process.env.NEXT_PUBLIC_WS_URL}/api/ws`);
    wsRef.current = ws;

    ws.onopen = () => {
      if (jobId) {
        ws.send(JSON.stringify({ type: 'subscribe', jobId }));
      }
    };

    ws.onmessage = (event) => {
      const update = JSON.parse(event.data);
      // Invalidate TanStack Query cache for this job
      queryClient.setQueryData(['jobs', update.jobId], (old: any) => ({
        ...old,
        status: update.status,
        progress: update.progress,
      }));
    };

    return () => ws.close();
  }, [jobId, queryClient]);
}
```

---

## 4. CLI Architecture

### 4.1 Technology Stack

- **Language:** Go 1.22
- **CLI Framework:** `cobra` v1.8 — industry standard, tab completion, man page generation
- **Config Management:** `viper` v2 — TOML/YAML/ENV config, multiple config sources
- **HTTP Client:** `resty` v2 — retry-aware, middleware-capable
- **Table Output:** `tablewriter` or `lipgloss` (Charm) for styled terminal output
- **Progress bars:** `pterm` — rich terminal UI components
- **Build/Release:** `goreleaser` — multi-platform builds, Homebrew formula generation, deb/rpm packages

### 4.2 Project Structure

```
cmd/docforge/
├── main.go
├── cmd/
│   ├── root.go             # Root command, global flags, viper setup
│   ├── convert.go          # docforge convert
│   ├── jobs.go             # docforge jobs {list,get,retry,cancel,download}
│   ├── config.go           # docforge config {set,get,list,reset}
│   ├── keys.go             # docforge keys {list,create,revoke}
│   ├── usage.go            # docforge usage
│   └── version.go          # docforge version
├── internal/
│   ├── api/
│   │   ├── client.go       # HTTP client wrapper
│   │   ├── conversions.go  # Conversion API calls
│   │   ├── jobs.go         # Job API calls
│   │   └── errors.go       # Error type mapping
│   ├── config/
│   │   └── config.go       # Config file management (~/.docforge/config.toml)
│   ├── output/
│   │   ├── table.go        # Table renderer
│   │   ├── json.go         # JSON renderer
│   │   └── yaml.go         # YAML renderer
│   └── progress/
│       └── poller.go       # Job completion polling with progress bar
└── goreleaser.yaml
```

### 4.3 Key Implementation Details

**root.go — global setup:**

```go
package cmd

import (
    "fmt"
    "os"
    "github.com/spf13/cobra"
    "github.com/spf13/viper"
)

var rootCmd = &cobra.Command{
    Use:   "docforge",
    Short: "DocForge CLI — file conversion from your terminal",
    Long:  `Convert HTML, DOCX, and other formats to PDF and more.`,
    PersistentPreRunE: func(cmd *cobra.Command, args []string) error {
        // Skip auth check for config and version commands
        skipAuth := []string{"config", "version", "help"}
        for _, s := range skipAuth {
            if cmd.Name() == s { return nil }
        }
        if viper.GetString("api_key") == "" {
            return fmt.Errorf("no API key configured. Run: docforge config set api-key YOUR_KEY")
        }
        return nil
    },
}

func init() {
    cobra.OnInitialize(initConfig)
    rootCmd.PersistentFlags().String("api-key", "", "API key (overrides config)")
    rootCmd.PersistentFlags().String("base-url", "https://api.docforge.io", "API base URL")
    rootCmd.PersistentFlags().StringP("output-format", "f", "table", "Output format: table|json|yaml")
    viper.BindPFlag("api_key", rootCmd.PersistentFlags().Lookup("api-key"))
    viper.BindPFlag("base_url", rootCmd.PersistentFlags().Lookup("base-url"))
    viper.BindEnv("api_key", "DOCFORGE_API_KEY")
    viper.BindEnv("base_url", "DOCFORGE_BASE_URL")
}

func initConfig() {
    home, _ := os.UserHomeDir()
    viper.AddConfigPath(home + "/.docforge")
    viper.SetConfigName("config")
    viper.SetConfigType("toml")
    viper.ReadInConfig() // Ignore error — config file is optional
}

func Execute() {
    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}
```

**convert.go — the primary command:**

```go
var convertCmd = &cobra.Command{
    Use:   "convert <input>",
    Short: "Convert a file or URL to PDF",
    Args:  cobra.ExactArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error {
        input := args[0]
        engine, _ := cmd.Flags().GetString("engine")
        outputPath, _ := cmd.Flags().GetString("output")
        wait, _ := cmd.Flags().GetBool("wait")
        timeout, _ := cmd.Flags().GetDuration("timeout")

        client := api.NewClient(viper.GetString("api_key"), viper.GetString("base_url"))

        req := api.ConversionRequest{
            Engine: engine,
            Format: "pdf",
        }

        // Detect input type: URL vs file
        if strings.HasPrefix(input, "http://") || strings.HasPrefix(input, "https://") {
            req.SourceURL = input
        } else {
            content, err := os.ReadFile(input)
            if err != nil { return fmt.Errorf("reading input: %w", err) }
            req.HTML = string(content)
        }

        spinner := pterm.DefaultSpinner.Start("Submitting conversion job...")
        job, err := client.Conversions.Create(cmd.Context(), req)
        if err != nil {
            spinner.Fail()
            return fmt.Errorf("API error: %w", err)
        }
        spinner.Success(fmt.Sprintf("Job created: %s", job.ID))

        if wait {
            job, err = progress.PollUntilComplete(cmd.Context(), client, job.ID, timeout)
            if err != nil { return err }
        }

        if outputPath != "" && job.Status == "completed" {
            return client.Jobs.Download(cmd.Context(), job.ID, outputPath)
        }

        output.Render(cmd, job)
        return nil
    },
}
```

**goreleaser.yaml — multi-platform distribution:**

```yaml
project_name: docforge
builds:
  - main: ./cmd/docforge
    binary: docforge
    goos: [linux, darwin, windows]
    goarch: [amd64, arm64]
    env: [CGO_ENABLED=0]
    ldflags:
      - -s -w
      - -X main.version={{.Version}}
      - -X main.commit={{.Commit}}
      - -X main.date={{.Date}}

archives:
  - format: tar.gz
    format_overrides:
      - goos: windows
        format: zip
    name_template: "docforge_{{.Os}}_{{.Arch}}"

brews:
  - name: docforge
    tap:
      owner: docforge
      name: homebrew-tap
    homepage: https://docforge.io
    description: "File conversion CLI — HTML/DOCX to PDF and more"
    test: |
      system "#{bin}/docforge version"

nfpms:
  - package_name: docforge
    formats: [deb, rpm]
    maintainer: DocForge Team <eng@docforge.io>
    bindir: /usr/local/bin

scoops:
  - bucket:
      owner: docforge
      name: scoop-bucket
    homepage: https://docforge.io
    description: DocForge CLI

checksum:
  name_template: "checksums.txt"

sign:
  artifacts: checksum
  args: ["--batch", "-u", "{{ .Env.GPG_FINGERPRINT }}", "--output", "${signature}", "--detach-sign", "${artifact}"]

changelog:
  sort: asc
  filters:
    exclude: ["^docs:", "^test:", "^ci:"]
```

---

## 5. SDK Architecture

### 5.1 OpenAPI Codegen Configuration

The OpenAPI spec lives at `api/openapi.yaml` (versioned in the monorepo). SDKs are generated in CI and published automatically on spec changes.

**Generator config for Node.js/TypeScript (`codegen-typescript.yaml`):**
```yaml
generatorName: typescript-axios
outputDir: sdks/typescript
globals:
  packageName: "@docforge/sdk"
  npmVersion: "{{.Version}}"
  supportsES6: true
  withSeparateModelsAndApi: true
  modelPropertyNaming: camelCase
  enumPropertyNaming: UPPERCASE
additionalProperties:
  axiosVersion: "^1.6.0"
  withNodeImports: true
```

**Generator config for Python (`codegen-python.yaml`):**
```yaml
generatorName: python
outputDir: sdks/python
additionalProperties:
  packageName: docforge
  projectName: docforge-sdk
  packageVersion: "{{.Version}}"
  library: urllib3
  generateSourceCodeOnly: false
  pythonAttrNoneIfUnset: true
```

**Generator config for Go (`codegen-go.yaml`):**
```yaml
generatorName: go
outputDir: sdks/go
additionalProperties:
  packageName: docforge
  packageVersion: "{{.Version}}"
  isGoSubmodule: true
  generateInterfaces: true
  withGoMod: true
```

**CI generation and publish pipeline (`.github/workflows/sdk-release.yml`):**
```yaml
name: SDK Release
on:
  push:
    paths: ['api/openapi.yaml']
    branches: [main]

jobs:
  generate-and-publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - uses: actions/setup-go@v5
        with: { go-version: '1.22' }

      - name: Install openapi-generator
        run: npm install -g @openapitools/openapi-generator-cli

      - name: Generate TypeScript SDK
        run: openapi-generator-cli generate -c codegen-typescript.yaml -i api/openapi.yaml

      - name: Generate Python SDK
        run: openapi-generator-cli generate -c codegen-python.yaml -i api/openapi.yaml

      - name: Generate Go SDK
        run: openapi-generator-cli generate -c codegen-go.yaml -i api/openapi.yaml

      - name: Apply hand-written patches
        run: |
          # Overlay retry logic, streaming support, idiomatic wrappers
          cp sdk-patches/typescript/* sdks/typescript/src/
          cp sdk-patches/python/* sdks/python/docforge/
          cp sdk-patches/go/* sdks/go/

      - name: Publish TypeScript to npm
        run: cd sdks/typescript && npm publish --access public
        env: { NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }} }

      - name: Publish Python to PyPI
        run: cd sdks/python && python -m build && twine upload dist/*
        env: { TWINE_PASSWORD: ${{ secrets.PYPI_TOKEN }} }

      - name: Tag Go module
        run: |
          git tag go/sdk/v${VERSION}
          git push origin go/sdk/v${VERSION}
```

### 5.2 SDK Usage Examples

**TypeScript/Node.js:**

```typescript
import { DocForgeClient } from '@docforge/sdk';

const client = new DocForgeClient({
  apiKey: process.env.DOCFORGE_API_KEY!,
  maxRetries: 3,
  timeout: 30_000,
});

// Synchronous conversion (waits for result)
const result = await client.conversions.create({
  html: '<h1>Hello World</h1><p>My first PDF</p>',
  engine: 'chromium',
  options: {
    format: 'A4',
    margin: { top: '20mm', bottom: '20mm' },
  },
  mode: 'sync',
});

console.log(`PDF URL: ${result.outputUrl}`);
await client.jobs.download(result.id, './output.pdf');

// Async with webhook
const job = await client.conversions.create({
  sourceUrl: 'https://example.com/report',
  engine: 'weasyprint',
  mode: 'async',
  webhookUrl: 'https://myapp.com/hooks/docforge',
});
console.log(`Job queued: ${job.id} — status: ${job.status}`);

// Stream download directly to disk
await client.jobs.downloadStream(job.id, fs.createWriteStream('./large-report.pdf'));
```

**Python:**

```python
import os
from docforge import DocForgeClient, ConversionOptions, PageFormat

client = DocForgeClient(
    api_key=os.environ["DOCFORGE_API_KEY"],
    max_retries=3,
    timeout=30.0
)

# Convert HTML string
result = client.conversions.create(
    html="<h1>Hello from Python</h1>",
    engine="chromium",
    options=ConversionOptions(
        format=PageFormat.A4,
        print_background=True,
        margin={"top": "20mm", "bottom": "20mm"}
    ),
    mode="sync"
)
print(f"Conversion complete: {result.output_url}")
client.jobs.download(result.id, path="output.pdf")

# Async batch processing
import asyncio
from docforge import AsyncDocForgeClient

async def batch_convert(html_files: list[str]):
    async with AsyncDocForgeClient(api_key=os.environ["DOCFORGE_API_KEY"]) as client:
        tasks = [
            client.conversions.create(html=content, engine="chromium", mode="async")
            for content in html_files
        ]
        jobs = await asyncio.gather(*tasks)
        job_ids = [j.id for j in jobs]
        completed = await asyncio.gather(*[
            client.jobs.wait(jid, timeout=120) for jid in job_ids
        ])
        return completed
```

**Go:**

```go
package main

import (
    "context"
    "fmt"
    "os"
    docforge "github.com/docforge/docforge-go"
)

func main() {
    client := docforge.NewClient(
        docforge.WithAPIKey(os.Getenv("DOCFORGE_API_KEY")),
        docforge.WithMaxRetries(3),
        docforge.WithTimeout(30),
    )

    ctx := context.Background()

    // Create conversion
    job, err := client.Conversions.Create(ctx, docforge.ConversionRequest{
        HTML:   "<h1>Hello from Go</h1>",
        Engine: docforge.EngineChromium,
        Mode:   docforge.ModeSync,
        Options: &docforge.ConversionOptions{
            Format: docforge.FormatA4,
            Margin: &docforge.Margin{Top: "20mm", Bottom: "20mm"},
        },
    })
    if err != nil {
        fmt.Fprintf(os.Stderr, "conversion error: %v\n", err)
        os.Exit(1)
    }

    fmt.Printf("Job ID: %s, Status: %s\n", job.ID, job.Status)

    // Download to file
    f, _ := os.Create("output.pdf")
    defer f.Close()
    if err := client.Jobs.Download(ctx, job.ID, f); err != nil {
        fmt.Fprintf(os.Stderr, "download error: %v\n", err)
        os.Exit(1)
    }
    fmt.Println("PDF saved to output.pdf")
}
```

---

## 6. Conversion Playground Architecture

The playground is the highest-leverage developer acquisition feature. A developer who pastes HTML and sees a PDF in under 3 seconds has effectively validated the product. Every other feature is secondary.

**Technical implementation:**

```
┌─────────────────────────────────────────────────────────────┐
│ Playground Page (/playground)                               │
│                                                             │
│  ┌──────────────────┐  │  ┌──────────────────────────────┐ │
│  │  Monaco Editor   │  │  │  PDF.js Viewer               │ │
│  │  (HTML input)    │  │  │  (renders ArrayBuffer)       │ │
│  │                  │  │  │                              │ │
│  │  Debounce 800ms  │──┼─▶│  Blob URL updated on result  │ │
│  │  on change       │  │  │                              │ │
│  └──────────────────┘  │  └──────────────────────────────┘ │
│                         │                                   │
│  Engine Selector ───────┘                                   │
│  [Chromium ▼] [A4 ▼] [Share] [Download]                    │
└─────────────────────────────────────────────────────────────┘
```

**Playground state management (Zustand store):**

```typescript
import { create } from 'zustand';

interface PlaygroundState {
  html: string;
  engine: Engine;
  options: ConversionOptions;
  pdfBlob: Blob | null;
  isConverting: boolean;
  error: string | null;
  setHtml: (html: string) => void;
  convert: () => Promise<void>;
  share: () => Promise<string>;
}

export const usePlaygroundStore = create<PlaygroundState>((set, get) => ({
  html: '<h1>Hello DocForge</h1>\n<p>Edit this HTML to see the PDF preview update.</p>',
  engine: 'chromium',
  options: { format: 'A4' },
  pdfBlob: null,
  isConverting: false,
  error: null,

  setHtml: (html) => set({ html }),

  convert: async () => {
    const { html, engine, options } = get();
    set({ isConverting: true, error: null });
    try {
      const response = await fetch('/api/bff/playground/convert', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ html, engine, options }),
      });
      if (!response.ok) throw new Error(await response.text());
      const blob = await response.blob();
      set({ pdfBlob: blob, isConverting: false });
    } catch (e: any) {
      set({ error: e.message, isConverting: false });
    }
  },

  share: async () => {
    const { html, engine, options } = get();
    const response = await fetch('/api/bff/playground/share', {
      method: 'POST',
      body: JSON.stringify({ html, engine, options }),
    });
    const { shortCode } = await response.json();
    return `https://docforge.io/playground/${shortCode}`;
  },
}));
```

**Shared playground config stored in Postgres:**

```sql
CREATE TABLE playground_shares (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    short_code  VARCHAR(12) UNIQUE NOT NULL,
    html        TEXT NOT NULL CHECK (length(html) <= 102400),  -- 100KB max
    engine      VARCHAR(32) NOT NULL,
    options     JSONB NOT NULL DEFAULT '{}',
    created_by  UUID REFERENCES users(id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    view_count  INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_playground_shares_code ON playground_shares(short_code);
```

---

## 7. Documentation Site Architecture

### 7.1 Docusaurus Structure

```
docs/
├── docusaurus.config.ts
├── sidebars.ts
├── static/
│   └── openapi.yaml           # Symlinked from api/openapi.yaml
├── docs/
│   ├── intro.md               # Getting Started (5-minute quickstart)
│   ├── authentication.md      # API keys + OAuth
│   ├── engines/
│   │   ├── overview.md        # Engine comparison table
│   │   ├── chromium.md        # Chromium/Puppeteer options
│   │   ├── weasyprint.md
│   │   ├── pagedjs.md
│   │   └── libreoffice.md
│   ├── api-reference/
│   │   └── index.mdx          # Embeds Redoc component
│   ├── sdks/
│   │   ├── nodejs.md
│   │   ├── python.md
│   │   └── go.md
│   ├── webhooks/
│   │   ├── overview.md
│   │   ├── payload-reference.md
│   │   └── security.md        # HMAC signature verification
│   ├── cli/
│   │   ├── installation.md
│   │   └── reference.md       # Auto-generated from cobra
│   ├── guides/
│   │   ├── invoice-generation.md
│   │   ├── report-generation.md
│   │   ├── bulk-conversion.md
│   │   └── ci-cd-integration.md
│   └── limits-and-quotas.md
├── blog/
│   └── 2024-01-15-launch.md
└── versioned_docs/
    └── version-1.0/           # Frozen on breaking API changes
```

**Engine comparison table (from `engines/overview.md`):**

| Feature | Chromium | WeasyPrint | Paged.js | LibreOffice |
|---------|----------|------------|----------|-------------|
| Input | HTML/CSS/JS | HTML/CSS | HTML/CSS | DOCX/ODT/XLS |
| CSS Support | Full (Chromium) | CSS3+Paged Media | CSS3+Paged Media | Limited |
| JavaScript | ✅ Full | ❌ None | ✅ Full | ❌ None |
| Speed | Fast (< 2s) | Medium (2–5s) | Slow (3–10s) | Medium (2–4s) |
| Fidelity | Screen-accurate | Print-accurate | Print-accurate | Native Office |
| Best for | Dashboards, web content | Reports, CSS-heavy | Books, magazines | Office docs |
| CSS Paged Media | Partial | ✅ Full | ✅ Full | ❌ |
| Math/SVG | ✅ | ✅ | ✅ | Limited |

**CLI reference auto-generation in Makefile:**

```makefile
docs-generate:
	# Generate CLI reference from cobra
	go run ./cmd/docforge docs --output ./docs/docs/cli/reference.md
	# Validate OpenAPI spec
	openapi-generator-cli validate -i api/openapi.yaml
	# Build docs site
	cd docs && npm run build
```

**Documentation CI/CD (`.github/workflows/docs.yml`):**

```yaml
name: Deploy Documentation
on:
  push:
    branches: [main]
    paths: ['docs/**', 'api/openapi.yaml']

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - name: Sync OpenAPI spec
        run: cp api/openapi.yaml docs/static/openapi.yaml
      - name: Generate CLI docs
        run: make docs-generate
      - name: Build Docusaurus
        run: cd docs && npm ci && npm run build
      - name: Deploy to Cloudflare Pages
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CF_API_TOKEN }}
          command: pages deploy docs/build --project-name=docforge-docs
```

---

## 8. Week-by-Week Execution Plan

### Week 25 — Foundation: BFF, Auth, Dashboard Skeleton

**Engineering Tasks:**
- Scaffold Next.js 14 app with App Router, TypeScript, Tailwind CSS
- Implement NextAuth.js with JWT session strategy (email/password + Google OAuth)
- Build BFF layer: session-aware proxy routes to API Gateway
- Implement dashboard layout: sidebar nav, top bar with user menu, responsive grid
- Set up TanStack Query with default config (stale time: 30s, retry: 2)
- Deploy dashboard to Vercel preview environment, point `app.docforge.io` DNS

**Deliverables:**
- Auth flows working: signup → email verification → login → protected routes
- Dashboard shell renders without data (skeleton loaders)
- BFF routes stubbed with mock data

**Quality Gate:** Authentication E2E test passes. Dashboard renders on mobile viewport (375px).

### Week 26 — Jobs UI + Real-Time Status

**Engineering Tasks:**
- Build job history table: paginated, sortable columns, status badges, row click to detail
- Job detail page: metadata card, error log display (syntax-highlighted), download button, retry button
- Implement WebSocket service in BFF: Redis pub/sub subscription, fan-out to browser clients
- `useJobStatusStream` hook: auto-updates TanStack Query cache on WS message
- Real-time status indicator: pulsing badge on job detail page for in-progress jobs
- WS reconnection logic: exponential backoff, max 5 reconnect attempts

**Database query for job list:**

```sql
SELECT
    j.id, j.status, j.engine, j.created_at, j.completed_at,
    j.error_message, j.output_size_bytes,
    EXTRACT(EPOCH FROM (j.completed_at - j.created_at)) AS duration_seconds
FROM conversion_jobs j
WHERE j.org_id = $1
  AND ($2::text IS NULL OR j.status = $2)
  AND ($3::timestamptz IS NULL OR j.created_at >= $3)
ORDER BY j.created_at DESC
LIMIT $4 OFFSET $5;
```

**Quality Gate:** Job status updates via WebSocket within 500ms of state change. Reconnect tested with simulated WS drop.

### Week 27 — API Keys, Usage Charts, Billing UI

**Engineering Tasks:**
- API key management page: create key modal (name + scopes), key list with masked display, last-used chip, revoke confirmation dialog
- Usage charts: Recharts or Tremor library, daily conversions line chart, engine breakdown donut chart, status breakdown bar chart
- Billing page: current plan card with usage gauge (conversions used / limit), upgrade CTA, Stripe Customer Portal integration (redirect to hosted portal for invoice history and payment method)
- Plan upgrade flow: select plan → Stripe Checkout session → webhook confirmation → plan updated

**Quality Gate:** Usage charts load from real API data. Stripe test mode payment completes and plan upgrades in database.

### Week 28 — Conversion Playground

**Engineering Tasks:**
- Integrate Monaco Editor (`@monaco-editor/react`): HTML mode, dark theme, line numbers
- Integrate PDF.js (`pdfjs-dist`): render Blob URL in canvas-based viewer
- Implement debounced auto-convert (800ms) — opt-in via toggle, off by default
- Engine/format selector dropdowns, options panel (page size, margins, JS toggle)
- Share button: calls `/api/bff/playground/share`, copies URL to clipboard with toast
- Load shared config from short code on mount
- Playground API rate limit: 30 requests/minute (unauthenticated), 300/minute (authenticated)
- Add playground link to marketing homepage with a "Try it without signing up" CTA

**Quality Gate:** Playground converts sample HTML to PDF in < 3 seconds on cold start. Shared URL loads correct config.

### Week 29 — CLI Tool (Go)

**Engineering Tasks:**
- Scaffold CLI project with cobra + viper
- Implement all commands: `convert`, `jobs list`, `jobs get`, `jobs retry`, `jobs download`, `config`, `keys`, `usage`, `version`
- HTTP client with retry (exponential backoff, 3 retries), timeout handling, error classification
- Progress polling: `progress.PollUntilComplete` — spinner + progress bar, polls every 2s with timeout
- Output formatters: table (default, colored), json, yaml
- Tab completion: `docforge completion bash|zsh|fish|powershell`
- Man page generation: `docforge man --output /usr/local/share/man/man1/`
- Configure goreleaser, set up GitHub Actions release workflow triggered on `git tag v*`
- Test distribution: Homebrew tap, deb package on Ubuntu, scoop on Windows

**CLI install quickstart (for docs):**

```bash
# macOS / Linux (Homebrew)
brew install docforge/tap/docforge

# Ubuntu / Debian
curl -fsSL https://packages.docforge.io/install.sh | sudo bash

# Windows (Scoop)
scoop bucket add docforge https://github.com/docforge/scoop-bucket
scoop install docforge

# Direct download (any platform)
curl -LO https://github.com/docforge/cli/releases/latest/download/docforge_linux_amd64.tar.gz
tar xzf docforge_linux_amd64.tar.gz && sudo mv docforge /usr/local/bin/

# Verify
docforge version
# docforge v1.0.0 (commit: abc123, built: 2024-01-15)
```

**Quality Gate:** All commands tested with `bats` (Bash Automated Testing System) integration tests against staging API. Binaries verified on all 5 target platforms.

### Week 30 — SDKs + API Reference Documentation

**Engineering Tasks:**
- Finalize and freeze OpenAPI 3.1 spec (all endpoints, schemas, error responses, examples)
- Run openapi-generator for TypeScript, Python, Go
- Apply hand-written patches: retry interceptors, streaming download methods, idiomatic error types, helper constructors
- Write integration tests for each SDK against staging API (pytest, Jest, Go test)
- Set up npm, PyPI, and Go module publishing in CI
- Build Docusaurus site: copy page structure, write getting-started guide, engine comparison, webhook guide
- Embed Redoc in API reference page (reads `static/openapi.yaml` at build time)
- Deploy docs to Cloudflare Pages, configure custom domain `docs.docforge.io`
- Write and run Algolia DocSearch crawler for full-text search across docs

**Quality Gate:** All three SDKs publish to their respective package registries. Docs site achieves Lighthouse performance score > 90. Algolia search returns results for "webhook" and "engine".

### Week 31 — Developer Onboarding Polish, Webhook UI, QA Sprint

**Engineering Tasks:**
- Webhook management UI: add endpoint form (URL + events + secret), webhook delivery log, test button (sends sample payload)
- Developer onboarding flow: post-signup guided tour (React Joyride), first API key creation prompt, "Try the playground" CTA on empty states
- Empty states: custom illustrations + action CTAs for jobs list (no jobs yet), keys page (no keys yet)
- Dashboard team management: invite by email, role assignment, pending invites list
- End-to-end developer onboarding test: new account → API key → first conversion via SDK → job appears in dashboard
- Load test dashboard: simulate 500 concurrent WS connections via k6 WebSocket script
- Accessibility audit: axe-core scan, keyboard navigation, ARIA labels on all interactive elements
- Documentation review: technical writer pass on all docs pages

---

## 9. Team Responsibilities

| Role | Responsibilities | Weeks Active |
|------|-----------------|-------------|
| Frontend Lead | Next.js architecture, component library, Playground | 25–31 |
| Frontend Engineer | Job UI, Usage Charts, Billing UI, Webhook UI | 26–31 |
| Backend Engineer (BFF) | BFF layer, WebSocket service, Playground API | 25–28 |
| CLI Engineer (Go) | CLI tool, goreleaser, distribution | 29–31 |
| SDK Engineer | OpenAPI spec finalization, SDK generation, SDK patches, tests | 30–31 |
| Technical Writer | Docusaurus site, guides, API reference copy, code examples | 29–31 |
| QA Engineer | E2E tests (Playwright), CLI tests (bats), SDK integration tests | 27–31 |
| DevOps | Vercel deploy, Cloudflare Pages, npm/PyPI/Go publish CI | 25, 30 |

---

## 10. Quality Gates Summary

| Gate | Metric | Target | Week |
|------|--------|--------|------|
| Auth | E2E login flow | 100% pass, < 2s | 25 |
| Job UI | WS status update latency | < 500ms p99 | 26 |
| Playground | Time-to-first-PDF | < 3s on cold start | 28 |
| CLI | Cross-platform binary test | All 5 platforms pass | 29 |
| SDK | Integration test coverage | > 80% endpoint coverage | 30 |
| Docs | Lighthouse performance | Score > 90 | 30 |
| Dashboard | Concurrent WS connections | 500 concurrent, < 1% error | 31 |
| Accessibility | axe-core scan | Zero critical violations | 31 |
| Onboarding | Time-to-first-conversion | < 5 minutes for new signup | 31 |

---

## 11. Risk Register & Mitigations

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| Monaco Editor bundle size (> 5MB) | High | Medium | Dynamic import with `next/dynamic`, code split per language |
| PDF.js cross-origin issues in playground | Medium | High | Serve PDFs from same origin via BFF proxy, not direct S3 URL |
| WebSocket connection storms on deploy | Medium | High | Stagger reconnect with jitter: `delay = min(30s, 2^attempt * random(0.5, 1.5))` |
| SDK auto-generation produces unidiomatic code | High | Medium | Maintain patch overlay directory; schedule 1-week manual review post-generation |
| Docs site falls out of sync with API | Medium | High | CI gate: OpenAPI spec change triggers docs rebuild + diff report posted as PR comment |
| CLI binary flagged by Windows Defender | Low | High | Code-sign Windows binary with EV certificate via DigiCert in goreleaser pipeline |

Stage 4 completes when every developer-facing surface — dashboard, CLI, SDKs, and documentation — is deployed to production, tested end-to-end, and a new developer can go from zero to successful PDF conversion in under 5 minutes using any integration path.

---

# Stage 5 — Production Hardening, Security & Compliance (Weeks 32–38)

---

## 1. Purpose & Goals

By Week 32, DocForge has a fully operational platform with all engines running, billing integrated, and customers onboarded. Stage 5 transforms DocForge from a "functional" system into a **production-grade, enterprise-hardened platform** capable of serving regulated enterprise customers, surviving infrastructure failures, and withstanding adversarial conditions. This stage is non-negotiable before pursuing SOC 2 Type II, signing enterprise MSAs with data processing addendums, or onboarding customers with SLA guarantees.

The mandate is threefold:

1. **Security Hardening** — Eliminate attack surface, enforce zero-trust network policies, validate container isolation, rotate all secrets, and pass external penetration testing.
2. **Resilience Engineering** — Prove the system survives partial failures through controlled chaos, validate recovery procedures with runbooks, and establish on-call infrastructure.
3. **Performance Certification** — Prove through empirical load testing that the platform meets its stated SLA targets (P99 < 30s for sync, 99.9% uptime, queue processing < 2min at 10K concurrent).

**Weekly Goals:**
- **Week 32:** Security audit baseline, dependency scanning pipeline, secrets rotation automation
- **Week 33:** gVisor full enforcement, seccomp profiles, NetworkPolicy deployment
- **Week 34:** SOC 2 Type I evidence collection, GDPR data flows, DPA templates
- **Week 35:** Performance profiling, query optimization, PgBouncer tuning, CDN setup
- **Week 36:** Chaos engineering experiments (all 8 failure scenarios)
- **Week 37:** Load testing campaign (sustained, burst, soak), backup DR validation
- **Week 38:** Penetration test execution, findings remediation, quality gates sign-off

---

## 2. System Architecture at Stage 5

### Full Production Topology with Security Layers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          INTERNET / PUBLIC ZONE                              │
│                                                                               │
│   Customers ──► CloudFlare (WAF + DDoS + CDN) ──► NLB (TLS 1.3 termination) │
└─────────────────────────────┬───────────────────────────────────────────────┘
                              │ TLS 1.3 (terminated at Kong)
┌─────────────────────────────▼───────────────────────────────────────────────┐
│                              DMZ ZONE (docforge-system ns)                    │
│                                                                               │
│   ┌────────────────────┐    ┌──────────────────┐    ┌──────────────────────┐ │
│   │   Kong API Gateway │    │   Auth Service   │    │  Webhook Service     │ │
│   │   (mTLS upstream)  │◄──►│   (JWT + OAuth)  │    │  (outbound only)     │ │
│   │   Rate limiting    │    │   mTLS enforced  │    │  mTLS enforced       │ │
│   │   WAF rules        │    └──────────────────┘    └──────────────────────┘ │
│   │   OPA policies     │                                                       │
│   └──────────┬─────────┘                                                      │
│              │ mTLS (Linkerd service mesh)                                     │
└──────────────┼─────────────────────────────────────────────────────────────-─┘
               │
┌──────────────▼──────────────────────────────────────────────────────────────┐
│                         PRIVATE ZONE — ORCHESTRATION                         │
│                         (docforge-workers ns)                                 │
│                                                                               │
│   ┌─────────────────────┐     ┌──────────────────────────────────────────┐   │
│   │  Conversion         │     │            Engine Workers                │   │
│   │  Orchestrator       │────►│  ┌─────────────┐  ┌──────────────────┐  │   │
│   │  (RabbitMQ pub)     │     │  │  Chromium   │  │   WeasyPrint     │  │   │
│   └─────────────────────┘     │  │  (gVisor)   │  │   (gVisor)       │  │   │
│                                │  │  seccomp    │  │   seccomp        │  │   │
│   ┌─────────────────────┐     │  └─────────────┘  └──────────────────┘  │   │
│   │  Engine Manager     │     │  ┌─────────────┐  ┌──────────────────┐  │   │
│   │  (health + routing) │     │  │  Paged.js   │  │  LibreOffice     │  │   │
│   └─────────────────────┘     │  │  (gVisor)   │  │  (gVisor)        │  │   │
│                                │  └─────────────┘  └──────────────────┘  │   │
│                                └──────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────┘
               │ mTLS only
┌──────────────▼──────────────────────────────────────────────────────────────┐
│                         PRIVATE ZONE — DATA LAYER                            │
│                         (docforge-data ns)                                    │
│                                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  ┌──────────────┐  │
│  │ PostgreSQL   │  │ PgBouncer    │  │  Redis Cluster  │  │  RabbitMQ    │  │
│  │ Primary      │  │ (pooler)     │  │  (3-node)       │  │  (quorum)    │  │
│  │ + 2 Replicas │  │ TLS enforced │  │  TLS + AUTH     │  │  TLS + SASL  │  │
│  └──────┬───────┘  └──────────────┘  └─────────────────┘  └──────────────┘  │
│         │ WAL archiving                                                        │
│  ┌──────▼───────┐  ┌──────────────────────────────────────────────────────┐  │
│  │  pgBackRest  │  │  S3 Primary (us-east-1) ──CRR──► S3 Replica (us-west-2)│ │
│  │  (cont. WAL) │  └──────────────────────────────────────────────────────┘  │
│  └──────────────┘                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────────────────────┐
│                      MONITORING / OBSERVABILITY (docforge-monitoring ns)      │
│  Prometheus | Grafana | Jaeger | ELK Stack | Falco (runtime security)         │
│  PagerDuty integration | Alertmanager | OpsGenie escalation chains            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Network Policy Map

| Source Service | Allowed Destinations | Blocked |
|---|---|---|
| kong-api-gateway | auth-service, orchestrator, billing-service | workers, data layer directly |
| auth-service | postgresql (via pgbouncer), redis | workers, s3 directly |
| orchestrator | rabbitmq, engine-manager, storage-service | auth-service internals |
| worker-* | s3 (via storage-service), rabbitmq | internet, other workers |
| webhook-service | internet egress (port 443 only) | internal data layer |
| billing-service | postgresql, stripe API (egress) | workers, storage |
| monitoring | all namespaces (read-only scrape) | write paths |

---

## 3. Security Hardening (Week 32)

### 3.1 Dependency & Container Vulnerability Scanning

Integrate Snyk and Trivy into CI/CD as mandatory quality gates:

```yaml
# .github/workflows/security-scan.yml
name: Security Scanning Pipeline
on:
  push:
    branches: [main, release/*]
  pull_request:
    branches: [main]

jobs:
  snyk-code-scan:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - name: Snyk Open Source Scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high --fail-on=upgradable
      - name: Snyk Container Scan
        uses: snyk/actions/docker@master
        with:
          image: docforge/worker-chromium:${{ github.sha }}
          args: --severity-threshold=critical

  trivy-scan:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t docforge/worker-chromium:test .
      - name: Trivy vulnerability scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'docforge/worker-chromium:test'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  grype-sbom:
    runs-on: ubuntu-22.04
    steps:
      - name: Generate SBOM with Syft
        run: |
          curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin
          syft docforge/worker-chromium:test -o spdx-json > sbom.spdx.json
      - name: Scan SBOM with Grype
        run: |
          curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin
          grype sbom:./sbom.spdx.json --fail-on critical
```

### 3.2 Secrets Rotation Automation with External Secrets Operator

```bash
# Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets \
  external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace \
  --set installCRDs=true
```

```yaml
# secrets-rotation/database-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: postgres-credentials
  namespace: docforge-data
spec:
  refreshInterval: 24h  # Auto-rotate every 24 hours
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: postgres-credentials
    creationPolicy: Owner
    template:
      engineVersion: v2
      data:
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password }}@pgbouncer:5432/docforge"
        PGPASSWORD: "{{ .password }}"
  data:
    - secretKey: username
      remoteRef:
        key: docforge/database
        property: username
    - secretKey: password
      remoteRef:
        key: docforge/database
        property: password
        version: AWSCURRENT
---
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "https://vault.docforge.internal:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "docforge-secrets-reader"
          serviceAccountRef:
            name: external-secrets-sa
```

### 3.3 Kubernetes NetworkPolicy Enforcement

```yaml
# network-policies/api-gateway-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: kong-api-gateway
  namespace: docforge-system
spec:
  podSelector:
    matchLabels:
      app: kong-api-gateway
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from: []  # Allow from anywhere (public-facing)
      ports:
        - protocol: TCP
          port: 8443  # HTTPS only
        - protocol: TCP
          port: 8444  # Admin API (restrict further via RBAC)
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: auth-service
      ports:
        - protocol: TCP
          port: 8080
    - to:
        - podSelector:
            matchLabels:
              app: orchestrator
      ports:
        - protocol: TCP
          port: 8080
    - to:
        - podSelector:
            matchLabels:
              app: billing-service
      ports:
        - protocol: TCP
          port: 8080
    - to:  # DNS resolution
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
---
# network-policies/worker-isolation-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: worker-isolation
  namespace: docforge-workers
spec:
  podSelector:
    matchLabels:
      role: engine-worker
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: engine-manager
          namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: docforge-workers
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:  # RabbitMQ only
        - podSelector:
            matchLabels:
              app: rabbitmq
          namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: docforge-data
      ports:
        - protocol: TCP
          port: 5671  # AMQPS
    - to:  # Storage service only (no direct S3)
        - podSelector:
            matchLabels:
              app: storage-service
          namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: docforge-system
      ports:
        - protocol: TCP
          port: 8080
    - to:  # DNS
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
    # NO internet egress — workers cannot call external URLs
---
# network-policies/data-layer-lockdown.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-lockdown
  namespace: docforge-data
spec:
  podSelector:
    matchLabels:
      app: postgresql
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: pgbouncer
          namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: docforge-data
      ports:
        - protocol: TCP
          port: 5432
    - from:  # Monitoring scrape
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: docforge-monitoring
      ports:
        - protocol: TCP
          port: 9187  # postgres_exporter
  egress: []  # No egress from postgres pods
```

---

## 4. gVisor Full Enforcement (Week 33)

### 4.1 gVisor Runtime Configuration

```bash
# Install gVisor on all worker nodes
curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" \
  | tee /etc/apt/sources.list.d/gvisor.list
apt-get update && apt-get install -y runsc

# Configure containerd to use gVisor
cat > /etc/containerd/config.toml <<EOF
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc.options]
    TypeUrl = "io.containerd.runsc.v1.options"
EOF
systemctl restart containerd

# Register RuntimeClass in Kubernetes
kubectl apply -f - <<EOF
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
scheduling:
  nodeSelector:
    sandbox: gvisor
overhead:
  podFixed:
    memory: "150Mi"
    cpu: "250m"
EOF
```

### 4.2 Worker Pod Spec with gVisor + seccomp

```yaml
# workers/chromium-worker-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker-chromium
  namespace: docforge-workers
spec:
  replicas: 5
  selector:
    matchLabels:
      app: worker-chromium
      role: engine-worker
  template:
    metadata:
      labels:
        app: worker-chromium
        role: engine-worker
      annotations:
        seccomp.security.alpha.kubernetes.io/pod: runtime/default
    spec:
      runtimeClassName: gvisor  # gVisor enforcement
      serviceAccountName: worker-chromium-sa
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: Localhost
          localhostProfile: profiles/chromium-worker.json
        sysctls:
          - name: net.ipv4.ip_unprivileged_port_start
            value: "1024"
      containers:
        - name: chromium-worker
          image: docforge/worker-chromium:1.8.0
          imagePullPolicy: Always
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            privileged: false
            capabilities:
              drop:
                - ALL
              add:
                - NET_BIND_SERVICE  # Only if needed
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "2000m"
              memory: "3Gi"
              ephemeral-storage: "5Gi"  # Disk limit
          volumeMounts:
            - name: tmp-dir
              mountPath: /tmp
            - name: work-dir
              mountPath: /var/worker/scratch
          env:
            - name: WORKER_CONCURRENCY
              value: "3"
            - name: MAX_CONVERSION_TIME_SEC
              value: "60"
            - name: RABBITMQ_URL
              valueFrom:
                secretKeyRef:
                  name: rabbitmq-credentials
                  key: url
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
      volumes:
        - name: tmp-dir
          emptyDir:
            sizeLimit: 2Gi
        - name: work-dir
          emptyDir:
            sizeLimit: 3Gi
      nodeSelector:
        sandbox: gvisor
        docforge/worker-class: chromium
      tolerations:
        - key: sandbox
          operator: Equal
          value: gvisor
          effect: NoSchedule
```

### 4.3 Seccomp Profile for Chromium Worker

```json
// profiles/chromium-worker.json — deployed to /var/lib/kubelet/seccomp/profiles/
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": [
        "read", "write", "open", "close", "stat", "fstat", "lstat",
        "poll", "lseek", "mmap", "mprotect", "munmap", "brk",
        "rt_sigaction", "rt_sigprocmask", "rt_sigreturn", "ioctl",
        "pread64", "pwrite64", "readv", "writev", "access", "pipe",
        "select", "sched_yield", "mremap", "msync", "mincore", "madvise",
        "dup", "dup2", "pause", "nanosleep", "getitimer", "alarm",
        "setitimer", "getpid", "sendfile", "socket", "connect", "accept",
        "sendto", "recvfrom", "sendmsg", "recvmsg", "shutdown", "bind",
        "listen", "getsockname", "getpeername", "socketpair", "setsockopt",
        "getsockopt", "clone", "fork", "vfork", "execve", "exit", "wait4",
        "kill", "uname", "fcntl", "flock", "fsync", "fdatasync",
        "truncate", "ftruncate", "getdents", "getcwd", "chdir", "fchdir",
        "rename", "mkdir", "rmdir", "creat", "link", "unlink", "symlink",
        "readlink", "chmod", "fchmod", "chown", "fchown", "lchown",
        "umask", "gettimeofday", "getrlimit", "getrusage", "sysinfo",
        "times", "ptrace", "getuid", "syslog", "getgid", "setuid",
        "setgid", "geteuid", "getegid", "setpgid", "getppid", "getpgrp",
        "setsid", "setreuid", "setregid", "getgroups", "setgroups",
        "setresuid", "getresuid", "setresgid", "getresgid", "getpgid",
        "setfsuid", "setfsgid", "getsid", "capget", "capset",
        "rt_sigpending", "rt_sigtimedwait", "rt_sigqueueinfo",
        "rt_sigsuspend", "sigaltstack", "utime", "mknod", "uselib",
        "personality", "ustat", "statfs", "fstatfs", "sysfs", "getpriority",
        "setpriority", "sched_setparam", "sched_getparam", "sched_setscheduler",
        "sched_getscheduler", "sched_get_priority_max", "sched_get_priority_min",
        "sched_rr_get_interval", "mlock", "munlock", "mlockall", "munlockall",
        "vhangup", "pivot_root", "prctl", "arch_prctl", "adjtimex",
        "setrlimit", "chroot", "sync", "acct", "mount", "umount2",
        "swapon", "swapoff", "reboot", "sethostname", "setdomainname",
        "gettid", "readahead", "setxattr", "lsetxattr", "fsetxattr",
        "getxattr", "lgetxattr", "fgetxattr", "listxattr", "llistxattr",
        "flistxattr", "removexattr", "lremovexattr", "fremovexattr",
        "tkill", "futex", "sched_setaffinity", "sched_getaffinity",
        "set_thread_area", "get_thread_area", "io_setup", "io_destroy",
        "io_getevents", "io_submit", "io_cancel", "epoll_create", "epoll_ctl",
        "epoll_wait", "remap_file_pages", "set_tid_address", "restart_syscall",
        "semtimedop", "fadvise64", "timer_create", "timer_settime",
        "timer_gettime", "timer_getoverrun", "timer_delete", "clock_settime",
        "clock_gettime", "clock_getres", "clock_nanosleep", "exit_group",
        "epoll_wait", "epoll_ctl", "tgkill", "utimes", "openat",
        "mkdirat", "mknodat", "fchownat", "futimesat", "newfstatat",
        "unlinkat", "renameat", "linkat", "symlinkat", "readlinkat",
        "fchmodat", "faccessat", "pselect6", "ppoll", "unshare",
        "splice", "tee", "vmsplice", "move_pages", "utimensat",
        "epoll_pwait", "signalfd", "timerfd_create", "eventfd",
        "fallocate", "timerfd_settime", "timerfd_gettime", "accept4",
        "signalfd4", "eventfd2", "epoll_create1", "dup3", "pipe2",
        "inotify_init1", "preadv", "pwritev", "perf_event_open",
        "recvmmsg", "fanotify_init", "fanotify_mark", "prlimit64",
        "sendmmsg", "getrandom", "memfd_create", "execveat",
        "copy_file_range", "preadv2", "pwritev2", "statx"
      ],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["ptrace", "process_vm_readv", "process_vm_writev"],
      "action": "SCMP_ACT_ERRNO",
      "errnoRet": 1
    }
  ]
}
```

---

## 5. SOC 2 Type I & GDPR Compliance (Week 34)

### 5.1 SOC 2 Type I Evidence Collection

SOC 2 Type I assesses controls at a point in time. Map trust service criteria to DocForge controls:

| Trust Criteria | Control | Evidence Artifact | Owner |
|---|---|---|---|
| CC6.1 Logical Access | RBAC + JWT + MFA | IAM policy exports, OAuth logs | Auth Team |
| CC6.2 User Authentication | API key rotation, OAuth scopes | API key audit logs | Platform |
| CC6.3 Network Access | NetworkPolicy YAMLs, VPC config | Network topology diagram | Infra |
| CC6.6 Threat Detection | Falco alerts, WAF rules | Falco rule configs, alert history | SecOps |
| CC7.1 Monitoring | Prometheus + Grafana dashboards | Dashboard screenshots, alert rules | Ops |
| CC7.2 Incident Response | Runbooks, PagerDuty config | Runbook docs, on-call schedule | Ops |
| A1.1 Availability | SLA metrics, uptime reports | Uptime dashboards (30-day) | Platform |
| C1.1 Confidentiality | Encryption at rest/transit | KMS config, TLS cert inventory | SecOps |
| P1.1 Privacy | GDPR data map, DPA | Data flow diagram, DPA template | Legal/Eng |

### 5.2 GDPR Data Handling Implementation

```sql
-- Right to Deletion Implementation
-- migrations/0042_gdpr_deletion.sql

CREATE TABLE deletion_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    requested_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    scheduled_deletion_at TIMESTAMPTZ NOT NULL DEFAULT NOW() + INTERVAL '30 days',
    completed_at TIMESTAMPTZ,
    status VARCHAR(20) NOT NULL DEFAULT 'pending' 
        CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
    deletion_scope JSONB NOT NULL DEFAULT '{"conversions": true, "files": true, "billing": false}',
    audit_trail JSONB DEFAULT '[]'
);

CREATE INDEX idx_deletion_requests_scheduled ON deletion_requests(scheduled_deletion_at) 
    WHERE completed_at IS NULL;

-- Anonymization function (GDPR Article 17)
CREATE OR REPLACE FUNCTION anonymize_user_data(p_user_id UUID) RETURNS void AS $$
DECLARE
    anon_email TEXT := 'deleted-' || p_user_id::TEXT || '@anonymized.docforge.io';
BEGIN
    -- Anonymize user record
    UPDATE users SET
        email = anon_email,
        name = 'Deleted User',
        company = NULL,
        phone = NULL,
        metadata = '{"gdpr_deleted": true}',
        deleted_at = NOW()
    WHERE id = p_user_id;
    
    -- Anonymize conversion records (keep for audit, remove PII)
    UPDATE conversions SET
        source_url = NULL,
        webhook_url = NULL,
        client_metadata = '{}'
    WHERE user_id = p_user_id;
    
    -- Schedule S3 file deletion via storage service
    INSERT INTO file_deletion_queue (user_id, queued_at)
    VALUES (p_user_id, NOW());
    
    -- Log audit event
    INSERT INTO audit_log (event_type, subject_id, performed_by, details)
    VALUES ('gdpr_deletion_completed', p_user_id, 'system', 
            jsonb_build_object('anonymized_at', NOW()));
END;
$$ LANGUAGE plpgsql;

-- Data Export (GDPR Article 20 - Data Portability)
CREATE OR REPLACE FUNCTION export_user_data(p_user_id UUID) RETURNS JSONB AS $$
DECLARE
    result JSONB;
BEGIN
    SELECT jsonb_build_object(
        'user', (SELECT row_to_json(u) FROM users u WHERE id = p_user_id),
        'conversions', (
            SELECT json_agg(jsonb_build_object(
                'id', c.id,
                'created_at', c.created_at,
                'source_format', c.source_format,
                'target_format', c.target_format,
                'status', c.status,
                'engine_used', c.engine_used
            ))
            FROM conversions c WHERE c.user_id = p_user_id
        ),
        'api_keys', (
            SELECT json_agg(jsonb_build_object(
                'key_prefix', LEFT(ak.key_hash, 8),
                'created_at', ak.created_at,
                'last_used_at', ak.last_used_at
            ))
            FROM api_keys ak WHERE ak.user_id = p_user_id
        ),
        'exported_at', NOW()
    ) INTO result;
    RETURN result;
END;
$$ LANGUAGE plpgsql;
```

---

## 6. Performance Optimization (Week 35)

### 6.1 PgBouncer Tuning

```ini
# pgbouncer/pgbouncer.ini — Production Tuned Configuration
[databases]
docforge = host=postgresql-primary port=5432 dbname=docforge \
           pool_size=50 reserve_pool=10 max_db_connections=200
docforge_ro = host=postgresql-replica-1 port=5432 dbname=docforge \
              pool_size=30 reserve_pool=5

[pgbouncer]
# Connection pooling mode — transaction is optimal for stateless services
pool_mode = transaction

# Maximum connections PgBouncer will accept from clients
max_client_conn = 2000

# Default pool size per database+user pair
default_pool_size = 50

# Reserve pool for connection spikes
reserve_pool_size = 20
reserve_pool_timeout = 3.0

# Timeout settings
server_connect_timeout = 5
server_login_retry = 0.1
client_login_timeout = 10
query_timeout = 60
query_wait_timeout = 120

# Server lifetime management
server_lifetime = 3600
server_idle_timeout = 600
server_round_robin = 1

# Authentication
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

# TLS enforcement
client_tls_sslmode = require
client_tls_cert_file = /certs/server.crt
client_tls_key_file = /certs/server.key
client_tls_ca_file = /certs/ca.crt
server_tls_sslmode = require
server_tls_ca_file = /certs/ca.crt

# Logging
log_connections = 0
log_disconnections = 0
log_pooler_errors = 1
stats_period = 60

# Admin interface
admin_users = pgbouncer_admin
stats_users = monitoring

listen_port = 5432
listen_addr = 0.0.0.0
```

### 6.2 Critical Query Optimization

```sql
-- Run EXPLAIN ANALYZE on top 5 slow queries identified via pg_stat_statements
-- Query 1: Conversion status polling (hot path)
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT id, status, output_url, error_message, created_at, completed_at
FROM conversions
WHERE user_id = $1 AND id = $2;

-- Index already exists, but add covering index to avoid heap fetch
CREATE INDEX CONCURRENTLY idx_conversions_user_status_covering
ON conversions (user_id, id)
INCLUDE (status, output_url, error_message, created_at, completed_at);

-- Query 2: Worker job polling from queue (hot path)
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, payload, priority, created_at
FROM conversion_jobs
WHERE status = 'pending' AND engine_type = $1
ORDER BY priority DESC, created_at ASC
LIMIT 10
FOR UPDATE SKIP LOCKED;  -- Critical: avoid lock contention

-- Add partial index on pending jobs only
CREATE INDEX CONCURRENTLY idx_jobs_pending_engine
ON conversion_jobs (engine_type, priority DESC, created_at ASC)
WHERE status = 'pending';

-- Query 3: Billing usage aggregation
EXPLAIN (ANALYZE, BUFFERS)
SELECT DATE_TRUNC('month', created_at) as month,
       COUNT(*) as total_conversions,
       SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) as successful
FROM conversions
WHERE user_id = $1 
  AND created_at >= DATE_TRUNC('month', NOW())
GROUP BY 1;

-- Add BRIN index for time-series data (created_at is naturally ordered)
CREATE INDEX CONCURRENTLY idx_conversions_created_brin
ON conversions USING BRIN (created_at) WITH (pages_per_range = 128);

-- Materialized view for monthly billing aggregates
CREATE MATERIALIZED VIEW monthly_usage_summary AS
SELECT 
    user_id,
    DATE_TRUNC('month', created_at) as month,
    COUNT(*) as total_conversions,
    SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) as successful_conversions
FROM conversions
GROUP BY user_id, DATE_TRUNC('month', created_at)
WITH DATA;

CREATE UNIQUE INDEX ON monthly_usage_summary (user_id, month);
-- Refresh hourly via pg_cron
SELECT cron.schedule('refresh-usage-summary', '0 * * * *', 
    'REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_usage_summary');
```

### 6.3 Redis Pipeline Batching

```typescript
// src/cache/redis-pipeline-client.ts
import { Redis } from 'ioredis';

export class PipelinedRedisClient {
  private client: Redis;
  private pipeline: ReturnType<Redis['pipeline']> | null = null;
  private pipelineOps: number = 0;
  private readonly MAX_PIPELINE_OPS = 100;
  private flushTimer: NodeJS.Timeout | null = null;

  async batchGetConversionStatuses(ids: string[]): Promise<Map<string, string>> {
    const pipeline = this.client.pipeline();
    
    for (const id of ids) {
      pipeline.get(`conversion:status:${id}`);
    }
    
    const results = await pipeline.exec();
    const statusMap = new Map<string, string>();
    
    results?.forEach(([err, value], index) => {
      if (!err && value) {
        statusMap.set(ids[index], value as string);
      }
    });
    
    return statusMap;
  }

  // Rate limit check using Lua script (atomic)
  async checkRateLimit(userId: string, limit: number, windowSeconds: number): Promise<{
    allowed: boolean;
    remaining: number;
    resetAt: number;
  }> {
    const script = `
      local key = KEYS[1]
      local limit = tonumber(ARGV[1])
      local window = tonumber(ARGV[2])
      local now = tonumber(ARGV[3])
      
      redis.call('ZREMRANGEBYSCORE', key, 0, now - window * 1000)
      local count = redis.call('ZCARD', key)
      
      if count < limit then
        redis.call('ZADD', key, now, now)
        redis.call('PEXPIRE', key, window * 1000)
        return {1, limit - count - 1, now + window * 1000}
      else
        local oldest = redis.call('ZRANGE', key, 0, 0, 'WITHSCORES')
        local reset = oldest[2] + window * 1000
        return {0, 0, reset}
      end
    `;
    
    const now = Date.now();
    const result = await this.client.eval(
      script, 1, 
      `ratelimit:${userId}`,
      limit, windowSeconds, now
    ) as [number, number, number];
    
    return {
      allowed: result[0] === 1,
      remaining: result[1],
      resetAt: result[2]
    };
  }
}
```

---

## 7. Chaos Engineering (Week 36)

### 7.1 LitmusChaos Experiments

```bash
# Install LitmusChaos
helm repo add litmuschaos https://litmuschaos.github.io/litmus-helm/
helm install chaos litmuschaos/litmus \
  --namespace litmus \
  --create-namespace \
  --set portal.frontend.service.type=ClusterIP
```

```yaml
# chaos/worker-pod-kill.yaml — Experiment 1: Worker crashes
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosExperiment
metadata:
  name: worker-pod-kill
  namespace: docforge-workers
spec:
  definition:
    scope: Namespaced
    permissions:
      - apiGroups: [""]
        resources: ["pods"]
        verbs: ["create", "delete", "get", "list", "patch"]
    args:
      - -c
      - ./experiments -name pod-delete
    image: litmuschaos/go-runner:3.0.0
    imagePullPolicy: Always
    command: ["/bin/bash"]
    env:
      - name: TOTAL_CHAOS_DURATION
        value: '60'  # 60 seconds
      - name: CHAOS_INTERVAL
        value: '10'  # Kill every 10s
      - name: FORCE
        value: 'false'
      - name: TARGET_PODS
        value: ''
      - name: PODS_AFFECTED_PERC
        value: '50'  # Kill 50% of workers
      - name: RAMP_TIME
        value: '0'
    labels:
      name: pod-delete
      app.kubernetes.io/part-of: litmus
---
# chaos/rabbitmq-network-partition.yaml — Experiment 2: Queue broker failure
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: rabbitmq-network-chaos
  namespace: docforge-data
spec:
  appinfo:
    appns: docforge-data
    applabel: app=rabbitmq
    appkind: statefulset
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-network-partition
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '120'
            - name: NETWORK_INTERFACE
              value: 'eth0'
            - name: DESTINATION_IPS
              value: ''  # Block all
            - name: DESTINATION_HOSTS
              value: 'orchestrator.docforge-workers'
            - name: POLICY_TYPES
              value: ingress-egress
            - name: CHAOS_KILL_COMMAND
              value: 'iptables -F && iptables -X'
---
# chaos/postgres-failover.yaml — Experiment 3: Database failover
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: postgres-primary-kill
  namespace: docforge-data
spec:
  appinfo:
    appns: docforge-data
    applabel: app=postgresql,role=primary
    appkind: pod
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '30'
            - name: FORCE
              value: 'true'
            # Patroni should elect new primary within 30s
            # RTO target: < 45s including connection re-establishment
---
# chaos/s3-latency-injection.yaml — Experiment 4: Storage degradation
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: storage-service-latency
  namespace: docforge-system
spec:
  appinfo:
    appns: docforge-system
    applabel: app=storage-service
    appkind: deployment
  experiments:
    - name: pod-network-latency
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '120'
            - name: NETWORK_LATENCY
              value: '3000'  # 3000ms latency on storage calls
            - name: JITTER
              value: '500'
            - name: CONTAINER_RUNTIME
              value: containerd
            - name: SOCKET_PATH
              value: /run/containerd/containerd.sock
```

### 7.2 Chaos Experiment Matrix & Acceptance Criteria

| Experiment | Duration | Success Criteria | RTO Target |
|---|---|---|---|
| Worker pod kill (50%) | 60s | Queue processes, no job loss, HPA scales | < 30s |
| RabbitMQ broker failure | 120s | Orchestrator reconnects, quorum resumes | < 45s |
| PostgreSQL primary kill | 30s | Patroni promotes replica, services reconnect | < 45s |
| Redis cluster node failure | 60s | Redis cluster re-slots, no auth failures | < 20s |
| S3 latency injection 3s | 120s | Requests queue, circuit breaker opens, error rate < 5% | N/A |
| Network partition (data zone) | 90s | Services degrade gracefully, retry succeeds post-heal | < 60s |
| CPU stress (worker nodes 95%) | 120s | HPA adds nodes, latency increases but no errors | < 120s |
| Memory pressure (OOM workers) | 60s | OOM killed containers restart, jobs requeued | < 15s |

---

## 8. Load Testing Campaign (Week 37)

### 8.1 k6 Load Test Script

```javascript
// loadtests/conversion-load-test.js
import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { Rate, Trend, Counter } from 'k6/metrics';
import { uuidv4 } from 'https://jslib.k6.io/k6-utils/1.4.0/index.js';

// Custom metrics
const conversionSuccessRate = new Rate('conversion_success_rate');
const conversionDuration = new Trend('conversion_duration_ms', true);
const conversionErrors = new Counter('conversion_errors');
const queueDepth = new Trend('queue_depth_at_submission');

export const options = {
  scenarios: {
    // Scenario 1: Sustained load — 10K concurrent conversions
    sustained_load: {
      executor: 'constant-vus',
      vus: 500,
      duration: '30m',
      tags: { scenario: 'sustained' },
    },
    // Scenario 2: Burst spike to 50K
    burst_spike: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 2500 },   // Ramp up aggressively
        { duration: '5m', target: 2500 },   // Hold spike
        { duration: '3m', target: 100 },    // Recover
      ],
      startTime: '35m',  // After sustained test
      tags: { scenario: 'burst' },
    },
    // Scenario 3: Soak test — 24h continuous
    soak_test: {
      executor: 'constant-vus',
      vus: 100,
      duration: '24h',
      startTime: '45m',  // Overlapping with analysis
      tags: { scenario: 'soak' },
    },
  },
  thresholds: {
    'http_req_duration{scenario:sustained}': ['p(95)<5000', 'p(99)<30000'],
    'http_req_duration{scenario:burst}': ['p(95)<10000', 'p(99)<60000'],
    'conversion_success_rate': ['rate>0.995'],  // 99.5% success
    'http_req_failed': ['rate<0.01'],           // < 1% HTTP failures
    'conversion_duration_ms': ['p(99)<120000'], // Async: P99 < 2min
  },
};

const BASE_URL = __ENV.BASE_URL || 'https://api.docforge.io';
const API_KEY = __ENV.API_KEY;

// Test HTML payloads of varying complexity
const payloads = [
  { name: 'simple', html: '<html><body><h1>Hello World</h1><p>Simple document.</p></body></html>' },
  { name: 'medium', html: generateMediumHTML() },
  { name: 'complex', html: generateComplexHTML() },
];

export default function () {
  const payload = payloads[Math.floor(Math.random() * payloads.length)];
  const correlationId = uuidv4();
  
  group('async_conversion_flow', () => {
    // Step 1: Submit conversion
    const submitRes = http.post(
      `${BASE_URL}/v1/conversions`,
      JSON.stringify({
        source_format: 'html',
        target_format: 'pdf',
        content: payload.html,
        options: {
          engine: 'chromium',
          page_size: 'A4',
          margin: { top: '20mm', bottom: '20mm', left: '15mm', right: '15mm' },
        },
        webhook_url: `https://webhook-receiver.loadtest.internal/callbacks/${correlationId}`,
      }),
      {
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${API_KEY}`,
          'X-Correlation-ID': correlationId,
        },
        tags: { endpoint: 'submit', payload_size: payload.name },
      }
    );

    const submitOk = check(submitRes, {
      'submit: status is 202': (r) => r.status === 202,
      'submit: has conversion_id': (r) => r.json('id') !== undefined,
      'submit: response < 500ms': (r) => r.timings.duration < 500,
    });

    if (!submitOk) {
      conversionErrors.add(1);
      return;
    }

    const conversionId = submitRes.json('id');
    
    // Step 2: Poll for completion (simulate realistic polling behavior)
    const startTime = Date.now();
    let completed = false;
    let pollAttempts = 0;
    const maxPollAttempts = 24;  // 24 * 5s = 120s max wait
    
    while (!completed && pollAttempts < maxPollAttempts) {
      sleep(5);  // Poll every 5 seconds
      pollAttempts++;
      
      const pollRes = http.get(
        `${BASE_URL}/v1/conversions/${conversionId}`,
        {
          headers: {
            'Authorization': `Bearer ${API_KEY}`,
          },
          tags: { endpoint: 'poll' },
        }
      );
      
      check(pollRes, {
        'poll: status is 200': (r) => r.status === 200,
      });
      
      const status = pollRes.json('status');
      if (status === 'completed') {
        completed = true;
        const duration = Date.now() - startTime;
        conversionDuration.add(duration);
        conversionSuccessRate.add(true);
        
        // Step 3: Validate output URL accessible
        const outputUrl = pollRes.json('output_url');
        if (outputUrl) {
          const downloadRes = http.get(outputUrl, {
            tags: { endpoint: 'download' },
          });
          check(downloadRes, {
            'download: status is 200': (r) => r.status === 200,
            'download: content-type is pdf': (r) => 
              r.headers['Content-Type']?.includes('application/pdf'),
          });
        }
      } else if (status === 'failed') {
        conversionSuccessRate.add(false);
        conversionErrors.add(1);
        completed = true;
      }
    }
    
    if (!completed) {
      conversionSuccessRate.add(false);
      conversionErrors.add(1);
    }
  });
}

function generateMediumHTML() {
  const rows = Array.from({length: 50}, (_, i) => 
    `<tr><td>Row ${i+1}</td><td>Data ${Math.random().toFixed(4)}</td><td>Value ${i*100}</td></tr>`
  ).join('');
  return `<html><head><style>table{border-collapse:collapse;width:100%}td,th{border:1px solid #ddd;padding:8px}</style></head><body><h1>Report</h1><table><thead><tr><th>Item</th><th>Metric</th><th>Value</th></tr></thead><tbody>${rows}</tbody></table></body></html>`;
}

function generateComplexHTML() {
  // ~50KB HTML with images, CSS, nested tables
  return `<html><head><style>body{font-family:Arial;margin:20px}/* complex CSS */</style></head><body>${generateMediumHTML().repeat(5)}</body></html>`;
}
```

### 8.2 Load Test Execution Commands

```bash
# Run sustained load test against staging (pre-prod validation)
k6 run \
  --env BASE_URL=https://api.staging.docforge.io \
  --env API_KEY=$(vault read -field=value secret/docforge/loadtest-api-key) \
  --out json=results/sustained-$(date +%Y%m%d-%H%M%S).json \
  --out influxdb=http://influxdb:8086/k6 \
  loadtests/conversion-load-test.js

# Soak test only
k6 run \
  --scenario soak_test \
  --env BASE_URL=https://api.staging.docforge.io \
  --env API_KEY=$API_KEY \
  --out csv=results/soak-test-24h.csv \
  loadtests/conversion-load-test.js
```

### 8.3 Load Test Acceptance Targets

| Test | Target | Fail Threshold |
|---|---|---|
| Sustained 10K concurrent | P95 < 5s submit, P99 async < 2min | Any P99 > 30s submit |
| Burst 50K peak | < 5% error rate, system recovers | Error rate > 10% |
| Soak 24h | Memory leak < 10% growth, no crashes | Any OOM restart |
| Sync conversions P99 | < 30s end-to-end | > 45s P99 |

---

## 9. Backup & Disaster Recovery (Week 37)

### 9.1 pgBackRest Configuration

```ini
# /etc/pgbackrest/pgbackrest.conf
[global]
repo1-type=s3
repo1-s3-bucket=docforge-db-backups-primary
repo1-s3-region=us-east-1
repo1-s3-endpoint=s3.amazonaws.com
repo1-path=/pgbackrest
repo1-retention-full=7      # Keep 7 full backups
repo1-retention-diff=14     # Keep 14 differential backups
repo1-cipher-type=aes-256-cbc
repo1-cipher-pass=${PGBACKREST_CIPHER_PASS}

# Cross-region replica for DR
repo2-type=s3
repo2-s3-bucket=docforge-db-backups-dr
repo2-s3-region=us-west-2
repo2-path=/pgbackrest
repo2-retention-full=3
repo2-cipher-type=aes-256-cbc
repo2-cipher-pass=${PGBACKREST_CIPHER_PASS}

# WAL archiving settings
archive-async=y
archive-get-queue-max=128mb
archive-push-queue-max=4gb
compress-type=lz4
compress-level=3
process-max=4

[docforge]
pg1-host=postgresql-primary.docforge-data
pg1-port=5432
pg1-path=/var/lib/postgresql/data
pg1-user=pgbackrest
```

```bash
# Cron schedule for backups
# Full backup: Sunday 02:00 UTC
0 2 * * 0 pgbackrest --stanza=docforge backup --type=full
# Differential: Mon-Sat 02:00 UTC  
0 2 * * 1-6 pgbackrest --stanza=docforge backup --type=diff
# Continuous WAL archiving: handled by postgresql.conf archive_command
# archive_command = 'pgbackrest --stanza=docforge archive-push %p'

# Test restore monthly (automated in CI)
pgbackrest --stanza=docforge restore \
  --target-time="2024-01-15 03:00:00" \
  --type=time \
  --pg1-path=/tmp/restore-test
```

### 9.2 RTO/RPO Targets

| Failure Scenario | RPO Target | RTO Target | Recovery Method |
|---|---|---|---|
| Single worker crash | 0 (job requeued) | < 30s | Kubernetes restart + RabbitMQ requeue |
| PostgreSQL primary failure | < 5s (WAL lag) | < 45s | Patroni automatic failover |
| Redis node failure | 0 (Redis replication) | < 20s | Redis cluster auto-rebalance |
| RabbitMQ broker loss | 0 (quorum queues) | < 45s | Quorum queue recovery |
| Full AZ outage | < 60s | < 5min | Multi-AZ K8s + RDS Multi-AZ |
| S3 region failure | < 1hr (CRR lag) | < 15min | Switch to replica bucket |
| Full region DR | < 1hr | < 4hr | Restore from pgBackRest + Terraform reprovision |

---

## 10. Incident Response Runbooks (Week 37–38)

### 10.1 PagerDuty Integration

```yaml
# monitoring/alertmanager-pagerduty.yaml
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-config
  namespace: docforge-monitoring
stringData:
  alertmanager.yaml: |
    global:
      resolve_timeout: 5m
      pagerduty_url: 'https://events.pagerduty.com/v2/enqueue'
    
    route:
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      receiver: 'default'
      routes:
        - match:
            severity: critical
          receiver: pagerduty-critical
          continue: true
        - match:
            severity: warning
          receiver: slack-warning
        - match:
            alertname: ConversionQueueDepthCritical
          receiver: pagerduty-critical
          group_wait: 0s  # Immediate escalation
    
    receivers:
      - name: 'default'
        slack_configs:
          - api_url: '${SLACK_WEBHOOK_URL}'
            channel: '#docforge-alerts'
      
      - name: 'pagerduty-critical'
        pagerduty_configs:
          - routing_key: '${PAGERDUTY_INTEGRATION_KEY}'
            description: '{{ template "pagerduty.default.description" . }}'
            severity: '{{ if eq .CommonLabels.severity "critical" }}critical{{ else }}warning{{ end }}'
            details:
              firing: '{{ template "pagerduty.default.instances" .Alerts.Firing }}'
              runbook: 'https://wiki.docforge.io/runbooks/{{ .CommonLabels.alertname }}'
      
      - name: 'slack-warning'
        slack_configs:
          - api_url: '${SLACK_WEBHOOK_URL}'
            channel: '#docforge-alerts-warn'
            title: '[{{ .Status | toUpper }}] {{ .CommonLabels.alertname }}'
            text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
```

### 10.2 Incident Runbook Template

```markdown
# Runbook: [INCIDENT-XXX] — [Incident Name]

## Metadata
- **Severity:** P0 / P1 / P2 / P3
- **Service(s) Affected:** [api-gateway / orchestrator / worker-* / postgresql / ...]
- **On-Call Owner:** [Primary] / [Escalation]
- **Last Updated:** YYYY-MM-DD
- **Runbook ID:** RB-XXX
- **PagerDuty Policy:** [link]

---

## 1. Alert Trigger
**Alert Name:** `ConversionQueueDepthCritical`  
**Condition:** `rabbitmq_queue_messages{queue="conversions.high"} > 5000 for 5m`  
**Dashboard:** [Grafana Queue Depth Dashboard](link)  

---

## 2. Initial Triage (< 5 minutes)

### 2.1 Confirm Alert is Real
```bash
# Check queue depth
kubectl exec -n docforge-data rabbitmq-0 -- \
  rabbitmqctl list_queues name messages consumers

# Check worker pod count
kubectl get pods -n docforge-workers -l role=engine-worker

# Check HPA status
kubectl get hpa -n docforge-workers
```

### 2.2 Determine Blast Radius
```bash
# Check conversion error rate (last 10 min)
curl -s "http://prometheus:9090/api/v1/query?query=\
  rate(conversion_requests_total{status='error'}[10m]) \
  / rate(conversion_requests_total[10m])" | jq '.data.result'

# Check customer-facing API error rate
curl -s "http://prometheus:9090/api/v1/query?query=\
  rate(http_requests_total{status_code=~'5..'}[5m])" | jq
```

---

## 3. Immediate Mitigation (< 15 minutes)

### 3.1 If Workers Not Scaling
```bash
# Manually scale workers
kubectl scale deployment worker-chromium -n docforge-workers --replicas=20
kubectl scale deployment worker-weasyprint -n docforge-workers --replicas=10

# Force HPA recalculation
kubectl patch hpa worker-chromium-hpa -n docforge-workers \
  -p '{"spec":{"minReplicas":10}}'
```

### 3.2 If Database Overwhelmed
```bash
# Check active connections
psql -h pgbouncer.docforge-data -U docforge_admin docforge -c \
  "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"

# Kill long-running queries
psql -h pgbouncer.docforge-data -U docforge_admin docforge -c "
  SELECT pg_terminate_backend(pid) 
  FROM pg_stat_activity 
  WHERE duration > interval '60 seconds' 
  AND state = 'active' 
  AND query NOT LIKE '%pg_stat_activity%';"

# Enable connection throttling in PgBouncer
psql -h pgbouncer.docforge-data -p 6432 -U pgbouncer_admin pgbouncer -c \
  "SET max_client_conn=500;"  # Temporarily reduce
```

### 3.3 If RabbitMQ Node Down
```bash
# Check cluster status
kubectl exec -n docforge-data rabbitmq-0 -- rabbitmqctl cluster_status

# Force rejoin failed node
kubectl exec -n docforge-data rabbitmq-1 -- rabbitmqctl stop_app
kubectl exec -n docforge-data rabbitmq-1 -- rabbitmqctl reset
kubectl exec -n docforge-data rabbitmq-1 -- rabbitmqctl join_cluster rabbit@rabbitmq-0
kubectl exec -n docforge-data rabbitmq-1 -- rabbitmqctl start_app
```

---

## 4. Communication Template

### Status Page Update (< 10 min after P1 declared)
```
Title: Elevated conversion processing times
Status: Investigating
Message: We are investigating elevated processing times for PDF conversions. 
Submission is available but processing may be delayed. We will provide an 
update in 30 minutes.
Affected: Conversion Processing
```

### Internal Slack Template
```
🔴 P1 INCIDENT DECLARED — [Incident Name]
Incident ID: INC-XXXX
Declared: HH:MM UTC
IC: @person
Comms: @person  
Channel: #incident-XXXX
Zoom: [link]

Current Impact: [X% of conversions failing/delayed]
Initial Hypothesis: [queue backup / worker crash / db issue]
Next Update: HH+30MM UTC
```

---

## 5. Resolution & Validation
```bash
# Validate queue draining
watch -n 5 'kubectl exec -n docforge-data rabbitmq-0 -- \
  rabbitmqctl list_queues name messages'

# Validate error rate returning to baseline
curl -s "http://prometheus:9090/api/v1/query_range?query=\
  rate(conversion_requests_total{status='error'}[5m])\
  &start=$(date -d '1 hour ago' +%s)&end=$(date +%s)&step=60" | jq

# Validate P99 response times
# Target: < 30s for sync, < 2min for async
```

---

## 6. Post-Incident Review (within 48h)

### Timeline Reconstruction
| Time (UTC) | Event | Who |
|---|---|---|
| HH:MM | Alert fired | PagerDuty |
| HH:MM | IC declared | [Name] |
| HH:MM | Root cause identified | [Name] |
| HH:MM | Mitigation applied | [Name] |
| HH:MM | Resolution confirmed | [Name] |

### 5 Whys Root Cause Analysis
1. Why did conversions back up? → Workers not scaling fast enough
2. Why were workers not scaling? → HPA cooldown period too long (10min)
3. Why was cooldown 10min? → Default value, never tuned for burst traffic
4. Why was it never tuned? → No burst traffic tests in load test suite
5. Why no burst tests? → Load testing stage skipped in Stage 4 scope

### Action Items
| Action | Owner | Priority | Due |
|---|---|---|---|
| Reduce HPA scale-down cooldown to 3min | Infra | P1 | 2 days |
| Add burst spike scenario to load tests | QA | P1 | 1 week |
| Add HPA convergence time alert | Observability | P2 | 2 weeks |
```

---

## 11. TLS Everywhere with cert-manager (Week 33)

```yaml
# tls/cluster-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: docforge-internal-ca
spec:
  ca:
    secretName: docforge-root-ca-secret
---
# Automatic certificate for each service
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: orchestrator-tls
  namespace: docforge-workers
spec:
  secretName: orchestrator-tls-secret
  duration: 720h    # 30 days
  renewBefore: 168h # Renew 7 days before expiry
  privateKey:
    algorithm: ECDSA
    size: 384
  dnsNames:
    - orchestrator.docforge-workers.svc.cluster.local
    - orchestrator.docforge-workers
  issuerRef:
    name: docforge-internal-ca
    kind: ClusterIssuer
---
# Linkerd mTLS configuration
apiVersion: policy.linkerd.io/v1beta1
kind: MeshTLSAuthentication
metadata:
  name: require-mtls
  namespace: docforge-workers
spec:
  identities:
    - "*.docforge-system.serviceaccount.identity.linkerd.cluster.local"
    - "*.docforge-workers.serviceaccount.identity.linkerd.cluster.local"
```

---

## 12. Quality Gates for Stage 5 Sign-Off

### Penetration Test Requirements

Engage an external security firm (recommended: NCC Group, Cure53, or Bishop Fox) with the following scope:
- API endpoint enumeration and fuzzing
- Authentication bypass attempts (JWT manipulation, API key brute force)
- SSRF via webhook URL manipulation
- Container escape via conversion engine exploitation
- SQL injection / NoSQL injection across all input vectors
- Privilege escalation within Kubernetes cluster

**Pass Criteria:** No Critical or High findings unmitigated. All Medium findings have documented remediation plans.

### Stage 5 Completion Checklist

| Gate | Target | Measurement | Status |
|---|---|---|---|
| Penetration test passed | 0 Critical/High open | External pentest report | ☐ |
| Container image scan | 0 Critical CVEs in prod images | Trivy CI report | ☐ |
| NetworkPolicy coverage | 100% services have policies | kubectl get netpol --all-namespaces | ☐ |
| gVisor enforcement | 100% worker pods use RuntimeClass:gvisor | kubectl get pods -o jsonpath | ☐ |
| Secrets rotation | All secrets auto-rotate < 30 days | ESO rotation log | ☐ |
| Load test: sustained | P99 submit < 5s, async < 2min | k6 report | ☐ |
| Load test: burst | Error rate < 5% at 50K concurrent | k6 report | ☐ |
| Load test: soak 24h | No memory leak, no crashes | Grafana 24h dashboard | ☐ |
| Chaos: all 8 experiments | All pass acceptance criteria | LitmusChaos reports | ☐ |
| Database backup tested | Restore RTO < 45s validated | pgBackRest restore test | ☐ |
| SOC 2 readiness | > 80% criteria evidenced | Vanta/Drata readiness score | ☐ |
| GDPR deletion flow | Tested end-to-end < 30 days | Integration test suite | ☐ |
| mTLS coverage | 100% inter-service traffic encrypted | Linkerd dashboard | ☐ |
| Runbooks published | Top 10 failure scenarios documented | Confluence/Notion | ☐ |
| On-call rotation active | 24/7 coverage with escalation path | PagerDuty schedule | ☐ |
| P99 query time < 100ms | Top 10 queries optimized | pg_stat_statements | ☐ |

---

## 13. Team Responsibilities & Week-by-Week Milestones

| Week | Lead | Deliverables |
|---|---|---|
| 32 | Security Engineer | Snyk/Trivy CI pipeline live, secrets rotation via ESO deployed, WAF rules tuned, dependency audit report |
| 33 | Infra / Platform | gVisor RuntimeClass on all worker nodes, seccomp profiles deployed, NetworkPolicy applied to all namespaces, Linkerd mTLS coverage 100% |
| 34 | Backend + Legal | GDPR deletion API endpoint live, data export endpoint live, DPA template finalized, SOC 2 evidence matrix completed for all controls |
| 35 | Backend + DBA | PgBouncer tuned (all params above), top 10 slow queries optimized with EXPLAIN ANALYZE, covering indexes deployed, CDN configured for output URLs, Redis pipeline batching merged |
| 36 | Platform + SRE | All 8 LitmusChaos experiments executed, results documented, any failures remediated and re-run, chaos runbooks written |
| 37 | QA + SRE | k6 sustained/burst/soak tests executed, results reviewed, pgBackRest restore tested, DR runbook executed end-to-end, PagerDuty escalation chains configured |
| 38 | All + External | External penetration test executed, findings triaged and P0/P1 remediated, Stage 5 quality gates reviewed, go/no-go decision for production launch |

### On-Call Rotation Setup

```bash
# PagerDuty schedule via Terraform
resource "pagerduty_schedule" "docforge_oncall" {
  name      = "DocForge On-Call Rotation"
  time_zone = "UTC"

  layer {
    name                         = "Primary"
    start                        = "2024-01-01T00:00:00Z"
    rotation_virtual_start       = "2024-01-01T00:00:00Z"
    rotation_turn_length_seconds = 604800  # 1 week
    users                        = ["PXXXXXX", "PYYYYYY", "PZZZZZZ"]

    restriction {
      type              = "daily_restriction"
      start_time_of_day = "09:00:00"
      duration_seconds  = 57600  # 9am-9am next day for weekend overlap
    }
  }
}

resource "pagerduty_escalation_policy" "docforge" {
  name      = "DocForge Escalation Policy"
  num_loops = 2

  rule {
    escalation_delay_in_minutes = 10
    target {
      type = "schedule_reference"
      id   = pagerduty_schedule.docforge_oncall.id
    }
  }

  rule {
    escalation_delay_in_minutes = 20
    target {
      type = "user_reference"
      id   = "CTO_USER_ID"  # Escalate to CTO after 20min no ack
    }
  }
}
```

By the end of Week 38, DocForge will have passed every quality gate required for a hardened production launch: externally validated security posture, empirically proven performance under extreme load, demonstrated resilience against infrastructure failures, comprehensive disaster recovery procedures, and the foundational SOC 2 evidence collection that enables enterprise sales. This stage converts DocForge from an engineered platform into a trustworthy, enterprise-grade service.


---

# Stage 6 — Scale, Multi-Region & Enterprise Features (Weeks 39–48+)

## 1. Purpose & Goals

Stage 6 represents the inflection point where DocForge transitions from a well-engineered startup product into enterprise-grade global infrastructure. The preceding five stages have delivered a functional, observable, and secure conversion platform. Stage 6 answers a different class of engineering problem: **how do you operate at 10 million conversions per month across multiple continents, serve enterprise buyers with legal-grade data residency guarantees, and do so without burning cash on idle capacity?**

The goals are concrete and measurable:

- **Global throughput:** Sustain 10M+ conversions/month across two active regions with p95 latency under 3 seconds for synchronous conversions under 1MB source files.
- **Data residency compliance:** EU customer data never leaves `eu-west-1`; US customer data never leaves `us-east-1`. GDPR Article 46 compliant by design, not by policy.
- **Enterprise buyer confidence:** SSO, audit logs, dedicated worker isolation, SLA-backed uptime, and a Helm-packaged on-premises option.
- **Unit economics:** Drive cost-per-conversion below $0.0008 at 10M/month through spot instance optimization, Intelligent-Tiering, and right-sizing.
- **Ecosystem expansion:** Template engine support, PDF/A compliance, digital signing, and watermarking unlock publishing, legal, and financial verticals.

---

## 2. Multi-Region Topology

### 2.1 Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        GLOBAL EDGE LAYER                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  Cloudflare Global Load Balancer / AWS Global Accelerator            │   │
│   │  Anycast IPs → Latency-based routing → Region selection              │   │
│   │  Health checks every 10s, failover threshold: 3 consecutive failures │   │
│   └───────────────────┬──────────────────────────┬──────────────────────┘   │
└───────────────────────┼──────────────────────────┼──────────────────────────┘
                        │                          │
          ┌─────────────▼──────────┐  ┌────────────▼──────────┐
          │   REGION: us-east-1    │  │   REGION: eu-west-1   │
          │   (Primary)            │  │   (Primary EU)        │
          │                        │  │                       │
          │  ┌──────────────────┐  │  │ ┌──────────────────┐  │
          │  │  Kong API GW     │  │  │ │  Kong API GW     │  │
          │  │  (3 replicas)    │  │  │ │  (3 replicas)    │  │
          │  └────────┬─────────┘  │  │ └────────┬─────────┘  │
          │           │            │  │          │            │
          │  ┌────────▼─────────┐  │  │ ┌────────▼─────────┐  │
          │  │  Orchestrator    │  │  │ │  Orchestrator    │  │
          │  │  Engine Manager  │  │  │ │  Engine Manager  │  │
          │  │  Auth Service    │  │  │ │  Auth Service    │  │
          │  └────────┬─────────┘  │  │ └────────┬─────────┘  │
          │           │            │  │          │            │
          │  ┌────────▼─────────┐  │  │ ┌────────▼─────────┐  │
          │  │  Worker Pool     │  │  │ │  Worker Pool     │  │
          │  │  (Karpenter)     │  │  │ │  (Karpenter)     │  │
          │  │  Spot + OnDemand │  │  │ │  Spot + OnDemand │  │
          │  └────────┬─────────┘  │  │ └────────┬─────────┘  │
          │           │            │  │          │            │
          │  ┌────────▼─────────┐  │  │ ┌────────▼─────────┐  │
          │  │  RabbitMQ Cluster│◄─┼──┼─►│  RabbitMQ Cluster│  │
          │  │  (Federation)    │  │  │ │  (Federation)    │  │
          │  └──────────────────┘  │  │ └──────────────────┘  │
          │  ┌──────────────────┐  │  │ ┌──────────────────┐  │
          │  │  PostgreSQL      │◄─┼──┼─►│  PostgreSQL      │  │
          │  │  Primary (RW)    │  │  │ │  Primary (RW)    │  │
          │  │  pglogical sync  │  │  │ │  pglogical sync  │  │
          │  └──────────────────┘  │  │ └──────────────────┘  │
          │  ┌──────────────────┐  │  │ ┌──────────────────┐  │
          │  │  S3 us-east-1    │  │  │ │  S3 eu-west-1    │  │
          │  │  (Cross-region   │  │  │ │  (Data residency │  │
          │  │   replication    │  │  │ │   boundary)      │  │
          │  │   disabled for   │  │  │ │                  │  │
          │  │   EU-tagged data)│  │  │ └──────────────────┘  │
          │  └──────────────────┘  │  │                       │
          └────────────────────────┘  └───────────────────────┘
                        │                          │
          ┌─────────────▼──────────────────────────▼──────────┐
          │         Global Control Plane (us-east-1)           │
          │  License Server | Global Analytics | Billing DB    │
          └───────────────────────────────────────────────────┘
```

### 2.2 Routing Strategy

Cloudflare Load Balancing with geo-steering routes EU-origin requests to `eu-west-1` and everything else to `us-east-1`. The critical enforcement mechanism is at the API Gateway level: every authenticated request carries a `data_region` claim derived from the account's registration region. The orchestrator stamps every job record and S3 object with this claim.

```yaml
# Kong route-level plugin for region enforcement
plugins:
  - name: request-transformer
    config:
      add:
        headers:
          - "X-DocForge-Region:$(consumer.custom_id.region)"
  - name: acl
    config:
      deny:
        - cross-region-write  # deny if JWT region != serving region
```

---

## 3. Terraform Multi-Region Layout

### 3.1 Module Structure

```
terraform/
├── environments/
│   ├── us-east-1/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   └── eu-west-1/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
├── modules/
│   ├── eks-cluster/
│   │   ├── main.tf          # EKS cluster, node groups, IRSA
│   │   ├── karpenter.tf     # Karpenter controller + provisioners
│   │   └── outputs.tf
│   ├── rds-postgres/
│   │   ├── main.tf          # RDS Multi-AZ + parameter group
│   │   ├── pglogical.tf     # Replication setup
│   │   └── outputs.tf
│   ├── rabbitmq/
│   │   ├── main.tf          # Amazon MQ or self-managed on EKS
│   │   ├── federation.tf    # Cross-region federation
│   │   └── outputs.tf
│   ├── s3-storage/
│   │   ├── main.tf
│   │   ├── lifecycle.tf     # Intelligent-Tiering + Glacier
│   │   └── replication.tf   # Conditional CRR
│   ├── networking/
│   │   ├── vpc.tf
│   │   ├── transit-gateway.tf  # Cross-region peering
│   │   └── security-groups.tf
│   └── global/
│       ├── cloudflare.tf    # LB + DNS
│       ├── waf.tf
│       └── accelerator.tf   # AWS Global Accelerator
└── shared/
    ├── backend.tf
    └── providers.tf
```

### 3.2 Core Multi-Region Terraform

```hcl
# terraform/environments/us-east-1/main.tf
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
    kubernetes = { source = "hashicorp/kubernetes", version = "~> 2.23" }
    helm = { source = "hashicorp/helm", version = "~> 2.11" }
  }
  backend "s3" {
    bucket         = "docforge-tfstate-us-east-1"
    key            = "prod/us-east-1/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "docforge-tflock"
  }
}

locals {
  region      = "us-east-1"
  environment = "prod"
  cluster_name = "docforge-prod-use1"
  
  common_tags = {
    Environment = local.environment
    Region      = local.region
    ManagedBy   = "terraform"
    Product     = "docforge"
  }
}

module "networking" {
  source       = "../../modules/networking"
  region       = local.region
  vpc_cidr     = "10.0.0.0/16"
  azs          = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  tags         = local.common_tags
}

module "eks" {
  source            = "../../modules/eks-cluster"
  cluster_name      = local.cluster_name
  cluster_version   = "1.29"
  vpc_id            = module.networking.vpc_id
  subnet_ids        = module.networking.private_subnet_ids
  
  # Managed node groups for system/control plane workloads
  managed_node_groups = {
    system = {
      instance_types = ["m6i.xlarge"]
      min_size       = 3
      max_size       = 6
      desired_size   = 3
      labels         = { role = "system" }
      taints         = [{ key = "system", value = "true", effect = "NO_SCHEDULE" }]
    }
  }
  
  # Karpenter manages worker nodes
  enable_karpenter = true
  tags             = local.common_tags
}

module "rds" {
  source               = "../../modules/rds-postgres"
  identifier           = "docforge-prod-use1"
  engine_version       = "16.1"
  instance_class       = "db.r7g.2xlarge"
  allocated_storage    = 500
  multi_az             = true
  vpc_id               = module.networking.vpc_id
  subnet_ids           = module.networking.private_subnet_ids
  enable_pglogical     = true
  replication_role     = "publisher"  # us-east-1 is the global schema authority
  peer_region          = "eu-west-1"
  tags                 = local.common_tags
}

module "s3" {
  source           = "../../modules/s3-storage"
  bucket_name      = "docforge-conversions-use1"
  region           = local.region
  enable_crr       = false  # EU data never replicates to US
  intelligent_tiering = true
  glacier_days     = 90
  tags             = local.common_tags
}
```

### 3.3 Karpenter Provisioner Configuration

```yaml
# terraform/modules/eks-cluster/karpenter-provisioners.yaml
apiVersion: karpenter.sh/v1alpha5
kind: Provisioner
metadata:
  name: docforge-workers-spot
  namespace: docforge-workers
spec:
  # Node requirements: prefer spot, fall back to on-demand
  requirements:
    - key: karpenter.sh/capacity-type
      operator: In
      values: ["spot", "on-demand"]
    - key: kubernetes.io/arch
      operator: In
      values: ["amd64"]
    - key: karpenter.k8s.aws/instance-family
      operator: In
      values: ["c6i", "c6a", "c7i", "m6i", "m6a"]  # CPU-optimized for conversions
    - key: karpenter.k8s.aws/instance-size
      operator: In
      values: ["xlarge", "2xlarge", "4xlarge"]
  
  limits:
    resources:
      cpu: "1000"      # Hard cap: 1000 vCPU max per provisioner
      memory: "4000Gi"
  
  providerRef:
    name: docforge-workers
  
  # Consolidation: bin-pack and terminate underutilized nodes
  consolidation:
    enabled: true
  
  # TTL for empty nodes: 60 seconds
  ttlSecondsAfterEmpty: 60
  
  # Spot interruption handling: drain before termination
  ttlSecondsUntilExpired: 604800  # 7 days max node age
  
  weight: 10  # Prefer this provisioner

---
apiVersion: karpenter.k8s.aws/v1alpha1
kind: AWSNodeTemplate
metadata:
  name: docforge-workers
spec:
  subnetSelector:
    karpenter.sh/discovery: "docforge-prod-use1"
  securityGroupSelector:
    karpenter.sh/discovery: "docforge-prod-use1"
  instanceProfile: "KarpenterNodeInstanceProfile-docforge-prod-use1"
  
  # gVisor-compatible AMI with runsc installed
  amiFamily: AL2
  amiSelector:
    aws-ids: "ami-0XXXXXXXXX"  # Custom AMI with gVisor + Docker
  
  userData: |
    #!/bin/bash
    # Install gVisor runsc
    curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" > /etc/apt/sources.list.d/gvisor.list
    apt-get update && apt-get install -y runsc
    runsc install
    systemctl restart docker
    
    # Node labels for worker type identification  
    echo "NODE_LABELS=docforge.io/worker-capable=true" >> /etc/environment
  
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 100Gi
        volumeType: gp3
        iops: 3000
        throughput: 125
        encrypted: true

---
# Dedicated provisioner for Enterprise customers (on-demand only)
apiVersion: karpenter.sh/v1alpha5
kind: Provisioner
metadata:
  name: docforge-enterprise-dedicated
  namespace: docforge-workers
spec:
  requirements:
    - key: karpenter.sh/capacity-type
      operator: In
      values: ["on-demand"]  # No spot for enterprise SLA
    - key: karpenter.k8s.aws/instance-family
      operator: In
      values: ["c6i", "c7i"]
    - key: karpenter.k8s.aws/instance-size
      operator: In
      values: ["4xlarge", "8xlarge"]
  
  taints:
    - key: "docforge.io/enterprise-pool"
      value: "true"
      effect: NoSchedule
  
  limits:
    resources:
      cpu: "256"
  
  consolidation:
    enabled: false  # Don't consolidate enterprise nodes aggressively
  
  ttlSecondsAfterEmpty: 300  # Keep warm for 5 minutes
  weight: 100  # Highest priority provisioner
```

---

## 4. Database Replication Strategy

### 4.1 pglogical Cross-Region Setup

The architecture uses **asymmetric multi-master** replication via `pglogical`. Each region owns its own write path for regional data (conversions, jobs, webhooks) but replicates account-level schema changes bidirectionally.

```sql
-- On us-east-1 PRIMARY: enable pglogical extension
CREATE EXTENSION pglogical;

-- Create the publication node
SELECT pglogical.create_node(
  node_name := 'docforge_use1',
  dsn := 'host=docforge-db-use1.internal port=5432 dbname=docforge user=pglogical_repl password=REDACTED'
);

-- Define what to replicate: account-level tables only
-- Job tables are region-local and NOT replicated (data residency)
SELECT pglogical.create_replication_set('global_accounts');

SELECT pglogical.replication_set_add_table(
  set_name := 'global_accounts',
  relation := 'accounts',
  synchronize_data := true
);

SELECT pglogical.replication_set_add_table(
  set_name := 'global_accounts',
  relation := 'api_keys',
  synchronize_data := true
);

SELECT pglogical.replication_set_add_table(
  set_name := 'global_accounts',
  relation := 'subscription_plans',
  synchronize_data := true
);

-- eu-west-1 creates its subscription
-- Run on eu-west-1:
SELECT pglogical.create_node(
  node_name := 'docforge_euw1',
  dsn := 'host=docforge-db-euw1.internal port=5432 dbname=docforge user=pglogical_repl password=REDACTED'
);

SELECT pglogical.create_subscription(
  subscription_name := 'from_use1',
  provider_dsn := 'host=docforge-db-use1.rds.amazonaws.com port=5432 dbname=docforge user=pglogical_repl password=REDACTED sslmode=verify-full',
  replication_sets := ARRAY['global_accounts'],
  synchronize_structure := false,
  synchronize_data := true
);
```

**Conflict resolution policy:** Last-Write-Wins on `updated_at` timestamp. Account mutations are funneled through the Global Control Plane service which applies a distributed lock via Redis CLUSTER (cross-region) before writing.

### 4.2 Schema: Audit Log Table (Required for Enterprise)

```sql
CREATE TABLE audit_logs (
  id              UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  account_id      UUID NOT NULL REFERENCES accounts(id),
  actor_id        UUID,  -- NULL for system actions
  actor_type      VARCHAR(20) NOT NULL CHECK (actor_type IN ('user', 'api_key', 'system', 'webhook')),
  action          VARCHAR(100) NOT NULL,  -- e.g. 'conversion.created', 'api_key.revoked'
  resource_type   VARCHAR(50),
  resource_id     UUID,
  ip_address      INET,
  user_agent      TEXT,
  request_id      UUID,
  region          VARCHAR(20) NOT NULL,
  metadata        JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Monthly partitions, auto-created by pg_partman
CREATE INDEX idx_audit_account_created ON audit_logs (account_id, created_at DESC);
CREATE INDEX idx_audit_action ON audit_logs (action, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_logs (resource_type, resource_id, created_at DESC);

-- Audit logs are NOT replicated cross-region (region-local by law)
-- Retention: 2 years for enterprise, 90 days for free/starter
```

---

## 5. RabbitMQ Federation & Priority Queue Architecture

### 5.1 Cross-Region Federation

```bash
# Configure federation upstream on eu-west-1 pointing to us-east-1
rabbitmqctl set_parameter federation-upstream us-east-1 \
  '{"uri": "amqps://federation-user:REDACTED@rmq.use1.docforge.internal:5671",
    "ack-mode": "on-confirm",
    "trust-user-id": false,
    "max-hops": 1,
    "expires": 3600000}'

# Apply federation policy to cross-region overflow queues only
rabbitmqctl set_policy federate-overflow \
  "^docforge\.overflow\." \
  '{"federation-upstream-set": "all"}' \
  --apply-to queues
```

Federation is intentionally limited to overflow queues — not primary queues. This prevents cross-region data spillage that would violate residency requirements. If `eu-west-1` is overwhelmed, it publishes to an overflow queue which can federate to `us-east-1` **only for non-EU accounts**.

### 5.2 Priority Queue Configuration per Tier

```python
# orchestrator/queue_manager.py
from dataclasses import dataclass
from enum import IntEnum
from typing import Optional
import aio_pika

class JobPriority(IntEnum):
    FREE       = 1
    STARTER    = 3
    PRO        = 5
    BUSINESS   = 7
    ENTERPRISE = 10

@dataclass
class QueueConfig:
    name: str
    max_priority: int
    message_ttl_ms: int
    max_length: int
    dead_letter_exchange: str

QUEUE_CONFIGS = {
    "chromium": QueueConfig(
        name="docforge.jobs.chromium",
        max_priority=10,
        message_ttl_ms=300_000,  # 5 minute TTL
        max_length=50_000,
        dead_letter_exchange="docforge.dlx"
    ),
    "weasyprint": QueueConfig(
        name="docforge.jobs.weasyprint",
        max_priority=10,
        message_ttl_ms=300_000,
        max_length=30_000,
        dead_letter_exchange="docforge.dlx"
    ),
    "libreoffice": QueueConfig(
        name="docforge.jobs.libreoffice",
        max_priority=10,
        message_ttl_ms=600_000,  # LibreOffice jobs take longer
        max_length=20_000,
        dead_letter_exchange="docforge.dlx"
    ),
}

async def declare_queue(channel: aio_pika.Channel, engine: str) -> aio_pika.Queue:
    config = QUEUE_CONFIGS[engine]
    return await channel.declare_queue(
        config.name,
        durable=True,
        arguments={
            "x-max-priority": config.max_priority,
            "x-message-ttl": config.message_ttl_ms,
            "x-max-length": config.max_length,
            "x-dead-letter-exchange": config.dead_letter_exchange,
            "x-queue-type": "quorum",  # HA quorum queues
        }
    )

async def publish_job(channel, engine: str, job: dict, tier: str):
    priority = JobPriority[tier.upper()]
    config = QUEUE_CONFIGS[engine]
    
    await channel.default_exchange.publish(
        aio_pika.Message(
            body=json.dumps(job).encode(),
            priority=int(priority),
            delivery_mode=aio_pika.DeliveryMode.PERSISTENT,
            headers={
                "account_tier": tier,
                "job_id": job["id"],
                "region": job["region"],
                "attempt": 0,
            }
        ),
        routing_key=config.name,
    )
```

### 5.3 Fair Scheduling — Anti-Starvation Policy

Even at priority 10, Enterprise jobs cannot fully starve Free-tier jobs. The scheduler enforces a **weighted fair queuing** policy: for every 10 Enterprise jobs processed, at least 1 Free-tier job is dispatched. This is implemented as a consumer-side token bucket:

```python
# worker_pool/fair_scheduler.py
from collections import defaultdict
import asyncio

class WeightedFairScheduler:
    TIER_WEIGHTS = {
        "enterprise": 10,
        "business":   7,
        "pro":        5,
        "starter":    3,
        "free":       1,
    }
    STARVATION_THRESHOLD_SECONDS = 60  # free tier waits max 60s
    
    def __init__(self):
        self.credits = defaultdict(float)
        self.last_served = defaultdict(float)
        for tier, weight in self.TIER_WEIGHTS.items():
            self.credits[tier] = float(weight)
    
    def should_preempt_for_starved_tier(self, current_time: float) -> Optional[str]:
        """Returns tier name if starvation threshold exceeded."""
        for tier, weight in self.TIER_WEIGHTS.items():
            if current_time - self.last_served[tier] > self.STARVATION_THRESHOLD_SECONDS:
                return tier
        return None
    
    def select_next_tier(self, available_tiers: list[str], current_time: float) -> str:
        starved = self.should_preempt_for_starved_tier(current_time)
        if starved and starved in available_tiers:
            self.last_served[starved] = current_time
            return starved
        
        # Select tier with highest credit among available
        best = max(available_tiers, key=lambda t: self.credits[t])
        self.credits[best] -= 1.0
        
        # Replenish credits proportionally
        for tier in self.TIER_WEIGHTS:
            self.credits[tier] += self.TIER_WEIGHTS[tier] / sum(self.TIER_WEIGHTS.values())
        
        self.last_served[best] = current_time
        return best
```

---

## 6. Enterprise Features Implementation

### 6.1 SAML 2.0 / OIDC Integration

```python
# auth-service/saml_provider.py
from onelogin.saml2.auth import OneLogin_Saml2_Auth
from onelogin.saml2.settings import OneLogin_Saml2_Settings

class SAMLProvider:
    """Enterprise SSO via SAML 2.0. Per-account IdP configuration stored in DB."""
    
    def get_saml_settings(self, account_id: str) -> dict:
        config = self.db.get_saml_config(account_id)  # Fetches from encrypted DB column
        return {
            "strict": True,
            "debug": False,
            "sp": {
                "entityId": f"https://api.docforge.io/v1/auth/saml/{account_id}/metadata",
                "assertionConsumerService": {
                    "url": f"https://api.docforge.io/v1/auth/saml/{account_id}/acs",
                    "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
                },
                "singleLogoutService": {
                    "url": f"https://api.docforge.io/v1/auth/saml/{account_id}/sls",
                    "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
                },
                "NameIDFormat": "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress",
                "x509cert": config.sp_cert,
                "privateKey": config.sp_private_key,  # Decrypted from KMS at runtime
            },
            "idp": {
                "entityId": config.idp_entity_id,
                "singleSignOnService": {
                    "url": config.idp_sso_url,
                    "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
                },
                "x509cert": config.idp_cert,
            },
            "security": {
                "wantAssertionsSigned": True,
                "wantMessagesSigned": True,
                "signatureAlgorithm": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
                "digestAlgorithm": "http://www.w3.org/2001/04/xmlenc#sha256",
            }
        }
    
    async def handle_acs(self, account_id: str, request_data: dict) -> dict:
        """Assertion Consumer Service — process IdP response."""
        auth = OneLogin_Saml2_Auth(request_data, self.get_saml_settings(account_id))
        auth.process_response()
        
        if not auth.is_authenticated():
            errors = auth.get_errors()
            raise AuthenticationError(f"SAML authentication failed: {errors}")
        
        attributes = auth.get_attributes()
        name_id = auth.get_nameid()
        
        # Provision or update user
        user = await self.provision_sso_user(
            account_id=account_id,
            email=name_id,
            name=attributes.get('displayName', [name_id])[0],
            groups=attributes.get('groups', []),
        )
        
        # Issue DocForge session token
        return self.jwt_service.issue_token(user, source='saml')
```

```sql
-- SSO configuration table (enterprise only)
CREATE TABLE sso_configurations (
  id                  UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  account_id          UUID NOT NULL REFERENCES accounts(id) UNIQUE,
  provider_type       VARCHAR(10) NOT NULL CHECK (provider_type IN ('saml', 'oidc')),
  -- SAML fields
  idp_entity_id       TEXT,
  idp_sso_url         TEXT,
  idp_cert            TEXT,
  sp_cert             TEXT,
  sp_private_key_kms  TEXT,  -- KMS encrypted, never stored plaintext
  -- OIDC fields
  oidc_client_id      TEXT,
  oidc_client_secret_kms TEXT,
  oidc_discovery_url  TEXT,
  oidc_scopes         TEXT[] DEFAULT '{openid,profile,email,groups}',
  -- Common
  attribute_mapping   JSONB DEFAULT '{"email": "email", "name": "name", "groups": "groups"}',
  auto_provision_users BOOLEAN DEFAULT true,
  default_role        VARCHAR(20) DEFAULT 'member',
  enabled             BOOLEAN DEFAULT false,
  created_at          TIMESTAMPTZ DEFAULT NOW(),
  updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

### 6.2 Custom Engine Support (Customer Docker Images)

Enterprise customers can provide their own conversion engine as a Docker image. The platform validates, sandboxes, and schedules these with the same infrastructure.

```python
# engine-manager/custom_engine_registry.py
import subprocess
import hashlib
from typing import Tuple

class CustomEngineValidator:
    ALLOWED_BASE_IMAGES = [
        "ubuntu:22.04", "debian:bookworm-slim", "alpine:3.18",
        "python:3.11-slim", "node:20-slim"
    ]
    MAX_IMAGE_SIZE_MB = 2048
    REQUIRED_LABELS = ["docforge.engine.version", "docforge.engine.input_formats",
                       "docforge.engine.output_formats"]
    
    async def validate_and_register(
        self, account_id: str, image_ref: str, registry_credentials: dict
    ) -> Tuple[bool, str, dict]:
        """Pull, scan, validate, and register a customer engine image."""
        
        # 1. Pull image to ephemeral registry
        pull_result = await self._pull_image(image_ref, registry_credentials)
        if not pull_result.success:
            return False, f"Image pull failed: {pull_result.error}", {}
        
        # 2. Trivy security scan — reject CRITICAL CVEs
        scan_result = subprocess.run(
            ["trivy", "image", "--severity", "CRITICAL", "--exit-code", "1",
             "--format", "json", image_ref],
            capture_output=True, text=True, timeout=300
        )
        if scan_result.returncode != 0:
            return False, "Image contains CRITICAL CVEs — rejected", {}
        
        # 3. Validate required labels
        inspect = await self._inspect_image(image_ref)
        labels = inspect.get("Labels", {})
        missing = [l for l in self.REQUIRED_LABELS if l not in labels]
        if missing:
            return False, f"Missing required labels: {missing}", {}
        
        # 4. Compute content hash for immutability
        image_hash = hashlib.sha256(
            inspect["Id"].encode()
        ).hexdigest()[:16]
        
        # 5. Push to DocForge internal ECR with customer namespace
        internal_ref = f"ecr.docforge.internal/custom/{account_id}/{image_hash}:latest"
        await self._retag_and_push(image_ref, internal_ref)
        
        engine_config = {
            "image": internal_ref,
            "input_formats": labels["docforge.engine.input_formats"].split(","),
            "output_formats": labels["docforge.engine.output_formats"].split(","),
            "version": labels["docforge.engine.version"],
            "security_context": {
                "runAsNonRoot": True,
                "readOnlyRootFilesystem": True,
                "allowPrivilegeEscalation": False,
                "runtimeClassName": "gvisor",  # Always sandboxed
            }
        }
        
        await self.db.register_custom_engine(account_id, image_hash, engine_config)
        return True, "Engine registered successfully", engine_config
```

### 6.3 Template Engine (Handlebars + Data → HTML → PDF)

```typescript
// template-service/src/renderer.ts
import Handlebars from 'handlebars';
import { Liquid } from 'liquidjs';
import { validate } from './schema-validator';

interface TemplateRenderRequest {
  templateId: string;
  engine: 'handlebars' | 'liquid';
  data: Record<string, unknown>;
  outputFormat: 'pdf' | 'html';
  pdfOptions?: {
    pageSize: 'A4' | 'Letter' | 'Legal';
    orientation: 'portrait' | 'landscape';
    margins?: { top: string; bottom: string; left: string; right: string; };
    pdfa?: 'PDF/A-1b' | 'PDF/A-2b' | 'PDF/A-3b';
    watermark?: { text: string; opacity: number; angle: number; };
  };
}

export class TemplateRenderer {
  private liquid = new Liquid({
    strictFilters: true,
    strictVariables: false,
    cache: true,
  });

  async render(request: TemplateRenderRequest): Promise<Buffer> {
    // 1. Fetch template from storage (account-scoped S3 prefix)
    const template = await this.templateStorage.get(
      request.templateId,
      this.accountId
    );
    
    // 2. Validate data against template's JSON Schema
    if (template.dataSchema) {
      const validation = validate(request.data, template.dataSchema);
      if (!validation.valid) {
        throw new ValidationError(validation.errors);
      }
    }
    
    // 3. Render template to HTML
    let html: string;
    if (request.engine === 'handlebars') {
      const compiled = Handlebars.compile(template.source, { strict: true });
      html = compiled(request.data);
    } else {
      html = await this.liquid.parseAndRender(template.source, request.data);
    }
    
    // 4. Apply layout wrapper with CSS reset and font loading
    const finalHtml = this.wrapWithLayout(html, template.layout, request.pdfOptions);
    
    // 5. Forward to conversion orchestrator as HTML→PDF job
    if (request.outputFormat === 'pdf') {
      return this.conversionClient.convert({
        source: Buffer.from(finalHtml),
        sourceFormat: 'html',
        targetFormat: 'pdf',
        engine: 'chromium',
        options: request.pdfOptions,
      });
    }
    
    return Buffer.from(finalHtml);
  }
}
```

---

## 7. Helm Chart for On-Premises Deployment

```
docforge-helm/
├── Chart.yaml
├── values.yaml                  # Default values (on-prem optimized)
├── values-airgapped.yaml        # Air-gapped overrides
├── values-ha.yaml               # High-availability overrides
├── templates/
│   ├── _helpers.tpl
│   ├── NOTES.txt
│   ├── namespace.yaml
│   ├── api-gateway/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   └── hpa.yaml
│   ├── orchestrator/
│   ├── workers/
│   │   ├── chromium-deployment.yaml
│   │   ├── weasyprint-deployment.yaml
│   │   └── libreoffice-deployment.yaml
│   ├── postgresql/              # Bundled Postgres (or external via values)
│   ├── rabbitmq/
│   ├── redis/
│   ├── license-server/
│   │   ├── deployment.yaml
│   │   └── configmap.yaml
│   ├── rbac/
│   │   ├── serviceaccounts.yaml
│   │   ├── roles.yaml
│   │   └── rolebindings.yaml
│   └── networkpolicies/
└── crds/
    └── docforge-license.yaml
```

```yaml
# docforge-helm/values.yaml — On-Premises Configuration
global:
  imageRegistry: ""  # Override for air-gapped: "your-registry.internal"
  imagePullSecrets: []
  storageClass: "standard"  # Override with your StorageClass
  dataRegion: "on-prem"  # Data residency label
  
  # License configuration
  license:
    secretName: "docforge-license"
    secretKey: "license.jwt"
    serverUrl: ""  # Empty = offline license validation

api:
  replicaCount: 2
  image:
    repository: docforge/api-gateway
    tag: "1.0.0"
    pullPolicy: IfNotPresent
  resources:
    requests: { cpu: "500m", memory: "512Mi" }
    limits:   { cpu: "2000m", memory: "2Gi" }
  service:
    type: ClusterIP
    port: 8080
  ingress:
    enabled: true
    className: nginx
    host: "api.docforge.yourdomain.com"
    tls:
      enabled: true
      secretName: "docforge-tls"

orchestrator:
  replicaCount: 2
  image:
    repository: docforge/orchestrator
    tag: "1.0.0"
  resources:
    requests: { cpu: "250m", memory: "256Mi" }
    limits:   { cpu: "1000m", memory: "1Gi" }

workers:
  chromium:
    enabled: true
    replicaCount: 3
    image:
      repository: docforge/worker-chromium
      tag: "1.0.0"
    resources:
      requests: { cpu: "1000m", memory: "2Gi" }
      limits:   { cpu: "4000m", memory: "8Gi" }
    sandboxing:
      enabled: true
      runtime: "runsc"  # gVisor; set to "runc" if gVisor not available
    concurrency: 4  # Parallel conversions per pod
    
  weasyprint:
    enabled: true
    replicaCount: 2
    image:
      repository: docforge/worker-weasyprint
      tag: "1.0.0"
    resources:
      requests: { cpu: "500m", memory: "1Gi" }
      limits:   { cpu: "2000m", memory: "4Gi" }
    concurrency: 8
    
  libreoffice:
    enabled: true
    replicaCount: 2
    image:
      repository: docforge/worker-libreoffice
      tag: "1.0.0"
    resources:
      requests: { cpu: "1000m", memory: "2Gi" }
      limits:   { cpu: "4000m", memory: "8Gi" }
    concurrency: 2  # LibreOffice is single-threaded per process

postgresql:
  # Set enabled: false and configure external.* to use your own PostgreSQL
  enabled: true
  image:
    repository: postgres
    tag: "16.1"
  auth:
    postgresPassword: ""  # Set via --set or external secret
    database: docforge
  primary:
    persistence:
      size: 100Gi
  resources:
    requests: { cpu: "500m", memory: "1Gi" }
    limits:   { cpu: "4000m", memory: "8Gi" }
external:
  postgresql:
    host: ""
    port: 5432
    database: docforge
    username: docforge
    existingSecret: ""
    secretKey: "postgresql-password"

rabbitmq:
  enabled: true
  replicaCount: 3
  auth:
    username: docforge
    existingPasswordSecret: "docforge-rabbitmq-secret"
  persistence:
    size: 20Gi
  clustering:
    enabled: true
    forceBoot: false

redis:
  enabled: true
  architecture: replication
  auth:
    existingSecret: "docforge-redis-secret"
  master:
    persistence:
      size: 10Gi

storage:
  # S3-compatible: works with MinIO, Ceph RadosGW, AWS S3, Wasabi
  type: s3  # Options: s3, local (for single-node test)
  s3:
    endpoint: ""  # e.g. http://minio.minio.svc.cluster.local:9000
    bucket: docforge-conversions
    region: us-east-1
    existingSecret: "docforge-s3-secret"
    forcePathStyle: true  # Required for MinIO

licenseServer:
  enabled: true
  image:
    repository: docforge/license-server
    tag: "1.0.0"
  # License validation mode
  offlineMode: false  # true = air-gapped, validates JWT locally without calling home
  heartbeatIntervalHours: 24
  gracePeriodDays: 7  # Allow operation without connectivity for 7 days

monitoring:
  prometheus:
    enabled: true
    serviceMonitor: true
  grafana:
    enabled: false  # Integrate with existing Grafana
    dashboards:
      enabled: true  # Installs DocForge dashboard ConfigMaps

networkPolicies:
  enabled: true  # Strongly recommended
  
podSecurityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000

airGapped:
  enabled: false
  # When true:
  # - Disables all external callbacks
  # - Forces offlineMode license validation
  # - Disables auto-update checks
  # - Uses internal font/asset caches only
```

---

## 8. Cost Optimization & Projection

### 8.1 Spot Instance Strategy

```python
# Worker fleet composition target:
# - 70% Spot (c6i/c6a family, diverse instance types for interruption resilience)
# - 20% On-Demand (baseline, system services, Enterprise dedicated pools)
# - 10% Reserved 1-year (predictable baseline load)

# Spot interruption handler — integrated with Karpenter
# When AWS sends 2-minute interruption notice:
async def handle_spot_interruption(instance_id: str):
    # 1. Stop accepting new jobs immediately
    await redis.setex(f"worker:{instance_id}:draining", 180, "1")
    
    # 2. NACKing any unacknowledged messages → requeue
    await rabbitmq_channel.cancel_consumer(instance_id)
    
    # 3. Wait for in-flight jobs to complete (max 90s)
    deadline = asyncio.get_event_loop().time() + 90
    while asyncio.get_event_loop().time() < deadline:
        if await redis.get(f"worker:{instance_id}:active_jobs") == b"0":
            break
        await asyncio.sleep(2)
    
    # 4. Any remaining jobs: NACK with requeue=True
    await self.nack_all_pending(instance_id)
    
    # 5. Signal Karpenter drain complete
    await self.label_node_for_deletion(instance_id)
```

### 8.2 Cost Projection Table

| Component | 1M jobs/month | 5M jobs/month | 10M jobs/month |
|---|---|---|---|
| **Compute (EKS Workers)** | | | |
| Spot instances (70%) | $1,820 | $7,200 | $13,100 |
| On-demand (20%) | $780 | $3,080 | $5,600 |
| Reserved baseline (10%) | $220 | $870 | $1,580 |
| Compute subtotal | **$2,820** | **$11,150** | **$20,280** |
| **Storage (S3)** | | | |
| Standard (0-30 days) | $230 | $1,150 | $2,300 |
| Intelligent-Tiering savings | -$46 | -$230 | -$460 |
| Glacier (>90 days) | $12 | $60 | $120 |
| Storage subtotal | **$196** | **$980** | **$1,960** |
| **Database (RDS Multi-AZ)** | | | |
| db.r7g.2xlarge reserved | $480 | $960 | $1,920 |
| Storage + I/O | $120 | $340 | $680 |
| DB subtotal | **$600** | **$1,300** | **$2,600** |
| **Networking** | | | |
| Data transfer (avg 500KB/job) | $180 | $900 | $1,800 |
| Global Accelerator | $140 | $140 | $140 |
| NAT Gateway | $90 | $200 | $340 |
| Network subtotal | **$410** | **$1,240** | **$2,280** |
| **Queue (RabbitMQ/AmazonMQ)** | $180 | $360 | $720 |
| **Redis Cluster** | $120 | $240 | $480 |
| **Monitoring (Prometheus/Grafana)** | $80 | $160 | $240 |
| **TOTAL MONTHLY INFRA COST** | **$4,406** | **$15,430** | **$28,560** |
| **Cost per conversion** | **$0.0044** | **$0.0031** | **$0.00286** |
| **Revenue at blended ARPU** | ~$28,000 | ~$105,000 | ~$195,000 |
| **Gross Margin (infra only)** | **84.3%** | **85.3%** | **85.4%** |

*Assumptions: avg job = 500KB output, 4 vCPU/conversion, 3s avg duration. EU region adds ~15% due to higher AWS pricing. Spot discount assumed at 65% vs on-demand. Reserved instances at 35% discount.*

### 8.3 S3 Intelligent-Tiering Configuration

```hcl
# terraform/modules/s3-storage/lifecycle.tf
resource "aws_s3_bucket_intelligent_tiering_configuration" "conversions" {
  bucket = aws_s3_bucket.conversions.id
  name   = "docforge-intelligent-tiering"
  
  tiering {
    access_tier = "DEEP_ARCHIVE_ACCESS"
    days        = 180
  }
  tiering {
    access_tier = "ARCHIVE_ACCESS"
    days        = 90
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "conversions" {
  bucket = aws_s3_bucket.conversions.id
  
  rule {
    id     = "free-tier-aggressive-expiry"
    status = "Enabled"
    filter { tag { key = "tier", value = "free" } }
    expiration { days = 1 }  # Free tier: delete after 24h
  }
  
  rule {
    id     = "starter-expiry"
    status = "Enabled"
    filter { tag { key = "tier", value = "starter" } }
    expiration { days = 7 }
  }
  
  rule {
    id     = "pro-intelligent-tiering"
    status = "Enabled"
    filter { tag { key = "tier", value = "pro" } }
    transition {
      days          = 30
      storage_class = "INTELLIGENT_TIERING"
    }
    expiration { days = 90 }
  }
  
  rule {
    id     = "enterprise-long-retention"
    status = "Enabled"
    filter { tag { key = "tier", value = "enterprise" } }
    transition {
      days          = 30
      storage_class = "INTELLIGENT_TIERING"
    }
    # Enterprise: no auto-expiry; customer controls retention
  }
  
  rule {
    id     = "multipart-cleanup"
    status = "Enabled"
    filter { prefix = "uploads/" }
    abort_incomplete_multipart_upload { days_after_initiation = 1 }
  }
}
```

---

## 9. Analytics & Observability Dashboard

### 9.1 Metrics Schema for Analytics Service

```sql
-- Time-series conversion analytics (TimescaleDB or partitioned PG)
CREATE TABLE conversion_metrics (
  bucket          TIMESTAMPTZ NOT NULL,  -- 1-minute buckets
  account_id      UUID NOT NULL,
  region          VARCHAR(20) NOT NULL,
  engine          VARCHAR(30) NOT NULL,
  source_format   VARCHAR(20) NOT NULL,
  target_format   VARCHAR(20) NOT NULL,
  tier            VARCHAR(20) NOT NULL,
  total_jobs      INTEGER NOT NULL DEFAULT 0,
  successful_jobs INTEGER NOT NULL DEFAULT 0,
  failed_jobs     INTEGER NOT NULL DEFAULT 0,
  timeout_jobs    INTEGER NOT NULL DEFAULT 0,
  p50_duration_ms INTEGER,
  p95_duration_ms INTEGER,
  p99_duration_ms INTEGER,
  total_input_bytes BIGINT NOT NULL DEFAULT 0,
  total_output_bytes BIGINT NOT NULL DEFAULT 0,
  PRIMARY KEY (bucket, account_id, engine, source_format, target_format)
) PARTITION BY RANGE (bucket);

-- Materialized view for customer dashboard (hourly rollup)
CREATE MATERIALIZED VIEW conversion_metrics_hourly AS
SELECT
  date_trunc('hour', bucket) AS hour,
  account_id,
  engine,
  source_format || ' → ' || target_format AS conversion_type,
  SUM(total_jobs) AS total_jobs,
  ROUND(SUM(successful_jobs)::numeric / NULLIF(SUM(total_jobs), 0) * 100, 2) AS success_rate,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY p95_duration_ms) AS p95_ms
FROM conversion_metrics
GROUP BY 1, 2, 3, 4
WITH DATA;

CREATE UNIQUE INDEX ON conversion_metrics_hourly (hour, account_id, engine, conversion_type);
REFRESH MATERIALIZED VIEW CONCURRENTLY conversion_metrics_hourly;  -- Run every 15 minutes
```

---

## 10. PDF/A Compliance & Advanced PDF Features

```python
# workers/chromium/pdfa_processor.py
import subprocess
from pathlib import Path

class PDFAProcessor:
    """Post-process PDFs to PDF/A using Ghostscript."""
    
    PDFA_PROFILES = {
        "PDF/A-1b": "/usr/share/ghostscript/PDFA_def.ps",
        "PDF/A-2b": "/usr/share/ghostscript/PDFA2_def.ps",
        "PDF/A-3b": "/usr/share/ghostscript/PDFA3_def.ps",
    }
    
    async def convert_to_pdfa(self, input_pdf: Path, output_pdf: Path, 
                               profile: str = "PDF/A-2b") -> Path:
        cmd = [
            "gs", "-dBATCH", "-dNOPAUSE", "-dNOOUTERSAVE",
            "-dPDFA", "-dPDFACompatibilityPolicy=1",
            "-sDEVICE=pdfwrite",
            "-dCompatibilityLevel=1.4",
            f"-sProcessColorModel=DeviceCMYK",
            "-sColorConversionStrategy=UseDeviceIndependentColor",
            f"-dPDFSETTINGS=/prepress",
            f"-sOutputFile={output_pdf}",
            self.PDFA_PROFILES[profile],
            str(input_pdf)
        ]
        result = subprocess.run(cmd, capture_output=True, timeout=120)
        if result.returncode != 0:
            raise ConversionError(f"PDF/A conversion failed: {result.stderr.decode()}")
        
        # Validate with veraPDF
        validation = subprocess.run(
            ["verapdf", "--flavour", profile.replace("/", "").replace("-", ""),
             "--format", "json", str(output_pdf)],
            capture_output=True, timeout=60
        )
        validation_result = json.loads(validation.stdout)
        if not validation_result["report"]["jobs"][0]["validationResult"]["isCompliant"]:
            raise ComplianceError("Generated PDF failed PDF/A validation")
        
        return output_pdf
    
    async def apply_watermark(self, pdf_path: Path, watermark_config: dict) -> Path:
        """Apply text watermark using PyMuPDF."""
        import fitz  # PyMuPDF
        
        doc = fitz.open(str(pdf_path))
        for page in doc:
            text = watermark_config.get("text", "CONFIDENTIAL")
            opacity = watermark_config.get("opacity", 0.15)
            angle = watermark_config.get("angle", 45)
            font_size = watermark_config.get("font_size", 60)
            
            rect = page.rect
            center = fitz.Point(rect.width / 2, rect.height / 2)
            
            page.insert_text(
                center, text,
                fontsize=font_size,
                color=(0.7, 0.7, 0.7),
                rotate=angle,
                fill_opacity=opacity,
            )
        
        output = pdf_path.with_suffix(".watermarked.pdf")
        doc.save(str(output))
        doc.close()
        return output
```

---

## 11. Week-by-Week Milestones

### Weeks 39–41: Multi-Region Foundation

| Week | Owner | Deliverable | Quality Gate |
|---|---|---|---|
| 39 | Platform/Infra | Terraform multi-region modules complete; `eu-west-1` VPC + EKS provisioned | `terraform plan` zero-diff on staging |
| 39 | DBA | pglogical replication configured; global_accounts tables syncing | Replication lag < 500ms under load |
| 40 | Platform | Cloudflare LB with geo-steering; health checks configured | Failover test: US traffic routes to EU in < 30s |
| 40 | Backend | Data residency enforcement in orchestrator + API Gateway | E2E test: EU-account job never touches US S3 |
| 41 | Platform | Karpenter provisioners deployed in both regions | Spot interruption drill: 0 lost jobs |
| 41 | QA | Multi-region chaos test: kill eu-west-1 orchestrator | US region unaffected; EU degrades gracefully |

### Weeks 42–44: Enterprise Features

| Week | Owner | Deliverable | Quality Gate |
|---|---|---|---|
| 42 | Auth Team | SAML 2.0 integration + test with Okta and Azure AD | SSO login works with 2 major IdPs |
| 42 | Auth Team | OIDC flow with Google Workspace + audit logging | All auth events in audit_logs within 1s |
| 43 | Backend | Custom engine validation + registration flow | Malicious image rejected; valid image deploys in < 5min |
| 43 | Backend | Dedicated worker pools for enterprise tenants | Enterprise job never runs on shared worker |
| 44 | Backend | Template engine (Handlebars + Liquid) with schema validation | 10K template renders/minute at p95 < 500ms |
| 44 | Backend | PDF/A compliance + watermarking pipeline | veraPDF compliance: 100% on test corpus |

### Weeks 45–46: On-Premises & Cost Optimization

| Week | Owner | Deliverable | Quality Gate |
|---|---|---|---|
| 45 | Platform | Helm chart complete with air-gapped mode + license server | Fresh k3s install to working DocForge in < 30min |
| 45 | Platform | MinIO integration tested; all storage operations portable | On-prem install passes full integration test suite |
| 46 | Platform | Spot interrupt handlers + Karpenter consolidation tuning | Cost-per-conversion < $0.0035 at 5M/month load test |
| 46 | Finance/Infra | Reserved instance purchasing for baseline capacity | 35% cost reduction on baseline compute |

### Weeks 47–48: Analytics, Polish, GA

| Week | Owner | Deliverable | Quality Gate |
|---|---|---|---|
| 47 | Analytics | Conversion analytics dashboard (Grafana + custom React UI) | Dashboard load < 1s; 90-day retention queryable |
| 47 | Backend | Advanced queue management: priority + fair scheduling | Free tier waits < 60s even under Enterprise load |
| 48 | QA | Full load test: 10M jobs/month simulated (72-hour soak) | p99 < 8s; error rate < 0.1%; zero data leaks |
| 48 | Security | Penetration test: multi-tenant isolation, SSO, API | All Critical/High findings resolved before GA |
| 48 | Product | Enterprise SLA documentation + 99.9% uptime commitment | SLA tracking dashboard live; alerting configured |

---

## 12. Team Responsibilities

| Team | Headcount | Stage 6 Focus |
|---|---|---|
| Platform/Infra | 2 SREs | Terraform, Karpenter, Helm, multi-region ops |
| Backend (Core) | 3 engineers | Orchestrator updates, data residency, queue management |
| Backend (Enterprise) | 2 engineers | SSO, custom engines, audit logging, template engine |
| Auth/Security | 1 engineer | SAML, OIDC, pen-test remediation |
| Data/Analytics | 1 engineer | Metrics schema, materialized views, dashboards |
| QA/Reliability | 2 engineers | Load testing, chaos engineering, compliance validation |
| DBA | 1 engineer | pglogical, partitioning, query optimization |

---

## 13. Quality Gates for Stage 6 Completion

Stage 6 is complete when **all** of the following pass:

1. **Multi-Region:** Automated failover test passes — kill all orchestrator pods in `us-east-1`, confirm `eu-west-1` handles EU traffic without error, US traffic degrades gracefully with a circuit breaker response (503 + Retry-After header).

2. **Data Residency:** Automated compliance check runs nightly. Scan all S3 objects for EU-account-tagged jobs in `us-east-1` bucket — must return zero results.

3. **Enterprise SSO:** SAML 2.0 and OIDC round-trips pass with Okta, Azure AD, and Google Workspace. Attribute mapping for groups tested against RBAC.

4. **SLA Uptime:** 99.9% availability measured over the preceding 30 days across both regions (4.38 minutes allowed downtime/month). Measured by external synthetic monitor (Pingdom/Checkly).

5. **Cost Target:** At 5M simulated jobs/month load, infra cost remains under $16,000 (as per projection table).

6. **On-Prem Helm:** Fresh install on a vanilla k3s cluster (no internet access) completes in under 30 minutes using `helm install docforge ./docforge-helm -f values-airgapped.yaml`.

7. **PDF/A Compliance:** 100% of PDF/A-2b outputs pass veraPDF validation on a 500-document test corpus.

8. **Load Test:** 72-hour soak test at 350 conversions/minute (≈500K/day, ≈15M/month peak) with p99 < 8 seconds, error rate < 0.1%, memory leak check passing.

9. **Security:** No Critical or High severity findings from third-party penetration test remain open at GA.

10. **Audit Log Completeness:** Every API mutation operation appears in `audit_logs` within 2 seconds. Tested by replay-auditing 10,000 operations and cross-referencing.

---

## 14. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| pglogical replication lag spikes during high write load | Medium | High | Async replication for non-critical tables; circuit breaker falls back to primary region for auth reads |
| Spot interruption cascade during peak demand | Medium | High | Minimum 20% on-demand floor; Karpenter over-provisioner buffer; NACKs guarantee requeue |
| Customer Docker images with hidden malware | Low | Critical | Trivy scan + ECR malware detection + gVisor sandbox = defense in depth |
| EU data accidentally replicated to US S3 | Low | Critical | IAM bucket policies deny cross-region puts; nightly compliance scanner; S3 CRR not configured for EU bucket |
| Helm chart on-prem installation complexity | High | Medium | Comprehensive values.yaml with sane defaults; `helm test` suite; quick-start script; enterprise support tier |
| pglogical conflict resolution data loss | Low | High | Conflict handler logs all resolutions; global control plane serializes account writes via distributed lock |

---

*Stage 6 marks DocForge's readiness for enterprise sales, global scale, and the compliance requirements that unlock regulated industries — legal, financial services, healthcare, and government. The engineering investments in this stage are multiplied by the enterprise contract sizes they enable: a single enterprise deal at $50K ARR more than offsets a month of the entire infrastructure bill at 10M conversions/month.*

---

# Section 9: Progress Tracking, Quality Control & Risk Management

## Overview

This section defines the operational backbone that transforms DocForge from a collection of architectural decisions into a reliably shipped product. Every engineering team, regardless of size, needs a structured approach to tracking progress, enforcing quality, and managing risk. What follows is an opinionated, implementation-ready framework covering the full lifecycle from Sprint 1 to production handoff — written so that a team lead can hand this document to their engineers on Monday morning and have ceremonies, tooling, and processes running by Friday.

---

## 1. Milestone Tracking

### 1.1 Sprint Structure

DocForge uses 2-week sprints anchored to a fixed calendar cadence. Every sprint begins on Monday and ends on the second Friday. The ceremony schedule is fixed across all stages:

```
SPRINT CALENDAR — STAGE OVERVIEW
═══════════════════════════════════════════════════════════════════════════

Stage 1 (Weeks 1–8):   Foundation & Core Infrastructure
├── Sprint 1:  Weeks 1–2   (Env setup, K8s cluster, CI/CD skeleton)
├── Sprint 2:  Weeks 3–4   (Auth service, API gateway, DB schemas)
├── Sprint 3:  Weeks 5–6   (Worker pool MVP, RabbitMQ queuing)
└── Sprint 4:  Weeks 7–8   (Storage service, integration wiring)

Stage 2 (Weeks 9–16):  Conversion Engines
├── Sprint 5:  Weeks 9–10  (Chromium/Puppeteer engine)
├── Sprint 6:  Weeks 11–12 (WeasyPrint + Paged.js engines)
├── Sprint 7:  Weeks 13–14 (LibreOffice engine + gVisor sandboxing)
└── Sprint 8:  Weeks 15–16 (Engine Manager routing logic)

Stage 3 (Weeks 17–24): API Hardening & Billing
├── Sprint 9:  Weeks 17–18 (Rate limiting, quota enforcement)
├── Sprint 10: Weeks 19–20 (Billing service + Stripe integration)
├── Sprint 11: Weeks 21–22 (Webhook delivery service)
└── Sprint 12: Weeks 23–24 (API contract finalization, SDK generation)

Stage 4 (Weeks 25–32): Observability & Performance
├── Sprint 13: Weeks 25–26 (Prometheus metrics, Grafana dashboards)
├── Sprint 14: Weeks 27–28 (ELK stack, structured logging)
├── Sprint 15: Weeks 29–30 (Performance optimization, HPA tuning)
└── Sprint 16: Weeks 31–32 (Chaos engineering, resilience validation)

Stage 5 (Weeks 33–40): Customer Dashboard & Launch
├── Sprint 17: Weeks 33–34 (Dashboard scaffold, auth UI)
├── Sprint 18: Weeks 35–36 (Conversion history, API key management)
├── Sprint 19: Weeks 37–38 (Billing UI, usage analytics)
└── Sprint 20: Weeks 39–40 (Beta launch, GA prep)
═══════════════════════════════════════════════════════════════════════════
```

**Weekly Ceremony Schedule (per sprint):**

| Day | Ceremony | Duration | Participants |
|-----|----------|----------|--------------|
| Mon (Sprint Start) | Sprint Planning | 3h | Full team |
| Daily | Standup | 15min | Engineers + PM |
| Wed (Week 1) | Mid-sprint check-in | 30min | Tech lead + PM |
| Fri (Sprint End) | Demo + Retrospective | 2h | Full team + stakeholders |
| Fri (Sprint End) | Sprint Review / Metrics | 1h | Tech lead + PM |

### 1.2 Kanban Board Configuration

Use Linear or Jira with the following column structure. This is non-negotiable — every work item must flow through all columns:

```
KANBAN COLUMN STRUCTURE
════════════════════════════════════════════════════════════════════
│ BACKLOG │ READY │ IN PROGRESS │ REVIEW │ QA │ DONE │
│         │       │             │        │    │      │
│ Ungroomed│Groomed│ WIP Limit=2 │ PR open│Test│Merged│
│ tickets │ items │ per engineer│ +review│pass│+depl.│
════════════════════════════════════════════════════════════════════

WIP Limits:
  IN PROGRESS: max 2 items per engineer (prevents context switching)
  REVIEW:      max 4 items total (prevents review bottleneck)
  QA:          max 6 items total (test environment constraint)
```

**Linear Project Configuration (`.linear/config.yml`):**

```yaml
team: docforge-engineering
workflow:
  states:
    - name: Backlog
      type: backlog
    - name: Ready
      type: unstarted
      description: "Groomed, estimated, dependencies resolved"
    - name: In Progress
      type: started
      wip_limit: 2
    - name: Review
      type: started
      description: "PR open, awaiting 2 reviewers"
    - name: QA
      type: started
      description: "Merged to staging, awaiting QA sign-off"
    - name: Done
      type: completed
cycles:
  duration_weeks: 2
  cooldown_days: 0
estimates:
  type: fibonacci  # 1, 2, 3, 5, 8, 13
  max_points: 13   # Force decomposition of large items
```

### 1.3 OKRs Per Stage

**Stage 1 — Foundation & Core Infrastructure**

> **Objective:** Establish a production-grade infrastructure skeleton that all subsequent services can build upon.
>
> - **KR1:** CI/CD pipeline achieves < 8-minute total build+test+deploy cycle for all services, measured as P95 over the final sprint.
> - **KR2:** Kubernetes cluster passes CIS Benchmark Level 1 scan with zero critical findings before end of Sprint 4.
> - **KR3:** All 8 microservice scaffolds deployed to staging with health checks passing and mTLS verified between all service pairs.

**Stage 2 — Conversion Engines**

> **Objective:** Deliver reliable, sandboxed conversion for all five engine types meeting baseline performance SLAs.
>
> - **KR1:** Each engine achieves < 5s P95 conversion time for a standard 10-page document under single-worker load (measured with k6 baseline suite).
> - **KR2:** gVisor sandboxing active for all engine containers with zero sandbox escape incidents in 72-hour soak test.
> - **KR3:** Engine routing logic correctly selects optimal engine for 100% of test cases in the 50-case routing decision matrix.

**Stage 3 — API Hardening & Billing**

> **Objective:** Launch a production-quality API surface with correct quota enforcement and Stripe billing integration.
>
> - **KR1:** Rate limiting enforces plan quotas with < 0.1% over-conversion error rate across 10,000 simulated API calls per plan tier.
> - **KR2:** Stripe webhook processing achieves 100% idempotency — zero duplicate charge events in 5,000-event replay test.
> - **KR3:** All API endpoints have Pact contract tests passing with zero breaking changes introduced between Sprint 9 and Sprint 12.

**Stage 4 — Observability & Performance**

> **Objective:** Achieve full production observability and validate system resilience under failure conditions.
>
> - **KR1:** 100% of SLI metrics (conversion latency, error rate, queue depth) visible in Grafana with alerting configured and tested.
> - **KR2:** System sustains 500 concurrent conversions with < 2% error rate and < 30s P99 latency in 30-minute k6 load test.
> - **KR3:** LitmusChaos experiments (pod kill, network partition, disk fill) all result in automatic recovery within defined RTO targets.

**Stage 5 — Dashboard & Launch**

> **Objective:** Ship a polished customer dashboard and execute a successful general availability launch.
>
> - **KR1:** Dashboard achieves WCAG 2.1 AA compliance with zero Level A/AA violations in automated axe-core scan.
> - **KR2:** Beta cohort of 50 customers onboards with < 5% requiring support intervention for core conversion workflows.
> - **KR3:** GA launch day sustains 99.9% uptime with < 500ms API P95 latency under real traffic for first 72 hours.

### 1.4 Burndown & Burnup Tracking

Generate burndown charts automatically from Linear via the API. The following Python script runs nightly as a GitHub Actions cron job:

```python
# scripts/burndown_report.py
import os
import requests
from datetime import datetime, timedelta
import json

LINEAR_API_KEY = os.environ['LINEAR_API_KEY']
SLACK_WEBHOOK = os.environ['SLACK_WEBHOOK_URL']

def get_sprint_progress(team_id: str, cycle_id: str) -> dict:
    query = """
    query SprintMetrics($cycleId: String!) {
      cycle(id: $cycleId) {
        name
        startsAt
        endsAt
        completedScopeHistory
        scopeHistory
        issues {
          nodes {
            state { name type }
            estimate
            identifier
          }
        }
      }
    }
    """
    resp = requests.post(
        'https://api.linear.app/graphql',
        headers={'Authorization': LINEAR_API_KEY},
        json={'query': query, 'variables': {'cycleId': cycle_id}}
    )
    return resp.json()['data']['cycle']

def calculate_velocity(completed_points: list[int], window: int = 3) -> float:
    """Rolling average velocity over last N sprints."""
    if not completed_points:
        return 0.0
    return sum(completed_points[-window:]) / min(len(completed_points), window)

def post_daily_update(cycle_data: dict, velocity: float):
    total_scope = cycle_data['scopeHistory'][-1] if cycle_data['scopeHistory'] else 0
    completed = cycle_data['completedScopeHistory'][-1] if cycle_data['completedScopeHistory'] else 0
    remaining = total_scope - completed
    days_left = (datetime.fromisoformat(cycle_data['endsAt']) - datetime.now()).days
    
    projected_completion = completed + (velocity / 10 * days_left)  # velocity per day
    on_track = projected_completion >= total_scope
    
    message = {
        "blocks": [
            {"type": "header", "text": {"type": "plain_text", "text": f"📊 Sprint Update: {cycle_data['name']}"}},
            {"type": "section", "fields": [
                {"type": "mrkdwn", "text": f"*Completed:* {completed}/{total_scope} pts"},
                {"type": "mrkdwn", "text": f"*Remaining:* {remaining} pts"},
                {"type": "mrkdwn", "text": f"*Days Left:* {days_left}"},
                {"type": "mrkdwn", "text": f"*Status:* {'✅ On Track' if on_track else '⚠️ At Risk'}"},
            ]}
        ]
    }
    requests.post(SLACK_WEBHOOK, json=message)
```

### 1.5 Definition of Done — Per Stage

```
DEFINITION OF DONE — STAGE GATE CHECKLIST
══════════════════════════════════════════════════════════════════
A story/task is DONE when ALL of the following are true:

□ Code merged to main via PR with ≥2 approvals
□ Unit test coverage ≥80% for changed files (enforced by CI)
□ Integration tests pass in staging environment
□ No new HIGH/CRITICAL findings in Semgrep scan
□ No new CRITICAL/HIGH CVEs in Trivy container scan
□ Runbook updated if operational behavior changed
□ API changelog updated if contract changed
□ Feature flag configured if rollout is progressive
□ Metrics/alerts updated in Grafana if new observable behavior
□ Documentation PR merged (or linked ticket created)

STAGE COMPLETION (in addition to all story DoD):
□ All sprint OKR Key Results achieved or formally accepted as miss
□ Architecture review board sign-off obtained
□ Performance baseline captured and committed to perf-baseline repo
□ Security review checklist completed
□ Runbooks reviewed and tested by on-call rotation
□ Staging environment reflects production-equivalent state
□ Next stage kickoff meeting scheduled and backlog groomed
══════════════════════════════════════════════════════════════════
```

### 1.6 Weekly Stakeholder Report Template

```markdown
# DocForge Weekly Engineering Report — Week {N}
**Date:** {YYYY-MM-DD}  **Stage:** {N}  **Sprint:** {N} (Day {N}/10)

## 🎯 Sprint Status
- **Overall:** [GREEN / YELLOW / RED]
- **Points Completed:** {X}/{Y} ({Z}%)
- **Velocity (3-sprint avg):** {N} points/sprint

## ✅ Shipped This Week
| Ticket | Description | Engineer | Stage Impact |
|--------|-------------|----------|--------------|
| DF-XXX | ...         | @name    | KR{N}        |

## 🚧 In Progress
| Ticket | Description | Engineer | ETA | Blockers |
|--------|-------------|----------|-----|----------|

## ⚠️ Risks & Issues
| Risk ID | Description | Severity | Owner | Mitigation |
|---------|-------------|----------|-------|------------|

## 📊 Key Metrics
- CI/CD pipeline P95: {N}s
- Test coverage (overall): {N}%
- Open HIGH/CRITICAL security findings: {N}
- Staging uptime this week: {N}%

## 🔮 Next Week Focus
1. {Priority 1}
2. {Priority 2}
3. {Priority 3}

## 📝 Decisions Made
| Decision | Rationale | Owner | Date |
|----------|-----------|-------|------|
```

---

## 2. Review Gates Between Stages

### 2.1 Architecture Review Board (ARB)

**Composition:** CTO (chair), Lead Backend Engineer, Lead Infrastructure Engineer, Security Lead, and one rotating senior engineer from the implementing team.

**Cadence:** ARB convenes at the end of each stage (every 8 weeks) and on-demand for decisions scoring > 20 on the Architecture Decision Record (ADR) impact matrix.

**ARB Checklist:**

```
ARCHITECTURE REVIEW BOARD — STAGE GATE CHECKLIST
══════════════════════════════════════════════════
System Design
  □ Service boundaries haven't grown beyond original scope without ARB approval
  □ All new external dependencies have been evaluated (license, security, support)
  □ Data flow diagrams updated and reviewed
  □ Database schema changes have migration scripts and rollback procedures

Scalability
  □ HPA configurations validated against projected load (next 6 months)
  □ Connection pool sizes calculated from first principles
  □ Queue depths and consumer scaling have been modeled

Security
  □ Threat model updated for new attack surface
  □ All new service-to-service communication uses mTLS
  □ Secrets management reviewed (no hardcoded creds, Vault paths correct)
  □ Network policies updated in K8s for new service interactions

Operational Readiness
  □ Runbooks exist for all new failure modes
  □ Alert thresholds set and tested
  □ On-call rotation briefed on new components
══════════════════════════════════════════════════
```

### 2.2 Code Review Standards

```yaml
# .github/CODEOWNERS
# Security-sensitive paths require security team review
/services/auth-service/          @docforge/security-team @docforge/backend
/services/billing-service/       @docforge/security-team @docforge/backend
/infrastructure/k8s/network-policies/  @docforge/security-team @docforge/infra
/infrastructure/k8s/rbac/        @docforge/security-team @docforge/infra

# All service code requires 2 engineers
/services/                       @docforge/backend
/infrastructure/                 @docforge/infra
/dashboard/                      @docforge/frontend
```

```yaml
# .github/pull_request_template.md
## Summary
<!-- What does this PR do? Link to ticket: DF-XXX -->

## Type of Change
- [ ] Bug fix (non-breaking)
- [ ] New feature
- [ ] Breaking change (requires version bump)
- [ ] Security fix (requires security reviewer)
- [ ] Infrastructure change

## Testing
- [ ] Unit tests added/updated (coverage maintained ≥80%)
- [ ] Integration tests pass locally with `make test-integration`
- [ ] Manually tested in dev environment

## Reviewer Checklist
- [ ] Logic is correct and handles edge cases
- [ ] Error handling is appropriate (no silent failures)
- [ ] No secrets or PII logged
- [ ] Database queries have appropriate indexes
- [ ] No N+1 query patterns introduced
- [ ] Breaking API changes are versioned
```

### 2.3 Stage Gate Criteria Matrix

| Gate | Stage | Security Review | Perf Baseline | Load Test | ARB Signoff | Chaos Test |
|------|-------|----------------|---------------|-----------|-------------|------------|
| S1→S2 | Foundation | SAST green | Captured | Smoke only | Required | No |
| S2→S3 | Engines | SAST+Container | Captured | Engine load | Required | Pod kill |
| S3→S4 | API/Billing | SAST+DAST | Compare vs S1 | API load | Required | No |
| S4→S5 | Observability | Full suite | Compare vs S3 | Full suite | Required | Full suite |
| S5→GA | Launch | Pen test | Sign-off | GA profile | Required | Game day |

---

## 3. QA Strategy

### 3.1 Testing Pyramid

```
                    DOCFORGE TESTING PYRAMID
                    ╔═══════════════════════╗
                    ║    E2E / UI Tests     ║  ~5%
                    ║   (Playwright, Pact)  ║  Slow, expensive
                  ╔═╩═══════════════════════╩═╗
                  ║   Integration Tests       ║  ~20%
                  ║  (Testcontainers, APIs)   ║  Medium speed
                ╔═╩═══════════════════════════╩═╗
                ║        Unit Tests             ║  ~75%
                ║  (Go testing+testify, Jest)   ║  Fast, cheap
                ╚═══════════════════════════════╝

Load Testing sits outside the pyramid (non-functional):
  k6 scripts → Performance regression detection

Chaos Testing is a separate discipline:
  LitmusChaos → Resilience validation

Security Testing is embedded in CI:
  Semgrep → every PR
  Trivy   → every container build
  ZAP     → nightly against staging
```

### 3.2 Unit Testing

**Go services — `testify` configuration:**

```go
// services/orchestrator/internal/router/engine_router_test.go
package router_test

import (
    "context"
    "testing"
    
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    "github.com/stretchr/testify/suite"
    
    "github.com/docforge/orchestrator/internal/router"
    "github.com/docforge/orchestrator/internal/models"
)

type EngineRouterSuite struct {
    suite.Suite
    router     *router.EngineRouter
    mockMetrics *MockMetricsCollector
}

func (s *EngineRouterSuite) SetupTest() {
    s.mockMetrics = new(MockMetricsCollector)
    s.router = router.New(router.Config{
        Engines: []string{"chromium", "weasyprint", "pagedjs", "libreoffice"},
        MetricsCollector: s.mockMetrics,
    })
}

func (s *EngineRouterSuite) TestHTMLToPDFRoutesToChromiumByDefault() {
    req := &models.ConversionRequest{
        SourceFormat: "html",
        TargetFormat: "pdf",
        Options:      models.ConversionOptions{},
    }
    
    engine, err := s.router.SelectEngine(context.Background(), req)
    
    s.NoError(err)
    s.Equal("chromium", engine.Name)
}

func (s *EngineRouterSuite) TestDocxToPDFRoutesToLibreOffice() {
    req := &models.ConversionRequest{
        SourceFormat: "docx",
        TargetFormat: "pdf",
    }
    
    engine, err := s.router.SelectEngine(context.Background(), req)
    
    s.NoError(err)
    s.Equal("libreoffice", engine.Name)
}

func TestEngineRouterSuite(t *testing.T) {
    suite.Run(t, new(EngineRouterSuite))
}
```

**Coverage enforcement in CI:**

```yaml
# .github/workflows/test.yml (excerpt)
- name: Run unit tests with coverage
  run: |
    go test ./... -coverprofile=coverage.out -covermode=atomic -race
    go tool cover -func=coverage.out | tail -1
    
- name: Enforce coverage threshold
  run: |
    COVERAGE=$(go tool cover -func=coverage.out | tail -1 | awk '{print $3}' | tr -d '%')
    echo "Coverage: ${COVERAGE}%"
    if (( $(echo "$COVERAGE < 80" | bc -l) )); then
      echo "::error::Coverage ${COVERAGE}% is below 80% threshold"
      exit 1
    fi
```

**TypeScript/Jest configuration for dashboard:**

```javascript
// dashboard/jest.config.ts
import type { Config } from 'jest';

const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom',
  setupFilesAfterFramework: ['<rootDir>/src/test/setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '\\.(css|less|scss)$': 'identity-obj-proxy',
  },
  coverageThreshold: {
    global: {
      branches: 75,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
  coveragePathIgnorePatterns: [
    '/node_modules/',
    '/src/test/',
    '/src/types/',
    '.*\\.stories\\.tsx$',
  ],
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
  ],
};

export default config;
```

### 3.3 Integration Testing with Testcontainers

```go
// services/orchestrator/integration/conversion_flow_test.go
package integration_test

import (
    "context"
    "database/sql"
    "testing"
    "time"
    
    "github.com/testcontainers/testcontainers-go"
    "github.com/testcontainers/testcontainers-go/modules/postgres"
    "github.com/testcontainers/testcontainers-go/modules/redis"
    "github.com/testcontainers/testcontainers-go/modules/rabbitmq"
    "github.com/stretchr/testify/suite"
    
    "github.com/docforge/orchestrator/internal/service"
)

type ConversionFlowSuite struct {
    suite.Suite
    ctx           context.Context
    pgContainer   *postgres.PostgresContainer
    redisContainer *redis.RedisContainer
    rmqContainer  *rabbitmq.RabbitMQContainer
    svc           *service.OrchestratorService
}

func (s *ConversionFlowSuite) SetupSuite() {
    s.ctx = context.Background()
    
    var err error
    s.pgContainer, err = postgres.RunContainer(s.ctx,
        testcontainers.WithImage("postgres:16-alpine"),
        postgres.WithDatabase("docforge_test"),
        postgres.WithUsername("docforge"),
        postgres.WithPassword("testpass"),
        testcontainers.WithWaitStrategy(
            wait.ForLog("database system is ready to accept connections").
                WithOccurrence(2).
                WithStartupTimeout(30*time.Second)),
    )
    s.Require().NoError(err)
    
    // Run migrations against test DB
    connStr, _ := s.pgContainer.ConnectionString(s.ctx, "sslmode=disable")
    s.runMigrations(connStr)
    
    // Initialize service with test containers
    s.svc = service.New(service.Config{
        DatabaseURL: connStr,
        // ... other config from containers
    })
}

func (s *ConversionFlowSuite) TestFullConversionLifecycle() {
    // Submit conversion
    jobID, err := s.svc.SubmitConversion(s.ctx, &service.ConversionRequest{
        SourceURL:    "https://example.com",
        TargetFormat: "pdf",
        Engine:       "chromium",
    })
    s.Require().NoError(err)
    s.NotEmpty(jobID)
    
    // Poll until complete (max 30s)
    var job *service.ConversionJob
    s.Eventually(func() bool {
        job, err = s.svc.GetJob(s.ctx, jobID)
        return err == nil && job.Status == "completed"
    }, 30*time.Second, 500*time.Millisecond)
    
    s.Equal("completed", job.Status)
    s.NotEmpty(job.OutputURL)
    s.Greater(job.FileSizeBytes, int64(0))
}

func TestConversionFlowSuite(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration tests in short mode")
    }
    suite.Run(t, new(ConversionFlowSuite))
}
```

### 3.4 E2E Testing with Playwright

```typescript
// e2e/tests/conversion-workflow.spec.ts
import { test, expect } from '@playwright/test';
import { TestUser } from '../fixtures/users';

test.describe('Conversion Workflow', () => {
  let apiKey: string;
  
  test.beforeAll(async ({ request }) => {
    // Create test user via API
    const user = await TestUser.create(request);
    apiKey = user.apiKey;
  });

  test('user can submit and track a conversion', async ({ page }) => {
    await page.goto('/dashboard');
    await page.getByRole('button', { name: 'New Conversion' }).click();
    
    await page.getByLabel('Source URL').fill('https://example.com');
    await page.getByLabel('Output Format').selectOption('pdf');
    await page.getByRole('button', { name: 'Convert' }).click();
    
    // Wait for job to appear in history
    const jobRow = page.getByTestId('conversion-job-row').first();
    await expect(jobRow).toBeVisible({ timeout: 5000 });
    
    // Wait for completion (poll)
    await expect(jobRow.getByTestId('status-badge'))
      .toHaveText('Completed', { timeout: 60000 });
    
    // Download link should be present
    const downloadLink = jobRow.getByRole('link', { name: 'Download' });
    await expect(downloadLink).toBeVisible();
  });

  test('API key management works correctly', async ({ page }) => {
    await page.goto('/dashboard/api-keys');
    await page.getByRole('button', { name: 'Create API Key' }).click();
    
    await page.getByLabel('Key Name').fill('Test Key');
    await page.getByRole('button', { name: 'Generate' }).click();
    
    const keyDisplay = page.getByTestId('new-api-key-value');
    await expect(keyDisplay).toBeVisible();
    const newKey = await keyDisplay.textContent();
    expect(newKey).toMatch(/^df_[a-zA-Z0-9]{32}$/);
  });
});
```

**Pact contract test configuration:**

```javascript
// pact/pact.config.ts
import { PactV3, MatchersV3 } from '@pact-foundation/pact';
const { like, eachLike, regex } = MatchersV3;

export const orchestratorPact = new PactV3({
  consumer: 'api-gateway',
  provider: 'orchestrator',
  dir: './pacts',
  logLevel: 'warn',
});

// In provider verification (runs in CI against staging):
// pact-provider-verifier \
//   --provider-base-url http://orchestrator:8080 \
//   --pact-broker-base-url https://pact-broker.internal \
//   --provider orchestrator \
//   --publish-verification-results \
//   --provider-app-version $GIT_SHA
```

### 3.5 Load Testing with k6

```javascript
// load-tests/scenarios/stage4-full-load.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend, Counter } from 'k6/metrics';

// Custom metrics
const conversionErrors = new Rate('conversion_errors');
const conversionDuration = new Trend('conversion_duration_ms', true);
const jobsSubmitted = new Counter('jobs_submitted');

export const options = {
  scenarios: {
    // Ramp up to 500 concurrent users over 5 minutes
    ramp_up: {
      executor: 'ramping-vus',
      stages: [
        { duration: '5m',  target: 100  },
        { duration: '10m', target: 300  },
        { duration: '10m', target: 500  },
        { duration: '5m',  target: 500  },  // Steady state
        { duration: '5m',  target: 0    },  // Ramp down
      ],
    },
    // Constant spike test
    spike: {
      executor: 'constant-arrival-rate',
      rate: 50,           // 50 requests/second
      timeUnit: '1s',
      duration: '2m',
      preAllocatedVUs: 100,
      startTime: '20m',   // After ramp-up
    },
  },
  thresholds: {
    'http_req_duration{scenario:ramp_up}': ['p(95)<500', 'p(99)<2000'],
    'conversion_duration_ms':              ['p(95)<30000'],  // 30s P95
    'conversion_errors':                   ['rate<0.02'],    // <2% errors
    'http_req_failed':                     ['rate<0.01'],
  },
};

const BASE_URL = __ENV.BASE_URL || 'https://api-staging.docforge.io';
const API_KEY  = __ENV.API_KEY;

export default function () {
  // Submit conversion
  const submitRes = http.post(
    `${BASE_URL}/v1/conversions`,
    JSON.stringify({
      source: { type: 'url', value: 'https://httpbin.org/html' },
      target: { format: 'pdf' },
      options: { engine: 'chromium' },
    }),
    {
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${API_KEY}`,
      },
    }
  );

  check(submitRes, {
    'submit status is 202': (r) => r.status === 202,
    'job ID returned':      (r) => JSON.parse(r.body).id !== undefined,
  });

  if (submitRes.status !== 202) {
    conversionErrors.add(1);
    return;
  }

  jobsSubmitted.add(1);
  const jobId = JSON.parse(submitRes.body).id;
  const startTime = Date.now();

  // Poll for completion (max 60 attempts * 1s = 60s)
  let completed = false;
  for (let i = 0; i < 60 && !completed; i++) {
    sleep(1);
    const statusRes = http.get(
      `${BASE_URL}/v1/conversions/${jobId}`,
      { headers: { 'Authorization': `Bearer ${API_KEY}` } }
    );

    const body = JSON.parse(statusRes.body);
    if (body.status === 'completed') {
      conversionDuration.add(Date.now() - startTime);
      completed = true;
    } else if (body.status === 'failed') {
      conversionErrors.add(1);
      return;
    }
  }

  if (!completed) {
    conversionErrors.add(1);
  }
}

export function handleSummary(data) {
  return {
    'load-test-results.json': JSON.stringify(data),
    stdout: textSummary(data, { indent: ' ', enableColors: true }),
  };
}
```

**Performance regression detection — runs after every load test:**

```bash
#!/bin/bash
# scripts/perf-regression-check.sh
set -euo pipefail

BASELINE_FILE="./perf-baselines/stage${STAGE}_baseline.json"
CURRENT_FILE="./load-test-results.json"
THRESHOLD_PCT=20  # Allow up to 20% regression

check_metric() {
  local metric="$1"
  local baseline=$(jq -r ".metrics.\"${metric}\".values.p95" "$BASELINE_FILE")
  local current=$(jq -r ".metrics.\"${metric}\".values.p95" "$CURRENT_FILE")
  local pct_change=$(echo "scale=2; ($current - $baseline) / $baseline * 100" | bc)
  
  if (( $(echo "$pct_change > $THRESHOLD_PCT" | bc -l) )); then
    echo "❌ REGRESSION: ${metric} P95 degraded by ${pct_change}% (baseline: ${baseline}ms, current: ${current}ms)"
    exit 1
  fi
  echo "✅ ${metric}: ${current}ms (${pct_change}% vs baseline)"
}

check_metric "http_req_duration"
check_metric "conversion_duration_ms"
```

### 3.6 Chaos Engineering

```yaml
# chaos/experiments/worker-pod-kill.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: worker-pod-kill-exp
  namespace: docforge-workers
spec:
  appinfo:
    appns: docforge-workers
    applabel: 'app=worker-chromium'
    appkind: deployment
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '60'
            - name: CHAOS_INTERVAL
              value: '10'
            - name: FORCE
              value: 'false'
            - name: PODS_AFFECTED_PERC
              value: '50'   # Kill 50% of Chromium workers
  # Expected outcome: Queue depth rises, remaining workers absorb load,
  # HPA triggers new pods within 90s, error rate < 5% throughout
```

**Game Day Schedule:**

| Stage | Date | Experiment | RTO Target | Owner |
|-------|------|------------|------------|-------|
| S4 | Week 28 | Kill 50% Chromium workers | 90s | Infra |
| S4 | Week 28 | Inject 500ms latency on DB | 0 errors | Backend |
| S4 | Week 29 | Fill /tmp disk on worker node | Auto-evict | Infra |
| S4 | Week 30 | Partition RabbitMQ from workers | Queue replay | Backend |
| S5 | Week 38 | Kill primary Postgres node | <30s failover | Infra |
| S5 | Week 38 | Simulate S3 outage (stub 503) | Graceful error | Backend |

### 3.7 Security Testing Pipeline

```yaml
# .github/workflows/security.yml
name: Security Scanning
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: '0 2 * * *'  # Nightly DAST

jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Semgrep SAST
        uses: returntocorp/semgrep-action@v1
        with:
          config: >
            p/golang
            p/typescript
            p/jwt
            p/sql-injection
            p/secrets
          auditOn: push
          generateSarif: true

  container-scan:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [api-gateway, orchestrator, worker-chromium, worker-libreoffice]
    steps:
      - name: Build image
        run: docker build -t docforge/${{ matrix.service }}:${{ github.sha }} ./services/${{ matrix.service }}
      - name: Trivy container scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: docforge/${{ matrix.service }}:${{ github.sha }}
          format: sarif
          output: trivy-${{ matrix.service }}.sarif
          severity: CRITICAL,HIGH
          exit-code: 1   # Fail on CRITICAL/HIGH

  dast:
    runs-on: ubuntu-latest
    if: github.event_name == 'schedule'
    steps:
      - name: ZAP Full Scan
        uses: zaproxy/action-full-scan@v0.10.0
        with:
          target: 'https://api-staging.docforge.io'
          rules_file_name: '.zap/rules.tsv'
          cmd_options: '-a -j'
```

### 3.8 Testing Environments

```
ENVIRONMENT PARITY MATRIX
══════════════════════════════════════════════════════════════════════════
│ Attribute          │ Dev       │ Staging    │ Pre-Prod   │ Production │
├────────────────────┼───────────┼────────────┼────────────┼────────────┤
│ K8s cluster        │ kind/k3d  │ 3-node EKS │ 6-node EKS │ 12-node EKS│
│ DB (Postgres)      │ Docker    │ RDS Multi-AZ│ RDS Multi-AZ│ RDS Multi-AZ│
│ Redis              │ Single    │ 3-node     │ 3-node     │ 3-node     │
│ RabbitMQ           │ Single    │ 3-node Quorum│ 3-node Quorum│ 3-node   │
│ S3                 │ MinIO     │ S3 (test bucket)│ S3 (preprod)│ S3 (prod)│
│ Stripe             │ Stripe CLI mock│ Test mode│ Test mode  │ Live mode  │
│ TLS                │ Self-signed│ Let's Encrypt│ ACM cert  │ ACM cert   │
│ Feature flags      │ All on    │ Config-driven│ Mirror prod│ LaunchDarkly│
│ Data               │ Seed data │ Anonymized prod copy│ Anon copy│ Real     │
│ gVisor             │ runc      │ gVisor     │ gVisor     │ gVisor     │
══════════════════════════════════════════════════════════════════════════
```

---

## 4. Risk Management

### 4.1 Risk Register Template

```
RISK REGISTER ENTRY FORMAT
══════════════════════════════════════════════════════════
Risk ID:     R-XXX
Category:    [Technical | Security | Operational | External | Schedule]
Title:       One-line description
Description: Detailed description of the risk and its context
Probability: [1-5] — 1=Rare, 2=Unlikely, 3=Possible, 4=Likely, 5=Almost Certain
Impact:      [1-5] — 1=Negligible, 2=Minor, 3=Moderate, 4=Major, 5=Catastrophic
Risk Score:  Probability × Impact (1–25)
Status:      [Open | Mitigated | Accepted | Closed]
Owner:       @engineer or team
Mitigation:  Specific actions to reduce probability and/or impact
Contingency: What we do if the risk materializes
Review Date: Next review date
══════════════════════════════════════════════════════════
```

### 4.2 Risk Probability/Impact Matrix

```
         RISK PROBABILITY × IMPACT MATRIX
         ════════════════════════════════════════
    5  │  R-009  │         │  R-003  │  R-001  │ R-005
       │         │         │         │         │
    4  │         │  R-012  │  R-007  │  R-002  │ R-004
 P     │         │         │         │         │
 R  3  │  R-015  │  R-011  │  R-008  │  R-006  │
 O     │         │         │         │         │
 B  2  │  R-014  │  R-013  │  R-010  │         │
 A     │         │         │         │         │
 B  1  │         │         │         │         │
 I     └─────────┴─────────┴─────────┴─────────┴────
 L         1         2         3         4        5
 I                        IMPACT
 T   ■ Green (1-5): Monitor   ■ Yellow (6-12): Mitigate
 Y   ■ Orange (13-19): Urgent ■ Red (20-25): Critical
```

### 4.3 Top 15 Risk Register Entries

**R-001 | Score: 20 | CRITICAL — Engine Memory Exhaustion**
- **Description:** LibreOffice and Chromium workers processing large files (50MB+ DOCX, complex HTML) may exhaust container memory limits, causing OOMKilled restarts and job loss.
- **Probability:** 4 | **Impact:** 5
- **Mitigation:** Implement file size limits per engine (Chromium: 10MB HTML, LibreOffice: 50MB DOCX). Memory cgroup limits set to 2GiB per worker pod. Pre-flight file size check before queue dispatch. Dead letter queue captures OOMKilled jobs.
- **Contingency:** Automatically route oversized jobs to a dedicated high-memory node pool (labeled `docforge.io/worker-class=high-memory`).

**R-002 | Score: 16 | HIGH — Chromium Zero-Day Exploits**
- **Description:** Chromium is a large attack surface. A new CVE could allow customer-supplied HTML to escape the gVisor sandbox.
- **Probability:** 4 | **Impact:** 4
- **Mitigation:** gVisor runtime (runsc) as primary defense. Chromium network access disabled (`--disable-web-security` NOT used; instead `--no-sandbox` replaced by namespace isolation). Trivy scans on every build. Auto-rebuild images on upstream CVE alerts via Dependabot.
- **Contingency:** Emergency rollback to pinned Chromium version within 1 hour via `kubectl set image` on worker deployment.

**R-003 | Score: 15 | HIGH — RabbitMQ Quorum Queue Corruption**
- **Description:** Split-brain scenario in 3-node RabbitMQ cluster could cause quorum queue corruption, resulting in message loss.
- **Probability:** 3 | **Impact:** 5
- **Mitigation:** Quorum queues require majority (2/3) for writes. `x-queue-type: quorum` enforced. Publisher confirms enabled. Separate DLQ for undeliverable messages. Daily `rabbitmq-diagnostics status` health checks.
- **Contingency:** Replay from PostgreSQL `conversion_jobs` table (source of truth). Jobs in `queued` state older than 5 minutes auto-requeued by reconciliation cron.

**R-004 | Score: 20 | CRITICAL — Stripe Webhook Key Compromise**
- **Description:** Leaked Stripe webhook signing secret allows attackers to forge billing events, granting free quota upgrades.
- **Probability:** 4 | **Impact:** 5
- **Mitigation:** Webhook secrets stored in Vault, not K8s secrets. Signature verification mandatory on every event (compare `Stripe-Signature` header). Idempotency keys prevent replay. Audit log on every billing state change.
- **Contingency:** Stripe webhook secret rotation is instant (Stripe dashboard + Vault update). Automated alert if billing state changes without corresponding Stripe event in audit log.

**R-005 | Score: 25 | CRITICAL — PostgreSQL Primary Failure at Scale**
- **Description:** PostgreSQL primary node failure during peak load causes service outage until replica promotion completes.
- **Probability:** 5 | **Impact:** 5
- **Mitigation:** RDS Multi-AZ with automatic failover (< 60s). PgBouncer connection pooling survives primary switch. Application retry logic (3 retries, 100ms backoff) handles transient connection errors. Read replicas for all SELECT workloads.
- **Contingency:** Pre-tested failover runbook. RTO target: 60s. Alert fires at 30s of DB unavailability.

**R-006 | Score: 12 | HIGH — S3 Object Expiration Deletes Active Files**
- **Description:** S3 lifecycle policy misconfiguration could delete conversion output files before customers download them.
- **Probability:** 4 | **Impact:** 3
- **Mitigation:** Lifecycle policy review in ARB checklist. Separate S3 paths: `outputs/active/` (7-day retention) vs `outputs/archived/` (30-day). File deletion only via application logic, never S3 lifecycle on active prefix. Terraform `lifecycle { prevent_destroy = true }` on S3 bucket resource.
- **Contingency:** S3 Versioning enabled — deleted objects recoverable within 30 days.

**R-007 | Score: 12 | HIGH — API Rate Limit Bypass via Header Manipulation**
- **Description:** Attackers may forge `X-Forwarded-For` headers to bypass IP-based rate limits at Kong gateway.
- **Probability:** 4 | **Impact:** 3
- **Mitigation:** Rate limiting keyed on authenticated API key (not IP) for authenticated routes. For unauthenticated routes, Kong configured with `config.hide_client_headers: false` and trusted proxy IPs explicitly listed in `real_ip_header` config. `X-Forwarded-For` only trusted from known load balancer IPs.
- **Contingency:** Emergency rate limit tightening via Kong Admin API (no restart required).

**R-008 | Score: 9 | MEDIUM — WeasyPrint CSS Rendering Differences**
- **Description:** WeasyPrint's CSS support lags Chromium. Customers migrating from wkhtmltopdf may see rendering regressions with complex CSS.
- **Probability:** 3 | **Impact:** 3
- **Mitigation:** Visual regression test suite (100 reference documents) run on every engine update. Rendering comparison tool available in dashboard for customers. Clear documentation of CSS support matrix per engine.
- **Contingency:** Engine selection API allows customers to override default engine selection.

**R-009 | Score: 5 | LOW — LibreOffice Font Substitution**
- **Description:** DOCX files using Windows-specific fonts (Calibri, Arial) may render with font substitution on Linux LibreOffice, causing layout shifts.
- **Probability:** 5 | **Impact:** 1
- **Mitigation:** Pre-bundle 40+ common Windows fonts in LibreOffice worker image. `fontconfig` configured to match common substitutions. Font embedding enabled in output PDFs.
- **Contingency:** Font override API option: customers can upload custom font files per conversion.

**R-010 | Score: 6 | MEDIUM — Webhook Delivery Failures**
- **Description:** Customer webhook endpoints may be unreachable, causing silent delivery failures.
- **Probability:** 3 | **Impact:** 2
- **Mitigation:** Webhook retry with exponential backoff: 30s, 2m, 5m, 30m, 1h, 6h, 24h. After 7 failures, webhook disabled and customer emailed. Dashboard shows delivery history and allows manual replay.
- **Contingency:** Polling API always available as fallback (`GET /v1/conversions/{id}`).

**R-011 | Score: 6 | MEDIUM — K8s Node Pool Exhaustion During Traffic Spike**
- **Description:** Sudden traffic spike (viral content, bot scraping) exhausts worker node pool capacity before cluster autoscaler provisions new nodes.
- **Probability:** 3 | **Impact:** 2
- **Mitigation:** HPA fires before node autoscaler needed. Pre-warmed spare capacity: maintain 20% headroom. Node autoscaler configured with 3-minute max provision time target. Priority-based queue ensures paying customers served first during saturation.
- **Contingency:** Emergency manual scaling: `kubectl scale deployment worker-chromium --replicas=50`. Circuit breaker rejects free-tier requests during saturation.

**R-012 | Score: 8 | MEDIUM — Third-party Dependency Supply Chain Attack**
- **Description:** Compromised npm or Go module could introduce malicious code into the build pipeline.
- **Probability:** 4 | **Impact:** 2
- **Mitigation:** `go.sum` lockfile enforced. npm `package-lock.json` committed. Dependabot PRs require human approval. Snyk scanning on all PRs. SLSA Level 2 build provenance for container images.
- **Contingency:** Immediate rollback to previous pinned version. Incident triggered to audit recent changes.

**R-013 | Score: 4 | LOW — gVisor Performance Overhead**
- **Description:** gVisor (runsc) adds ~15% CPU overhead vs runc, potentially pushing conversion times over SLA.
- **Probability:** 2 | **Impact:** 2
- **Mitigation:** gVisor performance benchmarked in Stage 2 before committing to production. Horizontal scaling compensates. Premium plan customers get dedicated worker pools with optimized resources.
- **Contingency:** gVisor ptrace mode (faster) as fallback; accept higher escape risk with compensating network controls.

**R-014 | Score: 2 | LOW — Stripe API Outage**
- **Description:** Stripe API unavailability prevents new subscription upgrades.
- **Probability:** 2 | **Impact:** 1
- **Mitigation:** Conversions continue at current plan level during Stripe outage (graceful degradation). Billing operations queued locally and replayed when Stripe recovers. Status page monitors Stripe's own status page.
- **Contingency:** Manual plan adjustment via admin API during extended Stripe outage.

**R-015 | Score: 3 | LOW — Schedule Slippage in Stage 3**
- **Description:** Billing integration complexity (Stripe webhooks, idempotency, proration logic) could push Stage 3 past 8-week target.
- **Probability:** 3 | **Impact:** 1
- **Mitigation:** Billing service stubbed from Stage 1 (all quota checks pass). Stripe integration in Stage 3 replaces stub. Buffer week built into Stage 3 sprint calendar. Senior engineer dedicated to billing service full-time.
- **Contingency:** Defer advanced billing features (proration, annual plans) to Stage 4. Launch with monthly subscription only.

### 4.4 Technical Debt Tracking

```yaml
# Technical debt is tracked as first-class Linear tickets tagged `tech-debt`
# Paydown schedule: 20% of each sprint capacity reserved for tech debt

# Example tech-debt register entry:
# TD-001: Remove wkhtmltopdf engine stub (added in Sprint 3, permanent fix in Sprint 7)
# TD-002: Replace polling-based webhook delivery with event-driven (Sprint 11 → Sprint 14)
# TD-003: Migrate from BasicAuth API key to PKCE OAuth flow (Sprint 12)
# TD-004: Add database query explain plan analysis (added ad hoc in Sprint 4)

# Tracking in Makefile:
make tech-debt-report:
    @echo "=== Open Technical Debt ==="
    @linear issue list --team docforge-engineering --label tech-debt --state open \
        --format json | jq -r '.[] | "[\(.identifier)] \(.title) (\(.estimate)pts)"'
```

### 4.5 Rollback Strategy Per Stage

**Stage-specific rollback runbook template:**

```bash
#!/bin/bash
# runbooks/rollback-service.sh
# Usage: ./rollback-service.sh <service-name> <previous-sha>
set -euo pipefail

SERVICE=$1
PREVIOUS_SHA=$2
NAMESPACE="docforge-system"

echo "🔄 Rolling back ${SERVICE} to ${PREVIOUS_SHA}..."

# Step 1: Annotate the rollback in PagerDuty
curl -s -X POST https://api.pagerduty.com/change_events \
  -H "Authorization: Token $PAGERDUTY_TOKEN" \
  -d "{\"routing_key\":\"$PAGERDUTY_KEY\",\"payload\":{\"summary\":\"Rollback: ${SERVICE} to ${PREVIOUS_SHA}\",\"timestamp\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}}"

# Step 2: Update image tag to previous SHA
kubectl set image deployment/${SERVICE} \
  ${SERVICE}=ghcr.io/docforge/${SERVICE}:${PREVIOUS_SHA} \
  -n ${NAMESPACE}

# Step 3: Wait for rollout
kubectl rollout status deployment/${SERVICE} -n ${NAMESPACE} --timeout=120s

# Step 4: Verify health checks pass
for i in {1..12}; do
  STATUS=$(kubectl get deployment ${SERVICE} -n ${NAMESPACE} -o jsonpath='{.status.conditions[?(@.type=="Available")].status}')
  if [ "$STATUS" == "True" ]; then
    echo "✅ ${SERVICE} is healthy"
    break
  fi
  echo "Waiting for health... attempt ${i}/12"
  sleep 5
done

# Step 5: Verify key metrics are within baseline
echo "📊 Check Grafana dashboard: https://grafana.internal/d/docforge-service?var-service=${SERVICE}"
echo "🔍 Check error rate in last 5 min:"
kubectl exec -n docforge-monitoring deploy/prometheus -- \
  promtool query instant 'rate(http_requests_total{service="'${SERVICE}'",status=~"5.."}[5m])'
```

**Blue-Green Deployment Configuration:**

```yaml
# k8s/deployments/api-gateway-blue-green.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api-gateway
  namespace: docforge-system
spec:
  replicas: 4
  strategy:
    blueGreen:
      activeService: api-gateway-active
      previewService: api-gateway-preview
      autoPromotionEnabled: false       # Manual promotion required
      scaleDownDelaySeconds: 300        # Keep blue running 5min after promotion
      prePromotionAnalysis:
        templates:
          - templateName: api-gateway-health
        args:
          - name: service-name
            value: api-gateway-preview
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
```

**Canary rollout for worker services:**

```yaml
# k8s/deployments/worker-chromium-canary.yaml  
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: worker-chromium
  namespace: docforge-workers
spec:
  strategy:
    canary:
      steps:
        - setWeight: 10     # 10% canary
        - pause: {duration: 5m}
        - analysis:
            templates:
              - templateName: conversion-success-rate
        - setWeight: 50     # 50% canary if analysis passes
        - pause: {duration: 10m}
        - setWeight: 100    # Full rollout
      canaryMetadata:
        labels:
          track: canary
      stableMetadata:
        labels:
          track: stable
```

### 4.6 Incident Classification & Response SLAs

```
INCIDENT CLASSIFICATION MATRIX
═══════════════════════════════════════════════════════════════════════════
│ Level │ Description                    │ Response │ Resolution │ Owner │
├───────┼────────────────────────────────┼──────────┼────────────┼───────┤
│  P0   │ Full service outage. All        │  5 min   │   1 hour   │ CTO + │
│       │ conversions failing. Data loss. │          │            │ Lead  │
├───────┼────────────────────────────────┼──────────┼────────────┼───────┤
│  P1   │ Partial outage. >25% error      │  15 min  │   4 hours  │ On-   │
│       │ rate. Billing broken. Auth down │          │            │ call  │
├───────┼────────────────────────────────┼──────────┼────────────┼───────┤
│  P2   │ Degraded performance. >2x       │  30 min  │  24 hours  │ On-   │
│       │ latency. Single engine down.    │          │            │ call  │
├───────┼────────────────────────────────┼──────────┼────────────┼───────┤
│  P3   │ Minor issue. Single customer.   │   2 hrs  │  72 hours  │ Team  │
│       │ Cosmetic dashboard bug.         │          │            │       │
├───────┼────────────────────────────────┼──────────┼────────────┼───────┤
│  P4   │ Feature request. Documentation  │  1 week  │  Backlog   │ PM    │
│       │ error. Enhancement.             │          │            │       │
═══════════════════════════════════════════════════════════════════════════

P0/P1 Incident Response Steps:
  1. Page on-call via PagerDuty (auto-triggered by alert)
  2. Open incident Slack channel: #incident-YYYY-MM-DD-NNN
  3. Assign Incident Commander (IC) and Communications Lead
  4. IC posts first status update within 5 min
  5. Status page update: https://status.docforge.io
  6. Mitigation (rollback, circuit break, scale up)
  7. Resolution confirmed by metrics returning to baseline
  8. Post-mortem scheduled within 48 hours
  9. Post-mortem published within 5 business days
```

### 4.7 Decision Log Template

```markdown
# Architecture Decision Record — ADR-{NNN}
**Title:** {One-line description}
**Date:** {YYYY-MM-DD}
**Status:** [Proposed | Accepted | Deprecated | Superseded by ADR-XXX]
**Deciders:** {Names/roles}

## Context
What is the issue we're deciding on? What constraints exist?

## Decision
What decision was made?

## Rationale
Why was this option chosen over alternatives?

## Alternatives Considered
| Option | Pros | Cons | Why Rejected |
|--------|------|------|---------------|

## Consequences
**Positive:** What gets better?
**Negative:** What gets worse? (Technical debt incurred?)
**Neutral:** What changes without clear valence?

## Review Trigger
Under what circumstances should this decision be revisited?

---

## Example: ADR-001 — RabbitMQ over Kafka for Job Queuing
**Date:** 2024-01-15 | **Status:** Accepted
**Deciders:** CTO, Lead Backend, Lead Infra

**Context:** DocForge needs a message broker for job dispatch. Primary workload is task queuing
(not event streaming). Max throughput requirement is ~1,000 conversions/minute at GA scale.

**Decision:** Use RabbitMQ with quorum queues.

**Rationale:** Conversion jobs require per-message acknowledgment, dead letter queues,
priority lanes (free vs paid), and TTL — all native RabbitMQ features. Kafka's log-based
model adds complexity without benefit at our scale.

**Review Trigger:** If throughput requirements exceed 10,000 jobs/minute or if event
sourcing patterns are needed for audit log requirements.
```

---

## 5. Summary Quality Gate Flowchart

```
        QUALITY GATE FLOW — FEATURE TO PRODUCTION
        ════════════════════════════════════════════

  Developer pushes code
         │
         ▼
  ┌──────────────────┐
  │  Pre-merge CI    │  (< 5 min)
  │  ─────────────── │
  │  • Lint + format │
  │  • Unit tests    │
  │  • Semgrep SAST  │
  │  • Build image   │◄── FAIL: PR blocked
  └────────┬─────────┘
           │ PASS
           ▼
  ┌──────────────────┐
  │  PR Review Gate  │
  │  ─────────────── │
  │  ≥2 approvals    │
  │  Security review │◄── FAIL: PR blocked
  │  (if sensitive)  │
  └────────┬─────────┘
           │ APPROVED
           ▼
  ┌──────────────────┐
  │  Merge to main   │
  │  ─────────────── │
  │  Integration CI  │
  │  Testcontainers  │◄── FAIL: Auto-revert + alert
  │  Trivy scan      │
  └────────┬─────────┘
           │ PASS
           ▼
  ┌──────────────────┐
  │  Deploy Staging  │
  │  ─────────────── │
  │  Smoke tests     │
  │  Pact contracts  │◄── FAIL: Slack alert, rollback
  │  Basic load test │
  └────────┬─────────┘
           │ PASS
           ▼
  ┌──────────────────┐
  │  Stage Gate ARB  │  (End of stage only)
  │  ─────────────── │
  │  Architecture ✓  │
  │  Security ✓      │◄── FAIL: Stage blocked
  │  Performance ✓   │
  │  OKR review ✓    │
  └────────┬─────────┘
           │ SIGNED OFF
           ▼
  ┌──────────────────┐
  │  Canary Deploy   │  (10% → 50% → 100%)
  │  ─────────────── │
  │  Error rate < 1% │
  │  Latency OK      │◄── FAIL: Auto-rollback
  │  Analysis pass   │
  └────────┬─────────┘
           │ PASS
           ▼
        PRODUCTION
```

---

## Conclusion

This framework is designed to be living documentation. Every sprint, the team lead should review the risk register, update OKR progress, and confirm the testing pyramid is being honored. The overhead of running this system — roughly 3–4 hours per engineer per sprint — pays for itself the first time a rollback runbook is needed at 2 AM, or when a chaos experiment reveals a queue replay bug before it affects a paying customer.

The most important cultural norm to establish from Sprint 1: **Definition of Done is not negotiable**. A feature that ships without tests, without runbooks, or without security review is not done — it is a risk that has been deferred. In a system where customers trust DocForge with their document workflows, that trust is earned through the discipline reflected in every row of the risk register and every green CI badge.


---

# Section 10: Team Structure, Staffing & Organization

## Overview

Building DocForge from a founding team to a scaled organization is as complex as the technical architecture itself. Team structure decisions compound over time — a bad hire at Stage 0 or a premature specialization at Stage 2 can create coordination debt that slows you down for 18 months. This section provides a week-by-week, role-by-role organizational blueprint that maps directly to the technical stages defined in prior sections.

The core thesis: **team topology must mirror system topology**. As DocForge's microservices decompose from a monolith into specialized services (Conversion Orchestrator, Engine Manager, Worker Pool, etc.), the team must decompose correspondingly — but never faster than the architecture justifies it. Premature specialization creates silos without sufficient surface area to justify them.

---

## 10.1 Organizational Principles

Before diving into headcounts, establish these non-negotiable principles:

```
PRINCIPLE 1: Two-Pizza Rule enforced until Stage 4
  → No team larger than 8 people. Split before you hit 9.

PRINCIPLE 2: Cognitive Load Budgets (Team Topologies framework)
  → Each team owns <= 3 services with clear bounded contexts
  → Platform teams reduce cognitive load for stream-aligned teams

PRINCIPLE 3: On-Call Rotation Minimum
  → No service goes to production without 3+ engineers who can own it
  → On-call before going live, never after the incident

PRINCIPLE 4: Embedded Security
  → Security is a function, not a team, until Stage 4
  → Every engineer completes OWASP Top 10 training before merge access

PRINCIPLE 5: RFC-Driven Architecture
  → All significant technical decisions require an RFC
  → RFCs are public to all engineers regardless of team
```

---

## 10.2 Stage 0 — Founding Team (6–8 People)

**Timeline: Months 1–6 | Budget: ~$1.2M–$1.8M annual burn**

### Org Chart — Stage 0

```
                    ┌─────────────────────┐
                    │   CTO / Co-Founder  │
                    │  (Technical Vision, │
                    │   Architecture,     │
                    │   Hands-on Eng)     │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
┌─────────┴────────┐ ┌────────┴────────┐ ┌────────┴────────┐
│  Staff Backend   │ │  Staff Backend  │ │ Full-Stack / FE │
│  Engineer #1     │ │  Engineer #2    │ │  Engineer       │
│ (API, Orch,      │ │ (Workers, Queue │ │ (Dashboard, API │
│  Auth)           │ │  RabbitMQ)      │ │  Explorer)      │
└──────────────────┘ └─────────────────┘ └─────────────────┘
          │                    │
┌─────────┴────────┐ ┌────────┴────────┐
│  DevOps/Platform │ │  CEO/Co-Founder │
│  Engineer        │ │  (GTM, Sales,   │
│ (K8s, Terraform, │ │   Fundraising)  │
│  CI/CD, Infra)   │ └─────────────────┘
└──────────────────┘
          │
┌─────────┴────────┐
│  QA / SDET       │
│  (Contract)      │
│  Part-time       │
└──────────────────┘
```

### Role Definitions — Stage 0

#### CTO / Co-Founder
```yaml
title: Chief Technology Officer
reports_to: Board / CEO
level: Executive

responsibilities:
  - Own the entire technical architecture (all 8 microservices)
  - Write production code: API Gateway, Auth Service, Orchestrator
  - Hire the first 4 engineers (technical bar-setting)
  - Define RFC process, coding standards, PR review norms
  - On-call for all production incidents
  - Represent technology to investors and enterprise prospects

skills_required:
  - 10+ years backend, 5+ years distributed systems
  - Go or TypeScript at production scale
  - Kubernetes cluster administration (not just usage)
  - Prior startup experience (0→1 at minimum)
  - Security mindset: threat modeling, OWASP, secrets management

compensation_range: $180k–$220k + 3–6% equity
```

#### Staff Backend Engineer #1 — Core Services
```yaml
title: Staff Software Engineer — Core Platform
reports_to: CTO
level: Staff (L6 equivalent)

responsibilities:
  - Own: API Gateway (Kong config + plugins), Auth Service (JWT/OAuth),
    Billing Service (Stripe integration), Webhook Service
  - Design PostgreSQL schema: conversions, users, api_keys, webhooks tables
  - Implement PgBouncer connection pooling configuration
  - Write integration test suite for all owned services
  - On-call rotation participant

technology_ownership:
  primary: [Go, PostgreSQL, Kong, Stripe SDK]
  secondary: [Redis, Docker, gRPC]

compensation_range: $160k–$190k + 0.5–1.5% equity
```

#### Staff Backend Engineer #2 — Conversion Engine
```yaml
title: Staff Software Engineer — Conversion Engine
reports_to: CTO
level: Staff (L6 equivalent)

responsibilities:
  - Own: Conversion Orchestrator, Engine Manager, Worker Pool architecture
  - Implement all 5 conversion engines (Chromium, WeasyPrint, Paged.js,
    wkhtmltopdf, LibreOffice) with gVisor sandboxing
  - Design and implement RabbitMQ topology: 3 priority queues, DLQ,
    quorum queue configuration
  - Implement 10-state worker state machine
  - Define exponential backoff retry logic (1s→16s, max 3 retries)
  - Storage Service: S3 upload/download, lifecycle policies

technology_ownership:
  primary: [Go, RabbitMQ, gVisor, Docker, S3]
  secondary: [Puppeteer, LibreOffice CLI, TypeScript]

compensation_range: $160k–$190k + 0.5–1.5% equity
```

#### DevOps / Platform Engineer
```yaml
title: Senior DevOps / Platform Engineer
reports_to: CTO
level: Senior (L5 equivalent)

responsibilities:
  - Build and maintain Kubernetes clusters (GKE or EKS)
  - All Terraform IaC: VPC, subnets, K8s node pools, RDS, ElastiCache
  - CI/CD pipelines: GitHub Actions → Docker build → Helm deploy
  - 3-zone network architecture (Public/DMZ/Private) implementation
  - Prometheus + Grafana + ELK stack deployment and dashboards
  - mTLS between services using cert-manager + Linkerd
  - HPA configuration: queue depth + CPU metrics
  - Secret management: HashiCorp Vault or AWS Secrets Manager

technology_ownership:
  primary: [Kubernetes, Terraform, Helm, GitHub Actions]
  secondary: [Prometheus, Grafana, Elasticsearch, Linkerd]

compensation_range: $140k–$170k + 0.3–0.8% equity
```

### Stage 0 RACI Matrix

```
┌─────────────────────────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ Deliverable                 │ CTO      │ BE Eng#1 │ BE Eng#2 │ DevOps   │ FE Eng   │
├─────────────────────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ System Architecture RFC     │ A/R      │ C        │ C        │ C        │ I        │
│ K8s Cluster Setup           │ A        │ I        │ I        │ R        │ I        │
│ API Gateway (Kong)          │ A        │ R        │ I        │ C        │ I        │
│ Auth Service                │ A        │ R        │ I        │ I        │ I        │
│ Conversion Orchestrator     │ A        │ C        │ R        │ I        │ I        │
│ Engine Manager + Workers    │ A        │ I        │ R        │ C        │ I        │
│ RabbitMQ Topology           │ A        │ I        │ R        │ C        │ I        │
│ PostgreSQL Schema           │ A        │ R        │ C        │ I        │ I        │
│ CI/CD Pipeline              │ A        │ C        │ C        │ R        │ I        │
│ Monitoring Stack            │ A        │ I        │ I        │ R        │ I        │
│ Developer Dashboard         │ A        │ I        │ I        │ I        │ R        │
│ Stripe Billing Integration  │ A        │ R        │ I        │ I        │ C        │
│ Security Baseline (mTLS)    │ A        │ C        │ C        │ R        │ I        │
└─────────────────────────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
R=Responsible, A=Accountable, C=Consulted, I=Informed
```

### Stage 0 Interview Pipeline

For Staff Backend Engineers at Stage 0, the bar must be exceptionally high. Every early hire has outsized leverage:

```
INTERVIEW PIPELINE — Staff Backend Engineer

Week 1: Recruiter Screen (30 min)
  → Culture fit, compensation alignment, timeline
  → Eliminates: misaligned expectations, notice period conflicts

Week 1: CTO Technical Screen (60 min)
  → System design: "Design a distributed PDF conversion queue"
  → Expected answers: queue depth-based autoscaling, DLQ handling,
    idempotency keys, worker state machines
  → Eliminates: surface-level knowledge

Week 2: Async Take-Home (4–6 hours, paid $200)
  → Implement a minimal conversion worker in Go:
    • Consumes from AMQP queue
    • Executes a shell command (mock conversion)
    • Reports status via callback URL
    • Handles retries with exponential backoff
    • Includes unit tests with >80% coverage
  → Rubric: code quality, error handling, test quality,
    observability (structured logging), graceful shutdown

Week 2: Technical Deep-Dive (90 min, 2 interviewers)
  → Walk through take-home code
  → Distributed systems: CAP theorem, exactly-once delivery tradeoffs
  → Go-specific: goroutine lifecycle, context cancellation, pprof
  → Database: PostgreSQL query planning, index design, connection pooling

Week 3: Architecture Whiteboard (60 min, CTO)
  → "Walk me through how you'd implement the 10-state worker state
     machine with retry logic and dead-letter handling"
  → Looking for: state transition guards, idempotency, observability hooks

Week 3: Values/Culture Interview (45 min, CEO)
  → Ownership mentality, startup adaptability, communication style

Week 3: Reference Checks (2 professional references)

Offer → Target D-14 from first screen
```

---

## 10.3 Stage 1 — Product-Market Fit (8–10 People)

**Timeline: Months 7–12 | Budget: ~$2M–$2.8M annual burn**

### New Hires at Stage 1

```
Hire #5: Senior Backend Engineer (TypeScript/Node.js)
  → Timing: Month 7
  → Focus: Webhook Service hardening, async job status streaming,
    API v1 completeness (POST /v1/conversions, GET /v1/conversions/{id})
  → Why now: CTO and Staff Engineers need to focus on scale, not feature work

Hire #6: Product Manager
  → Timing: Month 8
  → Focus: Conversion funnel analytics, pricing page A/B tests,
    customer discovery interviews, roadmap prioritization
  → Why now: Engineers are making product decisions, which is unsustainable

Hire #7: QA Engineer (SDET)
  → Timing: Month 9 (convert contractor to FTE)
  → Focus: E2E test suite (Playwright), load testing (k6), API contract tests
  → Why now: Regression rate increasing as codebase grows

Hire #8: Senior Frontend Engineer
  → Timing: Month 10
  → Focus: Developer dashboard, API key management UI, conversion history,
    usage analytics charts, billing management
  → Why now: Full-Stack Engineer is bottlenecked; FE work is blocking
    customer activation
```

### Stage 1 Org Chart

```
                    ┌─────────────────────┐
                    │   CTO / Co-Founder  │
                    └──────────┬──────────┘
                               │
     ┌─────────────┬───────────┼───────────┬─────────────┐
     │             │           │           │             │
┌────┴────┐  ┌─────┴────┐ ┌───┴────┐ ┌────┴────┐ ┌─────┴────┐
│Staff BE │  │Staff BE  │ │Sr. BE  │ │DevOps   │ │Sr. FE    │
│Eng #1   │  │Eng #2    │ │Eng #3  │ │Eng      │ │Eng       │
│(Core)   │  │(Conv.)   │ │(API/WH)│ │         │ │(Dashboard│
└─────────┘  └──────────┘ └────────┘ └─────────┘ └──────────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
               ┌────┴────┐          ┌─────┴────┐
               │  PM     │          │  SDET    │
               │(Roadmap,│          │(E2E, Load│
               │ Customer│          │ Testing) │
               │ Insights│          └──────────┘
               └─────────┘
```

---

## 10.4 Stage 2 — Revenue Growth (10–14 People)

**Timeline: Months 13–24 | Budget: ~$3M–$4.5M annual burn**

### New Hires at Stage 2

```
Hire #9:  Engineering Manager (EM)
  → Timing: Month 13
  → Why: CTO spending 40%+ on people management; needs to return to
    architecture and strategic technical work
  → Scope: Manages Backend + QA (5–6 reports), owns delivery process,
    runs 1:1s, performance reviews, hiring pipelines

Hire #10: Senior Backend Engineer (Go)
  → Timing: Month 14
  → Focus: Storage Service hardening, S3 multipart upload, CDN integration,
    file retention policies, storage cost optimization

Hire #11: Product Designer
  → Timing: Month 15
  → Focus: Design system, developer experience audit, onboarding flow,
    API documentation UX, conversion result preview UI

Hire #12: Data Engineer (Part-time → FTE)
  → Timing: Month 18
  → Focus: Analytics pipeline (Segment → BigQuery/Snowflake),
    conversion funnel metrics, revenue attribution, cohort analysis,
    Metabase dashboards for Product and Sales

Hire #13: Senior DevOps / SRE
  → Timing: Month 20
  → Focus: SLO definition, error budget tracking, runbook creation,
    disaster recovery testing, multi-region planning

Hire #14: Security Engineer (AppSec)
  → Timing: Month 22 (can start as contractor at Month 18)
  → Focus: Penetration testing, OWASP Top 10 remediation, SOC 2 Type I
    evidence collection, secret scanning in CI/CD, gVisor audit
```

### Stage 2 RACI Matrix

```
┌──────────────────────────────┬────┬────┬────┬────┬────┬────┬────┬────┐
│ Deliverable                  │CTO │EM  │BE1 │BE2 │BE3 │SRE │Sec │PM  │
├──────────────────────────────┼────┼────┼────┼────┼────┼────┼────┼────┤
│ SLO Definition               │ A  │ C  │ I  │ I  │ I  │ R  │ C  │ C  │
│ SOC 2 Type I Readiness       │ A  │ C  │ I  │ I  │ I  │ C  │ R  │ I  │
│ Multi-engine Routing Logic   │ A  │ C  │ C  │ R  │ I  │ I  │ I  │ C  │
│ Storage Cost Optimization    │ C  │ A  │ I  │ I  │ R  │ C  │ I  │ I  │
│ Analytics Pipeline           │ I  │ A  │ I  │ I  │ I  │ I  │ I  │ R  │
│ API v2 Design                │ A  │ C  │ R  │ C  │ C  │ I  │ C  │ R  │
│ Disaster Recovery Plan       │ A  │ C  │ I  │ C  │ I  │ R  │ C  │ I  │
│ Enterprise Auth (SAML/OIDC)  │ A  │ C  │ R  │ I  │ I  │ I  │ C  │ C  │
│ Pricing Page Optimization    │ I  │ I  │ I  │ I  │ I  │ I  │ I  │ A/R│
└──────────────────────────────┴────┴────┴────┴────┴────┴────┴────┴────┘
```

---

## 10.5 Stage 3 — Market Expansion (14–18 People)

**Timeline: Months 25–36 | Budget: ~$5M–$7M annual burn**

### Team Splits at Stage 3

This is the critical inflection point where a single engineering team becomes multiple teams. The split should follow **domain boundaries** that mirror the microservice topology:

```
        BEFORE Stage 3 Split                    AFTER Stage 3 Split
        (One Team, ~12 Eng)                     (Three Teams, ~16 Eng)

    ┌──────────────────────┐         ┌──────────────────────────────────────┐
    │    Engineering       │         │                                      │
    │    (Everyone)        │   →     │  Team Forge (Platform/Core)          │
    │                      │         │  ├── Auth, API Gateway, Billing       │
    │  CTO coordinates     │         │  └── 4 Engineers + EM                │
    │  all work            │         │                                      │
    └──────────────────────┘         │  Team Crucible (Conversion Engine)   │
                                     │  ├── Orchestrator, Workers, Queue     │
                                     │  └── 4 Engineers + Tech Lead          │
                                     │                                      │
                                     │  Team Anvil (Platform/Infra)         │
                                     │  ├── K8s, CI/CD, SRE, Security       │
                                     │  └── 3 Engineers + SRE Lead          │
                                     │                                      │
                                     │  Team Polish (Product/FE)            │
                                     │  ├── Dashboard, Designer, PM         │
                                     │  └── 3 Engineers + PM                │
                                     └──────────────────────────────────────┘
```

### New Hires at Stage 3

```
Hire #15: Tech Lead — Conversion Engine (Team Crucible)
  → Timing: Month 26
  → Internal promotion preferred (Staff BE Eng #2)
  → New focus: Engine performance benchmarks, multi-region worker pools,
    advanced routing (CSS paged media detection, engine selection heuristics)

Hire #16: Senior Backend Engineer (Go)
  → Timing: Month 27
  → Join Team Forge: API v2, rate limiting advanced rules, usage metering
    at nanosecond precision, webhook retry analytics

Hire #17: Mid-Level Frontend Engineer
  → Timing: Month 28
  → Join Team Polish: API playground (interactive Swagger-like UI),
    conversion preview component, usage dashboard charting (Recharts)

Hire #18: Engineering Manager #2
  → Timing: Month 30
  → Manages Team Crucible + Team Anvil
  → EM #1 focuses on Team Forge + Team Polish
  → CTO focuses on architecture, hiring, technical strategy
```

---

## 10.6 Stage 4 — Enterprise Entry (16–22 People)

**Timeline: Months 37–48 | Budget: ~$7M–$10M annual burn**

### Stage 4 Org Chart

```
┌────────────────────────────────────────────────────────────────────────┐
│                              CTO                                       │
│                    (Architecture, Strategy, Hiring)                    │
└──────────────────────────────┬─────────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
┌───────┴──────┐      ┌────────┴──────┐      ┌───────┴──────┐
│ Engineering  │      │ Engineering   │      │  Director of │
│ Manager #1   │      │ Manager #2    │      │  Platform    │
│              │      │               │      │  Engineering │
│ Team Forge   │      │ Team Crucible │      │  (SRE+Sec)   │
│ Team Polish  │      │ Team Anvil    │      │              │
└──────┬───────┘      └──────┬────────┘      └──────┬───────┘
       │                     │                      │
  6 Engineers            7 Engineers            4 Engineers
  1 PM, 1 Designer       1 Tech Lead            1 Sec Eng
```

### New Hires at Stage 4

```
Hire #19: Director of Platform Engineering
  → Timing: Month 37
  → Scope: SRE team, Security Engineering, Infrastructure
  → Background: Ex-Google SRE or similar hyperscaler platform background
  → Key deliverables: 99.99% uptime SLO, SOC 2 Type II certification,
    multi-region active-active deployment architecture

Hire #20: Security Engineer #2 (CloudSec focus)
  → Timing: Month 38
  → Focus: AWS/GCP security posture (SecurityHub, GuardDuty, CloudTrail
    analysis), K8s RBAC audit, network policy enforcement,
    vulnerability management program, DAST in CI/CD

Hire #21: Staff SRE
  → Timing: Month 40
  → Focus: Multi-region traffic management (global load balancing),
    chaos engineering program (Chaos Monkey for K8s), capacity planning
    models, SLO automation

Hire #22: Enterprise Solutions Engineer
  → Timing: Month 42
  → Focus: Enterprise integration support, custom webhook configurations,
    SSO/SAML setup assistance, SLA negotiation support
  → Bridge between Sales and Engineering
```

---

## 10.7 Stage 5 — Scale (18–24 People)

**Timeline: Months 49–60 | Budget: ~$10M–$15M annual burn**

### Stage 5 Key Additions

```
Hire #23: VP of Engineering
  → Timing: Month 49
  → Trigger: CTO spending >50% on people/process; needs to return to
    Chief Architect role as product complexity demands architectural depth
  → Scope: All Engineering Managers report to VP Eng
  → CTO scope shifts to: 3-year technical vision, external evangelism,
    M&A technical due diligence, board-level technical reporting

Hire #24: Staff Engineer — Distributed Systems
  → Timing: Month 51
  → Focus: Cross-team technical leadership, distributed tracing
    deep-dives, performance optimization (p99 latency reduction),
    RFC review board member

Hire #25–27: Three Mid-Level Backend Engineers
  → Timing: Months 52–55
  → Distributed across Team Forge, Team Crucible based on roadmap needs
  → Focus: Feature velocity, technical debt reduction (20% of sprint capacity)

Hire #28: Data Engineer #2
  → Timing: Month 54
  → Focus: Real-time analytics pipeline (Kafka → ClickHouse),
    conversion performance metrics per engine, pricing optimization
    models, churn prediction
```

---

## 10.8 Stage 6 — Market Leader (24–35 People)

**Timeline: Months 61–84 | Budget: ~$18M–$28M annual burn**

### Stage 6 Org Chart

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                    CTO                                          │
│              (Technical Vision, Architecture Governance, Innovation)            │
└─────────────────────────────────────┬───────────────────────────────────────────┘
                                      │
              ┌───────────────────────┴───────────────────────┐
              │                                               │
    ┌─────────┴─────────┐                         ┌──────────┴──────────┐
    │  VP Engineering   │                         │  Director of        │
    │  (Delivery,       │                         │  Platform & Infra   │
    │   People, Process)│                         │  (SRE, Sec, Data)   │
    └─────────┬─────────┘                         └──────────┬──────────┘
              │                                              │
   ┌──────────┼──────────┬───────────┐          ┌───────────┼───────────┐
   │          │          │           │          │           │           │
 EM#1       EM#2       EM#3        EM#4       SRE        Sec          Data
   │          │          │           │        Team       Team         Team
Forge      Crucible   Anvil+     Mobile/     4 Eng      3 Eng        3 Eng
 Team       Team      Platform   SDK Team
 6 Eng     7 Eng      5 Eng      4 Eng
```

### New Teams at Stage 6

```
Team SDK (New at Stage 6):
  → Focus: Official SDKs for Python, Node.js, PHP, Ruby, Java
  → 3 Backend Engineers + 1 Tech Writer
  → Why: Enterprise adoption blocked by SDK quality;
    hand-rolled client libraries create support burden

Team Mobile (New at Stage 6):
  → Focus: iOS/Android SDKs for mobile document workflows
  → 2 Mobile Engineers (React Native or native)
  → Why: B2B mobile document workflows represent 15% of enterprise asks

Data Platform Team (Formalized):
  → Focus: Internal analytics, ML-driven engine selection,
    anomaly detection for conversion failures
  → 3 Data Engineers + 1 ML Engineer
```

---

## 10.9 Team Growth Timeline

```
 HEADCOUNT GROWTH ACROSS STAGES

 Stage 0    ████████░░░░░░░░░░░░░░░░░░░░░░░░░░  6–8   (Months 1–6)
 Stage 1    ████████████░░░░░░░░░░░░░░░░░░░░░░  8–10  (Months 7–12)
 Stage 2    ████████████████████░░░░░░░░░░░░░░  10–14 (Months 13–24)
 Stage 3    ████████████████████████████░░░░░░  14–18 (Months 25–36)
 Stage 4    ████████████████████████████████░░  16–22 (Months 37–48)
 Stage 5    ████████████████████████████████░░  18–24 (Months 49–60)
 Stage 6    ████████████████████████████████████ 24–35 (Months 61–84)

 KEY HIRING TRIGGERS:
 │
 ├─ Month 7:  First PM (product decisions decoupled from engineering)
 ├─ Month 9:  SDET FTE (test coverage gates before production)
 ├─ Month 13: First EM (CTO delegation required)
 ├─ Month 18: Security contractor → FTE (SOC 2 timeline)
 ├─ Month 26: Team split (cognitive load threshold hit)
 ├─ Month 37: Director Platform (multi-region SLO accountability)
 └─ Month 49: VP Engineering (CTO capacity constraint)
```

---

## 10.10 Team Topology Model

DocForge adopts the **Team Topologies** framework (Skelton & Pais) with four interaction modes:

### Team Types

```
┌─────────────────────────────────────────────────────────────────────┐
│                     DOCFORGE TEAM TOPOLOGIES                        │
├─────────────────────┬───────────────────────────────────────────────┤
│ STREAM-ALIGNED      │ Team Forge (Core API/Auth/Billing)            │
│ TEAMS               │ Team Crucible (Conversion Engine)             │
│                     │ Team Polish (Product/FE)                      │
│                     │ Team SDK (Developer SDKs)                     │
├─────────────────────┼───────────────────────────────────────────────┤
│ PLATFORM TEAM       │ Team Anvil (K8s, Terraform, CI/CD, Observ.)  │
│                     │ Provides: deploy pipelines, monitoring,       │
│                     │   secrets management as self-service          │
│                     │ Interaction mode: X-as-a-Service              │
├─────────────────────┼───────────────────────────────────────────────┤
│ ENABLING TEAM       │ Security Engineering (AppSec + CloudSec)      │
│                     │ Data Engineering (Analytics platform)         │
│                     │ Interaction mode: Facilitation (temporary     │
│                     │   collaboration, then self-service)           │
├─────────────────────┼───────────────────────────────────────────────┤
│ COMPLICATED-        │ Staff Engineer Guild (Architecture RFC board, │
│ SUBSYSTEM TEAM      │ distributed systems guidance, engine perf.)   │
│                     │ Interaction mode: Consulted on demand         │
└─────────────────────┴───────────────────────────────────────────────┘
```

### Interaction Mode Rules

```yaml
# team-interaction-modes.yaml
# Reviewed quarterly at Engineering All-Hands

interactions:
  - from: team-forge
    to: team-anvil
    mode: x-as-a-service
    service_catalog:
      - deploy-pipeline
      - secrets-rotation
      - log-aggregation
      - alert-routing
    sla: "deployment in < 15min, P1 infra response in < 30min"

  - from: team-crucible
    to: team-anvil
    mode: x-as-a-service
    service_catalog:
      - worker-hpa-configuration
      - gvisor-sandbox-templates
      - queue-depth-dashboards

  - from: security-team
    to: team-forge
    mode: facilitation
    duration: "Q1 2025: OWASP remediation sprint (6 weeks)"
    exit_criteria: "all HIGH/CRITICAL findings resolved, DAST integrated"

  - from: staff-engineer-guild
    to: any-team
    mode: collaboration
    trigger: "RFC requires cross-cutting architectural decision"
    max_duration: "2 week collaborative design sprint"
```

---

## 10.11 Communication Patterns

### Meeting Cadence by Stage

```
STAGE 0–1: Full Team (6–10 people)
  Daily:    Engineering standup (15 min, async-first after Month 4)
  Weekly:   Company all-hands (30 min: metrics, blockers, decisions)
  Weekly:   Architecture review (60 min: RFCs, system design)
  Monthly:  Retrospective (90 min: process improvement)
  Monthly:  1:1s (CTO ↔ each engineer, 30 min)

STAGE 2–3: Multi-Team (10–18 people)
  Daily:    Per-team standups (15 min, async in Slack)
  Weekly:   Cross-team sync (30 min: dependencies, blockers)
  Weekly:   PM/Eng sync (60 min: roadmap refinement, sprint planning)
  Weekly:   CTO Architecture Office Hours (open, async-first)
  Bi-weekly: Engineering All-Hands (45 min: demos, metrics, hiring)
  Monthly:  EM/CTO 1:1 (60 min: team health, performance, growth)
  Quarterly: Engineering Offsite (2 days: strategy, architecture, culture)

STAGE 4+: Large Team (18–35 people)
  Daily:    Team-level standups only
  Weekly:   EM-CTO leadership sync (60 min)
  Weekly:   Cross-team leads (Tech Leads + Staff, 45 min)
  Bi-weekly: Engineering All-Hands (30 min)
  Monthly:  Skip-level 1:1s (VP Eng ↔ ICs, rotating)
  Quarterly: Engineering Summit (2 days: technical roadmap, team demos)
```

### RFC Process

Every significant technical decision must go through an RFC. This is mandatory from Day 1:

```markdown
# RFC Template: docforge-rfcs/RFC-XXXX-title.md

## RFC-XXXX: [Title]

**Status:** Draft | Under Review | Accepted | Rejected | Superseded
**Author:** @github-handle
**Reviewers:** @staff-eng-1, @cto (required), [relevant team leads]
**Created:** YYYY-MM-DD
**Resolved:** YYYY-MM-DD

## Problem Statement
<!-- What problem are we solving? Why now? -->

## Background & Context
<!-- Prior art, related systems, current state -->

## Proposed Solution
<!-- Technical design, APIs, data models, diagrams -->

## Alternatives Considered
<!-- At least 2 alternatives with tradeoffs -->

## Implementation Plan
<!-- Phased rollout, milestones, owner per milestone -->

## Risks & Mitigations
<!-- Security, performance, operational, rollback plan -->

## Metrics for Success
<!-- How do we know this worked? SLO impact? -->

## Review Checklist
- [ ] Security review completed (AppSec engineer signed off)
- [ ] SRE review completed (operational runbook exists)
- [ ] Database migration reviewed (PgBouncer compatibility checked)
- [ ] API contract reviewed (backward compatibility maintained)
- [ ] Load test plan exists for performance-sensitive changes

## Approval
| Reviewer | Decision | Date | Notes |
|---------|---------|------|-------|
| @cto | Approve/Reject | | |
| @staff-eng | Approve/Reject | | |
```

---

## 10.12 Knowledge Sharing Infrastructure

```
KNOWLEDGE SHARING STACK:

1. RFCs (GitHub: docforge-org/rfcs repo)
   → All significant decisions documented
   → Searchable, version-controlled, linked from code comments
   → "Why" preserved, not just "what"

2. Architecture Decision Records (ADRs)
   → Embedded in each service repo: /docs/adr/NNNN-title.md
   → Lightweight format for small decisions that don't need RFC
   → Template: Context, Decision, Consequences

3. Tech Talks (Bi-weekly, 30 min)
   → Any engineer can present: new library, incident post-mortem,
     research paper, conference talk summary
   → Recorded to Loom, linked in #eng-tech-talks Slack channel
   → Goal: cross-pollinate ideas across teams

4. Runbooks (GitBook or Confluence)
   → Every production service: startup, shutdown, scaling, debugging
   → Every alert: severity, investigation steps, escalation path
   → Every on-call scenario: runbook link in PagerDuty alert body

5. Incident Post-Mortems (Mandatory for P0/P1)
   → Blameless format
   → Published within 72 hours of incident resolution
   → Tracked in incident-db (GitHub Issues with 'postmortem' label)
   → Action items assigned to DRIs with due dates

6. Documentation Standards
   → Every API endpoint: OpenAPI 3.1 spec (auto-generated from code)
   → Every service: README with: purpose, dependencies, local setup,
     environment variables, health check endpoints, runbook links
   → Every database table: schema comment explains business purpose
```

---

## 10.13 Hiring Process Standardization

### Interview Rubric — Engineering Levels

```
LEVEL CALIBRATION RUBRIC (L4=Mid, L5=Senior, L6=Staff)

┌─────────────────────┬──────────────────┬──────────────────┬──────────────────┐
│ Dimension           │ L4 (Mid)         │ L5 (Senior)      │ L6 (Staff)       │
├─────────────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Coding              │ Completes medium │ Completes hard   │ Identifies design│
│                     │ LeetCode cleanly │ problems, drives │ flaws, proposes  │
│                     │ with guidance    │ to optimal sol'n │ superior approach│
├─────────────────────┼──────────────────┼──────────────────┼──────────────────┤
│ System Design       │ Designs single   │ Designs complete │ Identifies scale │
│                     │ service with     │ system, handles  │ failure modes,   │
│                     │ happy path       │ failure modes    │ cross-system     │
│                     │                  │                  │ tradeoffs        │
├─────────────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Distributed Systems │ Knows CAP theorem│ Applies CAP to   │ Has operated at  │
│                     │ theoretically    │ real design      │ scale, knows     │
│                     │                  │ decisions        │ failure patterns │
├─────────────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Leadership          │ Executes tasks   │ Drives projects  │ Influences org   │
│                     │ with minimal     │ independently,   │ direction, mentors│
│                     │ guidance         │ mentors L4s      │ across teams     │
├─────────────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Ownership           │ Owns features    │ Owns services    │ Owns domains,    │
│                     │                  │                  │ drives standards │
└─────────────────────┴──────────────────┴──────────────────┴──────────────────┘

SCORING: 1 (Strong No) | 2 (No) | 3 (Mixed) | 4 (Yes) | 5 (Strong Yes)
HIRE THRESHOLD: Average >= 3.8, No dimension below 3 for L5+
```

### Contractor vs FTE Decision Framework

```
USE CONTRACTORS WHEN:
  ✓ Work is time-bounded (< 6 months, clear deliverable)
  ✓ Deep specialist skill not needed long-term
    (e.g., penetration testing, SOC 2 audit prep, mobile SDK v1)
  ✓ Team is validating whether a function needs to be in-house
  ✓ Geographic time zone coverage gap (follow-the-sun support)
  ✓ Hiring market too competitive for FTE (security engineers, ML)

USE FTE WHEN:
  ✓ Work is core to competitive differentiation (conversion engine)
  ✓ Requires deep institutional knowledge accumulation
  ✓ On-call responsibility and 24/7 accountability required
  ✓ Team culture and values alignment critical
  ✓ Work expected to exist in 24+ months

CONTRACTOR BUDGET GUARDRAIL:
  → Never exceed 25% of engineering headcount in contractors
  → Every contractor must have an FTE DRI (Directly Responsible Individual)
  → Contractor → FTE conversion review at 90-day mark
```

### Remote/Hybrid Policy

```yaml
# remote-work-policy.yaml
stage_0_to_2:
  model: "Remote-first with quarterly in-person"
  rationale: "Talent pool >> local market; cost efficiency; early hires
              likely to be network referrals across geographies"
  synchronous_hours: "10am–3pm in team's majority timezone"
  in_person: "Quarterly 3-day offsites (engineering + planning)"
  tooling:
    - "Slack for async communication"
    - "Linear for project management"
    - "Loom for async demos and tech talks"
    - "Miro for collaborative architecture diagrams"
    - "GitHub for RFCs, code review, ADRs"

stage_3_plus:
  model: "Hub-and-spoke with remote option"
  rationale: "Coordination cost grows; enterprise sales requires
              in-person presence; complex incident resolution benefits
              from physical co-location"
  hubs: ["San Francisco", "New York", "London (EU GDPR team)"]
  remote_eligible_roles: ["Backend Engineers", "DevOps", "Data Engineers"]
  on_site_required: ["EM+", "Solutions Engineers", "Security Lead"]
  timezone_constraint: "Team spread must not exceed UTC-8 to UTC+2"
```

---

## 10.14 Team Charter Template

Every team formed after Stage 3 must publish a Team Charter within their first sprint:

```markdown
# Team Charter: [Team Name]

**Team Name:** Team Crucible
**Charter Version:** 1.2
**Last Updated:** YYYY-MM-DD
**Engineering Manager:** @em-handle
**Tech Lead:** @tl-handle

## Mission
Deliver reliable, high-performance document conversion at any scale,
ensuring <2s p95 latency for sync conversions and <30s p95 for async.

## Team Members
| Name | Role | Level | Focus Area |
|------|------|-------|------------|
| Alice Chen | Backend Eng | L6 Staff | Engine routing, orchestration |
| Bob Park | Backend Eng | L5 Senior | Worker pool, retry logic |
| Carol Davis | Backend Eng | L5 Senior | RabbitMQ, queue management |
| Dan Kim | Backend Eng | L4 Mid | LibreOffice worker, testing |

## Services Owned
- conversion-orchestrator (primary)
- engine-manager (primary)
- worker-chromium, worker-weasyprint, worker-pagedjs, worker-libreoffice (primary)
- rabbitmq cluster configuration (primary)
- storage-service (secondary, shared with Team Forge)

## SLOs We Are Responsible For
| SLO | Target | Alert Threshold |
|-----|--------|----------------|
| Conversion success rate | > 99.5% | < 99.7% (warn) |
| Sync conversion p95 latency | < 2s | > 1.5s (warn) |
| Queue drain rate | > 1000/min | < 800/min (warn) |
| Worker error rate | < 0.1% | > 0.05% (warn) |

## On-Call Rotation
- Primary: Rotating weekly among L5+ engineers
- Secondary: Tech Lead always as escalation
- Escalation path: PagerDuty → Slack #oncall-crucible → EM → CTO
- Runbook location: https://runbooks.internal/team-crucible/

## Definition of Done
- [ ] Unit tests > 80% coverage on changed code
- [ ] Integration test added for new API surface
- [ ] OpenAPI spec updated if endpoint changed
- [ ] Runbook updated if operational behavior changed
- [ ] ADR filed if design decision made
- [ ] Performance benchmarked if latency-sensitive path changed
- [ ] Security review if handling new data type or auth flow

## Team Norms
- PR reviews responded to within 4 business hours
- No PR merged without at least 1 approval from L5+ team member
- Architecture changes require RFC with 1-week comment period
- Tech debt items tracked in Linear with 'tech-debt' label
- 20% of sprint capacity reserved for tech debt and reliability work

## Dependencies & Interfaces
| Depends On | For | Contact |
|------------|-----|--------|
| Team Anvil | K8s HPA configs for workers | #team-anvil |
| Team Forge | API authentication tokens for callbacks | #team-forge |
| Security Team | gVisor sandbox policy updates | #security-eng |

## Quarterly Goals (OKRs)
Objective: Reduce conversion failure rate by 40%
  KR1: Implement intelligent engine fallback (primary→secondary→tertiary)
  KR2: Add circuit breaker pattern to all engine workers
  KR3: Reduce DLQ message rate from 0.3% to <0.1%
```

---

## 10.15 Compensation Bands by Stage

```
COMPENSATION PHILOSOPHY:
  → P50 cash at market + meaningful equity below-market cash
  → Equity refreshes at 2-year cliff for strong performers
  → Geographic adjustment: SF/NYC = 1.0x, Remote US = 0.9x, EU = 0.75x

STAGE 0–1 BANDS (Pre-Series A)
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Role         │ Cash Range   │ Equity Range │ On Call Pay  │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Staff BE     │ $160–190k    │ 0.5–1.5%     │ $5k/yr stipend│
│ Senior BE    │ $140–165k    │ 0.2–0.6%     │ $5k/yr stipend│
│ DevOps/SRE   │ $140–170k    │ 0.3–0.8%     │ $5k/yr stipend│
│ Senior FE    │ $130–155k    │ 0.2–0.5%     │ N/A          │
│ PM           │ $120–145k    │ 0.2–0.5%     │ N/A          │
│ SDET         │ $110–135k    │ 0.1–0.3%     │ N/A          │
└──────────────┴──────────────┴──────────────┴──────────────┘

STAGE 3+ BANDS (Post-Series A/B)
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Role         │ Cash Range   │ Equity Range │ On Call Pay  │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ VP Eng       │ $220–260k    │ 0.5–1.0%     │ N/A          │
│ Dir Platform │ $190–230k    │ 0.3–0.7%     │ N/A          │
│ Staff Eng    │ $185–215k    │ 0.2–0.5%     │ $8k/yr stipend│
│ EM           │ $170–200k    │ 0.15–0.35%   │ N/A          │
│ Senior BE    │ $155–185k    │ 0.05–0.15%   │ $6k/yr stipend│
│ Security Eng │ $165–195k    │ 0.08–0.2%    │ N/A          │
│ Data Eng     │ $145–175k    │ 0.05–0.15%   │ N/A          │
└──────────────┴──────────────┴──────────────┴──────────────┘
```

---

## 10.16 Engineering Onboarding Program

Every engineer, regardless of level, follows a 30-60-90 day onboarding plan:

```
DAY 1–5: ORIENTATION
  □ Accounts created: GitHub, Slack, AWS/GCP, PagerDuty, Linear, 1Password
  □ Machine setup: dotfiles repo, Docker, kubectl, aws-cli, Go toolchain
  □ Security training: OWASP Top 10, secrets management policy
  □ Architecture deep-dive (3-hour session with CTO or Staff Eng)
  □ Read: Top 5 most recent RFCs + 3 most significant post-mortems
  □ Local dev environment: docker-compose up (all services)
  □ Deploy a "Hello World" change to staging on Day 3

DAY 6–30: RAMP
  □ Complete first production-ready PR (code reviewed, tested, deployed)
  □ Shadow one on-call shift (observe only)
  □ Attend all team ceremonies for 2 sprints
  □ 1:1 with each team member (discovery: what's broken, what's painful)
  □ 30-day check-in with EM: expectations calibration

DAY 31–60: CONTRIBUTION
  □ Own and deliver a small feature end-to-end
  □ Add at least 2 runbook entries from personal debugging experience
  □ Present one tech talk (even a 10-minute intro to a library you used)
  □ File one ADR for a decision made on your feature
  □ First solo on-call shift (with backup available)

DAY 61–90: INDEPENDENCE
  □ Propose and lead one improvement (process, tech debt, tooling)
  □ Interview debrief: provide feedback on one candidate
  □ 90-day review with EM: level calibration, growth plan for next 6 months
  □ Onboarding feedback: file 3 GitHub Issues improving onboarding docs
```

---

## 10.17 Anti-Patterns to Avoid

Based on common failure modes at each growth stage:

```
STAGE 0–1 ANTI-PATTERNS:
  ✗ Hiring generalists who can't go deep ("full-stack" for everything)
    → Fix: First 4 hires must have 1 deep specialty each
  ✗ Deferring on-call setup until "we have customers"
    → Fix: On-call rotation active before beta launch
  ✗ CTO doing all code reviews (single point of knowledge)
    → Fix: PR review rotation from Day 1, distribute review ownership

STAGE 2–3 ANTI-PATTERNS:
  ✗ Splitting teams before there's enough surface area
    → Fix: Team split triggers: >8 on one team, >3 services owned,
           cross-service coordination consuming >30% of standups
  ✗ Promoting best individual contributor to EM prematurely
    → Fix: Assess management desire explicitly; IC track is valid
  ✗ Platform team becomes a bottleneck/gatekeeper
    → Fix: Platform team measures success by reduction in requests;
           self-service is the goal

STAGE 4+ ANTI-PATTERNS:
  ✗ CTO becoming an executive who no longer codes
    → Fix: CTO owns at least one RFC per quarter and reviews
           all architectural PRs for new services
  ✗ On-call alert fatigue destroying morale
    → Fix: Alert reduction OKR every quarter; >5 alerts/week/engineer
           triggers mandatory reduction sprint
  ✗ RFC process becoming bureaucratic theater
    → Fix: RFC turnaround SLA: 5 business days for initial feedback,
           14 days for resolution; CTO escalation if blocked
```

---

## Summary: Team Growth Decision Triggers

```
HIRE WHEN (leading indicators, not lagging):

  Next Backend Engineer:
    → PRs aging > 48 hours in review queue consistently
    → Sprint velocity decreasing 2+ consecutive sprints
    → On-call alerts causing > 20% sprint capacity loss

  Engineering Manager:
    → CTO or Tech Lead spending > 35% of time on people management
    → Team > 6 direct reports to any single technical leader
    → Delivery predictability < 70% (features missing sprint by > 2 weeks)

  Security Engineer:
    → SOC 2 audit timeline < 9 months
    → First enterprise prospect asking for penetration test results
    → Any HIGH/CRITICAL finding in dependency scan unresolved > 30 days

  SRE:
    → On-call incidents > 3/week on average over 8 weeks
    → MTTR > 45 minutes for P1 incidents
    → No documented disaster recovery procedure

  VP Engineering:
    → CTO spending > 50% on people/process management
    → Engineering team > 15 people with no management layer
    → CTO not producing an RFC or architectural contribution in > 60 days
```

The organizational structure described here is not prescriptive to the day — it is a framework with clear triggers. The single most important organizational decision at DocForge is to **hire slightly ahead of need for platform and enabling functions** (DevOps, Security, SRE) while **hiring reactively for stream-aligned teams** where feature demand proves itself. This asymmetry protects the reliability and security foundations that enterprise customers require while keeping the burn rate disciplined during the early stages of the business.

---

# Section 11: System Architecture Evolution Per Stage

This section provides a stage-by-stage decomposition of DocForge's architecture, from a blank repository to a globally-distributed, hardened platform. Each stage includes a complete ASCII architecture diagram, service inventory delta, schema migrations, network topology changes, and the design patterns introduced. The intent is surgical: every engineer on the team should be able to look at the diagram for their current stage, understand exactly what is running, and execute the next stage's delta without ambiguity.

---

## 11.1 Stage 0: Design-Only (Week 0–1)

No services are running. This stage is purely design, decision-recording, and environment bootstrapping.

```
╔══════════════════════════════════════════════════════════╗
║              STAGE 0 — DESIGN ONLY                       ║
║                                                          ║
║  📄 ADRs (Architecture Decision Records)                 ║
║  📄 API Contract (OpenAPI 3.1 draft)                     ║
║  📄 Data Model ERD (Lucidchart / dbdiagram.io)           ║
║  📄 Infrastructure-as-Code skeleton (Terraform init)     ║
║  📄 CI/CD pipeline stubs (GitHub Actions workflows)      ║
║  📄 Monorepo structure (pnpm workspaces)                 ║
║                                                          ║
║  Deliverables:                                           ║
║  - /docs/adr/001-engine-selection.md                     ║
║  - /docs/adr/002-queue-strategy.md                       ║
║  - /docs/adr/003-storage-backend.md                      ║
║  - /infra/terraform/main.tf (empty providers)            ║
║  - /packages/* (empty workspaces)                        ║
╚══════════════════════════════════════════════════════════╝
```

**Monorepo structure established at Stage 0:**

```bash
docforge/
├── apps/
│   ├── api/                    # Express/Fastify API service
│   ├── worker/                 # Conversion worker (monolith first)
│   └── dashboard/              # React dashboard (added Stage 4)
├── packages/
│   ├── shared-types/           # TypeScript interfaces
│   ├── conversion-engines/     # Engine abstraction layer
│   ├── storage-client/         # S3 abstraction
│   └── queue-client/           # RabbitMQ/Redis abstraction
├── infra/
│   ├── terraform/
│   ├── k8s/
│   └── docker/
├── docs/
│   └── adr/
├── .github/workflows/
├── docker-compose.yml          # Local dev (all stages)
└── pnpm-workspace.yaml
```

**ADR template (use for every major decision):**

```markdown
# ADR-001: Primary Conversion Engine Selection

## Status: Accepted
## Date: 2024-01-08

## Context
We need ≥1 HTML→PDF engine for MVP. Engine options: Puppeteer/Chromium,
WeasyPrint, wkhtmltopdf, Paged.js+Chromium.

## Decision
Chromium/Puppeteer as primary. WeasyPrint as CSS-heavy fallback.
wkhtmltopdf deprecated — included for legacy compatibility only.

## Consequences
- Chromium worker pods need 2Gi RAM minimum
- gVisor required for Chromium sandbox isolation
- WeasyPrint Python environment adds ~180MB to image
```

---

## 11.2 Stage 1: Monolith-ish MVP (Weeks 2–5)

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    STAGE 1 — MVP MONOLITH                        │
│                  (Docker Compose / Single VPS)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│   Internet                                                        │
│      │                                                            │
│      ▼                                                            │
│  ┌─────────┐    HTTP/REST    ┌──────────────────────────────┐    │
│  │  NGINX  │───────────────▶│      API SERVICE              │    │
│  │ :443    │                │  (Express + TypeScript)       │    │
│  └─────────┘                │  POST /v1/conversions         │    │
│                             │  GET  /v1/conversions/:id     │    │
│                             │  GET  /v1/health              │    │
│                             └──────────┬───────────────────┘    │
│                                        │                          │
│                    ┌───────────────────┼───────────────────┐     │
│                    │                   │                   │     │
│                    ▼                   ▼                   ▼     │
│             ┌────────────┐    ┌──────────────┐   ┌──────────┐   │
│             │ PostgreSQL │    │    Redis      │   │  S3/R2   │   │
│             │  :5432     │    │  :6379        │   │ (remote) │   │
│             │            │    │  (job cache)  │   │          │   │
│             └────────────┘    └──────────────┘   └──────────┘   │
│                    ▲                   ▲                          │
│                    │                   │                          │
│             ┌──────┴───────────────────┴──────┐                  │
│             │         WORKER SERVICE           │                  │
│             │   (in-process, same container    │                  │
│             │    OR separate compose service)  │                  │
│             │                                  │
│             │   Engines: Chromium, WeasyPrint  │                  │
│             │   Poll: Redis LPOP every 500ms   │                  │
│             └──────────────────────────────────┘                  │
│                                                                   │
│  Data Flow:  API → INSERT job → Redis LPUSH → Worker LPOP        │
│              Worker → UPDATE job → S3 upload → Redis SET result  │
└─────────────────────────────────────────────────────────────────┘
```

### Service Inventory at Stage 1

| Service | Image | Port | Replicas | Purpose |
|---|---|---|---|---|
| nginx | nginx:1.25-alpine | 443 | 1 | TLS termination, reverse proxy |
| api | docforge/api:0.1.0 | 3000 | 1 | REST API, job insertion |
| worker | docforge/worker:0.1.0 | — | 1 | Conversion execution |
| postgres | postgres:16-alpine | 5432 | 1 | Job + user persistence |
| redis | redis:7-alpine | 6379 | 1 | Job queue + result cache |

### PostgreSQL Schema — Stage 1

```sql
-- Migration: V1__initial_schema.sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE users (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email       TEXT UNIQUE NOT NULL,
  api_key     TEXT UNIQUE NOT NULL,
  tier        TEXT NOT NULL DEFAULT 'free',
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE conversion_jobs (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id       UUID REFERENCES users(id),
  status        TEXT NOT NULL DEFAULT 'pending',
  -- pending|processing|completed|failed
  engine        TEXT NOT NULL DEFAULT 'chromium',
  source_url    TEXT,
  source_key    S3_KEY TEXT,  -- S3 object key for uploaded source
  output_key    TEXT,         -- S3 object key for converted output
  options       JSONB DEFAULT '{}',
  error_message TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW(),
  completed_at  TIMESTAMPTZ
);

CREATE INDEX idx_jobs_user_id ON conversion_jobs(user_id);
CREATE INDEX idx_jobs_status  ON conversion_jobs(status);
CREATE INDEX idx_jobs_created ON conversion_jobs(created_at DESC);

-- Simple trigger for updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN NEW.updated_at = NOW(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_jobs_updated_at
  BEFORE UPDATE ON conversion_jobs
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### Redis Usage — Stage 1

```
Key pattern        | Type    | TTL    | Purpose
─────────────────────────────────────────────────────
job:queue          | LIST    | —      | LPUSH/BRPOP job queue
job:result:{id}    | STRING  | 1h     | Cached job status JSON
user:apikey:{key}  | STRING  | 15min  | API key → user_id lookup
```

### Design Patterns — Stage 1

- **Repository Pattern**: `JobRepository`, `UserRepository` classes wrapping raw `pg` queries. No ORM — direct parameterized queries for performance transparency.
- **Service Pattern**: `ConversionService` orchestrates: validate → enqueue → return job ID.
- **Request-Response (Sync)**: For jobs under 5s, API polls Redis in a 100ms loop for up to 8 seconds before returning 202 with job ID.
- **Polling Pattern**: Worker uses `BRPOP job:queue 5` (blocking pop, 5s timeout) — no busy-waiting.

```typescript
// packages/queue-client/src/redis-queue.ts
export class RedisQueue {
  async enqueue(job: JobPayload): Promise<void> {
    await this.redis.lpush('job:queue', JSON.stringify(job));
  }
  async dequeue(timeout = 5): Promise<JobPayload | null> {
    const result = await this.redis.brpop('job:queue', timeout);
    return result ? JSON.parse(result[1]) : null;
  }
}
```

---

## 11.3 Stage 2: Microservices with Queuing (Weeks 6–10)

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│               STAGE 2 — MICROSERVICES + RABBITMQ                      │
│                    (Kubernetes — single cluster)                       │
├──────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  ┌──────────┐          ┌─────────────────────────────────────────┐   │
│  │ Ingress  │  HTTPS   │           API SERVICE                   │   │
│  │ (nginx)  │─────────▶│  POST /v1/conversions                   │   │
│  └──────────┘          │  GET  /v1/conversions/:id               │   │
│                         └──────────────┬────────────────────────┘   │
│                                         │ AMQP publish               │
│                                         ▼                             │
│                          ┌──────────────────────────┐               │
│                          │   CONVERSION ORCHESTRATOR │               │
│                          │  - Job state machine      │               │
│                          │  - Engine routing         │               │
│                          │  - Retry logic            │               │
│                          └──────────┬───────────────┘               │
│                                      │                                │
│                      ┌───────────────┼───────────────┐              │
│                      │               │               │              │
│                      ▼               ▼               ▼              │
│               ┌──────────┐  ┌──────────────┐ ┌──────────────┐     │
│               │RabbitMQ  │  │  ENGINE      │ │  WEBHOOK     │     │
│               │          │  │  MANAGER     │ │  SERVICE     │     │
│               │ Exchanges│  │  (capacity   │ │  (HTTP POST  │     │
│               │ Queues:  │  │   tracking)  │ │   callbacks) │     │
│               │ q.chrom  │  └──────────────┘ └──────────────┘     │
│               │ q.weaspy │                                          │
│               │ q.libre  │                                          │
│               │ q.dlq    │                                          │
│               └────┬─────┘                                          │
│                    │                                                  │
│          ┌─────────┼──────────────┐                                  │
│          ▼         ▼              ▼                                   │
│   ┌──────────┐ ┌──────────┐ ┌──────────────┐                        │
│   │ worker-  │ │ worker-  │ │  worker-     │                        │
│   │ chromium │ │weasyprint│ │  libreoffice │                        │
│   │ (x2 pods)│ │ (x1 pod) │ │  (x1 pod)   │                        │
│   └──────────┘ └──────────┘ └──────────────┘                        │
│          │              │              │                              │
│          └──────────────┼──────────────┘                             │
│                         ▼                                             │
│              ┌───────────────────────────┐                           │
│              │  STORAGE SERVICE          │                           │
│              │  (S3 abstraction layer)   │                           │
│              └───────────┬───────────────┘                           │
│                          │                                            │
│       ┌──────────────────┼──────────────────┐                        │
│       ▼                  ▼                  ▼                        │
│  ┌─────────┐      ┌──────────┐      ┌────────────┐                  │
│  │Postgres │      │  Redis   │      │  S3/R2     │                  │
│  │ (PgBnc) │      │ (cache + │      │            │                  │
│  │         │      │ rate lim)│      │            │                  │
│  └─────────┘      └──────────┘      └────────────┘                  │
└──────────────────────────────────────────────────────────────────────┘
```

### RabbitMQ Topology — Stage 2

```yaml
# infra/rabbitmq/definitions.json excerpt
exchanges:
  - name: docforge.conversions
    type: direct
    durable: true
  - name: docforge.dlx
    type: fanout
    durable: true

queues:
  - name: q.conversions.chromium
    durable: true
    arguments:
      x-dead-letter-exchange: docforge.dlx
      x-message-ttl: 300000   # 5 min max TTL
  - name: q.conversions.weasyprint
    durable: true
    arguments:
      x-dead-letter-exchange: docforge.dlx
  - name: q.conversions.libreoffice
    durable: true
    arguments:
      x-dead-letter-exchange: docforge.dlx
  - name: q.conversions.dlq
    durable: true

bindings:
  - source: docforge.conversions
    destination: q.conversions.chromium
    routing_key: engine.chromium
  - source: docforge.conversions
    destination: q.conversions.weasyprint
    routing_key: engine.weasyprint
  - source: docforge.dlx
    destination: q.conversions.dlq
    routing_key: ""
```

### PostgreSQL Schema Delta — Stage 2

```sql
-- Migration: V2__add_webhooks_and_attempts.sql

ALTER TABLE conversion_jobs
  ADD COLUMN attempts       INT DEFAULT 0,
  ADD COLUMN max_attempts   INT DEFAULT 3,
  ADD COLUMN queue_name     TEXT,
  ADD COLUMN worker_id      TEXT,
  ADD COLUMN priority       SMALLINT DEFAULT 5;

CREATE TABLE webhooks (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
  url         TEXT NOT NULL,
  secret      TEXT NOT NULL,
  events      TEXT[] DEFAULT ARRAY['conversion.completed','conversion.failed'],
  active      BOOLEAN DEFAULT TRUE,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE webhook_deliveries (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  webhook_id    UUID REFERENCES webhooks(id),
  job_id        UUID REFERENCES conversion_jobs(id),
  status_code   SMALLINT,
  response_body TEXT,
  duration_ms   INT,
  delivered_at  TIMESTAMPTZ DEFAULT NOW(),
  success       BOOLEAN
);

CREATE INDEX idx_webhook_deliveries_webhook ON webhook_deliveries(webhook_id);
```

### Design Patterns — Stage 2

- **Event-Driven Architecture**: Orchestrator publishes `JobCreated` events to RabbitMQ. Workers are pure consumers — zero coupling to API layer.
- **State Machine**: 10-state job FSM enforced in Orchestrator. Invalid transitions throw and are logged without state mutation.
- **Dead Letter Queue**: Failed jobs (nack'd after max retries) route to `q.conversions.dlq`. A separate DLQ processor alerts and archives.
- **Competing Consumers**: Multiple Chromium worker pods consume from the same queue — RabbitMQ distributes with `prefetch=1`.
- **Exponential Backoff in AMQP**: Re-queue with `x-delay` header via RabbitMQ Delayed Message Plugin: `Math.pow(2, attempts) * 1000` ms.

```typescript
// apps/orchestrator/src/retry.ts
export function calculateDelay(attempts: number): number {
  const base = Math.pow(2, attempts) * 1000; // 1s, 2s, 4s, 8s, 16s
  const jitter = Math.random() * 200;          // ±200ms jitter
  return Math.min(base + jitter, 16000);        // cap at 16s
}

export async function requeueWithDelay(
  channel: Channel,
  message: ConversionMessage,
  attempts: number
): Promise<void> {
  if (attempts >= message.maxAttempts) {
    await channel.nack(message.raw, false, false); // → DLQ
    return;
  }
  channel.publish(
    'docforge.conversions',
    `engine.${message.engine}`,
    Buffer.from(JSON.stringify({ ...message, attempts: attempts + 1 })),
    { headers: { 'x-delay': calculateDelay(attempts) }, persistent: true }
  );
  await channel.ack(message.raw);
}
```

---

## 11.4 Stage 3: Production-Grade (Weeks 11–16)

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│               STAGE 3 — PRODUCTION GRADE                                  │
│              (K8s: docforge-system, docforge-workers, docforge-data)       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   Internet                                                                 │
│      │                                                                     │
│      ▼                                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │             WAF (Cloudflare / AWS WAF)               │  ← Stage 5      │
│  └──────────────────────┬──────────────────────────────┘                 │
│                          ▼                                                 │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │                 KONG API GATEWAY                     │                 │
│  │  Plugins: rate-limit, key-auth, jwt, cors, logging  │                 │
│  │  Routes: /v1/conversions → api-service              │                 │
│  │          /v1/auth       → auth-service              │                 │
│  └────────┬──────────────────────┬─────────────────────┘                 │
│           │                      │                                         │
│           ▼                      ▼                                         │
│  ┌──────────────┐     ┌─────────────────────┐                            │
│  │ AUTH SERVICE │     │    API SERVICE       │                            │
│  │ JWT issuance │     │ (now stateless —     │                            │
│  │ API key mgmt │     │  validates JWT from  │                            │
│  │ OAuth 2.0    │     │  Kong header)        │                            │
│  └──────┬───────┘     └──────────┬──────────┘                            │
│         │                         │                                        │
│         ▼                         ▼                                        │
│  ┌──────────────┐     ┌──────────────────────┐                           │
│  │BILLING SERVICE│    │  ORCHESTRATOR        │                           │
│  │ Stripe API   │    │  (unchanged)         │                           │
│  │ Usage metering│    └──────────────────────┘                           │
│  │ Quota enforce│                                                          │
│  └──────────────┘                                                          │
│                                                                            │
│  [RabbitMQ + Workers + Storage — same as Stage 2]                          │
│                                                                            │
│  ┌────────────────────────────────────────────────┐                      │
│  │              DATA LAYER                         │                      │
│  │                                                 │                      │
│  │  PostgreSQL (PgBouncer, 3 read replicas)        │                      │
│  │  Redis Cluster (3 nodes: master+2 replica)      │                      │
│  │  S3 (per-tenant prefix, lifecycle policies)     │                      │
│  └────────────────────────────────────────────────┘                      │
└──────────────────────────────────────────────────────────────────────────┘
```

### Kong Configuration — Stage 3

```yaml
# infra/k8s/kong/ingress.yaml
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: rate-limiting-free
plugin: rate-limiting
config:
  minute: 10
  hour: 100
  policy: redis
  redis_host: redis-cluster
  redis_port: 6379
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: rate-limiting-pro
plugin: rate-limiting
config:
  minute: 100
  hour: 2500
  policy: redis
  redis_host: redis-cluster
  redis_port: 6379
---
apiVersion: configuration.konghq.com/v1
kind: KongIngress
metadata:
  name: docforge-api
route:
  strip_path: false
  preserve_host: true
upstream:
  algorithm: least-connections
```

### PostgreSQL Schema Delta — Stage 3

```sql
-- Migration: V3__billing_and_auth.sql

CREATE TABLE api_keys (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id       UUID REFERENCES users(id) ON DELETE CASCADE,
  key_hash      TEXT UNIQUE NOT NULL,  -- SHA-256 of actual key
  key_prefix    TEXT NOT NULL,          -- first 8 chars for display
  name          TEXT,
  scopes        TEXT[] DEFAULT ARRAY['convert:write','convert:read'],
  last_used_at  TIMESTAMPTZ,
  expires_at    TIMESTAMPTZ,
  revoked       BOOLEAN DEFAULT FALSE,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE subscriptions (
  id                UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id           UUID REFERENCES users(id) ON DELETE CASCADE,
  stripe_customer_id TEXT UNIQUE,
  stripe_sub_id     TEXT UNIQUE,
  tier              TEXT NOT NULL,  -- free|starter|pro|business|enterprise
  status            TEXT NOT NULL,  -- active|past_due|cancelled
  current_period_end TIMESTAMPTZ,
  monthly_quota     INT NOT NULL,
  created_at        TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE usage_records (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id     UUID REFERENCES users(id),
  period      TEXT NOT NULL,  -- YYYY-MM format
  count       INT DEFAULT 0,
  updated_at  TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, period)
);

-- Atomic increment via upsert
-- UPDATE usage_records SET count = count + 1
-- WHERE user_id = $1 AND period = $2;

ALTER TABLE users
  ADD COLUMN stripe_customer_id TEXT,
  ADD COLUMN verified_at TIMESTAMPTZ,
  ADD COLUMN oauth_provider TEXT,
  ADD COLUMN oauth_subject  TEXT;
```

### Design Patterns — Stage 3

- **API Gateway Pattern**: Kong centralizes auth verification, rate limiting, logging. Individual services trust the `X-Consumer-ID` header injected by Kong — no per-service auth logic.
- **Token Bucket Rate Limiting**: Implemented in Kong Redis plugin. Per-API-key bucket, refilled per minute. Burst capacity = 2× per-minute limit.
- **Middleware Chain**: Kong plugin execution order: `cors` → `key-auth` → `rate-limiting` → `request-transformer` → `logging` → upstream.
- **Tenant Isolation**: Every DB query filters on `user_id`. S3 keys prefixed `{user_id}/{job_id}/`. Redis keys prefixed `user:{user_id}:`.
- **Quota Enforcement**: Billing service exposes `GET /internal/quota/{user_id}` — Orchestrator calls this synchronously before enqueueing. Redis caches response for 60s to reduce DB load.

---

## 11.5 Stage 4: Developer Platform (Weeks 17–24)

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  STAGE 4 — DEVELOPER PLATFORM                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  Browser/CLI          CDN (CloudFront)                                       │
│      │                     │                                                  │
│      └──────────┬──────────┘                                                 │
│                 ▼                                                              │
│         ┌──────────────┐                                                      │
│         │  Kong Gateway │                                                     │
│         └──┬───────┬───┘                                                      │
│            │       │                                                           │
│     ┌──────┘       └─────────┐                                                │
│     ▼                        ▼                                                 │
│  ┌─────────────┐    ┌─────────────────────┐                                  │
│  │  API SERVICE│    │   BFF SERVICE        │                                  │
│  │  (unchanged)│    │  (Dashboard Backend) │                                  │
│  └─────────────┘    │  GraphQL + REST      │                                  │
│                      │  Aggregates: jobs,  │                                  │
│                      │  usage, billing,    │                                  │
│                      │  webhooks           │                                  │
│                      └──────────┬──────────┘                                  │
│                                 │                                              │
│               ┌─────────────────┼────────────────┐                           │
│               │                 │                │                            │
│               ▼                 ▼                ▼                            │
│       ┌──────────────┐  ┌────────────┐  ┌──────────────────┐                │
│       │   DASHBOARD  │  │ WEBSOCKET  │  │  DOCS SITE       │                │
│       │  (React SPA) │  │  SERVICE   │  │  (Mintlify/Nextra│                │
│       │  Deployed to │  │ (Socket.io)│  │   Static + CDN)  │                │
│       │  CloudFront  │  │ Real-time  │  └──────────────────┘                │
│       └──────────────┘  │ job status │                                        │
│                          │ updates    │                                        │
│                          └─────┬──────┘                                       │
│                                │ Redis Pub/Sub                                │
│                                ▼                                               │
│                        ┌──────────────┐                                       │
│                        │ Redis Cluster│                                       │
│                        │ + Pub/Sub    │                                       │
│                        └──────────────┘                                       │
│                                │                                               │
│            Worker publishes:   │                                               │
│            PUBLISH job:{id}    │                                               │
│            '{

---

# Section 12: Appendices — Checklists, Templates & Reference

---

## Appendix A: Stage Gate Checklists

Stage gates are hard stops. Every checkbox must be manually verified and signed off by the tech lead and a second engineer before proceeding. Use GitHub Issues with the label `stage-gate` to track completion. Each item links to a specific artifact (ADR, test report, PR, dashboard screenshot). No partial credit — if an item is "mostly done," it is not done.

---

### A.1 — Stage 0 → Stage 1 Gate: Foundation Complete

*Prerequisite before writing any production application code.*

```
STAGE 0 → 1 GATE CHECKLIST
Date: ____________  Signed off by: ____________  Second reviewer: ____________

ARCHITECTURE & DECISIONS
[ ] ADR-001: Monorepo vs polyrepo decision documented (Notion + /docs/adr/)
[ ] ADR-002: Primary conversion engine selection and fallback order documented
[ ] ADR-003: Queue system (RabbitMQ) rationale vs SQS/Kafka documented
[ ] ADR-004: Storage strategy (S3-compatible) and lifecycle policy documented
[ ] ADR-005: Auth strategy (API keys + OAuth 2.0) documented with threat model
[ ] ADR-006: Sandbox strategy (gVisor) documented with security rationale
[ ] System context diagram (C4 Level 1) published and reviewed by team
[ ] Service boundary diagram (C4 Level 2) published and reviewed by team

REPOSITORY & TOOLING
[ ] Monorepo initialized with Turborepo (or Nx) — `pnpm install` succeeds clean
[ ] Conventional Commits enforced via commitlint + husky pre-commit hook
[ ] `.editorconfig` and `.nvmrc` / `.tool-versions` committed
[ ] Dependabot or Renovate configured for all package manifests
[ ] GitHub branch protection on `main`: require 1 review + passing CI
[ ] GitHub branch protection on `staging`: require 2 reviews + all checks
[ ] CODEOWNERS file maps service directories to owning engineers
[ ] Secret scanning enabled (GitHub Advanced Security or equivalent)

CI/CD PIPELINE
[ ] GitHub Actions pipeline: lint → type-check → test → build → push image
[ ] Pipeline runs in < 8 minutes on a cold cache
[ ] Docker images tagged with git SHA and pushed to GHCR or ECR
[ ] Trivy image scanning integrated — build fails on CRITICAL CVEs
[ ] Terraform plan runs on PR; Terraform apply gated on merge to main
[ ] Staging deployment is fully automated on merge to `staging` branch
[ ] Production deployment requires manual approval step in Actions

DEVELOPMENT ENVIRONMENT
[ ] `docker-compose up` starts all services in < 3 minutes on M2 Mac
[ ] `make dev` (or equivalent) documented in root README
[ ] Seed script populates dev DB with test users and sample conversions
[ ] Local environment `.env.example` committed with all required keys listed
[ ] Pre-flight check script (`scripts/check-env.sh`) validates env completeness
[ ] Each service has a `/health` endpoint reachable from host on known port

SPECIFICATIONS
[ ] OpenAPI 3.1 spec for all public API endpoints committed to `/docs/api/`
[ ] API spec reviewed by at least one engineer who will write client code
[ ] PostgreSQL schema (all tables, indexes, FK constraints) in `/docs/db-schema/`
[ ] DB schema reviewed by DBA or senior engineer — no missing indexes on FKs
[ ] RabbitMQ exchange/queue topology documented with message schemas
[ ] Error code catalog (all 4xx/5xx codes) documented in `/docs/errors.md`
[ ] Webhook event catalog documented with payload schemas
```

---

### A.2 — Stage 1 → Stage 2 Gate: Core MVP Validated

```
STAGE 1 → 2 GATE CHECKLIST
Date: ____________  Signed off by: ____________  Second reviewer: ____________

FUNCTIONAL COMPLETENESS
[ ] POST /v1/conversions (sync mode) returns PDF for HTML input end-to-end
[ ] POST /v1/conversions (async mode) returns job ID, webhook fires on completion
[ ] GET /v1/conversions/{id} returns correct status for all 10 worker states
[ ] GET /v1/conversions/{id}/download returns signed S3 URL (TTL=1h)
[ ] DELETE /v1/conversions/{id} soft-deletes record and schedules S3 cleanup
[ ] API key authentication works — invalid key returns 401 with correct body
[ ] Rate limiting enforced at API Gateway — 429 returned with Retry-After header
[ ] At least ONE engine (Chromium/Puppeteer) producing correct PDF output
[ ] File size validation enforced (max 50MB) — 413 returned with correct body
[ ] Conversion timeout enforced (60s default) — job marked FAILED, not hung

DATA INTEGRITY
[ ] All DB migrations idempotent (`flyway migrate` runs twice without error)
[ ] PgBouncer connection pooling verified — pool exhaustion test passes
[ ] Conversion records survive service restart (no in-memory state leak)
[ ] S3 uploads verified with MD5 checksum validation on download
[ ] Soft-delete and audit columns (created_at, updated_at, deleted_at) present

TESTING
[ ] Unit test coverage ≥ 70% across all services (measured by Istanbul/Jacoco)
[ ] Integration tests cover happy path for all implemented endpoints
[ ] Contract tests (Pact) published for API Gateway ↔ Orchestrator interface
[ ] At least 5 conversion fixture tests (valid HTML, invalid HTML, large file,
    empty file, binary content) all pass deterministically
[ ] No test uses `setTimeout` for synchronization — all use proper awaiting

OBSERVABILITY
[ ] Prometheus metrics endpoint (`/metrics`) live on all services
[ ] Grafana dashboard shows request rate, error rate, p99 latency per service
[ ] Structured JSON logging to stdout — format validated with `jq` parsing
[ ] Correlation ID (`X-Request-ID`) propagated through all service hops
[ ] Error events include stack trace, service name, version, and timestamp

OPERATIONAL
[ ] Kubernetes Deployments (not raw Pods) for all services
[ ] Liveness and Readiness probes configured on all Deployments
[ ] Resource requests and limits set on all containers
[ ] HPA configured for worker-chromium (min=1, max=5) based on queue depth
[ ] `kubectl rollout undo` tested and confirmed working
```

---

### A.3 — Stage 2 → Stage 3 Gate: Full Engine Suite & Queue Stability

```
STAGE 2 → 3 GATE CHECKLIST
Date: ____________  Signed off by: ____________  Second reviewer: ____________

ENGINE INTEGRATION
[ ] WeasyPrint engine: HTML+CSS → PDF with custom fonts working
[ ] Paged.js engine: paged media CSS spec rendering verified with test suite
[ ] wkhtmltopdf engine: basic HTML → PDF with header/footer templates working
[ ] LibreOffice engine: DOCX→PDF, XLSX→PDF, PPTX→PDF all working
[ ] Engine selection API param (`engine` field) routes correctly to each engine
[ ] Engine fallback chain fires correctly when primary engine fails (circuit open)
[ ] Each engine runs in gVisor sandbox — confirmed via `runsc --version` in pod
[ ] Engine version pinned in Dockerfile (no `latest` tags)

QUEUE SYSTEM
[ ] RabbitMQ quorum queues confirmed (not classic): `rabbitmqctl list_queues type`
[ ] 3 priority queues operational: high (sync), medium (async), low (bulk)
[ ] Dead letter queue (DLQ) captures failed messages after 3 retries
[ ] DLQ alerting fires to PagerDuty when depth > 10
[ ] Retry backoff verified: 1s → 2s → 4s → 8s → 16s (jitter ±20%)
[ ] Queue depth metric exported to Prometheus — HPA uses it for scaling
[ ] RabbitMQ management UI behind internal auth (not public)
[ ] Publisher confirms enabled — no fire-and-forget message publishing

WEBHOOK SYSTEM
[ ] Webhook fires within 5 seconds of job completion (p95 in load test)
[ ] Retry on webhook failure: 3 retries with exponential backoff
[ ] HMAC-SHA256 signature header present on all webhook deliveries
[ ] Webhook delivery log stored in DB for 30-day replay capability
[ ] Webhook endpoint validation (URL reachability check on registration)
[ ] Webhook delivery dashboard shows success rate > 99%

PERFORMANCE
[ ] Load test: 1,000 concurrent async conversions complete within 5 minutes
[ ] p95 sync conversion latency < 10s for simple HTML under normal load
[ ] No goroutine/promise leaks detected under sustained load (memory stable)
[ ] Worker graceful shutdown: in-progress jobs complete before pod terminates
[ ] KEDA or HPA scales workers from 2→10 within 90 seconds of load spike

SECURITY
[ ] mTLS verified between all internal services (istioctl + curl test)
[ ] Network policies deny all cross-namespace traffic except explicitly allowed
[ ] No secrets in environment variables — all secrets from Vault or K8s Secrets
[ ] Container images run as non-root user (verified with `docker inspect`)
[ ] Read-only root filesystem on worker containers
```

---

### A.4 — Stage 3 → Stage 4 Gate: Auth, Billing & Multi-Tenancy

```
STAGE 3 → 4 GATE CHECKLIST
Date: ____________  Signed off by: ____________  Second reviewer: ____________

AUTHENTICATION & AUTHORIZATION
[ ] API key CRUD working: create, list, rotate, revoke
[ ] OAuth 2.0 authorization code flow working with at least one IdP (Google)
[ ] JWT validation in API Gateway: signature, expiry, issuer all checked
[ ] API key hashed in DB (SHA-256) — plaintext never stored
[ ] Scope-based authorization: read vs write vs admin scopes enforced
[ ] IP allowlist per API key working and tested
[ ] Failed auth attempts rate-limited and logged (brute-force protection)
[ ] Session invalidation propagates within < 30 seconds (Redis TTL-based)

BILLING
[ ] Stripe customer created on user registration
[ ] Plan upgrade/downgrade flow working end-to-end (webhook from Stripe)
[ ] Conversion usage metered and reported to Stripe Usage API within 1 hour
[ ] Monthly quota enforced — 429 returned when quota exceeded
[ ] Grace period (10% overage) implemented with warning email
[ ] Billing webhook idempotency: duplicate Stripe events handled correctly
[ ] Invoice generation tested for all 5 pricing tiers
[ ] Failed payment → account suspension flow tested

MULTI-TENANCY
[ ] Tenant isolation verified: user A cannot access user B's conversions (pen test)
[ ] Row-level security (RLS) enabled on conversions table and tested
[ ] S3 key namespace includes tenant ID: `tenants/{tenant_id}/conversions/{id}`
[ ] Tenant-level rate limits configurable per plan
[ ] Cross-tenant data leak test: 0 vulnerabilities found in security scan

RATE LIMITING
[ ] Per-minute burst limit enforced (100 req/min for Starter)
[ ] Per-day conversion limit enforced and resets at midnight UTC
[ ] Rate limit headers in every response: X-RateLimit-Limit, Remaining, Reset
[ ] Kong rate-limiting plugin configured for all API routes
[ ] Distributed rate limiting across multiple API Gateway replicas verified
```

---

### A.5 — Stage 4 → Stage 5 Gate: Developer Experience

```
STAGE 4 → 5 GATE CHECKLIST
Date: ____________  Signed off by: ____________  Second reviewer: ____________

DASHBOARD
[ ] User dashboard loads in < 2s on 3G throttled connection (Lighthouse)
[ ] Conversion history paginated (50/page) with filtering by status and date
[ ] Real-time status polling (SSE or WebSocket) for in-progress conversions
[ ] API key management UI: create, copy, revoke — all working
[ ] Usage graph shows current period conversions vs quota
[ ] Billing portal link launches Stripe Customer Portal
[ ] Dark mode implemented and preference persisted in localStorage
[ ] WCAG 2.1 AA accessibility score ≥ 90 (axe-core automated scan)

CLI TOOL
[ ] `docforge convert --file input.html --engine chromium --out ./output.pdf` works
[ ] `docforge convert --url https://example.com --out ./output.pdf` works
[ ] `docforge status <job-id>` polls until completion
[ ] `docforge config set api-key <key>` stores in `~/.docforge/config.json`
[ ] CLI released for linux-amd64, linux-arm64, darwin-amd64, darwin-arm64, windows
[ ] CLI installable via `brew install docforge` (Homebrew tap configured)
[ ] CLI version checks for updates and warns when outdated

SDKs
[ ] Node.js SDK published to npm: `@docforge/node` v1.0.0
[ ] Python SDK published to PyPI: `docforge-python` v1.0.0
[ ] Both SDKs have 100% API coverage and typed interfaces
[ ] SDK README includes 5-minute quickstart with runnable example
[ ] SDK integration tests run against staging environment in CI

DOCUMENTATION
[ ] Public docs site deployed (Docusaurus or Mintlify)
[ ] All API endpoints documented with request/response examples
[ ] Getting started guide: API key → first conversion in < 5 minutes
[ ] 10+ code examples across Node, Python, curl
[ ] Changelog published for v1.0.0
[ ] OpenAPI spec importable into Postman/Insomnia — verified working
```

---

### A.6 — Stage 5 → Stage 6 Gate: Production Readiness

```
STAGE 5 → 6 GATE CHECKLIST
Date: ____________  Signed off by: ____________  Second reviewer: ____________

SECURITY
[ ] External penetration test completed by qualified third party (CREST/OSCP)
[ ] All Critical and High findings remediated — report attached
[ ] OWASP Top 10 self-assessment completed — no gaps
[ ] Static analysis (Semgrep/CodeQL) shows 0 high-severity findings
[ ] Dependency audit: 0 known CVEs in production dependencies
[ ] Secrets rotation procedure documented and tested (Vault lease renewal)
[ ] Security incident response plan written and tabletop exercised
[ ] SOC 2 Type I audit readiness score ≥ 80% (Vanta or Drata assessment)

RELIABILITY
[ ] Load test: 10,000 concurrent users sustained for 30 minutes — 0 errors
[ ] p99 latency < 15s under peak load (k6 report attached)
[ ] Chaos engineering: pod kill test — recovery < 60 seconds (ChaosMesh)
[ ] Chaos engineering: network partition test — queue messages not lost
[ ] Chaos engineering: DB failover test — < 30s downtime with PG failover
[ ] RTO demonstrated: full cluster restore from backup in < 4 hours
[ ] RPO demonstrated: DB backup restored with < 1 hour data loss
[ ] Runbooks written for top 10 incidents (links in incident catalog)

OPERATIONAL
[ ] On-call rotation configured in PagerDuty with escalation policy
[ ] Alertmanager routes to correct Slack channels and PagerDuty services
[ ] All SLOs entered in Grafana SLO tracking (99.5% availability target)
[ ] Error budget policy written: when to freeze features and focus on reliability
[ ] Capacity plan for next 12 months written and reviewed
[ ] Cost optimization review: right-sized instances, reserved pricing applied
[ ] Multi-region DR plan reviewed (or single-region HA if DR deferred)
[ ] Status page (statuspage.io) configured with component list
```

---

## Appendix B: Configuration Reference

### B.1 — Docker Compose for Local Development

```yaml
# docker-compose.yml — DocForge local development stack
# Usage: docker-compose up -d
# Prerequisites: Docker Desktop >= 4.20, 8GB RAM allocated

version: '3.9'

networks:
  docforge-internal:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16

volumes:
  postgres-data:
  redis-data:
  rabbitmq-data:
  minio-data:
  prometheus-data:
  grafana-data:

services:

  # ─── Infrastructure ────────────────────────────────────────────────────────

  postgres:
    image: postgres:16.2-alpine
    container_name: docforge-postgres
    environment:
      POSTGRES_DB: docforge
      POSTGRES_USER: docforge
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-devpassword}
      POSTGRES_MAX_CONNECTIONS: 200
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./infra/db/init:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
    networks:
      docforge-internal:
        ipv4_address: 172.28.1.10
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U docforge"]
      interval: 5s
      timeout: 5s
      retries: 5

  pgbouncer:
    image: bitnami/pgbouncer:1.22.1
    container_name: docforge-pgbouncer
    environment:
      POSTGRESQL_HOST: postgres
      POSTGRESQL_PORT: 5432
      POSTGRESQL_DATABASE: docforge
      POSTGRESQL_USERNAME: docforge
      POSTGRESQL_PASSWORD: ${POSTGRES_PASSWORD:-devpassword}
      PGBOUNCER_PORT: 5433
      PGBOUNCER_POOL_MODE: transaction
      PGBOUNCER_MAX_CLIENT_CONN: 500
      PGBOUNCER_DEFAULT_POOL_SIZE: 25
    ports:
      - "5433:5433"
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - docforge-internal

  redis:
    image: redis:7.2.4-alpine
    container_name: docforge-redis
    command: >
      redis-server
      --maxmemory 512mb
      --maxmemory-policy allkeys-lru
      --requirepass ${REDIS_PASSWORD:-devpassword}
      --save 60 1
    volumes:
      - redis-data:/data
    ports:
      - "6379:6379"
    networks:
      docforge-internal:
        ipv4_address: 172.28.1.20
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD:-devpassword}", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  rabbitmq:
    image: rabbitmq:3.13.1-management-alpine
    container_name: docforge-rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: docforge
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:-devpassword}
      RABBITMQ_DEFAULT_VHOST: docforge
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      - ./infra/rabbitmq/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf
      - ./infra/rabbitmq/definitions.json:/etc/rabbitmq/definitions.json
    ports:
      - "5672:5672"   # AMQP
      - "15672:15672" # Management UI
    networks:
      docforge-internal:
        ipv4_address: 172.28.1.30
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  minio:
    image: minio/minio:RELEASE.2024-03-15T01-07-19Z
    container_name: docforge-minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER:-minioadmin}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD:-minioadmin}
    volumes:
      - minio-data:/data
    ports:
      - "9000:9000"   # S3 API
      - "9001:9001"   # Console UI
    networks:
      - docforge-internal
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 10s
      timeout: 5s
      retries: 3

  minio-init:
    image: minio/mc:RELEASE.2024-03-13T23-51-57Z
    container_name: docforge-minio-init
    depends_on:
      minio:
        condition: service_healthy
    entrypoint: >
      /bin/sh -c "
        mc alias set local http://minio:9000 minioadmin minioadmin;
        mc mb -p local/docforge-conversions;
        mc mb -p local/docforge-uploads;
        mc policy set public local/docforge-conversions;
        exit 0;
      "
    networks:
      - docforge-internal

  # ─── Application Services ──────────────────────────────────────────────────

  api-gateway:
    build:
      context: ./services/api-gateway
      dockerfile: Dockerfile.dev
    container_name: docforge-api-gateway
    environment:
      NODE_ENV: development
      PORT: 3000
      JWT_SECRET: ${JWT_SECRET:-dev-jwt-secret-32-characters-min}
      REDIS_URL: redis://:${REDIS_PASSWORD:-devpassword}@redis:6379
      AUTH_SERVICE_URL: http://auth-service:3001
      ORCHESTRATOR_URL: http://orchestrator:3002
      LOG_LEVEL: debug
      CORS_ORIGINS: http://localhost:4000,http://localhost:3000
    ports:
      - "3000:3000"
    volumes:
      - ./services/api-gateway/src:/app/src  # Hot reload
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - docforge-internal
    restart: unless-stopped

  auth-service:
    build:
      context: ./services/auth-service
      dockerfile: Dockerfile.dev
    container_name: docforge-auth-service
    environment:
      NODE_ENV: development
      PORT: 3001
      DATABASE_URL: postgresql://docforge:${POSTGRES_PASSWORD:-devpassword}@pgbouncer:5433/docforge
      REDIS_URL: redis://:${REDIS_PASSWORD:-devpassword}@redis:6379
      JWT_SECRET: ${JWT_SECRET:-dev-jwt-secret-32-characters-min}
      JWT_EXPIRY: 1h
      REFRESH_TOKEN_EXPIRY: 30d
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID:-}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET:-}
      BCRYPT_ROUNDS: 12
    ports:
      - "3001:3001"
    volumes:
      - ./services/auth-service/src:/app/src
    depends_on:
      - pgbouncer
      - redis
    networks:
      - docforge-internal

  orchestrator:
    build:
      context: ./services/orchestrator
      dockerfile: Dockerfile.dev
    container_name: docforge-orchestrator
    environment:
      NODE_ENV: development
      PORT: 3002
      DATABASE_URL: postgresql://docforge:${POSTGRES_PASSWORD:-devpassword}@pgbouncer:5433/docforge
      REDIS_URL: redis://:${REDIS_PASSWORD:-devpassword}@redis:6379
      RABBITMQ_URL: amqp://docforge:${RABBITMQ_PASSWORD:-devpassword}@rabbitmq:5672/docforge
      STORAGE_SERVICE_URL: http://storage-service:3005
      WEBHOOK_SERVICE_URL: http://webhook-service:3006
      MAX_SYNC_TIMEOUT_MS: 60000
      DEFAULT_ENGINE: chromium
    ports:
      - "3002:3002"
    volumes:
      - ./services/orchestrator/src:/app/src
    depends_on:
      - pgbouncer
      - redis
      - rabbitmq
    networks:
      - docforge-internal

  engine-manager:
    build:
      context: ./services/engine-manager
      dockerfile: Dockerfile.dev
    container_name: docforge-engine-manager
    environment:
      NODE_ENV: development
      PORT: 3003
      REDIS_URL: redis://:${REDIS_PASSWORD:-devpassword}@redis:6379
      RABBITMQ_URL: amqp://docforge:${RABBITMQ_PASSWORD:-devpassword}@rabbitmq:5672/docforge
      CIRCUIT_BREAKER_THRESHOLD: 5
      CIRCUIT_BREAKER_TIMEOUT_MS: 30000
    ports:
      - "3003:3003"
    depends_on:
      - redis
      - rabbitmq
    networks:
      - docforge-internal

  worker-chromium:
    build:
      context: ./services/workers/chromium
      dockerfile: Dockerfile.dev
    container_name: docforge-worker-chromium
    environment:
      WORKER_CONCURRENCY: 2
      RABBITMQ_URL: amqp://docforge:${RABBITMQ_PASSWORD:-devpassword}@rabbitmq:5672/docforge
      QUEUE_NAME: conversions.chromium
      S3_ENDPOINT: http://minio:9000
      S3_BUCKET: docforge-conversions
      S3_ACCESS_KEY: ${MINIO_ROOT_USER:-minioadmin}
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD:-minioadmin}
      PUPPETEER_EXECUTABLE_PATH: /usr/bin/chromium-browser
      PUPPETEER_ARGS: --no-sandbox,--disable-setuid-sandbox
      CONVERSION_TIMEOUT_MS: 60000
    depends_on:
      - rabbitmq
      - minio-init
    networks:
      - docforge-internal
    deploy:
      resources:
        limits:
          memory: 2G

  worker-weasyprint:
    build:
      context: ./services/workers/weasyprint
      dockerfile: Dockerfile.dev
    container_name: docforge-worker-weasyprint
    environment:
      WORKER_CONCURRENCY: 3
      RABBITMQ_URL: amqp://docforge:${RABBITMQ_PASSWORD:-devpassword}@rabbitmq:5672/docforge
      QUEUE_NAME: conversions.weasyprint
      S3_ENDPOINT: http://minio:9000
      S3_BUCKET: docforge-conversions
      S3_ACCESS_KEY: ${MINIO_ROOT_USER:-minioadmin}
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD:-minioadmin}
    depends_on:
      - rabbitmq
      - minio-init
    networks:
      - docforge-internal

  worker-libreoffice:
    build:
      context: ./services/workers/libreoffice
      dockerfile: Dockerfile.dev
    container_name: docforge-worker-libreoffice
    environment:
      WORKER_CONCURRENCY: 1
      RABBITMQ_URL: amqp://docforge:${RABBITMQ_PASSWORD:-devpassword}@rabbitmq:5672/docforge
      QUEUE_NAME: conversions.libreoffice
      S3_ENDPOINT: http://minio:9000
      S3_BUCKET: docforge-conversions
      S3_ACCESS_KEY: ${MINIO_ROOT_USER:-minioadmin}
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD:-minioadmin}
      LIBREOFFICE_HEADLESS: "true"
      UNO_HOST: localhost
      UNO_PORT: 2002
    depends_on:
      - rabbitmq
      - minio-init
    networks:
      - docforge-internal

  storage-service:
    build:
      context: ./services/storage-service
      dockerfile: Dockerfile.dev
    container_name: docforge-storage-service
    environment:
      PORT: 3005
      S3_ENDPOINT: http://minio:9000
      S3_REGION: us-east-1
      S3_BUCKET_CONVERSIONS: docforge-conversions
      S3_BUCKET_UPLOADS: docforge-uploads
      S3_ACCESS_KEY: ${MINIO_ROOT_USER:-minioadmin}
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD:-minioadmin}
      SIGNED_URL_TTL_SECONDS: 3600
    ports:
      - "3005:3005"
    depends_on:
      - minio-init
    networks:
      - docforge-internal

  webhook-service:
    build:
      context: ./services/webhook-service
      dockerfile: Dockerfile.dev
    container_name: docforge-webhook-service
    environment:
      PORT: 3006
      DATABASE_URL: postgresql://docforge:${POSTGRES_PASSWORD:-devpassword}@pgbouncer:5433/docforge
      REDIS_URL: redis://:${REDIS_PASSWORD:-devpassword}@redis:6379
      RABBITMQ_URL: amqp://docforge:${RABBITMQ_PASSWORD:-devpassword}@rabbitmq:5672/docforge
      HMAC_SECRET: ${WEBHOOK_HMAC_SECRET:-dev-webhook-secret}
      MAX_RETRIES: 3
      RETRY_BACKOFF_BASE_MS: 1000
    ports:
      - "3006:3006"
    depends_on:
      - pgbouncer
      - redis
      - rabbitmq
    networks:
      - docforge-internal

  billing-service:
    build:
      context: ./services/billing-service
      dockerfile: Dockerfile.dev
    container_name: docforge-billing-service
    environment:
      PORT: 3007
      DATABASE_URL: postgresql://docforge:${POSTGRES_PASSWORD:-devpassword}@pgbouncer:5433/docforge
      STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY:-sk_test_placeholder}
      STRIPE_WEBHOOK_SECRET: ${STRIPE_WEBHOOK_SECRET:-whsec_placeholder}
      USAGE_FLUSH_INTERVAL_MS: 60000
    ports:
      - "3007:3007"
    depends_on:
      - pgbouncer
    networks:
      - docforge-internal

  # ─── Observability ─────────────────────────────────────────────────────────

  prometheus:
    image: prom/prometheus:v2.51.1
    container_name: docforge-prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-remote-write-receiver'
    volumes:
      - ./infra/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./infra/prometheus/alerts.yml:/etc/prometheus/alerts.yml
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - docforge-internal

  grafana:
    image: grafana/grafana:10.4.1
    container_name: docforge-grafana
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:-admin}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./infra/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./infra/grafana/datasources:/etc/grafana/provisioning/datasources
    ports:
      - "3100:3000"
    depends_on:
      - prometheus
    networks:
      - docforge-internal
```

---

### B.2 — Kubernetes Namespace Layout

```yaml
# Apply with: kubectl apply -f infra/k8s/namespaces/

apiVersion: v1
kind: Namespace
metadata:
  name: docforge-system
  labels:
    name: docforge-system
    environment: production
    istio-injection: enabled
---
apiVersion: v1
kind: Namespace
metadata:
  name: docforge-workers
  labels:
    name: docforge-workers
    environment: production
    istio-injection: enabled
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: docforge-data
  labels:
    name: docforge-data
    environment: production
    istio-injection: enabled
---
apiVersion: v1
kind: Namespace
metadata:
  name: docforge-monitoring
  labels:
    name: docforge-monitoring
    environment: production
```

### B.3 — Helm Chart Values Reference

```yaml
# helm/docforge/values.yaml — Production defaults

global:
  imageRegistry: ghcr.io/docforge
  imagePullPolicy: IfNotPresent
  imageTag: ""  # Override with git SHA at deploy time
  environment: production
  logLevel: info
  region: us-east-1

apiGateway:
  replicaCount: 3
  image:
    name: api-gateway
  resources:
    requests: { cpu: 250m, memory: 256Mi }
    limits:   { cpu: 1000m, memory: 512Mi }
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 20
    targetCPUUtilizationPercentage: 60
  service:
    type: ClusterIP
    port: 3000
  ingress:
    enabled: true
    className: nginx
    host: api.docforge.io
    tlsSecret: docforge-api-tls

workers:
  chromium:
    replicaCount: 2
    resources:
      requests: { cpu: 500m, memory: 1Gi }
      limits:   { cpu: 2000m, memory: 3Gi }
    autoscaling:
      enabled: true
      minReplicas: 2
      maxReplicas: 50
      keda:
        enabled: true
        queueName: conversions.chromium.high
        queueLength: 5  # Scale 1 replica per 5 queued messages
    runtimeClass: gvisor
    securityContext:
      runAsNonRoot: true
      runAsUser: 1000
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false

  weasyprint:
    replicaCount: 2
    resources:
      requests: { cpu: 250m, memory: 512Mi }
      limits:   { cpu: 1000m, memory: 1Gi }
    autoscaling:
      enabled: true
      minReplicas: 2
      maxReplicas: 30
      keda:
        enabled: true
        queueLength: 5

  libreoffice:
    replicaCount: 1
    resources:
      requests: { cpu: 500m, memory: 1Gi }
      limits:   { cpu: 2000m, memory: 4Gi }
    autoscaling:
      enabled: true
      minReplicas: 1
      maxReplicas: 20

postgres:
  external: true  # Managed via RDS or CloudSQL
  host: ""
  port: 5432
  database: docforge
  existingSecret: docforge-postgres-credentials

redis:
  external: true  # Managed via ElastiCache or Memorystore
  host: ""
  port: 6379
  existingSecret: docforge-redis-credentials

rabbitmq:
  external: false  # Self-managed in cluster
  replicaCount: 3
  persistence:
    storageClass: gp3
    size: 50Gi

monitoring:
  prometheus:
    enabled: true
    serviceMonitor: true
  grafana:
    enabled: false  # Managed externally
  alertmanager:
    enabled: true
```

### B.4 — Environment Variables Reference

| Variable | Service | Required | Default | Description |
|---|---|---|---|---|
| `NODE_ENV` | all | yes | — | `development` \| `staging` \| `production` |
| `PORT` | all | yes | — | HTTP server port |
| `DATABASE_URL` | api-gw, auth, orch, billing, webhook | yes | — | PostgreSQL DSN via PgBouncer |
| `REDIS_URL` | all | yes | — | Redis connection string with auth |
| `RABBITMQ_URL` | orch, engine-mgr, workers, webhook | yes | — | AMQP connection string |
| `JWT_SECRET` | api-gw, auth | yes | — | Min 32-char random string |
| `JWT_EXPIRY` | auth | no | `1h` | JWT access token TTL |
| `REFRESH_TOKEN_EXPIRY` | auth | no | `30d` | Refresh token TTL |
| `STRIPE_SECRET_KEY` | billing | yes | — | `sk_live_...` or `sk_test_...` |
| `STRIPE_WEBHOOK_SECRET` | billing | yes | — | `whsec_...` from Stripe dashboard |
| `S3_ENDPOINT` | storage, workers | yes | — | S3 or MinIO endpoint URL |
| `S3_REGION` | storage, workers | yes | `us-east-1` | AWS region |
| `S3_BUCKET_CONVERSIONS` | storage, workers | yes | — | Output PDF bucket name |
| `S3_ACCESS_KEY` | storage, workers | yes | — | IAM or MinIO access key |
| `S3_SECRET_KEY` | storage, workers | yes | — | IAM or MinIO secret key |
| `WEBHOOK_HMAC_SECRET` | webhook | yes | — | HMAC signing secret |
| `CIRCUIT_BREAKER_THRESHOLD` | engine-mgr | no | `5` | Failures before circuit opens |
| `CIRCUIT_BREAKER_TIMEOUT_MS` | engine-mgr | no | `30000` | Half-open probe interval |
| `MAX_SYNC_TIMEOUT_MS` | orchestrator | no | `60000` | Sync mode timeout |
| `WORKER_CONCURRENCY` | all workers | no | `2` | Parallel jobs per container |
| `CONVERSION_TIMEOUT_MS` | all workers | no | `60000` | Per-job timeout |
| `LOG_LEVEL` | all | no | `info` | `debug`\|`info`\|`warn`\|`error` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | all | no | — | OpenTelemetry collector endpoint |
| `FEATURE_FLAGS_URL` | api-gw | no | — | Unleash or LaunchDarkly URL |
| `FEATURE_FLAGS_API_KEY` | api-gw | no | — | Feature flag SDK key |

### B.5 — Feature Flag Configuration (Unleash)

```json
// infra/feature-flags/flags.json — Unleash import format
{
  "version": 1,
  "features": [
    {
      "name": "engine.pagedjs.enabled",
      "description": "Enable Paged.js engine for eligible conversions",
      "enabled": false,
      "strategies": [
        { "name": "gradualRolloutUserId", "parameters": { "percentage": 10 }}
      ]
    },
    {
      "name": "billing.usage.metered",
      "description": "Enable Stripe metered billing (vs prepaid)",
      "enabled": false,
      "strategies": [
        { "name": "userWithId", "parameters": { "userIds": "org:enterprise" }}
      ]
    },
    {
      "name": "conversion.batch.enabled",
      "description": "Enable bulk batch conversion endpoint",
      "enabled": false,
      "strategies": [
        { "name": "userWithId", "parameters": { "userIds": "plan:business,plan:enterprise" }}
      ]
    },
    {
      "name": "api.v2.beta",
      "description": "API v2 endpoint availability for beta testers",
      "enabled": false,
      "strategies": [
        { "name": "remoteAddress", "parameters": { "IPs": "10.0.0.0/8" }}
      ]
    }
  ]
}
```

---

## Appendix C: API Reference Summary

### C.1 — Endpoint Catalog

| Method | Endpoint | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/v1/conversions` | API Key or Bearer | Plan-based | Submit conversion job |
| `GET` | `/v1/conversions/{id}` | API Key or Bearer | 1000/min | Poll conversion status |
| `GET` | `/v1/conversions/{id}/download` | API Key or Bearer | 500/min | Get signed download URL |
| `DELETE` | `/v1/conversions/{id}` | API Key or Bearer | 100/min | Delete conversion and output |
| `GET` | `/v1/conversions` | API Key or Bearer | 100/min | List conversions (paginated) |
| `POST` | `/v1/webhooks` | API Key or Bearer | 50/min | Register webhook endpoint |
| `GET` | `/v1/webhooks` | API Key or Bearer | 100/min | List webhook registrations |
| `DELETE` | `/v1/webhooks/{id}` | API Key or Bearer | 50/min | Remove webhook |
| `GET` | `/v1/webhooks/{id}/deliveries` | API Key or Bearer | 100/min | Get delivery history |
| `POST` | `/v1/api-keys` | Bearer only | 20/min | Create API key |
| `GET` | `/v1/api-keys` | Bearer only | 100/min | List API keys |
| `DELETE` | `/v1/api-keys/{id}` | Bearer only | 20/min | Revoke API key |
| `GET` | `/v1/account/usage` | API Key or Bearer | 100/min | Get current period usage |
| `GET` | `/v1/account/plan` | API Key or Bearer | 100/min | Get current plan details |
| `POST` | `/v1/auth/token` | Client credentials | 20/min | Exchange OAuth code for token |
| `POST` | `/v1/auth/refresh` | Refresh token | 20/min | Refresh access token |
| `GET` | `/health` | None | Unlimited | Health check |
| `GET` | `/metrics` | Internal only | Unlimited | Prometheus metrics |

**POST /v1/conversions — Request Schema:**

```typescript
interface ConversionRequest {
  // Required: either url or content must be provided
  url?: string;                    // Fetch and convert a URL
  content?: string;                // Raw HTML/Markdown content (base64)
  content_type?: 'html' | 'markdown' | 'docx' | 'xlsx' | 'pptx';
  output_format?: 'pdf' | 'png' | 'jpeg';  // default: 'pdf'
  engine?: 'chromium' | 'weasyprint' | 'pagedjs' | 'wkhtmltopdf' | 'libreoffice' | 'auto';
  mode?: 'sync' | 'async';        // default: 'async'
  priority?: 'high' | 'normal' | 'low';    // default: 'normal'
  webhook_url?: string;            // Required if mode='async'
  options?: {
    page_size?: 'A4' | 'Letter' | 'A3' | 'Legal';  // default: 'A4'
    orientation?: 'portrait' | 'landscape';          // default: 'portrait'
    margin_top?: string;           // e.g. '10mm'
    margin_bottom?: string;
    margin_left?: string;
    margin_right?: string;
    header_template?: string;      // HTML string (Chromium only)
    footer_template?: string;      // HTML string (Chromium only)
    print_background?: boolean;    // default: true
    scale?: number;                // 0.1–2.0, default: 1.0
    wait_for?: 'load' | 'networkidle0' | 'networkidle2';  // Chromium only
    wait_for_selector?: string;    // CSS selector to wait for
    custom_css?: string;           // Injected CSS
    javascript_enabled?: boolean;  // default: true (Chromium only)
    timeout_ms?: number;           // Override default timeout
  };
  metadata?: Record<string, string>;  // Pass-through, stored with job
}
```

**POST /v1/conversions — Response Schema:**

```typescript
interface ConversionResponse {
  id: string;                      // UUID v4
  status: ConversionStatus;        // See states below
  created_at: string;              // ISO 8601
  updated_at: string;
  engine?: string;                 // Engine used (null until processing)
  output_url?: string;             // Signed S3 URL (when status=completed)
  output_size_bytes?: number;      // File size (when status=completed)
  duration_ms?: number;            // Processing time (when status=completed)
  error?: {
    code: string;
    message: string;
    retryable: boolean;
  };
  metadata?: Record<string, string>;
}

type ConversionStatus =
  | 'queued' | 'accepted' | 'processing'
  | 'completed' | 'failed' | 'cancelled'
  | 'retrying' | 'timeout' | 'rejected' | 'expunged';
```

### C.2 — Error Code Catalog

| HTTP | Code | Message | Retryable | Description |
|---|---|---|---|---|
| 400 | `INVALID_CONTENT_TYPE` | Unsupported content type | No | Content-Type header not accepted |
| 400 | `MISSING_SOURCE` | No URL or content provided | No | Request body lacks both fields |
| 400 | `INVALID_URL` | URL scheme not allowed | No | Only https:// accepted |
| 400 | `CONTENT_TOO_LARGE` | File exceeds plan limit | No | Upgrade plan or reduce file size |
| 400 | `INVALID_ENGINE` | Engine not available | No | Check engine parameter |
| 400 | `INVALID_OPTIONS` | Malformed options object | No | Validate against schema |
| 401 | `INVALID_API_KEY` | API key invalid or revoked | No | Check `Authorization` header |
| 401 | `TOKEN_EXPIRED` | JWT has expired | Yes | Use refresh token to renew |
| 401 | `TOKEN_INVALID` | JWT signature invalid | No | Re-authenticate |
| 403 | `INSUFFICIENT_SCOPE` | Action requires write scope | No | Check API key permissions |
| 403 | `PLAN_FEATURE_UNAVAILABLE` | Feature not in current plan | No | Upgrade plan |
| 404 | `CONVERSION_NOT_FOUND` | Conversion ID does not exist | No | Verify ID |
| 404 | `WEBHOOK_NOT_FOUND` | Webhook ID does not exist | No | Verify ID |
| 409 | `QUOTA_EXCEEDED` | Monthly conversion quota exhausted | No | Wait for reset or upgrade |
| 422 | `RENDER_FAILED` | Engine could not render document | No | Check source content |
| 429 | `RATE_LIMITED` | Too many requests | Yes | Respect `Retry-After` header |
| 429 | `CONCURRENT_LIMIT` | Too many concurrent conversions | Yes | Reduce concurrency |
| 500 | `INTERNAL_ERROR` | Unexpected server error | Yes | Retry with backoff |
| 502 | `ENGINE_UNAVAILABLE` | Conversion engine unreachable | Yes | Retry with exponential backoff |
| 503 | `SERVICE_UNAVAILABLE` | System overloaded | Yes | Retry-After header provided |
| 504 | `CONVERSION_TIMEOUT` | Job exceeded time limit | Conditional | Retry with smaller document |

### C.3 — Webhook Event Types and Payload Schemas

```typescript
// All events share this envelope
interface WebhookEnvelope {
  id: string;            // Delivery UUID (for deduplication)
  event: string;         // Event type string
  api_version: string;  // '2024-01'
  created_at: string;   // ISO 8601 UTC
  data: object;          // Event-specific payload
}

// Event: conversion.completed
{
  event: 'conversion.completed',
  data: {
    conversion_id: string;
    output_url: string;          // Signed URL (1 hour TTL)
    output_size_bytes: number;
    engine: string;
    duration_ms: number;
    metadata: Record<string, string>;
  }
}

// Event: conversion.failed
{
  event: 'conversion.failed',
  data: {
    conversion_id: string;
    error: { code: string; message: string; retryable: boolean; };
    attempts: number;
    engine: string;
  }
}

// Event: quota.warning (at 80% usage)
{
  event: 'quota.warning',
  data: {
    used: number;
    limit: number;
    percentage: number;   // 80
    resets_at: string;   // ISO 8601
  }
}

// Event: quota.exceeded
{
  event: 'quota.exceeded',
  data: { used: number; limit: number; resets_at: string; }
}

// HMAC Signature Verification (Node.js example)
const crypto = require('crypto');
const sig = req.headers['x-docforge-signature'];
const payload = JSON.stringify(req.body);
const expected = 'sha256=' + crypto
  .createHmac('sha256', process.env.WEBHOOK_SECRET)
  .update(payload)
  .digest('hex');
if (!crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected))) {
  return res.status(401).send('Invalid signature');
}
```

---

## Appendix D: Monitoring & Alerting Reference

### D.1 — Key Metrics Per Service

| Service | Metric Name | Type | Labels | SLO Target |
|---|---|---|---|---|
| api-gateway | `http_request_duration_seconds` | Histogram | method, path, status | p99 < 200ms |
| api-gateway | `http_requests_total` | Counter | method, path, status | — |
| api-gateway | `rate_limit_rejections_total` | Counter | plan, endpoint | — |
| orchestrator | `conversion_jobs_total` | Counter | status, engine | — |
| orchestrator | `conversion_duration_seconds` | Histogram | engine, content_type | p95 < 15s |
| orchestrator | `queue_depth` | Gauge | queue_name, priority | < 1000 |
| worker-* | `worker_jobs_processed_total` | Counter | engine, status | — |
| worker-* | `worker_job_duration_seconds` | Histogram | engine | p99 < 60s |
| worker-* | `worker_active_jobs` | Gauge | engine | ≤ CONCURRENCY |
| webhook-service | `webhook_deliveries_total` | Counter | event, status | — |
| webhook-service | `webhook_delivery_latency_seconds` | Histogram | event | p95 < 5s |
| webhook-service | `webhook_delivery_success_rate` | Gauge | — | > 0.99 |
| billing-service | `billing_quota_checks_total` | Counter | plan, result | — |
| billing-service | `stripe_events_processed_total` | Counter | event_type, status | — |
| rabbitmq | `rabbitmq_queue_messages` | Gauge | queue | < 1000 |
| rabbitmq | `rabbitmq_queue_messages_ready` | Gauge | queue | < 500 |
| rabbitmq | `rabbitmq_queue_messages_unacked` | Gauge | queue | < 100 |
| postgres | `pg_connections_active` | Gauge | — | < 80% pool |
| postgres | `pg_replication_lag_bytes` | Gauge | replica | < 10MB |
| redis | `redis_memory_used_bytes` | Gauge | — | < 80% maxmemory |
| redis | `redis_connected_clients` | Gauge | — | < 500 |

### D.2 — Prometheus Alert Rules

```yaml
# infra/prometheus/alerts.yml
groups:
  - name: docforge.availability
    interval: 30s
    rules:

      - alert: APIGatewayDown
        expr: up{job="api-gateway"} == 0
        for: 1m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "API Gateway is down"
          description: "API Gateway pod {{ $labels.pod }} has been down for 1 minute."
          runbook: "https://runbooks.docforge.io/api-gateway-down"

      - alert: HighErrorRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > 0.01
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Error rate > 1% for 5 minutes"
          description: "Current error rate: {{ $value | humanizePercentage }}"
          runbook: "https://runbooks.docforge.io/high-error-rate"

      - alert: P99LatencyHigh
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
          ) > 1.0
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "p99 API latency > 1 second"
          description: "p99 latency is {{ $value }}s"

  - name: docforge.queue
    rules:

      - alert: QueueDepthCritical
        expr: rabbitmq_queue_messages{queue=~"conversions.*"} > 1000
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Conversion queue depth > 1000"
          description: "Queue {{ $labels.queue }} has {{ $value }} messages"
          runbook: "https://runbooks.docforge.io/queue-depth-high"

      - alert: DeadLetterQueueGrowing
        expr: rabbitmq_queue_messages{queue=~".*dlq.*"} > 10
        for: 2m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Dead letter queue has > 10 messages"

      - alert: NoWorkersConsuming
        expr: rabbitmq_queue_messages_unacked{queue=~"conversions.*"} == 0
              and rabbitmq_queue_messages{queue=~"conversions.*"} > 50
        for: 3m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Messages queued but no worker consuming"
          runbook: "https://runbooks.docforge.io/worker-stalled"

  - name: docforge.slo
    rules:

      - alert: AvailabilitySLOBreach
        expr: |
          (
            sum(rate(http_requests_total{status!~"5.."}[30m]))
            /
            sum(rate(http_requests_total[30m]))
          ) < 0.995
        for: 10m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Availability SLO breach — below 99.5%"
          description: "Current availability: {{ $value | humanizePercentage }}"

      - alert: ErrorBudgetBurnRateHigh
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[1h]))
            /
            sum(rate(http_requests_total[1h]))
          ) > 0.02
        for: 15m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Error budget burn rate is 2x expected"

  - name: docforge.infrastructure
    rules:

      - alert: PostgreSQLReplicationLag
        expr: pg_replication_lag_bytes > 10485760  # 10MB
        for: 5m
        labels:
          severity: warning
          team: data
        annotations:
          summary: "PostgreSQL replication lag > 10MB"

      - alert: RedisMemoryHigh
        expr: redis_memory_used_bytes / redis_config_maxmemory > 0.85
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Redis memory usage > 85%"

      - alert: PodCrashLooping
        expr: increase(kube_pod_container_status_restarts_total[1h]) > 3
        for: 0m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Pod {{ $labels.pod }} is crash-looping"
```

### D.3 — Grafana Dashboard Catalog

| Dashboard Name | ID | Description | Primary Audience |
|---|---|---|---|
| DocForge Overview | `df-001` | Service health, RPS, error rates, p99 latency — bird's eye | On-call |
| Conversion Funnel | `df-002` | Jobs by status, engine utilization, throughput over time | Engineering |
| Queue Health | `df-003` | Queue depths, consumer counts, DLQ monitoring, publish rate | Platform |
| Engine Performance | `df-004` | Per-engine latency distributions, success rates, resource usage | Engineering |
| SLO Tracker | `df-005` | Availability SLO burn rate, error budget remaining | Engineering + Leadership |
| Infrastructure | `df-006` | CPU/memory/disk per pod, node utilization, PVC usage | Platform |
| Database Health | `df-007` | PgBouncer pool stats, query latency, replication lag, locks | Data |
| Billing & Usage | `df-008` | Conversions/day by plan, quota utilization, Stripe event lag | Product + Finance |
| Webhook Delivery | `df-009` | Delivery success rate, retry counts, p95 latency, failures | Engineering |
| Security Events | `df-010` | Auth failures, rate limit hits, 401/403 rates by IP | Security |

### D.4 — SLI / SLO Definitions

| SLI | Measurement Method | SLO Target | Error Budget (30d) |
|---|---|---|---|
| Availability | (non-5xx requests / total requests) over 30-day rolling | 99.5% | 3.6 hours |
| Sync Conversion Latency | p95 of conversion_duration_seconds (sync jobs) | < 15s | — |
| Async Completion Latency | p95 of time from queued to completed | < 5 min | — |
| Webhook Delivery Success | (delivered / attempted) over 24-hour rolling | > 99% | 14.4 minutes/day |
| API Gateway Latency | p99 of http_request_duration_seconds | < 500ms | — |
| Queue Processing Rate | (consumed / produced) over 5-minute window | > 0.9 | — |

---

## Appendix E: Cost Estimation

### E.1 — Infrastructure Cost Per Stage (AWS us-east-1)

```
STAGE 0 — Local Development Only
  No cloud infrastructure
  Cost: $0/month

STAGE 1 — MVP on Minimal K8s
  EKS cluster (control plane):           $73/month
  2× t3.medium nodes (4 vCPU, 8GB):     $120/month
  RDS PostgreSQL db.t3.medium:           $55/month
  ElastiCache t3.micro (Redis):          $20/month
  S3 storage (50GB):                     $1/month
  ALB load balancer:                     $22/month
  Data transfer (~100GB):                $9/month
  ─────────────────────────────────────────────────
  TOTAL STAGE 1:                       ~$300/month

STAGE 2 — Full Engine Suite + Queue
  EKS cluster (control plane):           $73/month
  4× t3.xlarge nodes (16 vCPU, 32GB):   $480/month
  RabbitMQ (self-managed, 3× t3.large): $220/month
  RDS PostgreSQL db.t3.large + replica:  $220/month
  ElastiCache r6g.large (3-node):        $165/month
  S3 storage (500GB) + lifecycle:        $12/month
  NAT Gateway + data transfer:           $80/month
  ALB + WAF:                            $55/month
  ─────────────────────────────────────────────────
  TOTAL STAGE 2:                      ~$1,305/month

STAGE 3 — Auth + Billing + Multi-Tenancy
  EKS (control plane):                   $73/month
  6× m5.xlarge nodes (mixed workloads): $840/month
  RDS r6g.large + Multi-AZ replica:     $500/month
  ElastiCache r6g.large cluster (3-node):$330/month
  RabbitMQ (3× m5.large):               $280/month
  S3 (2TB + intelligent tiering):        $47/month
  Secrets Manager:                       $15/month
  Certificate Manager:                   $0 (free)
  WAF + Shield Standard:                 $30/month
  ─────────────────────────────────────────────────
  TOTAL STAGE 3:                      ~$2,115/month

STAGE 4 — Developer Experience + Public Launch
  EKS (2 node groups):                   $73/month
  8× m5.xlarge (app) + 6× c5.2xlarge:  $2,100/month
  RDS r6g.2xlarge + read replica:        $900/month
  ElastiCache r6g.xlarge (3-node):      $620/month
  CloudFront (docs + dashboard CDN):     $50/month
  SES (transactional email, 100k/mo):    $10/month
  Datadog or Grafana Cloud:             $200/month
  ─────────────────────────────────────────────────
  TOTAL STAGE 4:                      ~$3,953/month

STAGE 5 — Production Hardening
  (all Stage 4 resources +)
  GuardDuty:                            $100/month
  Security Hub:                          $30/month
  CloudTrail + S3 log archive:           $25/month
  Reserved instances savings (~35%):   -$850/month
  ─────────────────────────────────────────────────
  TOTAL STAGE 5:                      ~$3,258/month

STAGE 6 — Scale (1M conversions/month)
  EKS (3 node groups, 30+ workers):    $8,500/month
  RDS r6g.4xlarge + 2 read replicas:  $2,400/month
  ElastiCache r6g.2xlarge (3-node):   $1,800/month
  S3 (50TB + Glacier archival):         $900/month
  CloudFront (heavy CDN usage):         $400/month
  Reserved instance savings (~40%):  -$4,000/month
  ─────────────────────────────────────────────────
  TOTAL STAGE 6:                     ~$10,000/month
```

### E.2 — Cost Scaling Model

```
CONVERSION COST BREAKDOWN (per 1,000 conversions)

  Compute (worker pods):    $0.80   ← Dominant cost at scale
  Storage (S3 output):      $0.02   ← ~500KB avg PDF × 1K
  Network (egress):         $0.09   ← Download + webhook traffic
  Queue (RabbitMQ):         $0.05   ← Amortized over volume
  Database:                 $0.04   ← Reads/writes per job
  ───────────────────────────────────
  Total infra/1K:           $1.00   (at 100K conversions/month)
  Total infra/1K:           $0.65   (at 500K — economies of scale)
  Total infra/1K:           $0.45   (at 1M — reserved + spot mix)

GROSS MARGIN BY TIER:
  Free (100/month):        -$0.10/user/month  (acquisition cost)
  Starter ($29, 5K/month): $29 - ($0.65×5)  = $25.75 margin  (88.8%)
  Pro ($99, 25K/month):    $99 - ($0.65×25) = $82.75 margin  (83.6%)
  Business ($299, 100K):   $299 - ($0.65×100)=$234 margin    (78.3%)
  Enterprise (custom):     Custom — target 75%+ gross margin
```

### E.3 — Break-Even Analysis

```
FIXED MONTHLY COSTS (Stage 5, steady state):
  Infrastructure:                    $3,258
  Engineering (3 FTE × $12,500/mo):  $37,500
  Tooling (Datadog, PagerDuty, etc): $1,200
  Legal/accounting/other:            $2,000
  ─────────────────────────────────────────
  Total Monthly Fixed:               $43,958

BREAK-EVEN CALCULATION:
  Average Revenue Per User (ARPU): ~$85/month (weighted blend)
  Break-even users: $43,958 / $85 = 517 paying users

  Revenue milestones:
  100 users:  $8,500/month  — 19% of break-even
  250 users:  $21,250/month — 48% of break-even
  517 users:  $43,945/month — Break-even ✓
  1,000 users: $85,000/month — ~93% contribution margin
  2,000 users: $170,000/month — $126,042/month operating profit

  Runway at break-even: 6 months from launch (Stage 4) target.
```

### E.4 — Total Engineering Cost Estimate

| Stage | Duration | Headcount | Avg Monthly Cost | Total |
|---|---|---|---|---|
| Stage 0: Foundation | 2 weeks | 2 engineers | $25,000 | $12,500 |
| Stage 1: Core MVP | 6 weeks | 3 engineers | $37,500 | $56,250 |
| Stage 2: Engine Suite | 8 weeks | 4 engineers | $50,000 | $100,000 |
| Stage 3: Auth + Billing | 6 weeks | 4 engineers | $50,000 | $75,000 |
| Stage 4: Dev Experience | 6 weeks | 5 engineers | $62,500 | $93,750 |
| Stage 5: Hardening | 4 weeks | 4 engineers | $50,000 | $50,000 |
| Stage 6: Scale + Growth | Ongoing | 6+ engineers | $75,000+ | $225,000+ |
| **TOTAL to Launch** | **32 weeks** | — | — | **~$387,500** |

*Assumes $150K/yr fully loaded engineering cost. Add 20% for benefits, tooling, and overhead.*

---

## Appendix F: Glossary of Terms

| Term | Definition |
|---|---||
| **ADR** | Architecture Decision Record — a document capturing a significant technical decision, its context, and consequences. Stored in `/docs/adr/ADR-NNN-title.md`. |
| **Async Mode** | Conversion job submitted to queue, job ID returned immediately. Client polls or receives webhook when complete. |
| **Sync Mode** | Conversion job executed inline, HTTP connection held open until PDF returned (or timeout). Max 60s. |
| **Circuit Breaker** | Pattern that temporarily stops calls to a failing engine after N consecutive failures, allowing recovery time. Implemented in engine-manager. |
| **Chromium/Puppeteer** | Headless Chrome browser engine, highest fidelity for web content. Highest memory consumption (~600MB/instance). |
| **CODEOWNERS** | GitHub file mapping directory paths to owning teams/engineers for mandatory PR review routing. |
| **Dead Letter Queue (DLQ)** | RabbitMQ queue that receives messages after max retry attempts are exhausted. Monitored for operator review. |
| **Engine Fallback** | Automated failover to next engine in the priority chain when primary engine circuit opens. |
| **gVisor** | Google's container sandbox using a user-space kernel (runsc) to isolate untrusted workloads. Used for all conversion workers. |
| **HPA** | Horizontal Pod Autoscaler — Kubernetes native scaling based on CPU/memory/custom metrics. |
| **KEDA** | Kubernetes Event-Driven Autoscaler — scales pods based on external event sources like RabbitMQ queue depth. |
| **Kong** | API Gateway platform used for routing, authentication plugins, rate limiting, and observability at the edge. |
| **LibreOffice UNO** | Universal Network Objects — LibreOffice's component model used for headless document conversion via socket API. |
| **mTLS** | Mutual TLS — both client and server authenticate with certificates. Enforced by Istio service mesh for all inter-service calls. |
| **Paged.js** | Open-source JavaScript polyfill implementing W3C CSS Paged Media spec. Ideal for print-ready documents with running headers/footers. |
| **PgBouncer** | PostgreSQL connection pooler in transaction mode. Reduces connection overhead from hundreds of app connections to dozens of DB connections. |
| **Priority Queue** | RabbitMQ queue with priority levels: `high` (sync jobs), `medium` (async normal), `low` (bulk/batch). |
| **Publisher Confirms** | RabbitMQ feature where broker acknowledges message receipt, preventing silent message loss on publish. |
| **Quorum Queue** | RabbitMQ queue type using Raft consensus for durability across a cluster. Preferred over classic mirrored queues. |
| **RLS** | Row-Level Security — PostgreSQL feature enforcing per-row access control at the database layer. Used for tenant isolation. |
| **RPO** | Recovery Point Objective — maximum acceptable data loss, expressed as time (e.g., RPO=1h means restore to within 1 hour of failure). |
| **RTO** | Recovery Time Objective — maximum acceptable downtime (e.g., RTO=4h means system must be restored within 4 hours). |
| **SLI** | Service Level Indicator — a quantitative measure of service behavior (e.g., request success rate). |
| **SLO** | Service Level Objective — target value for an SLI (e.g., success rate ≥ 99.5%). |
| **Stage Gate** | A formal checkpoint between development stages requiring verification of a predefined checklist before work proceeds. |
| **Sync Mode** | See Async Mode (opposite). |
| **Tenant** | A customer organization with isolated data, separate S3 key namespace, and independent quota. |
| **WeasyPrint** | Python-based HTML/CSS to PDF converter implementing CSS 2.1, 3 selectors, and print media. Lightweight, deterministic output. |
| **Webhook** | HTTP POST callback to customer's endpoint triggered by job events (completion, failure, quota warning). |
| **wkhtmltopdf** | Qt WebKit-based HTML to PDF tool. Lower fidelity than Chromium but stable and resource-efficient for simple documents. |
| **Worker State Machine** | 10-state FSM governing conversion job lifecycle: queued → accepted → processing → completed \| failed \| timeout \| retrying \| cancelled \| rejected \| expunged. |

---

## Appendix G: Incident Runbook Index

*Each runbook lives at `https://runbooks.docforge.io/<slug>`. Below is the master index with trigger conditions and first-response actions.*

| Runbook ID | Title | Alert Trigger | First Response Action |
|---|---|---|---|
| RB-001 | api-gateway-down | `APIGatewayDown` | Check pod logs: `kubectl logs -n docforge-system -l app=api-gateway --tail=100` |
| RB-002 | high-error-rate | `HighErrorRate` | Check error breakdown by endpoint in `df-001` dashboard; look for 502/504 spike |
| RB-003 | queue-depth-high | `QueueDepthCritical` | Scale workers: `kubectl scale deploy worker-chromium -n docforge-workers --replicas=20` |
| RB-004 | worker-stalled | `NoWorkersConsuming` | Check worker pod status; restart if in `CrashLoopBackOff`; check RabbitMQ connection |
| RB-005 | database-connection-pool | `PgBouncerPoolExhausted` | Check for long-running queries; kill idle connections; scale PgBouncer if needed |
| RB-006 | dlq-growing | `DeadLetterQueueGrowing` | Inspect DLQ messages via Management UI; check for malformed payloads or engine crash |
| RB-007 | pod-crash-loop | `PodCrashLooping` | `kubectl describe pod <name>`; check resource limits; review recent deployment |
| RB-008 | redis-memory-high | `RedisMemoryHigh` | Check key distribution: `redis-cli --bigkeys`; force expire stale cache keys |
| RB-009 | stripe-webhook-lag | `StripeWebhookLag` | Check billing-service logs; verify Stripe endpoint health; replay failed events |
| RB-010 | full-outage | Manual | Declare incident in PagerDuty; post to `#incidents`; follow SEV-1 protocol |

---

## Appendix H: Quick Reference — Git Workflow

```
BRANCH STRATEGY (GitHub Flow + Environment Branches)

main ──────────────────────────────────────────────▶ production
  │                                                    (manual approval)
  ├─ staging ────────────────────────────────────────▶ staging env
  │    (auto-deployed on merge)                        (auto E2E tests)
  │
  ├─ feature/DOCF-123-engine-weasyprint ─── PR ──▶ main
  ├─ fix/DOCF-456-webhook-retry-logic ───── PR ──▶ main
  ├─ chore/DOCF-789-dependency-updates ──── PR ──▶ main
  └─ hotfix/DOCF-999-production-issue ───── PR ──▶ main + cherry-pick staging

COMMIT FORMAT (Conventional Commits)
  feat(engine): add WeasyPrint custom font support
  fix(webhook): correct HMAC signature on retry attempts
  chore(deps): bump puppeteer from 21.0.0 to 22.1.0
  perf(queue): implement publisher confirms for message durability
  docs(api): add batch conversion endpoint specification
  test(worker): add fixture tests for LibreOffice DOCX conversion
  ci(pipeline): add Trivy scan step to image build workflow

PR CHECKLIST (enforced by .github/pull_request_template.md)
  [ ] Tests added/updated for changed code
  [ ] API spec updated if endpoints changed
  [ ] Environment variable table updated if new vars added
  [ ] CHANGELOG.md entry added
  [ ] No secrets committed (detected by git-secrets)
  [ ] Docker image builds successfully
  [ ] Self-reviewed diff in GitHub before requesting review
```

---

*End of Appendices. This document is a living reference — update stage gate checklists as gates are passed, archive completed items, and append new runbooks as incidents occur. Version this document alongside the main codebase in `/docs/roadmap/appendices.md`.*

---


---

## DOCUMENT METADATA

| Field | Value |
|---|---|
| **Document ID** | DOCFORGE-ROADMAP-001 |
| **Version** | 1.0 |
| **Status** | Approved |
| **Total Stages** | 7 (Stage 0-6) |
| **Timeline** | 48+ weeks (~12 months) |
| **Team Size Range** | 6-35 people |
| **Prior Documents** | DocForge_Product_Architecture.md, DocForge_Systems_Skeleton.md |
| **Next Document** | DocForge_Sprint_Plans.md (per-sprint breakdowns) |

---

*End of DocForge Development Roadmap v1.0*
