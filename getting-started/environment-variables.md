# Environment Variables

Copy the table below into a `.env.local` file in the project root and fill in each value. All variables are validated at server startup — the app will refuse to start if any are missing or malformed.

## Required variables

| Variable | Description |
|---|---|
| `BETTER_AUTH_SECRET` | A long random string used to sign auth tokens. Generate with `openssl rand -hex 32`. |
| `BETTER_AUTH_URL` | The full base URL of the app (e.g. `http://localhost:5173` in dev, `https://your-domain.com` in prod). |
| `DATABASE_URL` | PostgreSQL connection string, e.g. `postgresql://user:pass@localhost:5432/reunitar`. The database must have the `pgvector` extension installed. |
| `RESEND_API_KEY` | API key from [Resend](https://resend.com) for sending transactional emails. |
| `EMAIL_FROM` | The sender address for all outgoing email, e.g. `noreply@your-domain.com`. |
| `OPENAI_API_KEY` | API key from OpenAI. Used to generate embeddings for semantic item and person matching. |
| `REDIS_URL` | Redis connection string, e.g. `redis://localhost:6379`. Used by BullMQ for job queues. |
| `CRON_SECRET` | A secret string used to authenticate requests to `/api/cron/*` routes. |

## Optional variables

| Variable | Description |
|---|---|
| `NODE_ENV` | `development`, `production`, or `test`. Defaults to `development` when unset — you only need to set this explicitly in production or CI. |

## Example `.env.local`

```bash
BETTER_AUTH_SECRET=replace_with_32_byte_hex_string
BETTER_AUTH_URL=http://localhost:5173

DATABASE_URL=postgresql://postgres:password@localhost:5432/reunitar

RESEND_API_KEY=re_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
EMAIL_FROM=noreply@example.com

OPENAI_API_KEY=sk-...

REDIS_URL=redis://localhost:6379
CRON_SECRET=replace_with_a_secret_string

NODE_ENV=development
```

## Notes

- Environment variables are validated in `src/lib/env.ts` using Zod. If you add a new required variable, add it to the schema there.
- The database connection URL is also read by `prisma.config.ts` (not `schema.prisma`). This is a Prisma v7 convention — see [Database](../developer/database.md).
- `OPENAI_API_KEY` is required even in development because the item-intake and person-case flows generate embeddings on save. You can use a test key with limited quota.
