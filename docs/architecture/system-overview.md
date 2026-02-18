# System Overview

## Purpose
Provide a complete, implementation-ready mental model of Forge from request intake to artifact retrieval.

## Scope
Forge is a single-tenant, self-hosted, containerized distributed conversion system. It is architected for future expansion but currently optimized for one installation owner.

## System Skeleton (Text Diagram)
```text
[Client]
   |
   | HTTP (sync)
   v
[API Service] -----> [Job Database]
   |                    ^
   | enqueue (async)    |
   v                    | status updates
[Queue] ------------> [Worker Service] ---> [Converter Adapter] ---> [Converter Engine]
                           |                      |
                           | write output         | errors/stdout/exit
                           v                      v
                      [Object Storage] <---- [Worker Service]
                           ^
                           |
                     artifact fetch URL
                           |
                         [Client]

Cross-cutting: [Observability Stack] receives logs/metrics/traces from API, Worker, Queue, DB, Storage.
```

## Core Components
- API Service: validates requests, creates jobs, exposes status/results endpoints.
- Job Database: source of truth for job metadata and state.
- Queue: durable decoupling between submission and execution.
- Worker Service: claims queued jobs, executes conversion tasks, updates job state.
- Converter Adapter/Engine: pluggable execution contract for conversion tools.
- Object Storage: stores conversion artifacts and optional input snapshots.
- Observability Stack: centralized logs, metrics, and traces.

## Synchronous vs Asynchronous Boundary
- Synchronous path: client-to-API interactions (submit, status, result metadata retrieval).
- Asynchronous path: queue-to-worker conversion execution and completion signaling.
- Boundary rationale: conversion time is variable and potentially long-running.

## End-to-End Intent
Every job is durable, traceable, and recoverable. A job may succeed, fail with retries, fail terminally, or be cancelled. Output retrieval remains decoupled from conversion execution.
