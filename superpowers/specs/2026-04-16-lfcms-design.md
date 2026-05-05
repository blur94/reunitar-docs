# Lost & Found and Checkroom Management System (LFCMS) Design Specification
Date: 2026-04-16
Status: Approved
Version: 1.0

## 1. Overview
The LFCMS is a local-first PWA designed to manage the lifecycle of items in a convention checkroom and lost & found department. It prioritizes operational security for high-value items, strict privacy for lost-person cases, and offline resilience.

## 2. Technical Stack
- **Frontend:** Next.js App Router (PWA)
- **Local Database:** RxDB (IndexedDB) for offline-first state and sync
- **Backend:** Next.js Server Actions
- **ORM/Database:** Prisma + PostgreSQL
- **Sync Strategy:** Local-first replication with "last-write-wins" and a conflict log.
- **Authentication:** Session-based RBAC with encrypted password hashes (bcrypt).

## 3. Architecture & Data Flow

### 3.1 High-Level Flow
1. **Client Interaction:** Users interact with React Client Components.
2. **Local Persistence:** Actions are written immediately to RxDB (IndexedDB), providing instant UI updates.
3. **Background Sync:** The RxDB Replication plugin pushes changes to Next.js Server Actions.
4. **Server Authority:** Server Actions validate business rules against PostgreSQL. If valid, the record is persisted; if invalid, a sync error is returned and the client rolls back.

### 3.2 Role-Based Access Control (RBAC)
Permissions are enforced at the Server Action layer.
- **Attendant:** Core intake and retrieval workflows.
- **Supervisor:** Overrides, zone management, reporting, staff session management.
- **Overseer:** Full system access, post-event disposition, user account management.

## 4. Core Workflow Implementation

### 4.1 Item Intake (BR-02, BR-11)
- **Validation:** Forms require contact details for non-clothing items.
- **Security:** `valueTier === 'HIGH'` or specific categories (CASH, PHONE, etc.) automatically set `sensitivity = 'SECURE_ONLY'` and `displayFlag = false`.
- **Enforcement:** This is enforced both in the UI (disabled buttons) and the Server Action (rejects invalid state).

### 4.2 High-Value Retrieval (BR-04)
- **Gate:** `SECURE_ONLY` items cannot be released without a `claimantDescription`.
- **Verification:** Staff must enter a description $\rightarrow$ system performs fuzzy match $\rightarrow$ staff confirms match $\rightarrow$ "Release" button is enabled.

### 4.3 Lost-Person Handling (BR-05, BR-06)
- **Privacy:** No public notifications. Notification engine is restricted to internal email triggers.
- **State Gate:** `PersonCase` remains `PENDING` until the server confirms internal notifications have been dispatched to the Attendant Department and Convention Committee.

### 4.4 Staffing Monitor (BR-01)
- **Monitoring:** Server-side background process checks active sessions vs. facility status every 60 seconds.
- **Alerting:** Zero active sessions on an open counter $\rightarrow$ `StaffingAlert` sent to Supervisor $\rightarrow$ Escalated to Overseer after 5 minutes.

## 5. Post-Event & Error Management

### 5.1 Disposition Workflows
- **Cash Transfer:** Automated queue for `category: 'CASH'` items at convention `CLOSE`.
- **Escalation:** Daily server job flags high-value items as "Escalated" after 60 days.
- **Disposal:** Low-value items routed to a local disposal queue for Committee approval.

### 5.2 Resilience & Sync
- **Conflict Resolution:** Last-write-wins with a `ConflictLog` containing previous and new states.
- **Offline Mode:** All workflows are executable locally. Sync resumes upon reconnect.
- **Security:** `SECURE_ONLY` descriptions are encrypted at rest in PostgreSQL.

## 6. Data Model
Refer to the PRD for the detailed TypeScript interfaces for `UserAccount`, `Session`, `Item`, `PersonCase`, `ActivityLog`, and `PostEventClaim`.

## 7. Success Metrics
- Item retrieval < 90s.
- Zero high-value items accidentally displayed.
- 100% compliance on cash transfers and 60-day escalations.
