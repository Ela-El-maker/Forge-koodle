# Plugin Architecture

## Purpose
Define converter extensibility through adapters without coupling core job orchestration to specific engines.

## Plugin Model
- Worker orchestrates conversion through a Converter Adapter.
- Adapter translates Forge conversion request into engine-specific invocation.
- Engine performs transformation and returns output + diagnostics.

## Why Adapter Boundary Exists
- Swappable conversion engines.
- Unified error taxonomy and timeout handling.
- Stable worker logic independent of engine-specific details.

## Execution Flow
```text
Worker -> Adapter.validate(request)
Worker -> Adapter.convert(request)
Adapter -> Engine process execution
Engine -> Adapter normalized result
Adapter -> Worker normalized success/failure
```

## Safety and Isolation
- Converters run with restricted filesystem and network permissions.
- Resource limits (CPU/memory/time) are enforced per conversion attempt.
