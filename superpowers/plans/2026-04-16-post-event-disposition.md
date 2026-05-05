# Post-Event Disposition & Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement post-event disposition workflows (cash transfer, 60-day escalation, low-value disposal queue), facility open/close status management, and RxDB-to-PostgreSQL offline sync with last-write-wins conflict resolution.

**Architecture:** Disposition workflows are Server Actions triggered by Supervisors/Overseers from the disposition dashboard. Facility status is a single-row PostgreSQL table toggled via Server Action. RxDB sync uses the `replicateRxCollection` plugin — a pull handler fetches rows updated since a checkpoint, a push handler sends local writes to Server Actions. Conflicts are resolved by `updatedAt` timestamp (last-write-wins) and logged to a `ConflictLog` table.

**Tech Stack:** Next.js 16 App Router, Prisma v7, BetterAuth, RxDB replication plugin, Zod v4, Shadcn UI.

**Prerequisites:**
- Phase 1 (Auth & User Management) complete.
- Item Management plan complete — Item model, dashboard layout in place.
- Person Case Management plan complete — PersonCase model in place.

---

## File Map

| File | Purpose |
|------|---------|
| `prisma/schema.prisma` | Add FacilityStatus and ConflictLog models |
| `src/app/actions/facility/index.ts` | Server Actions: getFacilityStatus, setFacilityStatus |
| `src/app/actions/disposition/index.ts` | Server Actions: processCashTransfer, runEscalationJob, submitDisposalRequest, getDisposalQueue |
| `src/app/api/sync/items/route.ts` | API routes for RxDB pull/push (items) |
| `src/app/api/sync/person-cases/route.ts` | API routes for RxDB pull/push (person-cases) |
| `src/lib/db/sync.ts` | RxDB replication setup helper |
| `src/app/dashboard/disposition/page.tsx` | Disposition panel (SUPERVISOR+ only) |

---

## Task 1: FacilityStatus & ConflictLog Schema

**Files:**
- Modify: `prisma/schema.prisma`

- [ ] **Step 1: Add models**

Add to `prisma/schema.prisma`:

```prisma
enum FacilityStatusValue {
  OPEN
  CLOSED
}

model FacilityStatus {
  id        String              @id @default(cuid())
  status    FacilityStatusValue @default(CLOSED)
  updatedBy String
  updatedAt DateTime            @updatedAt
}

model ConflictLog {
  id            String   @id @default(uuid())
  entityType    String
  entityId      String
  previousState Json
  newState      Json
  resolvedAt    DateTime @default(now())
  resolvedBy    String   @default("last-write-wins")
}
```

- [ ] **Step 2: Seed initial FacilityStatus row**

Add a seed step — the table must always have exactly one row:

```bash
# After migration, run this once to seed the initial row
pnpm prisma db seed
```

Create `prisma/seed.ts`:

```typescript
// prisma/seed.ts
import 'dotenv/config'
import { PrismaPg } from '@prisma/adapter-pg'
import { PrismaClient } from '../generated/prisma/client'

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL! })
const prisma = new PrismaClient({ adapter })

async function main() {
  const existing = await prisma.facilityStatus.findFirst()
  if (!existing) {
    await prisma.facilityStatus.create({
      data: { status: 'CLOSED', updatedBy: 'seed' },
    })
    console.log('FacilityStatus row created')
  } else {
    console.log('FacilityStatus already exists, skipping')
  }
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect())
```

Add to `prisma.config.ts` migrations seed (already partially configured):

In `prisma.config.ts`, update:
```typescript
import { defineConfig } from 'prisma/config'

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
    seed: 'npx tsx prisma/seed.ts',
  },
  datasource: {
    url: process.env['DATABASE_URL'],
  },
})
```

- [ ] **Step 3: Run migration and seed**

```bash
pnpm prisma migrate dev --name add_facility_status_conflict_log
pnpm prisma generate
pnpm prisma db seed
```

Expected: `FacilityStatus row created`

- [ ] **Step 4: Commit**

```bash
git add prisma/schema.prisma prisma/migrations/ prisma/seed.ts prisma.config.ts
git commit -m "feat(db): add FacilityStatus and ConflictLog models with seed"
```

---

## Task 2: Facility Status Server Actions

