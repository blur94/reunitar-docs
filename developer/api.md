# API Routes & Server Actions

Reunitar exposes data through two mechanisms: **server actions** for form submissions and mutations from client components, and **API routes** for structured REST access and external integrations.

## Server actions

Server actions live in `src/app/actions/`, grouped by domain:

| Directory | Handles |
|---|---|
| `actions/items/` | Item intake, release, escalation, disposition |
| `actions/missing-reports/` | Missing report creation and match updates |
| `actions/person-cases/` | Case creation, status updates, notifications |
| `actions/post-event-claims/` | Claim review, approval, rejection |
| `actions/staffing/` | Alert creation and resolution |
| `actions/conventions/` | Convention management |
| `actions/users/` | User creation, role updates, activation |
| `actions/reports/` | Convention summary report generation |

Every mutating server action:
1. Validates the session with `auth.api.getSession`
2. Checks the user's role against an allowlist
3. Validates input with Zod
4. Writes to the database via Prisma
5. Writes an entry to `ActivityLog`

Read-only actions (e.g. `actions/reports/`, `actions/activity-logs/`) skip step 5.

## API routes

API routes live in `src/app/api/`, grouped by domain:

| Route prefix | Purpose |
|---|---|
| `/api/auth/[...all]` | BetterAuth catch-all — do not add custom logic here |
| `/api/items/` | Item CRUD and search |
| `/api/conventions/` | Convention management |
| `/api/cron/` | Scheduled job endpoints (protected by `CRON_SECRET`) |
| `/api/sync/` | Offline sync endpoints for RxDB replication |

### Cron routes

Routes under `/api/cron/` are called by an external scheduler (e.g. Vercel Cron). They require the `Authorization: Bearer <CRON_SECRET>` header. Never expose these routes publicly without that check.

### Sync routes

Routes under `/api/sync/` support the RxDB offline-sync protocol. The offline foundation is initialized but full two-way sync is not yet complete.

## Adding a new action or route

1. Create the file in the appropriate domain directory.
2. Start by getting and validating the session.
3. Validate all input with a Zod schema.
4. Write to the database.
5. Write to `ActivityLog` if the action is staff-visible.
6. Return a typed result object — avoid throwing from server actions; return `{ error: string }` instead.

## Related

- [Architecture Overview](architecture.md)
- [Auth & RBAC](auth.md)
