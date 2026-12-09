# Roadmap

**Status:** In Progress

| Phase | Owner | Deliverable | Status | Dependency |
| --- | --- | --- | --- | --- |
| 0 | Integration Lead | Repository Control Foundation | Complete | None |
| 1 | Workstream A | Source discovery and governed inventory | Proposed | Foundation commit |
| 1 checkpoint | Workstream A, approved by Integration Lead | Data Contract v1 | Blocked | Governed source analysis |
| 2 early | Workstream B | Application shell and authentication foundation | Proposed | Shared architecture review |
| 2 schema | Workstream B, coordinated by Integration Lead | Final database schema | Blocked | Approved Data Contract v1 |
| 3 | Integration Lead and workstreams | Cross-module integration and QA | Proposed | Implemented governed modules |
| 4 | Integration Lead | Production release | Proposed | Release readiness approval |

## Checkpoint rule

Before Workstream B finalizes the database schema, Workstream A must produce Data Contract v1 covering canonical names, IDs, fields, types, enumerations, relationships, statuses, ownership, lifecycle rules, mappings, provenance, approvals, and compliance classifications. Workstream B may create its shell and authentication foundation first, but may not independently redesign the approved registry taxonomy.

## Recommended later worktrees

`codex/inventory-governance`, `codex/app-foundation`, `feature/ip-registry`, `feature/admin-hub`, `feature/offers-sales`, `feature/brand-creative`, `feature/campaigns-content`, `feature/claims-evidence`, `feature/ai-governance`, `feature/integrations`, `feature/reporting`, and `feature/qa-deployment`.
