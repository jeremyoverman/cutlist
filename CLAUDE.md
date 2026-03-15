# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CutList Optimizer — a woodworking cut list optimizer that computes optimal ways to cut parts from stock lumber using First Fit Decreasing bin-packing. Single-user MVP, no auth. See `backlog/docs/PRD.md` for full requirements.

## Commands

- `pnpm dev` — start dev server (kill existing Next.js processes first: `killall -9 node` or similar)
- `pnpm build` — production build
- `pnpm lint` — lint with Biome (`biome check`)
- `pnpm format` — auto-format with Biome (`biome format --write`)
- `pnpm db:generate` — generate Drizzle migration files
- `pnpm db:migrate` — apply migrations to database
- `pnpm db:push` — push schema directly (dev shortcut)
- `pnpm db:studio` — open Drizzle Studio GUI

## Tech Stack

- **Next.js 16** (App Router) with React 19, TypeScript
- **PostgreSQL** with Drizzle ORM — schema in `lib/schema.ts`, connection in `lib/db.ts`
- **Tailwind CSS** + shadcn/ui (not yet set up)
- **Biome** for linting/formatting (space indent, 2-wide, recommended rules + Next/React domains)
- **pnpm** package manager, Node 22

## Architecture

App Router structure under `app/`. Path alias `@/*` maps to project root.

Planned routes (per PRD):
- `/` — projects list
- `/materials` — materials library CRUD
- `/projects/[id]` — project detail + parts management
- `/projects/[id]/cutlist` — visual cut list results

All data mutations should use Next.js Server Actions. The optimizer runs server-side and returns results on demand (not persisted).

## Backlog

This project uses Backlog.md MCP for task management. Read `backlog://workflow/overview` or call `backlog.get_workflow_overview()` before creating or working on tasks.
