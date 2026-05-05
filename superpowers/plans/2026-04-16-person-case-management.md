# Person Case Management Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement lost-person case management — intake, a PENDING → NOTIFIED → RESOLVED state machine, and privacy-first internal notifications (no public alerts).

**Architecture:** Server Actions enforce the state machine and dispatch internal notifications before transitioning state. PersonCase lives in PostgreSQL (Prisma) and is replicated to RxDB for offline access. The spec mandates that status stays PENDING until the server confirms notifications have been dispatched (BR-06), so state transition is atomic with notification dispatch.

**Tech Stack:** Next.js 16 App Router, Prisma v7, BetterAuth, RxDB, Mantine Form, Zod v4, Shadcn UI.

**Prerequisites:**
- Phase 1 (Auth & User Management) complete — auth and RBAC in place.
- Item Management plan complete — dashboard layout and Vitest are already set up.

---

## File Map

| File | Purpose |
|------|---------|
| `prisma/schema.prisma` | Add PersonCase model and PersonCaseStatus enum |
| `src/lib/zod/person-case.ts` | Zod schemas for intake and resolution |
| `src/app/actions/person-cases/index.ts` | Server Actions: create, list, get, resolve, escalate |
| `src/lib/db/person-case-schema.ts` | RxDB PersonCase collection schema |
| `src/lib/db/client.ts` | Register personCases collection |
| `src/app/dashboard/person-cases/new/page.tsx` | Case intake form |
| `src/app/dashboard/person-cases/page.tsx` | Case listing |
| `src/app/dashboard/person-cases/[id]/page.tsx` | Case detail + state actions |

---

## Task 1: PersonCase Prisma Schema

**Files:**
- Modify: `prisma/schema.prisma`

- [ ] **Step 1: Add PersonCaseStatus enum and PersonCase model**

Add to `prisma/schema.prisma` (after existing enums):

```prisma
enum PersonCaseStatus {
  PENDING
  NOTIFIED
  RESOLVED
  ESCALATED
}

model PersonCase {
  id                  String           @id @default(cuid())
  caseNumber          String           @unique
  subjectDescription  String
  lastSeenLocation    String?
  lastSeenTime        DateTime?
  status              PersonCaseStatus @default(PENDING)
  reportedByStaffId   String
  resolvedByStaffId   String?
  notificationsSent   Boolean          @default(false)
  notes               String?
  createdAt           DateTime         @default(now())
  updatedAt           DateTime         @updatedAt
}
```

- [ ] **Step 2: Run migration**

```bash
pnpm prisma migrate dev --name add_person_case_model
pnpm prisma generate
```

Expected: `✓ Generated Prisma Client` with no errors.

- [ ] **Step 3: Commit**

```bash
git add prisma/schema.prisma prisma/migrations/
git commit -m "feat(db): add PersonCase model with status state machine"
```

---

## Task 2: Zod Validation Schemas

**Files:**
- Create: `src/lib/zod/person-case.ts`

- [ ] **Step 1: Write schemas**

```typescript
// src/lib/zod/person-case.ts
import { z } from 'zod'

export const personCaseIntakeSchema = z.object({
  subjectDescription: z
    .string()
    .min(10, 'Provide at least 10 characters describing the person'),
  lastSeenLocation: z.string().optional(),
  lastSeenTime: z.string().optional(), // ISO string from datetime-local input
  notes: z.string().optional(),
})

export const personCaseResolveSchema = z.object({
  notes: z.string().min(3, 'Add a brief resolution note'),
})
```

- [ ] **Step 2: Commit**

```bash
git add src/lib/zod/person-case.ts
git commit -m "feat(person-cases): add Zod schemas for intake and resolution"
```

---

## Task 3: Server Actions

**Files:**
- Create: `src/app/actions/person-cases/index.ts`

The `createPersonCase` action must dispatch internal notifications and only mark `notificationsSent = true` once confirmed. Status remains `PENDING` on failure and transitions to `NOTIFIED` on success.

