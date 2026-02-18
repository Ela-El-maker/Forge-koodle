# CI Test Gates

## Purpose
Define mandatory test and policy gates that must pass before merge and release.

## What This Document Contains
PR, mainline, and release gate requirements with ownership and override policy.

## Structured Outline
### 1. Pull Request Gates
- Lint and formatting checks.
- Unit test baseline.
- Contract schema validation.
- Security and dependency checks.
- Documentation impact check for architecture-affecting changes.

### 2. Mainline Gates
- Integration test suite.
- Contract compatibility checks against current contracts.
- Build reproducibility checks.

### 3. Release Gates
- End-to-end scenario validation.
- Load baseline regression checks.
- Change management and rollback readiness validation.

### 4. Override Policy
- Overrides require explicit approval by designated maintainers.
- Every override must include reason, risk, and follow-up action.
