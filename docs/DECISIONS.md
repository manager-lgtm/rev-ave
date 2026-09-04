# Decision Log

## DEC-001 — Integration branch

- **Status:** Approved
- **Decision:** Use the existing `work` branch as the integration branch until a documented branch strategy supersedes it.
- **Rationale:** It was the current and only discovered local branch at bootstrap.

## DEC-002 — Preserve existing showcase

- **Status:** Approved
- **Decision:** Preserve `Business Services Showcase Website/` in place and build the command-center control layer around it.
- **Rationale:** Existing tracked application work must not be overwritten or mistaken for a blank repository.

## DEC-003 — Data Contract v1 gate

- **Status:** Approved
- **Decision:** Workstream B must not finalize the database schema until Workstream A produces Data Contract v1 and the Integration Lead approves it.
- **Required coverage:** Canonical entity names, stable IDs, required and optional fields, types, enumerations, relationships, statuses, ownership, current-versus-legacy rules, import mappings, provenance, approvals, and compliance classifications.
- **Allowed parallel work:** Workstream B may create the application shell and authentication foundation, but may not independently redesign the approved registry taxonomy.

## DEC-004 — Shared file control

- **Status:** Approved
- **Decision:** Database migrations, shared schema and generated types, root package configuration, authentication foundation, global navigation, design tokens, and core permission rules require Integration Lead coordination.

## DEC-005 — Canonical AGENTS.md reconciliation

- **Status:** Blocked
- **Decision:** Install the available repository instructions now, then replace/reconcile them verbatim when the referenced but omitted `BEGIN AGENTS.MD` content is provided.
