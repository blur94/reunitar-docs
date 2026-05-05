# First Run

After completing [Installation](installation.md) and [Environment Variables](environment-variables.md), this page walks you through your first session with Reunitar.

## 1. Seed the database

If you haven't already:

```bash
pnpm db:seed
```

The seed script creates:
- A default convention
- A super-admin account (credentials printed to the console)

## 2. Start the dev server

```bash
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173).

## 3. Log in

Use the super-admin credentials from the seed output. After logging in, you will be prompted to select an active convention if more than one exists.

## 4. Explore the staff workspace

The authenticated workspace lives at `/` after login. The sidebar is scoped to your role — a super-admin will see all sections:

- **Dashboard** — summary of active items, open cases, and staffing status
- **Items** — intake, search, and release workflow
- **Reports** — missing item reports created by staff
- **Person Cases** — missing persons tracking
- **Claims** — post-event claim management
- **Staffing** — coverage monitor
- **Reports** — post-event data and CSV exports
- **Settings** — convention configuration (admin only)
- **Users** — user management (admin only)

## 5. Try the public flow

Open a private/incognito window and go to [http://localhost:5173](http://localhost:5173). Without logging in, you will see the public item-lookup page where guests can search for their belongings.

## 6. Open Prisma Studio (optional)

In a second terminal:

```bash
pnpm db:studio
```

This opens a visual browser of the database at [http://localhost:5555](http://localhost:5555).

## Next steps

- Read [Conventions](../concepts/conventions.md) to understand how data is scoped
- Read [Roles & Permissions](../concepts/roles.md) to understand access control
- Follow the [Staff Guide](../staff-guide/dashboard.md) for a walkthrough of every workflow
