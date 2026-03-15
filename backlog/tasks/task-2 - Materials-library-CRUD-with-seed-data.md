---
id: TASK-2
title: Materials library CRUD with seed data
status: In Progress
assignee: []
created_date: '2026-03-15 19:36'
updated_date: '2026-03-15 19:45'
labels:
  - fullstack
  - crud
milestone: m-1
dependencies:
  - TASK-1
documentation:
  - backlog/docs/PRD.md
priority: high
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Build the /materials page with full CRUD for the stock lumber library. Users maintain a library of materials (dimensional lumber) they commonly use. On first use, seed the library with common dimensional lumber sizes. Uses Next.js Server Actions for mutations and shadcn/ui + Tailwind for the UI.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 GET /materials lists all saved materials showing name, cross-section, length, and kerf
- [ ] #2 User can add a new material specifying name, cross-section, length (in inches), and kerf
- [ ] #3 User can edit an existing material's fields inline or via a form
- [ ] #4 User can delete a material; deletion warns if the material is referenced by any parts
- [ ] #5 Seed data runs on first use, creating: 2x4x8, 2x4x10, 2x6x8, 2x6x10, 2x6x12, 1x4x8, 1x6x8
- [ ] #6 All mutations use Next.js Server Actions
- [ ] #7 Form validation prevents empty name or invalid numeric values
<!-- AC:END -->
