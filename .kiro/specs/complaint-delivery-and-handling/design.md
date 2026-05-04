# Design Document: Complaint Delivery and Handling

## Overview

When a student submits a complaint it is immediately persisted with `status = PENDING_APPROVAL` and `assignedToId` pointing to the selected recipient. The delivery problem is therefore not about routing — the record already exists in the database — it is about **visibility**: the backend `getComplaints` scoping must correctly surface that record in the assigned user's list, and the frontend pages must call the real API instead of mock data.

Once a complaint is visible in the staff/manager/HOD queue, the assigned user can accept it (→ `IN_PROGRESS`), reject it with a reason (→ `REJECTED`), or escalate it to another user (→ `ESCALATED`). Every action is persisted via `actOnAssignedComplaint`, written to `ComplaintAudit`, and reflected immediately on both the staff detail page (8-second polling) and the student's complaint list (live API call).

---

## Architecture

```mermaid
graph TD
    subgraph Student Side
        S1[Submit Complaint Form] --> S2[POST /complaints]
        S3[My Complaints Page] --> S4[GET /complaints]
        S5[Complaint Detail Page] --> S6[GET /complaints/:id]
    end

    subgraph Backend
        S2 --> B1[createComplaint\nstatus=PENDING_APPROVAL\nassignedToId=recipientId]
        S4 --> B2[getComplaints\nscoped by role]
        S6 --> B3[getComplaintById\naccess check]
        B4[actOnAssignedComplaint\nIN_PROGRESS / REJECTED / ESCALATED]
        B5[ComplaintAudit log]
        B4 --> B5
    end

    subgraph Staff / Manager / HOD Side
        T1[Assigned Complaints List] --> T2[GET /complaints]
        T3[Complaint Detail Page] --> T4[GET /complaints/:id]
        T5[Take Action Form] --> T6[POST /complaints/:id/actions]
        T6 --> B4
    end

    B2 --> T1
    B3 --> T3
    B1 --> DB[(PostgreSQL\ncomplaints table)]
    B4 --> DB
    DB --> B2
    DB --> B3
```

---

## Sequence Diagrams

### Complaint Submission → Delivery

```mermaid
sequenceDiagram
    participant Student
    participant Frontend
    participant API
    participant DB

    Student->>Frontend: Fill complaint form, select recipient
    Frontend->>API: POST /complaints { recipientRole, recipientId, ... }
    API->>DB: INSERT complaint (status=PENDING_APPROVAL, assignedToId=recipientId)
    DB-->>API: complaint record
    API-->>Frontend: 201 { complaint }
    Frontend-->>Student: Redirect to My Complaints

    Note over DB: Complaint now visible to assignedToId user

    API->>DB: INSERT ComplaintAudit (action=CREATE)
```

### Staff Fetches Assigned Queue

```mermaid
sequenceDiagram
    participant StaffBrowser
    participant Frontend
    participant API
    participant DB

    StaffBrowser->>Frontend: Navigate to /staff/assigned
    Frontend->>API: GET /complaints?sort=-updatedAt&limit=100
    API->>DB: SELECT WHERE assignedToId=userId AND recipientRole=userRole
    DB-->>API: complaint rows
    API-->>Frontend: { complaints: [...] }
    Frontend-->>StaffBrowser: Render complaint table
```

### Staff Takes Action

```mermaid
sequenceDiagram
    participant Staff
    participant Frontend
    participant API
    participant DB

    Staff->>Frontend: Select action (IN_PROGRESS / REJECTED / ESCALATED) + notes
    Frontend->>API: POST /complaints/:id/actions { status, notes, isInternal, recipientRole?, recipientId? }
    API->>DB: UPDATE complaint SET status=..., assignedToId=... (escalation only)
    API->>DB: INSERT ComplaintAudit (action=STATUS_CHANGE)
    API->>DB: INSERT Comment (action notes as comment)
    DB-->>API: updated complaint
    API-->>Frontend: 200 { complaint }
    Frontend-->>Staff: Toast + refresh detail

    Note over Frontend: 8-second polling also picks up change

    Note over DB: Student's GET /complaints now returns updated status
```

