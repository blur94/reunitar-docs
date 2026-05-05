# Installation

## Prerequisites

| Requirement | Notes |
|---|---|
| Node.js 18+ | Required by Next.js 16 |
| pnpm | **Only** supported package manager — do not use npm or yarn |
| PostgreSQL 15+ | Must have the `pgvector` extension available |
| Redis | Used for job queues and caching |

## Clone and install

```bash
git clone <repo-url>
cd reunitar
pnpm install
```

## Database setup

Generate the Prisma client, then create and apply migrations:

```bash
pnpm db:generate
pnpm db:migrate
```

Seed the database with a default convention and a super-admin account:

```bash
pnpm db:seed
```

The seed script prints the default credentials to the console.

## Start the development server

```bash
pnpm dev
```

The app runs at [http://localhost:5173](http://localhost:5173).

## Useful scripts

| Script | Purpose |
|---|---|
| `pnpm dev` | Next.js dev server on port 5173 |
| `pnpm build` | Production build (generates client, guards migrations, builds) |
| `pnpm typecheck` | TypeScript validation |
| `pnpm lint` | ESLint |
| `pnpm format` | Prettier |
| `pnpm test` | Vitest suite |
| `pnpm test:watch` | Vitest in watch mode |
| `pnpm db:generate` | Regenerate Prisma client after schema changes |
| `pnpm db:migrate` | Create and apply a new dev migration |
| `pnpm db:studio` | Open Prisma Studio |
| `pnpm db:seed` | Run the seed script |
| `pnpm db:reset` | Drop and recreate the database (destructive) |

## Before pushing

Always run the validation suite before opening a pull request:

```bash
pnpm typecheck
pnpm lint
pnpm test
```
