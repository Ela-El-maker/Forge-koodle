# Authentication Model

## Purpose
Define how Forge authenticates API clients and internal service calls in a self-hosted single-tenant deployment.

## Identity Types
- API client identity (human or local automation).
- Internal service identity for service-to-service calls.

## Authentication Approach
- External API uses API key or bearer token configured by the installation owner.
- Internal calls use service credentials/secrets scoped per service role.

## Credential Lifecycle
- Credentials are generated and stored through local secret management.
- Rotation is supported without downtime via overlap windows.
- Revocation immediately blocks future requests.

## Validation Rules
- Every authenticated request is validated at API boundary.
- Failed authentication returns explicit 401/403 semantics.