**Files:**
- Create: `src/app/actions/facility/index.ts`

- [ ] **Step 1: Write Server Actions**

```typescript
// src/app/actions/facility/index.ts
'use server'
import { headers } from 'next/headers'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import type { FacilityStatusValue } from '../../../../generated/prisma/client'

export async function getFacilityStatus() {
  return prisma.facilityStatus.findFirstOrThrow()
}

export async function setFacilityStatus(status: FacilityStatusValue) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  const role = (session.user as any).role as string
  if (!['SUPERVISOR', 'OVERSEER'].includes(role)) {
    throw new Error('Insufficient permissions')
  }

  const existing = await prisma.facilityStatus.findFirstOrThrow()

  return prisma.facilityStatus.update({
    where: { id: existing.id },
    data: { status, updatedBy: session.user.id },
  })
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/actions/facility/
git commit -m "feat(facility): add facility status Server Actions"
```

---

## Task 3: Disposition Server Actions

**Files:**
- Create: `src/app/actions/disposition/index.ts`

The three disposition workflows:
- **Cash Transfer** — finds all CHECKED_IN CASH items, marks them TRANSFERRED. Only runs when facility is CLOSED.
- **Escalation Job** — finds CHECKED_IN items older than 60 days with HIGH valueTier or SECURE_ONLY sensitivity, marks them ESCALATED.
- **Disposal Request** — marks a single low-value item DISPOSED (pending Committee approval — logged to ActivityLog).

- [ ] **Step 1: Write Server Actions**

```typescript
// src/app/actions/disposition/index.ts
'use server'
import { headers } from 'next/headers'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'

async function requireSupervisorOrAbove(session: { user: { id: string } }) {
  const role = (session.user as any).role as string
  if (!['SUPERVISOR', 'OVERSEER'].includes(role)) {
    throw new Error('Insufficient permissions — requires SUPERVISOR or OVERSEER')
  }
}

export async function processCashTransfer() {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')
  await requireSupervisorOrAbove(session)

  const facilityStatus = await prisma.facilityStatus.findFirstOrThrow()
  if (facilityStatus.status !== 'CLOSED') {
    throw new Error('Cash transfer can only run when facility is CLOSED')
  }

  const cashItems = await prisma.item.findMany({
    where: { category: 'CASH', status: 'CHECKED_IN' },
    select: { id: true },
  })

  if (cashItems.length === 0) return { transferred: 0 }

  await prisma.item.updateMany({
    where: { id: { in: cashItems.map((i) => i.id) } },
    data: { status: 'TRANSFERRED', retrievalStaffId: session.user.id, retrievalTimestamp: new Date() },
  })

  await prisma.activityLog.create({
    data: {
      eventType: 'CASH_TRANSFER_PROCESSED',
      entityId: 'BATCH',
      entityType: 'ITEM',
      staffId: session.user.id,
      details: { count: cashItems.length, itemIds: cashItems.map((i) => i.id) },
    },
  })

  return { transferred: cashItems.length }
}

export async function runEscalationJob() {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')
  await requireSupervisorOrAbove(session)

  const sixtyDaysAgo = new Date()
  sixtyDaysAgo.setDate(sixtyDaysAgo.getDate() - 60)

  const toEscalate = await prisma.item.findMany({
    where: {
      status: 'CHECKED_IN',
      createdAt: { lt: sixtyDaysAgo },
      OR: [{ valueTier: 'HIGH' }, { sensitivity: 'SECURE_ONLY' }],
    },
    select: { id: true },
  })

  if (toEscalate.length === 0) return { escalated: 0 }

  await prisma.item.updateMany({
    where: { id: { in: toEscalate.map((i) => i.id) } },
    data: { status: 'ESCALATED' },
  })

  await prisma.activityLog.create({
    data: {
      eventType: 'ESCALATION_JOB_RUN',
      entityId: 'BATCH',
      entityType: 'ITEM',
      staffId: session.user.id,
      details: { count: toEscalate.length, itemIds: toEscalate.map((i) => i.id) },
    },
  })

  return { escalated: toEscalate.length }
}

export async function submitDisposalRequest(itemId: string) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')
  await requireSupervisorOrAbove(session)

  const item = await prisma.item.findUniqueOrThrow({ where: { id: itemId } })

  if (item.status !== 'CHECKED_IN') {
    throw new Error('Only CHECKED_IN items can be submitted for disposal')
  }
  if (item.valueTier === 'HIGH' || item.sensitivity === 'SECURE_ONLY') {
    throw new Error('High-value or secure items must go through escalation, not disposal')
  }

  await prisma.item.update({
    where: { id: itemId },
    data: { status: 'DISPOSED', retrievalStaffId: session.user.id, retrievalTimestamp: new Date() },
  })

  await prisma.activityLog.create({
    data: {
      eventType: 'DISPOSAL_REQUESTED',
      entityId: itemId,
      entityType: 'ITEM',
      staffId: session.user.id,
      details: { trackingCode: item.trackingCode, category: item.category },
    },
  })

  return { success: true }
}

export async function getDisposalQueue() {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  return prisma.item.findMany({
    where: { status: 'CHECKED_IN', valueTier: { not: 'HIGH' }, sensitivity: 'PUBLIC' },
    orderBy: { createdAt: 'asc' },
  })
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/actions/disposition/
git commit -m "feat(disposition): add cash transfer, escalation, and disposal Server Actions"
```

