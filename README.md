# Forge

Forge is a documentation-first, cloud-agnostic distributed file conversion platform.

## Repository Purpose

This repository defines Forge's product architecture, engineering standards, SDLC controls, operational posture, and governance model before implementation code is introduced.

## Top-Level Structure

- `docs/`: Product, architecture, engineering, SDLC, testing, devops, security, operations, governance handbooks.
- `src/`: Implementation code.
- `deployment/`: Runtime deployment manifests and release packaging assets.
- `scripts/`: Repeatable automation entry points.
- `tests/`: Cross-service and platform-level test assets.
- `.github/`: CI/CD and repository governance automation.
- `config/`: Versioned non-secret configuration schemas and defaults.
- `infra/`: Infrastructure-as-code modules and environment stacks.
- `tools/`: Internal tooling for validation, generation, and quality controls.
- `rfcs/`: Decision proposals and accepted/rejected architecture records.
- `openapi/`: Public API contracts.
- `schemas/`: Versioned event/webhook/data schemas.
- `runbooks/`: Operational playbooks for incidents and recovery.

