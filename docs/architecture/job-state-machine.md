# Job State Machine

## Purpose
Define canonical job states and legal transitions.

## State Set
- `RECEIVED`
- `VALIDATING`
- `QUEUED`
- `RUNNING`
- `SUCCEEDED`
- `FAILED_RETRYABLE`
- `FAILED_TERMINAL`
- `CANCELLED`

## State Diagram (Text)
```text
RECEIVED -> VALIDATING -> QUEUED -> RUNNING -> SUCCEEDED
                          |          |
                          |          +--> FAILED_RETRYABLE -> QUEUED
                          |                               
                          +--> FAILED_TERMINAL

QUEUED -> CANCELLED
RUNNING -> CANCELLED
FAILED_RETRYABLE -> FAILED_TERMINAL (retry budget exhausted)
```

## Transition Rules
- `RECEIVED -> VALIDATING`: request accepted and persisted.
- `VALIDATING -> QUEUED`: payload and converter selection valid.
- `VALIDATING -> FAILED_TERMINAL`: invalid request or unsupported conversion.
- `QUEUED -> RUNNING`: worker claim successful.
- `RUNNING -> SUCCEEDED`: output persisted and metadata committed.
- `RUNNING -> FAILED_RETRYABLE`: transient execution/storage failure.
- `FAILED_RETRYABLE -> QUEUED`: retry attempt approved.
- `FAILED_RETRYABLE -> FAILED_TERMINAL`: retry budget exhausted.
- `QUEUED|RUNNING -> CANCELLED`: valid cancellation request.

## Invariants
- Terminal states: `SUCCEEDED`, `FAILED_TERMINAL`, `CANCELLED`.
- Terminal states are immutable except for diagnostics metadata.
- A job cannot return to `RUNNING` from a terminal state.