### Student Sees Updated Status

```mermaid
sequenceDiagram
    participant Student
    participant Frontend
    participant API
    participant DB

    Student->>Frontend: Navigate to My Complaints
    Frontend->>API: GET /complaints?sort=-createdAt&limit=100
    API->>DB: SELECT WHERE createdById=userId
    DB-->>API: complaints with updated status
    API-->>Frontend: { complaints: [...] }
    Frontend-->>Student: Badge shows IN_PROGRESS / REJECTED / ESCALATED
```

---

## Components and Interfaces

### Backend: `getComplaints` Scoping Fix

**Current bug**: all staff roles get `assignedToId = userId AND recipientRole = userRole`. This is correct for regular staff but needs verification for HOD/DEAN who may need to see department-wide complaints in addition to their own assigned ones.

**Proposed fix**: keep the current scoping for all staff roles (it is correct for the delivery use case — each user sees only what is assigned to them). HOD/DEAN oversight views are a separate concern and should use a dedicated endpoint or query parameter rather than polluting the default list.

**Interface** (TypeScript):

```typescript
interface GetComplaintsFilter {
  status?: ComplaintStatus;
  priority?: Priority;
  categoryId?: string;
  departmentId?: string;
  page?: number;
  limit?: number;
  search?: string;
  sort?: string;
}

// Role-based scoping applied inside getComplaints()
// STUDENT  → WHERE createdById = userId
// STAFF roles → WHERE assignedToId = userId AND recipientRole = userRole
```

### Backend: `actOnAssignedComplaint`

Already implemented. Handles `IN_PROGRESS`, `RESOLVED`, `REJECTED`, `ESCALATED`. The design confirms no new backend service method is needed — only the frontend pages need to wire up to the real API.

**Interface**:

```typescript
interface ComplaintActionDto {
  status: ComplaintStatus; // IN_PROGRESS | RESOLVED | REJECTED | ESCALATED
  notes: string;           // min 3 chars
  isInternal?: boolean;
  recipientRole?: UserRole; // required when status = ESCALATED
  recipientId?: string;     // required when status = ESCALATED
}
```

### Frontend: `listMyAssignedComplaints`

Already calls `GET /complaints?sort=-updatedAt&limit=100`. The backend scoping ensures only the caller's assigned complaints are returned. No change needed to the API call itself.

### Frontend: `StaffAssignedComplaintsPage`

Already wired to `listMyAssignedComplaints()`. Fully functional — no mock data.

### Frontend: `ManagerComplaintsPage`

Already wired to `listMyAssignedComplaints()`. Fully functional — no mock data.

### Frontend: `HodAssignedComplaintsPage`

**Gap**: currently uses `HOD_DEPT_COMPLAINTS` static mock data. Must be replaced with `listMyAssignedComplaints()` from `complaintsApi.ts`.

### Frontend: `StudentDashboardPage`

**Gap**: currently uses `STUDENT_COMPLAINTS` static mock data. Must be replaced with `listMyComplaints()` from `complaintsApi.ts`.

---

## Data Models

### Complaint (relevant fields)

```typescript
interface Complaint {
  id: string;
  complaintId: string;          // COMP-YYYYMMDD-XXXX
  status: ComplaintStatus;
  recipientRole: UserRole | null;
  assignedToId: string | null;  // FK → User.id (the delivery target)
  createdById: string;          // FK → User.id (the student)
  departmentId: string;
  categoryId: string;
  rejectionReason: string | null;
  resolutionMessage: string | null;
  resolvedAt: Date | null;
  closedAt: Date | null;
  createdAt: Date;
  updatedAt: Date;
}
```

### ComplaintAudit (immutable trail)

```typescript
interface ComplaintAudit {
  id: string;
  complaintId: string;
  action: string;       // CREATE | STATUS_CHANGE | ESCALATE | COMMENT_ADDED
  fromValue: string | null;
  toValue: string | null;
  notes: string | null;
  performedById: string;
  performedAt: Date;
}
```

### AssignedComplaintRecord (frontend DTO)

