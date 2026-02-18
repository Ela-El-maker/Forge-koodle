# DocForge Systems Skeleton
## Complete System Architecture & Implementation Guide

**Version:** 1.0  
**Date:** February 18, 2026  
**Author:** Systems Architecture Team  
**Status:** Implementation-Ready Draft  
**Companion Document:** DocForge_Product_Architecture.md (Product Strategy & Market Analysis)

---

## Document Purpose

This document defines the **complete system skeleton** for the DocForge file conversion platform. It is the engineering team's primary reference for understanding how every component communicates, how data flows through the system, how failures are handled, and how the system scales.

**This document does NOT redesign the product concept.** It focuses exclusively on:
- System structure and service boundaries
- Communication patterns (sync vs async)
- Request/response flows and timing
- Failure detection, recovery, and retry logic
- Scaling strategies and deployment topology
- Observability and distributed tracing

**Audience:** Backend engineers, DevOps/SRE, and technical leads building DocForge.

---

## Table of Contents

1. [High-Level System Skeleton (Logical Architecture Diagram)](#section-1)
2. [Service-to-Service Call Graph](#section-2)
3. [End-to-End Request Flow (Happy Path)](#section-3)
4. [Async Job Processing Flow (Worker Execution)](#section-4)
5. [Request/Response Timing Model](#section-5)
6. [Failure Scenarios](#section-6)
7. [Scaling Model](#section-7)
8. [Deployment Diagram](#section-8)
9. [Observability & Tracing Flow](#section-9)
10. [Full End-to-End Trace (Single Job Walkthrough)](#section-10)

---

<a id="section-1"></a>

# Section 1: High-Level System Skeleton (Logical Architecture Diagram)

## Overview

DocForge is structured across three distinct network zones: a **Public Zone** where clients initiate requests, a **DMZ** where the API Gateway enforces security and rate limiting, and a **Private Zone** where all backend services operate in isolation from direct external access. The following diagrams capture this topology from three perspectives: logical component layout, file data flow, and control command propagation. Each diagram is followed by an exhaustive narrative covering every connection, its protocol, and its engineering rationale.

---

## Diagram A: Logical Component View

This diagram shows every service, its zone placement, and the static relationships between components.

```
╔══════════════════════════════════════════════════════════════════════════════════════════════╗
║  PUBLIC ZONE                                                                                 ║
║                                                                                              ║
║   ┌─────────────────────┐          ┌──────────────────────────┐                            ║
║   │   Browser / Dashboard│          │  Developer API Client     │                            ║
║   │   (React SPA)        │          │  (curl, SDK, webhook rcvr)│                            ║
║   └──────────┬──────────┘          └────────────┬─────────────┘                            ║
║              │  HTTPS/443                        │  HTTPS/443                               ║
║              │  Bearer JWT                       │  X-API-Key header                        ║
╚══════════════╪═══════════════════════════════════╪══════════════════════════════════════════╝
               │                                   │
╔══════════════╪═══════════════════════════════════╪══════════════════════════════════════════╗
║  DMZ                                             │                                          ║
║              ▼                                   ▼                                          ║
║   ┌──────────────────────────────────────────────────────────┐                            ║
║   │              API GATEWAY (Kong / Traefik)                 │                            ║
║   │  • TLS termination          • Route matching             │                            ║
║   │  • API key validation       • Rate limit enforcement     │                            ║
║   │  • JWT header extraction    • Request logging plugin     │                            ║
║   │  • IP allowlist / WAF rules • Payload size check ≤50MB   │                            ║
║   └───────────────────────────┬──────────────────────────────┘                            ║
║                               │  HTTP/1.1 or HTTP/2                                        ║
║                               │  Forwarded headers + X-Consumer-ID                        ║
╚═══════════════════════════════╪══════════════════════════════════════════════════════════╝
                                │
╔═══════════════════════════════╪════════════════════════════════════════════════════════════╗
║  PRIVATE ZONE                 │                                                            ║
║                               ▼                                                            ║
║         ┌─────────────────────────────────────┐                                           ║
║         │           AUTH SERVICE               │                                           ║
║         │  • JWT validation (RS256)            │◄──── Redis cache (token blacklist)        ║
║         │  • API key lookup + RBAC check       │      TCP/6379                             ║
║         │  • OAuth2 token exchange             │                                           ║
║         │  • Tenant context resolution         │                                           ║
║         └───────────────┬─────────────────────┘                                           ║
║                         │ HTTP 200 + {user_id, tenant_id, plan, scopes}                   ║
║                         ▼                                                                  ║
║         ┌─────────────────────────────────────┐       ┌──────────────────────────────┐   ║
║         │         JOB MANAGER SERVICE          │──────►│         PostgreSQL DB         │   ║
║         │  • Validate input payload            │  SQL  │  • jobs table                │   ║
║         │  • Generate job_id (UUIDv4)          │  TCP  │  • users table               │   ║
║         │  • Write job record (PENDING)        │ /5432 │  • api_keys table            │   ║
║         │  • Generate presigned upload URL     │       │  • usage_records table       │   ║
║         │  • Enqueue job to RabbitMQ           │       │  • webhook_configs table     │   ║
║         │  • Poll job status for sync API      │       │                              │   ║
║         └───────┬──────────────────────────────┘       │  Read Replica ──────────────│   ║
║                 │                          ▲            └──────────────────────────────┘   ║
║                 │  AMQP 0-9-1             │                                                ║
║                 │  TCP/5672               │ job_status updates                             ║
║                 ▼                         │ (SQL UPDATE)                                   ║
║         ┌───────────────────────────────────────────────────────────────────────────────┐  ║
║         │                      RABBITMQ CLUSTER (3 nodes)                                │  ║
║         │  Exchange: docforge.jobs (topic)      Exchange: docforge.dlx (dead-letter)     │  ║
║         │  Queue: jobs.high    (priority ≥ 8)   Queue: jobs.dlq (failed, no retry left) │  ║
║         │  Queue: jobs.normal  (priority 4-7)                                            │  ║
║         │  Queue: jobs.low     (priority 1-3)                                            │  ║
║         └──────────────────────────┬────────────────────────────────────────────────────┘  ║
║                                    │  AMQP PUSH (job envelope)                             ║
║                                    ▼                                                        ║
║         ┌─────────────────────────────────────────────────────────────────────────────────┐ ║
║         │                        WORKER POOL (auto-scaled)                                 │ ║
║         │                                                                                  │ ║
║         │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐│ ║
║         │  │  Worker-001  │  │  Worker-002  │  │  Worker-003  │  │  Worker-N (dynamic)  ││ ║
║         │  │  NACK→requeue│  │  ACK on done │  │  Heartbeat   │  │  Spun up at depth>50 ││ ║
║         │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘│ ║
║         └─────────╪────────────────╪─────────────────╪───────────────────────╪────────────┘ ║
║                   │  spawn process  │                  │                       │              ║
║         ┌─────────▼─────────────────▼──────────────────▼───────────────────────▼───────────┐ ║
║         │                     CONVERTER ENGINES (sandboxed)                                  │ ║
║         │                                                                                    │ ║
║         │  ┌───────────────┐  ┌───────────────┐  ┌───────────┐  ┌────────┐  ┌───────────┐ │ ║
║         │  │   Chromium /  │  │  LibreOffice  │  │  Sharp /  │  │ Pandoc │  │WeasyPrint │ │ ║
║         │  │   Playwright  │  │  (headless)   │  │  libvips  │  │        │  │           │ │ ║
║         │  │  HTML→PDF     │  │  DOCX→PDF     │  │  img conv │  │ MD→PDF │  │HTML→PDF   │ │ ║
║         │  │  seccomp BPF  │  │  seccomp BPF  │  │ no net    │  │no net  │  │no net     │ │ ║
║         │  └───────────────┘  └───────────────┘  └───────────┘  └────────┘  └───────────┘ │ ║
║         └──────────────────────────────────┬───────────────────────────────────────────────┘ ║
║                                            │  file_bytes (PUT)                               ║
║                                            ▼                                                  ║
║         ┌──────────────────────────────────────────────────────┐                            ║
║         │         OBJECT STORAGE (S3 / MinIO)                  │◄────────────────────────── ║
║         │  Bucket: docforge-inputs   Bucket: docforge-outputs   │   Presigned GET URL        ║
║         │  Path: /{tenant_id}/{job_id}/input.{ext}             │   sent to client (CDN)     ║
║         │  Path: /{tenant_id}/{job_id}/output.{ext}            │                            ║
║         │  Lifecycle: inputs 24h TTL, outputs 7d TTL           │                            ║
║         └──────────────────────────────────────────────────────┘                            ║
║                                            │                                                  ║
║                                            │  CDN Origin Pull                                ║
║                                            ▼                                                  ║
║         ┌──────────────────────────────────────────────────────┐                            ║
║         │         CDN (CloudFront / Cloudflare)                 │                            ║
║         │  • Caches output files at edge PoPs                  │                            ║
║         │  • Signed URL enforcement                             │                            ║
║         │  • HTTPS only, HSTS headers                          │                            ║
║         └──────────────────────────────────────────────────────┘                            ║
║                                                                                               ║
║         ┌─────────────────────────────────────────────────────────────────────────────────┐  ║
║         │                         REDIS CLUSTER                                            │  ║
║         │  DB 0: Rate limit counters (sliding window, per api_key)                        │  ║
║         │  DB 1: Job status cache  {job_id → status, TTL 300s}                           │  ║
║         │  DB 2: Token blacklist   {jti → exp_ts}                                        │  ║
║         │  DB 3: Presigned URL cache {storage_key → url, TTL 840s}                       │  ║
║         └─────────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                               ║
║         ┌─────────────────────────────────────────────────────────────────────────────────┐  ║
║         │                       WEBHOOK SERVICE                                            │  ║
║         │  • Subscribes to job completion events (RabbitMQ fanout)                        │  ║
║         │  • Reads webhook_configs from PostgreSQL                                        │  ║
║         │  • Delivers HTTPS POST with HMAC-SHA256 signature                               │  ║
║         │  • Retries: exponential backoff, max 5 attempts, 24h window                    │  ║
║         └─────────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                               ║
║         ┌─────────────────────────────────────────────────────────────────────────────────┐  ║
║         │             LOGGING / OBSERVABILITY STACK                                        │  ║
║         │                                                                                  │  ║
║         │  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │  ║
║         │  │  Prometheus │  │    Grafana   │  │  Loki (logs) │  │  Jaeger (traces)     │ │  ║
║         │  │  /metrics   │  │  dashboards  │  │  log aggr.   │  │  distributed tracing │ │  ║
║         │  └─────────────┘  └──────────────┘  └──────────────┘  └──────────────────────┘ │  ║
║         └─────────────────────────────────────────────────────────────────────────────────┘  ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════╝
```

### Narrative: Logical Component View

**Client to API Gateway (HTTPS/443):** Both browser-based dashboard users and developer API clients connect to the API Gateway over TLS 1.2+. The API Gateway is the only component exposed to the public internet. Browser clients send a `Bearer` JWT in the `Authorization` header, while API clients send an `X-API-Key` header. The gateway enforces payload size limits (≤50MB) and rejects malformed requests before any backend service is involved. Kong or Traefik handles TLS termination here, so no internal service needs to manage certificates. This boundary uses HTTP/1.1 or HTTP/2 depending on client capability.

**API Gateway to Auth Service (HTTP, internal):** The API Gateway forwards every authenticated request to the Auth Service via a synchronous HTTP call (typically implemented as a Kong plugin or Traefik middleware). This call passes the raw credential (JWT or API key) and receives back a structured identity payload: `{user_id, tenant_id, plan, scopes}`. The Auth Service uses RS256 JWT validation against a cached JWKS endpoint, performs API key lookups in PostgreSQL (with Redis caching for hot keys), and resolves RBAC permissions. The gateway then attaches the identity payload to forwarded headers (`X-Consumer-ID`, `X-Tenant-ID`) before passing the request downstream.

**Auth Service to Redis (TCP/6379):** The Auth Service maintains a token blacklist in Redis DB 2, keyed by JWT `jti` claim. On every JWT validation, it checks this set before accepting the token as valid. This is critical for immediate token revocation (logout, API key rotation) without waiting for natural JWT expiry. The connection uses the standard Redis protocol over TCP.

**API Gateway to Job Manager Service (HTTP/2, internal):** After successful authentication, the gateway routes the request to the Job Manager. The request carries the authenticated headers plus the original request body. The Job Manager is responsible for the full job creation lifecycle: validating the input payload schema, generating a `job_id` (UUIDv4), writing the initial job record with status `PENDING` to PostgreSQL, generating a presigned S3 upload URL, and enqueuing the job to RabbitMQ. The HTTP/2 connection enables multiplexing for high-concurrency scenarios.

**Job Manager to PostgreSQL (SQL/TCP 5432):** All job lifecycle state changes are persisted to PostgreSQL. The `jobs` table is the authoritative record of every job's state, metadata, and timing. The Job Manager uses a connection pool (PgBouncer in transaction mode) to avoid holding idle connections. Read-heavy queries (job status polling, dashboard listing) are routed to the read replica to preserve write throughput on the primary.

**Job Manager to RabbitMQ (AMQP 0-9-1, TCP 5672):** Job enqueuing uses the AMQP protocol to a topic exchange (`docforge.jobs`). The routing key encodes the job priority (e.g., `job.high`, `job.normal`, `job.low`), allowing RabbitMQ to route messages to the appropriate priority queue. The message payload is a compact JSON envelope. RabbitMQ is deployed as a 3-node cluster with quorum queues for durability — a message is only ACKed back to the producer after it is written to a quorum of nodes.

**RabbitMQ to Worker Pool (AMQP consumer, push):** Workers hold persistent AMQP connections and subscribe to their assigned queue with a `prefetch_count` of 1, meaning each worker holds exactly one unacknowledged message at a time. RabbitMQ pushes messages to workers; workers do not poll. This push model minimizes latency between enqueue and processing. If a worker dies mid-processing, the unacknowledged message is requeued automatically after the heartbeat timeout (60 seconds).

**Workers to Converter Engines (subprocess / IPC):** Workers spawn converter engine processes via OS-level subprocess calls (e.g., `subprocess.Popen` in Python or `child_process.spawn` in Node.js). Engines run in isolated sandboxes enforced by seccomp BPF profiles — they cannot make network calls, cannot fork additional privileged processes, and have filesystem access limited to a tmpfs work directory. Communication is via stdin/stdout or a local Unix socket depending on the engine.

**Workers to S3 (HTTPS PUT):** After conversion completes, the worker uploads the output file directly to the S3-compatible object storage using an HTTPS PUT request with a presigned URL or IAM role credentials. The upload uses multipart upload for files >5MB. The output object is placed under the path `/{tenant_id}/{job_id}/output.{ext}`, ensuring strict tenant isolation at the storage layer.

**S3 to CDN (origin pull):** CloudFront or Cloudflare is configured with the S3 bucket as its origin. When a client requests a file download URL, the Webhook Service or Job Manager generates a signed CDN URL (not a raw S3 URL) with a 15-minute expiry. The CDN fetches from S3 on a cache miss and serves from edge PoPs on subsequent requests, reducing latency for geographically distributed clients and offloading S3 egress costs.

**Webhook Service to RabbitMQ (AMQP consumer, fanout):** The Webhook Service subscribes to a fanout exchange (`docforge.events`) that receives copies of all job completion and failure events. The Webhook Service queries PostgreSQL for the tenant's configured webhook endpoint and HMAC secret, then delivers an HTTPS POST to the client's endpoint. Retries use exponential backoff: 30s, 2m, 8m, 32m, 128m. The HMAC-SHA256 signature over the request body allows clients to verify authenticity.

**Observability (Prometheus scrape, Loki push, Jaeger trace export):** Every service exposes a `/metrics` endpoint in Prometheus exposition format, scraped every 15 seconds. Structured JSON logs are shipped to Loki via the Promtail agent. Distributed traces use OpenTelemetry SDKs with Jaeger as the backend, allowing end-to-end trace correlation from API Gateway through Worker using a `trace_id` propagated in request headers.

---

## Diagram B: Data Flow View (File Movement Through the System)

This diagram traces the exact path of file bytes and metadata from client upload through conversion to client download.

```
 STEP 1: CLIENT INITIATES JOB
 ─────────────────────────────────────────────────────────────────────────────────────────────

  [Client]
     │
     │  POST /v1/jobs
     │  Headers: X-API-Key: dfk_live_xxx
     │  Body: {
     │    "input_format": "docx",
     │    "output_format": "pdf",
     │    "options": {"page_size": "A4", "orientation": "portrait"},
     │    "webhook_url": "https://client.example.com/hooks/docforge"
     │  }
     ▼
  [API Gateway]
     │  Validate API key → Auth Service
     │  Auth returns: {user_id: "u_abc", tenant_id: "t_xyz", plan: "pro"}
     │  Rate limit check: 60 req/min remaining → PASS
     │
     │  Forward to Job Manager:
     │  X-User-ID: u_abc
     │  X-Tenant-ID: t_xyz
     │  X-Plan: pro
     ▼
  [Job Manager]
     │
     │  1. Validate payload schema
     │  2. Check quota: SELECT SUM(file_size_bytes) FROM usage_records
     │     WHERE tenant_id='t_xyz' AND created_at > NOW()-INTERVAL '30d'
     │  3. INSERT INTO jobs (
     │       id='job_8f3a...', user_id='u_abc', tenant_id='t_xyz',
     │       status='PENDING', input_format='docx', output_format='pdf',
     │       converter_engine='libreoffice', priority=5,
     │       created_at=NOW()
     │     )
     │  4. Generate presigned S3 PUT URL:
     │     Key: t_xyz/job_8f3a.../input.docx
     │     Expiry: 900s
     │     Max-size enforced via Content-Length condition
     │
     │  5. Cache job status in Redis:
     │     SET job:job_8f3a... PENDING EX 300
     │
     ├──────────────────────────────────────────────────────────────────────────────────────
     │  Response to Client:
     │  HTTP 202 Accepted
     │  {
     │    "job_id": "job_8f3a4d91-...",
     │    "status": "PENDING",
     │    "upload_url": "https://s3.docforge.io/docforge-inputs/t_xyz/job_8f3a.../
     │                   input.docx?X-Amz-Signature=...",
     │    "upload_expires_at": "2024-01-15T10:15:00Z",
     │    "poll_url": "https://api.docforge.io/v1/jobs/job_8f3a4d91-..."
     │  }


 STEP 2: CLIENT UPLOADS FILE
 ─────────────────────────────────────────────────────────────────────────────────────────────

  [Client]
     │
     │  PUT https://s3.docforge.io/docforge-inputs/t_xyz/job_8f3a.../input.docx
     │  Headers:
     │    Content-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document
     │    Content-Length: 2457890
     │    x-amz-checksum-sha256: <sha256_of_file>
     │  Body: [raw DOCX bytes, 2.45 MB]
     ▼
  [S3 / MinIO]
     │  Validates presigned signature
     │  Validates Content-Length against policy condition
     │  Stores object at: docforge-inputs/t_xyz/job_8f3a.../input.docx
     │  Stores metadata: ETag, checksum, Content-Type
     │
     │  Fires S3 event notification → SNS/SQS (optional trigger path)
     │  OR: Client signals Job Manager via:
     │
     ▼
  [Client → API Gateway → Job Manager]
     │  POST /v1/jobs/job_8f3a.../confirm-upload
     │  Body: {"checksum_sha256": "<sha256>", "file_size_bytes": 2457890}
     │
  [Job Manager]
     │  Verify file exists in S3: HeadObject on storage key
     │  Verify checksum matches
     │  UPDATE jobs SET status='PENDING', file_size_bytes=2457890,
     │    input_storage_key='t_xyz/job_8f3a.../input.docx'
     │    WHERE id='job_8f3a...'
     │
     │  Publish to RabbitMQ exchange: docforge.jobs
     │  Routing key: job.normal
     │  Message payload:
     │  {
     │    "job_id": "job_8f3a...",
     │    "tenant_id": "t_xyz",
     │    "user_id": "u_abc",
     │    "input_storage_key": "t_xyz/job_8f3a.../input.docx",
     │    "input_format": "docx",
     │    "output_format": "pdf",
     │    "converter_engine": "libreoffice",
     │    "options": {"page_size": "A4", "orientation": "portrait"},
     │    "priority": 5,
     │    "retry_count": 0,
     │    "enqueued_at": "2024-01-15T10:00:05Z"
     │  }
     │  Message properties:
     │    delivery_mode: 2 (persistent)
     │    message_id: "msg_9c2b..."
     │    expiration: "3600000"  (1 hour TTL, then DLX)


 STEP 3: WORKER PROCESSES FILE
 ─────────────────────────────────────────────────────────────────────────────────────────────

  [RabbitMQ] ──PUSH message──► [Worker-003]
                                    │
                                    │  1. Parse job envelope
                                    │  2. UPDATE jobs SET status='PROCESSING',
                                    │        started_at=NOW(), updated_at=NOW()
                                    │     WHERE id='job_8f3a...'
                                    │  3. SET job:job_8f3a... PROCESSING EX 300 (Redis)
                                    │
                                    │  4. Generate presigned GET URL for input:
                                    │     https://s3.docforge.io/docforge-inputs/
                                    │     t_xyz/job_8f3a.../input.docx?expiry=300s
                                    │
                                    │  5. Download input file:
                                    │     GET presigned_url → [file_bytes] into /tmp/work/job_8f3a/
                                    │     Verify SHA256 checksum post-download
                                    │
                                    │  6. Spawn LibreOffice subprocess:
                                    │     libreoffice --headless --convert-to pdf
                                    │       --outdir /tmp/work/job_8f3a/
                                    │       /tmp/work/job_8f3a/input.docx
                                    │     Timeout: 120s
                                    │     seccomp profile: /etc/seccomp/libreoffice.json
                                    │
                                    │  7. Conversion completes:
                                    │     Output file: /tmp/work/job_8f3a/input.pdf
                                    │     Output size: 1834221 bytes
                                    │     Duration: 4250ms
                                    │
                                    │  8. Upload output to S3:
                                    │     PUT docforge-outputs/t_xyz/job_8f3a.../output.pdf
                                    │     Content-Type: application/pdf
                                    │     Metadata: {"source_job_id": "job_8f3a...",
                                    │               "engine": "libreoffice-7.6.4"}
                                    │
                                    │  9. UPDATE jobs SET
                                    │        status='COMPLETED',
                                    │        output_storage_key='t_xyz/job_8f3a.../output.pdf',
                                    │        completed_at=NOW(),
                                    │        duration_ms=4250,
                                    │        file_size_bytes=1834221
                                    │     WHERE id='job_8f3a...'
                                    │
                                    │  10. Publish completion event to docforge.events fanout
                                    │  11. ACK message to RabbitMQ
                                    │  12. Clean up /tmp/work/job_8f3a/ recursively


 STEP 4: NOTIFICATION AND DOWNLOAD
 ─────────────────────────────────────────────────────────────────────────────────────────────

  [Webhook Service] ◄── docforge.events fanout ──
       │
       │  SELECT webhook_url, hmac_secret FROM webhook_configs
       │    WHERE tenant_id='t_xyz' AND event_type='job.completed'
       │
       │  Build payload:
       │  {
       │    "event": "job.completed",
       │    "job_id": "job_8f3a...",
       │    "status": "COMPLETED",
       │    "output_url": "https://cdn.docforge.io/outputs/t_xyz/job_8f3a.../output.pdf
       │                   ?token=<signed_cdn_token>&expires=1705317600",
       │    "file_size_bytes": 1834221,
       │    "duration_ms": 4250,
       │    "completed_at": "2024-01-15T10:00:09Z"
       │  }
       │  Signature: X-DocForge-Signature: sha256=<hmac_sha256(secret, body)>
       │
       │  POST https://client.example.com/hooks/docforge
       │  Expect HTTP 2xx within 10s timeout
       ▼
  [Client webhook receiver] → processes event, extracts output_url
       │
       │  GET https://cdn.docforge.io/outputs/t_xyz/job_8f3a.../output.pdf
       │      ?token=<signed_cdn_token>&expires=1705317600
       ▼
  [CDN] → validates signed token → cache MISS → fetches from S3 → streams to client
```

### Narrative: Data Flow View

**Step 1 — Job creation as a two-phase protocol:** DocForge separates job creation from file upload intentionally. The initial `POST /v1/jobs` call establishes the job record and quota reservation *before* the file is transferred. This prevents race conditions where a file arrives before the job record exists, and allows the platform to enforce quota at the earliest possible point without holding an HTTP connection open during a potentially slow file upload. The 202 Accepted response with a presigned upload URL keeps the API Gateway out of the data path for file bytes entirely — large files never traverse the gateway.

**Step 2 — Direct-to-S3 upload:** By having clients upload directly to S3 using a presigned PUT URL, the platform achieves three goals simultaneously: the API Gateway is not a bottleneck for large files, upload bandwidth is bounded only by S3's capacity, and file storage is guaranteed before the job enters the processing queue. The upload confirmation endpoint (`POST /confirm-upload`) is a lightweight call that triggers the job to be enqueued — this is the signal that the file is ready for processing. The checksum verification step prevents processing corrupt uploads.

**Step 3 — Worker download before conversion:** Workers download the input file from S3 before spawning the converter engine rather than streaming directly. This is intentional: the converter engines (especially LibreOffice) require a complete file on a local filesystem path. The tmpfs work directory (`/tmp/work/{job_id}/`) is wiped after every job, and the 120-second subprocess timeout prevents runaway conversions from blocking the worker indefinitely.

**Step 4 — Signed CDN URLs for secure delivery:** Output files are never served directly from S3 URLs in production. The CDN URL contains a time-limited signed token, meaning even if a client leaks the URL, it expires. The CDN layer also provides geographic performance benefits and offloads S3 GET traffic significantly for popular outputs.

---

## Diagram C: Control Flow View (Command Propagation)

This diagram shows how commands, state changes, and control signals propagate through the system, independent of data movement.

```
  CONTROL PLANE: JOB LIFECYCLE STATE MACHINE
 ─────────────────────────────────────────────────────────────────────────────────────────────

  CLIENT                API GW          AUTH SVC         JOB MGR          RABBITMQ
    │                     │                │                │                │
    │──POST /v1/jobs──────►│                │                │                │
    │                     │──validate_key──►│                │                │
    │                     │◄──{identity}────│                │                │
    │                     │──forward+hdrs──►│                │                │
    │                     │                │──INSERT job────►│ (PostgreSQL)    │
    │                     │                │──presign_url───►│ (S3 SDK call)   │
    │                     │                │──publish────────────────────────►│
    │                     │                │                │   AMQP CONFIRM  │
    │                     │                │◄────────────────────────────────│
    │◄──202 + upload_url──│                │                │                │
    │                     │                │                │                │
    ├─ [Client uploads to S3 directly, no gateway involved] ─────────────────────────────────
    │                     │                │                │                │
    │──POST /confirm──────►│                │                │                │
    │                     │──forward───────►│                │                │
    │                     │                │──HeadObject────►│ (S3 HeadObject) │
    │                     │                │──UPDATE PENDING►│ (PostgreSQL)    │
    │                     │                │──publish───────────────────────►│
    │◄──200 OK────────────│                │                │                │
    │                     │                │                │                │
  WORKER          RABBITMQ           JOB MGR          POSTGRESQL        REDIS
    │                │                  │                  │               │
    │◄──PUSH message─│                  │                  │               │
    │──PROCESSING────────────────────────────────────────►│               │
    │──SET PROCESSING──────────────────────────────────────────────────────►│
    │                │                  │                  │               │
    │  [spawns converter subprocess, timeout=120s]         │               │
    │                │                  │                  │               │
    │  [on success]  │                  │                  │               │
    │──COMPLETED─────────────────────────────────────────►│               │
    │──SET COMPLETED───────────────────────────────────────────────────────►│
    │──publish event─►│ (docforge.events fanout)           │               │
    │──ACK message───►│                 │                  │               │
    │                │                  │                  │               │
    │  [on failure, retry_count < 3]    │                  │               │
    │──UPDATE FAILED─────────────────────────────────────►│               │
    │──increment retry_count──────────────────────────────►│               │
    │  [re-enqueue with retry_count+1 and backoff delay]   │               │
    │──NACK + requeue►│                 │                  │               │
    │                │                  │                  │               │
    │  [on failure, retry_count = 3]    │                  │               │
    │──UPDATE FAILED─────────────────────────────────────►│               │
    │──publish failure event──►│(docforge.events)          │               │
    │──NACK no-requeue►│ (message goes to DLX/DLQ)         │               │
    │──ACK message───►│                 │                  │               │


  CONTROL PLANE: AUTOSCALING SIGNALS
 ─────────────────────────────────────────────────────────────────────────────────────────────

  PROMETHEUS          RABBITMQ MGMT API      KEDA / HPA         WORKER PODS
      │                      │                    │                   │
      │──scrape queue depth──►│                   │                   │
      │◄──{jobs.normal: 147}──│                   │                   │
      │                       │                   │                   │
      │──expose metric────────────────────────────►│                  │
      │  rabbitmq_queue_messages_ready=147         │                  │
      │                       │                   │                   │
      │                       │  [threshold: >50]  │                  │
      │                       │──scale decision───►│                  │
      │                       │                   │──spawn workers────►│
      │                       │                   │  target replicas=8 │
      │                       │                   │                   │
      │  [queue drains below 10]                   │                  │
      │──expose metric────────────────────────────►│                  │
      │  rabbitmq_queue_messages_ready=7            │                  │
      │                       │                   │──scale down───────►│
      │                       │                   │  target replicas=2 │
      │                       │                   │  (min replicas=2)  │


  CONTROL PLANE: RATE LIMITING ENFORCEMENT
 ─────────────────────────────────────────────────────────────────────────────────────────────

  CLIENT          API GATEWAY             REDIS                AUTH SERVICE
    │                  │                    │                       │
    │──Request #61─────►│                   │                       │
    │                  │──EVALSHA script────►│                       │
    │                  │  key: rl:dfk_xxx   │                       │
    │                  │  window: 60s       │                       │
    │                  │  limit: 60         │                       │
    │                  │◄──{count: 61, ttl: 23s}                   │
    │                  │  [count > limit → reject]                  │
    │◄──429 Too Many───│                   │                       │
    │   Retry-After: 23│                   │                       │
    │                  │                   │                       │


  CONTROL PLANE: WEBHOOK DELIVERY WITH RETRY
 ─────────────────────────────────────────────────────────────────────────────────────────────

  RABBITMQ           WEBHOOK SVC           POSTGRESQL         CLIENT ENDPOINT
      │                   │                    │                     │
      │──push event───────►│                   │                     │
      │                   │──SELECT configs────►│                     │
      │                   │◄──{url, secret}─────│                     │
      │                   │                    │                     │
      │                   │──POST + HMAC sig───────────────────────►│
      │                   │  timeout: 10s      │                     │
      │                   │◄──[timeout/5xx]─────────────────────────│
      │                   │                    │                     │
      │                   │  [attempt 1 failed, schedule retry]      │
      │                   │──UPDATE delivery_attempts=1──────────────►│(webhook_deliveries tbl)
      │                   │                    │                     │
      │                   │  [wait 30s backoff]│                     │
      │                   │──POST + HMAC sig───────────────────────►│
      │                   │◄──HTTP 200──────────────────────────────│
      │                   │──UPDATE delivered=true───────────────────►│
      │                   │──ACK event to RabbitMQ                   │
```

### Narrative: Control Flow View

**Job creation control sequence:** The control flow for job creation is synchronous from the client's perspective but involves four distinct systems. The critical design decision is that the Job Manager only returns a 202 after confirming three things have succeeded: the job record is written to PostgreSQL (durable), the presigned URL is generated (S3 SDK call, which can fail), and the AMQP publish is confirmed (RabbitMQ publisher confirms are enabled). If any of these three steps fail, the entire operation is rolled back and the client receives an appropriate error. This prevents orphaned job records and ensures every job in PostgreSQL has a corresponding message in flight.

**Retry control loop:** The retry mechanism is controlled entirely within the Worker. When a conversion fails, the worker increments `retry_count` in the PostgreSQL record and re-enqueues the message with a `x-delay` header (using the RabbitMQ delayed message plugin) to implement backoff: 30 seconds for retry 1, 120 seconds for retry 2, 300 seconds for retry 3. On the third failure, the worker NACKs the message without requeue, which routes it to the dead-letter exchange (`docforge.dlx`) and subsequently the dead-letter queue (`jobs.dlq`). Operations teams monitor this queue for stuck jobs.

**Autoscaling control loop:** KEDA (Kubernetes Event-Driven Autoscaling) or a custom HPA external metrics adapter polls the RabbitMQ Management HTTP API every 30 seconds to read `messages_ready` per queue. The scaling formula is: `target_replicas = ceil(queue_depth / messages_per_worker)` where `messages_per_worker = 2` for computationally expensive workers (Chromium, LibreOffice) and `4` for lightweight workers (Sharp, Pandoc). Minimum replicas is 2 to prevent cold-start latency. Maximum replicas is configurable per deployment tier.

**Rate limiting control signal (Redis Lua script):** Rate limiting uses a sliding window counter implemented as a Redis sorted set. The Lua script atomically: removes entries older than 60 seconds (`ZREMRANGEBYSCORE`), counts remaining entries (`ZCARD`), adds the current timestamp if under limit (`ZADD`), and returns the count plus TTL of the oldest entry (used as `Retry-After`). Using a Lua script ensures atomicity without a distributed lock, and the sorted set approach provides a true sliding window rather than a fixed window that resets abruptly.

**Webhook delivery reliability:** The Webhook Service is designed for at-least-once delivery. It consumes from RabbitMQ and does not ACK the event until a successful HTTP 2xx is received from the client endpoint or all retry attempts are exhausted. If the Webhook Service crashes mid-delivery, the unACKed message is redelivered on reconnection. Delivery attempts are logged to a `webhook_deliveries` table in PostgreSQL, enabling operators to inspect delivery history and trigger manual replays for specific events. The HMAC-SHA256 signature (`X-DocForge-Signature: sha256=<hex>`) is computed over the raw request body using the tenant's per-webhook secret, allowing clients to reject forged or tampered payloads.

---

## Key Design Principles Illustrated by the Diagrams

### Strict Zone Separation

No private-zone service is directly reachable from the public internet. The API Gateway is the single ingress point, and it never forwards requests to services that have not been authenticated by the Auth Service. The DMZ contains only the API Gateway and its associated TLS termination infrastructure. This means a compromised client cannot directly address the Job Manager, Worker Pool, RabbitMQ, or any database — they must traverse the gateway, which enforces authentication and rate limiting on every request.

### Synchronous vs. Asynchronous Boundary

The synchronous boundary ends at the Job Manager's response to the client (202 Accepted). Everything downstream — queueing, worker pickup, conversion, S3 upload, webhook delivery — is asynchronous. This boundary is explicit and intentional: file conversion is inherently variable in duration (100ms for a small image to 90 seconds for a complex DOCX), and holding an HTTP connection open for this duration would be unreliable and resource-wasteful. The presigned URL mechanism and the two-phase upload protocol both serve to keep the API Gateway stateless and out of the long-running data path.

### Failure Isolation

Each component can fail independently without cascading failures. If the Webhook Service is down, jobs still complete and results are stored in S3 — the client can poll. If the CDN is down, signed S3 URLs serve as a fallback. If a Worker crashes mid-conversion, RabbitMQ requeues the message after the heartbeat timeout. If Redis becomes unavailable, the Auth Service falls back to PostgreSQL for API key lookups (with higher latency but functional correctness). These fallback behaviors must be explicitly implemented and tested.

### Tenant Isolation at Every Layer

Every storage path, database query, Redis key, and RabbitMQ message carries `tenant_id`. Object storage paths are namespaced by tenant, preventing any cross-tenant file access even if signed URLs were constructed incorrectly. Database queries include `tenant_id` in WHERE clauses indexed for performance. Redis keys are prefixed with tenant context. This defense-in-depth approach ensures that a bug in one layer (e.g., an incorrectly constructed storage key) is caught by another layer's tenant check.

---

<a id="section-2"></a>

# Section 2: Service-to-Service Call Graph

## Overview

This section documents every inter-service communication boundary in the DocForge platform. Each entry specifies exact endpoint paths, payload schemas, timeout values, retry policies, failure modes, and the architectural reasoning behind sync vs. async design choices. Engineers implementing or debugging any service should treat this as the authoritative reference for integration contracts.

---

## Adjacency Matrix

The following matrix shows all direct service-to-service connections. A `→` indicates a call from the row service to the column service. `S` = synchronous, `A` = asynchronous.

```
                  | API-GW | Auth | JobMgr | WorkerPool | Webhook | Storage | DB  | Redis | Queue
------------------+--------+------+--------+------------+---------+---------+-----+-------+------
API Gateway       |   -    |  S   |   S    |     -      |    -    |    -    |  -  |   S   |   -
Auth Service      |   -    |  -   |   -    |     -      |    -    |    -    |  S  |   S   |   -
Job Manager       |   -    |  -   |   -    |     -      |    -    |   S/A   |  S  |   S   |   A
Worker Pool       |   -    |  -   |   S    |     -      |    -    |   S/A   |  S  |   S   |   A
Webhook Service   |   -    |  -   |   S    |     -      |    -    |    -    |  S  |   S   |   A
Storage (S3/MinIO)|   -    |  -   |   -    |     -      |    -    |    -    |  -  |   -   |   -
Database (PG)     |   -    |  -   |   -    |     -      |    -    |    -    |  -  |   -   |   -
Redis             |   -    |  -   |   -    |     -      |    -    |    -    |  -  |   -   |   -
Queue (RabbitMQ)  |   -    |  -   |   -    |   A(push)  |  A(push)|    -    |  -  |   -   |   -
```

**Reading the matrix:** API Gateway calls Auth Service synchronously and Job Manager synchronously. Job Manager calls Storage, DB, Redis, and Queue. Worker Pool consumes from Queue asynchronously and calls back to Job Manager synchronously upon completion. Queue delivers to Worker Pool and Webhook Service asynchronously (consumer-driven).

---

## Dependency Graph: Critical Path vs. Non-Critical Services

```
CRITICAL PATH (conversion request → result):

  Client
    │
    ▼
  API Gateway ──sync──▶ Auth Service
    │
    ▼ sync
  Job Manager ──sync──▶ PostgreSQL (job record creation)
    │           ──sync──▶ Redis (status cache write)
    │           ──async─▶ RabbitMQ (job enqueue)
    │
    ▼ (async, consumer)
  Worker Pool ──sync──▶ Storage (download input)
    │          ──sync──▶ Storage (upload output)
    │          ──sync──▶ Job Manager (status callback)
    │          ──sync──▶ PostgreSQL (direct job update)
    │          ──sync──▶ Redis (status cache update)
    │
    ▼ (async, RabbitMQ dead-letter or completion routing)
  Webhook Service ──async──▶ Customer endpoint

NON-CRITICAL PATH (degraded-mode tolerant):
  - Webhook Service failure: job completes, notification delayed or lost
  - Redis failure: job completes with DB polling fallback, latency increases
  - CDN: purely read-path, no impact on conversion pipeline

SINGLE POINTS OF FAILURE (if not clustered):
  - PostgreSQL primary: all write operations fail
  - RabbitMQ: no jobs dispatched to workers
  - Storage: no input retrieval or output upload possible
```

---

## Service Entries

### 1. API Gateway (Kong/Traefik)

**Responsibility:** The API Gateway is the single ingress point for all external traffic. It enforces rate limits, validates API key format (structural check only — not auth logic), routes requests to upstream services, and strips/adds headers. It does not perform business logic; it is purely a traffic router and first-line enforcement layer.

#### Outbound Calls

**→ Auth Service** (synchronous)
- **Endpoint:** `POST http://auth-service:8080/internal/v1/validate-token`
- **Why sync:** Authentication must complete before the request can proceed. There is no meaningful way to serve a conversion request without knowing the caller's identity and entitlements. Async auth would require buffering requests — unjustifiable complexity for a sub-10ms operation.
- **Request payload:**
```json
{
  "token": "ak_live_xxxxxxxxxxxx",
  "token_type": "api_key",
  "request_ip": "203.0.113.42",
  "requested_resource": "/v1/jobs"
}
```
- **Response payload (success):**
```json
{
  "valid": true,
  "user_id": "usr_01HX...",
  "tenant_id": "tnt_01HX...",
  "plan": "pro",
  "rate_limit_tier": "tier_2",
  "scopes": ["jobs:create", "jobs:read", "files:download"]
}
```
- **Response payload (failure):**
```json
{
  "valid": false,
  "reason": "token_expired",
  "retry_after": null
}
```
- **Timeout:** 3,000ms. If Auth Service does not respond within 3s, API Gateway returns `503 Service Unavailable` to the client.
- **Retry policy:** Zero retries on auth validation. A timeout or 5xx from Auth Service immediately fails the request. Retrying auth creates latency spikes and masks Auth Service degradation.
- **Circuit breaker:** Half-open after 5 consecutive failures within 10s. In open state, all requests receive `503` without forwarding. Circuit closes after 3 successful probe requests at 30s intervals.

**→ Job Manager Service** (synchronous)
- **Endpoint:** `POST http://job-manager:8081/internal/v1/jobs`
- **Why sync:** The client expects a job ID and initial status in the HTTP response. The Job Manager must create the database record and return the job ID before the API Gateway can respond to the client. This is a classic request-reply pattern where the caller needs an immediate acknowledgment artifact.
- **Request payload:**
```json
{
  "user_id": "usr_01HX...",
  "tenant_id": "tnt_01HX...",
  "input_format": "html",
  "output_format": "pdf",
  "options": {
    "page_size": "A4",
    "margin_top": "20mm",
    "engine_hint": "chromium"
  },
  "priority": 5,
  "webhook_url": "https://customer.example.com/hooks/docforge",
  "input_upload_token": "put_token_abc123"
}
```
- **Response payload:**
```json
{
  "job_id": "job_01HX...",
  "status": "PENDING",
  "created_at": "2024-01-15T10:23:45.123Z",
  "estimated_wait_ms": 2400
}
```
- **Timeout:** 8,000ms. Job creation involves a DB write and queue publish; 8s accommodates transient DB slowness without punishing the client with a premature timeout.
- **Retry policy:** Zero retries from API Gateway to Job Manager. Idempotency is not guaranteed at the DB layer without a client-supplied idempotency key, so retrying risks duplicate job creation. If the call fails, return `503` to client and log the error.
- **Circuit breaker:** Open after 10 failures in 30s. In open state, return `503` with `Retry-After: 15` header.

**→ Redis** (synchronous, rate limiting)
- **Operation:** `INCR` and `EXPIRE` on key pattern `ratelimit:{tenant_id}:{window_start_unix}`
- **Why sync:** Rate limit checks must precede forwarding. Async rate limiting is architecturally unsound — by the time you'd apply the limit, the request has already been forwarded.
- **Timeout:** 50ms. Redis operations at this layer must be extremely fast. If Redis is unavailable, the gateway should **fail open** (allow the request) with a warning log rather than denying all traffic — rate limiting is a soft enforcement mechanism.
- **Retry policy:** Zero retries. Fail open on timeout.

#### Inbound Calls
- All external client requests arrive here. No internal services call the API Gateway.

#### Failure Modes
- **API Gateway down:** All external traffic fails. No internal service-to-service impact — internal calls bypass the gateway entirely via internal DNS.
- **API Gateway degraded (high latency):** Clients experience timeouts. Backend services unaffected.

---

### 2. Auth Service

**Responsibility:** The Auth Service owns all identity and authorization logic: JWT issuance and validation, API key hashing and lookup, OAuth2 token exchange, RBAC scope enforcement, and session management. It is the sole authority on whether a given credential is valid and what operations it may perform.

#### Outbound Calls

**→ PostgreSQL** (synchronous)
- **Operation:** `SELECT` on `api_keys` table: `SELECT user_id, tenant_id, scopes, plan, expires_at, is_revoked FROM api_keys WHERE key_hash = $1`
- **Why sync:** Token validation is inherently a blocking lookup. The caller (API Gateway) is waiting for a response, making async DB access counterproductive.
- **Timeout:** 500ms per query. Backed by a connection pool (PgBouncer) with max 20 connections from Auth Service.
- **Retry policy:** Retry once with 100ms backoff on `connection refused` or `connection reset`. Do not retry on query timeout — surface the error immediately.
- **Cache interaction:** Auth Service checks Redis before hitting PostgreSQL. Cache miss results in a DB query; the result is written to Redis with a 300s TTL.

**→ Redis** (synchronous, cache + token blocklist)
- **Operations:**
  - `GET auth:apikey:{key_hash}` — cache lookup
  - `SET auth:apikey:{key_hash} {serialized_claims} EX 300` — cache write
  - `SISMEMBER auth:revoked_tokens {jti}` — JWT blocklist check
- **Timeout:** 50ms. Redis timeouts on auth cache reads cause a fallback to PostgreSQL, not a failure.
- **Retry policy:** Zero retries on Redis. Fallback to DB on timeout or connection error.

#### Inbound Calls
- **From API Gateway:** `POST /internal/v1/validate-token` — as documented above.
- **From Job Manager:** `POST /internal/v1/validate-token` — Job Manager re-validates tokens on async job pickup to catch mid-flight revocations. Same payload shape as API Gateway calls.
- **From Dashboard UI:** `POST /v1/auth/token` (OAuth2 token endpoint), `POST /v1/auth/api-keys` (API key generation). These are external-facing endpoints, not internal service calls.

#### Failure Modes
- **Auth Service down:** API Gateway circuit breaker opens; all new external requests receive `503`. In-flight jobs (already queued) continue processing because Worker Pool does not re-validate auth. Job Manager's retry validation of already-queued jobs fails but is non-blocking — the job continues.
- **Partial degradation (high DB latency):** Redis cache absorbs most read load. Cache miss rate during degradation may spike; DB connection pool exhaustion is the primary risk. Mitigation: serve stale cache entries for up to 600s during DB unavailability (extend TTL on write, check Redis `OBJECT IDLETIME`).

---

### 3. Job Manager Service

**Responsibility:** The Job Manager is the orchestration hub for the conversion pipeline. It accepts validated job creation requests from the API Gateway, creates authoritative job records in PostgreSQL, enqueues jobs onto RabbitMQ, manages job lifecycle state transitions, and serves as the callback endpoint for Worker Pool status updates. It does not perform any file conversion.

#### Outbound Calls

**→ PostgreSQL** (synchronous)
- **Write — job creation:** `INSERT INTO jobs (id, user_id, tenant_id, status, input_format, output_format, input_storage_key, converter_engine, priority, created_at, updated_at) VALUES ($1,$2,$3,'PENDING',$4,$5,$6,$7,$8,now(),now()) RETURNING id, created_at`
- **Write — status update:** `UPDATE jobs SET status=$1, updated_at=now(), error_message=$2 WHERE id=$3 AND tenant_id=$4`
- **Read — job polling:** `SELECT id, status, output_storage_key, error_message, retry_count FROM jobs WHERE id=$1 AND tenant_id=$2`
- **Timeout:** 2,000ms for writes, 1,000ms for reads. DB read replica used for polling queries.
- **Retry policy:** Write operations: retry once with 500ms backoff on `40001` (serialization failure) or `08006` (connection failure). Do not retry on constraint violations.
- **Why sync:** Job record creation must complete before the API Gateway can return a job ID to the client. Status updates from Worker callbacks must be durable before acknowledging the callback.

**→ Redis** (synchronous, job status cache)
- **Write:** `SET job:status:{job_id} {json_blob} EX 3600` — written after every status transition
- **Read:** `GET job:status:{job_id}` — serves polling requests without hitting PostgreSQL
- **JSON blob schema:**
```json
{
  "status": "PROCESSING",
  "updated_at": "2024-01-15T10:23:48.001Z",
  "worker_id": "wkr-prod-07",
  "output_storage_key": null
}
```
- **Timeout:** 50ms. On timeout, fall through to PostgreSQL for reads; for writes, log a warning but do not fail the operation.
- **Why sync for cache writes:** Keeping the cache in sync with the DB write is critical for polling performance. If the cache write fails silently, polling clients will temporarily read stale data from the cache (previous state) until the TTL expires or the next update — acceptable for up to 30s of staleness.

**→ RabbitMQ** (asynchronous)
- **Exchange:** `docforge.jobs` (topic exchange)
- **Routing key:** `jobs.{priority}.{input_format}.{output_format}` e.g., `jobs.high.html.pdf`
- **Queue binding:** Workers bind queues with routing key patterns: `jobs.high.#` (priority workers), `jobs.normal.#` (standard workers)
- **Why async:** Job execution is inherently long-running (seconds to minutes). Publishing to a queue decouples the API response latency from conversion time, enables horizontal worker scaling, provides durable job storage during worker outages, and supports natural backpressure. Making conversion synchronous would require HTTP long-polling or WebSockets and would tie up Gateway connections.
- **Message payload:**
```json
{
  "job_id": "job_01HX...",
  "tenant_id": "tnt_01HX...",
  "user_id": "usr_01HX...",
  "input_format": "html",
  "output_format": "pdf",
  "converter_engine": "chromium",
  "input_storage_key": "tenants/tnt_01HX.../inputs/job_01HX..../input.html",
  "options": {"page_size": "A4", "margin_top": "20mm"},
  "priority": "high",
  "retry_count": 0,
  "enqueued_at": "2024-01-15T10:23:45.500Z",
  "callback_url": "http://job-manager:8081/internal/v1/jobs/job_01HX.../worker-callback"
}
```
- **Publisher confirms:** Enabled. Job Manager waits for RabbitMQ `basic.ack` before returning success to API Gateway. If no ack within 5,000ms, the job remains `PENDING` in DB and the API Gateway receives `503`.
- **Retry policy:** If RabbitMQ is unreachable, retry publish 3 times with exponential backoff: 200ms, 400ms, 800ms. On final failure, mark job as `FAILED` in DB with `error_message: 'queue_unavailable'`.

**→ Storage** (synchronous, presigned URL generation)
- **Operation:** Call S3-compatible API to generate presigned PUT URL for input file upload
- **SDK call:** `s3.presigned_put_object(bucket='docforge-inputs', key='tenants/{tenant_id}/inputs/{job_id}/input.{ext}', expires_in=900)`
- **Timeout:** 2,000ms. Presigned URL generation is a local cryptographic operation (AWS SDK) or a lightweight API call (MinIO). Failures here prevent job creation.
- **Why sync:** The presigned URL must be returned to the client in the job creation response so they can upload the input file.

#### Inbound Calls
- **From API Gateway:** `POST /internal/v1/jobs` — job creation request (documented above)
- **From Worker Pool:** `POST /internal/v1/jobs/{job_id}/worker-callback` — status update after conversion
- **From API Gateway/Client (via Gateway):** `GET /internal/v1/jobs/{job_id}?tenant_id={tenant_id}` — job status polling
- **From Webhook Service:** `GET /internal/v1/jobs/{job_id}` — fetch full job record to construct webhook payload

**Worker callback payload (inbound from Worker Pool):**
```json
{
  "job_id": "job_01HX...",
  "worker_id": "wkr-prod-07",
  "status": "COMPLETED",
  "output_storage_key": "tenants/tnt_01HX.../outputs/job_01HX.../output.pdf",
  "file_size_bytes": 204832,
  "duration_ms": 3241,
  "error_message": null,
  "completed_at": "2024-01-15T10:23:51.342Z"
}
```

#### Failure Modes
- **Job Manager down:** API Gateway cannot create new jobs (returns `503`). In-flight jobs being processed by workers complete normally — workers call the callback URL, which fails; workers retry the callback 3 times, then mark the message as dead-lettered. Job states in DB become stale until Job Manager recovers and the dead-letter queue is processed.
- **Circuit breaker (from API Gateway):** Opens after 10 callback failures in 30s.

---

### 4. Worker Pool

**Responsibility:** Worker Pool instances are stateless processes that consume job messages from RabbitMQ, download input files from object storage, invoke the appropriate converter engine in a sandboxed subprocess, upload the output file to object storage, and report completion status back to the Job Manager. Workers have no persistent state; all state lives in PostgreSQL and storage.

#### Outbound Calls

**→ RabbitMQ** (asynchronous, consumer)
- **Queue consumption:** `basic.consume` on `docforge.jobs.{tier}` queues with `prefetch_count=1` (one in-flight job per worker process)
- **Why prefetch=1:** Conversion jobs are CPU and memory intensive. Allowing a worker to hold multiple unacknowledged messages would cause resource exhaustion. One job per worker ensures predictable resource consumption and clean failure isolation.
- **Ack behavior:** `basic.ack` sent only after successful callback to Job Manager. `basic.nack` with `requeue=false` sent on unrecoverable failure (to route to dead-letter queue). `basic.nack` with `requeue=true` on transient failure if retry_count < 3.

**→ Storage (S3/MinIO)** (synchronous, download)
- **Operation:** `GET s3://docforge-inputs/{input_storage_key}` — streaming download to local temp directory
- **Timeout:** 30,000ms for downloads up to 100MB. For files > 100MB (enterprise tier), timeout extends to 120,000ms.
- **Retry policy:** 3 retries with 1s, 2s, 4s backoff. On final failure, job transitions to `FAILED`.
- **Why sync:** The converter engine cannot begin until the input file is locally available. This is a sequential dependency, not a parallelizable operation.

**→ Storage (S3/MinIO)** (synchronous, upload)
- **Operation:** `PUT s3://docforge-outputs/{output_storage_key}` — streaming upload from local temp file
- **Timeout:** 60,000ms. Output PDFs can be large (up to 500MB for large document batches on enterprise plans).
- **Retry policy:** 3 retries with 2s, 4s, 8s backoff. Failed upload after retries results in job `FAILED` status. The partially uploaded object (if any) is cleaned up via S3 multipart abort.

**→ Job Manager** (synchronous, callback)
- **Endpoint:** `POST http://job-manager:8081/internal/v1/jobs/{job_id}/worker-callback`
- **Why sync:** Worker must receive confirmation that the Job Manager has durably recorded the completion before it acks the RabbitMQ message. If the callback fails and the worker acks anyway, the job record in PostgreSQL never updates — client polling sees the job stuck in `PROCESSING` indefinitely.
- **Timeout:** 10,000ms. Job Manager callback involves a DB write and Redis write; 10s is generous but prevents indefinite blocking.
- **Retry policy:** 3 retries with 1s, 2s, 4s backoff. On final callback failure, worker nacks the message to dead-letter queue and logs a critical error. The dead-letter queue is monitored and processed by Job Manager on recovery.
- **Request payload:** As documented in the Job Manager inbound section above.

**→ PostgreSQL** (synchronous, direct update — fallback only)
- **Used when:** Job Manager callback fails after all retries AND worker has a direct DB connection configured (enterprise deployment mode only).
- **Operation:** `UPDATE jobs SET status='FAILED', error_message='callback_unreachable', updated_at=now() WHERE id=$1`
- **Timeout:** 2,000ms.
- **Why this fallback exists:** Prevents jobs from being permanently stuck in `PROCESSING` state when Job Manager is down.

**→ Redis** (synchronous, heartbeat)
- **Operation:** `SET worker:heartbeat:{worker_id} {timestamp} EX 30` — updated every 10s
- **Purpose:** Allows Job Manager to detect stalled workers and reclaim orphaned jobs.
- **Timeout:** 100ms. Non-critical; failure is logged but does not affect job processing.

#### Inbound Calls
- **From RabbitMQ:** Message delivery on job queues (consumer-initiated, not truly inbound)
- No other services make direct HTTP calls to Worker Pool instances.

#### Failure Modes
- **Worker Pool down:** Jobs accumulate in RabbitMQ. Queue depth triggers autoscaling (Kubernetes HPA or ECS service scaling based on custom CloudWatch/Prometheus metric). Jobs already in `PROCESSING` in the DB are reclaimed by Job Manager's orphan detection job (runs every 60s, marks jobs `PROCESSING` for > 10 minutes as `FAILED` for retry).
- **Single worker crash mid-conversion:** RabbitMQ detects the dropped TCP connection and requeues the unacked message automatically. Job is picked up by another worker. Retry count increments.

---

### 5. Webhook Service

**Responsibility:** The Webhook Service delivers job completion and failure notifications to customer-registered HTTP endpoints. It consumes completion events from a dedicated RabbitMQ queue, fetches full job details from Job Manager, constructs signed webhook payloads, and delivers them with retry logic and exponential backoff. It maintains delivery state in PostgreSQL.

#### Outbound Calls

**→ RabbitMQ** (asynchronous, consumer)
- **Queue:** `docforge.webhook.events` — bound to topic exchange `docforge.jobs` with routing key `jobs.*.*.*.completed` and `jobs.*.*.*.failed`
- **Why async:** Webhook delivery is completely decoupled from the conversion pipeline. Job completion should not be delayed by webhook delivery latency or customer endpoint unavailability.

**→ Job Manager** (synchronous, job detail fetch)
- **Endpoint:** `GET http://job-manager:8081/internal/v1/jobs/{job_id}`
- **Timeout:** 3,000ms.
- **Retry policy:** 2 retries with 500ms backoff.
- **Why sync:** The Webhook Service needs the full job record (output URL, file size, etc.) to construct the webhook payload. This is a fast read operation against Job Manager's Redis cache path.

**→ Customer HTTP Endpoint** (synchronous, webhook delivery)
- **Method:** `POST {customer_webhook_url}`
- **Timeout:** 15,000ms. Customer endpoints can be slow; 15s is generous while preventing indefinite blocking.
- **Retry policy:** Up to 8 delivery attempts. Backoff schedule: 30s, 2m, 10m, 30m, 2h, 6h, 24h, 48h. After 8 failures, webhook is marked `exhausted` and an alert email is sent to the account owner.
- **Payload:**
```json
{
  "event": "job.completed",
  "job_id": "job_01HX...",
  "tenant_id": "tnt_01HX...",
  "status": "COMPLETED",
  "output_url": "https://cdn.docforge.io/outputs/tnt_01HX.../job_01HX.../output.pdf?sig=...",
  "output_size_bytes": 204832,
  "duration_ms": 3241,
  "created_at": "2024-01-15T10:23:45.123Z",
  "completed_at": "2024-01-15T10:23:51.342Z",
  "signature": "sha256=abc..."
}
```
- **Signature:** HMAC-SHA256 of `{timestamp}.{payload_json}` using the customer's webhook secret. Header: `X-DocForge-Signature: sha256={hex_digest}`, `X-DocForge-Timestamp: {unix_ts}`.

**→ PostgreSQL** (synchronous, delivery state)
- **Operations:** `INSERT INTO webhook_deliveries (job_id, attempt_number, delivered_at, response_status, response_body_truncated) VALUES (...)` after each attempt
- **Timeout:** 1,000ms.

**→ Redis** (synchronous, deduplication)
- **Operation:** `SET webhook:dedup:{job_id}:{attempt} 1 EX 86400 NX` — prevents duplicate delivery on RabbitMQ redelivery
- **Timeout:** 100ms.

#### Inbound Calls
- **From RabbitMQ:** Event messages on `docforge.webhook.events`
- **From Job Manager:** None (Webhook Service is always the caller to Job Manager)

#### Failure Modes
- **Webhook Service down:** Conversion pipeline unaffected. Events accumulate in `docforge.webhook.events` queue. RabbitMQ message TTL: 72 hours. On recovery, Webhook Service processes the backlog. Customers may experience delayed notifications.
- **Customer endpoint persistently down:** Webhook Service exhausts retries over ~72 hours, marks delivery exhausted, sends email alert. Does not affect other customers due to per-tenant delivery isolation (each tenant's webhooks are processed by independent goroutines/threads with separate retry state).

---

### 6. Storage Service (S3/MinIO Interface)

**Responsibility:** Object storage is the persistence layer for all file artifacts — input documents uploaded by clients and output files produced by workers. The "Storage Service" in DocForge is not a custom service but the S3-compatible API (AWS S3 or MinIO). All interactions go through the AWS SDK or MinIO SDK. Storage is accessed by Job Manager (presigned URL generation), Worker Pool (binary read/write), and Webhook Service (presigned download URL generation for webhook payloads).

#### Inbound Calls (from DocForge services)
- **From Job Manager:** `PutObject` presigned URL generation (SDK call, not HTTP)
- **From Worker Pool:** `GetObject` (input download), `PutObject` (output upload), `DeleteObject` (temp cleanup)
- **From Webhook Service:** `GetObject` presigned URL generation for download links in webhook payload

#### Outbound Calls
Storage itself makes no outbound calls to DocForge services. S3 event notifications (SNS/SQS) are not used in this architecture — Worker Pool pushes to Job Manager rather than pulling from storage events.

#### Failure Modes
- **Storage unavailable:** New job input uploads fail at client level (presigned PUT fails). Worker Pool cannot download inputs — job fails after retry exhaustion. Output upload fails — job fails. All conversion work is lost if storage goes down mid-conversion.
- **Partial storage degradation (single AZ):** AWS S3 with multi-AZ replication is resilient to single-AZ failure. MinIO in distributed mode (erasure coding) tolerates loss of (N/2 - 1) drives.
- **Mitigation:** Worker Pool retains output file in local temp directory across upload retries. Temp directory survives the retry window (max 4+8+16 = 28 additional seconds) but not worker pod restarts.

---

### 7. PostgreSQL (Primary Database)

**Responsibility:** PostgreSQL is the system of record for all persistent business state: jobs, users, tenants, API keys, usage records, webhook configurations, and delivery logs. All writes go to the primary; read replicas serve read-heavy workloads (job polling, usage reporting).

#### Inbound Calls (from DocForge services)
- **From Auth Service:** `api_keys` table reads (SELECT by hash)
- **From Job Manager:** `jobs` table writes (INSERT, UPDATE), reads (SELECT by id + tenant_id)
- **From Worker Pool:** `jobs` table writes (fallback only), `jobs` table reads (worker heartbeat validation)
- **From Webhook Service:** `webhook_deliveries` table writes, `webhook_configs` table reads
- **Connection pooling:** All services connect via PgBouncer in transaction-pooling mode. Pool sizes: Auth Service (20 connections), Job Manager (30 connections), Worker Pool (10 connections per instance, max 200 total), Webhook Service (15 connections).

#### Failure Modes
- **Primary down:** Write operations from all services fail. Auth Service falls back to Redis cache for reads (up to 300s of stale tolerance). Job Manager cannot create new jobs. Worker Pool fallback callbacks fail. Automatic failover via Patroni promotes a standby within 20–30s. During failover window, all writes fail; services surface `503` to callers.
- **Read replica down:** Job Manager falls back to primary for read queries. Increased load on primary — monitor connection pool saturation.
- **Slow queries:** Primary bottleneck propagates upstream. Connection pool exhaustion causes cascading timeouts. Mitigation: statement timeout of 5,000ms on all application connections (`SET statement_timeout = 5000`).

---

### 8. Redis

**Responsibility:** Redis serves three distinct roles in DocForge: (1) a fast cache for job status and auth token validation results, (2) a rate limit counter store for the API Gateway, and (3) a distributed deduplication mechanism for the Webhook Service. Redis is explicitly not used as a primary message queue — RabbitMQ owns that responsibility.

#### Inbound Calls (from DocForge services)
- **From API Gateway:** Rate limit INCR/EXPIRE operations (key: `ratelimit:{tenant_id}:{window}`)
- **From Auth Service:** Token cache GET/SET, revoked token SISMEMBER
- **From Job Manager:** Job status GET/SET, queue depth gauge reads
- **From Worker Pool:** Worker heartbeat SET
- **From Webhook Service:** Dedup SET NX

#### Key Schema
```
ratelimit:{tenant_id}:{window_unix_minute}    → integer (INCR, EX 120)
auth:apikey:{sha256_key_hash}                 → JSON string (EX 300)
auth:revoked_tokens                           → Redis Set (SISMEMBER)
job:status:{job_id}                           → JSON string (EX 3600)
worker:heartbeat:{worker_id}                  → timestamp string (EX 30)
webhook:dedup:{job_id}:{attempt}              → "1" (EX 86400, NX)
```

#### Failure Modes
- **Redis down (complete):** API Gateway fails open on rate limiting. Auth Service falls through to PostgreSQL for every validation — latency increases from ~5ms to ~50ms per request, risk of DB overload. Job Manager serves all polling from PostgreSQL (read replica). Webhook Service cannot dedup — duplicate deliveries possible on RabbitMQ redelivery. All of these are degraded-but-functional states. Redis is non-critical-path for conversion completion.
- **Redis Sentinel/Cluster failover:** ~5–15s unavailability during leader election. Services handle this as a transient connection error with a single retry.

---

### 9. RabbitMQ (Message Queue)

**Responsibility:** RabbitMQ is the durable message broker that decouples job submission from job execution. It maintains job queues by priority tier, provides backpressure and flow control, routes completion events to the Webhook Service, and stores failed messages in dead-letter queues for post-mortem analysis and manual replay.

#### Queue Topology
```
Exchange: docforge.jobs (topic)
  → Queue: docforge.jobs.high      (routing: jobs.high.#, x-max-priority: 10)
  → Queue: docforge.jobs.normal    (routing: jobs.normal.#, x-max-priority: 5)
  → Queue: docforge.jobs.low       (routing: jobs.low.#)
  → Queue: docforge.webhook.events (routing: jobs.*.*.*.completed, jobs.*.*.*.failed)

Dead-letter exchange: docforge.dlx
  → Queue: docforge.dlq.jobs       (all nacked job messages)
  → Queue: docforge.dlq.webhooks   (all nacked webhook events)

Message TTL: 24h for job queues, 72h for webhook queue
```

#### Inbound Calls
- **From Job Manager:** `basic.publish` on `docforge.jobs` exchange
- **From Worker Pool:** `basic.ack` / `basic.nack` on consumed messages
- **From Webhook Service:** `basic.ack` / `basic.nack` on consumed webhook events

#### Outbound (Push to Consumers)
- **To Worker Pool:** `basic.deliver` on job queues (consumer-initiated pull)
- **To Webhook Service:** `basic.deliver` on `docforge.webhook.events` queue

#### Failure Modes
- **RabbitMQ single node down:** All job publishing fails (Job Manager returns `503`). Workers lose their connection — prefetched messages are requeued on connection close. No new jobs are dispatched until RabbitMQ recovers. Clustered RabbitMQ (3-node Quorum Queues) reduces this to a brief leader election period (~5s).
- **Queue depth runaway:** Workers cannot keep up. Backpressure is applied: RabbitMQ publisher credits are exhausted and Job Manager's `basic.publish` call blocks. This propagates upstream — API Gateway calls to Job Manager timeout after 8s, returning `503` to clients. This is the intended backpressure behavior: the system rejects new work rather than exhausting memory.

---

## Circuit Breaker and Bulkhead Configuration Summary

| Service Pair | Library | Open Threshold | Half-Open Probes | Bulkhead |
|---|---|---|---|---|
| API GW → Auth | Resilience4j / Kong plugin | 5 failures in 10s | 3 probes at 30s intervals | Separate thread pool (20 threads) |
| API GW → Job Manager | Resilience4j | 10 failures in 30s | 3 probes at 15s intervals | Separate thread pool (50 threads) |
| Job Manager → RabbitMQ | Custom publish timeout | 3 failures in 15s | Reconnect attempt every 5s | N/A — blocked publish |
| Worker Pool → Job Manager | Resilience4j | 5 failures in 60s | 2 probes at 30s intervals | Per-worker instance isolation |
| Webhook Service → Customer | Per-tenant retry state | Exhausted after 8 attempts | N/A | Per-tenant goroutine pool (max 10 concurrent deliveries per tenant) |

**Timeout cascading prevention:** Each service enforces a timeout on outbound calls that is shorter than the timeout its caller expects from it. API Gateway waits 8s for Job Manager; Job Manager's internal operations (DB + Redis + Queue) must complete within 6s combined. Worker Pool callback to Job Manager has a 10s timeout, but the RabbitMQ message visibility timeout (consumer timeout) is set to 600s — giving the worker ample time to complete conversion before the message would be requeued by the broker.

**Bulkhead isolation:** Worker Pool instances are isolated by converter engine type in production deployments. Chromium workers (HTML→PDF) are separate pods from LibreOffice workers (DOCX→PDF). A Chromium memory leak or crash storm does not exhaust LibreOffice worker capacity. Each engine pool has its own RabbitMQ consumer group and Kubernetes resource quotas.


---

<a id="section-3"></a>

# Section 3: End-to-End Request Flow (Happy Path)

This section documents the complete lifecycle of a conversion job from initial API call to file download. Every step includes service internals, exact payload schemas, latency budgets, and state transitions. Two primary intake paths are covered: multipart file upload and URL-based conversion.

---

## 3.1 Overview

A DocForge conversion request traverses the following services in sequence:

```
Client → API Gateway → Auth Service → Job Manager → Object Storage → RabbitMQ
       → Worker Pool → Converter Engine → Object Storage → Job Manager
       → Webhook Service → Client (poll or webhook)
```

Total end-to-end latency target (p95) for a standard 5 MB HTML→PDF conversion: **< 12 seconds** on a warm worker. Latency breakdown is documented per step.

---

## 3.2 Sequence Diagram

```
Client          API Gateway     Auth Svc    Job Manager     Object Storage    RabbitMQ      Worker       Converter     Webhook Svc
  |                  |              |             |                |               |             |              |               |
  |--POST /convert-->|              |             |                |               |             |              |               |
  |                  |--validate--->|             |                |               |             |              |               |
  |                  |  API key     |             |                |               |             |              |               |
  |                  |<--200 OK-----|             |                |               |             |              |               |
  |                  |             |             |                |               |             |              |               |
  |                  |--route+fwd-------------->|                |               |             |              |               |
  |                  |             |    [validate request]       |               |             |              |               |
  |                  |             |    [insert job: PENDING]    |               |             |              |               |
  |                  |             |             |--PUT input--->|               |             |              |               |
  |                  |             |             |<--storage key-|               |             |              |               |
  |                  |             |             |--publish job->|               |             |              |               |
  |                  |             |             |               |<--consume-----|             |              |               |
  |<--202 Accepted---|             |             |               |               |             |              |               |
  |   {job_id}       |             |             |               |               |             |              |               |
  |                  |             |             |               |               |--GET input--|              |               |
  |                  |             |             |               |<--------------stream------->|              |               |
  |                  |             |             |               |               |             |--convert---->|               |
  |                  |             |             |               |               |             |<--output-----|               |
  |                  |             |             |               |               |             |--PUT output->|               |
  |                  |             |             |               |<--stored------|             |              |               |
  |                  |             |    [update job: COMPLETED]  |               |             |              |               |
  |                  |             |             |<--PATCH status|               |             |              |               |
  |                  |             |             |               |               |             |--ACK-------->|               |
  |                  |             |             |---trigger webhook------------>|              |               |
  |                  |             |             |               |               |             |              |--POST webhook->|
  |                  |             |             |               |               |             |              |<--200 OK-------|  
  |--GET /jobs/{id}->|             |             |               |               |             |              |               |
  |                  |--validate--->|             |                |               |             |              |               |
  |                  |<--200--------|             |               |               |             |              |               |
  |                  |--route+fwd-------------->|                |               |             |              |               |
  |                  |             |    [Redis cache hit → COMPLETED]            |             |              |               |
  |<--200 {status}---|             |             |               |               |             |              |               |
  |                  |             |             |               |               |             |              |               |
  |--GET /jobs/{id}/download------>|             |               |               |             |              |               |
  |                  |--validate--->|             |               |               |             |              |               |
  |                  |<--200--------|             |               |               |             |              |               |
  |                  |--route+fwd-------------->|                |               |             |              |               |
  |                  |             |    [generate signed URL]    |               |             |              |               |
  |<--302 Location---|             |             |               |               |             |              |               |
  |--GET signed URL-------------->|               |               |             |              |               |
  |<--file bytes------------------|               |               |             |              |               |
```

---

## 3.3 Path A: File Upload Conversion (Multipart)

### Step 1 — Client → API Gateway: Submit Conversion Request

**Service:** API Gateway (Kong)

**Request:**
```
POST /v1/convert
Content-Type: multipart/form-data; boundary=----FormBoundary7MA4YWxkTrZu0gW
Authorization: Bearer df_live_sk_a1b2c3d4e5f6...
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

Multipart body (two parts):

**Part 1 — file:**
```
------FormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="report.docx"
Content-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document

<binary DOCX bytes>
```

**Part 2 — options (JSON):**
```
------FormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="options"
Content-Type: application/json

{
  "output_format": "pdf",
  "converter": "libreoffice",
  "priority": "normal",
  "webhook_url": "https://app.example.com/hooks/docforge",
  "webhook_secret": "whsec_xyz789",
  "metadata": {
    "reference_id": "invoice-2024-0042"
  }
}
------FormBoundary7MA4YWxkTrZu0gW--
```

**Options JSON Schema:**
```json
{
  "type": "object",
  "required": ["output_format"],
  "properties": {
    "output_format": { "type": "string", "enum": ["pdf", "png", "jpeg", "webp", "xlsx", "docx"] },
    "converter": { "type": "string", "enum": ["chromium", "libreoffice", "sharp", "pandoc", "weasyprint"], "description": "If omitted, auto-selected based on input format" },
    "priority": { "type": "string", "enum": ["low", "normal", "high"], "default": "normal" },
    "webhook_url": { "type": "string", "format": "uri", "maxLength": 2048 },
    "webhook_secret": { "type": "string", "maxLength": 256 },
    "metadata": { "type": "object", "additionalProperties": { "type": "string" }, "maxProperties": 20 },
    "pdf_options": {
      "type": "object",
      "properties": {
        "page_size": { "type": "string", "enum": ["A4", "Letter", "Legal", "A3"], "default": "A4" },
        "margin_top_mm": { "type": "number", "minimum": 0, "maximum": 100, "default": 10 },
        "margin_bottom_mm": { "type": "number", "minimum": 0, "maximum": 100, "default": 10 },
        "margin_left_mm": { "type": "number", "minimum": 0, "maximum": 100, "default": 10 },
        "margin_right_mm": { "type": "number", "minimum": 0, "maximum": 100, "default": 10 }
      }
    }
  }
}
```

**Gateway Actions (latency budget: < 10 ms):**
- Extracts `Authorization` header. If `Bearer` token, validates JWT signature locally using cached JWKS (5-minute TTL). If API key prefix `df_live_sk_` or `df_test_sk_`, forwards to Auth Service for validation.
- Enforces per-key rate limits using Redis sliding window counter (bucket granularity: 1 second, 1 minute, 1 hour).
- Checks Content-Length against tier limit (Free: 10 MB, Pro: 100 MB, Enterprise: 500 MB). Rejects immediately if exceeded (413).
- Routes to Job Manager on internal network `http://job-manager:8080/internal/v1/convert` with forwarded headers including `X-Tenant-ID`, `X-User-ID`, `X-API-Key-ID`, and original `X-Request-ID`.

### Step 2 — API Gateway → Auth Service: API Key Validation

**Internal call (< 5 ms, cached in Redis with 60-second TTL):**
```
GET http://auth-service:8081/internal/v1/api-keys/validate
X-API-Key: df_live_sk_a1b2c3d4e5f6...
```

**Auth Service Response:**
```json
{
  "valid": true,
  "user_id": "usr_7f3a9b2c",
  "tenant_id": "ten_4d2e1f8a",
  "api_key_id": "key_9c1b3e5a",
  "scopes": ["convert:write", "convert:read"],
  "tier": "pro",
  "rate_limits": {
    "per_minute": 60,
    "per_hour": 1000,
    "per_day": 10000
  }
}
```

Auth Service checks Redis cache first (`api_key:{hash}` key). On miss, queries PostgreSQL `api_keys` table, populates cache with 60-second TTL.

### Step 3 — Job Manager: Request Validation and Job Creation

**Service:** Job Manager
**Latency budget:** < 50 ms (excluding file upload to S3)

**Internal validations performed:**
1. Verify `output_format` is supported for the detected `input_format` (MIME-type detection via `file` magic bytes, not filename extension).
2. Validate converter selection is valid for the format pair. Auto-select if omitted: DOCX→PDF maps to `libreoffice`, HTML→PDF maps to `chromium`, MD→PDF maps to `pandoc`, image→image maps to `sharp`.
3. Check tenant daily quota (Redis counter `quota:daily:{tenant_id}:{date}`, compare against plan limit).
4. Validate `webhook_url` is reachable (DNS resolution only, no HTTP request; timeout 200 ms).
5. Scan file header bytes for known malicious signatures (basic magic byte validation, not deep AV scan — that happens in the worker sandbox).

**PostgreSQL INSERT (jobs table):**
```sql
INSERT INTO jobs (
  id, user_id, tenant_id, status, input_format, output_format,
  input_storage_key, output_storage_key, converter_engine,
  error_message, retry_count, priority, created_at, updated_at,
  started_at, completed_at, file_size_bytes, duration_ms
) VALUES (
  'job_3e7f1a9d2b4c',
  'usr_7f3a9b2c',
  'ten_4d2e1f8a',
  'PENDING',
  'docx',
  'pdf',
  'tenants/ten_4d2e1f8a/input/job_3e7f1a9d2b4c/report.docx',
  NULL,
  'libreoffice',
  NULL,
  0,
  'normal',
  NOW(),
  NOW(),
  NULL,
  NULL,
  2457600,
  NULL
);
```

**State transition:** `(none) → PENDING` at `created_at = 2024-01-15T10:23:41.112Z`

### Step 4 — Job Manager → Object Storage: Upload Input File

**S3 PUT (latency budget: < 2000 ms for 10 MB file on same-region upload):**
```
PUT s3://docforge-inputs/tenants/ten_4d2e1f8a/input/job_3e7f1a9d2b4c/report.docx
Content-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document
Content-Length: 2457600
x-amz-server-side-encryption: AES256
x-amz-tagging: tenant_id=ten_4d2e1f8a&job_id=job_3e7f1a9d2b4c&ttl=24h
```

Job Manager streams the multipart upload body directly to S3 using a 5 MB streaming buffer — the file is not written to local disk. Server-side encryption (SSE-S3 AES-256) is applied. Object tags enable S3 Lifecycle rules to expire input files after 24 hours.

### Step 5 — Job Manager → RabbitMQ: Publish Job Message

**Exchange:** `docforge.jobs` (topic exchange)
**Routing key:** `convert.normal.libreoffice` (pattern: `convert.{priority}.{engine}`)
**Queue binding:** Workers consume from `q.convert.normal` (priority-based queues: `q.convert.high`, `q.convert.normal`, `q.convert.low`)

**AMQP Message:**
```json
{
  "job_id": "job_3e7f1a9d2b4c",
  "tenant_id": "ten_4d2e1f8a",
  "user_id": "usr_7f3a9b2c",
  "input_format": "docx",
  "output_format": "pdf",
  "converter_engine": "libreoffice",
  "input_storage_key": "tenants/ten_4d2e1f8a/input/job_3e7f1a9d2b4c/report.docx",
  "priority": "normal",
  "enqueued_at": "2024-01-15T10:23:41.280Z",
  "attempt": 1,
  "options": {
    "pdf_options": {
      "page_size": "A4",
      "margin_top_mm": 10,
      "margin_bottom_mm": 10,
      "margin_left_mm": 10,
      "margin_right_mm": 10
    }
  },
  "webhook_url": "https://app.example.com/hooks/docforge",
  "webhook_secret": "whsec_xyz789"
}
```

**AMQP properties:**
- `delivery_mode: 2` (persistent, survives broker restart)
- `message_id: msg_8b2c4e6f` (idempotency key)
- `expiration: 3600000` (1 hour TTL; if not consumed in 1 hour, dead-lettered to `q.dlx.convert`)
- `priority: 5` (AMQP priority, 0–10 scale; normal=5, high=8, low=2)

After successful RabbitMQ publish (confirm mode enabled, waits for broker ACK before returning), Job Manager writes job status to Redis:
```
SET job_status:job_3e7f1a9d2b4c '{"status":"PENDING","updated_at":"2024-01-15T10:23:41.300Z"}' EX 3600
```

### Step 6 — Job Manager → Client: 202 Accepted Response

**Latency budget for complete Steps 1–6 (excluding S3 upload time):** < 300 ms

**HTTP Response:**
```
HTTP/1.1 202 Accepted
Content-Type: application/json
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
X-Job-ID: job_3e7f1a9d2b4c
Retry-After: 5
```

```json
{
  "job_id": "job_3e7f1a9d2b4c",
  "status": "PENDING",
  "created_at": "2024-01-15T10:23:41.112Z",
  "estimated_duration_ms": 8000,
  "poll_url": "/v1/jobs/job_3e7f1a9d2b4c",
  "download_url": null,
  "_links": {
    "self": { "href": "/v1/jobs/job_3e7f1a9d2b4c" },
    "download": { "href": "/v1/jobs/job_3e7f1a9d2b4c/download" }
  }
}
```

`estimated_duration_ms` is derived from a rolling p75 of recent jobs with the same `converter_engine` and a file size bucket (0–1MB, 1–10MB, 10–100MB).

---

## 3.4 Path B: URL-Based Conversion

For URL-based conversions (e.g., convert a public webpage to PDF), the intake differs in Steps 1 and 4.

**Request:**
```
POST /v1/convert
Content-Type: application/json
Authorization: Bearer df_live_sk_a1b2c3d4e5f6...
X-Request-ID: 661f9511-f3ac-52e5-b827-557766551111
```

```json
{
  "source_url": "https://example.com/reports/q4-2024.html",
  "input_format": "html",
  "output_format": "pdf",
  "converter": "chromium",
  "priority": "high",
  "webhook_url": "https://app.example.com/hooks/docforge",
  "pdf_options": {
    "page_size": "A4",
    "wait_for_selector": "#content-loaded",
    "wait_timeout_ms": 5000,
    "block_external_resources": false
  }
}
```

**Key differences from Path A:**

- No file upload at intake time. `input_storage_key` is set to `null` in the initial job record.
- `source_url` is stored in the job record (requires a `source_url VARCHAR(2048)` column).
- The Job Manager does NOT attempt to fetch the URL — URL fetch happens inside the worker sandbox (where network access for the Chromium engine is explicitly allowed, while LibreOffice, Sharp, and Pandoc workers have network disabled via seccomp).
- The RabbitMQ message includes `source_url` instead of `input_storage_key`.
- Worker downloads the URL, streams it into its local sandbox tmpfs, converts, then uploads result to S3.
- URL-based jobs skip the S3 pre-upload step; S3 interaction only happens post-conversion for the output.

**AMQP message for URL-based job:**
```json
{
  "job_id": "job_9a1c3f7e2b5d",
  "tenant_id": "ten_4d2e1f8a",
  "input_format": "html",
  "output_format": "pdf",
  "converter_engine": "chromium",
  "source_url": "https://example.com/reports/q4-2024.html",
  "input_storage_key": null,
  "priority": "high",
  "enqueued_at": "2024-01-15T10:24:00.000Z",
  "attempt": 1,
  "options": {
    "pdf_options": {
      "page_size": "A4",
      "wait_for_selector": "#content-loaded",
      "wait_timeout_ms": 5000,
      "block_external_resources": false
    }
  }
}
```

---

## 3.5 Worker Execution Flow

### Step 7 — RabbitMQ → Worker: Message Consumption

**Latency budget:** Depends on queue depth. Target queue wait time p95 < 2 seconds on a warm, scaled worker fleet.

Workers maintain a single AMQP channel with `prefetch_count = 1`. This prevents a single slow worker from holding multiple messages. On message receipt:

1. Worker parses message JSON, validates required fields.
2. Updates job status to PROCESSING via internal HTTP PATCH to Job Manager:
   ```
   PATCH http://job-manager:8080/internal/v1/jobs/job_3e7f1a9d2b4c/status
   Content-Type: application/json
   
   { "status": "PROCESSING", "started_at": "2024-01-15T10:23:43.512Z", "worker_id": "worker-libreoffice-7d8f" }
   ```
3. Job Manager updates PostgreSQL (`status = 'PROCESSING', started_at = NOW()`) and Redis cache.

**State transition:** `PENDING → PROCESSING` at `started_at = 2024-01-15T10:23:43.512Z`

### Step 8 — Worker: File Download from S3

For file upload jobs, worker generates a pre-signed GET URL for the input object (15-minute expiry) and streams it into the sandbox's tmpfs mount (`/tmp/sandbox/job_3e7f1a9d2b4c/input/report.docx`). The tmpfs is capped at 2× the job's expected input size or 512 MB, whichever is smaller.

**Latency budget:** < 1500 ms for 10 MB intra-region S3 download.

### Step 9 — Worker: Conversion Execution

The converter engine runs as an isolated subprocess inside the worker container:

**LibreOffice invocation (DOCX→PDF):**
```bash
soffice --headless \
  --convert-to pdf:writer_pdf_Export \
  --outdir /tmp/sandbox/job_3e7f1a9d2b4c/output/ \
  /tmp/sandbox/job_3e7f1a9d2b4c/input/report.docx
```

LibreOffice runs under a seccomp profile that blocks: `socket`, `connect`, `bind`, `listen`, `accept`, `sendto`, `recvfrom`, `sendmsg`, `recvmsg`. It cannot make outbound network calls regardless of document macros.

**Chromium invocation (HTML→PDF):**
```javascript
const browser = await playwright.chromium.launch({
  args: ['--no-sandbox', '--disable-gpu', '--disable-dev-shm-usage']
});
const page = await browser.newPage();
await page.goto(sourceUrl, { waitUntil: 'networkidle', timeout: 30000 });
if (options.wait_for_selector) {
  await page.waitForSelector(options.wait_for_selector, { timeout: options.wait_timeout_ms });
}
await page.pdf({
  format: options.page_size || 'A4',
  margin: { top: '10mm', bottom: '10mm', left: '10mm', right: '10mm' },
  printBackground: true
});
```

**Conversion timeout:** Hard kill after 120 seconds. Job moves to FAILED with `error_message: "Conversion timeout after 120s"`.

**Latency budget for conversion:** p50 < 4 s, p95 < 30 s, p99 < 90 s (highly content-dependent).

### Step 10 — Worker → Object Storage: Upload Output

```
PUT s3://docforge-outputs/tenants/ten_4d2e1f8a/output/job_3e7f1a9d2b4c/report.pdf
Content-Type: application/pdf
Content-Length: 1847302
x-amz-server-side-encryption: AES256
x-amz-tagging: tenant_id=ten_4d2e1f8a&job_id=job_3e7f1a9d2b4c&ttl=72h
```

Output files are retained for 72 hours (configurable per plan; Enterprise plans can configure up to 30 days). S3 Lifecycle policy expires objects based on the `ttl` tag.

### Step 11 — Worker → Job Manager: Mark Completed

```
PATCH http://job-manager:8080/internal/v1/jobs/job_3e7f1a9d2b4c/status
Content-Type: application/json

{
  "status": "COMPLETED",
  "output_storage_key": "tenants/ten_4d2e1f8a/output/job_3e7f1a9d2b4c/report.pdf",
  "completed_at": "2024-01-15T10:23:51.887Z",
  "duration_ms": 8375,
  "output_file_size_bytes": 1847302
}
```

Job Manager performs:
1. PostgreSQL UPDATE: `status = 'COMPLETED', output_storage_key = ..., completed_at = NOW(), duration_ms = 8375`
2. Redis cache update: `SET job_status:job_3e7f1a9d2b4c '{"status":"COMPLETED",...}' EX 86400`
3. PostgreSQL INSERT into `usage_records` table for billing.
4. Enqueue webhook delivery event if `webhook_url` configured.

**State transition:** `PROCESSING → COMPLETED` at `completed_at = 2024-01-15T10:23:51.887Z`

Worker ACKs the AMQP message only after receiving a 200 OK from Job Manager's status update endpoint. This ensures the message is not lost if the Job Manager call fails.

---

## 3.6 Polling Flow: GET /jobs/{id}

Clients poll job status at the URL returned in the 202 response. The recommended polling interval is the `Retry-After` value (5 seconds initial, back off to 30 seconds maximum).

**Request:**
```
GET /v1/jobs/job_3e7f1a9d2b4c
Authorization: Bearer df_live_sk_a1b2c3d4e5f6...
```

**Cache behavior:**
- Job Manager checks Redis first: `GET job_status:job_3e7f1a9d2b4c`
- Cache hit (TTL remaining): return cached status. Response header: `X-Cache: HIT`
- Cache miss: query PostgreSQL read replica, populate Redis with 60-second TTL for terminal states (COMPLETED/FAILED), 10-second TTL for non-terminal states (PENDING/PROCESSING).

**Response when PENDING:**
```json
{
  "job_id": "job_3e7f1a9d2b4c",
  "status": "PENDING",
  "input_format": "docx",
  "output_format": "pdf",
  "converter_engine": "libreoffice",
  "created_at": "2024-01-15T10:23:41.112Z",
  "updated_at": "2024-01-15T10:23:41.300Z",
  "started_at": null,
  "completed_at": null,
  "file_size_bytes": 2457600,
  "output_file_size_bytes": null,
  "duration_ms": null,
  "error_message": null,
  "retry_count": 0,
  "download_url": null,
  "_links": {
    "self": { "href": "/v1/jobs/job_3e7f1a9d2b4c" },
    "download": { "href": null }
  }
}
```

**Response when PROCESSING:**
```json
{
  "job_id": "job_3e7f1a9d2b4c",
  "status": "PROCESSING",
  "started_at": "2024-01-15T10:23:43.512Z",
  "estimated_completion_at": "2024-01-15T10:23:51.000Z",
  "download_url": null
}
```

**Response when COMPLETED:**
```json
{
  "job_id": "job_3e7f1a9d2b4c",
  "status": "COMPLETED",
  "input_format": "docx",
  "output_format": "pdf",
  "converter_engine": "libreoffice",
  "created_at": "2024-01-15T10:23:41.112Z",
  "updated_at": "2024-01-15T10:23:51.900Z",
  "started_at": "2024-01-15T10:23:43.512Z",
  "completed_at": "2024-01-15T10:23:51.887Z",
  "file_size_bytes": 2457600,
  "output_file_size_bytes": 1847302,
  "duration_ms": 8375,
  "error_message": null,
  "retry_count": 0,
  "download_url": "/v1/jobs/job_3e7f1a9d2b4c/download",
  "output_expires_at": "2024-01-18T10:23:51.887Z",
  "_links": {
    "self": { "href": "/v1/jobs/job_3e7f1a9d2b4c" },
    "download": { "href": "/v1/jobs/job_3e7f1a9d2b4c/download" }
  }
}
```

---

## 3.7 Download Flow: GET /jobs/{id}/download

**Request:**
```
GET /v1/jobs/job_3e7f1a9d2b4c/download
Authorization: Bearer df_live_sk_a1b2c3d4e5f6...
```

**Job Manager actions:**
1. Validate auth, verify `user_id` matches job owner (or tenant admin scope).
2. Confirm job status is `COMPLETED`. Return 409 if not.
3. Confirm output has not expired (`output_expires_at > NOW()`). Return 410 Gone if expired.
4. Generate a pre-signed S3 GET URL:
   - Key: `tenants/ten_4d2e1f8a/output/job_3e7f1a9d2b4c/report.pdf`
   - Expiry: **15 minutes** (900 seconds)
   - Response headers: `Content-Disposition: attachment; filename="report.pdf"`, `Content-Type: application/pdf`
5. Return 302 redirect to the signed URL.

**Response:**
```
HTTP/1.1 302 Found
Location: https://docforge-outputs.s3.amazonaws.com/tenants/ten_4d2e1f8a/output/job_3e7f1a9d2b4c/report.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-Date=20240115T102400Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=...
Cache-Control: no-store
X-Download-Expires-At: 2024-01-15T10:39:00Z
```

**Proxy mode (optional, Enterprise):** If the tenant is configured for proxy download (to avoid exposing S3 URLs), Job Manager streams the S3 object through the API Gateway:
```
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="report.pdf"
Content-Length: 1847302
X-Job-ID: job_3e7f1a9d2b4c

<binary PDF bytes>
```
Proxy mode adds 50–500 ms latency depending on file size and is throttled to 50 MB/s per request.

---

## 3.8 Webhook Delivery Flow

### Trigger

Webhook delivery is enqueued by the Job Manager immediately after persisting the `COMPLETED` (or `FAILED`) status. The Webhook Service reads from a dedicated RabbitMQ queue `q.webhooks`.

### Webhook Payload

```
POST https://app.example.com/hooks/docforge
Content-Type: application/json
User-Agent: DocForge-Webhook/1.0
X-DocForge-Event: job.completed
X-DocForge-Delivery: del_5c3a1f9e7b2d
X-DocForge-Signature: sha256=a3f4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4
X-DocForge-Timestamp: 1705314231
```

```json
{
  "event": "job.completed",
  "delivery_id": "del_5c3a1f9e7b2d",
  "timestamp": "2024-01-15T10:23:52.001Z",
  "data": {
    "job_id": "job_3e7f1a9d2b4c",
    "status": "COMPLETED",
    "input_format": "docx",
    "output_format": "pdf",
    "converter_engine": "libreoffice",
    "created_at": "2024-01-15T10:23:41.112Z",
    "completed_at": "2024-01-15T10:23:51.887Z",
    "duration_ms": 8375,
    "file_size_bytes": 2457600,
    "output_file_size_bytes": 1847302,
    "download_url": "https://api.docforge.io/v1/jobs/job_3e7f1a9d2b4c/download",
    "output_expires_at": "2024-01-18T10:23:51.887Z",
    "metadata": {
      "reference_id": "invoice-2024-0042"
    }
  }
}
```

**Signature verification:** `X-DocForge-Signature` is computed as `HMAC-SHA256(webhook_secret, timestamp + "." + raw_request_body)`. Clients must verify this signature to authenticate the delivery. Reject payloads where `|current_timestamp - X-DocForge-Timestamp| > 300` seconds (replay protection).

### Webhook Retry Policy

The Webhook Service uses exponential backoff with jitter:

| Attempt | Delay | Cumulative elapsed |
|---------|-------|--------------------|
| 1 (initial) | 0 s | 0 s |
| 2 | 30 s | 30 s |
| 3 | 5 min | 5 min 30 s |
| 4 | 30 min | 35 min 30 s |
| 5 | 2 hours | ~2 h 35 min |

Jitter: ±20% of delay, computed as `delay * (0.8 + random() * 0.4)`.

**Success condition:** HTTP 2xx response from the endpoint within 10-second timeout. Any non-2xx or timeout counts as failure.

**After 5 failed attempts:** Webhook is marked as `DEAD` and a `webhook.delivery.failed` event is logged. The tenant receives an email notification (if configured). No further attempts are made.

**Delivery record stored in PostgreSQL:**
```sql
INSERT INTO webhook_deliveries (
  id, webhook_config_id, job_id, event_type, payload_hash,
  attempt_count, last_attempt_at, next_attempt_at, status,
  last_response_status, last_response_body_truncated
) VALUES (
  'del_5c3a1f9e7b2d', 'whcfg_3a2b1c', 'job_3e7f1a9d2b4c',
  'job.completed', 'sha256:a3f4...', 1,
  '2024-01-15T10:23:52.001Z', NULL, 'DELIVERED', 200, ''
);
```

---

## 3.9 Complete Job State Transition Timeline

```
Timestamp                   State          Triggered By
─────────────────────────── ────────────── ──────────────────────────
2024-01-15T10:23:41.112Z   PENDING        Job Manager INSERT after RabbitMQ publish
2024-01-15T10:23:43.512Z   PROCESSING     Worker PATCH on message consumption
2024-01-15T10:23:51.887Z   COMPLETED      Worker PATCH after S3 upload + Job Manager UPDATE
─────────────────────────── ────────────── ──────────────────────────
Total wall clock: 10.775 seconds
Queue wait: 2.400 seconds
Conversion + upload: 8.375 seconds
```

For a failed job that retries:
```
2024-01-15T10:23:41.112Z   PENDING        Initial creation
2024-01-15T10:23:43.512Z   PROCESSING     Worker picks up attempt 1
2024-01-15T10:23:58.000Z   FAILED         Conversion error (attempt 1)
2024-01-15T10:23:58.100Z   PENDING        Job Manager re-enqueues (retry_count=1)
2024-01-15T10:24:08.000Z   PROCESSING     Worker picks up attempt 2
2024-01-15T10:24:18.500Z   COMPLETED      Successful on retry 2
```

Retry re-enqueue message includes `"attempt": 2` and `"retry_count": 1`. After 3 failed attempts (`retry_count = 3`), the job transitions permanently to `FAILED` with no further retry.

---

## 3.10 End-to-End Latency Budget Summary

| Step | Operation | Target p50 | Target p95 |
|------|-----------|-----------|------------|
| 1–2 | Auth validation (cached) | 3 ms | 8 ms |
| 3 | Job Manager validation + DB insert | 15 ms | 40 ms |
| 4 | S3 input upload (5 MB) | 400 ms | 1,200 ms |
| 5 | RabbitMQ publish + confirm | 5 ms | 15 ms |
| 6 | 202 response to client | < 1 ms | 2 ms |
| 7 | Queue wait (warm worker fleet) | 200 ms | 2,000 ms |
| 8 | S3 input download (5 MB) | 350 ms | 900 ms |
| 9 | Conversion execution (DOCX→PDF, 5 MB) | 3,000 ms | 15,000 ms |
| 10 | S3 output upload (result PDF) | 200 ms | 600 ms |
| 11 | Job Manager status update | 10 ms | 25 ms |
| — | Webhook delivery (first attempt) | 50 ms | 2,000 ms |
| — | Download redirect (signed URL gen) | 8 ms | 20 ms |

**Total happy path (file upload, 5 MB DOCX→PDF, p50):** ~4.2 seconds end-to-end from 202 response to download availability.


---

<a id="section-4"></a>

# Section 4: Async Job Processing Flow (Worker Execution)

## 4.1 Overview

DocForge workers are stateless, single-responsibility processes that consume conversion jobs from RabbitMQ, execute the appropriate converter engine, persist output to S3, and update job state in PostgreSQL. Each worker is a long-running Node.js (or Python) process—the implementation language is per-engine, but the lifecycle protocol described here is engine-agnostic. Workers are horizontally scalable: the number of active worker processes is governed by queue depth via a Kubernetes HPA or equivalent autoscaler.

The key design constraint is **exactly-once delivery semantics at the application layer**, achieved through a combination of RabbitMQ manual acknowledgment, PostgreSQL advisory locks, and idempotent S3 writes. RabbitMQ provides at-least-once delivery; the job lock ensures only one worker progresses a job even if two workers dequeue the same message due to a requeue race.

---

## 4.2 Worker Startup and Registration

On startup, each worker process performs the following initialization sequence before consuming any messages:

```
1. Load configuration (env vars: RABBITMQ_URL, DB_DSN, S3_ENDPOINT, REDIS_URL, ENGINE_TYPE)
2. Connect to RabbitMQ (with exponential backoff: 1s, 2s, 4s, 8s, max 30s, max 10 attempts)
3. Open a dedicated channel per worker process (not per-thread)
4. Assert queue existence (passive declare — do not create, fail loudly if missing)
5. Set prefetch count: channel.basicQos(prefetch=1)
6. Register consumer with unique consumer tag
7. Connect to PostgreSQL connection pool (pool size: 5 connections per worker)
8. Connect to Redis (single connection, used for status cache writes)
9. Log registration event: {worker_id, consumer_tag, engine_type, pid, hostname}
10. Begin consuming
```

**Prefetch count of 1** is non-negotiable. Setting `prefetch=1` ensures RabbitMQ dispatches one unacknowledged message to this worker at a time. A worker performing a 60-second Chromium render must not hold 5 messages in its local buffer while other workers sit idle. Per-channel QoS is set with `global=false` so the limit applies per consumer, not per channel.

**Consumer tag format**: `docforge-worker-{engine_type}-{hostname}-{pid}-{uuid4[:8]}`
Example: `docforge-worker-chromium-worker-pod-7d4f9-12847-a3c91f02`

This tag is logged to the jobs table's `started_at` timestamp update and enables post-mortem correlation between job records and specific worker process logs.

**Queue topology** the worker connects to:
- Exchange: `docforge.jobs` (type: `direct`)
- Queues: `jobs.priority.high`, `jobs.priority.normal`, `jobs.priority.low`
- Routing keys: `job.priority.high`, `job.priority.normal`, `job.priority.low`
- Dead letter exchange: `docforge.dlx` (type: `fanout`)
- Dead letter queue: `jobs.dead_letter`
- Message TTL on DLQ: 7 days

Workers bind to all three priority queues simultaneously but declare priority preference in their consumer tag. The scheduler (Job Manager) routes based on the job's `priority` field and the tenant's subscription tier.

---

## 4.3 Message Format and Consumption

Messages published to `docforge.jobs` exchange use the following JSON payload, serialized as UTF-8, with `content-type: application/json` and `delivery-mode: 2` (persistent):

```json
{
  "job_id": "uuid-v4",
  "tenant_id": "uuid-v4",
  "user_id": "uuid-v4",
  "input_format": "docx",
  "output_format": "pdf",
  "input_storage_key": "tenants/{tenant_id}/inputs/{job_id}/source.docx",
  "converter_hint": "libreoffice",
  "priority": 1,
  "enqueued_at": "2024-01-15T10:23:44.123Z",
  "options": {
    "page_size": "A4",
    "margin_top_mm": 20,
    "margin_bottom_mm": 20,
    "margin_left_mm": 25,
    "margin_right_mm": 25,
    "dpi": 150
  },
  "retry_attempt": 0,
  "idempotency_key": "uuid-v4"
}
```

**Message headers** (AMQP headers exchange metadata):
- `x-retry-count`: integer, mirrors `retry_attempt` for DLX routing logic
- `x-original-routing-key`: preserved on requeue for dead letter inspection
- `x-enqueued-timestamp`: Unix epoch ms for queue latency metrics

The `converter_hint` field is a **non-binding suggestion** from the Job Manager. The worker validates this hint against its own engine selection logic (Section 4.6) and overrides it if the hint is incompatible with the installed engine binaries.

Upon receiving a message, the worker:
1. Parses JSON payload (reject and dead-letter if parse fails — this is unrecoverable)
2. Validates required fields (reject without requeue if schema invalid)
3. Checks `idempotency_key` against Redis: `GET idempotency:{key}` — if found, ACK immediately and skip (handles duplicate delivery)
4. Sets Redis idempotency marker: `SET idempotency:{key} {worker_id} EX 3600` (1 hour TTL)
5. Proceeds to job locking

---

## 4.4 Job Locking Mechanism

Message acknowledgment alone does not prevent duplicate processing in edge cases (worker crash between dequeue and ACK, requeue during network partition). DocForge uses **PostgreSQL advisory locks** as the authoritative mutual exclusion mechanism.

```sql
-- Worker attempts to claim the job:
BEGIN;

-- Try to acquire session-level advisory lock using job's integer hash
-- pg_try_advisory_xact_lock is transaction-scoped, released on commit/rollback
SELECT pg_try_advisory_xact_lock(hashtext(job_id::text))
FROM jobs
WHERE id = $1
  AND status = 'PENDING'
FOR UPDATE SKIP LOCKED;

-- If row returned and lock acquired:
UPDATE jobs
SET status = 'CLAIMED',
    started_at = NOW(),
    updated_at = NOW()
WHERE id = $1
  AND status = 'PENDING';

COMMIT;
```

If `pg_try_advisory_xact_lock` returns `false`, or if the `UPDATE` affects 0 rows (job was already claimed by another worker), the worker:
1. Rolls back the transaction
2. ACKs the message (to remove it from the queue — the other worker owns it)
3. Logs a `CLAIM_RACE` event with job_id and worker_id
4. Returns to consuming the next message

The `FOR UPDATE SKIP LOCKED` clause prevents two concurrent workers from both reading a PENDING row and attempting the state transition. The advisory lock adds a second layer that survives the brief window between the SELECT and UPDATE within the transaction.

**Lock timeout**: The PostgreSQL session has `lock_timeout = 5000` (5 seconds) set at connection time. If lock acquisition blocks for any reason beyond 5 seconds, the worker rolls back and treats it as a transient failure.

---

## 4.5 Input File Retrieval from S3

After claiming the job, the worker fetches the input file. The retrieval strategy depends on file size:

**Small files (< 50 MB)**: Direct SDK download to a temporary file on the local filesystem.
```
TempDir: /tmp/docforge-worker/{job_id}/
Input path: /tmp/docforge-worker/{job_id}/input.{ext}
Output path: /tmp/docforge-worker/{job_id}/output.{ext}
```

**Large files (>= 50 MB)**: Streaming download via SDK with `Body.pipe()` directly to a writable stream on disk. This prevents OOM conditions on worker pods that are memory-constrained.

**No presigned URL usage for worker-to-S3 communication.** Workers use the AWS SDK with IAM role credentials (or MinIO service account keys in self-hosted deployments). Presigned URLs are reserved for end-user download links. Direct SDK calls provide retry semantics, automatic region detection, and avoid URL expiry races during long queue wait times.

S3 download configuration:
- Max retries: 3
- Retry mode: `adaptive`
- Socket timeout: 30 seconds
- Connect timeout: 10 seconds

After download, the worker validates:
1. **File size**: Actual bytes on disk must match `file_size_bytes` in the job record (within 1% tolerance for streaming edge cases). Hard fail if > 10% discrepancy.
2. **Magic bytes**: Read first 8 bytes and validate against expected format signature (e.g., DOCX is a ZIP file: `50 4B 03 04`; PDF: `25 50 44 46`). Reject and fail-fatal if magic bytes do not match declared `input_format`.
3. **Virus scan hook**: If ClamAV sidecar is enabled (env `CLAMAV_SOCKET` set), scan input file via Unix socket. A positive detection causes an immediate fatal failure with `error_message: MALWARE_DETECTED`.

All temp files are cleaned up in a `finally` block regardless of job outcome. The temp directory is also cleaned on worker startup in case of a previous crash.

---

## 4.6 Converter Engine Selection Logic

The worker maintains a static decision tree keyed on `(input_format, output_format)` tuples. The `converter_hint` from the message is validated against this table:

```
input_format    output_format    engine           fallback
──────────────────────────────────────────────────────────
html            pdf              chromium         weasyprint
html            png              chromium         none
md / markdown   pdf              pandoc+weasyprint none
md / markdown   html             pandoc           none
docx            pdf              libreoffice      none
docx            html             libreoffice      none
xlsx            pdf              libreoffice      none
xlsx            csv              libreoffice      none
xlsx            ods              libreoffice      none
odt             pdf              libreoffice      none
png             jpeg             sharp            none
jpeg            png              sharp            none
png             webp             sharp            none
webp            png              sharp            none
tiff            jpeg             sharp            none
pdf             png              pdfium (future)  none
```

Selection pseudocode:
```python
def select_engine(input_fmt, output_fmt, hint, installed_engines):
    key = (input_fmt.lower(), output_fmt.lower())
    primary, fallback = ENGINE_MAP.get(key, (None, None))
    if primary is None:
        raise UnsupportedConversionError(f"{input_fmt} -> {output_fmt}")
    if hint and hint != primary:
        log.warn(f"converter_hint '{hint}' overridden by policy to '{primary}'")
    if primary not in installed_engines:
        if fallback and fallback in installed_engines:
            log.warn(f"Primary engine '{primary}' not installed, using fallback '{fallback}'")
            return fallback
        raise EngineNotAvailableError(primary)
    return primary
```

The `installed_engines` set is determined at worker startup by checking binary paths:
- Chromium: `which chromium-browser || which chromium`
- LibreOffice: `which libreoffice || which soffice`
- Sharp: Node.js `require.resolve('sharp')`
- Pandoc: `which pandoc`
- WeasyPrint: `python3 -c "import weasyprint"`

Workers in the same pod spec should only install the engines relevant to their `ENGINE_TYPE` env var. A `chromium` worker pod does not install LibreOffice, reducing image size and attack surface.

---

## 4.7 Converter Engine Execution Model

### 4.7.1 Process Isolation

All converter engines are executed as **child processes** spawned by the worker, not in-process library calls. This is critical for:
- **Memory isolation**: A Chromium OOM does not kill the worker
- **Crash isolation**: LibreOffice segfaults do not take down the worker
- **Resource enforcement**: CPU and memory limits are applied to the child process
- **Seccomp enforcement**: Child processes run under a restrictive seccomp profile that blocks `socket()`, `execve()` of new interpreters, and most filesystem paths outside `/tmp`

Child process spawning uses the OS-level `setrlimit` calls before exec to enforce:

| Engine | Wall-clock timeout | Memory limit | CPU limit |
|---|---|---|---|
| Chromium | 120 seconds | 2048 MB | 200% (2 cores) |
| LibreOffice | 180 seconds | 1024 MB | 100% (1 core) |
| Sharp/libvips | 30 seconds | 512 MB | 100% (1 core) |
| Pandoc | 60 seconds | 512 MB | 100% (1 core) |
| WeasyPrint | 90 seconds | 1024 MB | 100% (1 core) |

Wall-clock timeout is enforced by the worker's process manager using `SIGTERM` at T+timeout, followed by `SIGKILL` at T+timeout+5s if the process hasn't exited.

Stdout and stderr are captured via pipe with a 1 MB ring buffer per stream. Lines exceeding the buffer are truncated. The final 4096 bytes of stderr are stored in `jobs.error_message` on failure.

### 4.7.2 Chromium/Playwright Execution (HTML → PDF)

Chromium is driven via Playwright's Node.js API in a persistent browser mode. A single browser instance is launched at worker startup (not per-job) to amortize startup cost (~800ms). Each job gets a new browser **context** (equivalent to an incognito window), providing session isolation without full browser restart overhead.

Execution flow:
```javascript
const context = await browser.newContext({
  viewport: { width: 1920, height: 1080 },
  userAgent: 'DocForge-Converter/1.0 (Headless)',
  // No permissions, no geolocation, no camera/mic
});
const page = await context.newPage();

// Block all network requests — converters have no internet access
await page.route('**/*', route => {
  const url = route.request().url();
  // Allow only: file://, data:, blob: protocols
  if (!url.startsWith('file://') && !url.startsWith('data:') && !url.startsWith('blob:')) {
    route.abort('blockedbyresponse');
  } else {
    route.continue();
  }
});

// Load from local file path (downloaded to /tmp)
await page.goto(`file:///tmp/docforge-worker/${jobId}/input.html`, {
  waitUntil: 'networkidle',  // Wait until no network requests for 500ms
  timeout: 30000,            // 30s page load timeout
});

// Inject print-optimization CSS if tenant has custom styling disabled
if (!options.custom_css) {
  await page.addStyleTag({ content: PRINT_RESET_CSS });
}

// Wait for any dynamic content markers
if (options.wait_for_selector) {
  await page.waitForSelector(options.wait_for_selector, { timeout: 10000 });
}

const pdfBuffer = await page.pdf({
  format: options.page_size || 'A4',
  printBackground: options.print_background ?? true,
  margin: {
    top: `${options.margin_top_mm || 10}mm`,
    bottom: `${options.margin_bottom_mm || 10}mm`,
    left: `${options.margin_left_mm || 10}mm`,
    right: `${options.margin_right_mm || 10}mm`,
  },
  displayHeaderFooter: false,
  preferCSSPageSize: options.prefer_css_page_size ?? false,
});

await context.close();
```

**`networkidle` vs `domcontentloaded`**: DocForge defaults to `networkidle` to allow lazy-loaded images and web fonts to resolve from `data:` URIs. However, because all external network is blocked, `networkidle` is reached quickly (no external requests to wait on). If a page never reaches `networkidle` within 30 seconds, it's treated as a timeout failure (retryable).

**Browser crash recovery**: A `browser.on('disconnected')` handler restarts the browser instance and marks the current in-flight job as FAILED/RETRY. The worker does not exit; it reinitializes Playwright inline.

### 4.7.3 LibreOffice Execution (DOCX/XLSX → PDF)

LibreOffice is invoked as a headless subprocess using `soffice`. LibreOffice maintains a lock file per user profile directory, which means concurrent instances require separate `--user-installation` directories:

```bash
soffice \
  --headless \
  --norestore \
  --nofirststartwizard \
  --nologo \
  --user-installation="file:///tmp/docforge-worker/{job_id}/lo-profile" \
  --convert-to pdf:writer_pdf_Export \
  --outdir /tmp/docforge-worker/{job_id}/ \
  /tmp/docforge-worker/{job_id}/input.docx
```

Critical flags:
- `--norestore`: Prevents LibreOffice from showing a crash recovery dialog (which would hang the process)
- `--user-installation`: Per-job profile directory eliminates lock file conflicts between concurrent workers on the same host
- `convert-to pdf:writer_pdf_Export`: Uses the Writer PDF export filter with full fidelity

**Font handling**: Missing fonts cause visual degradation but not process failure. The worker pre-checks font availability by parsing the DOCX's `[Content_Types].xml` and `/word/fontTable.xml`. If fonts listed in `fontTable.xml` are not present in `/usr/share/fonts/` or `/usr/local/share/fonts/`, a `WARNING: missing_fonts=[...]` log is emitted and stored in `jobs.error_message` on a successful completion (non-blocking warning). The DocForge base image includes:
- Liberation fonts (metric-compatible with Times New Roman, Arial, Courier)
- Noto fonts (broad Unicode coverage)
- DejaVu fonts

For XLSX conversions, the filter is changed to `calc_pdf_Export`:
```bash
--convert-to pdf:calc_pdf_Export
```

LibreOffice stdout is typically empty on success. Failure is detected by:
1. Non-zero exit code
2. Output file not present at expected path after execution
3. Output file size = 0 bytes

---

## 4.8 Output File Upload to S3

After successful converter execution, the output file is uploaded to S3:

**Output storage key format**:
```
tenants/{tenant_id}/outputs/{job_id}/output.{ext}
```

**Content-Type mapping**:
```
pdf  → application/pdf
png  → image/png
jpeg → image/jpeg
webp → image/webp
html → text/html; charset=utf-8
csv  → text/csv; charset=utf-8
```

**Upload strategy by file size**:
- `< 5 MB`: Single-part `PutObject`
- `>= 5 MB`: Multipart upload with 5 MB part size

Multipart upload implementation:
```python
mpu = s3.create_multipart_upload(
    Bucket=OUTPUT_BUCKET,
    Key=output_key,
    ContentType=content_type,
    Metadata={
        'job-id': job_id,
        'tenant-id': tenant_id,
        'converter-engine': engine_used,
        'source-format': input_format,
        'conversion-duration-ms': str(conversion_duration_ms),
    },
    ServerSideEncryption='AES256',
    StorageClass='STANDARD',
)

parts = []
part_number = 1
with open(output_path, 'rb') as f:
    while chunk := f.read(5 * 1024 * 1024):  # 5 MB chunks
        resp = s3.upload_part(
            Bucket=OUTPUT_BUCKET, Key=output_key,
            UploadId=mpu['UploadId'],
            PartNumber=part_number, Body=chunk,
        )
        parts.append({'PartNumber': part_number, 'ETag': resp['ETag']})
        part_number += 1

s3.complete_multipart_upload(
    Bucket=OUTPUT_BUCKET, Key=output_key,
    UploadId=mpu['UploadId'],
    MultipartUpload={'Parts': parts},
)
```

Aborted multipart uploads are cleaned up by an S3 lifecycle rule: `AbortIncompleteMultipartUpload` after 1 day.

Output files carry a `Cache-Control: private, max-age=3600` header and are **not** publicly accessible. End-user downloads are served via presigned URLs with a 15-minute expiry generated by the API layer on demand.

After upload, the worker updates the job record to status `UPLOADING → COMPLETING` in the state machine, storing `output_storage_key` and `file_size_bytes` of the output.

---

## 4.9 Job Completion Update and Message Acknowledgment

Completion is a two-step write: PostgreSQL first, RabbitMQ ACK second. This ordering ensures that if the ACK is lost (network blip between ACK send and RabbitMQ receipt), the redelivered message will be rejected at the idempotency check (Section 4.3) because the idempotency key is already set in Redis.

```sql
UPDATE jobs
SET
  status = 'COMPLETED',
  output_storage_key = $2,
  completed_at = NOW(),
  updated_at = NOW(),
  duration_ms = EXTRACT(EPOCH FROM (NOW() - started_at)) * 1000,
  error_message = NULL
WHERE id = $1
  AND status IN ('PROCESSING', 'UPLOADING', 'COMPLETING')
RETURNING id, duration_ms, user_id, tenant_id;
```

After the DB write commits:
1. Write to Redis status cache: `SET job_status:{job_id} COMPLETED EX 3600`
2. ACK the RabbitMQ message: `channel.basicAck(deliveryTag)`
3. Publish webhook trigger event (Section 4.11)

The `duration_ms` is calculated database-side using `started_at` (set during CLAIMED transition) to `NOW()` at completion. This measures end-to-end worker processing time, not queue wait time. Queue wait time is computed separately as `started_at - created_at` and logged to metrics.

---

## 4.10 Full State Machine

```
                    ┌─────────────────────────────────────────────────────┐
                    │              DocForge Job State Machine              │
                    └─────────────────────────────────────────────────────┘

  [API Request]
       │
       ▼
  ┌─────────┐    enqueued to MQ           ┌──────────┐
  │ PENDING │ ──────────────────────────► │  CLAIMED │
  └─────────┘                             └──────────┘
       ▲  ▲                                    │
       │  │                                    │ lock acquired, status updated
       │  │                                    ▼
       │  │                             ┌────────────┐
       │  │                             │ PROCESSING │ ◄── converter executing
       │  │                             └────────────┘
       │  │                                    │
       │  │            retryable error          │ conversion complete
       │  └────────────────────────────        ▼
       │                                ┌───────────┐
  ┌─────────┐   retry_count < 3         │ UPLOADING │ ◄── S3 upload in progress
  │RETRYING │ ◄────────────────────     └───────────┘
  └─────────┘                     │          │
       │                          │          │ upload confirmed
       │ requeue to MQ            │          ▼
       │ (with backoff delay)     │    ┌────────────┐
       └──────────────────────────┘    │ COMPLETING │ ◄── DB write, ACK pending
                                       └────────────┘
       ┌──────────────────────────          │
       │                                    │ DB committed, ACK sent
  ┌──────────┐   retry_count >= 3           ▼
  │DEAD_LETTER│ ◄────────────────────  ┌───────────┐
  └──────────┘   fatal or max retries  │ COMPLETED │
                                       └───────────┘

  ┌──────────┐
  │  FAILED  │ ◄── fatal error (malware, unsupported format, schema invalid)
  └──────────┘

  ┌───────────┐
  │ CANCELLED │ ◄── user API call to DELETE /jobs/{id} while PENDING
  └───────────┘     (only cancellable from PENDING state)
```

**State transition guard conditions**:

| From | To | Guard Condition |
|---|---|---|
| PENDING | CLAIMED | `status = 'PENDING'`, advisory lock acquired, row exists |
| CLAIMED | PROCESSING | Lock held, input file downloaded and validated |
| PROCESSING | UPLOADING | Converter exited 0, output file exists and size > 0 |
| UPLOADING | COMPLETING | S3 upload confirmed (ETag received) |
| COMPLETING | COMPLETED | DB UPDATE affects 1 row, ACK sent successfully |
| PROCESSING | RETRYING | Retryable error, `retry_count < 3` |
| PROCESSING | FAILED | Fatal error OR `retry_count >= 3` |
| RETRYING | PENDING | Backoff delay elapsed, requeued to MQ |
| FAILED | DEAD_LETTER | Automatic, message forwarded to DLX |
| PENDING | CANCELLED | User request, job not yet CLAIMED |

---

## 4.11 Retry Flow

### 4.11.1 Retryable vs Fatal Failures

**Retryable** (status → RETRYING, requeued with backoff):
- Converter process killed by SIGKILL (OOM or timeout) — resource contention may be transient
- S3 upload failure (network error, 5xx from S3)
- PostgreSQL connection error during status update
- LibreOffice segfault (non-deterministic, may succeed on retry)
- Chromium `networkidle` timeout (page may load faster on less-loaded worker)
- S3 download failure (network error)

**Fatal** (status → FAILED, no retry):
- Magic byte validation failure (file is corrupt or misrepresented format)
- Malware detected by ClamAV
- Unsupported conversion pair (not in ENGINE_MAP)
- Message JSON parse failure
- Converter exits with a known fatal code (e.g., LibreOffice filter-not-found error)
- `retry_count >= 3` (max retries exhausted)
- Job has status `CANCELLED` at the time of claim attempt

### 4.11.2 Exponential Backoff Calculation

Retry delay is calculated with jitter to prevent thundering herd when a batch of jobs fails simultaneously:

```python
def compute_retry_delay(retry_count: int) -> int:
    """Returns delay in seconds before requeueing."""
    base_delay = 30   # seconds
    max_delay = 600  # 10 minutes
    exponent = 2 ** retry_count  # 1, 2, 4 for attempts 0,1,2
    delay = min(base_delay * exponent, max_delay)
    # Add ±25% jitter
    jitter = random.uniform(-0.25 * delay, 0.25 * delay)
    return max(10, int(delay + jitter))  # minimum 10s
```

Retry delays by attempt:
- Attempt 1 (retry_count=0): 30s base → 22–37s with jitter
- Attempt 2 (retry_count=1): 60s base → 45–75s with jitter
- Attempt 3 (retry_count=2): 120s base → 90–150s with jitter

RabbitMQ does not natively support per-message delay without the `rabbitmq_delayed_message_exchange` plugin. DocForge uses this plugin: messages are published to a `docforge.retry` exchange with `x-delay` header set to the delay in milliseconds. The delayed exchange re-routes the message to `docforge.jobs` after the delay expires.

### 4.11.3 Atomic retry_count Increment

```sql
UPDATE jobs
SET
  status = 'RETRYING',
  retry_count = retry_count + 1,
  error_message = $2,
  updated_at = NOW()
WHERE id = $1
  AND status IN ('PROCESSING', 'UPLOADING')
  AND retry_count < 3
RETURNING retry_count;
```

The `WHERE retry_count < 3` guard prevents a race where two workers (on a redelivered message) both attempt to increment. Only one will match; the other will get 0 rows affected and treat it as a fatal condition, ACKing without requeue.

### 4.11.4 Dead Letter Queue Behavior

When `retry_count >= 3` or a fatal failure occurs:
1. Job status is set to `FAILED` with full error details in `error_message`
2. The RabbitMQ message is **NACKed with `requeue=false`**: `channel.basicNack(deliveryTag, false, false)`
3. RabbitMQ routes the message to `docforge.dlx` exchange, which fans out to `jobs.dead_letter` queue
4. The DLQ message is enriched with headers: `x-death`, `x-first-death-reason`, `x-first-death-queue` (automatically added by RabbitMQ)
5. A DLQ consumer (separate process) reads these messages and:
   - Emits a `job.dead_lettered` metric
   - Sends an alert to PagerDuty if `error_rate_1m > 5%`
   - Stores the raw message payload in a `dead_letter_archive` S3 prefix for post-mortem inspection
   - Triggers a webhook with `event_type: job.failed` to the tenant's webhook endpoint

DLQ messages are retained for 7 days. Manual requeue is possible via an admin API endpoint (`POST /admin/jobs/{id}/requeue`) which resets `status=PENDING`, `retry_count=0`, and publishes a new message to `docforge.jobs`.

---

## 4.12 Webhook Trigger

Upon job completion or terminal failure, the worker publishes an event to the `docforge.webhooks` exchange:

```json
{
  "event_type": "job.completed",
  "job_id": "uuid-v4",
  "tenant_id": "uuid-v4",
  "user_id": "uuid-v4",
  "status": "COMPLETED",
  "output_format": "pdf",
  "duration_ms": 4821,
  "created_at": "2024-01-15T10:23:44.123Z",
  "completed_at": "2024-01-15T10:23:49.108Z",
  "download_url": null,
  "error_message": null
}
```

Note: `download_url` is **not** included in this internal event. The Webhook Service generates a presigned URL at delivery time, ensuring the URL is fresh and the presigned TTL clock starts only when the webhook is actually delivered to the tenant's endpoint.

The Webhook Service is a separate consumer that reads from `docforge.webhooks` and manages delivery with its own retry logic, exponential backoff, and delivery receipt logging. This decoupling ensures that a slow or unreachable tenant webhook endpoint never blocks the worker from processing the next job.

---

## 4.13 Temp File Cleanup and Worker Health

On job completion (success or failure), the worker's `finally` block executes:
```python
shutil.rmtree(f"/tmp/docforge-worker/{job_id}/", ignore_errors=True)
```

Worker health is reported via:
- **Liveness probe**: HTTP GET `/healthz` → 200 if RabbitMQ channel is open and DB pool has at least 1 idle connection
- **Readiness probe**: HTTP GET `/readyz` → 200 only if worker has successfully processed at least 1 job or has been running for < 30 seconds (startup grace period)
- **Metrics endpoint**: HTTP GET `/metrics` (Prometheus format) — exposes `jobs_processed_total`, `jobs_failed_total`, `conversion_duration_seconds` (histogram), `queue_consumer_active` (gauge)

Worker graceful shutdown on `SIGTERM`:
1. Stop accepting new messages: `channel.basicCancel(consumerTag)`
2. Wait for in-flight job to complete (max 3 minutes)
3. If job still in-flight after 3 minutes: NACK with requeue=true, allowing another worker to pick it up
4. Close DB connection pool
5. Close RabbitMQ channel and connection
6. Exit 0

This ensures Kubernetes rolling deployments do not lose in-flight jobs during pod termination.

---

<a id="section-5"></a>

# Section 5: Request/Response Timing Model

This section defines the complete timing contract for every API endpoint and internal operation in the DocForge platform. Engineers implementing clients, configuring infrastructure, or debugging latency issues should treat these values as the authoritative reference. All timeout values are hard limits enforced at the application layer unless otherwise noted.

---

## 5.1 Per-Endpoint Timing Breakdown

### POST /convert

This endpoint is the primary entry point for all conversion jobs. The response must be returned within **200ms p99** under normal operating conditions. The goal is to validate the request, persist the job record, and enqueue the job — then immediately return to the caller without waiting for conversion to complete.

**Synchronous path (within the 200ms budget):**

1. **API Gateway validation** — API key lookup in Redis cache (TTL: 300s), rate limit counter increment, request routing. Target: 5–10ms.
2. **Auth Service call** — JWT or API key verification, RBAC check, tenant resolution. Target: 10–20ms. If Auth Service is unreachable within 30ms, the gateway returns 503.
3. **Request body parsing and input validation** — MIME type check, file size enforcement (reject >250MB for free tier, >2GB absolute limit), format combination validation (e.g., reject invalid input/output pairings). Target: 2–5ms.
4. **S3 pre-signed upload URL generation** (if client uploads directly) — or S3 PUT for server-side upload. For direct upload flows, URL generation only: 5–15ms. For server-side upload, this is async.
5. **PostgreSQL INSERT into jobs table** — single row insert with `status=PENDING`, assigned `job_id` (UUIDv4), `priority`, `tenant_id`, `converter_engine`. Uses the primary write node. Connection pool: pre-warmed. Target: 10–20ms.
6. **RabbitMQ publish with confirm** — message published to the appropriate exchange (`jobs.conversion` with routing key by format), publisher confirm awaited. Target: 5–15ms.
7. **Response serialization and transmission** — JSON body returned to client. Target: 1–2ms.

**Total synchronous budget:** ~40–70ms typical, 200ms p99 hard limit.

**Response payload returned immediately:**
```json
{
  "job_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "PENDING",
  "status_url": "https://api.docforge.io/v1/jobs/f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "download_url": null,
  "estimated_wait_seconds": 12,
  "queue_position": 4,
  "created_at": "2024-01-15T10:23:44.123Z"
}
```

**Async operations that occur after response is sent:**
- Worker picks up message from RabbitMQ queue (no client visibility into this latency).
- Worker downloads input file from S3.
- Converter engine executes transformation.
- Worker uploads output to S3.
- Worker updates job record to `COMPLETED` or `FAILED`.
- Webhook Service delivers notification if configured.
- Redis job status cache is updated.

---

### GET /jobs/{id}

This is the status polling endpoint. It must return within **50ms p99**.

**Read path with cache:**

1. **API Gateway auth** — same Redis-cached API key lookup: 5–10ms.
2. **Redis cache lookup** — key pattern: `job_status:{job_id}:{tenant_id}`. Cache TTL varies by status:
   - `PENDING` or `PROCESSING`: TTL = **5 seconds** (frequent updates expected).
   - `COMPLETED` or `FAILED`: TTL = **300 seconds** (terminal state, rarely changes).
   - `CANCELLED`: TTL = **600 seconds**.
   - Cache hit returns full job object. Target: 1–3ms.
3. **PostgreSQL fallback** — on cache miss, query the jobs table using the primary key `id` with a `tenant_id` check enforced at the query level (`WHERE id = $1 AND tenant_id = $2`). Read replica is used for all GET requests. Target: 5–15ms.
4. **Cache population** — on DB read, result is written back to Redis with the appropriate TTL. Adds ~1ms.
5. **Response serialization**: 1ms.

**Cache invalidation triggers:**
- Worker publishes a Redis PUBLISH message on channel `job_updates:{tenant_id}` whenever job status changes. Job Manager subscribes and invalidates the specific cache key immediately, then writes the new value.

**Total target latency:** 10–20ms cache hit, 25–45ms cache miss.

---

### GET /jobs/{id}/download

This endpoint generates a time-limited signed URL for the output file and redirects the client.

**Timing breakdown:**

1. **Auth and job ownership check** — Redis cache lookup for job record: 5–15ms.
2. **Status check** — if job status is not `COMPLETED`, return 409 with `{"error": "job_not_complete", "status": "PROCESSING"}` immediately.
3. **S3 signed URL generation** — AWS SDK call to generate pre-signed GET URL against the output object key. This is a **local cryptographic operation** using the AWS credentials and does not make a network call. Target: 1–3ms.
   - Signed URL expiry: **900 seconds (15 minutes)** for free tier, **3600 seconds (1 hour)** for paid tiers.
   - URL includes `response-content-disposition` header to force correct filename on download.
4. **HTTP 302 redirect response** — `Location` header set to the signed URL. Client is redirected directly to S3/CDN.

**Total endpoint latency:** 15–30ms.

**CDN optimization:** If CloudFront is configured, the signed URL points to the CDN distribution. First-request cache miss at CDN edge adds 200–800ms latency to the file transfer (not to this endpoint). Subsequent requests for the same file from the same edge node are served from cache.

---

### DELETE /jobs/{id}

Cancellation is best-effort. A job that has already reached `PROCESSING` state may not be stoppable if the converter engine has begun execution.

**Cancellation timing:**

1. **Auth and ownership check:** 5–15ms.
2. **Optimistic status check** — read current job status from Redis or DB. If `COMPLETED` or `FAILED`, return 409. Target: 5–15ms.
3. **PostgreSQL UPDATE** — set `status=CANCELLED` where `status IN ('PENDING')` — this uses an atomic conditional update. If the row is updated (1 row affected), cancellation succeeded at the DB layer. Target: 10–20ms.
4. **RabbitMQ message rejection** — Job Manager publishes a cancellation message to a priority exchange (`jobs.cancellations`). Workers check this list before beginning processing. If the worker has already dequeued the message, it checks the DB status before starting conversion and discards the job. **This cancellation propagation latency is 100ms–2s** depending on worker polling behavior.
5. **Redis cache invalidation** — job status cache updated to `CANCELLED` immediately after DB write.
6. **Response returned:** 200 OK with `{"cancelled": true, "propagation": "best_effort"}`.

**Race condition handling:** If a worker begins processing between the DB status check and the UPDATE, the worker's subsequent DB status write (`PROCESSING`) will succeed and the job will run to completion. The client will observe `COMPLETED` despite the DELETE request. This is documented behavior. Clients should treat DELETE as a hint, not a guarantee.

---

### GET /usage

This endpoint returns aggregated usage metrics for the authenticated tenant.

**Query strategy:**

- **Daily rollups** are pre-computed by a background aggregation job that runs every 5 minutes, writing to a `usage_rollups` table partitioned by `tenant_id` and `date`.
- **Current period (today)** requires a live query against `usage_records` for the current UTC day, which can involve tens of thousands of rows for high-volume tenants.
- **Read replica routing** — all usage queries go to the read replica. Replica lag target: < 500ms.

**Caching:** The rolled-up data for completed days is cached in Redis with key `usage_rollup:{tenant_id}:{date}` with TTL of **3600 seconds**. Current-day data is cached for **60 seconds** only.

**Expected latency:** 20–80ms for typical tenants (< 100k jobs/day). For high-volume tenants with millions of records, the current-day query may take 200–400ms and should be served from a dedicated analytics replica.

---

## 5.2 Sync vs. Async Boundaries — Complete Operation Table

| Operation | Sync/Async | Returns | Blocking Duration | What Happens After |
|---|---|---|---|---|
| POST /convert (request validation) | Sync | Validation errors or continuation | 2–5ms | Request proceeds to persistence |
| POST /convert (DB insert) | Sync | Confirmation job record exists | 10–20ms | RabbitMQ publish begins |
| POST /convert (MQ enqueue) | Sync | Publisher confirm receipt | 5–15ms | Response returned to client |
| POST /convert (response) | Sync | job_id, status_url, PENDING status | <200ms total | Worker consumes job from queue |
| Worker job dequeue | Async | N/A (internal) | 50–500ms queue wait | Worker begins file download |
| Worker S3 download | Async | N/A (internal) | 1s–120s (file size dependent) | Converter engine invoked |
| Converter engine execution | Async | N/A (internal) | 5s–120s (engine dependent) | Output uploaded to S3 |
| Worker S3 upload | Async | N/A (internal) | 1s–60s (output size dependent) | DB updated, webhook triggered |
| Worker DB status update | Async | N/A (internal) | 10–30ms | Redis cache invalidated |
| Webhook delivery | Async | N/A (internal) | 100ms–30s (retry included) | Delivery marked complete or failed |
| GET /jobs/{id} (cache hit) | Sync | Current job status | 10–20ms | Nothing |
| GET /jobs/{id} (cache miss) | Sync | Current job status | 25–45ms | Cache populated |
| GET /jobs/{id}/download | Sync | 302 redirect to signed URL | 15–30ms | Client fetches file from S3/CDN |
| DELETE /jobs/{id} | Sync (partial) | Cancellation acknowledgment | 20–50ms | Cancellation propagates to workers async |
| GET /usage | Sync | Aggregated usage data | 20–400ms | Nothing |
| API key validation | Sync | Auth success/failure | 5–20ms | Request routing continues |
| Rate limit check | Sync | Allow/deny decision | 1–3ms | Counter decremented in Redis |
| Usage record insert | Async | N/A (fire-and-forget) | <5ms (enqueued) | Written to usage_records table in batch |

---

## 5.3 Timeout Configuration — All Network Calls

All timeout values must be configured at both the application and infrastructure layer. Infrastructure-level timeouts (load balancer idle timeout, TCP keepalive) must be set **longer** than application-level timeouts to avoid ambiguous failure modes.

### API Gateway → Auth Service
- **Connect timeout:** 2s
- **Read timeout:** 5s
- **Total request timeout:** 8s
- **Retry policy:** 1 immediate retry on connection failure only (not on timeout, to avoid duplicate auth side effects). Circuit breaker: open after 5 consecutive failures, half-open probe every 10s.
- **Fallback:** If Auth Service is unavailable and circuit is open, return 503 with `Retry-After: 5`.

### API Gateway → Job Manager
- **Connect timeout:** 2s
- **Read timeout:** 150ms (must leave headroom within 200ms total response budget)
- **Total request timeout:** 180ms
- **Retry policy:** No retries. POST /convert is not idempotent without job_id pre-allocation. Clients must handle 503 and retry with their own idempotency key.
- **Circuit breaker:** Open after 10 consecutive 5xx responses within a 30s window.

### Job Manager → PostgreSQL
- **Connection pool:** Min 5, Max 50 connections per Job Manager instance. `pgbouncer` used in transaction mode.
- **Connection acquire timeout:** 5s (time to get a connection from the pool)
- **Query timeout (INSERT):** 3s
- **Query timeout (SELECT for status check):** 1s
- **Query timeout (UPDATE for cancellation):** 3s
- **Statement timeout** (set at session level): `SET statement_timeout = '3000'` for write operations, `'1000'` for reads.
- **Idle connection timeout:** 60s (connections idle longer than this are closed).

### Job Manager → RabbitMQ
- **Connection timeout:** 5s
- **Channel open timeout:** 2s
- **Publisher confirm timeout:** 3s — if confirm not received within 3s, the message is considered undelivered, the job record is rolled back (or marked FAILED), and a 503 is returned to the client.
- **Heartbeat interval:** 30s (AMQP heartbeat to detect dead connections).
- **Reconnection backoff:** 1s, 2s, 4s, 8s, max 30s.

### Worker → S3 (Input Download)
Timeout is file-size-aware, calculated as: `base_timeout + (file_size_bytes / assumed_throughput)`
- **Base timeout:** 10s
- **Assumed minimum throughput:** 10 MB/s (conservative for VPC-internal S3 transfer)
- **Formula:** `timeout = max(30s, 10s + (file_size_bytes / 10_000_000))`
- **Examples:** 1MB file → 30s timeout; 100MB file → 20s calculated, capped at 30s minimum; 500MB file → 60s; 2GB file → 210s.
- **Connect timeout (S3 endpoint):** 10s
- **Retry policy:** 3 retries with exponential backoff (1s, 2s, 4s) for transient S3 errors (503, 500). No retry on 403/404.

### Worker → Converter Engine
Timeouts are enforced by the worker process using `SIGKILL` after the deadline. The converter process is spawned as a subprocess with resource limits (cgroups: max 2GB RAM, max 4 CPU cores).

| Engine | Format | Timeout | Notes |
|---|---|---|---|
| Chromium/Playwright | HTML→PDF | **30s** | Includes page load, JavaScript execution, render. `--timeout 30000` passed to Playwright. |
| LibreOffice | DOCX→PDF | **60s** | LibreOffice startup + conversion. Headless mode. JVM-equivalent warmup included. |
| LibreOffice | XLSX→PDF | **60s** | Same engine, same budget. |
| Sharp/libvips | Image→Image | **10s** | Native library, fast. Large images (>100MP) may require up to 10s. |
| Pandoc | Markdown→PDF | **15s** | Pandoc + LaTeX backend (if used). Pure Markdown without LaTeX: typically <3s. |
| WeasyPrint | HTML→PDF | **20s** | Python-based, slower than Chromium for complex layouts but more predictable. |

If the engine timeout fires, the worker:
1. Sends `SIGTERM` to the converter process. Waits 5s.
2. Sends `SIGKILL` if still running.
3. Updates job record to `FAILED` with `error_message: "Conversion timeout after {N}s"`.
4. Increments `retry_count` and re-enqueues if `retry_count < 3`.
5. Cleans up any partial output files in the sandbox directory.

### Worker → S3 (Output Upload)
- Same formula as download but with upload throughput assumption of **8 MB/s** (slightly conservative for multipart upload initiation overhead).
- **Formula:** `timeout = max(30s, 10s + (output_size_bytes / 8_000_000))`
- **Multipart upload:** Used for outputs > 5MB. Part size: 8MB. Max concurrent parts: 4.
- **Multipart upload abort on timeout:** If upload times out, the incomplete multipart upload is aborted via `AbortMultipartUpload` call, and job is marked `FAILED`.

### Worker → PostgreSQL (Status Update)
- **Connection timeout:** 3s
- **Query timeout:** 5s (slightly longer than Job Manager queries since these are UPDATE statements that may touch indexes).
- **Retry on failure:** 3 attempts, 500ms apart. If all fail, the worker logs the failure and publishes a dead-letter event. A separate reconciliation process detects jobs stuck in `PROCESSING` state for >5 minutes and marks them `FAILED`.

### Webhook Service → User Endpoint
- **Connect timeout:** 5s
- **Read timeout:** 10s (time to receive the complete HTTP response from the user's server)
- **Total request timeout:** 15s
- **Success criteria:** HTTP 2xx response within the timeout window.
- **Retry schedule on failure:** Attempt 1 (immediate), Attempt 2 (30s delay), Attempt 3 (5min delay), Attempt 4 (30min delay), Attempt 5 (2hr delay). After 5 failures, the webhook is marked `DEAD` and the tenant is notified via email.
- **Payload size limit:** 4KB (job metadata only, never file content).
- **TLS validation:** Enforced. Self-signed certificates are rejected. Configurable per-tenant for development endpoints.

---

## 5.4 Client Polling Strategy

### Recommended Polling Interval

For clients that cannot use SSE or WebSockets, polling GET /jobs/{id} is the standard approach. The recommended baseline polling interval is **2 seconds** during active processing. Polling more frequently than once per second provides no benefit due to Redis cache TTLs on active jobs (5s for PENDING/PROCESSING states).

### Exponential Backoff Polling

For long-running jobs (LibreOffice, large HTML documents), clients should apply exponential backoff after the first 30 seconds of polling:

```
Interval schedule (seconds from job creation):
  0–10s:    poll every 2s
  10–30s:   poll every 3s
  30–60s:   poll every 5s
  60–120s:  poll every 10s
  120s+:    poll every 15s (max interval)
```

Backoff formula: `interval = min(15, 2 * 1.5^(attempt - 1))` where attempt resets when status changes.

Clients should set an absolute polling deadline of **10 minutes** after job creation. If no terminal state is observed, treat the job as timed out and call DELETE /jobs/{id}.

### Long-Polling Alternative

DocForge supports long-polling via a query parameter: `GET /jobs/{id}?wait=30`. The server holds the connection open for up to 30 seconds (max: 45s), returning immediately if the job reaches a terminal state or when the wait period expires.

**Implementation:** The Job Manager subscribes to Redis Pub/Sub channel `job_updates:{tenant_id}`. When a status change event is received for the requested `job_id`, the long-poll response is flushed immediately. This reduces polling traffic by 80–90% for typical jobs.

**Infrastructure consideration:** Long-poll connections consume a worker thread for the duration. Configure the API server with connection limits per tenant: max 5 concurrent long-poll connections per API key. Exceeding this returns 429.

### Server-Sent Events (SSE) Alternative

Endpoint: `GET /jobs/{id}/events` with `Accept: text/event-stream`.

The server establishes a persistent HTTP connection and streams status updates as they occur. Connection is closed by the server when a terminal state is reached.

```
Event stream format:
data: {"status":"PENDING","queue_position":4,"timestamp":"2024-01-15T10:23:44Z"}

data: {"status":"PROCESSING","started_at":"2024-01-15T10:23:46Z","timestamp":"2024-01-15T10:23:46Z"}

data: {"status":"COMPLETED","download_url":"https://...","duration_ms":8432,"timestamp":"2024-01-15T10:23:54Z"}
```

**Heartbeat:** Server sends a `: keepalive` comment every **15 seconds** to prevent proxy/load balancer idle timeouts. Configure upstream load balancer idle timeout to **120 seconds** for SSE endpoints.

**Reconnection:** Clients must implement `EventSource` reconnection with `Last-Event-ID` header support. Server assigns monotonic event IDs per job stream and replays from last seen ID on reconnect.

### WebSocket Alternative

Endpoint: `wss://api.docforge.io/v1/ws`

WebSocket is the preferred real-time interface for dashboard clients managing multiple concurrent jobs. After authentication (API key in initial HTTP upgrade headers), clients can subscribe to multiple job IDs and receive multiplexed updates.

**Subscribe message:**
```json
{"action": "subscribe", "job_ids": ["job-id-1", "job-id-2"]}
```

**Update message (server→client):**
```json
{"type": "job_update", "job_id": "job-id-1", "status": "COMPLETED", "download_url": "..."}
```

**Connection limits:** Max 1 WebSocket connection per API key. Max 50 concurrent job subscriptions per connection. **Ping/pong interval:** 30s. Connection idle timeout (no messages): 5 minutes.

---

## 5.5 Backpressure Signals

### Queue Depth Threshold Triggers

| Queue Depth | Action | API Behavior |
|---|---|---|
| 0–500 jobs | Normal | POST /convert returns 202, `estimated_wait_seconds` calculated from average throughput |
| 500–1000 jobs | Warning | `X-Queue-Depth: elevated` header added to response; `estimated_wait_seconds` increased |
| 1000–2000 jobs | Degraded | Worker auto-scale triggered (scale-out event published). New requests still accepted. |
| 2000–5000 jobs | High load | Free-tier requests receive 429 with `Retry-After: 60`. Paid tiers still accepted. |
| >5000 jobs | Saturation | All new POST /convert requests receive 429 with `Retry-After: 120` and `queue_position: unavailable`. |

### Worker Pool Saturation

Worker saturation is detected when: `(active_workers / total_workers) > 0.90` sustained for > 30 seconds.

When saturation is detected:
- Job Manager checks Kubernetes HPA (or equivalent) metrics and triggers a scale-out event.
- The `estimated_wait_seconds` field in POST /convert responses is increased proportionally.
- If auto-scaling cannot provision new capacity within 60 seconds (e.g., cloud quota limits), the 429 backpressure thresholds above activate.

### 429 Response Schema

```json
{
  "error": "rate_limit_exceeded",
  "code": "QUEUE_SATURATED",
  "retry_after_seconds": 120,
  "queue_depth": 5200,
  "message": "Job queue is at capacity. Retry after the specified interval."
}
```

**Required headers on 429:** `Retry-After: 120`, `X-RateLimit-Limit: 100`, `X-RateLimit-Remaining: 0`, `X-RateLimit-Reset: 1705312800`.

---

## 5.6 End-to-End Timeline: Typical HTML→PDF Conversion

The following diagram shows parallel and sequential operations for a 500KB HTML file conversion with Chromium, zero queue wait, and webhook delivery.

```
Time (ms)    Client         API GW        Job Manager      Worker           S3           Chromium       Webhook

0            POST /convert ─────────────────────────────────────────────────────────────────────────────────────────
5                           [Auth: 10ms]
15                                        [DB INSERT: 15ms]
30                                        [MQ Publish: 10ms]
40           ← 202 Accepted (job_id)
             (Client has response)

─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ASYNC BOUNDARY ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─

90                                                         [Dequeue: 50ms]
100                                                        [S3 Download ──────────────]
                                                                            [GET: 300ms]
400                                                        [Chromium ───────────────────────────────]
                                                                                         [Render: 4000ms]
4400                                                       [S3 Upload ──────────────────]
                                                                            [PUT: 200ms]
4600                                                       [DB UPDATE: 20ms]
4620                                                       [Redis PUBLISH]
                                                                                                       [Deliver: 150ms]
4770         [Webhook received by client]

Total wall-clock from POST to COMPLETED: ~4.8s
Total wall-clock from POST to client webhook receipt: ~4.8s
Client received initial response at: 40ms
```

**Key observations:**
- The client is unblocked at 40ms and can proceed with other operations.
- S3 download and DB operations are sequential within the worker but all occur after the client receives its response.
- Chromium render (4000ms) dominates total job duration.
- Webhook delivery is triggered immediately after the DB update with no additional queuing delay for the first attempt.
- For a DOCX→PDF job with LibreOffice, substitute the Chromium 4000ms block with LibreOffice 8000–15000ms typical. Total wall clock: 12–18 seconds.

---

## 5.7 Timing SLA Summary

| Metric | Target | Hard Limit |
|---|---|---|
| POST /convert p50 | 60ms | — |
| POST /convert p99 | 200ms | 200ms (SLA breach alert) |
| GET /jobs/{id} p50 (cache hit) | 15ms | — |
| GET /jobs/{id} p99 | 50ms | 100ms (alert threshold) |
| GET /jobs/{id}/download p99 | 30ms | 50ms |
| DELETE /jobs/{id} p99 | 50ms | 100ms |
| GET /usage p99 | 100ms | 500ms |
| Webhook delivery (attempt 1) | <2s from job completion | — |
| Job pickup from queue (p50) | <1s | 30s (triggers alert if workers available) |

All SLA targets assume the system is operating below the backpressure saturation threshold. Measurements should be captured at the API Gateway layer (client-observable latency) rather than internal service latency.


---

<a id="section-6"></a>

# Section 6: Failure Scenarios — Critical Failure Flows

This section documents the complete failure handling behavior for every critical failure mode in the DocForge platform. Each scenario includes exact trigger conditions, detection timings, step-by-step recovery flows, state machine transitions, consistency guarantees, and the user-facing experience. Engineers implementing or operating these systems should treat this as the authoritative reference for failure behavior.

---

## 6.1 Renderer Timeout

### Trigger Condition
A Chromium/Playwright subprocess is spawned by a worker to render an HTML→PDF job. The HTML document contains a pathological combination of: deeply nested CSS, web fonts loaded from embed tags, JavaScript that never fires a `load` event, or infinite CSS animations. The worker's internal timer reaches the 30-second threshold before `page.pdf()` resolves.

### Detection Mechanism
Every worker wraps the Playwright `page.pdf()` call in a `Promise.race()` against a 30,000ms `setTimeout`. The timeout is enforced at the worker application layer, not at the OS level. When the race resolves in favor of the timeout, the worker immediately kills the Chromium subprocess using `browser.close()` followed by a SIGKILL to the PID group if the process does not terminate within 2 seconds. A secondary watchdog goroutine/thread monitors the wall-clock time of any active conversion and will escalate to SIGKILL independently if the primary timeout handler fails — this watchdog fires at 35 seconds. Detection latency is deterministic: exactly 30 seconds from subprocess spawn.

### Immediate Impact
The in-progress PDF file handle is closed and discarded. No partial output is written to disk or uploaded to S3. The Chromium process tree is terminated. The worker thread/goroutine that was blocked on the render is now free but has not yet acknowledged the RabbitMQ message.

### Recovery Flow

1. Worker catches the timeout error and checks `jobs.retry_count` against the job record fetched at processing start (cached locally on the worker).
2. If `retry_count < 3`: Worker updates the database record — `status = PENDING`, `retry_count = retry_count + 1`, `error_message = 'renderer_timeout: exceeded 30000ms'`, `updated_at = NOW()`. The update uses an optimistic lock: `WHERE id = $1 AND status = 'PROCESSING'`.
3. Worker **negatively acknowledges** the RabbitMQ message with `nack(requeue=false)`. The message is NOT requeued directly — instead, the worker re-publishes a new message to the primary conversion queue with an added `x-retry-count` header matching the incremented value, and a `x-delay` header of `(retry_count^2) * 5000` milliseconds (5s, 20s, 45s for retries 1, 2, 3 respectively), routed through a dead-letter exchange configured with TTL. This prevents immediate re-processing and avoids thundering-herd on a document that is consistently slow.
4. On retry, the worker applies progressive timeout relaxation: retry 1 gets 45s, retry 2 gets 60s, retry 3 gets 90s. This handles documents that are slow but not infinitely blocked.
5. If `retry_count == 3`: Worker sets `status = FAILED`, `error_message = 'renderer_timeout: exhausted 3 retries at 30s/45s/60s thresholds'`, negatively acknowledges the message with `nack(requeue=false)`, and publishes a webhook failure event.

### State Transitions
```
PROCESSING → PENDING (retry 1, retry_count=1)
PROCESSING → PENDING (retry 2, retry_count=2)
PROCESSING → PENDING (retry 3, retry_count=3)
PROCESSING → FAILED  (retry_count already 3)
```

### Data Consistency Guarantees
The `WHERE status = 'PROCESSING'` predicate on the update ensures that a concurrent cancellation or another worker that somehow picked up the job cannot create a conflicting state. If the update affects 0 rows, the worker discards the result silently and nacks without requeue.

### User-Visible Behavior
During retries, polling `GET /jobs/{id}` returns `status: "pending"` with a `retry_count` field visible in the response. On final failure, the status becomes `"failed"` with `error_code: "RENDERER_TIMEOUT"` and a human-readable message. Webhook payload includes the error code. No partial output file is accessible.

### Prevention and Mitigation
- Input validation pipeline pre-scans uploaded HTML for `<script>` tags that suppress load events and warns via API response header `X-DocForge-Warning: js-load-suppression-detected`.
- File size limit of 50MB for HTML input enforced at upload time.
- WeasyPrint is offered as an alternative engine for complex static documents via `engine=weasyprint` parameter — it has no JavaScript execution and is significantly less likely to stall.
- Resource limits applied to the Chromium process via cgroups: 1 CPU core, 1.5GB RAM. Memory pressure causes controlled OOM before the 30s timer if the document is pathologically large.

---

## 6.2 Worker Crash Mid-Job

### Trigger Condition
A worker process is killed by the Linux OOM killer (`SIGKILL`) due to memory exhaustion during a large DOCX→PDF conversion via LibreOffice, or the underlying VM/container experiences a hardware failure. The worker has dequeued the RabbitMQ message and set `consumer_tag` but has not sent an `ack` or `nack`.

### Detection Mechanism
RabbitMQ tracks message acknowledgment per consumer channel. When the worker TCP connection drops (due to process death), RabbitMQ detects the broken connection within the `heartbeat` interval — configured at 60 seconds in DocForge's RabbitMQ cluster. After the heartbeat timeout, the channel is closed and all unacknowledged messages on that channel are requeued automatically by RabbitMQ without any application-level intervention. Detection latency: up to 60 seconds (one missed heartbeat cycle).

Independently, the Job Manager runs a reconciliation loop every 5 minutes that queries: `SELECT id FROM jobs WHERE status = 'PROCESSING' AND started_at < NOW() - INTERVAL '10 minutes'`. Any job stuck in PROCESSING beyond 10 minutes without a worker heartbeat update is considered orphaned.

### Immediate Impact
The job is in `PROCESSING` state in PostgreSQL. The RabbitMQ message is unacknowledged. Any partially written temporary file on the worker's local disk is lost. If the output file was partially uploaded to S3 via multipart upload, the incomplete upload remains as an uncommitted multipart upload until lifecycle rules clean it up (configured: 24-hour expiry on incomplete multipart uploads).

### Recovery Flow

1. RabbitMQ requeues the message after the 60-second heartbeat timeout.
2. A different healthy worker dequeues the message.
3. Before beginning processing, the worker performs a **pre-flight check**: `SELECT status, retry_count FROM jobs WHERE id = $1 FOR UPDATE SKIP LOCKED`. This SELECT uses advisory locking to prevent concurrent workers from simultaneously attempting the same job.
4. If the status is `PROCESSING` (the DB was not yet updated by the crashed worker), the worker resets it: `UPDATE jobs SET status = 'PENDING', retry_count = retry_count + 1, updated_at = NOW() WHERE id = $1 AND status = 'PROCESSING'`, then immediately proceeds to process the job by updating to `PROCESSING` again and recording the new worker ID in a `worker_id` column.
5. The orphan reconciliation loop (5-minute interval) independently catches any job the RabbitMQ requeue missed — it resets orphaned jobs to `PENDING` and increments `retry_count`, then re-publishes to the queue.
6. Any incomplete S3 multipart upload from the crashed worker is abandoned — the new worker starts a fresh multipart upload with a new key. Old incomplete uploads are cleaned by S3 lifecycle rules.

### Duplicate Processing Prevention
The `SELECT ... FOR UPDATE SKIP LOCKED` + the conditional `UPDATE WHERE status = 'PROCESSING'` form an optimistic lock. If two workers race to claim the same requeued job, only one will succeed in the `FOR UPDATE` lock acquisition; the other skips the row. The worker that fails to acquire the lock nacks its copy of the message with `requeue=false`.

### State Transitions
```
PROCESSING (orphaned) → PENDING (after reconciliation or RabbitMQ requeue)
PENDING → PROCESSING (new worker picks up)
PROCESSING → COMPLETED | FAILED
```

### Data Consistency Guarantees
The job record always reflects the authoritative state. A job can never be `COMPLETED` by two workers simultaneously because the S3 output key is deterministic (`{tenant_id}/{job_id}/output.{ext}`), and the final DB update uses `WHERE status = 'PROCESSING' AND worker_id = $current_worker_id`. Only the worker that holds the current `worker_id` ownership can write the `COMPLETED` state.

### User-Visible Behavior
The job appears stuck in `"processing"` state for up to 60–70 seconds, then transitions back to `"pending"`. The retry is transparent. The user sees the eventual `COMPLETED` or `FAILED` result. `retry_count` is incremented and visible in the job response.

### Prevention and Mitigation
- Worker memory limits enforced via container resource constraints (e.g., `resources.limits.memory: 4Gi` in Kubernetes). LibreOffice jobs capped at 3GB.
- Workers emit a heartbeat `UPDATE jobs SET updated_at = NOW() WHERE id = $1 AND status = 'PROCESSING'` every 30 seconds during long-running conversions, enabling the reconciliation loop to distinguish live-but-slow jobs from truly orphaned ones.

---

## 6.3 Queue Message Duplication

### Trigger Condition
A RabbitMQ cluster undergoes a network partition between nodes. During partition recovery and queue mirroring resynchronization, a message that was enqueued but whose acknowledgment was lost during the partition is redelivered to consumers. This results in two workers receiving copies of the same job message.

### Detection Mechanism
RabbitMQ sets the `redelivered` flag to `true` on messages that are being delivered for a second time. Workers check this flag as a hint but do not rely on it exclusively — it only indicates redelivery, not duplication. The authoritative check is the database state.

### Idempotency Enforcement

1. **Pre-flight database check**: Every worker, upon dequeuing any message, executes `SELECT id, status FROM jobs WHERE id = $1 FOR UPDATE SKIP LOCKED` before doing any work.
2. If status is already `PROCESSING`, `COMPLETED`, or `FAILED`, the worker immediately acks the message and exits without performing the conversion. This is the primary idempotency gate.
3. If status is `PENDING`, the worker atomically transitions it: `UPDATE jobs SET status = 'PROCESSING', worker_id = $worker_id, started_at = NOW() WHERE id = $1 AND status = 'PENDING'`. If `rows_affected == 0`, another worker won the race — current worker acks and exits.
4. **Database unique constraint**: The `output_storage_key` column has a unique constraint. Even if two workers somehow pass the status check and both attempt to write `COMPLETED` with the same output key, the second `UPDATE` will violate the constraint and be rejected at the DB layer. The failing worker rolls back, acks the message (it's a duplicate), and does not alter the job state.
5. **S3 object key determinism**: Both workers would attempt to write to `{tenant_id}/{job_id}/output.pdf`. S3 last-write-wins semantics mean the final object is valid regardless, but the DB constraint ensures only one worker records the completion.

### State Transitions
```
PENDING → PROCESSING (worker A wins the lock)
PENDING → [no-op] (worker B loses the lock, acks duplicate)
```

### Data Consistency Guarantees
Exactly-once job completion is guaranteed by the database row-level lock combined with the conditional update. Message delivery is at-least-once (RabbitMQ guarantee); idempotency is enforced at the application layer, not the broker layer.

### User-Visible Behavior
The job processes normally. No duplicate webhook deliveries occur because the Webhook Service reads job state from the DB before sending — it will not re-deliver a webhook for a job already in terminal state.

---

## 6.4 Storage Upload Failure

### Trigger Condition
A worker successfully completes a conversion (e.g., a DOCX→PDF via LibreOffice, producing a valid PDF on local disk), then initiates a multipart upload to S3. S3 returns `HTTP 500` or `HTTP 503 SlowDown` during one or more part uploads or the final `CompleteMultipartUpload` call.

### Detection Mechanism
The AWS S3 SDK (or MinIO client) surfaces HTTP 5xx errors after its internal retry budget is exhausted. DocForge configures the SDK with `max_retries=3` and `retry_mode=adaptive` with exponential backoff (500ms, 1s, 2s). If all SDK-level retries fail, the SDK throws an exception/returns an error to the worker application layer. Detection is immediate once the SDK gives up.

### Immediate Impact
The converted file exists as a temp file on the worker's local ephemeral storage. The job is still in `PROCESSING` state. No output key exists in the database. The S3 multipart upload is in an aborted or incomplete state.

### Recovery Flow

1. Worker catches the S3 upload exception.
2. Worker checks whether the local temp file is still intact (file descriptor valid, `fstat()` succeeds, `file_size > 0`).
3. If intact: Worker retries the entire multipart upload from scratch (aborts the failed multipart upload first via `AbortMultipartUpload` to prevent orphaned parts). Retry schedule: immediate retry after 2s, then 8s, then 30s — up to 3 application-level upload retries, separate from SDK-level retries. This gives the S3 service time to recover from a transient overload event.
4. Each retry attempt creates a new multipart upload ID to avoid state contamination from the previous failure.
5. If all 3 upload retries fail: Worker sets `status = FAILED`, `error_message = 's3_upload_failure: 3 upload attempts exhausted after successful conversion'`, updates the DB, nacks the message with `requeue=false`, and queues a webhook failure event. The local temp file is deleted.
6. The converted file is **not** cached beyond the worker's local ephemeral disk — there is no secondary storage tier for conversion results. This is an accepted trade-off: re-conversion is cheaper than maintaining a result cache for failure recovery.
7. On subsequent manual retry (user re-submits the job), the full pipeline re-executes including conversion and upload.

### State Transitions
```
PROCESSING → PROCESSING (upload retry, no state change)
PROCESSING → FAILED (upload retries exhausted)
```

### User-Visible Behavior
The job remains in `"processing"` status for up to ~40 additional seconds during upload retries. Upon failure, the job transitions to `"failed"` with `error_code: "STORAGE_UPLOAD_FAILURE"`. The error message explicitly notes that the conversion itself succeeded, so the user can retry without suspecting their input file is the issue. The API response for `GET /jobs/{id}` includes `"conversion_succeeded": true, "upload_succeeded": false` in the `metadata` block.

### Prevention and Mitigation
- S3 endpoint health is monitored via a 10-second health check probe from workers. If S3 is unreachable, workers pause accepting new jobs (pausing RabbitMQ prefetch) and alert on-call. This limits conversion waste when S3 is durably down.
- Multi-region S3 failover: In production, an S3 Cross-Region Replication standby bucket is configured. Workers can be reconfigured to write to the standby bucket within 5 minutes via a feature flag update.

---

## 6.5 Database Failure

### Trigger Condition
PostgreSQL primary node becomes unreachable — network partition, disk failure, process crash, or planned maintenance without graceful failover. The database is unavailable for an extended period (more than the connection timeout of 5 seconds).

### Detection Mechanism
All services use a connection pool (PgBouncer, configured with `server_connect_timeout=5s`). Failed connection attempts are surfaced immediately. A circuit breaker (implemented via `resilience4j` or equivalent) wraps all DB calls with: failure threshold = 5 failures in 10 seconds, open duration = 30 seconds, half-open probe = 1 request. The circuit trips open after 5 consecutive failures.

### Impact by Component

**API Gateway / Job Manager (Job Creation)**:
- `POST /jobs` attempts to `INSERT INTO jobs`. DB unreachable → circuit breaker fires after 5 attempts → API returns `HTTP 503 Service Unavailable` with body `{"error": "job_creation_unavailable", "retry_after": 30}` and header `Retry-After: 30`.
- New job creation is completely halted. No jobs are enqueued to RabbitMQ (enqueue happens after successful DB insert — atomicity is maintained).

**Workers (Job Completion)**:
- Workers mid-conversion cannot write `COMPLETED` or `FAILED` status. The circuit breaker opens after 5 failed update attempts.
- Workers halt further message consumption (pause RabbitMQ prefetch via `basic.qos` = 0).
- In-flight conversions that complete successfully hold their output on local disk and attempt DB update every 15 seconds (half-open circuit probe). If the DB recovers within the worker's ephemeral disk retention window (30 minutes of disk space typically), the completion is written successfully.
- If the DB is down for >30 minutes and the worker is recycled, the conversion result is lost and the job remains in `PROCESSING` state until the reconciliation loop (which also cannot run without DB) catches it upon recovery.

**Polling / Status Reads**:
- `GET /jobs/{id}` reads from Redis job status cache first (`HGETALL job:{id}`). Cache TTL is 60 seconds for terminal states, 5 seconds for `PENDING`/`PROCESSING`.
- If the cache has a recent entry (< TTL), the API returns it with header `X-DocForge-Cache: HIT` and a `Warning: 199 - "serving cached status, database unavailable"` header.
- On cache miss, the API returns `HTTP 503` rather than propagating a DB error as a 500.

**Circuit Breaker State Behavior**:
```
CLOSED (normal) → OPEN (5 failures/10s) → HALF-OPEN (after 30s) → CLOSED (on success)
                                          → OPEN (on probe failure, reset 30s timer)
```

### Recovery Procedure
1. PostgreSQL failover to read replica (promoted to primary) or restart of primary node.
2. PgBouncer reconnects automatically — pool reconnect interval is 1 second.
3. Circuit breaker transitions to HALF-OPEN, sends one probe query (`SELECT 1`).
4. On success, circuit closes. All services resume normal operation.
5. Workers resume RabbitMQ consumption.
6. Reconciliation loop runs within 5 minutes of DB recovery, cleaning up any orphaned `PROCESSING` jobs.
7. Jobs that were `PENDING` in RabbitMQ during the outage process normally — they were never dequeued, so no data loss.

### Data Consistency Guarantees
No job is marked `COMPLETED` without a successful DB write. No output file URL is returned to a user without a confirmed DB write. Redis cache may serve stale state for up to the TTL window, but this is disclosed via response headers.

---

## 6.6 User Cancellation Mid-Process

### Trigger Condition
User calls `DELETE /jobs/{id}` while the job is in `PROCESSING` state — conversion is actively running on a worker.

### Propagation Mechanism
DocForge uses a Redis-based cancellation channel rather than direct worker signaling (workers are stateless and their addresses are not tracked). The Job Manager, upon receiving the `DELETE` request:

1. Validates the request (valid API key, `tenant_id` matches, job exists).
2. Atomically sets a Redis key: `SET job:cancel:{job_id} 1 EX 300` (5-minute TTL).
3. Attempts a DB update: `UPDATE jobs SET status = 'CANCELLED', updated_at = NOW() WHERE id = $1 AND status IN ('PENDING', 'PROCESSING')`. If `rows_affected == 0` (job already terminal), returns `HTTP 409 Conflict`.
4. Returns `HTTP 202 Accepted` to the caller immediately. Cancellation is **asynchronous** — the worker may not have stopped yet.

### Worker Cancellation Check
Workers poll the Redis cancellation key at defined **checkpoints** during long-running conversions:
- Before spawning the converter subprocess.
- After any major phase completion (e.g., after HTML fetch in Playwright but before PDF render).
- In a background goroutine/thread that polls every 2 seconds while the converter subprocess is running.

The 2-second polling goroutine checks `EXISTS job:cancel:{job_id}`. If found, it sends `SIGTERM` to the converter subprocess (Chromium, LibreOffice, etc.), waits 3 seconds, then `SIGKILL` if still running. The worker then:
1. Cleans up the temp file.
2. Attempts `UPDATE jobs SET status = 'CANCELLED' WHERE id = $1 AND status = 'PROCESSING'` — this may be a no-op if the Job Manager already set `CANCELLED`.
3. Acks the RabbitMQ message.
4. Deletes `job:cancel:{job_id}` from Redis.

### Graceful vs Forced Termination
Graceful: `SIGTERM` sent → converter process handles signal (LibreOffice responds, Chromium responds) → clean exit within 3 seconds.
Forced: If the process does not exit within 3 seconds of `SIGTERM`, `SIGKILL` is issued. Resource cleanup (temp files, S3 multipart abort) is handled by the worker regardless.

### Edge Case: Cancellation after completion
If the conversion finishes between the `DELETE` request arriving and the worker checking the cancellation key, the job transitions to `COMPLETED`. The Job Manager's DB update (`WHERE status IN ('PENDING','PROCESSING')`) still succeeds only if the worker hasn't written `COMPLETED` yet. If the worker wins, the `DELETE` returns `HTTP 409` and the output file is available. Output files for cancelled jobs are never deleted automatically; they follow the same TTL policy as completed jobs (24 hours for free tier, 7 days for paid).

### State Transitions
```
PROCESSING → CANCELLED (normal cancellation path)
PROCESSING → COMPLETED (if conversion finishes before cancellation takes effect)
PENDING    → CANCELLED (job not yet picked up)
```

---

## 6.7 Webhook Delivery Failure

### Trigger Condition
A job completes or fails and the Webhook Service attempts to deliver an HTTP POST to the user's registered `callback_url`. The endpoint returns a 5xx error, connection times out (10-second connect timeout, 30-second read timeout), or returns a non-2xx status code.

### Retry Schedule
Webhook delivery uses exponential backoff with jitter:
- Attempt 1: Immediate (at job completion)
- Attempt 2: 60 seconds + random(0–10s)
- Attempt 3: 5 minutes + random(0–30s)
- Attempt 4: 30 minutes + random(0–60s)
- Attempt 5: 2 hours + random(0–120s)
- Attempt 6: 6 hours
- Attempt 7: 24 hours (final attempt)

Total retry window: ~32 hours. Maximum 7 delivery attempts. Retry state is stored in `webhook_delivery_log` table: `job_id, attempt_number, attempted_at, http_status, response_body_preview, error_type`.

### Dead Letter Behavior
After 7 failed attempts, the delivery record is marked `status = 'DEAD'` in `webhook_delivery_log`. A Slack/PagerDuty alert fires for dead webhooks. Dead webhook events are retained for 7 days and can be manually re-triggered via `POST /admin/webhooks/{delivery_id}/retry`.

### User Notification
Users are notified through the DocForge dashboard: a persistent banner appears on the Webhooks settings page showing the number of failed deliveries in the past 24 hours. The `GET /webhooks/deliveries` endpoint (paginated) exposes full delivery history with response codes and body previews (first 500 bytes). Users can reconfigure their endpoint and replay dead deliveries.

### Non-2xx Handling
HTTP 4xx responses from the user's endpoint (400, 401, 404, 410) are treated as permanent failures — no retry. The rationale: a 4xx indicates the user's endpoint actively rejected the webhook, which repeated delivery will not resolve. The delivery is marked `DEAD` immediately with `error_type = 'client_rejection'`.

---

## 6.8 Input File Corruption

### Trigger Condition
A user uploads a file that claims to be a DOCX but is truncated, zero-byte, has a corrupted ZIP structure (DOCX is ZIP-based), or is actually a different format entirely.

### Detection Stages

**Stage 1 — Upload Validation (synchronous, at API layer)**:
- MIME type sniffing via `libmagic` — checks file magic bytes, not the `Content-Type` header.
- File size checks: minimum 1 byte, maximum per-format limit (DOCX: 100MB, HTML: 50MB, images: 50MB).
- For DOCX/XLSX: ZIP structural integrity check — attempts to open as ZIP and verify presence of required entries (`[Content_Types].xml`, `word/document.xml`). This runs in <100ms on the API server. If the ZIP is corrupt, the API returns `HTTP 422 Unprocessable Entity` with `{"error": "invalid_input", "detail": "file appears corrupt or is not a valid DOCX (ZIP structure invalid)"}` synchronously. The job is never created.

**Stage 2 — Worker-Level Detection (asynchronous)**:
- Some corruption is only detectable by the converter engine itself. LibreOffice will return a non-zero exit code and write an error to stderr. Playwright will fail to load malformed HTML. Sharp will throw on truncated image data.
- Worker captures converter stderr, exit code, and elapsed time. If `exit_code != 0` within the first 5 seconds, the job is classified as input-corrupt rather than transient failure.
- `error_code = 'INPUT_CORRUPTION'` is non-retryable — the job is set to `FAILED` immediately without consuming retry budget.

### Error Message Specificity
Worker parses LibreOffice/Pandoc stderr for known error patterns and maps them to user-friendly messages:
- `"Could not parse document"` → `"The DOCX file appears to be corrupt or uses an unsupported internal format."`
- `"Zip file is corrupt"` → `"The uploaded file has a corrupt ZIP structure. Re-export the document and retry."`
- Generic non-zero exit → `"The converter engine rejected the input file. Ensure the file is not password-protected and matches the declared format."`

### Partial Processing
No partial output is ever returned. Conversion is atomic: either the complete output file is uploaded to S3 and the job is `COMPLETED`, or nothing is stored and the job is `FAILED`.

---

## 6.9 Rate Limit Exhaustion

### Trigger Condition
A user on the Free tier (100 conversions/month, 10 conversions/minute) submits a conversion that would exceed their remaining monthly quota, or exceeds the per-minute burst limit.

### Enforcement Points
Rate limiting is enforced at two layers:

**Layer 1 — API Gateway (Kong rate-limit plugin)**:
- Per-minute limit enforced using a sliding window in Redis. Key: `ratelimit:{api_key_id}:minute:{timestamp_minute}`. Incremented on each request with TTL of 61 seconds.
- If the per-minute counter exceeds the plan limit, Kong returns `HTTP 429 Too Many Requests` before the request reaches the Job Manager. Response headers: `X-RateLimit-Limit-Minute: 10`, `X-RateLimit-Remaining-Minute: 0`, `Retry-After: {seconds_until_next_minute}`, `X-RateLimit-Reset: {unix_timestamp}`.

**Layer 2 — Job Manager (Monthly Quota)**:
- On `POST /jobs`, Job Manager checks `SELECT usage_count FROM usage_records WHERE user_id = $1 AND period = current_month()`. If `usage_count >= plan_limit`, returns `HTTP 402 Payment Required` with `{"error": "quota_exhausted", "quota": 100, "used": 100, "resets_at": "2024-02-01T00:00:00Z", "upgrade_url": "https://docforge.io/pricing"}`.
- Monthly quota check uses a Redis counter (`quota:{user_id}:{YYYY-MM}`) as a fast pre-check before the DB query, avoiding DB load on every request from heavy users.

### Grace Period Behavior
There is no automatic grace period on the Free tier. Paid tiers (Pro, Business) have a configurable 10% overage allowance: a Pro plan with 1,000 conversions/month will allow up to 1,100 conversions before hard-blocking, with overage charged at $0.05/conversion. The overage buffer is configured per-plan in the database `plans` table (`overage_allowance_pct` column).

### Response Code Rationale
- `429` for burst/rate limiting: transient, retry is expected and indicated.
- `402` for quota exhaustion: semantic — you've used your allocation, payment/upgrade is the resolution path.

---

## 6.10 Poison Message

### Trigger Condition
A job message in RabbitMQ, when processed by any worker, causes the worker to crash (SIGSEGV in a native library, uncaught panic/exception, OOM) before the message is acknowledged. The message is requeued by RabbitMQ and delivered to another worker, which also crashes. This repeats across multiple workers.

### Detection Mechanism
RabbitMQ tracks the `x-death` header on messages that have been dead-lettered or nacked. DocForge configures a dead-letter exchange (DLX) on the conversion queue. Each queue binding sets `x-max-redelivery: 5` via a custom consumer-level counter tracked in the message header `x-docforge-delivery-count` (incremented by the worker before processing — RabbitMQ's built-in `x-delivery-count` is used as a fallback).

When `x-docforge-delivery-count >= 5`, the worker does not attempt processing. It immediately routes the message to the **Dead Letter Queue (DLQ)**: `conversions.dlq`. This routing happens in the worker's pre-flight check — the first action after dequeue, before any DB operation.

### DLQ Routing
```
conversions (main queue) → conversions.dlx (dead letter exchange) → conversions.dlq
```
Messages in `conversions.dlq` are retained indefinitely (no TTL). The DLQ is non-consuming — no workers read from it automatically.

### Database State
The Job Manager's reconciliation loop detects that the associated job is stuck in `PENDING` with `retry_count >= 5` (anomalous — normal max is 3). It sets `status = 'FAILED'`, `error_message = 'poison_message: job routed to dead letter queue after 5 delivery attempts'`, and fires a `CRITICAL` webhook failure event if configured.

### Alerting
A RabbitMQ consumer on `conversions.dlq` — the DLQ Monitor service — fires a PagerDuty P2 alert within 30 seconds of any message arriving in the DLQ. The alert payload includes: `job_id`, `tenant_id`, `input_format`, `output_format`, `file_size_bytes`, `x-death` history, and the S3 input key for manual inspection.

### Manual Inspection Workflow
1. On-call engineer receives PagerDuty alert with `job_id`.
2. Download input file from S3: `aws s3 cp s3://docforge-inputs/{tenant_id}/{job_id}/input.{ext} ./suspect_file`.
3. Attempt manual conversion in an isolated environment (separate from production worker fleet) to reproduce the crash.
4. Examine worker crash logs (structured JSON logs shipped to CloudWatch/Loki) for the matching `job_id` across all worker instances.
5. If the file is confirmed malicious or causes a native library crash (e.g., CVE in LibreOffice), file a security incident, quarantine the tenant account, and patch the converter engine version.
6. If benign but edge-case: capture the file as a test fixture, add a regression test, and either fix the crash or add a pre-processing guard in the input validation pipeline.
7. Manually mark the job as `FAILED` via admin API: `POST /admin/jobs/{id}/fail` with `reason`.
8. Notify the tenant via email that their job failed with `error_code: PROCESSING_ERROR_UNRECOVERABLE` and a case ID referencing the incident.

### Prevention and Mitigation
- Converter subprocesses run in seccomp-restricted sandboxes. A crash in LibreOffice or Chromium kills the subprocess, not the worker process itself. Properly sandboxed workers can survive most native library crashes, reducing the frequency of true poison messages.
- Input file fuzzing is run weekly against all converter engines using AFL++ to identify crash-inducing inputs before they reach production.
- Worker crash metrics are monitored per-engine: if `worker_crash_rate > 0.1%` for any engine, an automatic alert fires and a human investigates before a poison message reaches the DLQ limit.


---

<a id="section-7"></a>

# Section 7: Scaling Model

This section documents the horizontal scaling strategy for every service in the DocForge platform, quantifies the key bottlenecks at three traffic inflection points, defines backpressure mechanisms, and provides a cost model so infrastructure spend can be predicted as conversion volume grows. All numbers reflect production benchmarks on AWS-equivalent hardware (c5.2xlarge for compute workers, r6g.large for cache, db.r6g.2xlarge for database).

---

## 7.1 Per-Service Scaling Strategy

### 7.1.1 API Gateway (Kong/Traefik)

The API Gateway tier is fully stateless. No session affinity is required because JWT validation and API key lookups are either self-contained (JWT) or delegated to the Auth Service backed by Redis. Every instance is interchangeable.

**Deployment topology:** Multiple instances run behind an external Network Load Balancer (NLB) using round-robin routing. In Kubernetes, this maps to a `Deployment` with a `HorizontalPodAutoscaler` targeting CPU utilization.

**Health check endpoint:** `GET /healthz` returns `200 OK` with body `{"status":"ok","uptime_ms":N}` within 50ms. The LB marks an instance unhealthy after 2 consecutive failures with a 5-second interval. A `GET /readyz` probe separately confirms that the upstream Auth Service connection pool is warm; the gateway returns `503` if Auth Service is unreachable for more than 3 seconds.

**Scaling trigger:** CPU > 60% sustained for 60 seconds. Scale-in waits for CPU < 30% for 5 minutes. Minimum 2 instances at all times for availability; maximum governed by upstream rate limits on Kong's PostgreSQL config store.

**Capacity:** A single Kong instance on a 2-vCPU container handles ~8,000 requests/second for simple proxy+JWT validation workloads. At 1,000 req/s DocForge ingress, 2 instances provide 8× headroom, making the gateway a non-bottleneck at realistic scale.

---

### 7.1.2 Auth Service

The Auth Service validates JWTs, resolves API keys to user/tenant records, enforces RBAC decisions, and manages OAuth2 flows. It is stateless by design — all persistent state lives in PostgreSQL (`api_keys`, `users` tables) and Redis (token cache, rate-limit counters).

**Caching strategy:** API key lookups are cached in Redis with a TTL of 300 seconds using the key pattern `auth:apikey:{sha256(key)}`. JWT public keys are cached in-process with a 3600-second TTL and refreshed on JWKS endpoint rotation. Cache hit rate in steady state exceeds 95%, meaning Auth Service database load is negligible at moderate traffic.

**Scaling trigger:** CPU > 70% sustained for 45 seconds. At 1,000 req/s with a 95% cache hit rate, a single 2-vCPU Auth Service instance is saturated at roughly 4,000 req/s, so 2 replicas provide comfortable headroom.

**Cold start consideration:** Auth Service starts in under 2 seconds (Go binary or Node.js with preloaded JWKS), making it safe to scale reactively rather than maintaining a large warm pool.

---

### 7.1.3 Job Manager Service

The Job Manager accepts conversion requests, writes job records to PostgreSQL, uploads input files to S3 (or accepts a pre-signed upload), enqueues messages to RabbitMQ, and serves the job status polling API. It is stateless — no in-process job state is held beyond the lifetime of a single request.

**Scaling trigger:** p95 request latency > 200ms sustained for 30 seconds. At high throughput, the dominant latency contributors are the PostgreSQL INSERT (target: < 10ms with connection pooling) and the RabbitMQ publish (target: < 5ms on a local cluster). If latency spikes above 200ms, it typically indicates either DB connection pool exhaustion or RabbitMQ publish backpressure — both addressed in §7.3.

**Instance count range:** Minimum 2 instances; maximum 20. A single instance on a 2-vCPU container sustains approximately 500 job submissions/second limited by PgBouncer throughput (see §7.1.4).

**Status polling:** Job status is served from Redis (`job:status:{job_id}` keys, TTL 3600s) rather than PostgreSQL to avoid read amplification during burst polling. Workers write status updates to Redis atomically with the DB update. If Redis misses (cold key), the Job Manager falls back to a PostgreSQL read replica query.

---

### 7.1.4 Worker Pool (Primary Scaling Subject)

The Worker Pool is the single most important scaling component in DocForge. Workers are CPU- and memory-intensive, carry significant cold start overhead, and are the primary determinant of conversion throughput and cost.

#### Queue Architecture and Worker Specialization

Each converter engine has a **dedicated RabbitMQ queue**:

| Queue Name | Engine | Binding Key |
|---|---|---|
| `conversions.chromium` | Chromium/Playwright | `html_to_pdf`, `url_to_pdf` |
| `conversions.libreoffice` | LibreOffice | `docx_to_pdf`, `xlsx_to_pdf`, `pptx_to_pdf` |
| `conversions.sharp` | Sharp/libvips | `png_to_webp`, `jpg_to_png`, `image_resize`, `image_*` |
| `conversions.pandoc` | Pandoc | `md_to_pdf`, `md_to_docx`, `md_to_html` |
| `conversions.weasyprint` | WeasyPrint | `html_to_pdf_light` |
| `conversions.priority` | (any engine) | High-priority overrides for paid tiers |

Worker processes are **engine-specialized**: a Chromium worker only consumes from `conversions.chromium` and `conversions.priority` (when configured). This prevents a surge of image conversions from monopolizing workers that are needed for expensive HTML→PDF jobs. Generic workers are not used in production — the startup cost of initializing multiple engines per worker outweighs the flexibility benefit.

The `conversions.priority` queue is consumed preferentially: workers check for priority messages first (RabbitMQ `basic.get` with priority queue plugin or dedicated high-priority consumer group), falling back to the engine-specific queue when empty.

#### Scaling Metrics

The primary scaling signal is **messages-ready count** (RabbitMQ `messages_ready` per queue), not messages-unacknowledged. This distinction is critical: `messages_unacknowledged` counts jobs actively being processed and should not drive scale-up.

Metrics are scraped from the RabbitMQ Management API every 15 seconds:

```
GET http://rabbitmq:15672/api/queues/%2F/conversions.chromium
Response: {"messages_ready": 47, "messages_unacknowledged": 8, "consumers": 12}
```

A custom Kubernetes `ExternalScaler` (KEDA) or an autoscaling daemon reads these metrics and drives the `Deployment` replica count.

#### Scale-Up Trigger

```
IF queue_depth(queue) > SCALE_UP_THRESHOLD[engine] FOR > 30 seconds:
    new_replicas = min(current_replicas + SCALE_STEP, MAX_WORKERS[engine])
```

Thresholds and steps per engine:

| Engine | Scale-Up Threshold (messages_ready) | Scale Step | Max Workers |
|---|---|---|---|
| Chromium | 5 | 3 | 50 |
| LibreOffice | 3 | 2 | 30 |
| Sharp | 20 | 5 | 80 |
| Pandoc | 8 | 3 | 20 |
| WeasyPrint | 10 | 3 | 30 |

Chromium thresholds are kept low because a single Chromium worker processes ~2 complex HTML→PDF conversions per minute (~30 seconds each for complex pages with JavaScript rendering). A queue depth of 5 with 2 current workers means 75-second expected wait, which already violates the SLA target of < 60 seconds for paid tiers.

Sharp thresholds are high because image operations complete in 200–800ms; a queue depth of 20 with 4 workers drains in under 5 seconds.

#### Scale-Down Trigger

```
IF queue_depth(queue) == 0 FOR > 5 minutes
AND active_workers[engine] > MIN_WORKERS[engine]:
    new_replicas = max(current_replicas - SCALE_STEP, MIN_WORKERS[engine])
```

The 5-minute grace period prevents thrashing during bursty workloads. Scale-down is gradual (one step at a time, checked every 60 seconds) to avoid dropping below minimum during a rebound burst.

Minimum workers per engine:

| Engine | Min Workers (off-peak) | Min Workers (peak hours) |
|---|---|---|
| Chromium | 2 | 5 |
| LibreOffice | 1 | 3 |
| Sharp | 2 | 4 |
| Pandoc | 1 | 2 |
| WeasyPrint | 1 | 2 |

Peak hours (08:00–20:00 UTC) use a higher minimum via a scheduled `CronJob` that patches the HPA `minReplicas`. This is a cheap form of predictive scaling that cuts cold start latency during known high-traffic periods.

#### Warm Pool and Cold Start Mitigation

Measured cold start times per engine (from container start to first message acknowledgement):

| Engine | Cold Start Time | Dominant Cost |
|---|---|---|
| Chromium/Playwright | ~2.0 seconds | Chromium binary load + profile init |
| LibreOffice | ~3.0–4.0 seconds | JVM-adjacent startup + font cache |
| Sharp/libvips | ~0.3–0.5 seconds | Native library dlopen |
| Pandoc | ~0.8 seconds | Haskell runtime init |
| WeasyPrint | ~1.2 seconds | Python interpreter + CSS engine |

To mitigate cold start latency for bursty workloads, a **warm pool** of pre-initialized workers is maintained beyond the strict minimum:

- Each engine type keeps 1–2 extra idle workers running at minimum configuration, consuming no messages (achieved by pausing the RabbitMQ consumer channel but keeping the process alive and the engine process warm).
- These warm workers resume consumption within 100ms of a trigger signal (sent via a Redis pub/sub channel `workers:resume:{engine}`).
- Warm pool workers are scaled down after 15 minutes of inactivity to avoid wasteful idle compute.

**Pre-warming via init containers:** Worker pods use a Kubernetes init container that pre-pulls conversion assets (fonts, ICC profiles, Chromium user-data-dir) into an `emptyDir` volume before the main container starts. This reduces effective cold start time for Chromium from ~2s to ~1.2s.

#### Worker Lifecycle and Graceful Shutdown

Workers handle `SIGTERM` by:
1. Stopping consumption of new messages (RabbitMQ `basic.cancel`).
2. Waiting for the current in-flight conversion to complete or timeout (30-second hard limit).
3. NACKing any messages that have not been processed (with `requeue=true`).
4. Uploading any partial output and updating job status to `FAILED` if timeout exceeded.
5. Exiting cleanly.

Kubernetes `terminationGracePeriodSeconds` is set to 45 seconds to accommodate this.

---

### 7.1.5 PostgreSQL

PostgreSQL is the source of truth for job records, user accounts, API keys, and usage data. It is the most difficult component to scale horizontally and requires deliberate strategy.

**Connection pooling:** PgBouncer runs in `transaction` pooling mode in front of every PostgreSQL node. Each Job Manager and Worker instance connects to PgBouncer, not directly to PostgreSQL. PostgreSQL is configured with `max_connections = 200`; PgBouncer holds a pool of 80 server connections and multiplexes up to 1,000 client connections. Without PgBouncer, 20 Job Manager replicas × 10 connections each would exhaust `max_connections` at 200 replicas.

**Read replicas:** Two streaming read replicas handle:
- Job status polling queries (`SELECT status FROM jobs WHERE id = $1`)
- Dashboard list queries (`SELECT * FROM jobs WHERE user_id = $1 ORDER BY created_at DESC`)
- Usage reporting aggregations

Workers route reads to replicas via the Job Manager's data-access layer, which uses separate connection strings for read vs. write operations. Replication lag is monitored; if lag exceeds 5 seconds, read traffic fails over to the primary.

**Vertical scaling limits:** A `db.r6g.2xlarge` (8 vCPU, 64 GiB RAM) handles approximately 5,000 write transactions/second for simple INSERT/UPDATE patterns. At 1,000 conversions/second with 3 DB writes per job (create, status update, completion), that is 3,000 writes/second — within single-node limits with proper indexing and PgBouncer.

**Sharding considerations:** At 10,000 req/s, the `jobs` table write rate (~30,000 writes/second) exceeds single-node PostgreSQL capacity. At this scale, the `jobs` table should be partitioned by `created_at` (monthly range partitions) and/or sharded by `tenant_id` using Citus or a manual application-layer shard key. The `usage_records` table is a natural candidate for time-series offload to TimescaleDB or ClickHouse.

**Index strategy:** Critical indexes on `jobs`: `(user_id, created_at DESC)`, `(status, created_at)` for worker queue scanning, `(tenant_id, status)` for multi-tenant isolation queries. Partial indexes on `status IN ('PENDING', 'PROCESSING')` dramatically reduce index size for operational queries.

---

### 7.1.6 Redis

Redis serves job status cache, rate-limit counters, API key cache, and worker coordination channels.

**Cluster mode:** Redis Cluster with 3 primary shards and 3 replicas (6 nodes total) using hash slot distribution. Keys are designed with consistent prefixes to enable slot prediction: `job:status:`, `auth:apikey:`, `ratelimit:`, `workers:`.

**Memory limits:** Each Redis node is provisioned with 8 GiB RAM. Eviction policy is `allkeys-lru` for the cache cluster — if memory pressure occurs, LRU job status entries are evicted (the Job Manager falls back to PostgreSQL read replica). Rate-limit counters and API key entries use explicit TTLs and are protected from eviction by key prefix separation into a dedicated logical keyspace (or a separate Redis instance if budget allows).

**Persistence:** `appendonly yes` with `appendfsync everysec`. For job status cache, Redis is treated as a write-through cache — loss of Redis state degrades performance but does not cause data loss (PostgreSQL is authoritative).

---

### 7.1.7 RabbitMQ

RabbitMQ is the nervous system of the Worker Pool. Its availability and throughput directly determine whether jobs are processed or dropped.

**Clustering:** 3-node cluster (odd quorum). All conversion queues declared as **quorum queues** (not classic mirrored queues, which are deprecated in RabbitMQ 3.12+). Quorum queues replicate to a majority of cluster members and survive single-node failure without message loss.

**Quorum queue configuration per conversion queue:**
```
x-queue-type: quorum
x-quorum-initial-group-size: 3
x-delivery-limit: 3  (max redeliveries before dead-letter)
```

**Dead-letter exchange:** Messages that exhaust `x-delivery-limit` are routed to `dlx.conversions` exchange, bound to `dlq.conversions`. A separate DLQ consumer reads failed messages, updates job status to `FAILED` in PostgreSQL, and triggers webhook delivery.

**Partition handling:** RabbitMQ uses `pause_minority` partition handling mode. In a 3-node cluster, a network partition isolating 1 node causes that node to pause and stop accepting publishes/consumes. The majority partition continues serving traffic. This prevents split-brain at the cost of temporary capacity reduction.

**Message TTL:** Messages older than 3600 seconds (1 hour) in the queue are dead-lettered automatically. This prevents stale jobs from being processed after client timeouts.

---

### 7.1.8 Object Storage (S3/MinIO)

S3-compatible storage is horizontally scalable by nature. Key operational parameters:

**Request rate limits (AWS S3):** 3,500 PUT/POST/DELETE requests/second and 5,500 GET requests/second **per prefix**. At 1,000 conversions/second with 2 S3 operations per job (input upload + output upload), the aggregate request rate is 2,000/second. To stay within per-prefix limits, storage keys are prefixed with a hash partition: `{tenant_id_hash[0:2]}/{tenant_id}/{job_id}/{filename}`. With 256 possible prefixes, the effective limit is 256 × 3,500 = 896,000 PUT/second.

**Multipart upload threshold:** Files larger than 100 MiB use S3 multipart upload with 20 MiB part size (5 concurrent parts). Files under 100 MiB use single-part PUT. This threshold is configurable via the Job Manager's `MULTIPART_THRESHOLD_BYTES` environment variable.

**Signed URL TTL:** Input file pre-signed URLs expire in 900 seconds (15 minutes); output file download URLs expire in 3600 seconds (1 hour) for free tier and 86400 seconds (24 hours) for paid tiers.

---

## 7.2 Bottleneck Analysis

### At 100 req/s

**Bottleneck 1: Chromium worker capacity**
A single Chromium worker handles ~2 complex HTML→PDF conversions per minute on a 2-vCPU node. At 100 req/s with 30% being HTML→PDF, that's 30 Chromium jobs/second arriving vs. ~0.03 jobs/second capacity per worker — requiring 1,000 concurrent Chromium workers. In practice, most pages are not maximally complex; realistic throughput is 8–15 conversions/minute per worker for typical business documents. At 30 jobs/second inflow and 10 jobs/minute/worker (0.167 jobs/second/worker), you need ~180 Chromium workers at steady state. This is the dominant cost driver.
*Symptom:* Queue depth on `conversions.chromium` grows linearly. Job wait time exceeds 60 seconds.
*Fix:* Increase `MAX_WORKERS[chromium]`, ensure node pool has sufficient c5.2xlarge capacity. Consider WeasyPrint as a fallback for CSS-simple documents (WeasyPrint handles ~25 conversions/minute per worker).

**Bottleneck 2: PostgreSQL write amplification**
At 100 req/s, job lifecycle generates ~300 writes/second. PgBouncer with 80 server connections and a primary with 200 max_connections handles this comfortably. However, if retry logic amplifies writes (each retry = 3 additional writes), a 20% retry rate pushes effective writes to ~360/second. Still within limits, but spikes during failure cascades can cause connection pool exhaustion.
*Symptom:* Job Manager p95 latency spikes above 200ms. PgBouncer `wait_time` metric rises.
*Fix:* Increase PgBouncer pool size to 120 server connections. Add a second PgBouncer instance.

**Bottleneck 3: Redis rate-limit counter contention**
At 100 req/s with 50 active tenants, rate-limit keys receive ~2 increments/second each. Redis handles millions of ops/second — not a bottleneck at this scale. However, if a single tenant submits 80 req/s (80% of traffic), the single rate-limit key for that tenant becomes a hot key. Redis Cluster does not shard within a single key.
*Symptom:* Auth Service latency for that tenant spikes. Redis CPU on the owning shard node spikes.
*Fix:* Shard rate-limit counters across N sub-keys per tenant (`ratelimit:{tenant_id}:{slot}` where slot = second % N), summing on read.

---

### At 1,000 req/s

**Bottleneck 1: PostgreSQL primary write throughput**
At 1,000 req/s, job lifecycle writes reach ~3,000/second plus index maintenance. A `db.r6g.2xlarge` begins approaching its practical write ceiling (~4,000–5,000 simple writes/second). Write latency increases from < 5ms to 15–25ms, which cascades to Job Manager request latency.
*Symptom:* Job Manager p95 latency > 200ms. PgBouncer queue depth grows.
*Fix:* Upgrade to `db.r6g.4xlarge` (16 vCPU, 128 GiB). Implement write batching for usage_records (buffer 500ms of records, INSERT in bulk). Partition `jobs` table by month.

**Bottleneck 2: RabbitMQ publish throughput**
At 1,000 req/s, the Job Manager publishes 1,000 messages/second to RabbitMQ across 5 queues. A 3-node quorum queue cluster handles ~30,000–50,000 messages/second in publish throughput for small messages (< 4 KB). This is not saturated at 1,000/second. However, quorum queue replication adds ~2–5ms publish latency vs. classic queues. Ensure Job Manager uses `publisher confirms` with batching (confirm every 50 messages) to avoid per-message confirm latency accumulation.
*Symptom:* Job Manager `/submit` p99 latency exceeds 500ms.
*Fix:* Enable publisher confirm batching. Add a 4th RabbitMQ node to distribute quorum replication load.

**Bottleneck 3: Worker node autoscaling lag**
At 1,000 req/s with bursty arrival patterns, the 30-second scale-up trigger delay means the queue can accumulate 30,000 messages before new workers are provisioned, and new workers take 2–4 seconds to start consuming. Total burst absorption time: ~35 seconds. For SLA < 60 seconds, this is acceptable but leaves minimal margin.
*Symptom:* p95 job wait time approaches SLA ceiling during traffic spikes.
*Fix:* Reduce scale-up trigger to 15 seconds for Chromium and LibreOffice. Pre-scale based on predictive metrics (time-of-day scaling, webhook from upstream systems indicating incoming batch).

---

### At 10,000 req/s

**Bottleneck 1: PostgreSQL at write saturation**
At 10,000 req/s, job writes reach ~30,000/second. No single PostgreSQL instance handles this. The `jobs` table requires horizontal sharding by `tenant_id` with a Citus-managed distributed table or application-layer routing. Each shard runs on a separate PostgreSQL instance with its own PgBouncer.
*Symptom:* PostgreSQL replication lag > 10 seconds on replicas. Primary CPU at 100%. Writes begin queuing in PgBouncer.
*Fix:* Implement 8-shard Citus cluster, sharding `jobs` on `tenant_id`. Offload `usage_records` to ClickHouse with async writes via Kafka.

**Bottleneck 2: S3 request rate per prefix**
At 10,000 conversions/second with 2 S3 ops each, aggregate request rate is 20,000/second. With 256 prefixes, average is ~78 requests/second/prefix — well within the 3,500/prefix limit. However, if prefix distribution is skewed (large tenant with predictable tenant_id prefix), a subset of prefixes may approach limits.
*Symptom:* S3 returns `503 SlowDown` errors for specific tenants. Worker upload latency spikes.
*Fix:* Add randomized salt to storage key prefix computation. Implement exponential backoff with jitter on S3 `503` responses.

**Bottleneck 3: RabbitMQ quorum queue replication latency**
At high publish rates (>10,000 messages/second per queue), quorum queue replication across 3 nodes introduces measurable latency. The RabbitMQ cluster itself becomes a scaling concern.
*Symptom:* Publish confirm latency increases to 20–50ms. Consumer throughput decreases as flow control activates.
*Fix:* Shard RabbitMQ by engine type — separate 3-node clusters for Chromium/LibreOffice (low-throughput, expensive jobs) and Sharp/Pandoc (high-throughput, cheap jobs). Use stream queues (RabbitMQ Streams, available 3.9+) for Sharp image conversions, which supports much higher throughput than quorum queues.

---

## 7.3 Backpressure Handling

### Queue Depth Monitoring and Alerting

RabbitMQ queue depth is scraped every 15 seconds and published to Prometheus via `rabbitmq_exporter`. Alert thresholds:

| Alert Name | Condition | Severity | Action |
|---|---|---|---|
| `QueueDepthWarning` | messages_ready > 100 for 2 min | Warning | Page on-call, begin capacity check |
| `QueueDepthCritical` | messages_ready > 500 for 5 min | Critical | Auto-scale at maximum step, page engineering |
| `QueueDepthSLABreach` | messages_ready > 2000 | Critical | Enable backpressure at API layer |
| `QueueGrowing` | rate(messages_ready) > 50/min | Warning | Predictive scale-up trigger |

### API Layer Backpressure

When queue depth exceeds the `QueueDepthSLABreach` threshold (2,000 messages for Chromium, configurable per engine), the Job Manager activates backpressure mode for new job submissions:

1. **HTTP 429 response** with body:
```json
{
  "error": "rate_limited",
  "message": "System at capacity. Retry after indicated delay.",
  "retry_after_seconds": 45,
  "queue_position_estimate": 312
}
```

2. **Response headers:**
```
HTTP/1.1 429 Too Many Requests
Retry-After: 45
X-Queue-Position: 312
X-Queue-Depth: 847
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1704067245
```

The `X-Queue-Position` estimate is computed as: `queue_depth / active_workers / avg_job_duration_seconds`. This gives clients actionable retry timing rather than requiring exponential backoff guessing.

**Backpressure exemptions:** Enterprise tier API keys bypass backpressure (they submit to `conversions.priority` queue which has a separate, lower depth threshold). This is enforced in the Job Manager before the queue depth check.

### Priority Queues

Four priority levels map to RabbitMQ queues:

| Tier | Queue | Max Priority | Guarantees |
|---|---|---|---|
| Free | `conversions.{engine}` (default) | None | Best effort, subject to backpressure |
| Starter | `conversions.{engine}` | message priority=5 | Preferential within standard queue |
| Pro | `conversions.priority` | Dedicated queue | Not subject to standard backpressure |
| Enterprise | `conversions.priority` | Dedicated queue + reserved workers | Reserved capacity, SLA-backed |

Priority queue consumers are configured with `prefetch_count=1` and check the priority queue first, falling back to the standard queue after a 100ms poll timeout. This prevents priority queue starvation of the standard queue when priority volume is low.

### Fair Queuing (Tenant Isolation)

To prevent a single tenant from flooding the queue and starving others, the Job Manager enforces per-tenant submission limits at the application layer:

- Free tier: maximum 10 jobs in PENDING+PROCESSING state simultaneously per tenant.
- Starter: 50 concurrent jobs.
- Pro: 200 concurrent jobs.
- Enterprise: configurable (default 1,000).

The in-flight job count is maintained in Redis: `tenant:inflight:{tenant_id}` (INCR on submit, DECR on completion). If the count exceeds the tier limit, the Job Manager returns `429` with `X-Concurrent-Limit-Exceeded: true` **before** checking global queue depth — this is tenant-local backpressure, distinct from system-wide capacity limits.

Additionally, the RabbitMQ message includes `tenant_id` in the headers. Workers track per-tenant throughput and can apply local rate limiting if a single tenant is consuming a disproportionate share of processing time (relevant for Enterprise tenants with CPU-intensive documents).

---

## 7.4 Cost Model

Worker compute cost dominates DocForge infrastructure spend. The following estimates use AWS `c5.2xlarge` ($0.34/hour on-demand, $0.136/hour 1-year reserved) for workers.

### Key Conversion Duration Assumptions

| Engine | Avg Duration | Jobs/Worker-Hour |
|---|---|---|
| Chromium HTML→PDF | 45 seconds | 80 |
| LibreOffice DOCX→PDF | 30 seconds | 120 |
| Sharp image conversion | 0.8 seconds | 4,500 |
| Pandoc Markdown→PDF | 5 seconds | 720 |
| WeasyPrint HTML→PDF | 8 seconds | 450 |

Assuming a realistic workload mix: 40% HTML→PDF (Chromium), 30% DOCX→PDF (LibreOffice), 20% image (Sharp), 10% other.

### 10,000 Conversions/Month (~0.15 conversions/minute peak)

At this scale, the free/starter tier customer. Traffic is low enough that minimum worker counts handle everything.

| Component | Spec | Monthly Cost |
|---|---|---|
| API Gateway + Job Manager | 2× t3.small | $15 |
| Auth Service | 1× t3.small | $8 |
| Workers (Chromium min 2) | 2× c5.xlarge | $120 |
| Workers (LibreOffice min 1) | 1× c5.xlarge | $60 |
| Workers (Sharp min 2) | 2× t3.medium | $27 |
| PostgreSQL | db.t3.medium + 1 replica | $80 |
| RabbitMQ | 3-node t3.medium cluster | $90 |
| Redis | cache.t3.micro cluster | $25 |
| S3 Storage + Transfer | ~50 GiB stored, ~100 GiB egress | $15 |
| **Total** | | **~$440/month** |

Cost per conversion: ~$0.044

### 100,000 Conversions/Month (~2.3 conversions/minute sustained, 15/min peak)

| Component | Spec | Monthly Cost |
|---|---|---|
| API Gateway + Job Manager | 3× c5.large | $75 |
| Auth Service | 2× c5.large | $50 |
| Workers (Chromium, avg 4) | 4× c5.2xlarge | $980 |
| Workers (LibreOffice, avg 3) | 3× c5.2xlarge | $735 |
| Workers (Sharp, avg 2) | 2× c5.large | $120 |
| Workers (Pandoc/WeasyPrint) | 2× c5.large | $120 |
| PostgreSQL | db.r6g.large + 2 replicas | $380 |
| RabbitMQ | 3-node c5.large cluster | $225 |
| Redis | cache.r6g.large cluster (3 nodes) | $320 |
| S3 + Transfer | ~500 GiB stored, ~1 TiB egress | $110 |
| **Total** | | **~$3,115/month** |

Cost per conversion: ~$0.031. Worker cost is $1,955/$3,115 = **63% of total spend**.

### 1,000,000 Conversions/Month (~23 conversions/minute sustained, 150/min peak)

| Component | Spec | Monthly Cost |
|---|---|---|
| API Gateway + Job Manager | 6× c5.xlarge | $450 |
| Auth Service | 3× c5.xlarge | $225 |
| Workers (Chromium, avg 30) | 30× c5.2xlarge (reserved) | $2,927 |
| Workers (LibreOffice, avg 20) | 20× c5.2xlarge (reserved) | $1,951 |
| Workers (Sharp, avg 8) | 8× c5.xlarge (reserved) | $390 |
| Workers (Pandoc/WeasyPrint, avg 5) | 5× c5.xlarge (reserved) | $244 |
| PostgreSQL | Citus 4-node + 4 replicas | $2,800 |
| RabbitMQ | 3-node c5.2xlarge cluster | $990 |
| Redis | cache.r6g.xlarge cluster (6 nodes) | $1,440 |
| S3 + Transfer | ~5 TiB stored, ~10 TiB egress | $980 |
| CloudFront CDN | 10 TiB transfer | $850 |
| **Total** | | **~$13,247/month** |

Cost per conversion: ~$0.013. Worker cost is $5,512/$13,247 = **42% of total** (database and storage grow proportionally at this scale). Reserved instance pricing for workers saves approximately 60% vs on-demand.

---

## 7.5 Scaling Topology Diagrams

### Scale Point 1: Startup (≤ 10K conversions/month)

```
[Clients] → [NLB] → [API Gateway × 2]
                          ↓
               [Auth Service × 1] ←→ [Redis Single Node]
                          ↓
              [Job Manager × 2] ←→ [PostgreSQL Primary]
                          ↓
            [RabbitMQ 3-node Cluster]
           /          |          \
  [Chromium ×2]  [LibreOffice×1]  [Sharp×2]
           \          |          /
            [S3 Bucket (single region)]
```

### Scale Point 2: Growth (≤ 1M conversions/month)

```
[Clients] → [Route53/NLB] → [API Gateway × 4 (AZ-spread)]
                                      ↓
                    [Auth Service × 3] ←→ [Redis Cluster 3-node]
                                      ↓
                    [Job Manager × 4] ←→ [PgBouncer × 2]
                                      ↓               ↓
                              [PostgreSQL Primary] [Read Replica × 2]
                                      ↓
                         [RabbitMQ Quorum Cluster × 3]
              ┌──────────┬──────────┬──────────┬──────────┐
     [Chromium×15]  [LibreOffice×10]  [Sharp×6]  [Pandoc×4]
              └──────────┴──────────┴──────────┴──────────┘
                                      ↓
                          [S3 Multi-prefix] → [CloudFront]
                                      ↓
                         [Webhook Service × 2]
```

### Scale Point 3: Enterprise (≤ 10M conversions/month)

```
[Clients] → [Global LB (Anycast)] → [Multi-region API Gateway]
                                              ↓
                   [Auth Service × 10 (multi-AZ)] ←→ [Redis Cluster 6-node]
                                              ↓
                   [Job Manager × 12 (multi-AZ)] ←→ [PgBouncer Pool × 4]
                                              ↓               ↓
                              [Citus Coordinator] → [Citus Workers × 8]
                                   (+ Read Replicas per shard)
                                              ↓
                   [RabbitMQ Cluster A]   [RabbitMQ Cluster B]
                   (Chromium/LibreOffice)  (Sharp/Pandoc/WeasyPrint)
         ┌──────────────────┐              ┌────────────────────┐
  [Chromium×80]  [LibreOffice×60]   [Sharp×40]  [Pandoc×20]
         └──────────────────┘              └────────────────────┘
                                              ↓
                    [S3 Multi-region] → [CloudFront Global PoPs]
                                              ↓
                    [Webhook Service × 6] → [Kafka (retry buffer)]
                    [Analytics Pipeline] → [ClickHouse]
```

---

## 7.6 Scaling Runbook Summary

For operational reference, the following table consolidates scaling decisions:

| Signal | Source | Action | Owner |
|---|---|---|---|
| `conversions.chromium` messages_ready > 5 for 30s | RabbitMQ metrics | Scale up Chromium workers +3 | KEDA autoscaler |
| `conversions.chromium` messages_ready == 0 for 5min | RabbitMQ metrics | Scale down Chromium workers -2 (min: 2) | KEDA autoscaler |
| Job Manager p95 latency > 200ms for 60s | APM | Scale up Job Manager +1, alert if DB latency is source | HPA + PagerDuty |
| PostgreSQL replication lag > 5s | DB metrics | Fail reads to primary, alert DBA | Automated failover |
| Redis memory > 70% | Redis metrics | Alert, evaluate eviction pattern, add shard | PagerDuty |
| RabbitMQ node unreachable | Cluster health | Quorum maintains, alert for node replacement | PagerDuty + Runbook |
| Global queue depth SLA breach | Job Manager | Enable API-layer 429 backpressure | Job Manager circuit breaker |

This runbook is the operational interface to the scaling model. Autoscalers handle routine capacity adjustment; human operators intervene on the signals that indicate structural limits are being approached.

---

<a id="section-8"></a>

# Section 8: Deployment Diagram

## 8.1 High-Level Network Zone Architecture

DocForge is deployed across five distinct network zones, each with explicit ingress and egress rules. The zones follow a defense-in-depth model: traffic flows inward through progressively more restricted layers, and no zone has unrestricted lateral communication with any other.

```
╔══════════════════════════════════════════════════════════════════════════════════╗
║                          PUBLIC INTERNET                                        ║
║  API Clients (curl, SDKs)    Browser Users    Webhook Receivers    CDN Origin   ║
╚══════════════════════╤═══════════════════╤═════════════════════════╤═════════════╝
                       │ HTTPS :443        │ HTTPS :443              │ HTTPS :443
                       ▼                   ▼                         ▼
╔══════════════════════════════════════════════════════════════════════════════════╗
║                          DMZ / EDGE ZONE                                        ║
║  ┌─────────────────────────┐    ┌──────────────────────────────────────────┐   ║
║  │   CloudFront / CDN      │    │          AWS ALB / Traefik Ingress        │   ║
║  │   - TLS termination     │    │   - TLS termination (ACM/cert-manager)   │   ║
║  │   - File serving        │    │   - WAF rules (AWS WAF / ModSecurity)    │   ║
║  │   - Signed URL verify   │    │   - DDoS protection                      │   ║
║  │   - Cache-Control hdrs  │    │   - Path-based routing                   │   ║
║  │   Ports: 443 (HTTPS)    │    │   Ports: 80 (redirect), 443 (HTTPS)      │   ║
║  └─────────────────────────┘    └────────────────────┬─────────────────────┘   ║
║                                                      │                          ║
║                    Subnet CIDR: 10.0.0.0/24          │ HTTP :8080 (plain TLS)  ║
╚══════════════════════════════════════════════════════╪═════════════════════════╝
                                                       │
╔══════════════════════════════════════════════════════╪═════════════════════════╗
║                    APPLICATION ZONE                  │                          ║
║                    Subnet CIDR: 10.0.1.0/24          │                          ║
║  ┌───────────────────────┐   ┌──────────────────┐   ┌──────────────────────┐  ║
║  │   API Gateway (Kong)  │◄──│   Auth Service   │   │  Job Manager Service │  ║
║  │   Port: 8000 (proxy)  │   │   Port: 8081     │   │  Port: 8082          │  ║
║  │   Port: 8001 (admin)  │   │   Port: 8444(TLS)│   │  Port: 8083 (health) │  ║
║  │   Replicas: 3-10      │   │   Replicas: 2-4  │   │  Replicas: 2-6       │  ║
║  └───────────────────────┘   └──────────────────┘   └──────────────────────┘  ║
║           │                                                    │                ║
║           │                   ┌──────────────────┐            │                ║
║           │                   │  Webhook Service  │            │                ║
║           │                   │  Port: 8084       │            │                ║
║           │                   │  Replicas: 2-4    │            │                ║
║           │                   └──────────────────┘            │                ║
╚═══════════╪═══════════════════════════════════════════════════╪════════════════╝
            │ (to data zone only on allowed ports)              │
╔═══════════╪═══════════════════════════════════════════════════╪════════════════╗
║                    DATA ZONE                                  │                ║
║                    Subnet CIDR: 10.0.2.0/24                   │                ║
║  ┌──────────────────┐  ┌──────────────┐  ┌─────────────────┐ │                ║
║  │  PostgreSQL       │  │  RabbitMQ    │  │  Redis Cluster  │ │                ║
║  │  Primary :5432    │  │  AMQP :5672  │  │  Port: 6379     │ │                ║
║  │  Replica1 :5432   │  │  MGMT :15672 │  │  Sentinel :26379│ │                ║
║  │  Replica2 :5432   │  │  AMQPS:5671  │  │  Replicas: 3    │ │                ║
║  │  StatefulSet      │  │  Cluster: 3  │  │  StatefulSet    │ │                ║
║  └──────────────────┘  └──────┬───────┘  └─────────────────┘ │                ║
║                               │ AMQPS :5671                   │                ║
╚═══════════════════════════════╪═══════════════════════════════╪════════════════╝
                                │                               │ (enqueue jobs)
╔═══════════════════════════════╪═══════════════════════════════╪════════════════╗
║                    WORKER ZONE                                │                ║
║                    Subnet CIDR: 10.0.3.0/24                  │                ║
║  ┌───────────────────────────────────────────────────────────┘                ║
║  │                                                                             ║
║  │  ┌──────────────────────┐  ┌──────────────────────┐                        ║
║  │  │  Chromium Workers    │  │  LibreOffice Workers  │                        ║
║  │  │  Port: 9090 (health) │  │  Port: 9091 (health)  │                        ║
║  │  │  No inbound traffic  │  │  No inbound traffic   │                        ║
║  │  │  Replicas: 2-20      │  │  Replicas: 2-10       │                        ║
║  │  └──────────────────────┘  └──────────────────────┘                        ║
║  │  ┌──────────────────────┐  ┌──────────────────────┐                        ║
║  │  │  Sharp/libvips       │  │  Pandoc Workers       │                        ║
║  │  │  Port: 9092 (health) │  │  Port: 9093 (health)  │                        ║
║  │  │  Replicas: 2-8       │  │  Replicas: 2-6        │                        ║
║  │  └──────────────────────┘  └──────────────────────┘                        ║
║  │                                                                             ║
║  │  Egress ONLY to: S3 :443, RabbitMQ :5671, Job Manager :8082                ║
║  │  NO egress to public internet (seccomp + network policy)                   ║
╚══╧═════════════════════════════════════════════════════════════════════════════╝
```

## 8.2 Kubernetes Namespace Organization

DocForge uses four Kubernetes namespaces with hard network isolation between them:

```
Kubernetes Cluster
├── docforge-api          # API Gateway, Auth, Job Manager, Webhook Service
├── docforge-workers      # All converter worker Deployments
├── docforge-data         # PostgreSQL, RabbitMQ, Redis StatefulSets
└── docforge-observability # Prometheus, Grafana, Loki, Jaeger
```

**Namespace-level resource quotas:**

```yaml
# docforge-api namespace quota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: api-quota
  namespace: docforge-api
spec:
  hard:
    requests.cpu: "16"
    requests.memory: 32Gi
    limits.cpu: "32"
    limits.memory: 64Gi
    count/pods: "50"
    count/services: "20"

---
# docforge-workers namespace quota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: worker-quota
  namespace: docforge-workers
spec:
  hard:
    requests.cpu: "80"
    requests.memory: 160Gi
    limits.cpu: "160"
    limits.memory: 320Gi
    count/pods: "200"
```

## 8.3 Kubernetes Deployment Specifications

### 8.3.1 API Gateway (Kong)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: docforge-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
        version: "3.4"
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8001"
    spec:
      serviceAccountName: api-gateway-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: kong
        image: kong:3.4-alpine
        ports:
        - containerPort: 8000   # HTTP proxy
        - containerPort: 8443   # HTTPS proxy
        - containerPort: 8001   # Admin API (internal only)
        resources:
          requests:
            cpu: "500m"
            memory: 512Mi
          limits:
            cpu: "2000m"
            memory: 2Gi
        readinessProbe:
          httpGet:
            path: /status
            port: 8001
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /status
            port: 8001
          initialDelaySeconds: 30
          periodSeconds: 10
        env:
        - name: KONG_DATABASE
          value: "postgres"
        - name: KONG_PG_HOST
          valueFrom:
            secretKeyRef:
              name: kong-db-secret
              key: host
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: false  # Kong writes to /tmp
          capabilities:
            drop: ["ALL"]
      - name: envoy-sidecar          # Istio sidecar (if service mesh enabled)
        image: envoyproxy/envoy:v1.28
        # Injected automatically by Istio if using service mesh
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway-hpa
  namespace: docforge-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-gateway
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 65
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 75
```

### 8.3.2 Job Manager Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: job-manager
  namespace: docforge-api
spec:
  replicas: 2
  template:
    spec:
      serviceAccountName: job-manager-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
      containers:
      - name: job-manager
        image: docforge/job-manager:1.0.0
        ports:
        - containerPort: 8082
        - containerPort: 8083   # health/metrics
        resources:
          requests:
            cpu: "250m"
            memory: 256Mi
          limits:
            cpu: "1000m"
            memory: 1Gi
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: postgres-credentials
              key: connection-string
        - name: RABBITMQ_URL
          valueFrom:
            secretKeyRef:
              name: rabbitmq-credentials
              key: amqps-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-credentials
              key: url
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: ["ALL"]
        volumeMounts:
        - name: tmp
          mountPath: /tmp
      volumes:
      - name: tmp
        emptyDir: {}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: job-manager-hpa
  namespace: docforge-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: job-manager
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### 8.3.3 Worker Pool Deployments

Each converter engine runs in its own Deployment within `docforge-workers`. Workers scale independently based on per-queue depth using KEDA (Kubernetes Event-Driven Autoscaling).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chromium-worker
  namespace: docforge-workers
spec:
  replicas: 3
  template:
    metadata:
      labels:
        app: chromium-worker
        worker-type: chromium
    spec:
      serviceAccountName: worker-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 2000
        fsGroup: 2000
        seccompProfile:
          type: Localhost
          localhostProfile: profiles/docforge-worker.json
      containers:
      - name: chromium-worker
        image: docforge/chromium-worker:1.0.0
        ports:
        - containerPort: 9090   # health check only
        resources:
          requests:
            cpu: "1000m"
            memory: 2Gi
          limits:
            cpu: "2000m"
            memory: 4Gi
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: ["ALL"]
            add: ["SYS_ADMIN"]  # required for Chromium sandbox; consider --no-sandbox alternative
        volumeMounts:
        - name: tmp-workspace
          mountPath: /tmp/workspace
        - name: chromium-cache
          mountPath: /tmp/chromium-cache
        env:
        - name: RABBITMQ_QUEUE
          value: "conversions.html_pdf"
        - name: MAX_CONCURRENT_JOBS
          value: "2"
        - name: JOB_TIMEOUT_SECONDS
          value: "120"
        - name: WORKER_ID
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        livenessProbe:
          httpGet:
            path: /health
            port: 9090
          initialDelaySeconds: 15
          periodSeconds: 30
          timeoutSeconds: 5
      volumes:
      - name: tmp-workspace
        emptyDir:
          medium: Memory
          sizeLimit: 2Gi
      - name: chromium-cache
        emptyDir:
          sizeLimit: 500Mi
      nodeSelector:
        docforge.io/node-type: worker-compute
      tolerations:
      - key: "docforge.io/worker-only"
        operator: Equal
        value: "true"
        effect: NoSchedule
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: chromium-worker-scaler
  namespace: docforge-workers
spec:
  scaleTargetRef:
    name: chromium-worker
  minReplicaCount: 2
  maxReplicaCount: 20
  cooldownPeriod: 60
  triggers:
  - type: rabbitmq
    metadata:
      protocol: amqp
      queueName: conversions.html_pdf
      mode: QueueLength
      value: "5"           # scale up when >5 messages per replica
      host: RABBITMQ_URL
```

### 8.3.4 PostgreSQL StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: docforge-data
spec:
  serviceName: postgres-headless
  replicas: 3   # 1 primary + 2 read replicas via Patroni
  selector:
    matchLabels:
      app: postgres
  template:
    spec:
      serviceAccountName: postgres-sa
      securityContext:
        runAsUser: 999
        fsGroup: 999
      containers:
      - name: postgres
        image: postgres:15.4-alpine
        ports:
        - containerPort: 5432
        resources:
          requests:
            cpu: "1000m"
            memory: 4Gi
          limits:
            cpu: "4000m"
            memory: 16Gi
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        - name: postgres-config
          mountPath: /etc/postgresql
      - name: patroni        # HA coordination sidecar
        image: patroni:3.1
        resources:
          requests:
            cpu: "100m"
            memory: 128Mi
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3-encrypted
      resources:
        requests:
          storage: 500Gi
```

### 8.3.5 RabbitMQ StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: rabbitmq
  namespace: docforge-data
spec:
  serviceName: rabbitmq-headless
  replicas: 3
  template:
    spec:
      containers:
      - name: rabbitmq
        image: rabbitmq:3.12-management-alpine
        ports:
        - containerPort: 5672    # AMQP
        - containerPort: 5671    # AMQPS
        - containerPort: 15672   # Management UI
        - containerPort: 25672   # Clustering
        resources:
          requests:
            cpu: "500m"
            memory: 2Gi
          limits:
            cpu: "2000m"
            memory: 8Gi
  volumeClaimTemplates:
  - metadata:
      name: rabbitmq-data
    spec:
      storageClassName: gp3-encrypted
      resources:
        requests:
          storage: 100Gi
```

### 8.3.6 Log Collector DaemonSet

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: docforge-observability
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    spec:
      serviceAccountName: fluent-bit-sa
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        effect: NoSchedule
      containers:
      - name: fluent-bit
        image: fluent/fluent-bit:2.1
        resources:
          requests:
            cpu: "50m"
            memory: 64Mi
          limits:
            cpu: "200m"
            memory: 256Mi
        volumeMounts:
        - name: varlog
          mountPath: /var/log
          readOnly: true
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

## 8.4 Ingress Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: docforge-ingress
  namespace: docforge-api
  annotations:
    kubernetes.io/ingress.class: "traefik"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    traefik.ingress.kubernetes.io/router.middlewares: >
      docforge-api-ratelimit@kubernetescrd,
      docforge-api-headers@kubernetescrd
spec:
  tls:
  - hosts:
    - api.docforge.io
    - dashboard.docforge.io
    secretName: docforge-tls-cert
  rules:
  - host: api.docforge.io
    http:
      paths:
      - path: /v1/convert
        pathType: Prefix
        backend:
          service:
            name: api-gateway
            port:
              number: 8000
      - path: /v1/jobs
        pathType: Prefix
        backend:
          service:
            name: api-gateway
            port:
              number: 8000
      - path: /v1/auth
        pathType: Prefix
        backend:
          service:
            name: auth-service
            port:
              number: 8081
  - host: dashboard.docforge.io
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: dashboard-ui
            port:
              number: 3000
```

## 8.5 Network Policies

The default posture is **deny-all** at the namespace level. All allowed communication paths are explicitly declared.

```yaml
# Default deny-all for docforge-workers
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: docforge-workers
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress

---
# Workers: allow egress to RabbitMQ on AMQPS only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: workers-to-rabbitmq
  namespace: docforge-workers
spec:
  podSelector:
    matchLabels:
      role: converter-worker
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: docforge-data
      podSelector:
        matchLabels:
          app: rabbitmq
    ports:
    - protocol: TCP
      port: 5671   # AMQPS only, not plain AMQP

---
# Workers: allow egress to S3 (VPC endpoint or internet egress NAT)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: workers-to-s3
  namespace: docforge-workers
spec:
  podSelector:
    matchLabels:
      role: converter-worker
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.4.0/24    # VPC endpoint for S3
    ports:
    - protocol: TCP
      port: 443

---
# API zone: allow ingress from edge only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-ingress-from-edge
  namespace: docforge-api
spec:
  podSelector:
    matchLabels:
      app: api-gateway
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          zone: edge
    ports:
    - protocol: TCP
      port: 8000
    - protocol: TCP
      port: 8443

---
# Data zone: allow ingress from API zone to Postgres
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-from-api
  namespace: docforge-data
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: docforge-api
    ports:
    - protocol: TCP
      port: 5432
```

## 8.6 Service Mesh and mTLS

DocForge uses Istio as the service mesh for automatic mTLS between all in-cluster services. Istio sidecar injection is enabled at the namespace level:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: docforge-api
  labels:
    istio-injection: enabled
---
apiVersion: v1
kind: Namespace
metadata:
  name: docforge-workers
  labels:
    istio-injection: enabled
```

A `PeerAuthentication` policy enforces strict mTLS within each namespace:

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: strict-mtls
  namespace: docforge-api
spec:
  mtls:
    mode: STRICT
```

This eliminates the need to manually configure TLS certificates for service-to-service calls. Envoy sidecar proxies handle certificate rotation automatically via Istio's cert-manager integration, with certificates rotated every 24 hours and backed by an intermediate CA issued from HashiCorp Vault.

## 8.7 Pod Security and RBAC

### Pod Security Standards

```yaml
# docforge-workers namespace enforces restricted pod security
apiVersion: v1
kind: Namespace
metadata:
  name: docforge-workers
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### Service Account RBAC (Workers)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: worker-sa
  namespace: docforge-workers
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/docforge-worker-role
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: worker-role
  namespace: docforge-workers
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get"]              # Read converter config only
- apiGroups: [""]
  resources: ["secrets"]
  verbs: []                   # No secret access from worker pods
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: worker-rb
  namespace: docforge-workers
subjects:
- kind: ServiceAccount
  name: worker-sa
roleRef:
  kind: Role
  name: worker-role
  apiGroup: rbac.authorization.k8s.io
```

### Secrets Management Strategy

- **Database credentials**: Rotated every 30 days via AWS Secrets Manager + external-secrets-operator sync to Kubernetes Secrets.
- **RabbitMQ credentials**: Rotated every 30 days; vhost-scoped per service account.
- **S3 credentials**: Workers use IRSA (IAM Roles for Service Accounts); no static credentials in pods.
- **API keys**: Stored hashed in PostgreSQL; never in Kubernetes Secrets.
- **TLS certificates**: cert-manager with Let's Encrypt (public-facing), Istio CA for in-cluster mTLS.

## 8.8 DNS and Service Discovery

All services communicate via Kubernetes DNS. Service naming follows the pattern `<service>.<namespace>.svc.cluster.local`:

```
api-gateway.docforge-api.svc.cluster.local:8000
auth-service.docforge-api.svc.cluster.local:8081
job-manager.docforge-api.svc.cluster.local:8082
webhook-service.docforge-api.svc.cluster.local:8084

postgres-primary.docforge-data.svc.cluster.local:5432
postgres-replica.docforge-data.svc.cluster.local:5432
rabbitmq.docforge-data.svc.cluster.local:5671
redis.docforge-data.svc.cluster.local:6379

chromium-worker.docforge-workers.svc.cluster.local:9090  # health only
```

External DNS (`external-dns` operator) automatically manages Route53 records for `api.docforge.io` and `dashboard.docforge.io` based on Ingress annotations. No manual DNS record management required.

RabbitMQ node discovery for clustering uses the headless service:
```
rabbitmq-headless.docforge-data.svc.cluster.local
# Individual nodes: rabbitmq-0.rabbitmq-headless, rabbitmq-1.rabbitmq-headless, ...
```

## 8.9 Environment Topology

### Development (Docker Compose)

Development runs the entire stack locally with docker-compose. No HA, minimal resources, plain HTTP between services.

```yaml
# docker-compose.yml (abbreviated)
services:
  api-gateway:
    image: docforge/api-gateway:dev
    ports: ["8000:8000", "8001:8001"]
    depends_on: [postgres, rabbitmq, redis]

  job-manager:
    image: docforge/job-manager:dev
    ports: ["8082:8082"]
    environment:
      DATABASE_URL: postgres://docforge:devpass@postgres:5432/docforge
      RABBITMQ_URL: amqp://guest:guest@rabbitmq:5672
      REDIS_URL: redis://redis:6379

  chromium-worker:
    image: docforge/chromium-worker:dev
    environment:
      MAX_CONCURRENT_JOBS: "1"
      JOB_TIMEOUT_SECONDS: "60"
    deploy:
      replicas: 1

  postgres:
    image: postgres:15.4-alpine
    ports: ["5432:5432"]
    volumes: ["postgres-data:/var/lib/postgresql/data"]

  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    ports: ["5672:5672", "15672:15672"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  minio:
    image: minio/minio:latest
    ports: ["9000:9000", "9001:9001"]
    command: server /data --console-address :9001
```

Key differences from production: no TLS, no service mesh, single replicas, Minio replaces S3, all ports exposed on localhost, plain AMQP instead of AMQPS.

### Staging (Kubernetes, 1/10th Scale)

Staging mirrors production namespace topology but reduces replicas, storage sizes, and instance types. Staging runs on a separate EKS cluster in a different AWS account with production-equivalent security controls.

| Component | Production | Staging |
|---|---|---|
| API Gateway replicas | 3–10 | 1–2 |
| Job Manager replicas | 2–6 | 1–2 |
| Chromium Workers | 2–20 | 1–4 |
| PostgreSQL | 3-node Patroni HA | 1 primary + 1 replica |
| RabbitMQ | 3-node cluster | 1 node |
| Redis | 3-node sentinel | 1 node |
| Postgres storage | 500Gi | 50Gi |
| Node instance type | m6i.2xlarge | m6i.large |

Staging uses real AWS services (RDS Aurora instead of self-managed Postgres is acceptable), real S3, and real Let's Encrypt certificates for `api.staging.docforge.io`. Load testing runs against staging before every production release. TLS and mTLS are fully enabled in staging.

### Production (Full HA)

Production runs across 3 AWS Availability Zones within a single region (primary: us-east-1). Node groups are split by workload type:

```
Node Groups:
  api-nodes:     m6i.xlarge  × 3 (one per AZ), autoscaling 3–12
  data-nodes:    r6i.2xlarge × 3 (one per AZ), no autoscaling (StatefulSets)
  worker-nodes:  c6i.2xlarge × 6 (two per AZ), autoscaling 6–60
  infra-nodes:   m6i.large   × 3 (observability, cert-manager, external-dns)
```

Worker nodes are tainted with `docforge.io/worker-only=true:NoSchedule` to prevent API or data pods from landing there. Data nodes are tainted with `docforge.io/data-only=true:NoSchedule`.

Multi-region failover for production is documented separately in the Disaster Recovery runbook (Section 11). The active region runs all write traffic; a passive region in us-west-2 receives PostgreSQL streaming replication and RabbitMQ federation for read-only job status queries and failover within a 15-minute RPO.

## 8.10 ConfigMaps and Environment Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: job-manager-config
  namespace: docforge-api
data:
  MAX_JOB_SIZE_BYTES: "52428800"        # 50MB
  JOB_RETENTION_HOURS: "72"
  MAX_RETRY_COUNT: "3"
  RETRY_BACKOFF_BASE_SECONDS: "30"
  WEBHOOK_TIMEOUT_SECONDS: "10"
  QUEUE_PRIORITY_HIGH: "conversions.priority.high"
  QUEUE_PRIORITY_NORMAL: "conversions.priority.normal"
  SUPPORTED_INPUT_FORMATS: "html,docx,xlsx,md,png,jpg,webp"
  CHROMIUM_WORKER_QUEUE: "conversions.html_pdf"
  LIBREOFFICE_WORKER_QUEUE: "conversions.office_pdf"
  IMAGE_WORKER_QUEUE: "conversions.image"
  PANDOC_WORKER_QUEUE: "conversions.markdown_pdf"
```

All environment-specific values (hostnames, ports, feature flags) live in ConfigMaps. All credentials live in Kubernetes Secrets backed by AWS Secrets Manager. Secrets are never committed to Git; the `external-secrets-operator` reconciles them from Secrets Manager on a 30-second sync interval.

## 8.11 PersistentVolumeClaims

```yaml
# PostgreSQL PVC (per StatefulSet replica)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data-postgres-0
  namespace: docforge-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: gp3-encrypted     # EBS gp3, encrypted at rest
  resources:
    requests:
      storage: 500Gi

# RabbitMQ PVC
# Defined inline in StatefulSet volumeClaimTemplates
# storageClassName: gp3-encrypted, 100Gi per node

# Redis AOF persistence PVC
# storageClassName: gp3-encrypted, 20Gi per node
```

All EBS volumes use the `gp3-encrypted` StorageClass, which encrypts at rest using AWS KMS with a customer-managed key. Volume snapshots are taken daily via `VolumeSnapshotContent` resources and retained for 30 days.

## 8.12 Firewall Rules Summary

```
╔══════════════════════════════════════════════════════════════╗
║              FIREWALL RULE MATRIX                            ║
╠══════════════╦══════════╦════════════════════════════════════╣
║ Source Zone  ║ Dest Zone║ Allowed Ports / Protocols          ║
╠══════════════╬══════════╬════════════════════════════════════╣
║ Internet     ║ Edge     ║ TCP 443 (HTTPS), TCP 80 (redirect) ║
║ Edge         ║ App      ║ TCP 8000, 8443 (to Kong)           ║
║ App          ║ Data     ║ TCP 5432 (PG), 5671 (AMQPS),       ║
║              ║          ║ TCP 6379 (Redis)                   ║
║ App          ║ Workers  ║ DENIED (workers are egress-only)   ║
║ Workers      ║ Data     ║ TCP 5671 (AMQPS only)              ║
║ Workers      ║ S3 EP    ║ TCP 443 (VPC endpoint)             ║
║ Workers      ║ App      ║ TCP 8082 (job status callback)     ║
║ Observability║ All      ║ TCP 9090 (Prometheus scrape)       ║
║ Any          ║ Internet ║ DENIED (egress NAT gateway only    ║
║              ║          ║ for workers→S3 if no VPC EP)       ║
╚══════════════╩══════════╩════════════════════════════════════╝
```

Security groups at the AWS VPC level mirror the Kubernetes NetworkPolicies as a second enforcement layer. Both must be updated together when any new service communication path is added.

---

<a id="section-9"></a>

# Section 9: Observability & Tracing Flow

Observability is not a feature bolted on after the fact—it is the operational foundation that makes DocForge debuggable, scalable, and reliable in production. This section defines the complete observability stack: structured logging with aggregation pipelines, Prometheus metrics per service with alerting rules, and distributed tracing via OpenTelemetry across HTTP and AMQP boundaries. Every component described here should be treated as a hard requirement for any production deployment.

---

## 9.1 Logging Architecture

### 9.1.1 Log Format Standard

All DocForge services emit logs in structured JSON. No plaintext log lines. Every log record must conform to the following schema:

```json
{
  "timestamp": "2024-03-15T14:23:07.841Z",
  "level": "INFO",
  "service": "job-manager",
  "version": "2.4.1",
  "environment": "production",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "job_id": "job_01HN8KPQRS7TVWXY",
  "tenant_id": "ten_acmecorp",
  "user_id": "usr_7f3a9b2c",
  "request_id": "req_4bf92f35",
  "message": "Job enqueued to conversion queue",
  "metadata": {
    "queue": "conversions.high_priority",
    "input_format": "docx",
    "output_format": "pdf",
    "file_size_bytes": 2457600,
    "priority": 8,
    "publish_duration_ms": 3
  }
}
```

Mandatory fields on every record: `timestamp`, `level`, `service`, `version`, `environment`, `trace_id`, `message`. Optional fields are populated when context is available: `job_id`, `tenant_id`, `user_id`, `span_id`, `request_id`. The `metadata` object is a free-form map for service-specific context—it must never contain file contents, raw API keys, JWT payloads, or user-supplied filenames without sanitization.

Timestamps are always UTC ISO-8601 with millisecond precision. Log levels follow standard severity ordering: DEBUG < INFO < WARN < ERROR. Production deployments default to INFO level, with DEBUG enabled per-service via environment variable `LOG_LEVEL=debug` without restart (achieved via signal-based reload or a runtime config endpoint).

### 9.1.2 What Each Service Logs

**API Gateway (Kong/Traefik plugin layer)**
- INFO: Incoming request received (method, path, tenant_id extracted from API key, response status, duration_ms)
- INFO: Rate limit check passed (remaining quota, window reset)
- WARN: Rate limit approaching threshold (>80% consumed in current window)
- WARN: Invalid API key format detected (key prefix logged, never the key itself)
- ERROR: Authentication failure (reason: expired, revoked, invalid signature)
- ERROR: Upstream service unreachable (which upstream, timeout value, retry attempt number)

**Auth Service**
- DEBUG: JWT validation steps (header parsing, signature verification, claims extraction — no claim values that contain PII)
- INFO: API key validated successfully (key_id only, not the secret)
- INFO: OAuth2 token exchange completed (provider, scopes granted)
- WARN: Token expiring within 5 minutes (for refresh reminder logic)
- ERROR: Token validation failed (reason code, not the token itself)
- ERROR: RBAC policy denied access (resource, action, principal)

**Job Manager Service**
- INFO: Job record created (job_id, tenant_id, input_format, output_format, file_size_bytes, priority)
- INFO: Job status transition (job_id, from_status, to_status, duration in state)
- INFO: Job enqueued to RabbitMQ (job_id, queue_name, publish_duration_ms)
- INFO: Webhook delivery scheduled (job_id, webhook_url domain only, event_type)
- WARN: Job retry scheduled (job_id, retry_count, next_attempt_at, failure_reason)
- WARN: Job exceeded max retries, moving to permanent failure (job_id, all retry reasons)
- ERROR: Queue publish failed (job_id, error, fallback action taken)
- ERROR: Database write failed (operation, error class, retry behavior)

**Worker Pool**
- INFO: Job dequeued from queue (job_id, queue, consumer_tag, message_age_ms)
- INFO: File downloaded from storage (job_id, storage_key, file_size_bytes, duration_ms)
- INFO: Conversion started (job_id, engine, input_format, output_format)
- INFO: Conversion completed (job_id, engine, duration_ms, output_size_bytes)
- INFO: Output uploaded to storage (job_id, output_storage_key, duration_ms)
- DEBUG: Engine subprocess launched (job_id, engine binary path, argument list — sanitized)
- DEBUG: Engine stdout/stderr tee (first 2KB only, truncated, no user document content)
- WARN: Conversion took >30s (job_id, engine, elapsed_ms)
- WARN: Engine memory usage >80% of limit (job_id, current_bytes, limit_bytes)
- ERROR: Conversion failed (job_id, engine, exit_code, stderr excerpt, duration_ms)
- ERROR: Storage upload failed after retries (job_id, error, retry_count)

**Webhook Service**
- INFO: Webhook delivery attempt (job_id, destination domain, attempt_number, http_status, duration_ms)
- WARN: Webhook delivery failed, scheduling retry (job_id, attempt, next_retry_at, failure_reason)
- ERROR: Webhook permanently failed after all retries (job_id, total_attempts, final_error)

### 9.1.3 PII Scrubbing Rules

The following are **never** logged under any circumstance:

1. API key secrets (only `key_id` or key prefix like `dk_live_****` is logged)
2. JWT token strings (log `token_id` from the `jti` claim only)
3. File contents (never read document bytes into log statements)
4. User-provided filenames (replace with storage keys, which are UUID-based)
5. OAuth2 access tokens or refresh tokens
6. Webhook destination URLs beyond the domain (strip path and query params)
7. User email addresses (log `user_id` only)
8. IP addresses in ERROR-level logs going to long-term cold storage (mask last octet)

Log scrubbing is enforced at the logging library level using a custom serializer that pattern-matches against a blocklist of field names (`password`, `secret`, `token`, `api_key`, `authorization`) and replaces values with `[REDACTED]`. This runs before any log line leaves the process.

### 9.1.4 Log Aggregation Pipeline

**Primary Stack: Fluent Bit → Loki → Grafana**

Fluent Bit runs as a DaemonSet on each Kubernetes node (or as a sidecar in non-K8s deployments). It tails container stdout/stderr, parses JSON log lines, enriches with Kubernetes metadata (pod name, namespace, node), and ships to Grafana Loki.

```
[Kubernetes Pod stdout]
        ↓
[Fluent Bit DaemonSet]
  - Parse JSON
  - Enrich: k8s.pod, k8s.namespace, k8s.node
  - Buffer to disk (max 500MB, flush every 5s)
        ↓
[Grafana Loki]
  - Hot storage: local SSD, last 7 days
  - Warm storage: S3 backend, 7–30 days
  - Cold storage: S3 Glacier/IA, 30–90 days
        ↓
[Grafana Dashboards + Alerting]
```

**Alternate Stack: Fluent Bit → Elasticsearch → Kibana**

For teams requiring full-text search across log contents (not just label queries), Elasticsearch with ILM policies can be substituted:

- Hot indices: 7-day retention, SSD-backed, 1 replica
- Warm indices: 30-day retention, spinning disk, 0 replicas
- Cold indices: 90-day retention, searchable snapshot on S3
- Index pattern: `docforge-logs-{service}-{YYYY.MM.DD}`

**Retention Policy**

| Tier | Duration | Storage | Access Pattern |
|------|----------|---------|----------------|
| Hot | 0–7 days | NVMe SSD | Active debugging, real-time queries |
| Warm | 7–30 days | HDD or S3 Standard | Incident investigation |
| Cold | 30–90 days | S3 Glacier / IA | Compliance, rare forensic queries |
| Deleted | >90 days | — | Data destroyed |

Log retention beyond 90 days requires explicit compliance justification and is handled via a separate audit log store, not the operational logging pipeline.

---

## 9.2 Metrics

All services expose metrics in Prometheus exposition format on `:9090/metrics` (or the service's designated metrics port). Prometheus scrapes every 15 seconds. Grafana queries Prometheus (or Thanos for long-term storage).

### 9.2.1 Metrics Per Service

**API Gateway**

```
docforge_gateway_requests_total{method, path_pattern, status_code, tenant_id} counter
docforge_gateway_request_duration_seconds{method, path_pattern, status_code} histogram
  buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
docforge_gateway_active_connections gauge
docforge_gateway_rate_limit_hits_total{tenant_id, tier} counter
docforge_gateway_auth_failures_total{reason} counter
docforge_gateway_upstream_errors_total{upstream, error_type} counter
```

**Job Manager Service**

```
docforge_jobs_created_total{input_format, output_format, tenant_tier} counter
docforge_jobs_by_status{status} gauge  -- updated on every state transition
docforge_jobs_completed_total{input_format, output_format, engine, result} counter
docforge_queue_publish_duration_seconds{queue} histogram
  buckets: [0.001, 0.005, 0.01, 0.05, 0.1, 0.5]
docforge_job_state_duration_seconds{from_status, to_status} histogram
docforge_job_retry_total{reason} counter
docforge_webhook_scheduled_total{event_type} counter
```

**Worker Pool**

```
docforge_conversions_total{engine, input_format, output_format, status} counter
docforge_conversion_duration_seconds{engine, input_format, output_format} histogram
  buckets: [1, 5, 10, 30, 60, 120, 300]
docforge_active_conversions{engine} gauge
docforge_worker_engine_memory_bytes{engine, worker_id} gauge
docforge_file_download_duration_seconds{} histogram
docforge_file_upload_duration_seconds{} histogram
docforge_worker_queue_consume_lag_seconds{queue} gauge  -- age of last dequeued message
docforge_engine_process_start_duration_seconds{engine} histogram  -- time to spawn subprocess
```

**RabbitMQ Queue Metrics** (via rabbitmq_prometheus plugin + custom exporter)

```
docforge_queue_depth{queue} gauge
docforge_queue_message_age_seconds{queue} gauge  -- age of oldest unacked message
docforge_queue_consumer_count{queue} gauge
docforge_queue_publish_rate{queue} gauge  -- messages/sec
docforge_queue_consume_rate{queue} gauge  -- messages/sec
docforge_queue_unacked_messages{queue} gauge
docforge_queue_dlq_depth{queue} gauge  -- dead letter queue depth
```

**Database (PostgreSQL via pg_exporter)**

```
docforge_db_connection_pool_used{pool, database} gauge
docforge_db_connection_pool_max{pool, database} gauge
docforge_db_query_duration_seconds{query_class} histogram
  query_class: [job_create, job_status_update, job_lookup, usage_record_insert]
docforge_db_replication_lag_seconds{replica} gauge
docforge_db_deadlocks_total counter
docforge_db_slow_queries_total{query_class} counter  -- >100ms threshold
```

**Object Storage (S3 via custom instrumentation in storage client)**

```
docforge_storage_upload_duration_seconds{bucket} histogram
docforge_storage_download_duration_seconds{bucket} histogram
docforge_storage_bytes_transferred_total{bucket, direction} counter
docforge_storage_errors_total{bucket, operation, error_code} counter
docforge_storage_presigned_urls_generated_total{operation} counter
```

### 9.2.2 Key Grafana Dashboards

1. **DocForge Overview**: global job throughput, error rate, p50/p95/p99 conversion latency, active workers, queue depth — the primary on-call dashboard
2. **Per-Engine Performance**: conversion duration histograms per engine (Chromium, LibreOffice, Sharp, Pandoc, WeasyPrint), memory usage over time
3. **Tenant Activity**: jobs/hour, storage consumed, API call volume — filterable by `tenant_id`
4. **Queue Health**: depth, message age, consumer count, DLQ growth rate
5. **Infrastructure**: DB connection pool saturation, replication lag, storage I/O, node CPU/memory

---

## 9.3 Alerting Rules

Alerts are defined in Prometheus Alertmanager YAML and routed to PagerDuty (critical) or Slack (warning).

### 9.3.1 Critical Alerts (PagerDuty — immediate page)

```yaml
- alert: HighErrorRate
  expr: |
    sum(rate(docforge_gateway_requests_total{status_code=~"5.."}[5m]))
    / sum(rate(docforge_gateway_requests_total[5m])) > 0.05
  for: 2m
  labels:
    severity: critical
    runbook: https://runbooks.docforge.internal/alerts/high-error-rate
  annotations:
    summary: "API error rate exceeds 5%"
    description: "Current error rate: {{ $value | humanizePercentage }}"

- alert: HighP99Latency
  expr: |
    histogram_quantile(0.99,
      sum(rate(docforge_gateway_request_duration_seconds_bucket[5m])) by (le)
    ) > 10
  for: 3m
  labels:
    severity: critical
    runbook: https://runbooks.docforge.internal/alerts/high-latency
  annotations:
    summary: "p99 API latency exceeds 10 seconds"

- alert: QueueDepthCritical
  expr: sum(docforge_queue_depth{queue=~"conversions.*"}) > 1000
  for: 5m
  labels:
    severity: critical
    runbook: https://runbooks.docforge.internal/alerts/queue-depth
  annotations:
    summary: "Conversion queue depth exceeds 1000 messages"

- alert: NoActiveWorkers
  expr: sum(docforge_active_conversions) == 0 AND sum(docforge_queue_depth) > 0
  for: 2m
  labels:
    severity: critical
    runbook: https://runbooks.docforge.internal/alerts/worker-outage
  annotations:
    summary: "No active workers consuming from non-empty queue"

- alert: DatabaseReplicationLagCritical
  expr: max(docforge_db_replication_lag_seconds) > 30
  for: 1m
  labels:
    severity: critical
    runbook: https://runbooks.docforge.internal/alerts/db-replication-lag
  annotations:
    summary: "DB replication lag exceeds 30 seconds"

- alert: DLQGrowing
  expr: rate(docforge_queue_dlq_depth[10m]) > 0
  for: 5m
  labels:
    severity: critical
    runbook: https://runbooks.docforge.internal/alerts/dlq-growing
  annotations:
    summary: "Dead letter queue is accumulating messages"
```

### 9.3.2 Warning Alerts (Slack #alerts-docforge channel)

```yaml
- alert: ElevatedErrorRate
  expr: |
    sum(rate(docforge_gateway_requests_total{status_code=~"5.."}[5m]))
    / sum(rate(docforge_gateway_requests_total[5m])) > 0.01
  for: 5m
  labels:
    severity: warning

- alert: ElevatedP99Latency
  expr: |
    histogram_quantile(0.99,
      sum(rate(docforge_gateway_request_duration_seconds_bucket[5m])) by (le)
    ) > 5
  for: 5m
  labels:
    severity: warning

- alert: QueueDepthWarning
  expr: sum(docforge_queue_depth{queue=~"conversions.*"}) > 500
  for: 10m
  labels:
    severity: warning

- alert: DiskUsageWarning
  expr: (node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes > 0.80
  for: 15m
  labels:
    severity: warning

- alert: WorkerMemoryWarning
  expr: docforge_worker_engine_memory_bytes / (4 * 1024 * 1024 * 1024) > 0.80
  for: 5m
  labels:
    severity: warning
    annotations:
      summary: "Worker engine memory usage above 80% of 4GB limit"

- alert: DBConnectionPoolSaturation
  expr: docforge_db_connection_pool_used / docforge_db_connection_pool_max > 0.85
  for: 3m
  labels:
    severity: warning
```

### 9.3.3 Runbook Summary

Each alert links to a runbook with these standard sections: (1) symptom description, (2) immediate triage queries (both Prometheus and log queries), (3) likely root causes ordered by probability, (4) remediation steps with exact commands, (5) escalation path. Runbooks are stored in the internal wiki and linked directly in the `runbook` label of every alert definition.

---

## 9.4 Distributed Tracing with OpenTelemetry

### 9.4.1 Instrumentation Stack

All DocForge services are instrumented with the OpenTelemetry SDK. Traces are exported via OTLP (gRPC on port 4317) to an OpenTelemetry Collector, which fans out to:

- **Jaeger** (primary trace store, queried by engineers)
- **Prometheus** (via SpanMetrics connector for RED metrics derived from traces)
- **Object Storage** (long-term trace archive via Tempo or Jaeger's S3 backend)

```
[Service] --OTLP/gRPC--> [OTel Collector]
                                |
              ┌─────────────────┼─────────────────┐
              ↓                 ↓                 ↓
           [Jaeger]      [Prometheus]      [Tempo/S3]
```

### 9.4.2 Trace Sampling Strategy

```yaml
# OTel Collector tail-based sampling config
processors:
  tail_sampling:
    decision_wait: 10s
    num_traces: 50000
    expected_new_traces_per_sec: 100
    policies:
      - name: error-policy
        type: status_code
        status_code: { status_codes: [ERROR] }
        # Result: 100% of error traces sampled
      - name: slow-traces
        type: latency
        latency: { threshold_ms: 5000 }
        # Result: 100% of traces >5s sampled
      - name: probabilistic-success
        type: probabilistic
        probabilistic: { sampling_percentage: 10 }
        # Result: 10% of successful fast traces sampled
```

This means every failing conversion, every slow conversion, and 1 in 10 successful conversions produces a complete trace. Error traces are **never** dropped by sampling.

### 9.4.3 Trace Context Propagation

**Over HTTP (W3C Trace Context)**

Every outbound HTTP request from any DocForge service includes:
```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
tracestate: docforge=tenant_id:ten_acmecorp
```

The `traceparent` header follows RFC W3C Trace Context. The `tracestate` carries DocForge-specific baggage (tenant_id) that propagates through all services without polluting the standard trace context.

Incoming requests to the API Gateway that already have a `traceparent` header (from a client SDK) are honored and the trace is joined. Requests without `traceparent` get a new root span created at the gateway.

**Over RabbitMQ (AMQP Message Headers)**

When Job Manager publishes a message to RabbitMQ, trace context is injected into the AMQP message headers using the OpenTelemetry AMQP propagator:

```python
# Job Manager: publishing with trace context
from opentelemetry.propagate import inject

headers = {
    "job_id": job.id,
    "tenant_id": job.tenant_id,
    "priority": job.priority
}
# OTel injects traceparent, tracestate into headers dict
inject(headers)

channel.basic_publish(
    exchange="conversions",
    routing_key=queue_name,
    body=json.dumps(payload),
    properties=BasicProperties(headers=headers, delivery_mode=2)
)
```

On the worker side, the trace context is extracted and a child span is created:

```python
# Worker: extracting trace context from AMQP message
from opentelemetry.propagate import extract
from opentelemetry import trace

context = extract(method.properties.headers)
tracer = trace.get_tracer("docforge.worker")

with tracer.start_as_current_span(
    "worker.consume",
    context=context,
    kind=trace.SpanKind.CONSUMER
) as span:
    span.set_attribute("job.id", job_id)
    span.set_attribute("queue.name", queue_name)
    span.set_attribute("messaging.system", "rabbitmq")
    # ... process job
```

This creates a single continuous trace that spans the async boundary. The span from `queue_publish` in Job Manager and `worker.consume` in the Worker are linked as parent and child in the same trace.

### 9.4.4 Span Hierarchy for a Typical Conversion

The following shows the complete span tree for a `POST /v1/convert` request that succeeds:

```
[root] gateway.request  (trace_id: 4bf92f35...)  duration: 142ms
  ├── [child] auth.validate_api_key               duration: 4ms
  │     ├── redis.get (cache lookup)               duration: 1ms
  │     └── db.query  (key lookup on miss)         duration: 2ms
  ├── [child] storage.upload_input                duration: 87ms
  │     └── s3.put_object                         duration: 85ms
  ├── [child] job_manager.create_job              duration: 12ms
  │     └── db.insert (jobs table)                duration: 9ms
  └── [child] job_manager.publish_to_queue        duration: 3ms
        └── rabbitmq.publish                      duration: 2ms

--- ASYNC BOUNDARY (RabbitMQ) ---   message_age: 230ms

[continued] worker.consume   (same trace_id: 4bf92f35...)  duration: 18,400ms
  ├── [child] storage.download_input             duration: 340ms
  │     └── s3.get_object                        duration: 338ms
  ├── [child] engine.convert                     duration: 17,200ms
  │     ├── engine.spawn_process (LibreOffice)   duration: 1,200ms
  │     ├── engine.execute                       duration: 15,800ms
  │     └── engine.collect_output                duration: 200ms
  ├── [child] storage.upload_output              duration: 480ms
  │     └── s3.put_object                        duration: 477ms
  ├── [child] db.update_job_status               duration: 8ms
  └── [child] webhook.schedule                   duration: 2ms

[async] webhook.deliver   (linked trace)                  duration: 95ms
  └── http.post (customer endpoint)              duration: 92ms
```

Every span captures: `job.id`, `tenant.id`, `input_format`, `output_format`, `engine`, HTTP status codes, error messages on failure. The `engine.convert` span specifically captures `engine.name`, `engine.exit_code`, `engine.memory_peak_bytes`.

### 9.4.5 Span Attributes Reference

All spans set these semantic conventions from OpenTelemetry's specification:

| Attribute | Example Value | Applied To |
|-----------|--------------|------------|
| `service.name` | `docforge-worker` | All spans |
| `service.version` | `2.4.1` | All spans |
| `job.id` | `job_01HN8KPQRS7TVWXY` | All job-related spans |
| `tenant.id` | `ten_acmecorp` | All spans |
| `db.system` | `postgresql` | DB spans |
| `db.statement` | `SELECT * FROM jobs WHERE id = $1` | DB spans (parameterized only) |
| `messaging.system` | `rabbitmq` | Queue spans |
| `messaging.destination` | `conversions.standard` | Queue spans |
| `http.method` | `POST` | HTTP spans |
| `http.status_code` | `200` | HTTP spans |
| `docforge.engine` | `libreoffice` | Conversion spans |
| `docforge.input_format` | `docx` | Conversion spans |
| `docforge.output_format` | `pdf` | Conversion spans |

---

## 9.5 How to Trace a Single Job: Step-by-Step Investigation

This section walks through the complete process of investigating a slow or failed conversion given only a `job_id`. This represents the most common on-call scenario.

### Step 1: Get the trace_id from the job_id

**Option A — Query PostgreSQL directly:**
```sql
SELECT 
  id, status, trace_id, error_message, 
  retry_count, created_at, started_at, completed_at,
  EXTRACT(EPOCH FROM (completed_at - created_at)) * 1000 AS total_duration_ms,
  EXTRACT(EPOCH FROM (started_at - created_at)) * 1000 AS queue_wait_ms
FROM jobs
WHERE id = 'job_01HN8KPQRS7TVWXY';
```

The `trace_id` column is populated by Job Manager at job creation time and is the W3C trace ID (32 hex chars). Note `queue_wait_ms` immediately — if it's high (>60s), the queue was backed up when this job arrived.

**Option B — Query Redis (if job is recent and status is cached):**
```
GET docforge:job:status:job_01HN8KPQRS7TVWXY
```
The cached value includes `trace_id` in the JSON blob.

**Option C — Search Loki by job_id:**
```
{service="job-manager"} |= "job_01HN8KPQRS7TVWXY" | json | line_format "trace_id={{.trace_id}}"
```
This returns the first log line mentioning this job, which includes the trace_id.

### Step 2: Open the trace in Jaeger

Navigate to `https://jaeger.internal.docforge.io/trace/4bf92f3577b34da6a3ce929d0e0e4736`

Alternatively, search by tag: `job.id=job_01HN8KPQRS7TVWXY` in the Jaeger search UI. This is particularly useful if the trace_id was somehow not stored in the DB (e.g., Job Manager crashed before committing).

**What you see on the trace view:**

- The root span shows total end-to-end duration. The horizontal bar represents time. Child spans are indented below.
- The gap between `gateway.request` ending and `worker.consume` starting represents **queue wait time** — the async boundary. If this gap is 45 minutes, the queue was saturated.
- Click the `engine.convert` span. Inspect: `docforge.engine=libreoffice`, `engine.memory_peak_bytes=3.8GB` (approaching the 4GB limit), `engine.exit_code=0` (success), `duration=47s` (suspiciously long).
- Check for RED spans (error status). An error span shows the exception type and message in the span events tab.

### Step 3: Correlate logs for the same trace

In Grafana Loki (or Kibana), query all logs for this trace:

```
{environment="production"} | json | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"
```

This pulls logs from **all services** that participated in the trace: gateway, auth, job-manager, worker, webhook. Sorted by timestamp, this gives a chronological narrative of exactly what happened to this job across the entire system.

Pay attention to:
- Any WARN or ERROR lines — these will have an `error` field with details
- The `metadata.duration_ms` on the worker's conversion log line
- Any retry-related log lines (indicating the job failed once before succeeding)

### Step 4: Investigate a slow conversion specifically

Suppose the trace shows `engine.convert` took 94 seconds for a 500KB DOCX file. Normal is 8–15 seconds for LibreOffice.

**Check the worker metrics at the time of conversion:**
```promql
# Was this worker memory-constrained during the conversion?
docforge_worker_engine_memory_bytes{worker_id="worker-7f3a9b", engine="libreoffice"}
  @ 1710508987  # Unix timestamp when the span started
```

**Check if other workers were also slow at the same time:**
```promql
histogram_quantile(0.95, 
  rate(docforge_conversion_duration_seconds_bucket{engine="libreoffice"}[5m])
) @ 1710508987
```

If the p95 for all LibreOffice workers spiked at the same time, the issue is systemic (node resource pressure, a problematic input file that caused LibreOffice to swap, etc.). If only this one worker was slow, the issue may be that worker's node.

**Check node-level metrics during that time window in Grafana:**
- CPU steal time (indicates noisy neighbor on a shared VM)
- Memory pressure and swap usage
- Disk I/O wait (LibreOffice creates large temp files)

**Check if the input file was unusual:**
```sql
SELECT file_size_bytes, input_format, output_format 
FROM jobs WHERE id = 'job_01HN8KPQRS7TVWXY';
```

If `file_size_bytes` is 500KB, the file itself is not large. But DOCX files with many embedded images or complex macros can cause LibreOffice to run slow regardless of raw byte size.

### Step 5: For failed jobs, trace the failure path

If the job status is `FAILED` with `retry_count=3`:

```sql
SELECT error_message, retry_count, updated_at FROM jobs 
WHERE id = 'job_01HN8KPQRS7TVWXY';
```

Then find all three retry traces — they will share the same `job_id` tag in Jaeger but have different `trace_id` values (each attempt creates a fresh trace context at the worker). Search Jaeger for `job.id=job_01HN8KPQRS7TVWXY` to get all three.

Compare the error span events across all three attempts. If all three show `engine.exit_code=137` (OOMKill), the file consistently exhausts worker memory and the conversion limit needs adjustment. If the first two show network errors on `storage.download_input` and the third succeeds in download but fails in conversion, you have two independent failure modes compounding.

---

## 9.6 Operational Considerations

### Health Check Endpoints

Every service exposes:
- `GET /healthz` — liveness check (returns 200 if process is alive)
- `GET /readyz` — readiness check (returns 200 only if DB connection, Redis connection, and queue connection are healthy; returns 503 otherwise)

Kubernetes liveness probes use `/healthz` with `failureThreshold: 3, periodSeconds: 10`. Readiness probes use `/readyz` with `failureThreshold: 2, periodSeconds: 5`. A worker that cannot reach the queue will fail readiness and be removed from the endpoint slice, preventing jobs from being routed to it until it recovers.

### Trace Data Retention

| Storage Backend | Retention | Query Access |
|-----------------|-----------|--------------|
| Jaeger in-memory/BadgerDB | 7 days | Jaeger UI + API |
| Tempo on S3 | 30 days | Grafana Tempo datasource |
| Cold archive | 90 days | Manual S3 retrieval + Tempo restore |

### Correlation ID Lifecycle

The `trace_id` is the canonical correlation key across DocForge. It is:
1. Generated at API Gateway if not provided by client
2. Carried in the `X-Trace-ID` response header so clients can reference it in support tickets
3. Stored in `jobs.trace_id` for permanent DB-level correlation
4. Injected into every log line via the logging middleware
5. Propagated through RabbitMQ message headers
6. Referenced in webhook payloads: `{"job_id": "...", "trace_id": "...", "status": "COMPLETED"}`

This means any stakeholder — a customer reporting a failed conversion, a support engineer, or an on-call SRE — can start from either a `job_id` or a `trace_id` and reach the full picture within two minutes.

---

<a id="section-10"></a>

# Section 10: Full End-to-End Trace — Single Job Walkthrough (HTML → PDF)

## Scenario Setup

**Tenant:** Acme Corp (`tenant_id: tenant_acme_001`, Pro plan — 10,000 jobs/month, 100 concurrent, 50MB file limit) 
**Job ID:** `job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f` (pre-assigned UUID, generated at gateway ingress) 
**Correlation ID:** `corr_8e1d2f4a-9b3c-4a7e-b2d1-5f6a7b8c9d0e` 
**Input:** `invoice_template_q4.html` — 47,832 bytes, UTF-8, embedded CSS (`<style>` block ~4KB), 2 external image `<img>` tags pointing to `https://assets.acme-internal.com/logo.png` (88KB) and `https://assets.acme-internal.com/watermark.png` (34KB) 
**Output target:** PDF, A4 (210×297mm), portrait, 300dpi 
**API Key:** `dk_live_abc123xyzREDACTED` (hashed in logs as `key_hash: sha256:a3f9b1...`) 
**Worker assigned:** `worker-chromium-pod-07` (GKE node `n2-standard-4`, 4 vCPU / 16GB) 
**Region:** `us-east-1`

---

## Phase 1: Client Request Ingress

### T+0ms — Client → API Gateway
**Service:** External client (Acme Corp backend, `10.0.22.44`) 
**Network boundary:** Public internet → API Gateway (Traefik, `api.docforge.io:443`) 
**TLS handshake:** ~25ms already amortized (persistent connection from keep-alive pool) 
**Bytes transferred inbound:** 49,184 bytes (47,832 HTML body + ~1,352 bytes HTTP headers)

Full request:
```
POST /v1/convert HTTP/1.1
Host: api.docforge.io
Authorization: Bearer dk_live_abc123xyzREDACTED
Content-Type: multipart/form-data; boundary=----FormBoundary7MA4YWxkTrZu0gW
Content-Length: 48910
X-Request-ID: corr_8e1d2f4a-9b3c-4a7e-b2d1-5f6a7b8c9d0e
X-Idempotency-Key: idem_acme_inv_q4_2024_001
Accept: application/json
User-Agent: DocForge-SDK-Python/2.4.1

------FormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="invoice_template_q4.html"
Content-Type: text/html

[47832 bytes of HTML content]
------FormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="options"
Content-Type: application/json

{
  "output_format": "pdf",
  "pdf_options": {
    "format": "A4",
    "orientation": "portrait",
    "print_background": true,
    "margin": {"top": "15mm", "bottom": "15mm", "left": "12mm", "right": "12mm"}
  },
  "webhook_url": "https://hooks.acme-corp.io/docforge/callback",
  "priority": "normal"
}
------FormBoundary7MA4YWxkTrZu0gW--
```

**Trace span created:** `http.server POST /v1/convert` (root span, `trace_id: 9f2e1a3b4c5d6e7f`)

---

### T+2ms — API Gateway: Connection Acceptance and Pre-routing
**Service:** Traefik API Gateway (ingress pod `traefik-6b7d-xk9p`) 
**Operations:**
1. TLS termination complete (session resumed from client cert cache)
2. Parse `Authorization` header, extract raw API key
3. Compute `SHA-256(dk_live_abc123xyzREDACTED)` → `key_hash: a3f9b1c2d3e4f5a6...` 
4. **Redis rate limit check** — `INCR ratelimit:key_hash:a3f9b1:window:1704067200` → returns `47` (tenant has made 46 prior requests this minute; Pro plan burst limit = 120/min → PASS)
5. Redis TTL check on key window: `TTL ratelimit:key_hash:a3f9b1:window:1704067200` → `13` seconds remaining
6. **Idempotency check** — `GET idempotency:idem_acme_inv_q4_2024_001` → `nil` (no prior record, proceed)

**Network boundary:** Traefik → Redis (internal cluster network, `redis-cluster.docforge.svc:6379`) 
**Redis RTT:** ~0.4ms 
**Bytes to Redis:** 87 bytes (INCR command + key), 8 bytes response 
**CPU:** ~2% single core (header parsing, hash compute) 
**Trace span:** `redis.rate_limit_check` (parent: `http.server POST /v1/convert`)

Gateway sets outbound headers before proxying:
```
X-DocForge-Job-ID: job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f
X-DocForge-Tenant-ID: tenant_acme_001
X-DocForge-Trace-ID: 9f2e1a3b4c5d6e7f
X-Forwarded-For: 10.0.22.44
```

---

### T+5ms — API Gateway → Auth Service: API Key Validation
**Service:** Auth Service (`auth-svc.docforge.svc:8081`) 
**Network boundary:** Internal cluster (mTLS via Istio sidecar) 
**Bytes transferred:** 312 bytes (internal validation request)

Auth Service receives:
```json
{
  "key_hash": "a3f9b1c2d3e4f5a6b7c8d9e0f1a2b3c4",
  "tenant_id_hint": null,
  "requested_scope": "convert:write",
  "client_ip": "10.0.22.44"
}
```

**Auth Service operations (T+5ms to T+12ms):**

1. **Redis cache lookup** — `GET auth:key:a3f9b1c2d3e4f5a6b7c8d9e0f1a2b3c4` → **CACHE HIT** (key was cached 4 minutes ago, TTL 15min). Returns:
```json
{
  "user_id": "usr_9a8b7c6d5e4f3a2b",
  "tenant_id": "tenant_acme_001",
  "plan": "pro",
  "scopes": ["convert:write", "convert:read", "jobs:read", "webhook:configure"],
  "rate_limits": {"per_minute": 120, "per_day": 5000, "concurrent": 100},
  "file_size_limit_bytes": 52428800,
  "active": true
}
```
2. Cache hit → **no PostgreSQL query needed** (saves ~8ms)
3. Scope check: `convert:write` ∈ scopes → PASS
4. File size check: 47,832 bytes < 52,428,800 bytes (50MB) → PASS
5. Check concurrent job count: `GET usage:concurrent:tenant_acme_001` → `3` < `100` → PASS

**Auth Service response to Gateway (T+12ms):**
```json
{
  "authorized": true,
  "user_context": {
    "user_id": "usr_9a8b7c6d5e4f3a2b",
    "tenant_id": "tenant_acme_001",
    "plan": "pro"
  }
}
```

**Trace span:** `auth.validate_api_key` (parent: `http.server POST /v1/convert`), duration ~7ms 
**Redis RTT:** 0.3ms 
**CPU (Auth Service):** ~3% — hash comparison, scope bitwise check

---

## Phase 2: Job Creation

### T+14ms — API Gateway Routes to Job Manager
**Service:** Job Manager Service (`jobmgr-svc.docforge.svc:8080`, pod `jobmgr-deployment-7c9f-m3n8`) 
**Network boundary:** Internal cluster 
**Bytes transferred:** Full multipart body forwarded = 49,184 bytes (streamed, not buffered at gateway)

Job Manager receives the enriched request (user context injected as internal headers by gateway).

---

### T+16ms — Job Manager: Input Validation
**Service:** Job Manager 
**Operations:**
1. Parse multipart body — extract HTML file bytes and options JSON
2. **MIME type sniff:** Read first 512 bytes of uploaded file — detect `text/html` (DOCTYPE present) → PASS
3. **Format validation:** `input_format=html` inferred, `output_format=pdf` explicit — engine selector maps to `chromium` (preferred for HTML→PDF on Pro plan; WeasyPrint reserved for Lite plan)
4. **Content scan:** Run synchronous regex scan for `<script src=` with `file://` or `javascript:` URIs → none found → PASS
5. Check idempotency key `idem_acme_inv_q4_2024_001` against DB:
```sql
SELECT id FROM jobs 
WHERE idempotency_key = 'idem_acme_inv_q4_2024_001' 
  AND tenant_id = 'tenant_acme_001'
  AND created_at > NOW() - INTERVAL '24 hours';
-- Returns: 0 rows
```
DB RTT: ~4ms (primary, `pg-primary.docforge.svc:5432`)

---

### T+22ms — Job Manager: Write Job Record to PostgreSQL
**Service:** Job Manager → PostgreSQL primary 
**Network boundary:** Internal cluster 
**Bytes to DB:** ~480 bytes (INSERT statement)

```sql
INSERT INTO jobs (
  id, user_id, tenant_id, status, input_format, output_format,
  input_storage_key, output_storage_key, converter_engine,
  error_message, retry_count, priority, idempotency_key,
  created_at, updated_at, file_size_bytes
) VALUES (
  'job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f',
  'usr_9a8b7c6d5e4f3a2b',
  'tenant_acme_001',
  'PENDING',
  'html',
  'pdf',
  'tenants/tenant_acme_001/input/job_7f3a9b2c/invoice_template_q4.html',
  NULL,
  'chromium',
  NULL,
  0,
  'normal',
  'idem_acme_inv_q4_2024_001',
  NOW(),
  NOW(),
  47832
);
```

**Job state:** `PENDING` 
**DB write latency:** ~6ms (primary, WAL flush) 
**Trace span:** `db.insert_job` (parent: `jobmgr.create_job`)

Simultaneously (T+22ms, async goroutine): Write idempotency key to Redis with 24h TTL:
```
SET idempotency:idem_acme_inv_q4_2024_001 job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f EX 86400
```

---

### T+28ms — Job Manager: Upload Input File to S3
**Service:** Job Manager → S3 (MinIO, `minio.docforge.svc:9000`) 
**Network boundary:** Internal cluster → Object Storage 
**S3 key:** `tenants/tenant_acme_001/input/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/invoice_template_q4.html` 
**S3 bucket:** `docforge-inputs` (SSE-S3 encryption at rest) 
**Bytes transferred:** 47,832 bytes HTML + ~512 bytes S3 metadata headers 
**Upload method:** Single PUT (file < 5MB threshold for multipart; multipart threshold = 10MB) 
**S3 upload latency:** ~38ms (internal network, MinIO single PUT to distributed backend) 
**MD5 checksum:** computed before upload (`md5: e3b0c44298fc1c14...`), sent as `Content-MD5` header for server-side integrity verification

**Trace span:** `s3.put_object.input` (parent: `jobmgr.create_job`), duration ~38ms

S3 response:
```
HTTP/1.1 200 OK
ETag: "a8f3b29c1d4e5f6a7b8c9d0e1f2a3b4c"
X-Amz-Request-Id: 3E57S89JXPKZW2B5
```

---

### T+66ms — Job Manager: Publish Message to RabbitMQ
**Service:** Job Manager → RabbitMQ (`rabbitmq-cluster.docforge.svc:5672`) 
**Network boundary:** Internal cluster (AMQP over TLS) 
**Exchange:** `docforge.conversions` (topic exchange) 
**Routing key:** `convert.html.pdf.normal` (format: `convert.{input}.{output}.{priority}`) 
**Queue:** `queue.chromium.normal` (bound to routing key `convert.html.pdf.*`) 
**Bytes transferred:** ~1,240 bytes (AMQP frame + message body)

Message body:
```json
{
  "job_id": "job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f",
  "tenant_id": "tenant_acme_001",
  "user_id": "usr_9a8b7c6d5e4f3a2b",
  "input_storage_key": "tenants/tenant_acme_001/input/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/invoice_template_q4.html",
  "input_format": "html",
  "output_format": "pdf",
  "converter_engine": "chromium",
  "options": {
    "format": "A4",
    "orientation": "portrait",
    "print_background": true,
    "margin": {"top": "15mm", "bottom": "15mm", "left": "12mm", "right": "12mm"}
  },
  "webhook_url": "https://hooks.acme-corp.io/docforge/callback",
  "priority": "normal",
  "enqueued_at": "2024-01-01T00:00:00.066Z",
  "trace_id": "9f2e1a3b4c5d6e7f"
}
```

AMQP properties:
```
delivery_mode: 2        (persistent — survives broker restart)
content_type: application/json
expiration: 3600000     (1 hour TTL — job auto-fails if not consumed)
message_id: msg_4c5d6e7f-8a9b-0c1d-2e3f-4a5b6c7d8e9f
```

RabbitMQ confirms: `basic.ack` received at T+67ms 
**Trace span:** `rabbitmq.publish` (parent: `jobmgr.create_job`), duration ~1ms

---

### T+68ms — Job Manager: HTTP Response to Client
**Service:** Job Manager → API Gateway → Client 
**Bytes transferred:** ~340 bytes 
**HTTP response:**
```json
HTTP/1.1 202 Accepted
Content-Type: application/json
X-DocForge-Job-ID: job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f
X-DocForge-Trace-ID: 9f2e1a3b4c5d6e7f

{
  "job_id": "job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f",
  "status": "PENDING",
  "created_at": "2024-01-01T00:00:00.022Z",
  "estimated_duration_ms": 4500,
  "poll_url": "https://api.docforge.io/v1/jobs/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f",
  "webhook_registered": true
}
```

**Client wall-clock time to 202 response: 68ms total.** The client now holds a job ID and can either poll or await webhook delivery.

---

## Phase 3: Queue Routing and Worker Consumption

### T+68ms — RabbitMQ: Message Routing
**Service:** RabbitMQ cluster node `rabbitmq-1` 
**Operation:** Topic exchange `docforge.conversions` evaluates routing key `convert.html.pdf.normal` against all bindings. Matches `queue.chromium.normal` binding pattern `convert.html.pdf.*`. Message deposited into queue. 
**Queue depth at time of insert:** 2 messages (this becomes the 3rd) 
**Trace:** No external span; RabbitMQ internal.

### T+71ms — Worker Consumes Message
**Service:** `worker-chromium-pod-07` (running `docforge-worker` v3.8.1) 
**Network boundary:** Worker → RabbitMQ 
**Prefetch count:** 1 (each Chromium worker holds at most 1 unacked message — prevents overload) 
**Operation:** `basic.deliver` frame received. Worker issues `basic.ack` tentatively (actually: **not yet** — worker uses `basic.nack` on failure). Worker sets consumer tag in local state. 
**Job state change:** None yet in DB — worker will update DB to `PROCESSING` after validating the message.

```json
// Worker internal state after consume:
{
  "delivery_tag": 4829,
  "job_id": "job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f",
  "ack_pending": true,
  "consume_time": "2024-01-01T00:00:00.071Z"
}
```

### T+73ms — Worker Updates Job Status to PROCESSING
**Service:** Worker → PostgreSQL primary
```sql
UPDATE jobs 
SET status = 'PROCESSING', 
    started_at = NOW(), 
    updated_at = NOW(),
    worker_id = 'worker-chromium-pod-07'
WHERE id = 'job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f'
  AND status = 'PENDING';  -- optimistic lock via status check
-- Returns: UPDATE 1
```
**Job state:** `PROCESSING` 
**Also writes to Redis** for fast status polling: `SET job:status:job_7f3a9b2c job_processing_json EX 3600`

---

## Phase 4: File Download and Chromium Engine Initialization

### T+80ms — Worker Downloads Input File from S3
**Service:** Worker → S3 
**Network boundary:** Worker pod → MinIO (internal cluster) 
**Operation:** `GET tenants/tenant_acme_001/input/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/invoice_template_q4.html` 
**Bytes received:** 47,832 bytes 
**Download duration:** ~22ms (internal network) 
**Worker writes to:** `/tmp/conversions/job_7f3a9b2c/input.html` (tmpfs mount, `tmpfs` at 500MB limit per pod) 
**File permissions:** `0600`, owned by `worker` user (UID 1001, no root) 
**Checksum verify:** Worker computes MD5 of downloaded bytes, compares against S3 ETag → MATCH 
**Trace span:** `s3.get_object.input` (parent: `worker.process_job`), duration 22ms

### T+102ms — Worker Spawns Chromium Process
**Service:** Worker (subprocess management) 
**Operation:** Worker forks Chromium headless process with sandboxing:
```bash
/usr/bin/chromium \
  --headless=new \
  --no-sandbox-in-headless \
  --disable-gpu \
  --disable-dev-shm-usage \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chromium-job_7f3a9b2c \
  --disable-extensions \
  --disable-background-networking \
  --no-first-run \
  about:blank
```

**seccomp profile applied:** `docforge-chromium-seccomp.json` — blocks `socket()` for non-UNIX domains (external network calls from renderer blocked; main process allowed for CDP), blocks `execve`, `ptrace` 
**Memory allocated by Chromium at startup:** ~85MB RSS 
**CPU spike:** ~35% of one vCPU for 180ms during Chromium init 
**Chromium startup time:** ~180ms (cold — no existing process pool on this worker yet; warm pool would be 0ms) 
**Trace span:** `chromium.spawn` (parent: `worker.process_job`), duration ~180ms

### T+282ms — Worker Connects via CDP (Chrome DevTools Protocol)
**Service:** Worker → Chromium process (localhost:9222) 
**Operation:** WebSocket connect to `ws://127.0.0.1:9222/devtools/browser/...` 
**CDP commands issued:**
```json
{"id":1,"method":"Target.createTarget","params":{"url":"about:blank","newWindow":false}}
// Response: {"targetId": "3FA2B1C0D9E8F7A6"}

{"id":2,"method":"Network.enable","params":{}}
{"id":3,"method":"Network.setRequestInterception","params":{"patterns":[{"urlPattern":"file://*"}]}}
// Block file:// access from within page — security hardening

{"id":4,"method":"Emulation.setDeviceMetricsOverride",
 "params":{"width":794,"height":1123,"deviceScaleFactor":1,"mobile":false}}
// A4 at 96dpi = 794x1123px viewport
```

---

## Phase 5: HTML Rendering

### T+290ms — Worker Loads HTML via CDP
**Service:** Chromium renderer (within worker pod) 
**Operation:**
```json
{"id":5,"method":"Page.navigate",
 "params":{"url":"file:///tmp/conversions/job_7f3a9b2c/input.html"}}
```

Note: `file://` navigation is permitted at the page-load level (to load the local HTML file) but request interception blocks any attempt to navigate *away* from the local filesystem or make network requests to `file://` from within the page content.

**Chromium parses HTML:** 47,832 bytes → DOM tree construction ~12ms 
**CSS parsed** (embedded `<style>` block, 4,108 bytes) → CSSOM built 

### T+302ms — Chromium Fetches External Images
**Service:** Chromium renderer (network sub-process) 
**Network boundary:** ⚠️ This is a controlled network egress — Chromium's network process is allowed outbound HTTPS (443) for rendering external assets only (seccomp allows `connect()` from the browser process, not renderer) 

**Image request 1:** `https://assets.acme-internal.com/logo.png` 
- DNS resolved: 4ms (cached in Chromium DNS cache after first navigation) 
- TCP+TLS: 28ms (new connection) 
- Content-Length: 88,104 bytes, received in 65ms 

**Image request 2:** `https://assets.acme-internal.com/watermark.png` 
- DNS: 0ms (cached) 
- TLS: 0ms (connection reused, HTTP/1.1 keep-alive to same origin) 
- Content-Length: 34,782 bytes, received in 31ms 

Both requests fired concurrently (Chromium parallel resource loading). 
**Total external fetch time:** ~65ms (bottlenecked by larger image) 
**Total external bytes received by Chromium:** 122,886 bytes

### T+370ms — Chromium Network Idle
**Service:** Chromium renderer 
**Trigger:** CDP `Page.lifecycleEvent` fires `networkIdle` — no pending network requests for 500ms threshold. Worker is monitoring for this event:
```json
// CDP event received:
{"method":"Page.lifecycleEvent",
 "params":{"name":"networkIdle","timestamp":0.370}}
```
Worker waits an additional `waitForNetworkIdle` timeout of 500ms to ensure all async JS (none in this case) completes. Since no JS modifications are detected, worker proceeds after confirming DOM is stable at T+380ms.

**Layout pass:** Chromium performs final layout calculation for print media — switches to `@media print` CSS rules, recalculates box model for A4 dimensions. Duration: ~18ms.

---

## Phase 6: PDF Generation

### T+398ms — CDP Print to PDF
**Service:** Chromium (CDP command from worker) 
**Operation:**
```json
{"id":10,"method":"Page.printToPDF",
 "params":{
   "landscape": false,
   "printBackground": true,
   "paperWidth": 8.27,
   "paperHeight": 11.69,
   "marginTop": 0.59,
   "marginBottom": 0.59,
   "marginLeft": 0.47,
   "marginRight": 0.47,
   "preferCSSPageSize": false,
   "transferMode": "ReturnAsBase64"
 }}
```

**Chromium PDF rendering:** Rasterizes each page, embeds fonts, compresses streams. 
**Duration:** ~290ms (single-page invoice, embedded images contribute most of the time) 
**Result received at T+688ms:** Base64-encoded PDF in CDP response:
```json
{"id":10,"result":{"data":"JVBERi0xLjQK...","stream":null}}
// Base64 length: ~214,000 chars → decoded PDF size: ~160,500 bytes (157KB)
```

**Worker decodes Base64 → raw bytes:** 160,500 bytes 
**Worker writes to:** `/tmp/conversions/job_7f3a9b2c/output.pdf`

### T+692ms — PDF Validation
**Service:** Worker 
**Operations:**
1. Check file size: 160,500 bytes > 0 → PASS
2. Read first 5 bytes: `%PDF-` → valid PDF header → PASS
3. Read last 6 bytes: `%%EOF\n` → valid PDF trailer → PASS
4. Page count check via `pdfinfo` (poppler): returns `Pages: 1` → PASS (expected ≥1)

**Validation duration:** ~8ms 
**Trace span:** `worker.validate_pdf` (parent: `worker.process_job`), duration 8ms

---

## Phase 7: Output Upload and Job Completion

### T+700ms — Worker Uploads PDF to S3
**Service:** Worker → S3 (`docforge-outputs` bucket) 
**S3 key:** `tenants/tenant_acme_001/output/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/invoice_template_q4.pdf` 
**Bytes uploaded:** 160,500 bytes + ~600 bytes S3 request overhead 
**S3 metadata set:**
```
Content-Type: application/pdf
x-amz-meta-job-id: job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f
x-amz-meta-tenant-id: tenant_acme_001
x-amz-meta-duration-ms: 700
x-amz-server-side-encryption: AES256
```
**Upload duration:** ~55ms (160KB internal upload) 
**S3 ETag returned:** `"b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7"` 
**Trace span:** `s3.put_object.output` (parent: `worker.process_job`), duration 55ms

### T+755ms — Worker Updates Job to COMPLETED
**Service:** Worker → PostgreSQL primary
```sql
UPDATE jobs
SET status = 'COMPLETED',
    output_storage_key = 'tenants/tenant_acme_001/output/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/invoice_template_q4.pdf',
    completed_at = NOW(),
    updated_at = NOW(),
    duration_ms = 755,
    file_size_bytes = 160500
WHERE id = 'job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f';
-- Returns: UPDATE 1
```
**Job state:** `COMPLETED` 
**Concurrent:** Redis cache updated: `SET job:status:job_7f3a9b2c {"status":"COMPLETED",...} EX 3600` 
**Concurrent:** Usage record inserted:
```sql
INSERT INTO usage_records (user_id, tenant_id, job_id, input_bytes, output_bytes, engine, billed_at)
VALUES ('usr_9a8b7c6d5e4f3a2b', 'tenant_acme_001', 'job_7f3a9b2c...', 47832, 160500, 'chromium', NOW());
```

### T+758ms — Worker ACKs RabbitMQ Message
**Service:** Worker → RabbitMQ 
**Operation:** `basic.ack(delivery_tag=4829, multiple=false)` 
Message permanently removed from queue. If this ACK had never arrived (worker crash), RabbitMQ would re-deliver after `consumer_timeout` (30s configured) to another worker. 
**Trace span:** `rabbitmq.ack` (parent: `worker.process_job`), duration <1ms

### T+759ms — Worker Publishes Webhook Event
**Service:** Worker → RabbitMQ (`docforge.webhooks` exchange) 
**Routing key:** `webhook.job.completed`
```json
{
  "event": "job.completed",
  "job_id": "job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f",
  "tenant_id": "tenant_acme_001",
  "status": "COMPLETED",
  "output_format": "pdf",
  "duration_ms": 755,
  "output_size_bytes": 160500,
  "download_url": "https://api.docforge.io/v1/jobs/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/download",
  "occurred_at": "2024-01-01T00:00:00.759Z"
}
```
**Worker cleanup:** Deletes `/tmp/conversions/job_7f3a9b2c/` recursively, Chromium process killed via `SIGTERM` (or returned to warm pool if pool is enabled). Memory freed: ~245MB (85MB Chromium base + 160MB render buffers).

---

## Phase 8: Webhook Delivery

### T+762ms — Webhook Service Consumes Event
**Service:** `webhook-svc` pod (`webhook-svc-deployment-5d8f-r2t7`) 
**Operation:** Consumes from `queue.webhooks` queue. Looks up delivery config:
```sql
SELECT endpoint_url, signing_secret, retry_policy
FROM webhook_configs
WHERE tenant_id = 'tenant_acme_001' AND active = true;
-- Returns: {url: "https://hooks.acme-corp.io/docforge/callback", secret: "whsec_REDACTED", max_retries: 5}
```

### T+768ms — Webhook Service Delivers to Acme Corp Endpoint
**Service:** Webhook Service → `https://hooks.acme-corp.io/docforge/callback` 
**Network boundary:** Internal → Public internet 
**HMAC-SHA256 signature** computed over payload body using `whsec_REDACTED` → `X-DocForge-Signature: sha256=7a3b9c2d...` 

**HTTP POST:**
```
POST /docforge/callback HTTP/1.1
Host: hooks.acme-corp.io
Content-Type: application/json
X-DocForge-Event: job.completed
X-DocForge-Signature: sha256=7a3b9c2d4e5f6a7b8c9d0e1f2a3b4c5d
X-DocForge-Delivery: del_1a2b3c4d5e6f

{...payload as above...}
```

**Acme Corp endpoint responds:** `HTTP 200 OK` at T+812ms (44ms RTT to external endpoint) 
**Webhook delivery recorded:** `INSERT INTO webhook_deliveries (...)` with status `SUCCESS`

---

## Phase 9: Client Polling and Download

### T+2000ms — Client Polls Job Status
(Client polls at 2-second intervals per SDK default) 
**Request:** `GET /v1/jobs/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f` 
**API Gateway → Job Manager:** Internally routes to read path. 
**Job Manager:** Redis cache lookup `GET job:status:job_7f3a9b2c` → **HIT** → returns full status JSON. No DB query needed.

**Response (T+2004ms):**
```json
{
  "job_id": "job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f",
  "status": "COMPLETED",
  "created_at": "2024-01-01T00:00:00.022Z",
  "completed_at": "2024-01-01T00:00:00.755Z",
  "duration_ms": 755,
  "input_format": "html",
  "output_format": "pdf",
  "output_size_bytes": 160500
}
```

### T+2005ms — Client Requests Download URL
**Request:** `GET /v1/jobs/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/download` 
**Job Manager operation:** Generate S3 presigned URL:
```python
url = s3_client.generate_presigned_url(
    'get_object',
    Params={
        'Bucket': 'docforge-outputs',
        'Key': 'tenants/tenant_acme_001/output/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f/invoice_template_q4.pdf',
        'ResponseContentDisposition': 'attachment; filename="invoice_template_q4.pdf"',
        'ResponseContentType': 'application/pdf'
    },
    ExpiresIn=3600  # 1 hour
)
```

**Response:**
```json
{
  "url": "https://storage.docforge.io/docforge-outputs/tenants/tenant_acme_001/output/job_7f3a9b2c.../invoice_template_q4.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-Expires=3600&X-Amz-Signature=...",
  "expires_at": "2024-01-01T01:00:00.000Z",
  "content_type": "application/pdf",
  "size_bytes": 160500
}
```

### T+2010ms — Client Downloads PDF from S3
**Request:** Client HTTP GET to signed URL directly against MinIO/S3 endpoint 
**Network boundary:** Client → S3 (direct, bypasses DocForge API) 
**Bytes transferred:** 160,500 bytes PDF 
**Download time (external):** Varies by client bandwidth — assume ~350ms on 4Mbps connection 
**No DocForge API bandwidth consumed** — S3 serves directly

---

## Timeline Visualization

```
Time →   0ms     50ms    100ms   200ms   300ms   400ms   500ms   600ms   700ms   760ms
         ┃
Client   ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━◉ 202
Gateway  ●━━━◉   (rate limit + auth: T+2–T+14ms)
Auth Svc     ●━━━◉  (key validation: T+5–T+12ms)
Job Mgr           ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━◉  (validate+DB+S3+MQ: T+14–T+68ms)
  ├─ DB Write             ●━━━◉ (T+22–T+28ms)
  ├─ S3 Upload Input         ●━━━━━━━━━━━━━━━━◉ (T+28–T+66ms)
  └─ MQ Publish                               ●◉ (T+66–T+67ms)

RabbitMQ                                        ●━━◉ route (T+68–T+71ms)
Worker                                             ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━◉
  ├─ DB Update PROCESSING                          ●━◉ (T+73ms)
  ├─ S3 Download Input                              ●━━━━━━━◉ (T+80–T+102ms)
  ├─ Chromium Spawn                                         ●━━━━━━━━━━━━━━━━━━◉ (T+102–T+282ms)
  ├─ CDP Connect                                                                ●━◉
  ├─ Page Load + CSS                                                             ●━◉ (T+290–T+302ms)
  ├─ Fetch logo.png (88KB) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●━━━━━━━━◉ (parallel, T+302–T+367ms)
  ├─ Fetch watermark.png (34KB) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━●━━━━━◉ (parallel, T+302–T+333ms)
  ├─ Network Idle + Layout                                                                  ●━◉ (T+370–T+398ms)
  ├─ printToPDF (CDP)                                                                          ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━◉ (T+398–T+688ms)
  ├─ Validate PDF                                                                                                                          ●◉ (T+692ms)
  ├─ S3 Upload Output                                                                                                                       ●━━━━━━━━━━━━━◉ (T+700–T+755ms)
  ├─ DB Update COMPLETED                                                                                                                                  ●◉ (T+755ms)
  └─ MQ ACK + Webhook publish                                                                                                                              ●◉ (T+758–T+759ms)

Webhook Svc                                                                                                                                                  ●━━━━━━━━━━━━◉ (T+762–T+812ms)

Client (poll)        [2000ms]━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━◉ COMPLETED
```

---

## Total Wall-Clock Time Breakdown

| Phase | Duration | Dominant cost |
|---|---|---|
| Client → 202 response | 68ms | S3 input upload (38ms) |
| Queue routing to worker consume | 3ms | AMQP dispatch |
| Worker: DB update + S3 download | 22ms | S3 get (22ms) |
| Chromium spawn | 180ms | Process init (cold start) |
| CDP connect + page load | 20ms | IPC + HTML parse |
| External image fetch (parallel) | 65ms | logo.png download |
| Network idle detection + layout | 28ms | Print media recalc |
| PDF generation (printToPDF) | 290ms | **Dominant: rasterization + compression** |
| PDF validation | 8ms | pdfinfo subprocess |
| S3 output upload | 55ms | 160KB upload |
| DB COMPLETED update + cleanup | 5ms | WAL flush |
| **Total (job acceptance → COMPLETED DB state)** | **~755ms** | |
| Webhook delivery | +53ms | External HTTP RTT |
| Client first polls (2s interval) | **~2004ms** from client perspective | Poll latency dominates UX |

**Key insight:** The 290ms `printToPDF` call is the single largest cost — it's proportional to page complexity and image resolution. A text-only invoice would be ~80ms; a complex multi-page report with high-res charts could be 3–8 seconds.

---

## Network Bytes Transferred Summary

| Boundary | Direction | Bytes |
|---|---|---|
| Client → API Gateway | Inbound | 49,184 |
| Gateway → Auth Service | Internal | 312 + 248 response |
| Job Manager → PostgreSQL | Internal | ~480 (write) |
| Job Manager → S3 (input upload) | Internal | 48,344 |
| Job Manager → RabbitMQ | Internal | 1,240 |
| Gateway → Client (202 response) | Outbound | 340 |
| Worker → PostgreSQL (status update) | Internal | ~220 |
| Worker ← S3 (input download) | Internal | 47,832 |
| Chromium ← external CDN (images) | External inbound | 122,886 |
| Worker → S3 (output upload) | Internal | 161,100 |
| Worker → PostgreSQL (COMPLETED update) | Internal | ~380 |
| Webhook Service → Acme endpoint | External outbound | ~820 |
| Client ← S3 (PDF download via signed URL) | External outbound | 160,500 |
| **Total external egress (DocForge services)** | | **~161,660** |
| **Total internal cluster traffic** | | **~260,000** |

---

## What-If Scenarios

### (a) Chromium Times Out

**Trigger:** The `printToPDF` CDP call does not return within the configured 60-second timeout (e.g., page has infinite animation loop, excessive JS execution, or renderer crash).

**At T+60,398ms:** Worker's CDP timeout fires. Worker sends `Page.stopLoading` command (best-effort) then kills the Chromium process via `SIGKILL`.

Worker writes failure to DB:
```sql
UPDATE jobs
SET status = 'FAILED',
    error_message = 'Chromium CDP timeout after 60000ms during printToPDF',
    updated_at = NOW()
WHERE id = 'job_7f3a9b2c-...';
```

Retry logic evaluates: `retry_count = 0` < `max_retries = 3`. Worker re-publishes message to queue with `retry_count: 1` and adds a 30-second delay (using RabbitMQ dead-letter queue with TTL or delayed message plugin):
```json
{"job_id": "job_7f3a9b2c...", "retry_count": 1, "retry_after_ms": 30000}
```

DB updated: `status = 'PENDING'` (reset for retry), `retry_count = 1`.

A different worker (or same, if it's the only Chromium worker) picks up the message 30 seconds later. If retry 3 also times out, final state becomes `FAILED` permanently and webhook delivers `event: job.failed` with `error: "Max retries exceeded: Chromium timeout"`.

**Cleanup:** Input file remains in S3 for 48 hours (TTL lifecycle rule), then deleted. Output S3 key is never written. All temp files in `/tmp/conversions/job_7f3a9b2c/` deleted by cleanup goroutine.

---

### (b) S3 Output Upload Fails

**Trigger:** At T+700ms, worker attempts S3 PUT for output PDF but MinIO returns `503 Service Unavailable` (cluster overload or rolling restart).

**Worker behavior:** S3 client configured with exponential backoff — retries 3 times at 100ms, 200ms, 400ms intervals. If all 3 S3-level retries fail, worker transitions to job-level failure handling.

**Critical decision point:** The PDF bytes are valid and exist in `/tmp`. Worker has already done the expensive work. However, it **cannot ACK the RabbitMQ message** without confirming durable storage of the output.

Worker issues `basic.nack(delivery_tag=4829, requeue=true)` — message returns to queue head. Job status is reset to `PENDING` in DB. Worker increments `retry_count`. The PDF bytes in `/tmp` are lost when the worker cleans up (no local persistence between attempts). Next worker to consume must re-execute the entire conversion.

**Improvement opportunity:** An intermediate step where the worker writes the PDF to a shared volume or staging S3 prefix before marking COMPLETED — allowing resume without full re-render. Not implemented in base architecture but listed in the roadmap as an optimization for expensive long-running conversions.

---

### (c) User Cancels at T+500ms

**Trigger:** At T+500ms, Acme Corp's backend sends `DELETE /v1/jobs/job_7f3a9b2c-d14e-4f81-a8c0-1e2b3c4d5e6f`.

**At T+500ms:** The job is in `PROCESSING` state — Chromium is mid-way through `printToPDF` (~102ms into the 290ms render).

Job Manager receives cancellation request:
1. Validates ownership: `WHERE id = ... AND tenant_id = 'tenant_acme_001'` → PASS
2. Checks state: `PROCESSING` — cancellation of in-flight jobs is supported but best-effort.
3. Writes cancellation intent to Redis: `SET job:cancel:job_7f3a9b2c 1 EX 300`
4. Updates DB: `SET status = 'CANCELLING'` (transient state)
5. Returns `202 Accepted` — cancellation is asynchronous

**Worker cancellation check:** Worker polls Redis cancel key every 250ms during long operations (Chromium render). At T+750ms poll (250ms into render), worker detects `job:cancel:job_7f3a9b2c = 1`.

Worker action:
1. Send `Target.closeTarget` CDP command → Chromium terminates render
2. Kill Chromium process
3. Update DB: `SET status = 'CANCELLED', completed_at = NOW()`
4. Issue `basic.ack` to RabbitMQ (prevent re-delivery — we don't want to restart a cancelled job)
5. Delete temp files
6. Publish webhook: `event: job.cancelled`
7. Do **not** write any output to S3

**Client polls at T+2000ms:** Sees `status: CANCELLED`. No download URL available. No usage units billed (cancellation policy: no charge if cancelled before COMPLETED state is written).

**Edge case:** If Chromium finishes at T+688ms before the worker's T+750ms cancellation poll, the job will have already written output to S3 and the cancellation check finds it too late. In this case, the worker detects the cancel flag *after* S3 upload but *before* DB COMPLETED write. It proceeds to delete the output S3 object and marks status `CANCELLED`. The user does not receive a download URL even though the PDF was momentarily produced. This race window is acceptable — the alternative (holding a lock across the entire render) would introduce unacceptable contention.

---

## Appendix: Document Metadata

| Property | Value |
|---|---|
| Total Sections | 10 |
| Word Count | ~38700 |
| Target Platform | Kubernetes (EKS/GKE) |
| Primary Language | Node.js (API), Go (Workers), Python (Converters) |
| Primary Database | PostgreSQL 15+ |
| Message Queue | RabbitMQ 3.12+ (quorum queues) |
| Object Storage | S3-compatible (AWS S3 / MinIO) |
| Cache | Redis 7+ (cluster mode) |
| Observability | OpenTelemetry + Prometheus + Grafana + Loki |
| Container Runtime | containerd via Kubernetes |

---

*This document is part of the DocForge technical documentation suite. For product strategy, market analysis, and business model details, refer to DocForge_Product_Architecture.md.*
