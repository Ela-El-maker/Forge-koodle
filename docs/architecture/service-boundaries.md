# Service Boundaries

## Purpose
Define exactly what each component does, what it calls, and what calls it.

## Component Responsibility Matrix
| Component | Called By | Calls | Why Interaction Exists | Data Exchanged |
|---|---|---|---|---|
| API Service | Client | Database, Queue, Object Storage metadata | Intake requests and expose control-plane APIs | Job spec, idempotency key, job state, artifact metadata |
| Queue | API Service, Worker Service | N/A | Durable async handoff for execution | Job execution message |
| Worker Service | Queue | Database, Object Storage, Converter Adapter | Perform conversion and update lifecycle state | Job payload, state transitions, artifact references, error details |
| Converter Adapter | Worker Service | Converter Engine | Standardize engine interaction | Normalized conversion request/response |
| Converter Engine | Converter Adapter | N/A | Actual format transformation | Input file bytes, output bytes, process status |
| Database | API/Worker | N/A | Source of truth for job state and metadata | Job records, state transitions, audit timestamps |
| Object Storage | Worker/API (metadata/read) | N/A | Persist conversion artifacts | Input/output blobs and object keys |
| Observability | All services | N/A | Operability and diagnostics | Logs, metrics, traces |

## Dependency Constraints
- API cannot bypass queue to invoke worker.
- Worker cannot bypass database when changing state.
- Converter engine access is mediated by adapter only.
- Client cannot access internal components directly.
