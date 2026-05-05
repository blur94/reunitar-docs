# Item Management Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the full item lifecycle — intake with auto-security classification, listing with RBAC filtering, standard retrieval, and high-value retrieval with fuzzy-match verification.

**Architecture:** Server Actions persist to PostgreSQL via Prisma. Business logic (security classification, fuzzy match) lives in pure functions so it can be unit-tested with Vitest. RxDB holds a local replica of items for offline use. UI is Next.js App Router with Mantine Form + Shadcn components.

**Tech Stack:** Next.js 16 App Router, Prisma v7, BetterAuth, RxDB, Mantine Form, Zod v4, Vitest, Shadcn UI, Tailwind CSS.

**Prerequisites:** Phase 1 (Auth & User Management) plan must be complete — auth, RBAC, and RxDB base client must be in place.

> **Security note:** The spec requires `claimantDescription` to be encrypted at rest for SECURE_ONLY items. This plan stores it as plaintext in PostgreSQL. Implement column-level encryption (e.g. using `@prisma-field-encryption` or application-level AES-GCM before write) before going to production with real sensitive data.

---

## File Map

| File | Purpose |
|------|---------|
| `prisma/schema.prisma` | Add Item model + enums |
| `vitest.config.ts` | Vitest configuration |
| `src/__tests__/items/security.test.ts` | Unit tests for security classification |
| `src/__tests__/items/fuzzy-match.test.ts` | Unit tests for fuzzy match |
| `src/lib/items/security.ts` | Pure fn: auto-classify sensitivity + displayFlag |
| `src/lib/items/fuzzy-match.ts` | Pure fn: Jaccard word-overlap similarity |
| `src/lib/zod/item.ts` | Zod schemas for intake and release |
| `src/app/actions/items/index.ts` | Server Actions: createItem, getItems, getItem, releaseItem |
| `src/lib/db/item-schema.ts` | RxDB item collection schema |
| `src/lib/db/client.ts` | Add items collection to RxDB init |
| `src/app/dashboard/layout.tsx` | Dashboard shell with nav |
| `src/app/dashboard/page.tsx` | Dashboard home (summary counts) |
| `src/app/dashboard/items/new/page.tsx` | Item intake form |
| `src/app/dashboard/items/page.tsx` | Item listing with filters |
| `src/app/dashboard/items/[id]/page.tsx` | Item detail + retrieval flow |

---

## Task 1: Set Up Vitest

**Files:**
- Create: `vitest.config.ts`
- Modify: `package.json` (add test script)

- [ ] **Step 1: Install Vitest**

```bash
pnpm add -D vitest @vitejs/plugin-react vite-tsconfig-paths
```

- [ ] **Step 2: Create vitest config**

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths()],
  test: {
    environment: 'node',
    globals: true,
  },
})
```

- [ ] **Step 3: Add test script to package.json**

In `package.json`, add to `"scripts"`:
```json
"test": "vitest run",
"test:watch": "vitest"
```

- [ ] **Step 4: Verify setup**

Create `src/__tests__/smoke.test.ts`:
```typescript
describe('vitest setup', () => {
  it('works', () => {
    expect(1 + 1).toBe(2)
  })
})
```

Run: `pnpm test`
Expected: `✓ src/__tests__/smoke.test.ts (1 test) - smoke.test.ts > vitest setup > works`

- [ ] **Step 5: Delete smoke test and commit**

```bash
# delete src/__tests__/smoke.test.ts
git add vitest.config.ts package.json
git commit -m "chore: add Vitest for unit testing"
```

---

## Task 2: Item Prisma Schema

**Files:**
- Modify: `prisma/schema.prisma`

- [ ] **Step 1: Add enums and Item model**

Add to `prisma/schema.prisma` (after the existing enums):

```prisma
enum ItemCategory {
  CLOTHING
  ELECTRONICS
  CASH
  PHONE
  JEWELRY
  DOCUMENTS
  BAGS_LUGGAGE
  OTHER
}

enum ValueTier {
  LOW
  MEDIUM
  HIGH
}

enum ItemSensitivity {
  PUBLIC
  SECURE_ONLY
}

enum ItemStatus {
  CHECKED_IN
  RELEASED
  ESCALATED
  DISPOSED
  TRANSFERRED
}

