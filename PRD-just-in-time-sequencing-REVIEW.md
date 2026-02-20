# Critical Review: Just-In-Time Sequencing PRD

**Reviewer:** Technical Validation
**Date:** February 2026
**Status:** Technical Feasibility Assessment

---

## Executive Summary

After deep codebase analysis, the PRD is **conceptually sound but has significant implementation gaps**. The core idea of dynamic lead consumption is valuable, but the proposed integration with Audience Segments requires substantial architectural changes not fully addressed in the current spec.

**Recommendation:** Revise the PRD with a clearer phased approach and more realistic technical constraints.

---

## ✅ What the PRD Gets Right

### 1. **Problem Statement is Accurate**
The current "Route to Campaign" flow (`apps/api/v3/non-lambda-actions/domain/route-to-campaign/index.ts`) does exactly what the PRD describes:
- Bulk copy-by-value via `insertIntoManualSource()`
- Creates static snapshots
- No dynamic eligibility
- All limitations are real user pain points

### 2. **Audience Infrastructure Exists**
The codebase confirms:
- Audience segments support complex filters (`ConditionalExpressionGroupWithId`)
- `AudienceSegment` model has `filterAst`, `signalDaysLookback`, and `segmentType`
- Audiences already export to tables (`createAudienceSource` in `audiences-entities.service.ts`)
- Signal-based filtering is supported

### 3. **Use Cases are Compelling**
All 5 customer scenarios align with real Clay capabilities:
- Intent signals exist
- Job change monitoring is possible
- Re-engagement campaigns are common patterns

---

## ❌ Critical Gaps & Technical Issues

### **GAP 1: How Do Campaigns Actually Work?**

**Current Architecture (Missing from PRD):**
```
Campaign Table (with records)
  └─> AUTO_RUN_ON = true
       └─> Triggers "add-lead-to-campaign" action field
            └─> Action runs on each record
                 └─> Sends lead to Smartlead API
```

**Key Finding:** Campaigns don't "query" for leads. They rely on records existing in the campaign table, and `AUTO_RUN_ON` triggers the `clay-sequencer-smartlead-lead-add-campaign` action (see `clay-sequencer-smartlead-campaign-service.ts:668-701`).

**The Problem:**
The PRD proposes "just-in-time queries" but doesn't explain:
1. **WHO triggers the query?** There's no campaign scheduler/worker in the codebase that polls for leads.
2. **WHEN does it query?** Daily? Hourly? On-demand?
3. **WHERE do leads go?** Do we still create records in the campaign table, or bypass it entirely?

**Impact:** The PRD is proposing a fundamental architectural change (event-driven → polling-based) without designing the polling/scheduling mechanism.

---

### **GAP 2: Audience Segments Don't Link to Tables**

**Current State:**
- Audiences export to tables via `createAudienceSource()` which creates a **one-time snapshot**
- The source is of type `SourceType.AUDIENCE_SOURCE`
- Processing happens via `process-audience-source` queue job
- Once exported, the table is **disconnected** from the segment

**The Problem:**
The PRD proposes campaigns "reference" audience segments for live queries, but:
1. **No bidirectional link exists** - segments don't track which tables/campaigns use them
2. **No real-time query API** - `getSegmentEntityCount()` counts entities but doesn't paginate/fetch them efficiently
3. **Performance unknown** - querying 10k lead segments on every send cycle could be slow

**What's Actually Needed:**
```typescript
// This doesn't exist yet:
interface SegmentQueryAPI {
  // Paginated query with exclusions
  querySegmentEntities(params: {
    segmentId: string;
    limit: number;
    offset: number;
    excludeEntityIds?: string[];  // Already sent leads
  }): Promise<EntityResult[]>;

  // Check if specific entity still qualifies
  checkEntityEligibility(params: {
    segmentId: string;
    entityId: string;
  }): Promise<boolean>;
}
```

**Impact:** The PRD assumes this API exists. It doesn't. Building it is a large project.

---

### **GAP 3: The "Reference" Model Breaks Campaign Tables**

**Current Campaign Data Model:**
```typescript
// Campaign table has actual records with lead data
{
  recordId: "rec_123",
  cells: {
    f_source: { email: "lead@example.com", firstName: "John", ... },
    f_add_lead: { status: "SUCCESS", leadId: "sl_456" }
  }
}
```

**Proposed Just-In-Time Model (Option A - Segments):**
```typescript
// Campaign table has... what?
// Option 1: No records (just a reference to segment)
{
  campaignSettings: {
    leadSource: { mode: 'jit', segment: { segmentId: 'audseg_xyz' } }
  }
}

// Option 2: Still create records, but query segment dynamically to create them?
// (This is unclear in the PRD)
```

