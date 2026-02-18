# Plugin SDK Contract

## Purpose
Define stable adapter interfaces for integrating conversion engines.

## Canonical Interface
- `initialize(context)`
- `validate(request)`
- `convert(request)`
- `shutdown()`

## Request Contract (Normalized)
- input format
- output format
- input location/reference
- conversion options
- timeout budget

## Response Contract (Normalized)
- success/failure status
- artifact descriptor(s)
- classified error code (if failure)
- execution diagnostics (duration, engine identifier)

## Compatibility Rules
- SDK uses semantic versioning.
- Adapter declares supported SDK range.
- Breaking SDK changes require migration guidance.
