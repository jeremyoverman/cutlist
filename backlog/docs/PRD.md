# CutList Optimizer — MVP PRD

## Problem

When building woodworking projects with dimensional lumber, you need to figure out how to cut your parts from standard-length boards. Doing this by hand is tedious and error-prone, often leading to wasted material and extra trips to the lumber yard. A cut list optimizer solves this by computing the optimal way to cut parts from stock lumber, minimizing waste and telling you exactly how many boards to buy.

## Users

Single user (the developer), no auth required for MVP. User accounts will be added later.

## Core Concepts

### Materials (Stock Lumber)

Dimensional lumber defined by:
- **Name** — e.g. "2x4x8", "2x6x12"
- **Cross-section** — nominal dimensions (e.g. 2x4, 2x6, 1x4)
- **Length** — stock length in feet (e.g. 8, 10, 12)
- **Kerf** — blade width lost per cut (default 1/8", configurable per material)

Users maintain a library of materials they commonly use.

### Projects

A project is a collection of parts that need to be cut. Each project has:
- **Name**
- **Description** (optional)
- **Parts list**
- **Created/updated timestamps**

### Parts

Each part belongs to a project and has:
- **Name** — e.g. "Front Rail", "Side Panel"
- **Material** — references a material from the library
- **Length** — in feet and inches (e.g. 2' 6", or 30")
- **Quantity** — how many of this part are needed

### Cut List (Output)

The optimizer produces:
- **Board-by-board breakdown** — for each stock board, which parts to cut from it and in what order
- **Total boards needed** — grouped by material
- **Waste summary** — leftover per board and total waste percentage
- **Shopping list** — simple count of each material to purchase

## Algorithm

Use a **First Fit Decreasing (FFD)** bin-packing algorithm for MVP:
1. Group parts by material (parts can only be cut from matching cross-section lumber)
2. For each material group, expand quantities (e.g. 3x "Rail @ 24in" becomes three 24in items)
3. Sort parts descending by length
4. For each part, try to fit it into an existing board (accounting for kerf). Place it in the first board that has enough remaining length.
5. If no existing board fits, open a new board.

FFD is simple, fast, and produces good-enough results for typical woodworking projects. A more optimal algorithm can be swapped in later.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Styling**: Tailwind CSS + shadcn/ui
- **Linting/Formatting**: Biome (already configured)

## Data Model

### `materials` table
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK, default gen |
| name | varchar(100) | e.g. "2x4x8" |
| cross_section | varchar(20) | e.g. "2x4" |
| length_inches | integer | stock length in inches |
| kerf_inches | decimal(4,3) | default 0.125 |
| created_at | timestamp | default now |
| updated_at | timestamp | default now |

### `projects` table
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK, default gen |
| name | varchar(200) | |
| description | text | nullable |
| created_at | timestamp | default now |
| updated_at | timestamp | default now |

### `parts` table
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | PK, default gen |
| project_id | uuid | FK → projects.id |
| name | varchar(200) | |
| material_id | uuid | FK → materials.id |
| length_inches | integer | part length in inches |
| quantity | integer | default 1 |
| created_at | timestamp | default now |
| updated_at | timestamp | default now |

## Pages & Features

### 1. Materials Library (`/materials`)

- List all saved materials
- Add new material (name, cross-section, length, kerf)
- Edit existing material
- Delete material (warn if referenced by parts)
- Seed common dimensional lumber on first use (2x4x8, 2x4x10, 2x6x8, 2x6x10, 2x6x12, 1x4x8, 1x6x8)

### 2. Projects List (`/`)

- List all projects with name, part count, last updated
- Create new project
- Delete project

### 3. Project Detail (`/projects/[id]`)

- Edit project name/description
- **Parts table**: add, edit, delete parts
  - Each part row: name, material (dropdown from library), length (feet + inches input), quantity
- **"Generate Cut List" button** — runs the optimizer and displays results

### 4. Cut List Results (`/projects/[id]/cutlist`)

- Board-by-board visual breakdown
  - Each board shown as a horizontal bar with colored segments for each part and gray for waste
- Shopping list summary table
- Waste percentage per material and overall
- Option to re-generate if parts change

## API Routes (Server Actions / Route Handlers)

All data mutations use Next.js Server Actions:

- **Materials**: CRUD operations
- **Projects**: CRUD operations
- **Parts**: CRUD within a project
- **Optimizer**: POST with project ID, returns cut list result (computed server-side, not persisted for MVP)

## Scope Boundaries

### In scope for MVP
- Material CRUD with seed data
- Project + parts CRUD
- FFD bin-packing optimizer
- Visual cut list output
- Single-user, no auth
- PostgreSQL + Drizzle
- Tailwind CSS + shadcn/ui components

### Out of scope for MVP
- User accounts / auth
- Saving/exporting cut list results (PDF, print)
- Cost estimation (price per board)
- Multiple optimization algorithms to compare
- Angled or compound cuts
- Board width/thickness matching (only cross-section string matching)
- Sharing projects
- Mobile-specific responsive design (desktop-first, basic responsiveness only)