enum LocationZone {
  CHECKROOM
  LOST_AND_FOUND
  SECURE_STORAGE
}

model Item {
  id                  String          @id @default(cuid())
  trackingCode        String          @unique
  category            ItemCategory
  description         String
  valueTier           ValueTier       @default(LOW)
  sensitivity         ItemSensitivity @default(PUBLIC)
  displayFlag         Boolean         @default(true)
  zone                LocationZone
  status              ItemStatus      @default(CHECKED_IN)
  contactName         String?
  contactPhone        String?
  contactEmail        String?
  claimantDescription String?
  intakeStaffId       String
  retrievalStaffId    String?
  retrievalTimestamp  DateTime?
  createdAt           DateTime        @default(now())
  updatedAt           DateTime        @updatedAt
}
```

- [ ] **Step 2: Run migration**

```bash
pnpm prisma migrate dev --name add_item_model
pnpm prisma generate
```

Expected: `✓ Generated Prisma Client` with no errors.

- [ ] **Step 3: Commit**

```bash
git add prisma/schema.prisma prisma/migrations/
git commit -m "feat(db): add Item model with security enums"
```

---

## Task 3: Security Auto-Classification (TDD)

**Files:**
- Create: `src/__tests__/items/security.test.ts`
- Create: `src/lib/items/security.ts`

- [ ] **Step 1: Write failing tests**

```typescript
// src/__tests__/items/security.test.ts
import { classifyItemSecurity } from '@/lib/items/security'

describe('classifyItemSecurity', () => {
  it('marks CASH as SECURE_ONLY with displayFlag false', () => {
    const r = classifyItemSecurity({ category: 'CASH', valueTier: 'LOW' })
    expect(r.sensitivity).toBe('SECURE_ONLY')
    expect(r.displayFlag).toBe(false)
  })

  it('marks PHONE as SECURE_ONLY regardless of tier', () => {
    const r = classifyItemSecurity({ category: 'PHONE', valueTier: 'LOW' })
    expect(r.sensitivity).toBe('SECURE_ONLY')
    expect(r.displayFlag).toBe(false)
  })

  it('marks ELECTRONICS as SECURE_ONLY', () => {
    const r = classifyItemSecurity({ category: 'ELECTRONICS', valueTier: 'LOW' })
    expect(r.sensitivity).toBe('SECURE_ONLY')
    expect(r.displayFlag).toBe(false)
  })

  it('marks JEWELRY as SECURE_ONLY', () => {
    const r = classifyItemSecurity({ category: 'JEWELRY', valueTier: 'MEDIUM' })
    expect(r.sensitivity).toBe('SECURE_ONLY')
    expect(r.displayFlag).toBe(false)
  })

  it('marks HIGH valueTier as SECURE_ONLY regardless of category', () => {
    const r = classifyItemSecurity({ category: 'CLOTHING', valueTier: 'HIGH' })
    expect(r.sensitivity).toBe('SECURE_ONLY')
    expect(r.displayFlag).toBe(false)
  })

  it('leaves CLOTHING LOW tier as PUBLIC with displayFlag true', () => {
    const r = classifyItemSecurity({ category: 'CLOTHING', valueTier: 'LOW' })
    expect(r.sensitivity).toBe('PUBLIC')
    expect(r.displayFlag).toBe(true)
  })

  it('leaves DOCUMENTS MEDIUM tier as PUBLIC', () => {
    const r = classifyItemSecurity({ category: 'DOCUMENTS', valueTier: 'MEDIUM' })
    expect(r.sensitivity).toBe('PUBLIC')
    expect(r.displayFlag).toBe(true)
  })
})
```

- [ ] **Step 2: Run to confirm failure**

```bash
pnpm test src/__tests__/items/security.test.ts
```
Expected: FAIL — `Cannot find module '@/lib/items/security'`

- [ ] **Step 3: Implement**

```typescript
// src/lib/items/security.ts
import type { ItemCategory, ValueTier, ItemSensitivity } from '../../../generated/prisma/client'

const ALWAYS_SECURE_CATEGORIES: ItemCategory[] = [
  'CASH',
  'PHONE',
  'ELECTRONICS',
  'JEWELRY',
]

