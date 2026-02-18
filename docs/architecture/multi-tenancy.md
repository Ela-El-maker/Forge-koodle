# Single-Tenancy and Future Expansion

## Purpose
Document current single-tenant scope and define clean boundaries for optional future multi-tenant evolution.

## Current Model (Authoritative)
- Forge runs as a single logical tenant per installation.
- All jobs and artifacts belong to one installation owner.
- No billing, organization hierarchy, or tenant-level quotas in current scope.

## Why This Is Intentional
- Keeps architecture lightweight and implementation-ready.
- Avoids premature complexity in authz, data partitioning, and operations.

## Future Expansion Guardrails
- Keep identifiers and contracts neutral so tenant fields can be added later.
- Keep storage keys and APIs versioned for additive evolution.
- Any move to multi-tenancy requires explicit RFC and compatibility plan.
