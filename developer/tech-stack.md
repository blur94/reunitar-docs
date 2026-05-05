# Tech Stack

> Versions below reflect the pinned ranges in `package.json`. Check there for the exact pinned version.

## Frontend

| Library | Version | Purpose |
|---|---|---|
| Next.js | 16 | React framework with App Router |
| React | 19 | UI rendering |
| TypeScript | ^5 | Static typing |
| Tailwind CSS | ^4 | Utility-first styling |
| Mantine | ^9 | Form, hooks, and component utilities |
| shadcn/ui | ^4 | Accessible UI primitives |
| TanStack Query | ^5 | Server state, mutations, caching |
| TanStack Table | ^8 | Data tables with sorting and filtering |
| Zustand | ^5 | Client-side state management |
| RxDB + Dexie | ^17 / ^4 | Offline-capable local database |
| Recharts | 3 | Charts in the reports section |
| Phosphor Icons | ^2 | Icon set |
| GSAP | ^3 | Animations |
| Zod | ^4 | Schema validation (forms and env) |
| date-fns / dayjs | ^4 / ^1 | Date utilities |
| next-themes | ^0 | Dark/light mode |

## Backend & data

| Library | Purpose |
|---|---|
| Prisma 7 | ORM — PostgreSQL with pgvector |
| @prisma/adapter-pg | Driver adapter required by Prisma v7 |
| BetterAuth | Session management, email/password auth |
| Resend | Transactional email delivery |
| React Email | Email template authoring |
| OpenAI SDK | Embedding generation for semantic search |
| Redis | Job queue backing store |
| BullMQ | Background job queue |

## Development

| Tool | Purpose |
|---|---|
| pnpm | Package manager — **only** supported manager |
| Vitest | Unit and integration testing |
| ESLint | Linting (Next.js rules) |
| Prettier | Code formatting (with Tailwind plugin) |

## Infrastructure expectations

Reunitar assumes the following services are available at runtime:
- **PostgreSQL 15+** with `pgvector` extension
- **Redis** (any recent version)
- **Resend** account for email
- **OpenAI** API key

In development, all of these can be run locally via Docker or native installs.
