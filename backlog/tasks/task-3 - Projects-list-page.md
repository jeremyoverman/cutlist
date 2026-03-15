---
id: TASK-3
title: Projects list page
status: To Do
assignee: []
created_date: '2026-03-15 19:36'
labels:
  - fullstack
  - crud
milestone: m-2
dependencies:
  - TASK-1
documentation:
  - backlog/docs/PRD.md
priority: high
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Build the home page (/) showing all projects. Users can create new projects and delete existing ones. Each project card/row shows the project name, part count, and last updated timestamp. Uses Server Actions for mutations.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Home page (/) displays a list of all projects
- [ ] #2 Each project entry shows: name, number of parts, and last updated date
- [ ] #3 User can create a new project by providing a name (description optional)
- [ ] #4 User can delete a project (with confirmation)
- [ ] #5 Empty state shown when no projects exist, prompting user to create one
- [ ] #6 All mutations use Next.js Server Actions
<!-- AC:END -->
