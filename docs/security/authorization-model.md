# Authorization Model

## Purpose
Define practical authorization rules for the initial single-tenant Forge scope.

## Current Scope
- Single installation owner domain.
- No multi-tenant authorization model.
- No complex role hierarchy required in initial phase.

## Access Control Model
- API-level capability scopes are simple and explicit (for example: submit jobs, read jobs, manage webhooks).
- Internal services use least-privilege access to only required resources.

## Enforcement Points
- API Service enforces request-level authorization.
- Worker enforces execution constraints and cannot perform admin-only actions.
- Storage and database credentials are scoped per service identity.

## Future Expansion Note
If multi-user or multi-tenant operation is added later, authorization model evolution must be introduced as a versioned design change.