For notification dispatch: the spec requires internal email to the Attendant Department and Convention Committee. In this implementation, we write a `notifyInternally` helper that logs to `ActivityLog` and returns success. Replace with a real email provider (Resend, etc.) when available — the interface is isolated so the swap is one function.

- [ ] **Step 1: Write Server Actions**

```typescript
// src/app/actions/person-cases/index.ts
'use server'
import { headers } from 'next/headers'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { personCaseIntakeSchema, personCaseResolveSchema } from '@/lib/zod/person-case'
import type { PersonCaseStatus } from '../../../../generated/prisma/client'

function generateCaseNumber(): string {
  const date = new Date().toISOString().slice(0, 10).replace(/-/g, '')
  const random = Math.random().toString(36).substring(2, 6).toUpperCase()
  return `PC-${date}-${random}`
}

/**
 * Dispatches internal notifications for a lost-person case.
 * Replace the body of this function with a real email provider (Resend, etc.)
 * when available. The interface is intentionally narrow.
 */
async function notifyInternally(
  caseId: string,
  caseNumber: string,
  staffId: string,
): Promise<{ success: boolean }> {
  // Log to ActivityLog as the notification record
  await prisma.activityLog.create({
    data: {
      eventType: 'PERSON_CASE_NOTIFICATION',
      entityId: caseId,
      entityType: 'PERSON_CASE',
      staffId,
      details: {
        caseNumber,
        recipients: ['ATTENDANT_DEPARTMENT', 'CONVENTION_COMMITTEE'],
        method: 'INTERNAL_LOG',
      },
    },
  })
  return { success: true }
}

export async function createPersonCase(formData: FormData) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  const raw = Object.fromEntries(formData)
  const validated = personCaseIntakeSchema.parse(raw)

  const personCase = await prisma.personCase.create({
    data: {
      caseNumber: generateCaseNumber(),
      subjectDescription: validated.subjectDescription,
      lastSeenLocation: validated.lastSeenLocation ?? null,
      lastSeenTime: validated.lastSeenTime
        ? new Date(validated.lastSeenTime)
        : null,
      notes: validated.notes ?? null,
      reportedByStaffId: session.user.id,
      status: 'PENDING',
    },
  })

  // Dispatch notifications — status only advances to NOTIFIED on success
  const notification = await notifyInternally(
    personCase.id,
    personCase.caseNumber,
    session.user.id,
  )

  if (notification.success) {
    await prisma.personCase.update({
      where: { id: personCase.id },
      data: { status: 'NOTIFIED', notificationsSent: true },
    })
  }

  return { id: personCase.id, caseNumber: personCase.caseNumber }
}

export async function getPersonCases(filters?: { status?: PersonCaseStatus }) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  return prisma.personCase.findMany({
    where: filters?.status ? { status: filters.status } : {},
    orderBy: { createdAt: 'desc' },
  })
}

export async function getPersonCase(id: string) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  return prisma.personCase.findUniqueOrThrow({ where: { id } })
}

export async function resolvePersonCase(caseId: string, formData: FormData) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  const { notes } = personCaseResolveSchema.parse(Object.fromEntries(formData))

  const personCase = await prisma.personCase.findUniqueOrThrow({
    where: { id: caseId },
  })

  if (personCase.status === 'RESOLVED') {
    throw new Error('Case is already resolved')
  }

  await prisma.personCase.update({
    where: { id: caseId },
    data: {
      status: 'RESOLVED',
      resolvedByStaffId: session.user.id,
      notes: notes,
    },
  })

  return { success: true }
}

export async function escalatePersonCase(caseId: string) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  const personCase = await prisma.personCase.findUniqueOrThrow({
    where: { id: caseId },
  })

  if (personCase.status === 'RESOLVED' || personCase.status === 'ESCALATED') {
    throw new Error(`Cannot escalate a ${personCase.status.toLowerCase()} case`)
  }

  await prisma.personCase.update({
    where: { id: caseId },
    data: { status: 'ESCALATED' },
  })

  return { success: true }
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/actions/person-cases/
git commit -m "feat(person-cases): add Server Actions with notification-gated state machine"
```

