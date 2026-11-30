# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project Overview

Field Service — AI Training Exercises: hands-on training repository for the AI Tool Assistance System curriculum. A small Next.js App Router app (service requests, technicians, dashboard, AI triage) plus the `exercises/` material for each training session.

Stack (verified from `package.json`):
- Next.js 14.2 (App Router), React 18, TypeScript (strict), Tailwind CSS 3
- SQLite via `better-sqlite3` (no ORM)
- Groq SDK (`groq-sdk`) for AI triage
- Zod (`zod`) declared as a dependency for request validation

## Repository Structure

```
src/
├── app/
│   ├── api/
│   │   ├── ai/triage/              # POST AI triage (Groq)
│   │   ├── service-requests/       # Service request endpoints
│   │   └── technicians/            # Technician endpoints
│   ├── ai-triage/                  # AI triage page
│   ├── dashboard/                  # Dashboard page
│   ├── service-requests/
│   │   ├── [id]/                   # Service request detail
│   │   └── page.tsx                # Service request list
│   ├── technicians/                # Technician list page
│   ├── globals.css
│   ├── layout.tsx                  # Root layout
│   └── page.tsx                    # Home page (exercise hub)
├── components/
│   └── Navigation.tsx              # Only shared component so far
├── data/
│   └── seed.json                   # Seed data for the SQLite database
├── lib/
│   ├── groq.ts                     # Groq client
│   ├── scheduling.ts               # Scheduling logic
│   ├── seed.ts                     # SQLite seeding (better-sqlite3)
│   ├── utils.ts                    # General utilities
│   └── legacy/                     # Legacy handler (purpose not documented; ask before changing)
└── types/
    └── index.ts                    # Shared TypeScript types

exercises/                          # Training material, one folder per session
docs/
├── planning/                       # Session plans and state
├── specs/                          # Technical specifications
├── ebooks/, reports/               # Reference material
knowledge/
├── prd/                            # Product requirements
└── architecture/                   # Architecture documentation
```

Not present yet: `src/hooks/`, `src/styles/`, `public/`, `components/ui/`, `components/features/`, `components/layouts/`. Create them only when needed.

## Development Guidelines

### Next.js Patterns

#### Server vs Client Components
- **Default to Server Components.** Add `'use client'` only when you need event handlers, browser APIs, React state or effects, or client-only libraries.
- `Navigation.tsx` is the place to check how an existing client component is written before adding new ones.

#### Data Fetching
- Database access is synchronous `better-sqlite3`. Keep it in `src/lib/` or in route handlers, never in client components.
- Read the DB in server components or route handlers, not via `fetch` from the client, unless the page is explicitly interactive.

```typescript
// Example shape (adapt to the actual module in src/lib/)
import Database from 'better-sqlite3';

export function listTechnicians(db: Database.Database) {
  return db.prepare('SELECT * FROM technicians').all();
}
```

#### Route Organization
- Pages live in `src/app/<route>/page.tsx`. Dynamic segments use `[param]`.
- API routes live in `src/app/api/<resource>/route.ts`, exporting HTTP method handlers.
- There are no route groups in this project yet. Do not add `(auth)` or `(dashboard)` unless a feature needs a shared layout.

### Code Style

- TypeScript strict mode (`tsconfig.json`).
- ESLint via `next lint` (`.eslintrc.json`).
- Prettier is not configured in this repo. Do not assume a Prettier format; ask before adding it.
- Prefer named exports over default exports (the Next.js page and layout files are the exception).
- Use the `@/` import alias for `src/` (`@/lib/groq`, `@/types`).

### Component Patterns

```typescript
import { type FC } from 'react';

interface ComponentProps {
  className?: string;
}

export const Component: FC<ComponentProps> = ({ className }) => {
  return <div className={className} />;
};
```

`cn()` is not defined in `src/lib/utils.ts` yet. Check the file before using it.

### API Routes

Pattern for new routes. `zod` is declared, so validate request bodies with it:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';

const schema = z.object({ /* fields */ });

export async function POST(request: NextRequest) {
  const parsed = schema.safeParse(await request.json());
  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }
  // ... use parsed.data
  return NextResponse.json(result, { status: 201 });
}
```

## Environment Setup

### Prerequisites
- Node.js 18+
- npm (`package-lock.json` is present; use npm, not pnpm)
- Git
- A Groq API key for AI triage (free, https://console.groq.com)

### Installation
```bash
npm install
```

### Environment Variables
Copy `.env.example` to `.env.local` and set:
```
GROQ_API_KEY=gsk_...
```
- `.env.local` holds a secret. Never commit it. `.gitignore` covers `.env*.local`.

### Development Server
```bash
npm run dev        # http://localhost:3000
```

### Scripts
```bash
npm run dev        # Next.js dev server
npm run build      # Production build
npm run start      # Start production server
npm run lint       # next lint
```

There is no `test` script and no test framework installed yet.

## Key Directories

| Directory | Purpose |
|-----------|---------|
| `/exercises/` | Training exercises per session |
| `/docs/planning/` | Session plans and state |
| `/docs/specs/` | Technical specifications |
| `/knowledge/prd/` | Product requirements documents |
| `/knowledge/architecture/` | Architecture documentation |

## Important Conventions

### Commit Messages
Follow conventional commits, with scopes that match this repo:
```
feat(triage): add priority suggestion to AI triage
fix(technicians): handle empty availability list
docs(exercises): clarify session 3 setup steps
chore(workflow): update Claude Workflow System files
```

### Branch Naming
- Features: `feature/{issue-id}-{description}` — `{issue-id}` requires a task tracker; until one is connected, use `feature/{description}`
- Bug fixes: `fix/{issue-id}-{description}`
- Refactoring: `refactor/{description}`

### Testing
- No test framework is installed. Before adding one, agree on it with the team.
- If added: use React Testing Library for components and MSW for API mocking.
- Aim for meaningful coverage, not 100%.

### Accessibility
- All interactive elements must be keyboard accessible
- Use semantic HTML elements
- Include ARIA attributes where needed

## Agent Routing

This project uses the **nextjs-development** variant. When performing coding tasks:
- Prefer the variant's specialists for work in their domain
- Variant agents: nextjs-specialist, react-component-writer, api-route-designer
- Fall back to the base `code-writer` for generic code no specialist covers (build scripts, config, plain utility modules)
- Base agents retained for: review, testing, documentation, planning, analysis

## Workflow Integration

This project uses the Claude Workflow System for development operations.

### Available Commands
- `/StartSession` - Initialize a development session
- `/EndSession` - Close session and optionally trigger CI
- `/SessionStatus` - View current session state
- `/CreateComponent` - Create a new React component
- `/CreateAPIRoute` - Create a new API route
- `/ImplementFeature` - Start feature implementation workflow
- `/FixBug` - Start bug investigation workflow
- `/ReviewCode` - Request code review
- `/GenerateTests` - Generate test specifications

### Session Management
- Start each development session with `/StartSession`
- Session state is tracked in `/docs/planning/session-state.json`
- End sessions with `/EndSession` to persist progress
