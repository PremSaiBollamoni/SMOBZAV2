# Process Plan Graph Fix — End-to-End Solution

## Problem Summary

The process plan graph shown in the **Process Planner** (preview) was different from the graph shown in **GM Dashboard** (review) because:

1. **Frontend Bug #1**: The submission code scanned ALL columns (including "Notes for Graph") for the word "MERGE", causing every operation to be tagged as `operation_type=MERGE, stage_group=2`
2. **Frontend Bug #2**: The submission code never read the "Next WS" column, so no edge data was sent to the backend
3. **Backend Bug**: The backend tried to infer edges from `operation_type` flags, but since everything was tagged as `MERGE`, the inference logic produced zero edges

Result: GM saw 55 disconnected nodes (all at Level 0) with no arrows between them.

---

## Solution Overview

**Store explicit edges from the spreadsheet in the database** instead of inferring them from operation types.

### Frontend Changes (Already Applied)

**File: `lib/features/process_planner/presentation/widgets/dashboard_view.dart`**

1. **Fixed merge/parallel detection** — now only checks dedicated header columns, not free-text columns
2. **Extracts edges from "Next WS" column** — builds `edges` array with `from_name`, `to_name`, `edge_type`
3. **Sends both steps and edges** — payload is now `{ "steps": [...], "edges": [...] }`

**Files Updated:**
- `lib/features/process_planner/presentation/controller/process_planner_controller.dart`
- `lib/features/process_planner/data/repository/process_planner_repository.dart`
- `lib/features/process_planner/data/api/process_planner_api_service.dart`

---

### Backend Changes (Applied in This Fix)

#### 1. Database Migration

**File: `backend/src/main/resources/db/migration/V5__create_routing_edge_table.sql`**

Creates `routing_edge` table to store explicit workflow edges:

```sql
CREATE TABLE routing_edge (
    edge_id BIGINT PRIMARY KEY,
    routing_id BIGINT NOT NULL,
    from_operation_id BIGINT NOT NULL,
    to_operation_id BIGINT NOT NULL,
    from_name VARCHAR(255) NOT NULL,
    to_name VARCHAR(255) NOT NULL,
    edge_type VARCHAR(50) NOT NULL DEFAULT 'SEQUENTIAL',
    FOREIGN KEY (routing_id) REFERENCES routing(routing_id) ON DELETE CASCADE,
    ...
);
```

#### 2. New Model and Repository

**Files Created:**
- `backend/src/main/java/com/cutm/smo/models/RoutingEdge.java` — JPA entity
- `backend/src/main/java/com/cutm/smo/repositories/RoutingEdgeRepository.java` — Spring Data repository

#### 3. New DTO for Request Body

**File: `backend/src/main/java/com/cutm/smo/dto/ProcessPlanDraftRequest.java`**

Wraps `steps` and `edges` arrays:

```java
public class ProcessPlanDraftRequest {
    private List<Map<String, Object>> steps;
    private List<EdgeRequest> edges;
    
    public static class EdgeRequest {
        private String from_name;
        private String to_name;
        private String edge_type;
    }
}
```

#### 4. Controller Update

**File: `backend/src/main/java/com/cutm/smo/controller/ProcessPlanController.java`**

Changed `@PostMapping("/draft")` signature:

```java
// OLD
@RequestBody List<Map<String, Object>> steps

// NEW
@RequestBody ProcessPlanDraftRequest request
```

Now logs both steps and edges count.

#### 5. Service Update

**File: `backend/src/main/java/com/cutm/smo/services/ProcessPlanService.java`**

**Changes:**
- `createDraftProcessPlan()` now accepts `edgesRaw` parameter
- `createOperationsAndSteps()` returns `Map<String, Long>` (name → operationId) for edge resolution
- **New method**: `storeEdges()` — saves edges to `routing_edge` table
- `getProcessPlan()` now calls `loadStoredEdges()` instead of `buildExplicitEdges()`
- **New method**: `loadStoredEdges()` — reads edges from database
- `approveProcessPlan()` copies edges from draft to approved routing with remapped operation IDs

**Removed:** The entire `buildExplicitEdges()` inference logic (400+ lines) is now obsolete — edges come from the database, not heuristics.

---

## How It Works Now

### Submission Flow

1. **Process Planner** uploads Excel with "Current WS" and "Next WS" columns
2. Frontend reads both columns and builds:
   - `steps`: `[{ name, description, sequence, operation_type, stage_group, standard_time }, ...]`
   - `edges`: `[{ from_name, to_name, edge_type }, ...]`
3. Frontend sends `POST /api/processplan/draft` with body:
   ```json
   {
     "steps": [...],
     "edges": [...]
   }
   ```
