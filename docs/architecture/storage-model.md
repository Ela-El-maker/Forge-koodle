# Storage Model

## Purpose
Define where Forge stores metadata, queue state, and file artifacts.

## Data Classes
- Metadata: job records, events, converter profiles, webhook config.
- Binary objects: inputs (optional) and outputs (artifacts).
- Queue messages: async execution requests.

## Storage Mapping
- Database: metadata and canonical job state.
- Object storage: artifact files and optional input snapshots.
- Queue broker: delivery and redelivery of execution messages.

## Consistency Rules
- Database is source of truth for lifecycle state.
- Artifact writes must be confirmed before `SUCCEEDED` state transition.
- Queue message ack occurs only after durable state progress.

## Retention and Cleanup
- Artifact retention is installation-configured.
- Expired artifacts are removed by scheduled cleanup.
- Job metadata retention is longer than artifact retention to preserve traceability.