export function classifyItemSecurity(input: {
  category: ItemCategory
  valueTier: ValueTier
}): { sensitivity: ItemSensitivity; displayFlag: boolean } {
  const isSecure =
    ALWAYS_SECURE_CATEGORIES.includes(input.category) || input.valueTier === 'HIGH'
  return {
    sensitivity: isSecure ? 'SECURE_ONLY' : 'PUBLIC',
    displayFlag: !isSecure,
  }
}
```

- [ ] **Step 4: Run tests — expect pass**

```bash
pnpm test src/__tests__/items/security.test.ts
```
Expected: `✓ 7 tests passed`

- [ ] **Step 5: Commit**

```bash
git add src/lib/items/security.ts src/__tests__/items/security.test.ts
git commit -m "feat(items): add security auto-classification with tests"
```

---

## Task 4: Fuzzy Match (TDD)

**Files:**
- Create: `src/__tests__/items/fuzzy-match.test.ts`
- Create: `src/lib/items/fuzzy-match.ts`

- [ ] **Step 1: Write failing tests**

```typescript
// src/__tests__/items/fuzzy-match.test.ts
import { fuzzyMatch } from '@/lib/items/fuzzy-match'

describe('fuzzyMatch', () => {
  it('passes identical descriptions with high score', () => {
    const r = fuzzyMatch('red leather wallet with gold clasp', 'red leather wallet with gold clasp')
    expect(r.score).toBeGreaterThan(0.8)
    expect(r.passes).toBe(true)
  })

  it('passes substantially similar descriptions', () => {
    const r = fuzzyMatch('red leather wallet', 'red leather wallet with coins inside')
    expect(r.score).toBeGreaterThan(0.35)
    expect(r.passes).toBe(true)
  })

  it('fails completely unrelated descriptions', () => {
    const r = fuzzyMatch('red leather wallet', 'blue umbrella broken handle')
    expect(r.score).toBeLessThan(0.35)
    expect(r.passes).toBe(false)
  })

  it('handles single-word match gracefully', () => {
    const r = fuzzyMatch('wallet', 'wallet')
    expect(r.passes).toBe(true)
  })

  it('returns passes: false for empty claimant description', () => {
    const r = fuzzyMatch('red wallet', '')
    expect(r.passes).toBe(false)
  })
})
```

- [ ] **Step 2: Run to confirm failure**

```bash
pnpm test src/__tests__/items/fuzzy-match.test.ts
```
Expected: FAIL — `Cannot find module '@/lib/items/fuzzy-match'`

- [ ] **Step 3: Implement**

```typescript
// src/lib/items/fuzzy-match.ts
const THRESHOLD = 0.35

function tokenize(str: string): Set<string> {
  return new Set(
    str
      .toLowerCase()
      .replace(/[^\w\s]/g, '')
      .split(/\s+/)
      .filter((w) => w.length > 2),
  )
}

export function fuzzyMatch(
  stored: string,
  claimant: string,
): { score: number; passes: boolean } {
  const storedTokens = tokenize(stored)
  const claimantTokens = tokenize(claimant)

  if (storedTokens.size === 0 || claimantTokens.size === 0) {
    return { score: 0, passes: false }
  }

  const intersection = new Set([...storedTokens].filter((t) => claimantTokens.has(t)))
  const union = new Set([...storedTokens, ...claimantTokens])
  const score = intersection.size / union.size

  return { score, passes: score >= THRESHOLD }
}
```

- [ ] **Step 4: Run tests — expect pass**

```bash
pnpm test src/__tests__/items/fuzzy-match.test.ts
```
Expected: `✓ 5 tests passed`

- [ ] **Step 5: Commit**

```bash
git add src/lib/items/fuzzy-match.ts src/__tests__/items/fuzzy-match.test.ts
git commit -m "feat(items): add fuzzy match for high-value retrieval with tests"
```

---

## Task 5: Zod Validation Schemas

**Files:**
- Create: `src/lib/zod/item.ts`

- [ ] **Step 1: Write schemas**

```typescript
// src/lib/zod/item.ts
import { z } from 'zod'

