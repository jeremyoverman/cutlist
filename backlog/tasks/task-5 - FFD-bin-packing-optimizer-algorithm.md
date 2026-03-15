---
id: TASK-5
title: FFD bin-packing optimizer algorithm
status: To Do
assignee: []
created_date: '2026-03-15 19:36'
labels:
  - backend
  - algorithm
milestone: m-3
dependencies:
  - TASK-1
documentation:
  - backlog/docs/PRD.md
priority: high
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement the First Fit Decreasing (FFD) bin-packing algorithm as a server-side function. Given a project ID, it fetches all parts, groups them by material cross-section, expands quantities, sorts descending by length, and applies FFD placement accounting for kerf. Returns a structured result with board-by-board breakdown, total boards needed, waste summary, and shopping list. Result is computed on demand (not persisted).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Optimizer accepts a project ID and returns a structured cut list result
- [ ] #2 Parts are grouped by material cross-section (parts can only be cut from matching cross-section lumber)
- [ ] #3 Quantities are expanded (e.g. 3x 'Rail @ 24in' becomes three 24in items)
- [ ] #4 Parts within each group are sorted descending by length before placement
- [ ] #5 FFD placement: each part is placed in the first existing board with enough remaining length, accounting for kerf (blade width lost per cut)
- [ ] #6 If no existing board fits, a new board of the correct material is opened
- [ ] #7 Result includes: board-by-board breakdown (which parts on each board in order), total boards per material, waste per board (leftover inches), total waste percentage per material, and a shopping list (count of each material needed)
- [ ] #8 Exposed as a Server Action or route handler (POST with project ID)
- [ ] #9 Unit tests cover: single material group, multiple material groups, kerf accounting, edge case where part exactly fills remaining space
<!-- AC:END -->