4. Backend:
   - Creates `Routing` record
   - Creates `Operation` records (one per step)
   - Creates `RoutingStep` records (links routing to operations)
   - **NEW**: Creates `RoutingEdge` records (stores explicit edges)

### Retrieval Flow

1. **GM Dashboard** calls `GET /api/processplan/{routingId}`
2. Backend:
   - Loads `Routing`, `RoutingStep`, `Operation` records
   - **NEW**: Loads `RoutingEdge` records from database
   - Returns `ProcessPlanResponse` with `operations` and `edges` arrays
3. Frontend `WorkflowGraphBuilder.buildNodes()` uses the `edges` array directly
4. Graph renders with correct connections

### Approval Flow

1. GM clicks "Approve" on routing #6 (draft)
2. Backend:
   - Creates new routing #7 (approved)
   - Clones all operations with new IDs
   - **NEW**: Clones all edges with remapped operation IDs
3. Both draft and approved routings now have identical graph structure

---

## Testing Checklist

### Before Running

1. **Database Migration**: Ensure Flyway runs `V5__create_routing_edge_table.sql` on startup
2. **Clean Build**: `mvn clean install` to recompile with new classes

### Test Cases

#### 1. New Process Plan Submission
- Upload Excel with "Next WS" column populated
- Click "Visualize" → should show correct graph with edges
- Click "Submit for Review"
- Check backend logs: should see `Storing X edges for routing Y`
- Check database: `SELECT * FROM routing_edge WHERE routing_id = ?` should show edges

#### 2. GM Review
- Login as GM
- Open "Pending Approvals"
- Click on the submitted plan
- Graph should match the Process Planner preview exactly
- All nodes should be connected (no isolated nodes)

#### 3. Approval
- Click "Approve"
- Check database: new routing should have edges copied
- Open "Approved Process Plans" → graph should still be correct

#### 4. Backward Compatibility
- Old process plans (created before this fix) will have zero edges in `routing_edge` table
- `getProcessPlan()` will return empty `edges` array
- Frontend will render all nodes at Level 0 (same as before)
- **No breaking changes** for existing data

---

## Database Schema

### New Table: `routing_edge`

| Column | Type | Description |
|--------|------|-------------|
| `edge_id` | BIGINT | Primary key (auto-generated) |
| `routing_id` | BIGINT | Foreign key to `routing` table |
| `from_operation_id` | BIGINT | Source operation |
| `to_operation_id` | BIGINT | Target operation |
| `from_name` | VARCHAR(255) | Source operation name (for debugging) |
| `to_name` | VARCHAR(255) | Target operation name (for debugging) |
| `edge_type` | VARCHAR(50) | Edge type: `SEQUENTIAL`, `PARALLEL`, etc. |

**Indexes:**
- `idx_routing_edge_routing_id` on `routing_id`
- `idx_routing_edge_from_op` on `from_operation_id`
- `idx_routing_edge_to_op` on `to_operation_id`

**Cascade Delete**: When a routing is deleted, all its edges are automatically deleted.

---

## Files Changed

### Frontend (Flutter)
- ✅ `lib/features/process_planner/presentation/widgets/dashboard_view.dart`
- ✅ `lib/features/process_planner/presentation/controller/process_planner_controller.dart`
- ✅ `lib/features/process_planner/data/repository/process_planner_repository.dart`
- ✅ `lib/features/process_planner/data/api/process_planner_api_service.dart`

### Backend (Spring Boot)
- ✅ `backend/src/main/resources/db/migration/V5__create_routing_edge_table.sql` (NEW)
- ✅ `backend/src/main/java/com/cutm/smo/models/RoutingEdge.java` (NEW)
- ✅ `backend/src/main/java/com/cutm/smo/repositories/RoutingEdgeRepository.java` (NEW)
- ✅ `backend/src/main/java/com/cutm/smo/dto/ProcessPlanDraftRequest.java` (NEW)
- ✅ `backend/src/main/java/com/cutm/smo/controller/ProcessPlanController.java` (MODIFIED)
- ✅ `backend/src/main/java/com/cutm/smo/services/ProcessPlanService.java` (MODIFIED)

---

## Next Steps

1. **Run the backend** — Flyway will auto-apply the migration
2. **Test submission** — upload a process plan and verify edges are stored
3. **Test GM review** — verify the graph matches the preview
4. **Test approval** — verify edges are copied to the approved routing

---

## Notes

- The old `buildExplicitEdges()` inference logic is still in the code but no longer called — it can be removed in a future cleanup
- The `operation_type` field is still used for node styling (merge nodes get special colors) but no longer drives edge inference
- The fix is **backward compatible** — old routings with no edges will simply show disconnected nodes (same as before)
