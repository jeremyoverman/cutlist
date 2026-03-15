---
id: TASK-1
title: Database schema & Drizzle ORM setup
status: To Do
assignee: []
created_date: '2026-03-15 19:36'
labels:
  - backend
  - database
milestone: m-0
dependencies: []
documentation:
  - backlog/docs/PRD.md
priority: high
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Set up PostgreSQL connection and Drizzle ORM configuration for the CutList Optimizer app. Create the three core tables (materials, projects, parts) as defined in the PRD data model. This is the foundation all other features depend on.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 PostgreSQL connection is configured via environment variable (DATABASE_URL)
- [ ] #2 Drizzle ORM is installed and configured with a drizzle.config.ts
- [ ] #3 materials table created with columns: id (uuid PK), name (varchar 100), cross_section (varchar 20), length_inches (integer), kerf_inches (decimal 4,3 default 0.125), created_at, updated_at
- [ ] #4 projects table created with columns: id (uuid PK), name (varchar 200), description (text nullable), created_at, updated_at
- [ ] #5 parts table created with columns: id (uuid PK), project_id (uuid FK → projects), name (varchar 200), material_id (uuid FK → materials), length_inches (integer), quantity (integer default 1), created_at, updated_at
- [ ] #6 Drizzle migration generates and applies successfully
- [ ] #7 Foreign key constraints enforced (parts → projects, parts → materials)
<!-- AC:END -->