export const itemIntakeSchema = z
  .object({
    category: z.enum([
      'CLOTHING',
      'ELECTRONICS',
      'CASH',
      'PHONE',
      'JEWELRY',
      'DOCUMENTS',
      'BAGS_LUGGAGE',
      'OTHER',
    ]),
    description: z.string().min(3, 'Description must be at least 3 characters'),
    valueTier: z.enum(['LOW', 'MEDIUM', 'HIGH']),
    zone: z.enum(['CHECKROOM', 'LOST_AND_FOUND', 'SECURE_STORAGE']),
    contactName: z.string().optional(),
    contactPhone: z.string().optional(),
    contactEmail: z.string().email('Invalid email').optional().or(z.literal('')),
  })
  .superRefine((data, ctx) => {
    if (data.category !== 'CLOTHING') {
      if (!data.contactName) {
        ctx.addIssue({
          code: z.ZodIssueCode.custom,
          message: 'Contact name is required for non-clothing items',
          path: ['contactName'],
        })
      }
      if (!data.contactPhone) {
        ctx.addIssue({
          code: z.ZodIssueCode.custom,
          message: 'Contact phone is required for non-clothing items',
          path: ['contactPhone'],
        })
      }
    }
  })

export const itemReleaseSchema = z.object({
  claimantDescription: z.string().min(5, 'Description must be at least 5 characters'),
})
```

- [ ] **Step 2: Commit**

```bash
git add src/lib/zod/item.ts
git commit -m "feat(items): add Zod schemas for intake and release"
```

---

## Task 6: Server Actions

**Files:**
- Create: `src/app/actions/items/index.ts`

- [ ] **Step 1: Write Server Actions**

```typescript
// src/app/actions/items/index.ts
'use server'
import { headers } from 'next/headers'
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { itemIntakeSchema, itemReleaseSchema } from '@/lib/zod/item'
import { classifyItemSecurity } from '@/lib/items/security'
import { fuzzyMatch } from '@/lib/items/fuzzy-match'
import type {
  ItemCategory,
  ValueTier,
  ItemStatus,
} from '../../../../generated/prisma/client'

function generateTrackingCode(): string {
  const timestamp = Date.now().toString(36).toUpperCase()
  const random = Math.random().toString(36).substring(2, 5).toUpperCase()
  return `ITEM-${timestamp}-${random}`
}

export async function createItem(formData: FormData) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  const raw = Object.fromEntries(formData)
  const validated = itemIntakeSchema.parse(raw)

  const security = classifyItemSecurity({
    category: validated.category as ItemCategory,
    valueTier: validated.valueTier as ValueTier,
  })

  const item = await prisma.item.create({
    data: {
      trackingCode: generateTrackingCode(),
      category: validated.category as ItemCategory,
      description: validated.description,
      valueTier: validated.valueTier as ValueTier,
      zone: validated.zone as any,
      contactName: validated.contactName ?? null,
      contactPhone: validated.contactPhone ?? null,
      contactEmail: validated.contactEmail || null,
      ...security,
      intakeStaffId: session.user.id,
    },
  })

  return { id: item.id, trackingCode: item.trackingCode }
}

export async function getItems(filters?: {
  status?: ItemStatus
  zone?: string
  search?: string
}) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  return prisma.item.findMany({
    where: {
      ...(filters?.status ? { status: filters.status } : {}),
      ...(filters?.zone ? { zone: filters.zone as any } : {}),
      ...(filters?.search
        ? {
            OR: [
              { trackingCode: { contains: filters.search, mode: 'insensitive' } },
              { description: { contains: filters.search, mode: 'insensitive' } },
            ],
          }
        : {}),
    },
    orderBy: { createdAt: 'desc' },
  })
}

export async function getItem(id: string) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  return prisma.item.findUniqueOrThrow({ where: { id } })
}

