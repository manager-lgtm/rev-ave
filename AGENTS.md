# Revenue Avenue Executive Command Center — Agent Instructions

## Scope

These instructions apply to the entire repository.

## Source of truth

- Treat this repository and its project-control documents as the shared source of truth.
- Preserve existing work. Do not delete or overwrite files without an explicit, documented reason.
- Do not invent Revenue Avenue data, pricing, evidence, claims, or integrations.
- Update `docs/STATUS.md`, `docs/DECISIONS.md`, and `docs/CHANGELOG.md` when work changes project state, shared decisions, or released behavior.
- Use the status labels **Draft**, **Proposed**, **Approved**, **Superseded**, **Blocked**, **In Progress**, and **Complete** consistently.

## Workstream ownership

### Workstream A — Inventory & Governance

Owns source discovery, inventory, taxonomy, registry definitions, IP lineage, current-versus-legacy decisions, ownership and provenance, governance standards, and data-import contracts. Its primary paths are `governance/`, `data/import/`, and `docs/governance/`.

### Workstream B — Executive Command Center Build

Owns application and database implementation, authentication, user interface, Admin Hub, workflows, search, reporting, integrations, AI interface, testing, and deployment. Its primary paths are `app/`, `packages/`, `supabase/`, `tests/`, and `docs/technical/`.

### Integration Lead

Controls shared architecture, shared schemas, database migrations, root configuration, authentication foundation, shared generated types, global navigation, global design tokens, core permission rules, worktree coordination, merge review, cross-module QA, and production release.

## Required checkpoint

Before Workstream B finalizes the database schema, Workstream A must produce an approved **Data Contract v1** defining canonical entity names, stable ID formats, required and optional fields, field types, enumerations, relationships, status values, ownership rules, current-versus-legacy rules, import column mappings, source and provenance requirements, approval requirements, and compliance classifications.

Workstream B may create the application shell and authentication foundation before that checkpoint, but must not independently redesign the approved registry taxonomy.

## Version control

- The current default branch is the integration branch unless a documented branch strategy supersedes this rule.
- Do not create feature worktrees until repository-control files have been committed.
- Coordinate all changes to migrations, shared schema, shared generated types, root package configuration, authentication foundation, global navigation, global design tokens, and core permission rules through the Integration Lead.
- Keep commits focused and run relevant checks before requesting integration.

> **Bootstrap note — Draft:** The task referenced additional content following a `BEGIN AGENTS.MD` marker, but no such marked block was present in the supplied prompt. This file records only the instructions explicitly available in that prompt and must be reconciled verbatim if the omitted canonical block is later supplied.