```typescript
interface AssignedComplaintRecord {
  id: string;
  trackingId: string;
  title: string;
  description: string;
  status: BackendComplaintStatus;
  priority: BackendPriority;
  categoryName: string;
  departmentName: string;
  recipientRole: UserRole;
  studentName: string;
  studentEmail: string;
  createdAt: string;
  updatedAt: string;
  dueAt: string | null;   // computed from category.slaHours
}
```

---

## Key Functions with Formal Specifications

### `getComplaints(filters, userId, userRole)`

**Preconditions:**
- `userId` is a valid authenticated user ID
- `userRole` is a valid `UserRole` enum value
- `filters.limit` is a positive integer ≤ 200

**Postconditions:**
- If `userRole === STUDENT`: result contains only complaints where `createdById === userId`
- If `userRole ∈ STAFF_ROLES`: result contains only complaints where `assignedToId === userId AND recipientRole === userRole`
- Result is ordered by the requested sort field
- `total` reflects the count before pagination

**Loop Invariants:** N/A (single DB query)

---

### `actOnAssignedComplaint(complaintId, data, actorId, actorRole)`

**Preconditions:**
- `actorRole ∈ STAFF_ROLES`
- `complaint.assignedToId === actorId AND complaint.recipientRole === actorRole`
- `data.notes.trim().length >= 3`
- If `data.status === ESCALATED`: `data.recipientRole !== actorRole AND data.recipientId !== actorId`

**Postconditions:**
- `complaint.status` is updated to `data.status`
- A `ComplaintAudit` row is inserted with `action = STATUS_CHANGE`
- A `Comment` row is inserted with `content = data.notes, isInternal = data.isInternal`
- If `ESCALATED`: `complaint.assignedToId = data.recipientId AND complaint.recipientRole = data.recipientRole`
- If `REJECTED`: `complaint.rejectionReason = data.notes`
- If `RESOLVED`: `complaint.resolvedAt = now() AND complaint.resolutionMessage = data.notes`

**Loop Invariants:** N/A

---

### `listMyAssignedComplaints()` (frontend)

**Preconditions:**
- User is authenticated (JWT cookie present)
- User role is a staff role

**Postconditions:**
- Returns `AssignedComplaintRecord[]` scoped to the caller
- Each record has `dueAt` computed from `category.slaHours` if available
- Empty array returned (not error) when no complaints are assigned

---

## Algorithmic Pseudocode

### Complaint Delivery Flow

```pascal
ALGORITHM deliverComplaint(studentId, recipientId, recipientRole, complaintData)
INPUT: studentId, recipientId, recipientRole, complaintData
OUTPUT: complaint record

BEGIN
  ASSERT userRole(studentId) = STUDENT
  
  recipient ← validateRecipientForRole(recipientId, recipientRole)
  ASSERT recipient.status = APPROVED AND recipient.isActive = true
  
  category ← fetchCategory(complaintData.categoryId)
  ASSERT category.targetRole = recipientRole
  
  complaint ← db.complaint.create({
    status: PENDING_APPROVAL,
    assignedToId: recipient.id,
    recipientRole: recipientRole,
    createdById: studentId,
    ...complaintData
  })
  
  db.complaintAudit.create({ action: 'CREATE', toValue: PENDING_APPROVAL })
  
  RETURN complaint
END
```

### Staff Queue Fetch (scoping)

```pascal
ALGORITHM buildComplaintWhereClause(userId, userRole, filters)
INPUT: userId, userRole, filters
OUTPUT: Prisma WHERE clause

BEGIN
  where ← {}
  
  IF userRole = STUDENT THEN
    where.createdById ← userId
  ELSE IF userRole ∈ STAFF_ROLES THEN
    where.assignedToId ← userId
    where.recipientRole ← userRole
  END IF
  
  IF filters.status ≠ null THEN
    where.status ← filters.status
  END IF
  
  IF filters.search ≠ null THEN
    where.OR ← [
      { title: contains(filters.search) },
      { description: contains(filters.search) },
      { complaintId: contains(filters.search) }
    ]
  END IF
  
  RETURN where
END
```

### Action Handler

