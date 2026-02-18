# Job Lifecycle

## Purpose
Define end-to-end execution flow from request submission to result retrieval.

## Request -> Processing -> Response Flow
```text
1) Client submits conversion request to API.
2) API validates request and creates job record in Database.
3) API enqueues job message to Queue.
4) Worker claims job from Queue.
5) Worker loads input and executes Converter Adapter/Engine.
6) Worker stores output artifact in Object Storage.
7) Worker updates final job state in Database.
8) Client polls API for status and retrieves artifact reference when complete.
```

## Stage Ownership
- API owns validation, job creation, enqueue, and status/result endpoints.
- Queue owns delivery durability and redelivery behavior.
- Worker owns execution, retry behavior, artifact persistence, and final status updates.
- Database owns lifecycle source-of-truth state.

## Cancellation Behavior
- If job is `QUEUED`, cancellation marks job `CANCELLED` and prevents execution.
- If job is `RUNNING`, cancellation sends stop signal to worker task; terminal state becomes `CANCELLED` if stop is successful, otherwise normal failure rules apply.

## Failure Modes
- Validation failure: terminal failure before queue.
- Queue failure: submission fails or enters retryable enqueue path.
- Conversion failure: retryable or terminal based on classified error.
- Storage failure: retryable with bounded attempts.

## Recovery
- Worker crash before ack: queue redelivery occurs.
- Duplicate delivery: idempotent worker logic prevents duplicate artifact/state corruption.
