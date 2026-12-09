# Architecture

**Status:** Proposed

## Repository topology

| Path | Responsibility |
| --- | --- |
| `governance/` | Workstream A governance outputs and registry definitions |
| `data/import/` | Governed input contracts and staged import artifacts |
| `data/seed/` | Approved seed inputs; no fabricated production data |
| `data/exports/` | Generated exports; handling rules remain to be approved |
| `docs/governance/` | Governance standards and supporting documentation |
| `app/` | Workstream B application implementation |
| `packages/` | Shared implementation packages, coordinated by Integration Lead |
| `supabase/` | Database configuration and migrations, Integration Lead controlled |
| `tests/` | Cross-module and application tests |
| `scripts/` | Repository automation |
| `docs/technical/` | Technical design and operations documentation |

## Existing system

The preserved `Business Services Showcase Website/` is a React 18 and TypeScript Vite application with component and styling dependencies declared in its local `package.json`. It is existing work, not the new command-center scaffold. A Vercel configuration exists at `Business Services Showcase Website/src/vercel.json`; no database or Supabase configuration was found during bootstrap.

## Shared-foundation controls

The Integration Lead controls shared architecture and schema, migrations, root configuration, authentication foundation, shared types, global navigation, design tokens, permissions, merge review, QA, and release. Workstreams must not make uncoordinated changes to these surfaces.

## Data boundary

**Blocked:** Final database-schema design awaits Workstream A's approved Data Contract v1. Workstream B may create an application shell and authentication foundation beforehand but may not independently redesign the approved registry taxonomy.

## Open architecture decisions

- Command-center framework, package manager, and workspace strategy.
- Authentication provider and authorization model.
- Supabase project topology and migration workflow.
- Deployment targets for the command center.
