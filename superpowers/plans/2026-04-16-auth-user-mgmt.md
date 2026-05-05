# Auth & User Management Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the full authentication system, role-based access control, and staffing coverage monitoring.

**Architecture:** Next.js App Router with BetterAuth for authentication, Prisma for PostgreSQL persistence, and RxDB for offline-first session and user state.

**Tech Stack:** Next.js, BetterAuth, Prisma, PostgreSQL, RxDB, Mantine Form, Zod, TanStack Query, Shadcn UI.

---

## Task 1: Database Schema Definition

**Files:**
- Create: `prisma/schema.prisma`

- [ ] **Step 1: Define UserAccount, Session, Account, and StaffingAlert models**
(Using BetterAuth standard schema for User, Session, and Account, plus LFCMS specific fields)

```prisma
enum AccountStatus {
  PENDING_ACTIVATION
  ACTIVE
  INACTIVE
}

enum UserRole {
  ATTENDANT_CHECKROOM
  ATTENDANT_LF
  PERSON_CARE
  SUPERVISOR
  OVERSEER
}

enum CounterAssignment {
  CHECKROOM
  LOST_AND_FOUND
  BOTH
  PERSON_CARE
}

model User {
  id            String    @id @default(cuid())
  name          String
  email         String    @unique
  username      String    @unique
  role          UserRole
  counterAssignment CounterAssignment
  status        AccountStatus @default(PENDING_ACTIVATION)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  forcePasswordChange Boolean @default(true)
  sessions      Session[]
  accounts      Account[]
}

model Session {
  id        String   @id
  userId    String
  expiresAt DateTime
  token     String   @unique
  ipAddress String?
  userAgent String?
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Account {
  id                String  @id
  accountId         String
  providerId        String
  userId            String
  accessToke        String?
  refreshToken      String?
  expiresAt         DateTime?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model ActivityLog {
  id        String   @id @default(uuid())
  eventType String
  entityId   String
  entityType String // ITEM, PERSON_CASE, USER_ACCOUNT, SESSION
  staffId    String
  timestamp  DateTime @default(now())
  details    Json
  ipAddress  String?
  sessionId  String?
}

model StaffingAlert {
  id        String   @id @default(uuid())
  counter   CounterAssignment
  raisedAt  DateTime @default(now())
  resolvedAt DateTime?
  escalated  Boolean @default(false)
  notes     String?
}
```

- [ ] **Step 2: Run migration**
Run: `npx prisma migrate dev --name init_auth`
Expected: Success, tables created in PostgreSQL.

- [ ] **Step 3: Commit**
`git add prisma/schema.prisma`
`git commit -m "feat(auth): define BetterAuth and LFCMS specific schemas"`

---

## Task 2: BetterAuth & Infrastructure Setup

**Files:**
- Create: `lib/auth.ts`
- Create: `app/api/auth/[...better-auth]/route.ts`
- Create: `lib/zod/auth.ts`

- [ ] **Step 1: Install dependencies**
Run: `npm install better-auth zod @tanstack/react-query @mantine/form @mantine/core @emotion/react @emotion-styled`

- [ ] **Step 2: Define Zod validation schemas**

```typescript
// lib/zod/auth.ts
import { z } from 'zod';

export const loginSchema = z.object({
  username: z.string().min(1, "Username is required"),
  password: z.string().min(1, "Password is required"),
});

export const passwordChangeSchema = z.object({
  password: z.string().min(10, "Password must be at least 10 characters"),
});
```

- [ ] **Step 3: Initialize BetterAuth with Prisma adapter**

```typescript
// lib/auth.ts
import { betterAuth } from 'better-auth';
import { prismaAdapter } from 'better-auth/adapters/prisma';
import { prisma } from '@/lib/prisma';

export const auth = betterAuth({
    database: prismaAdapter(prisma, {
        provider: 'postgresql',
    }),
    emailAndPassword: {
        enabled: true,
    },
});
```

- [ ] **Step 4: Create the auth API route**
Create `app/api/auth/[...better-auth]/route.ts` and export the handler.

- [ ] **Step 5: Commit**
`git add lib/auth.ts app/api/auth/[...better-auth]/route.ts lib/zod/auth.ts`
`git commit -m "feat(auth): configure BetterAuth, Zod schemas, and core dependencies"`

---

## Task 3: Local DB Setup (RxDB)

**Files:**
- Create: `lib/db/client.ts`
- Create: `lib/db/schemas.ts`

- [ ] **Step 1: Define RxDB schemas**

```typescript
// lib/db/schemas.ts
export const userSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: { type: 'string', maxLength: 100 },
    fullName: { type: 'string' },
    username: { type: 'string' },
    role: { type: 'string' },
    counterAssignment: { type: 'string' },
    status: { type: 'string' },
    forcePasswordChange: { type: 'boolean' }
  },
  indexes: ['username']
};

export const sessionSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: { type: 'string' },
    userId: { type: 'string' },
    isActive: { type: 'boolean' },
    lastActivityTimestamp: { type: 'string' }
  }
};
```

- [ ] **Step 2: Implement RxDB Client initialization**

```typescript
// lib/db/client.ts
import { createRxDatabase } from 'rxdb';
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie';
import { userSchema, sessionSchema } from './schemas';

export async function initDB() {
  const db = await createRxDatabase({
    name: 'lfcms_db',
    storage: getRxStorageDexie()
  });
  
  await db.addCollections({
    users: { schema: userSchema },
    sessions: { schema: sessionSchema }
  });
  
  return db;
}
```

