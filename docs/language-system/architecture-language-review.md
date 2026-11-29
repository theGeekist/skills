# Architecture guidance and editorial principles

The backend and frontend skills express architecture rules through descriptive sections, clear terms and concern-specific references. Preserve the meaning of each rule, including its force, rationale and exceptions. Use the active playbooks as the authority for application.

## Backend and frontend

- [Backend architecture](../../skills/backend-slice-architecture/SKILL.md): capability ownership, placement, public contracts, dependencies, orchestration, sharing and migration.
- [Frontend architecture](../../skills/frontend-slice-architecture/SKILL.md): feature ownership, scene composition, public contracts, shared UI and platform conventions.

Frontend guidance covers distinct presentational and stateful responsibilities, layout containers, dictionary-based UI copy, functional composition and colocation of related stateful components. JSX nesting is a design signal rather than an inflexible limit.

## Editorial principles

Use descriptive headings, explain specialised terms and load references according to the work. Treat implementation examples as illustrative, not as requirements to change frameworks or naming conventions.

The [framework map](../../standards/framework-evidence.md) connects guidance to source material. The [walkthrough](skill-walkthrough.md) illustrates the skills in ordinary project work.

Validate preservation of architectural meaning with the repository's source comparisons and tests.
