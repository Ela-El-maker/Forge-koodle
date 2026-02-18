# Branching Strategy

## Purpose
Define a scalable branch model that supports frequent integration and controlled production releases.

## What This Document Contains
Trunk-based branch taxonomy, merge rules, branch lifetime limits, and release branch exceptions.

## Structured Outline
### 1. Branch Model
- Primary model: trunk-based development using `main` as integration branch.
- Feature branches are short-lived and must merge quickly.

### 2. Branch Categories
- `main`: always releasable.
- `feature/*`: scoped work for one change set.
- `hotfix/*`: urgent production corrections.
- `release/*`: temporary stabilization branches only when required.

### 3. Branch Lifetime and Hygiene
- Feature branches should remain short-lived.
- Long-lived divergence from `main` is disallowed without explicit approval.

### 4. Merge Requirements
- Required checks must pass before merge.
- Review and CODEOWNERS approvals are mandatory.
- Squash merge is default unless history preservation is needed.
