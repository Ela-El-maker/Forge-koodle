# Forge Documentation System

## Purpose
Define Forge as a single-tenant, self-hosted, containerized distributed file conversion system and provide a coherent documentation entrypoint for implementation.

## Scope Baseline
- Current scope: one logical tenant (single installation owner).
- Deployment model: self-hosted containers.
- Architecture style: distributed components with clean service boundaries.
- Not in scope now: SaaS billing, multi-tenant isolation, enterprise compliance programs, complex RBAC.
- Kept by design: extensibility, cloud-ready deployment options, versioned contracts.

## Documentation Taxonomy
- `product/`: what Forge is, who it is for, and what it intentionally does not include.
- `architecture/`: system components, boundaries, data flow, state transitions, and deployment model.
- `engineering/`: principles, naming, compatibility, and design/development patterns.
- `sdlc/`: branch, PR, release, rollback, and migration processes.
- `testing/`: quality strategy and test gates.
- `devops/`: CI/CD, artifacts, environment promotion, container/IaC standards.
- `security/`: practical security model for self-hosted single-tenant operation.
- `operations/`: monitoring, SLOs, backups, DR, and cost/capacity operations.
- `governance/`: lightweight ownership and decision process.

## Required Reading Order
1. `docs/product/vision.md`
2. `docs/product/non-goals.md`
3. `docs/architecture/system-overview.md`
4. `docs/architecture/service-boundaries.md`
5. `docs/architecture/communication-model.md`
6. `docs/architecture/job-lifecycle.md`
7. `docs/architecture/job-state-machine.md`
8. `docs/architecture/physical-deployment.md`
9. `docs/architecture/data-model.md`
10. `docs/glossary.md`

## Documentation Rules
- Any architecture-impacting change must update affected docs.
- Terminology must match `docs/glossary.md`.
- If a future-oriented section is included, it must be explicitly marked as future scope.
