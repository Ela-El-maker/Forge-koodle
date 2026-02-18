# Versioning Policy

## Purpose
Define consistent versioning rules for APIs, schemas, plugins, and release artifacts.

## What This Document Contains
SemVer policy, bump rules, release tagging requirements, and cross-artifact compatibility constraints.

## Structured Outline
### 1. Version Domains
- API contracts (`openapi/`) use explicit versioned paths.
- Schema contracts (`schemas/`) use versioned identifiers.
- Platform releases use tagged repository versions.

### 2. SemVer Bump Rules
- Patch: backward-compatible fixes.
- Minor: backward-compatible additions.
- Major: breaking contract or behavior changes.

### 3. Release Tagging and Metadata
- Tags follow `vMAJOR.MINOR.PATCH`.
- Release notes are required for every tag.
- Tag must map to immutable artifact versions.

### 4. Compatibility Coupling
- Breaking API changes require major version increment and migration guide.
- Schema breaking changes require versioned schema and compatibility plan.
- Deprecations require documented overlap windows.
