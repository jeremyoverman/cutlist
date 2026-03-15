---
id: TASK-4
title: Project detail & parts management
status: To Do
assignee: []
created_date: '2026-03-15 19:36'
labels:
  - fullstack
  - crud
milestone: m-2
dependencies:
  - TASK-2
  - TASK-3
documentation:
  - backlog/docs/PRD.md
priority: high
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Build the /projects/[id] page where users manage a project's details and its parts list. The page allows editing the project name/description and provides a parts table with full CRUD. Each part has a name, material (dropdown from the materials library), length (feet + inches input), and quantity. Includes a "Generate Cut List" button that navigates to the cut list results.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Project detail page at /projects/[id] loads and displays project name and description
- [ ] #2 User can edit project name and description inline or via form
- [ ] #3 Parts table displays all parts for the project with columns: name, material, length, quantity
- [ ] #4 User can add a new part with: name, material (dropdown populated from materials library), length (feet + inches input that stores as total inches), quantity
- [ ] #5 User can edit an existing part's fields
- [ ] #6 User can delete a part (with confirmation)
- [ ] #7 A 'Generate Cut List' button is visible and navigates to /projects/[id]/cutlist
- [ ] #8 Form validation: part name required, material required, length must be positive, quantity must be >= 1
<!-- AC:END -->