---

## Task 4: RxDB Sync API Routes

**Files:**
- Create: `src/app/api/sync/items/route.ts`
- Create: `src/app/api/sync/person-cases/route.ts`

RxDB replication uses a pull/push protocol. Pull fetches rows updated after a checkpoint (an ISO timestamp). Push sends local writes to the server. Conflicts are resolved by comparing `updatedAt` — the most recent wins, and the loser is written to `ConflictLog`.

- [ ] **Step 1: Create items sync route**

```typescript
// src/app/api/sync/items/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { headers } from 'next/headers'

export async function GET(req: NextRequest) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const checkpoint = req.nextUrl.searchParams.get('checkpoint')
  const since = checkpoint ? new Date(checkpoint) : new Date(0)

  const items = await prisma.item.findMany({
    where: { updatedAt: { gt: since } },
    orderBy: { updatedAt: 'asc' },
    take: 100,
  })

  const newCheckpoint = items.length > 0
    ? items[items.length - 1].updatedAt.toISOString()
    : checkpoint

  return NextResponse.json({ documents: items, checkpoint: newCheckpoint })
}

export async function POST(req: NextRequest) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { rows } = await req.json() as { rows: Array<{ newDocumentState: any; assumedMasterState?: any }> }
  const conflicts: any[] = []

  for (const row of rows) {
    const local = row.newDocumentState
    const existing = await prisma.item.findUnique({ where: { id: local.id } })

    if (existing && row.assumedMasterState) {
      const serverNewer = existing.updatedAt > new Date(row.assumedMasterState.updatedAt)
      if (serverNewer) {
        // Conflict: server wins (last-write-wins by server clock)
        await prisma.conflictLog.create({
          data: {
            entityType: 'ITEM',
            entityId: local.id,
            previousState: row.assumedMasterState,
            newState: existing,
          },
        })
        conflicts.push(existing)
        continue
      }
    }

    // Apply local write
    await prisma.item.upsert({
      where: { id: local.id },
      create: local,
      update: { ...local, updatedAt: new Date() },
    })
  }

  return NextResponse.json({ conflicts })
}
```

- [ ] **Step 2: Create person-cases sync route**

```typescript
// src/app/api/sync/person-cases/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { headers } from 'next/headers'

export async function GET(req: NextRequest) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const checkpoint = req.nextUrl.searchParams.get('checkpoint')
  const since = checkpoint ? new Date(checkpoint) : new Date(0)

  const cases = await prisma.personCase.findMany({
    where: { updatedAt: { gt: since } },
    orderBy: { updatedAt: 'asc' },
    take: 100,
  })

  const newCheckpoint = cases.length > 0
    ? cases[cases.length - 1].updatedAt.toISOString()
    : checkpoint

  return NextResponse.json({ documents: cases, checkpoint: newCheckpoint })
}

export async function POST(req: NextRequest) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { rows } = await req.json() as { rows: Array<{ newDocumentState: any; assumedMasterState?: any }> }
  const conflicts: any[] = []

  for (const row of rows) {
    const local = row.newDocumentState
    const existing = await prisma.personCase.findUnique({ where: { id: local.id } })

    if (existing && row.assumedMasterState) {
      const serverNewer = existing.updatedAt > new Date(row.assumedMasterState.updatedAt)
      if (serverNewer) {
        await prisma.conflictLog.create({
          data: {
            entityType: 'PERSON_CASE',
            entityId: local.id,
            previousState: row.assumedMasterState,
            newState: existing,
          },
        })
        conflicts.push(existing)
        continue
      }
    }

    await prisma.personCase.upsert({
      where: { id: local.id },
      create: local,
      update: { ...local, updatedAt: new Date() },
    })
  }

  return NextResponse.json({ conflicts })
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/sync/
git commit -m "feat(sync): add RxDB pull/push API routes for items and person-cases"
```

