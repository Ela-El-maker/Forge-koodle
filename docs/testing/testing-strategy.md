# Testing Strategy

## Purpose
Define how Forge validates correctness, reliability, and security throughout delivery.

## What This Document Contains
Testing philosophy, test pyramid ownership, risk-based depth, and release confidence criteria.

## Structured Outline
### 1. Testing Philosophy
- Optimize for confidence in job lifecycle correctness, contract stability, and operational resilience.
- Prefer deterministic and repeatable tests.

### 2. Test Pyramid
- Unit tests validate isolated logic.
- Integration tests validate component interactions.
- Contract tests validate API/event compatibility.
- End-to-end, load, and chaos tests validate production behavior.

### 3. Risk-Based Prioritization
- Prioritize tests for critical paths: job submission, state transitions, artifact delivery, and webhook reliability.
- Security-sensitive paths require dedicated testing in every release cycle.

### 4. Release Confidence Gates
- Required CI gates must pass before merge and release.
- Release candidates require performance and resilience regression checks.
