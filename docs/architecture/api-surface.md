# API Surface

## Purpose
Define the external control-plane API exposed by Forge.

## Resource Domains
- Jobs
- Job status
- Job artifacts
- Optional webhooks configuration

## Endpoint Groups
- `POST /v1/jobs`: submit conversion job.
- `GET /v1/jobs/{jobId}`: retrieve job state and metadata.
- `GET /v1/jobs/{jobId}/artifacts`: list output artifacts.
- Optional webhook endpoints for local administration.

## Sync Contract
- Job submission returns quickly after durable enqueue path is established.
- Long-running conversion is never held on request thread.

## Compatibility Commitments
- Backward-compatible additive changes preferred.
- Breaking changes require API version increment and migration notes.