---

## Task 5: RxDB Replication Setup

**Files:**
- Create: `src/lib/db/sync.ts`

- [ ] **Step 1: Install RxDB replication plugin**

The replication plugin is bundled with RxDB — no extra install needed. Import from `rxdb/plugins/replication`.

- [ ] **Step 2: Write sync helper**

```typescript
// src/lib/db/sync.ts
import { replicateRxCollection } from 'rxdb/plugins/replication'
import type { RxDatabase } from 'rxdb'

type SyncableCollection = 'items' | 'personCases'

const COLLECTION_ENDPOINTS: Record<SyncableCollection, string> = {
  items: '/api/sync/items',
  personCases: '/api/sync/person-cases',
}

export function startSync(db: RxDatabase, collection: SyncableCollection) {
  const endpoint = COLLECTION_ENDPOINTS[collection]

  return replicateRxCollection({
    collection: (db as any)[collection],
    replicationIdentifier: `lfcms-sync-${collection}`,
    live: true,
    retryTime: 5000,

    pull: {
      async handler(lastCheckpoint: string | undefined) {
        const url = lastCheckpoint
          ? `${endpoint}?checkpoint=${encodeURIComponent(lastCheckpoint)}`
          : endpoint
        const res = await fetch(url)
        if (!res.ok) throw new Error(`Pull failed: ${res.status}`)
        const { documents, checkpoint } = await res.json()
        return { documents, checkpoint }
      },
      batchSize: 100,
    },

    push: {
      async handler(rows) {
        const res = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ rows }),
        })
        if (!res.ok) throw new Error(`Push failed: ${res.status}`)
        const { conflicts } = await res.json()
        return conflicts
      },
      batchSize: 50,
    },
  })
}
```

- [ ] **Step 3: Commit**

```bash
git add src/lib/db/sync.ts
git commit -m "feat(db): add RxDB replication helper for offline sync"
```

---

## Task 6: Disposition Dashboard Page

**Files:**
- Create: `src/app/dashboard/disposition/page.tsx`

This page is SUPERVISOR+ only. It shows facility status toggle, item counts, and buttons for the three disposition actions.

- [ ] **Step 1: Create disposition page**

```tsx
// src/app/dashboard/disposition/page.tsx
import { getFacilityStatus } from '@/app/actions/facility'
import { getItems } from '@/app/actions/items'
import { RoleGuard } from '@/components/auth/RoleGuard'
import { DispositionActions } from './disposition-actions'

export default async function DispositionPage() {
  const [facilityStatus, items] = await Promise.all([
    getFacilityStatus(),
    getItems(),
  ])

  const cashItems = items.filter((i) => i.category === 'CASH' && i.status === 'CHECKED_IN')
  const sixtyDaysAgo = new Date()
  sixtyDaysAgo.setDate(sixtyDaysAgo.getDate() - 60)
  const escalatableItems = items.filter(
    (i) =>
      i.status === 'CHECKED_IN' &&
      new Date(i.createdAt) < sixtyDaysAgo &&
      (i.valueTier === 'HIGH' || i.sensitivity === 'SECURE_ONLY'),
  )
  const disposalCandidates = items.filter(
    (i) =>
      i.status === 'CHECKED_IN' &&
      i.valueTier !== 'HIGH' &&
      i.sensitivity === 'PUBLIC',
  )

  return (
    <RoleGuard allowedRoles={['SUPERVISOR', 'OVERSEER']}>
      <div className="space-y-8">
        <h1 className="text-2xl font-semibold">Post-Event Disposition</h1>

        <DispositionActions
          facilityStatus={facilityStatus.status}
          cashItemCount={cashItems.length}
          escalatableCount={escalatableItems.length}
          disposalCandidateCount={disposalCandidates.length}
        />
      </div>
    </RoleGuard>
  )
}
```

