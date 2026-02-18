# Communication Model

## Purpose
Define protocol and reliability behavior between Forge components.

## Interaction Types
- Sync HTTP:
  - Client -> API: submit job, query status, fetch artifact metadata.
- Async Queue Messages:
  - API -> Queue: enqueue execution request.
  - Queue -> Worker: deliver job for processing.
- Internal Data Calls:
  - API/Worker -> Database
  - Worker -> Object Storage

## Sync vs Async Map
```text
SYNC:  Client <-> API <-> Database
ASYNC: API -> Queue -> Worker -> (Converter, Storage, Database)
```

## Reliability Semantics
- Submission is acknowledged only after job metadata is persisted.
- Queue delivery is at-least-once.
- Worker behavior is idempotent on duplicate deliveries.
- Job state updates are monotonic and validated by transition rules.

## Timeouts and Safeguards
- API request timeout for control-plane calls.
- Worker execution timeout per conversion attempt.
- Queue visibility/ack timeout aligned with worker processing model.
- Storage upload timeout and retry with bounded attempts.

## Failure and Retry Discipline
- Retry only transient classes (queue/connectivity/temporary engine failure).
- Retry budget is bounded per job.
- Non-transient failures transition job to terminal failure.
