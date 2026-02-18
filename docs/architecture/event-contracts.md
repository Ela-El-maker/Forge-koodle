# Event Contracts

## Purpose
Define internal lifecycle events used for observability, optional integrations, and deterministic state tracing.

## Event Catalog
- `job.received`
- `job.queued`
- `job.started`
- `job.succeeded`
- `job.failed`
- `job.cancelled`

## Envelope Fields
- `eventId`
- `eventType`
- `eventVersion`
- `jobId`
- `occurredAt`
- `traceId`
- `payload`

## Delivery Semantics
- At-least-once delivery.
- Ordering guaranteed per `jobId` key.
- Consumers must deduplicate by `eventId`.

## Versioning
- Additive changes allowed within same version.
- Breaking changes require new `eventVersion` and compatibility overlap window.
