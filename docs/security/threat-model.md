# Threat Model

## Purpose
Define realistic threats for a self-hosted single-tenant Forge deployment and the baseline controls used to mitigate them.

## Protected Assets
- Input files and output artifacts.
- Job metadata and state history.
- API credentials and service secrets.
- Host/container runtime integrity.

## Primary Threats
- Malicious or malformed input files triggering unsafe converter behavior.
- Unauthorized API usage via leaked credentials.
- Internal lateral movement from over-permissive service credentials.
- Data leakage via logs or artifact misconfiguration.
- Resource exhaustion from unbounded conversion workload.

## Trust Boundaries
- External client to API ingress boundary.
- Internal service boundary between API/Worker and queue/database/storage.
- Worker boundary to converter runtime sandbox.

## Baseline Mitigations
- Input validation and converter sandboxing.
- Least-privilege credentials per service.
- Internal network isolation for non-API services.
- Structured logging with sensitive-field redaction.
- Timeouts, resource limits, and bounded retries for workloads.