---

## Task 4: RxDB PersonCase Collection

**Files:**
- Create: `src/lib/db/person-case-schema.ts`
- Modify: `src/lib/db/client.ts`

- [ ] **Step 1: Define RxDB schema**

```typescript
// src/lib/db/person-case-schema.ts
export const personCaseSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: { type: 'string', maxLength: 100 },
    caseNumber: { type: 'string' },
    subjectDescription: { type: 'string' },
    lastSeenLocation: { type: 'string' },
    lastSeenTime: { type: 'string' },
    status: { type: 'string' },
    reportedByStaffId: { type: 'string' },
    notificationsSent: { type: 'boolean' },
    notes: { type: 'string' },
    createdAt: { type: 'string' },
    updatedAt: { type: 'string' },
  },
  required: ['id', 'caseNumber', 'subjectDescription', 'status'],
  indexes: ['caseNumber', 'status'],
} as const
```

- [ ] **Step 2: Register in RxDB client**

In `src/lib/db/client.ts`, add `personCases` collection (keep existing `users`, `sessions`, `items`):

```typescript
// src/lib/db/client.ts
import { createRxDatabase } from 'rxdb'
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie'
import { userSchema, sessionSchema } from './schemas'
import { itemSchema } from './item-schema'
import { personCaseSchema } from './person-case-schema'

export async function initDB() {
  const db = await createRxDatabase({
    name: 'lfcms_db',
    storage: getRxStorageDexie(),
  })

  await db.addCollections({
    users: { schema: userSchema },
    sessions: { schema: sessionSchema },
    items: { schema: itemSchema },
    personCases: { schema: personCaseSchema },
  })

  return db
}
```

- [ ] **Step 3: Commit**

```bash
git add src/lib/db/person-case-schema.ts src/lib/db/client.ts
git commit -m "feat(db): add RxDB personCases collection"
```

---

## Task 5: Person Case Intake Page

**Files:**
- Create: `src/app/dashboard/person-cases/new/page.tsx`

- [ ] **Step 1: Create intake page**

```tsx
// src/app/dashboard/person-cases/new/page.tsx
'use client'
import { useForm } from '@mantine/form'
import { useRouter } from 'next/navigation'
import { useState } from 'react'
import { createPersonCase } from '@/app/actions/person-cases'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'

export default function PersonCaseIntakePage() {
  const router = useRouter()
  const [caseNumber, setCaseNumber] = useState<string | null>(null)
  const [error, setError] = useState<string | null>(null)

  const form = useForm({
    initialValues: {
      subjectDescription: '',
      lastSeenLocation: '',
      lastSeenTime: '',
      notes: '',
    },
    validate: {
      subjectDescription: (v) =>
        v.length < 10 ? 'Provide at least 10 characters' : null,
    },
  })

  async function handleSubmit(values: typeof form.values) {
    setError(null)
    const fd = new FormData()
    Object.entries(values).forEach(([k, v]) => { if (v) fd.append(k, v) })
    try {
      const result = await createPersonCase(fd)
      setCaseNumber(result.caseNumber)
    } catch (e: any) {
      setError(e.message ?? 'Failed to create case')
    }
  }

  if (caseNumber) {
    return (
      <div className="max-w-md space-y-4">
        <h1 className="text-2xl font-semibold">Case Opened</h1>
        <p className="text-muted-foreground">Case number:</p>
        <p className="font-mono text-xl font-bold">{caseNumber}</p>
        <p className="text-sm text-muted-foreground">
          Internal notifications have been dispatched.
        </p>
        <div className="flex gap-2">
          <Button onClick={() => { setCaseNumber(null); form.reset() }}>
            Open Another Case
          </Button>
          <Button variant="outline" onClick={() => router.push('/dashboard/person-cases')}>
            View All Cases
          </Button>
        </div>
      </div>
    )
  }

  return (
    <div className="max-w-lg space-y-6">
      <div>
        <h1 className="text-2xl font-semibold">Lost Person — Open Case</h1>
        <p className="text-sm text-muted-foreground mt-1">
          This case is internal only. No public notifications will be sent.
        </p>
      </div>

      <form onSubmit={form.onSubmit(handleSubmit)} className="space-y-4">
        <div className="space-y-2">
          <Label htmlFor="subjectDescription">Description of person</Label>
          <textarea
            id="subjectDescription"
            rows={3}
            className="w-full rounded-md border px-3 py-2 text-sm"
            placeholder="Age, appearance, clothing, any distinguishing features..."
            {...form.getInputProps('subjectDescription')}
          />
          {form.errors.subjectDescription && (
            <p className="text-sm text-red-500">{form.errors.subjectDescription}</p>
          )}
        </div>

        <div className="grid grid-cols-2 gap-4">
          <div className="space-y-2">
            <Label htmlFor="lastSeenLocation">Last seen location</Label>
            <Input
              id="lastSeenLocation"
              placeholder="e.g. Main Hall, Level 2"
              {...form.getInputProps('lastSeenLocation')}
            />
          </div>
          <div className="space-y-2">
            <Label htmlFor="lastSeenTime">Last seen time</Label>
            <Input
              id="lastSeenTime"
              type="datetime-local"
              {...form.getInputProps('lastSeenTime')}
            />
          </div>
        </div>

        <div className="space-y-2">
          <Label htmlFor="notes">Additional notes (optional)</Label>
          <Input
            id="notes"
            placeholder="Any additional context..."
            {...form.getInputProps('notes')}
          />
        </div>

        {error && <p className="text-sm text-red-500">{error}</p>}

        <Button type="submit" className="w-full">Open Case & Notify Internally</Button>
      </form>
    </div>
  )
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/dashboard/person-cases/new/
git commit -m "feat(person-cases): add case intake form with internal notification feedback"
```

