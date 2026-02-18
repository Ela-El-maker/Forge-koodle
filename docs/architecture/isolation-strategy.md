# Isolation Strategy

## Purpose
Define practical isolation controls for a self-hosted single-tenant deployment.

## Isolation Layers
- Process isolation: API, worker, queue, database, and storage run as separate services.
- Converter isolation: conversion engines run in constrained runtime contexts.
- Network isolation: only API is externally exposed; internal services use private networking.
- Data isolation: metadata and artifacts separated by storage class and access policy.

## Safeguards
- Resource quotas for converter execution.
- Restricted filesystem paths for conversion workloads.
- Restricted outbound network access for converters.
- Secrets scoped per service role.

## Validation
- Startup health checks for every service.
- Periodic runtime checks for policy drift (network, permissions, limits).