- [ ] **Step 2: Create DispositionActions client component**

```tsx
// src/app/dashboard/disposition/disposition-actions.tsx
'use client'
import { useState } from 'react'
import { setFacilityStatus } from '@/app/actions/facility'
import { processCashTransfer, runEscalationJob } from '@/app/actions/disposition'
import { Button } from '@/components/ui/button'

interface Props {
  facilityStatus: 'OPEN' | 'CLOSED'
  cashItemCount: number
  escalatableCount: number
  disposalCandidateCount: number
}

export function DispositionActions({
  facilityStatus,
  cashItemCount,
  escalatableCount,
  disposalCandidateCount,
}: Props) {
  const [status, setStatus] = useState(facilityStatus)
  const [result, setResult] = useState<string | null>(null)
  const [error, setError] = useState<string | null>(null)

  async function handleToggleFacility() {
    setError(null)
    const next = status === 'OPEN' ? 'CLOSED' : 'OPEN'
    try {
      await setFacilityStatus(next)
      setStatus(next)
    } catch (e: any) {
      setError(e.message)
    }
  }

  async function handleCashTransfer() {
    setError(null)
    setResult(null)
    try {
      const r = await processCashTransfer()
      setResult(`Cash transfer complete — ${r.transferred} item(s) transferred.`)
    } catch (e: any) {
      setError(e.message)
    }
  }

  async function handleEscalation() {
    setError(null)
    setResult(null)
    try {
      const r = await runEscalationJob()
      setResult(`Escalation job complete — ${r.escalated} item(s) escalated.`)
    } catch (e: any) {
      setError(e.message)
    }
  }

  return (
    <div className="space-y-6">
      {/* Facility Status */}
      <div className="rounded-md border p-4 space-y-3">
        <h2 className="font-medium">Facility Status</h2>
        <div className="flex items-center gap-4">
          <span
            className={`rounded px-2 py-1 text-sm font-medium ${
              status === 'OPEN'
                ? 'bg-green-100 text-green-800'
                : 'bg-gray-100 text-gray-800'
            }`}
          >
            {status}
          </span>
          <Button variant="outline" onClick={handleToggleFacility}>
            Set to {status === 'OPEN' ? 'CLOSED' : 'OPEN'}
          </Button>
        </div>
      </div>

      {/* Cash Transfer */}
      <div className="rounded-md border p-4 space-y-3">
        <h2 className="font-medium">Cash Transfer</h2>
        <p className="text-sm text-muted-foreground">
          {cashItemCount} CASH item(s) awaiting transfer. Only runs when facility is CLOSED.
        </p>
        <Button
          onClick={handleCashTransfer}
          disabled={cashItemCount === 0}
        >
          Process Cash Transfer
        </Button>
      </div>

      {/* Escalation */}
      <div className="rounded-md border p-4 space-y-3">
        <h2 className="font-medium">60-Day Escalation</h2>
        <p className="text-sm text-muted-foreground">
          {escalatableCount} high-value item(s) older than 60 days.
        </p>
        <Button
          variant="outline"
          onClick={handleEscalation}
          disabled={escalatableCount === 0}
        >
          Run Escalation Job
        </Button>
      </div>

      {/* Disposal */}
      <div className="rounded-md border p-4 space-y-3">
        <h2 className="font-medium">Disposal Queue</h2>
        <p className="text-sm text-muted-foreground">
          {disposalCandidateCount} low-value item(s) eligible for disposal.
          Submit individual items for disposal from their detail pages.
        </p>
      </div>

      {result && (
        <p className="text-sm text-green-600 font-medium">{result}</p>
      )}
      {error && (
        <p className="text-sm text-red-500">{error}</p>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/dashboard/disposition/
git commit -m "feat(disposition): add disposition dashboard with facility toggle and batch actions"
```