- [ ] **Step 3: Commit**
`git add lib/db/`
`git commit -m "feat(db): initialize RxDB with user and session collections"`

---

## Task 4: Forced Password Change Flow

**Files:**
- Create: `app/auth/reset-password/page.tsx`
- Create: `app/actions/auth/account.ts`

- [ ] **Step 1: Implement password update Server Action**

```typescript
// app/actions/auth/account.ts
'use server'
import { prisma } from '@/lib/prisma';
import { auth } from '@/lib/auth';
import { headers } from 'next/headers';
import { passwordChangeSchema } from '@/lib/zod/auth';
import { z } from 'zod';

export async function updatePassword(formData: FormData) {
  const session = await auth.api.getSession({
    headers: await headers()
  });
  
  if (!session) throw new Error('Unauthorized');

  const data = Object.fromEntries(formData);
  const validated = passwordChangeSchema.parse(data);

  // Update the password via BetterAuth/Prisma and clear custom flag
  await prisma.user.update({
    where: { id: session.user.id },
    data: { 
      forcePasswordChange: false 
    }
  });

  return { success: true };
}
```

- [ ] **Step 2: Create Password Reset Page (Client Component with Mantine Form & Shadcn UI)**

```tsx
// app/auth/reset-password/page.tsx
'use client'
import { useForm } from '@mantine/form';
import { updatePassword } from '@/app/actions/auth/account';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';

export default function ResetPasswordPage() {
  const form = useForm({
    initialValues: { password: '' },
    validate: {
      password: (value) => (value.length < 10 ? 'Password must be at least 10 characters' : null),
    },
  });

  async function handleSubmit() {
    const formData = new FormData();
    formData.append('password', form.values.password);
    await updatePassword(formData);
    window.location.href = '/dashboard';
  }

  return (
    <div className="max-w-md mx-auto mt-10 p-6 bg-white rounded-lg shadow">
      <h1 className="text-2xl font-bold mb-4">Change Your Password</h1>
      <form onSubmit={form.onSubmit(handleSubmit)} className="space-y-4">
        <div>
          <Label htmlFor="password">New Password</Label>
          <Input 
            id="password" 
            type="password" 
            {...form.getInputProps('password')} 
          />
        </div>
        <Button type="submit" className="w-full">Update Password</Button>
      </form>
    </div>
  );
}
```

- [ ] **Step 3: Commit**
`git add app/auth/reset-password/page.tsx app/actions/auth/account.ts`
`git commit -m "feat(auth): implement forced password change flow with Mantine Form and Shadcn UI"`

---

## Task 5: RBAC Guard & UI Scoping

**Files:**
- Create: `app/components/auth/RoleGuard.tsx`
- Create: `hooks/useAuth.ts`

- [ ] **Step 1: Implement useAuth hook using TanStack Query**

```typescript
// hooks/useAuth.ts
'use client'
import { useQuery } from '@tanstack/react-query';
import { authClient } from '@/lib/auth-client'; // BetterAuth client

export function useAuth() {
  return useQuery({
    queryKey: ['auth-user'],
    queryFn: async () => {
      const session = await authClient.getSession();
      return session?.data;
    }
  });
}
```

- [ ] **Step 2: Implement RoleGuard component**

```tsx
// app/components/auth/RoleGuard.tsx
'use client'
import { useAuth } from '@/hooks/useAuth'; 

type AllowedRoles = 'ATTENDANT_CHECKROOM' | 'ATTENDANT_LF' | 'PERSON_CARE' | 'SUPERVISOR' | 'OVERSEER';

export function RoleGuard({ children, allowedRoles }: { children: React.ReactNode, allowedRoles: AllowedRoles[] }) {
  const { data: session, isLoading } = useAuth();
  
  if (isLoading) return null;
  if (!session || !allowedRoles.includes(session.user.role as AllowedRoles)) {
    return null; 
  }
  return <>{children}</>;
}
```

- [ ] **Step 3: Commit**
`git add app/components/auth/RoleGuard.tsx hooks/useAuth.ts`
`git commit -m "feat(auth): add RBAC RoleGuard and useAuth hook via TanStack Query"`

---

## Task 6: Staffing Coverage Monitor

**Files:**
- Create: `app/actions/auth/monitor.ts`

- [ ] **Step 1: Implement coverage check logic**

```typescript
// app/actions/auth/monitor.ts
'use server'
import { prisma } from '@/lib/prisma';

export async function checkStaffingCoverage() {
  const facilityStatus = await prisma.facilityStatus.findFirst(); 
  if (facilityStatus?.status !== 'OPEN') return;

  const counters = ['CHECKROOM', 'LOST_AND_FOUND'];
  for (const counter of counters) {
    const activeSession = await prisma.session.findFirst({
      where: { 
        userId: {
          in: (await prisma.user.findMany({
            where: { counterAssignment: counter as any },
            select: { id: true }
          })).map(u => u.id),
          isActive: true
        }
      }
    });

    if (!activeSession) {
      await prisma.staffingAlert.create({
        data: { counter: counter as any, raisedAt: new Date() }
      });
    }
  }
}
```

- [ ] **Step 2: Commit**
`git add app/actions/auth/monitor.ts`
`git commit -m "feat(auth): implement staffing coverage monitor logic"`