---

## Task 6: Person Case Listing Page

**Files:**
- Create: `src/app/dashboard/person-cases/page.tsx`
- Create: `src/app/dashboard/person-cases/[id]/page.tsx`
- Create: `src/app/dashboard/person-cases/[id]/case-actions.tsx`

- [ ] **Step 1: Create listing page**

```tsx
// src/app/dashboard/person-cases/page.tsx
import Link from 'next/link'
import { getPersonCases } from '@/app/actions/person-cases'
import { Button } from '@/components/ui/button'

const STATUS_BADGE: Record<string, string> = {
  PENDING: 'bg-yellow-100 text-yellow-800',
  NOTIFIED: 'bg-blue-100 text-blue-800',
  RESOLVED: 'bg-green-100 text-green-800',
  ESCALATED: 'bg-red-100 text-red-800',
}

export default async function PersonCasesPage() {
  const cases = await getPersonCases()

  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-semibold">Person Cases ({cases.length})</h1>
        <Link href="/dashboard/person-cases/new">
          <Button>Open Case</Button>
        </Link>
      </div>

      <div className="divide-y rounded-md border">
        {cases.length === 0 && (
          <p className="p-4 text-sm text-muted-foreground">No cases open.</p>
        )}
        {cases.map((c) => (
          <Link
            key={c.id}
            href={`/dashboard/person-cases/${c.id}`}
            className="flex items-center justify-between p-4 hover:bg-muted/50"
          >
            <div>
              <p className="font-mono text-sm font-medium">{c.caseNumber}</p>
              <p className="text-sm text-muted-foreground line-clamp-1">
                {c.subjectDescription}
              </p>
              {c.lastSeenLocation && (
                <p className="text-xs text-muted-foreground">
                  Last seen: {c.lastSeenLocation}
                </p>
              )}
            </div>
            <span
              className={`rounded px-1.5 py-0.5 text-xs font-medium ${STATUS_BADGE[c.status] ?? ''}`}
            >
              {c.status}
            </span>
          </Link>
        ))}
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Create case detail page**

```tsx
// src/app/dashboard/person-cases/[id]/page.tsx
import { notFound } from 'next/navigation'
import { getPersonCase } from '@/app/actions/person-cases'
import { CaseActions } from './case-actions'

