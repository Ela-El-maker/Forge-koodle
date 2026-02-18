# Data Model

## Purpose
Define core data entities and relationships used by Forge.

## Core Entities
- `Job`: conversion request, state, timestamps, retry counters, converter selection.
- `Artifact`: output metadata (object key, content type, size, checksum).
- `ConverterProfile`: supported input/output and execution constraints.
- `WebhookSubscription` (optional): callback endpoint + signing secret.
- `JobEvent`: immutable state transition or lifecycle event record.

## Relationship Model
- One job can have zero or many artifacts.
- One job can emit many job events.
- One converter profile can be referenced by many jobs.

## Storage Keys
- `job_id`: stable unique job identifier.
- `artifact_id`: stable unique artifact identifier.
- `event_id`: stable unique lifecycle event identifier.

## Retention Policy (Initial)
- Job metadata: retained for operational debugging window.
- Artifacts: configurable TTL per installation.
- Events/log metadata: retained based on storage budget and observability needs.

## Evolution Rules
- Additive schema change preferred.
- Breaking schema change requires migration plan and compatibility window.
