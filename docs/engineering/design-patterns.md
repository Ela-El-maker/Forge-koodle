# Design Patterns

## Purpose
Define approved architecture and implementation patterns for Forge and establish clear usage boundaries.

## What This Document Contains
Pattern catalog with usage intent, selection criteria, and anti-pattern guidance.

## Structured Outline
### 1. Hexagonal Architecture
Use for service design so domain logic is isolated from transport, storage, and external systems.

### 2. Clean Boundaries and Anti-Corruption Layers
Use adapters or translators when crossing service boundaries to prevent leakage of internal models.

### 3. Adapter Pattern for Converters
Use converter adapters behind a stable plugin contract so engines can be added or replaced without changing upstream orchestration.

### 4. Queue-Based Worker Pattern
Use durable queues to decouple API ingress from long-running conversion execution.

### 5. Circuit Breaker and Timeout Pattern
Use for all non-local calls (queue, storage, auth, webhooks) to prevent cascading failures.

### 6. Saga-Like Job Lifecycle Control
Use orchestrated state transitions with compensating actions for partial failures in multi-step job flows.

### 7. Event-Driven Communication
Use domain events for state propagation and integration points while keeping synchronous APIs focused on control operations.

### 8. Idempotent Command Handling
Use deduplication keys and state checks to make retries safe for submissions, transitions, and notifications.

### 9. Repository Pattern for Complex Persistence
Use repository abstraction where query or persistence complexity would otherwise leak into domain logic.

### 10. Dependency Injection Standards
Use constructor-based dependency injection to improve testability, composability, and boundary clarity.