```pascal
ALGORITHM handleComplaintAction(complaintId, action, actorId, actorRole)
INPUT: complaintId, action { status, notes, isInternal, recipientRole?, recipientId? }
OUTPUT: updated complaint

BEGIN
  complaint ← db.complaint.findUnique(complaintId)
  ASSERT complaint ≠ null
  ASSERT complaint.assignedToId = actorId
  ASSERT complaint.recipientRole = actorRole
  ASSERT action.notes.length ≥ 3
  
  updatePayload ← { status: action.status }
  
  IF action.status = IN_PROGRESS THEN
    updatePayload.rejectionReason ← null
    updatePayload.resolutionMessage ← null
  END IF
  
  IF action.status = REJECTED THEN
    updatePayload.rejectionReason ← action.notes
  END IF
  
  IF action.status = RESOLVED THEN
    updatePayload.resolvedAt ← now()
    updatePayload.resolutionMessage ← action.notes
  END IF
  
  IF action.status = ESCALATED THEN
    ASSERT action.recipientRole ≠ null AND action.recipientId ≠ null
    ASSERT action.recipientRole ≠ actorRole
    
    newRecipient ← validateRecipientForRole(action.recipientId, action.recipientRole)
    ASSERT newRecipient.id ≠ actorId
    
    updatePayload.assignedToId ← newRecipient.id
    updatePayload.recipientRole ← action.recipientRole
  END IF
  
  updatedComplaint ← db.complaint.update(complaintId, updatePayload)
  
  db.complaintAudit.create({ action: 'STATUS_CHANGE', fromValue: complaint.status, toValue: action.status })
  db.comment.create({ content: action.notes, isInternal: action.isInternal })
  
  RETURN updatedComplaint
END
```

---

## Gap Analysis and Fixes Required

### Gap 1 — `HodAssignedComplaintsPage` uses mock data

**File**: `AIKCMS-web/src/pages/HodAssignedComplaints.tsx`

**Current**: imports `HOD_DEPT_COMPLAINTS` and `HOD_STAFF` from `@/data/hodRole` (static mock).

**Fix**: replace with `listMyAssignedComplaints()` call pattern identical to `ManagerComplaintsPage`. The HOD-specific "Assign" dialog (reassigning to a department staff member) is a separate feature; for this feature the list view just needs to show real data.

### Gap 2 — `StudentDashboardPage` uses mock data

**File**: `AIKCMS-web/src/pages/StudentDashboard.tsx`

**Current**: imports `STUDENT_COMPLAINTS` from `@/data/studentComplaints` for the summary counts and recent complaints table.

**Fix**: call `listMyComplaints()` on mount, derive counts from the live response. The dashboard should show real pending/resolved/rejected counts.

### Gap 3 — `getComplaints` scoping: `recipientRole` filter is applied as equality

**File**: `AIKCMS-backend/src/services/complaintService.ts` — `getComplaints()`

**Current**: `where.recipientRole = userRole as UserRole`. This is correct for all staff roles. No change needed for the delivery use case. However, the `PENDING_APPROVAL` status is never excluded from the staff query, so a newly submitted complaint (status = `PENDING_APPROVAL`) will appear in the staff list immediately — which is the desired delivery behaviour.

**Verification needed**: confirm `STAFF_ROLES` constant includes all non-student roles so the scoping branch is entered correctly.

### Gap 4 — `actOnAssignedComplaint` does not guard against acting on `PENDING_APPROVAL` status

**Current**: no status pre-check before allowing action. A staff user could theoretically call the action endpoint on a `PENDING_APPROVAL` complaint.

**Fix**: add a guard — only allow actions when `complaint.status ∈ { PENDING_APPROVAL, ASSIGNED, IN_PROGRESS, ESCALATED }`. Reject with 400 if status is already terminal (`RESOLVED`, `CLOSED`, `REJECTED`).

### Gap 5 — Frontend `listMyAssignedComplaints` and `listMyComplaints` both call the same endpoint

Both call `GET /complaints` with no role-specific parameter. The backend scoping handles the differentiation server-side, so this is correct. No change needed.

---

## Error Handling

