# Authentication & RBAC

## Authentication

Reunitar uses **BetterAuth** for session management with email/password credentials.

### Key files

| File | Purpose |
|---|---|
| `src/lib/auth.ts` | BetterAuth server configuration |
| `src/lib/auth-client.ts` | Browser auth client |
| `src/app/api/auth/[...all]/route.ts` | BetterAuth catch-all API route (segment name is `all`, not `better-auth`) |

### Accessing the session

**Server-side** (server actions, API routes):
```ts
import { auth } from '@/lib/auth'

const session = await auth.api.getSession({ headers: await headers() })
if (!session) redirect('/auth/login')
```

**Client-side** (React components):
```ts
import { authClient } from '@/lib/auth-client'

const { data: session } = authClient.useSession()
```

No TanStack Query is needed for session state — `authClient.useSession()` handles it.

### Session shape

`session.user` includes custom fields beyond the BetterAuth defaults. The `role` field is typed via BetterAuth's `inferSession` / `$Infer` utilities. Always use these utilities when accessing `role` in TypeScript — don't cast manually.

## RBAC

Roles are defined as a `const` array in `src/lib/roles.ts`:

```ts
export const USER_ROLES = [
  'ATTENDANT_CHECKROOM',
  'ATTENDANT_LF',
  'PERSON_CARE',
  'SUPERVISOR',
  'OVERSEER',
] as const

export type UserRole = (typeof USER_ROLES)[number]
```

Always import `UserRole` from `src/lib/roles.ts`. Never use inline string literals for role comparisons.

### UI enforcement

Wrap role-restricted UI in `RoleGuard`:

```tsx
import { RoleGuard } from '@/components/auth/RoleGuard'

<RoleGuard allowedRoles={['SUPERVISOR', 'OVERSEER']}>
  <SensitiveSection />
</RoleGuard>
```

`RoleGuard` hides children if the current user's role is not in `allowedRoles`. It does **not** block server-side access — it is a rendering convenience only.

### Server enforcement

Every server action and API route that reads or writes sensitive data must independently verify the session role:

```ts
const session = await auth.api.getSession({ headers: await headers() })
if (!session || !['SUPERVISOR', 'OVERSEER'].includes(session.user.role)) {
  return { error: 'Unauthorized' }
}
```

The UI guard and the server check are always paired — never rely on one without the other.

## Password flow

New users are created with `forcePasswordChange = true`. On their first login, BetterAuth redirects them to a password-change screen before they can access the workspace.

## Related

- [Roles & Permissions (Concept)](../concepts/roles.md)
- [User Management](../admin-guide/user-management.md)