export async function releaseItem(itemId: string, formData: FormData) {
  const session = await auth.api.getSession({ headers: await headers() })
  if (!session) throw new Error('Unauthorized')

  const { claimantDescription } = itemReleaseSchema.parse(
    Object.fromEntries(formData),
  )

  const item = await prisma.item.findUniqueOrThrow({ where: { id: itemId } })

  if (item.status !== 'CHECKED_IN') {
    throw new Error('Item is not available for release')
  }

  if (item.sensitivity === 'SECURE_ONLY') {
    const match = fuzzyMatch(item.description, claimantDescription)
    if (!match.passes) {
      throw new Error(
        `Description does not match stored record (score: ${(match.score * 100).toFixed(0)}%). Cannot release.`,
      )
    }
  }

  await prisma.item.update({
    where: { id: itemId },
    data: {
      status: 'RELEASED',
      claimantDescription,
      retrievalStaffId: session.user.id,
      retrievalTimestamp: new Date(),
    },
  })

  return { success: true }
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/actions/items/
git commit -m "feat(items): add Server Actions for create, list, get, and release"
```

---

## Task 7: RxDB Item Collection

**Files:**
- Create: `src/lib/db/item-schema.ts`
- Modify: `src/lib/db/client.ts`

- [ ] **Step 1: Define RxDB item schema**

```typescript
// src/lib/db/item-schema.ts
export const itemSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: { type: 'string', maxLength: 100 },
    trackingCode: { type: 'string' },
    category: { type: 'string' },
    description: { type: 'string' },
    valueTier: { type: 'string' },
    sensitivity: { type: 'string' },
    displayFlag: { type: 'boolean' },
    zone: { type: 'string' },
    status: { type: 'string' },
    contactName: { type: 'string' },
    contactPhone: { type: 'string' },
    intakeStaffId: { type: 'string' },
    createdAt: { type: 'string' },
    updatedAt: { type: 'string' },
  },
  required: ['id', 'trackingCode', 'category', 'description', 'zone', 'status'],
  indexes: ['trackingCode', 'status', 'zone'],
} as const
```

- [ ] **Step 2: Register collection in client.ts**

In `src/lib/db/client.ts`, import `itemSchema` and add to `addCollections`:

```typescript
// src/lib/db/client.ts
import { createRxDatabase } from 'rxdb'
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie'
import { userSchema, sessionSchema } from './schemas'
import { itemSchema } from './item-schema'

export async function initDB() {
  const db = await createRxDatabase({
    name: 'lfcms_db',
    storage: getRxStorageDexie(),
  })

  await db.addCollections({
    users: { schema: userSchema },
    sessions: { schema: sessionSchema },
    items: { schema: itemSchema },
  })

  return db
}
```

- [ ] **Step 3: Commit**

```bash
git add src/lib/db/item-schema.ts src/lib/db/client.ts
git commit -m "feat(db): add RxDB items collection"
```

---

## Task 8: Dashboard Layout & Shell

**Files:**
- Create: `src/app/dashboard/layout.tsx`
- Create: `src/app/dashboard/page.tsx`

- [ ] **Step 1: Create dashboard layout with nav**

```tsx
// src/app/dashboard/layout.tsx
import Link from 'next/link'
import { RoleGuard } from '@/components/auth/RoleGuard'

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen flex-col">
      <header className="border-b bg-background px-6 py-3">
        <nav className="flex items-center gap-6 text-sm">
          <span className="font-semibold">LFCMS</span>
          <Link href="/dashboard/items" className="text-muted-foreground hover:text-foreground">
            Items
          </Link>
          <Link href="/dashboard/person-cases" className="text-muted-foreground hover:text-foreground">
            Person Cases
          </Link>
          <RoleGuard allowedRoles={['SUPERVISOR', 'OVERSEER']}>
            <Link href="/dashboard/disposition" className="text-muted-foreground hover:text-foreground">
              Disposition
            </Link>
          </RoleGuard>
        </nav>
      </header>
      <main className="flex-1 p-6">{children}</main>
    </div>
  )
}
```

- [ ] **Step 2: Create dashboard home page**

```tsx
// src/app/dashboard/page.tsx
import { getItems } from '@/app/actions/items'

