# Repository Structure

## Purpose
Define the long-term repository structure for Forge and establish governance for what each top-level directory can and cannot contain.

## What This Document Contains
A directory governance matrix covering intent, allowed contents, exclusions, and evolution expectations.

## Structured Outline
### 1. Design Principles
Forge uses a monorepo structure optimized for documentation-first architecture work, clear ownership boundaries, and scalable SDLC automation.

### 2. Top-Level Directory Governance Matrix
| Path | Why It Exists | What Belongs There | What Does Not Belong There | Evolution Model |
|---|---|---|---|---|
| `docs/` | Single source of truth for product, architecture, and process decisions | Product, architecture, engineering, SDLC, testing, devops, security, operations, governance docs | Scripts, deployment manifests, implementation code | Expands as an internal architecture handbook with ownership and freshness SLAs |
| `src/` | Future implementation root | Services, libraries, SDKs, interfaces | Architecture writeups, infra code, RFCs | Starts empty, then evolves into domain-oriented packages |
| `deployment/` | Runtime deployment descriptors and packaging | Helm/Kustomize manifests, release overlays, deployment descriptors | Terraform modules, business logic source code | Evolves into environment-specific deployment strategy and release automation |
| `scripts/` | Repeatable repository automation entry points | Bootstrap scripts, validation scripts, CI utility scripts | One-off throwaway experiments, runtime service code | Matures into stable script interfaces used by CI/CD and contributors |
| `tests/` | Platform-level and cross-service test assets | Contract fixtures, end-to-end test suites, load and chaos scenarios | Unit tests tightly bound to a single package in `src/` | Expands into a full cross-service test pyramid |
| `.github/` | Repository automation and governance enforcement | Workflows, templates, CODEOWNERS, policy checks | Product/architecture content | Becomes the policy enforcement layer for SDLC and documentation quality |
| `config/` | Versioned non-secret configuration baselines | Config templates, environment schemas, policy defaults | Secrets, private keys, unreviewed local configs | Evolves toward typed config schemas and validation gates |
| `infra/` | Infrastructure-as-Code system boundary | Terraform/Pulumi modules, environment stacks, policy-as-code | Deployment manifests, app source code | Scales from single-region baseline to multi-region stacks |
| `tools/` | Internal engineering tooling | CLI utilities, doc validators, schema validators | Runtime product services | Evolves into versioned internal platform tools |
| `rfcs/` | Architecture and engineering decision record system | Proposed/accepted/rejected RFCs and templates | Operational runbooks, ad hoc notes | Becomes authoritative historical decision archive |
| `openapi/` | Public API contract source | Versioned OpenAPI specs and examples | Generated SDK binaries, app code | Evolves with API versions and deprecation records |
| `schemas/` | Data and event contract source | JSON Schema/Avro/Protobuf contracts for events and webhooks | DB migrations, implementation classes | Enables strict contract testing and compatibility checks |
| `runbooks/` | Operational execution playbooks | Incident, rollback, DR, on-call procedures | Architecture rationale or product strategy docs | Expands with operational maturity and incident learnings |

### 3. Growth Rules
- Add new top-level directories only through RFC.
- Every directory must have ownership and review policy.
- Structure changes must include migration guidance for existing paths.

### 4. Ownership and Enforcement
- CODEOWNERS enforces path-level review.
- CI governance checks block undocumented structural changes.
- Quarterly architecture review audits directory hygiene.
