# Contributing

## Setup

Follow the [Installation](../getting-started/installation.md) guide to get a local environment running.

## Package manager

**pnpm only.** Never use npm or yarn. If you accidentally run `npm install`, delete `node_modules` and re-run `pnpm install`. (The repo has a committed `package-lock.json` from npm — do not modify or delete it; just ignore it and use pnpm.)

## Branch conventions

- Branch from `main`.
- Name branches descriptively: `feat/item-bulk-release`, `fix/claim-match-score`, `chore/update-prisma`.
- Keep branches focused — one feature or fix per PR.

## Before committing

```bash
pnpm typecheck   # zero TypeScript errors
pnpm lint        # zero ESLint errors
pnpm test        # all tests pass
```

Some tests require a seeded database and valid external service credentials. If you don't have credentials locally, at minimum run `pnpm typecheck` and `pnpm lint`.

## Code conventions

**Next.js 16 App Router**
Read the relevant guide in `node_modules/next/dist/docs/` before writing any route or layout. This version has breaking changes from earlier App Router releases — don't rely on training data or tutorials for older versions.

**Prisma v7**
- Never put a `url` in `schema.prisma`. The connection URL lives in `prisma.config.ts`.
- Always instantiate `PrismaClient` with `PrismaPg`. See `src/lib/prisma/index.ts`.
- Import generated types from `generated/prisma/client`, not from `@prisma/client`.
- Run `pnpm db:generate` after every schema change.

**BetterAuth**
- Session access on the server: `auth.api.getSession({ headers: await headers() })`
- Session access on the client: `authClient.useSession()`
- Extend the session type via BetterAuth's `inferSession` / `$Infer` utilities before using custom fields like `role`.

**Roles**
- Import `UserRole` from `src/lib/roles.ts`.
- Always guard sensitive server actions with an independent role check — never rely solely on the UI `RoleGuard`.

**Comments**
Only add a comment when the *why* is non-obvious. Don't explain what the code does — well-named identifiers do that.

**Error handling**
- Server actions return `{ error: string }` rather than throwing.
- Only validate at system boundaries (user input, external API responses). Trust internal code.

## Schema changes

1. Edit `prisma/schema.prisma`.
2. Run `pnpm db:migrate` to create and apply the migration.
3. Run `pnpm db:generate` to regenerate the client.
4. Update any affected TypeScript types or imports.

## Adding a new email template

1. Create the template in `src/components/emails/`.
2. Use React Email components — see existing templates for reference.
3. Send via the Resend client in `src/lib/` or within a BullMQ job.

## Testing

Tests live in `src/__tests__/`. Use Vitest. Run with `pnpm test` or `pnpm test:watch`.

Write tests for:
- Server action logic (especially role checks and input validation)
- Utility functions in `src/lib/`
- Complex matching or scoring logic

Avoid testing framework internals or UI rendering unless there is a specific regression to guard.