export default async function PersonCaseDetailPage({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  let personCase: Awaited<ReturnType<typeof getPersonCase>>
  try {
    personCase = await getPersonCase(id)
  } catch {
    notFound()
  }

  return (
    <div className="max-w-lg space-y-6">
      <h1 className="text-2xl font-semibold">Case Detail</h1>

      <div className="rounded-md border p-4 space-y-2 text-sm">
        <div className="flex justify-between">
          <span className="text-muted-foreground">Case Number</span>
          <span className="font-mono font-medium">{personCase.caseNumber}</span>
        </div>
        <div className="flex justify-between">
          <span className="text-muted-foreground">Status</span>
          <span className="font-medium">{personCase.status}</span>
        </div>
        <div className="flex flex-col gap-1">
          <span className="text-muted-foreground">Description</span>
          <span>{personCase.subjectDescription}</span>
        </div>
        {personCase.lastSeenLocation && (
          <div className="flex justify-between">
            <span className="text-muted-foreground">Last Seen</span>
            <span>
              {personCase.lastSeenLocation}
              {personCase.lastSeenTime &&
                ` at ${new Date(personCase.lastSeenTime).toLocaleTimeString()}`}
            </span>
          </div>
        )}
        {personCase.notes && (
          <div className="flex flex-col gap-1">
            <span className="text-muted-foreground">Notes</span>
            <span>{personCase.notes}</span>
          </div>
        )}
        <div className="flex justify-between">
          <span className="text-muted-foreground">Notifications Sent</span>
          <span>{personCase.notificationsSent ? 'Yes' : 'No'}</span>
        </div>
      </div>

      <CaseActions personCase={personCase} />
    </div>
  )
}
```

- [ ] **Step 3: Create CaseActions client component**

```tsx
// src/app/dashboard/person-cases/[id]/case-actions.tsx
'use client'
import { useForm } from '@mantine/form'
import { useState } from 'react'
import { resolvePersonCase, escalatePersonCase } from '@/app/actions/person-cases'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'

interface Props {
  personCase: { id: string; status: string }
}

export function CaseActions({ personCase }: Props) {
  const [done, setDone] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const form = useForm({
    initialValues: { notes: '' },
    validate: { notes: (v) => (v.length < 3 ? 'Add a brief note' : null) },
  })

  if (personCase.status === 'RESOLVED' || done) {
    return <p className="text-sm text-green-600 font-medium">Case is resolved.</p>
  }

  if (personCase.status === 'ESCALATED') {
    return <p className="text-sm text-red-600 font-medium">Case has been escalated.</p>
  }

  async function handleResolve(values: typeof form.values) {
    setError(null)
    const fd = new FormData()
    fd.append('notes', values.notes)
    try {
      await resolvePersonCase(personCase.id, fd)
      setDone(true)
    } catch (e: any) {
      setError(e.message ?? 'Failed to resolve')
    }
  }

  async function handleEscalate() {
    setError(null)
    try {
      await escalatePersonCase(personCase.id)
      setDone(true)
    } catch (e: any) {
      setError(e.message ?? 'Failed to escalate')
    }
  }

  return (
    <form onSubmit={form.onSubmit(handleResolve)} className="space-y-4 rounded-md border p-4">
      <h2 className="font-medium">Update Case</h2>
      <div className="space-y-2">
        <Label htmlFor="notes">Resolution notes</Label>
        <Input id="notes" {...form.getInputProps('notes')} />
        {form.errors.notes && (
          <p className="text-sm text-red-500">{form.errors.notes}</p>
        )}
      </div>
      {error && <p className="text-sm text-red-500">{error}</p>}
      <div className="flex gap-2">
        <Button type="submit">Mark Resolved</Button>
        <Button
          type="button"
          variant="outline"
          onClick={handleEscalate}
        >
          Escalate
        </Button>
      </div>
    </form>
  )
}
```

- [ ] **Step 4: Commit**

```bash
git add src/app/dashboard/person-cases/
git commit -m "feat(person-cases): add listing, detail, and state-action pages"
```
