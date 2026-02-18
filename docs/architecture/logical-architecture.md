# Logical Architecture

## Purpose
Define service responsibilities, ownership boundaries, and dependency direction.

## Logical Domains
- Control Plane:
  - API Service
  - Job metadata and state transitions
- Execution Plane:
  - Queue
  - Worker Service
  - Converter Adapter and Engine
- Data Plane:
  - Database
  - Object Storage
- Operability Plane:
  - Logging, metrics, tracing, alerting

## Dependency Direction
```text
Client -> API -> (Database, Queue)
Queue -> Worker -> (Converter Adapter -> Converter Engine)
Worker -> (Database, Object Storage)
API -> (Database, Object Storage metadata)
All services -> Observability
```

## Boundary Rules
- API never performs conversion work.
- Worker never accepts external client traffic.
- Converter engines never write directly to database.
- Queue is the only asynchronous handoff channel for job execution.
- Database is the source of truth for job state.

## Anti-Circularity Rules
- API depends on Worker only indirectly via queue/state.
- Worker does not call API to transition state.
- Converters do not call API or Queue directly.