### Scenario 1: Complaint not found

**Condition**: `GET /complaints/:id` or `POST /complaints/:id/actions` with a non-existent ID.
**Response**: 404 `{ status: "fail", message: "Complaint not found" }`
**Recovery**: frontend shows error state with retry button.

### Scenario 2: Action on complaint not assigned to caller

**Condition**: staff user calls `POST /complaints/:id/actions` on a complaint assigned to someone else.
**Response**: 403 `{ status: "fail", message: "You can only act on complaints assigned to you" }`
**Recovery**: frontend shows toast error; no state mutation.

### Scenario 3: Escalation to same role

**Condition**: `status = ESCALATED` with `recipientRole === actorRole`.
**Response**: 400 `{ status: "fail", message: "Escalation target role must be different from your current role" }`
**Recovery**: frontend validation should prevent submission; backend is the authoritative guard.

### Scenario 4: Action on terminal complaint

**Condition**: `POST /complaints/:id/actions` on a complaint with status `RESOLVED`, `CLOSED`, or `REJECTED`.
**Response**: 400 `{ status: "fail", message: "Cannot act on a complaint in terminal status" }`
**Recovery**: frontend should hide the action form or disable the submit button when status is terminal.

### Scenario 5: Network error during action submission

**Condition**: API call fails due to network timeout or server error.
**Response**: frontend catches error, shows toast with `getApiErrorMessage()` result.
**Recovery**: user can retry; no partial state is written (DB transaction).

---

## Testing Strategy

### Unit Testing Approach

- `getComplaints` scoping: test that STUDENT role returns only own complaints, STAFF role returns only assigned complaints with matching recipientRole.
- `actOnAssignedComplaint`: test each status transition (IN_PROGRESS, REJECTED, RESOLVED, ESCALATED), verify audit log and comment creation, verify 403 when not assigned recipient.
- `buildComplaintWhereClause`: test all role branches and filter combinations.

### Property-Based Testing Approach

**Property Test Library**: fast-check (frontend), or a custom property runner in the backend test suite.

**Properties to verify**:
- For any staff user U with role R, `getComplaints` never returns a complaint where `assignedToId ≠ U.id OR recipientRole ≠ R`.
- For any student S, `getComplaints` never returns a complaint where `createdById ≠ S.id`.
- `actOnAssignedComplaint` with `status = ESCALATED` always results in `complaint.assignedToId = data.recipientId AND complaint.recipientRole = data.recipientRole`.

### Integration Testing Approach

- Submit a complaint as a student → verify it appears in the assigned staff user's `GET /complaints` response.
- Staff takes `IN_PROGRESS` action → verify student's `GET /complaints` returns updated status.
- Staff escalates → verify new assignee's `GET /complaints` includes the complaint; original assignee's list no longer includes it.

---

## Performance Considerations

- `GET /complaints` with `limit=100` is the current default. For users with many assigned complaints this is acceptable; pagination is already implemented.
- The 8-second polling interval on the detail page is a reasonable trade-off for near-real-time updates without WebSockets. If complaint volume grows, consider switching to server-sent events.
- The `assignedToId` and `recipientRole` columns are indexed in the schema, so the scoped query is efficient.

---

## Security Considerations

- All complaint endpoints are behind `protect` middleware (JWT validation).
- `actOnAssignedComplaint` enforces `assignedToId === actorId AND recipientRole === actorRole` — a staff user cannot act on another user's complaint.
- `getComplaintById` enforces owner-or-assigned-recipient access — a student cannot read another student's complaint.
- Internal comments (`isInternal = true`) are filtered out of student-facing responses in `getComplaintById`.
- Escalation target validation (`validateRecipientForRole`) ensures the escalation target is an approved, active, verified user of the correct role.

---

## Dependencies

- **Backend**: Express, Prisma, PostgreSQL — all existing, no new dependencies.
- **Frontend**: React 19, `complaintsApi.ts` (existing), `useServiceManager` hook (existing for manager/HOD role detection).
- **Static mock data to remove**: `@/data/hodRole` (HOD page), `@/data/studentComplaints` (student dashboard).
