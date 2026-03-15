---
id: TASK-6
title: Cut list results page with visual breakdown
status: To Do
assignee: []
created_date: '2026-03-15 19:37'
labels:
  - frontend
  - visualization
milestone: m-3
dependencies:
  - TASK-4
  - TASK-5
documentation:
  - backlog/docs/PRD.md
priority: medium
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Build the /projects/[id]/cutlist page that displays the optimizer output visually. Shows a board-by-board breakdown where each stock board is rendered as a horizontal bar with colored segments for each part and gray for waste. Includes a shopping list summary table and waste percentage statistics. Provides a button to re-generate if parts have changed.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Page at /projects/[id]/cutlist calls the optimizer and displays results
- [ ] #2 Each stock board is rendered as a horizontal bar with colored segments representing parts and gray for waste/remainder
- [ ] #3 Part segments are labeled with the part name and length
- [ ] #4 Shopping list summary table shows count of each material needed
- [ ] #5 Waste percentage displayed per material and overall
- [ ] #6 Re-generate button triggers a fresh optimizer run and refreshes results
- [ ] #7 Loading state shown while optimizer is computing
- [ ] #8 Graceful handling when project has no parts (message prompting user to add parts)
<!-- AC:END -->
