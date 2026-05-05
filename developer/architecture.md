# Architecture Overview

Reunitar is a Next.js 16 application using the App Router. It is a full-stack monorepo — the frontend, API routes, server actions, and background jobs all live in the same codebase.

## Directory structure

```
src/
├── app/
│   ├── (ops)/          # Authenticated staff workspace (layout-guarded)
│   ├── (public)/       # Public item lookup and claim submission
│   ├── auth/           # Login, register, password reset, verification
│   ├── select-convention/  # Convention picker after login
│   ├── api/            # API routes (auth, items, conventions, cron, sync)
│   └── actions/        # Server actions grouped by domain
├── components/
│   ├── ui/             # Shared UI primitives (shadcn/ui wrappers)
│   ├── emails/         # React Email templates
│   └── auth/           # RoleGuard and auth-aware components
├── hooks/              # Custom React hooks
├── lib/
│   ├── auth.ts         # BetterAuth server configuration
│   ├── auth-client.ts  # BetterAuth browser client
│   ├── env.ts          # Zod-validated environment
│   ├── roles.ts        # Role constants and types
│   ├── prisma/         # PrismaClient singleton with driver adapter
│   ├── db/             # RxDB schemas and local database
│   └── queue/          # BullMQ job definitions
├── stores/             # Zustand client state
└── __tests__/          # Vitest tests
prisma/
├── schema.prisma       # Database schema
└── seed.ts             # Seed script
```

## Request flow

```
Browser
  └─ Next.js App Router
       ├─ Server Components (RSC) — data fetched directly from Prisma
       ├─ Client Components — interactive UI, TanStack Query for mutations
       ├─ Server Actions — form submissions, mutations (role-checked server-side)
       └─ API Routes — REST endpoints for external access and BetterAuth
```

## Data flow

- **Server components** read directly from Prisma — no round-trip through API routes.
- **Client components** that need live data use **TanStack Query** to fetch from API routes or invoke server actions.
- **Offline data** is stored locally in **RxDB** (backed by Dexie/IndexedDB). Sync with the server is initialized but not yet fully replicated.
- **Background jobs** run via **BullMQ** on Redis — used for embedding generation, scheduled notifications, and cron tasks.

## Key design decisions

- **Convention-scoped data**: Every major entity has a `conventionId` foreign key. All queries filter by the user's active convention.
- **Role enforcement at two layers**: The UI uses `RoleGuard` for conditional rendering; server actions independently verify the session role before any write.
- **Semantic search**: OpenAI embeddings are stored as `vector(1536)` columns in PostgreSQL (pgvector). Similarity scores are computed with cosine distance at query time.
- **Audit trail**: Every significant staff action writes to `ActivityLog`. This is the source of truth for the reports section.

## Related

- [Tech Stack](tech-stack.md)
- [Database](database.md)
- [Auth & RBAC](auth.md)
