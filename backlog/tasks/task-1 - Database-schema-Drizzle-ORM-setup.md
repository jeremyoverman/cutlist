---
id: TASK-1
title: Database schema & Drizzle ORM setup
status: Done
assignee: []
created_date: '2026-03-15 19:36'
updated_date: '2026-03-15 19:44'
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
- [x] #1 PostgreSQL connection is configured via environment variable (DATABASE_URL)
- [x] #2 Drizzle ORM is installed and configured with a drizzle.config.ts
- [x] #3 materials table created with columns: id (uuid PK), name (varchar 100), cross_section (varchar 20), length_inches (integer), kerf_inches (decimal 4,3 default 0.125), created_at, updated_at
- [x] #4 projects table created with columns: id (uuid PK), name (varchar 200), description (text nullable), created_at, updated_at
- [x] #5 parts table created with columns: id (uuid PK), project_id (uuid FK → projects), name (varchar 200), material_id (uuid FK → materials), length_inches (integer), quantity (integer default 1), created_at, updated_at
- [x] #6 Drizzle migration generates and applies successfully
- [x] #7 Foreign key constraints enforced (parts → projects, parts → materials)
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Set up Drizzle ORM with PostgreSQL for the CutList Optimizer. Created `lib/schema.ts` with materials, projects, and parts tables matching the PRD data model. Created `lib/db.ts` for the database connection. Configured `drizzle.config.ts` with dotenv for env loading. Generated and applied the initial migration successfully. Added db:generate, db:migrate, db:push, and db:studio scripts to package.json. Excluded drizzle output from Biome linting.
<!-- SECTION:FINAL_SUMMARY:END -->