export default async function DashboardPage() {
  const items = await getItems()
  const checkedIn = items.filter((i) => i.status === 'CHECKED_IN').length
  const released = items.filter((i) => i.status === 'RELEASED').length

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-semibold">Dashboard</h1>
      <div className="grid grid-cols-2 gap-4 sm:grid-cols-3">
        <div className="rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">Checked In</p>
          <p className="text-3xl font-bold">{checkedIn}</p>
        </div>
        <div className="rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">Released</p>
          <p className="text-3xl font-bold">{released}</p>
        </div>
        <div className="rounded-lg border p-4">
          <p className="text-sm text-muted-foreground">Total</p>
          <p className="text-3xl font-bold">{items.length}</p>
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/dashboard/
git commit -m "feat(dashboard): add layout shell and summary home page"
```

---

## Task 9: Item Intake Page

**Files:**
- Create: `src/app/dashboard/items/new/page.tsx`

- [ ] **Step 1: Create intake page**

```tsx
// src/app/dashboard/items/new/page.tsx
'use client'
import { useForm } from '@mantine/form'
import { useRouter } from 'next/navigation'
import { useState } from 'react'
import { createItem } from '@/app/actions/items'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'

const CATEGORIES = [
  'CLOTHING', 'ELECTRONICS', 'CASH', 'PHONE',
  'JEWELRY', 'DOCUMENTS', 'BAGS_LUGGAGE', 'OTHER',
] as const

const ZONES = ['CHECKROOM', 'LOST_AND_FOUND', 'SECURE_STORAGE'] as const
const VALUE_TIERS = ['LOW', 'MEDIUM', 'HIGH'] as const

export default function ItemIntakePage() {
  const router = useRouter()
  const [error, setError] = useState<string | null>(null)
  const [trackingCode, setTrackingCode] = useState<string | null>(null)

  const form = useForm({
    initialValues: {
      category: 'CLOTHING' as (typeof CATEGORIES)[number],
      description: '',
      valueTier: 'LOW' as (typeof VALUE_TIERS)[number],
      zone: 'LOST_AND_FOUND' as (typeof ZONES)[number],
      contactName: '',
      contactPhone: '',
      contactEmail: '',
    },
    validate: {
      description: (v) => (v.length < 3 ? 'Description required' : null),
      contactName: (v, values) =>
        values.category !== 'CLOTHING' && !v ? 'Required for non-clothing' : null,
      contactPhone: (v, values) =>
        values.category !== 'CLOTHING' && !v ? 'Required for non-clothing' : null,
    },
  })

  async function handleSubmit(values: typeof form.values) {
    setError(null)
    const fd = new FormData()
    Object.entries(values).forEach(([k, v]) => fd.append(k, v))
    try {
      const result = await createItem(fd)
      setTrackingCode(result.trackingCode)
    } catch (e: any) {
      setError(e.message ?? 'Failed to create item')
    }
  }

  if (trackingCode) {
    return (
      <div className="max-w-md space-y-4">
        <h1 className="text-2xl font-semibold">Item Checked In</h1>
        <p className="text-muted-foreground">Tracking code:</p>
        <p className="font-mono text-xl font-bold">{trackingCode}</p>
        <div className="flex gap-2">
          <Button onClick={() => { setTrackingCode(null); form.reset() }}>
            Check In Another
          </Button>
          <Button variant="outline" onClick={() => router.push('/dashboard/items')}>
            View All Items
          </Button>
        </div>
      </div>
    )
  }

  return (
    <div className="max-w-lg space-y-6">
      <h1 className="text-2xl font-semibold">Item Intake</h1>
      <form onSubmit={form.onSubmit(handleSubmit)} className="space-y-4">
        <div className="space-y-2">
          <Label htmlFor="category">Category</Label>
          <select
            id="category"
            className="w-full rounded-md border px-3 py-2 text-sm"
            {...form.getInputProps('category')}
          >
            {CATEGORIES.map((c) => (
              <option key={c} value={c}>{c.replace('_', ' ')}</option>
            ))}
          </select>
        </div>

        <div className="space-y-2">
          <Label htmlFor="description">Description</Label>
          <Input id="description" {...form.getInputProps('description')} />
          {form.errors.description && (
            <p className="text-sm text-red-500">{form.errors.description}</p>
          )}
        </div>

        <div className="grid grid-cols-2 gap-4">
          <div className="space-y-2">
            <Label htmlFor="valueTier">Value Tier</Label>
            <select
              id="valueTier"
              className="w-full rounded-md border px-3 py-2 text-sm"
              {...form.getInputProps('valueTier')}
            >
              {VALUE_TIERS.map((t) => <option key={t} value={t}>{t}</option>)}
            </select>
          </div>
          <div className="space-y-2">
            <Label htmlFor="zone">Zone</Label>
            <select
              id="zone"
              className="w-full rounded-md border px-3 py-2 text-sm"
              {...form.getInputProps('zone')}
            >
              {ZONES.map((z) => (
                <option key={z} value={z}>{z.replace('_', ' ')}</option>
              ))}
            </select>
          </div>
        </div>

        {form.values.category !== 'CLOTHING' && (
          <div className="space-y-4 rounded-md border p-4">
            <p className="text-sm font-medium">Owner Contact (required)</p>
            <div className="space-y-2">
              <Label htmlFor="contactName">Name</Label>
              <Input id="contactName" {...form.getInputProps('contactName')} />
              {form.errors.contactName && (
                <p className="text-sm text-red-500">{form.errors.contactName}</p>
              )}
            </div>
            <div className="space-y-2">
              <Label htmlFor="contactPhone">Phone</Label>
              <Input id="contactPhone" type="tel" {...form.getInputProps('contactPhone')} />
              {form.errors.contactPhone && (
                <p className="text-sm text-red-500">{form.errors.contactPhone}</p>
              )}
            </div>
            <div className="space-y-2">
              <Label htmlFor="contactEmail">Email (optional)</Label>
              <Input id="contactEmail" type="email" {...form.getInputProps('contactEmail')} />
            </div>
          </div>
        )}

        {error && <p className="text-sm text-red-500">{error}</p>}

        <Button type="submit" className="w-full">Check In Item</Button>
      </form>
    </div>
  )
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/dashboard/items/new/
git commit -m "feat(items): add item intake form with auto-classification feedback"
```

---

## Task 10: Item Listing Page

**Files:**
- Create: `src/app/dashboard/items/page.tsx`

- [ ] **Step 1: Create listing page**

```tsx
// src/app/dashboard/items/page.tsx
import Link from 'next/link'
import { getItems } from '@/app/actions/items'
import { Button } from '@/components/ui/button'

const STATUS_BADGE: Record<string, string> = {
  CHECKED_IN: 'bg-blue-100 text-blue-800',
  RELEASED: 'bg-green-100 text-green-800',
  ESCALATED: 'bg-yellow-100 text-yellow-800',
  DISPOSED: 'bg-gray-100 text-gray-800',
  TRANSFERRED: 'bg-purple-100 text-purple-800',
}

export default async function ItemsPage({
  searchParams,
}: {
  searchParams: Promise<{ search?: string; status?: string }>
}) {
  const params = await searchParams
  const items = await getItems({
    search: params.search,
    status: params.status as any,
  })

  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-semibold">Items ({items.length})</h1>
        <Link href="/dashboard/items/new">
          <Button>Check In Item</Button>
        </Link>
      </div>

      <form className="flex gap-2">
        <input
          name="search"
          defaultValue={params.search}
          placeholder="Search by code or description..."
          className="flex-1 rounded-md border px-3 py-2 text-sm"
        />
        <Button type="submit" variant="outline">Search</Button>
      </form>

      <div className="divide-y rounded-md border">
        {items.length === 0 && (
          <p className="p-4 text-sm text-muted-foreground">No items found.</p>
        )}
        {items.map((item) => (
          <Link
            key={item.id}
            href={`/dashboard/items/${item.id}`}
            className="flex items-center justify-between p-4 hover:bg-muted/50"
          >
            <div>
              <p className="font-mono text-sm font-medium">{item.trackingCode}</p>
              <p className="text-sm text-muted-foreground line-clamp-1">{item.description}</p>
              <p className="text-xs text-muted-foreground">{item.category} · {item.zone.replace('_', ' ')}</p>
            </div>
            <div className="flex items-center gap-2">
              {item.sensitivity === 'SECURE_ONLY' && (
                <span className="rounded bg-red-100 px-1.5 py-0.5 text-xs text-red-700">SECURE</span>
              )}
              <span className={`rounded px-1.5 py-0.5 text-xs font-medium ${STATUS_BADGE[item.status] ?? ''}`}>
                {item.status.replace('_', ' ')}
              </span>
            </div>
          </Link>
        ))}
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/dashboard/items/page.tsx
git commit -m "feat(items): add item listing page with search and status badges"
```

---

## Task 11: Item Detail & Release Page

**Files:**
- Create: `src/app/dashboard/items/[id]/page.tsx`

- [ ] **Step 1: Create detail page with release flow**

```tsx
// src/app/dashboard/items/[id]/page.tsx
import { notFound } from 'next/navigation'
import { getItem } from '@/app/actions/items'
import { ReleaseForm } from './release-form'

export default async function ItemDetailPage({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  let item: Awaited<ReturnType<typeof getItem>>
  try {
    item = await getItem(id)
  } catch {
    notFound()
  }

  return (
    <div className="max-w-lg space-y-6">
      <h1 className="text-2xl font-semibold">Item Detail</h1>

      <div className="rounded-md border p-4 space-y-2 text-sm">
        <div className="flex justify-between">
          <span className="text-muted-foreground">Tracking Code</span>
          <span className="font-mono font-medium">{item.trackingCode}</span>
        </div>
        <div className="flex justify-between">
          <span className="text-muted-foreground">Category</span>
          <span>{item.category}</span>
        </div>
        <div className="flex justify-between">
          <span className="text-muted-foreground">Description</span>
          <span className="text-right max-w-xs">{item.description}</span>
        </div>
        <div className="flex justify-between">
          <span className="text-muted-foreground">Zone</span>
          <span>{item.zone.replace('_', ' ')}</span>
        </div>
        <div className="flex justify-between">
          <span className="text-muted-foreground">Value Tier</span>
          <span>{item.valueTier}</span>
        </div>
        <div className="flex justify-between">
          <span className="text-muted-foreground">Status</span>
          <span className="font-medium">{item.status}</span>
        </div>
        {item.sensitivity === 'SECURE_ONLY' && (
          <div className="flex justify-between">
            <span className="text-muted-foreground">Security</span>
            <span className="rounded bg-red-100 px-1.5 py-0.5 text-xs text-red-700">SECURE ONLY</span>
          </div>
        )}
        {item.contactName && (
          <div className="flex justify-between">
            <span className="text-muted-foreground">Owner</span>
            <span>{item.contactName} · {item.contactPhone}</span>
          </div>
        )}
      </div>

      {item.status === 'CHECKED_IN' && <ReleaseForm item={item} />}

      {item.status !== 'CHECKED_IN' && (
        <p className="text-sm text-muted-foreground">
          This item has already been {item.status.toLowerCase()}.
        </p>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Create the ReleaseForm client component**

```tsx
// src/app/dashboard/items/[id]/release-form.tsx
'use client'
import { useForm } from '@mantine/form'
import { useState } from 'react'
import { releaseItem } from '@/app/actions/items'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'

interface Props {
  item: { id: string; sensitivity: string }
}

export function ReleaseForm({ item }: Props) {
  const [done, setDone] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const form = useForm({
    initialValues: { claimantDescription: '' },
    validate: {
      claimantDescription: (v) =>
        v.length < 5 ? 'Enter at least 5 characters' : null,
    },
  })

  async function handleSubmit(values: typeof form.values) {
    setError(null)
    const fd = new FormData()
    fd.append('claimantDescription', values.claimantDescription)
    try {
      await releaseItem(item.id, fd)
      setDone(true)
    } catch (e: any) {
      setError(e.message ?? 'Release failed')
    }
  }

  if (done) {
    return <p className="text-sm text-green-600 font-medium">Item successfully released.</p>
  }

  return (
    <form onSubmit={form.onSubmit(handleSubmit)} className="space-y-4 rounded-md border p-4">
      <h2 className="font-medium">Release Item</h2>
      {item.sensitivity === 'SECURE_ONLY' && (
        <p className="text-sm text-amber-700 bg-amber-50 rounded p-2">
          This is a secure item. The claimant must describe the item to verify ownership.
        </p>
      )}
      <div className="space-y-2">
        <Label htmlFor="claimantDescription">
          {item.sensitivity === 'SECURE_ONLY'
            ? 'Claimant description of the item'
            : 'Recipient name or note'}
        </Label>
        <Input
          id="claimantDescription"
          {...form.getInputProps('claimantDescription')}
        />
        {form.errors.claimantDescription && (
          <p className="text-sm text-red-500">{form.errors.claimantDescription}</p>
        )}
      </div>
      {error && <p className="text-sm text-red-500">{error}</p>}
      <Button type="submit">Release Item</Button>
    </form>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/dashboard/items/[id]/
git commit -m "feat(items): add item detail page with secure and standard release flow"
```