**The Problem:**
The PRD doesn't specify if we:
1. **Keep campaign tables empty** and query segments on-demand (big architectural change)
2. **Still create records** in campaign tables, but query segments periodically to populate them (less disruptive)
3. **Hybrid approach** where some leads are "virtual" (from segment) and others are "materialized" (in table)

**Recommendation:** The PRD should explicitly choose **Option 2** (still create records, but source them dynamically). This is the least disruptive path.

---

### **GAP 4: Smartlead API Constraints**

**Current Flow:**
```
1. Record exists in campaign table
2. AUTO_RUN_ON triggers action
3. Action calls Smartlead API: POST /campaigns/{id}/add-lead
```

**With JIT:**
```
1. ??? (no record exists yet)
2. ??? (when do we query segment?)
3. ??? (when do we call Smartlead?)
```

**Smartlead Constraints:**
- Requires leads to be "added" to campaign before they can be sequenced
- Doesn't support "virtual" leads or just-in-time queries
- Once a lead is added, you can't easily "un-add" them (you can pause/stop, but they stay in the campaign)

**The Problem:**
The PRD implies we can dynamically add/remove leads based on eligibility, but Smartlead's API isn't designed for this. We'd need to:
1. Poll segment for new qualified leads
2. Add them to Smartlead
3. Poll segment for newly disqualified leads
4. **Stop/pause** them in Smartlead (but can't truly remove them)

**Impact:** The "dynamic exclusion" use case (e.g., auto-remove customers) is **harder than the PRD suggests**.

---

### **GAP 5: Missing Scheduler/Worker Design**

**What's Needed:**
```typescript
// apps/api/v3/tables/domain/queues/campaign-jit-processor.ts
export async function processCampaignJITLeads(params: {
  tableId: string;
  campaignId: string;
  segmentId: string;
}) {
  // 1. Query segment for qualified leads (with pagination)
  const qualifiedLeads = await querySegment({
    segmentId,
    limit: 100,  // Process in batches
    excludeAlreadySent: true
  });

  // 2. Create records in campaign table for new leads
  await insertLeadsIntoCampaignTable(tableId, qualifiedLeads);

  // 3. AUTO_RUN_ON will trigger add-lead-to-campaign action
  // 4. Repeat on schedule (hourly? daily?)
}
```

**The Problem:**
The PRD doesn't design this worker. Key questions:
1. **When does it run?** Cron schedule? Event-driven?
2. **How does it handle rate limits?** Can't flood Smartlead API
3. **How does it track "already sent"?** Need dedup logic
4. **What if segment query fails?** Error handling?

**Impact:** Without this worker design, the PRD is incomplete.

---

## 🤔 Architectural Concerns

### **Concern 1: "By-Reference" is Misleading**

The PRD frames this as "by-reference" vs. "by-value", but:
- **Campaigns still need records in the table** to trigger actions
- **We're not avoiding data copying** - we're just changing WHEN we copy (upfront vs. on-schedule)
- **Better framing:** "Scheduled Lead Population" or "Dynamic Lead Sync"

### **Concern 2: Two-Table Problem**

```
Enrichment Table (Source)
  ↓
Campaign Table (Destination)
  ↓
Smartlead Campaign (External System)
```

With JIT, we're adding complexity:
```
Enrichment Table (Source)
  ↓
Audience Segment (Filter Layer) ← NEW
  ↓
Campaign Table (Destination)
  ↓
Smartlead Campaign (External System)
```

**Risk:** If segment filters change, do we:
- Remove leads from campaign table?
- Leave them (stale but already sequenced)?
- Have a "segment snapshot" concept?

The PRD doesn't address this clearly.

### **Concern 3: Audience-First Bias**

The PRD assumes users will want to use Audience Segments, but:
- **Audiences are a separate product** - not all customers use them
- **Creating segments is extra work** - users might prefer table-based simplicity
- **Segments can't reference multiple tables easily** - limits flexibility

**Recommendation:** Start with **Option B (table references)** as MVP, not Option A (segments). It's simpler and doesn't require Audiences.

---

## 📋 What Engineers Will Ask

### 1. **"How does this work with AUTO_RUN_ON?"**
**Answer (missing from PRD):** The scheduler queries the segment, creates records in the campaign table, and AUTO_RUN_ON triggers the add-lead action as usual.

### 2. **"What if a lead becomes ineligible mid-sequence?"**
**Answer (unclear in PRD):** We can stop them in Smartlead, but they remain in the campaign table and Smartlead campaign. Need to clarify if we delete the record or just mark it inactive.

### 3. **"How do we prevent duplicate sends?"**
**Answer (vague in PRD):** Need explicit dedup logic - likely a `sent_at` timestamp or `status` field on campaign records.

### 4. **"What's the performance impact of querying segments every hour?"**
**Answer (not addressed):** Need benchmarks. Segment queries could be slow for large audiences (10k+ entities).

### 5. **"Can users see who's 'eligible but not yet sent'?"**
**Answer (missing from PRD):** UI implications not discussed. Do we show "pending queue" of segment members?

---

## 🔧 Recommended Revisions

### **Phase 1: Table-Based JIT (Simpler MVP)**

**Goal:** Prove the concept without Audiences dependency

```typescript
// Campaign settings
{
  leadSource: {
    mode: 'jit',
    table: {
      tableId: 'tbl_xyz',
      viewId: 'view_abc',  // Optional filter/sort
      eligibilityFormula: '{{status}} = "Prospect"',  // Simple filter
    },
    sendPacing: {
      schedule: 'hourly',  // Run every hour
      batchSize: 50,       // Add 50 leads per run
    }
  }
}
```

**Scheduler (NEW):**
- Cron job runs hourly
- Queries source table with filters
- Creates records in campaign table (up to batchSize)
- AUTO_RUN_ON triggers add-lead action
- Tracks `last_synced_at` to avoid re-processing

**Pros:**
- ✅ No Audiences dependency
- ✅ Simpler to understand
- ✅ Uses existing table infrastructure
- ✅ Validates the scheduling pattern

**Cons:**
- ❌ Less powerful filtering (no signals)
- ❌ Can't share filters across campaigns

### **Phase 2: Add Audience Segment Support**

**Goal:** Enable signal-based, multi-condition targeting

**Prerequisites:**
1. Build `SegmentQueryAPI` for paginated entity queries
2. Add segment → campaign linking (track references)
3. Design segment version/snapshot system (for reporting)

**Then Add:**
```typescript
{
  leadSource: {
    mode: 'jit',
    segment: {
      segmentId: 'audseg_xyz',
      snapshotMode: true,  // Lock membership on campaign start
    }
  }
}
```

---

## 🎯 Critical Success Factors

For this PRD to succeed, you MUST:

1. **Design the scheduler/worker** - This is the core missing piece
2. **Clarify the data model** - Do campaign tables still have records? If yes, how are they populated?
3. **Address Smartlead limitations** - Can't truly "remove" leads, only stop them
4. **Start with tables, not segments** - Simpler MVP, faster validation
5. **Add performance benchmarks** - What's acceptable query latency for 10k lead segments?
6. **Design the UI** - How do users configure JIT mode? How do they see "pending" leads?

---

## ✏️ Specific Edits Needed

### Section 3 (Proposed Solution)
- **ADD:** "Just-in-time means a scheduled worker queries the source periodically and creates records in the campaign table"
- **CHANGE:** Reframe from "by-reference" to "dynamic lead sync"
- **ADD:** Diagram showing the scheduler/worker

### Section 4 (Solution Options)
- **SWAP ORDER:** Make Option B (tables) the recommended MVP, not Option C (hybrid)
- **ADD:** "Option A (segments) is Phase 2, requiring significant Audiences infrastructure work"

### Section 6 (Technical Considerations)
- **ADD:** Entire section on "Scheduler Design"
- **ADD:** "Smartlead API Constraints" subsection
- **ADD:** Performance benchmarks and SLOs

### Section 8 (Open Questions)
- **RESOLVE:** Question 3 (what happens mid-sequence?) - leads stay in Smartlead but are stopped
- **ADD:** "How do we test this without spamming real leads?"

---

## Final Verdict

**Current PRD Status:** 6/10 - Good vision, incomplete execution plan

**Path Forward:**
1. ✅ Keep the problem statement and use cases (they're great)
2. ⚠️ Redesign the solution around a **scheduled worker** that populates campaign tables
3. ⚠️ Start with **table-based JIT** (Option B), not segments
4. ❌ Add the missing scheduler/worker design
5. ❌ Address Smartlead API limitations explicitly
6. ❌ Clarify what happens to campaign table records

**With these changes, this becomes a realistic, implementable spec.**

---

**Bottom Line for Engineers:**
"This PRD proposes adding a scheduled worker that periodically queries a source (table or segment) and creates records in the campaign table, which then auto-runs the add-lead action. It's not truly 'by-reference' - we're still creating records, just doing it dynamically based on eligibility checks instead of upfront."
