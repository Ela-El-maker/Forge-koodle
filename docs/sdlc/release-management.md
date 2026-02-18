# Release Management

## Purpose
Define how Forge releases are planned, approved, and promoted safely.

## What This Document Contains
Release types, cadence, gating rules, promotion sequence, and closure checks.

## Structured Outline
### 1. Release Types
- Regular release: scheduled feature and reliability improvements.
- Patch release: urgent bug or security fix.
- Emergency hotfix release: critical production incident response.

### 2. Release Planning and Readiness
- Confirm required tests and policy checks are green.
- Confirm docs and RFC links for architecture-impacting changes.
- Confirm rollback path and operational readiness.

### 3. Promotion Flow
- Promote immutable artifacts through `dev -> staging -> prod`.
- Production promotions require explicit approval.
- Canary rollout is default; blue/green for high-risk changes.

### 4. Release Closure
- Verify post-release SLI/SLO and error budgets.
- Publish release notes and known issue updates.
- Record follow-up actions for any temporary mitigations.
