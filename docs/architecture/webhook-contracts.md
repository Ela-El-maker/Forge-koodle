# Webhook Contracts

## Purpose
Define optional outbound webhook delivery for job lifecycle events.

## Current Scope
Webhook support is optional and instance-configured. It is not tied to SaaS account models.

## Event Types
- `job.succeeded`
- `job.failed`
- `job.cancelled`

## Payload Contract
- `id`
- `type`
- `timestamp`
- `jobId`
- `data`

## Security and Delivery
- HMAC signature over raw payload body.
- Timestamp-based replay window.
- Exponential backoff with bounded retry budget.
- Idempotency by unique delivery `id`.
