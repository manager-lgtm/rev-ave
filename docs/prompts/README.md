# Prompt Map

**Status:** Approved

## Workstream A

- **Chat name:** `01 — Inventory & Governance`
- **Prompt file:** `docs/prompts/01-ip-governance-master-prompt.md`
- **Primary output locations:** `/governance`, `/data/import`, `/docs/governance`
- **Owns:** Source discovery, inventory, taxonomy, registry definitions, IP lineage, current-versus-legacy decisions, ownership and provenance, governance standards, and data-import contracts.

## Workstream B

- **Chat name:** `02 — Executive Command Center Build`
- **Main prompt file:** `docs/prompts/02-command-center-build-prompt.md`
- **Addendum file:** `docs/prompts/02A-admin-hub-addendum.md`
- **Primary output locations:** `/app`, `/packages`, `/supabase`, `/tests`, `/docs/technical`
- **Owns:** Application implementation, database implementation, authentication, user interface, Admin Hub, workflows, search, reporting, integrations, AI interface, testing, and deployment.

## Integration Lead

- **Chat name:** `00 — Integration Lead`
- **Controls:** Shared architecture, shared schemas, database migrations, root configuration, authentication foundation, shared types, global navigation, design tokens, worktree coordination, merge review, cross-module QA, and production release.
- **Final authority:** Shared foundation files and final merges, including core permission rules.

## Coordination gate

Before Workstream B finalizes its database schema, Workstream A must deliver an approved Data Contract v1. Workstream B may create an application shell and authentication foundation before the gate, but must not independently redesign the approved registry taxonomy.

Prompt filenames above are reserved destinations. Their prompt bodies must be supplied by the corresponding workstream owner rather than invented during repository bootstrap.
