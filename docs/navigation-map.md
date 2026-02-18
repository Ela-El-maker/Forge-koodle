# Documentation Navigation Map

## Purpose
Provide a practical navigation system for learning Forge and operating it safely.

## What This Document Contains
Recommended reading order, document dependency map, category classification, and evolution policy.

## Structured Outline
### 1. Recommended Reading Order for New Engineers
1. `docs/README.md`
2. `docs/product/vision.md`
3. `docs/product/non-goals.md`
4. `docs/architecture/system-overview.md`
5. `docs/architecture/service-boundaries.md`
6. `docs/architecture/communication-model.md`
7. `docs/architecture/job-lifecycle.md`
8. `docs/architecture/job-state-machine.md`
9. `docs/architecture/physical-deployment.md`
10. `docs/architecture/data-model.md`
11. `docs/glossary.md`

### 2. How Documents Connect
- Product docs define what Forge is and is not.
- Architecture docs define components and end-to-end behavior.
- Engineering docs define design and implementation constraints.
- SDLC/testing/devops docs define delivery safety.
- Security and operations docs define runtime controls and reliability.
- Governance docs define lightweight ownership and change process.

### 3. Foundational vs Operational vs Governance
- Foundational: `docs/product/*`, `docs/architecture/*`, `docs/engineering/*`, `docs/glossary.md`.
- Operational: `docs/testing/*`, `docs/devops/*`, `docs/operations/*`, `runbooks/*`.
- Governance: `docs/governance/*`, `docs/sdlc/rfc-process.md`, `rfcs/*`.

### 4. Documentation Evolution Model
- Phase 0: establish clear system blueprint and terminology.
- Phase 1: lock API/event contracts and state model.
- Phase 2: enforce doc quality and consistency checks in CI.
- Phase 3: add optional deployment variants while keeping core contracts stable.
- Phase 4: quarterly review for accuracy and drift control.
