# Physical Deployment

## Purpose
Define how Forge is deployed in a self-hosted container environment.

## Baseline Deployment Model
Forge runs as containers on a single host or small cluster:
- `api-service`
- `worker-service` (one or more replicas)
- `queue` (durable broker)
- `database`
- `object-storage`
- `observability` (logs/metrics/traces)

## Deployment Diagram (Text)
```text
+-------------------------------------------------------+
| Host or Cluster                                       |
|                                                       |
|  [Ingress] -> [API Service]                           |
|                    |                                  |
|                    +--> [Database]                    |
|                    +--> [Queue]                       |
|                                                       |
|  [Worker Service x N] <--- [Queue]                    |
|          |                                            |
|          +--> [Converter Engine Runtime]              |
|          +--> [Object Storage]                        |
|          +--> [Database]                              |
|                                                       |
|  [Observability Stack] <- logs/metrics/traces --------+
+-------------------------------------------------------+
```

## Network Boundaries
- Ingress exposed only to API Service.
- Worker, Queue, Database, and Storage are internal-only network endpoints.
- Converter runtime has restricted egress by default.

## Cloud-Ready Posture
Current deployment is self-host-first. Container packaging and explicit service boundaries keep migration to cloud infrastructure possible later without contract changes.
