# Product Requirements Document: Just-In-Time Sequencing

**Author:** Product Team
**Date:** February 2026
**Status:** Draft v0.1

---

## Executive Summary

This PRD proposes a fundamental shift in how Clay Sequencer consumes leads from enrichment tables: moving from **bulk, by-value lead transfer** to **just-in-time, by-reference lead consumption**. This change would enable dynamic campaign targeting based on real-time signals and eligibility changes, unlocking sophisticated use cases like intent-based sequencing and automated lead lifecycle management.

---

## 1. Current State: How "Route to Campaign" Works Today

### Architecture Overview

When users send leads from an enrichment table to a campaign today, the system performs a **bulk copy-by-value** operation:

#### Data Flow
1. **User configures "Route to Campaign" action** on an enrichment table row
   - Selects which fields to send (email + additional data)
   - Specifies or creates a target campaign table
   - System creates a manual "routing source" to bridge the two tables

2. **Lead data is copied in bulk**
   - When the action runs, `invokeRouteToCampaign()` calls `insertIntoManualSource()`
   - The entire row's data is serialized and inserted as a new record in the campaign table
   - Data includes: email, all selected enrichment fields, and an `origin` object tracking the source table/record
   - Operation uses **upsert** mode (by email) to prevent duplicates

3. **Campaign operates on copied snapshot**
   - The campaign table now owns a static copy of the lead data
   - Changes to the source enrichment table do NOT affect the campaign
   - The campaign sequences leads based on this frozen snapshot

#### Code References
```typescript
// apps/api/v3/non-lambda-actions/domain/route-to-campaign/index.ts:67-143
const response = await createRecords({
  recordsToCreate: [
    {
      ...actionInputs.rowData,  // Full row data copied by value
      origin: {
        tableId: tags.tableId,
        recordId: tags.recordId,
        type: 'row',
      },
    },
  ],
  params,
  shouldUpsertRecords: true,
});
```

### Key Characteristics

| Aspect | Current Implementation |
|--------|----------------------|
| **Data Transfer** | Bulk copy-by-value |
| **Coupling** | Loose - campaign owns data |
| **Timing** | Static snapshot at send time |
| **Updates** | Manual re-send required |
| **Filtering** | Pre-send only (global blocklist) |
| **Scale** | All eligible leads sent immediately |

### Limitations

1. **No Dynamic Eligibility**
   - Once a lead is sent to a campaign, they stay in the campaign even if they become ineligible
   - Example: A lead moves to "Customer" status but continues receiving prospecting emails

2. **No Signal-Based Triggering**
   - Can't automatically add leads when they exhibit buying signals
   - Can't remove leads when they exhibit negative signals (job change, company closure)

3. **Manual Maintenance**
   - Users must manually monitor source tables and re-run actions to update campaigns
   - No automated "sync" between enrichment data and campaign state

4. **Stale Data**
   - Campaign operates on potentially outdated enrichment data
   - If a phone number changes in the source, the campaign doesn't know

5. **All-or-Nothing**
   - Must send all leads at once
   - Can't implement "trickle in" or pacing strategies

---

## 2. Problem Statement

**Clay users want to run dynamic, intent-driven email campaigns that automatically adapt to changing lead eligibility and behavior, but today's bulk send model forces them to manually manage campaign membership.**

### User Pain Points

1. **"I want to only email leads while they're actively looking"**
   - Marketing ops teams want campaigns that auto-start when intent signals fire
   - Today: Must manually monitor and send new batches

2. **"I need to automatically remove leads who become customers"**
   - RevOps teams want automatic exclusion when deal stage changes
   - Today: Leads keep getting emails after they convert

3. **"My enrichment data changes frequently but campaigns are stale"**
   - Data teams refresh contact info weekly
   - Today: Campaigns use outdated data unless manually re-sent

4. **"I want to pace my outreach over time"**
   - SDR teams want to send 50 leads/day from a 5,000 lead list
   - Today: All 5,000 leads enter the campaign at once

---

## 3. Proposed Solution: Just-In-Time Sequencing

### Core Concept

Instead of copying lead data into campaigns, campaigns would **hold a reference** to a source (table or audience segment) and **query it just-in-time** when deciding which leads to sequence.

### High-Level Architecture

```
┌─────────────────────────┐
│  Enrichment Table       │
│  - Companies            │
│  - Intent Score         │
│  - Contact Info         │
│  - Last Activity Date   │
└──────────┬──────────────┘
           │
           │ Referenced by
           ▼
┌─────────────────────────┐
│  Campaign Table         │
│  - Reference to Table   │──────┐
│  - Email Sequence       │      │
│  - Settings             │      │
└─────────────────────────┘      │
                                 │
                          ┌──────▼──────────────────┐
                          │  Sequencing Engine      │
                          │  (Just-In-Time Query)   │
                          │                         │
                          │  1. Query source        │
                          │  2. Evaluate filters    │
                          │  3. Check eligibility   │
                          │  4. Send if qualified   │
                          └─────────────────────────┘
```

### Key Differences

| Aspect | Current (By-Value) | Proposed (By-Reference) |
|--------|-------------------|------------------------|
| **Storage** | Copy data to campaign | Reference source location |
| **Freshness** | Snapshot at send time | Real-time at sequence time |
| **Membership** | Static list | Dynamic query result |
| **Updates** | Manual re-send | Automatic via filters |
| **Scale** | Send all at once | Pull on-demand |

---

## 4. Solution Options

### Option A: Audience Segment References

**Concept:** Campaigns reference Clay Audience Segments, which use filter expressions to dynamically define membership.

#### How It Works

1. User creates an Audience Segment with filters:
   ```
   Entity Type: Contact
   Filters:
   - Intent Score > 70 (Signal-based)
   - Stage != "Customer" (CRM status)
   - Last Activity within 30 days
   ```

2. Campaign references the segment ID instead of storing leads

3. Sequencing engine queries segment at send time:
   ```typescript
   // Pseudocode
   const eligibleLeads = await getSegmentEntityCount(segmentId, workspaceId);
   const leadsToSendToday = await querySegmentEntities({
     segmentId,
     limit: dailySendLimit,
     excludeAlreadySent: true
   });
   ```

4. Lead eligibility is re-evaluated on every send cycle

#### Pros
- ✅ Leverages existing Audiences infrastructure
- ✅ Supports complex filter logic (signals, attributes, time windows)
- ✅ Already has UI for filter building (`ConditionalExpressionGroupWithId`)
- ✅ Segments are shareable across multiple campaigns
- ✅ Can track segment membership history (`bitmapProcessedAt`)

#### Cons
- ❌ Requires Audiences to be enabled for workspace
- ❌ Limited to Contact entity type (would need Company support)
- ❌ Segment filters are workspace-wide (can't be campaign-specific)
- ❌ More complex for simple "all rows in this table" use case

#### Technical Considerations

**Existing Audience Components:**
```typescript
// apps/api/v3/audiences/models/audience-segment.model.ts
@Entity({ tableName: 'clay_admin.audience_segments' })
export class AudienceSegment {
  filterAst: ConditionalExpressionGroupWithId;  // Dynamic filter logic
  entityType: AudienceEntityType;               // 'contact' | 'company'
  signalDaysLookback: number | null;            // Time window for signals
  segmentType: AudienceSegmentType | null;      // 'STATIC' | 'DYNAMIC'
}
```

**Would Need to Build:**
- Integration between Clay Sequencer groups and Audience Segments
- "Send to segment" action type (vs. "send to table")
- Segment query rate limiting (to avoid overloading Audiences)
- Segment snapshot/versioning for campaign reporting ("who was in the segment when we started?")

---

### Option B: Direct Table References with Runtime Filters

**Concept:** Campaigns reference a specific table + view, with optional filter expressions evaluated just-in-time.

#### How It Works

1. User configures campaign to reference a table:
   ```typescript
   {
     sourceType: 'table',
     sourceTableId: 'tbl_xyz',
     sourceViewId: 'view_abc',  // Optional: specific view
     runtimeFilters: {
       // Optional Clay formula evaluated per-row
       eligibilityFormula: "{{intent_score}} > 70 AND {{stage}} != 'Customer'"
     },
     sendPacing: {
       mode: 'daily',
       limit: 50  // Send 50 leads/day max
     }
   }
   ```

2. Sequencing engine queries table at send time:
   ```typescript
   // Pseudocode
   const records = await getTableRecords({
     tableId: sourceTableId,
     viewId: sourceViewId,
     filters: evaluateFormulaFilters(runtimeFilters),
     excludeAlreadySent: true,
     limit: dailyPacingLimit
   });
   ```

3. Each send cycle re-evaluates filters against current table data

#### Pros
- ✅ Simple mental model: "sequence all rows in this table"
- ✅ No additional infrastructure required (uses existing tables)
- ✅ Works with any table type (enrichment tables, manual lists, etc.)
- ✅ View integration provides pre-built filtering/sorting
- ✅ Can leverage table's existing computed fields for filtering

#### Cons
- ❌ Less composable (filters tied to specific campaign)
- ❌ Can't share filter logic across campaigns
- ❌ Runtime formula evaluation per-row could be expensive at scale
- ❌ No built-in signal/time window support (would need custom formulas)
- ❌ Table must remain accessible (deletion breaks campaign)

#### Technical Considerations

**Would Need to Build:**
- Campaign settings schema for table references:
  ```typescript
  interface TableReferenceSource {
    type: 'table';
    tableId: string;
    viewId?: string;
    eligibilityFormula?: string;  // Clay formula string
    sendPacing?: {
      mode: 'immediate' | 'daily' | 'hourly';
      limit?: number;
    };
  }
  ```

- Just-in-time record query service:
  - Fetch records from source table
  - Evaluate eligibility formula per-row
  - Track which records already sent (dedup)
  - Respect pacing limits

- Formula evaluator for runtime filtering
- Table/view change detection (campaign breaks if source deleted)
- Permissions: ensure campaign has access to source table

---

### Option C: Hybrid Approach (Recommended)

**Concept:** Support both audience segments AND direct table references, letting users choose based on complexity.

#### Decision Matrix for Users

| Use Case | Recommended Approach | Why |
|----------|---------------------|-----|
| Simple: "Email everyone in this table" | **Table Reference** | Easiest setup, no filter needed |
| Complex: "Email high-intent contacts who haven't been contacted in 30 days" | **Audience Segment** | Reusable filters, signal support |
| Cross-table: "Email contacts from multiple sources" | **Audience Segment** | Single segment spans multiple tables |
| Temporary: "One-time campaign for event attendees" | **Table Reference** | No need to create permanent segment |

#### Pros
- ✅ Best of both worlds: simplicity AND power
- ✅ Progressive complexity: start simple, graduate to segments
- ✅ Future-proof: can add more source types later (Salesforce views, etc.)

#### Cons
- ❌ More implementation work (two code paths)
- ❌ Need clear UX to guide users to right choice

---

## 5. Customer Use Cases

### Use Case 1: Intent-Based Prospecting
**User:** Enterprise Sales Team

**Scenario:**
- Monitor 10,000 target accounts for buying signals (hiring, funding, tech stack changes)
- Want to automatically start email sequences when intent score crosses threshold
- Must stop sequences if company becomes a customer

**Current Workaround:**
```
1. Run enrichment table to calculate intent scores
2. Manually filter to high-intent companies
3. Select rows and send to campaign
4. Repeat daily to catch new high-intent companies
5. Manually remove companies that convert
```

**With Just-In-Time Sequencing:**
```
1. Create Audience Segment:
   - Intent Score > 75
   - Stage = "Prospect"
   - Has Decision Maker Email
2. Link campaign to segment
3. Campaign auto-starts sequences for newly-qualified companies
4. Campaign auto-stops when Stage changes to "Customer"
```

**Impact:** Reduces manual work from ~30min/day to zero. Catches intent signals within hours instead of days.

---

### Use Case 2: Job Change Monitoring
**User:** Sales Development Rep

**Scenario:**
- Monitor contacts for job changes using Clay signals
- When a contact moves to a new company, re-engage with congratulatory message
- Only re-engage if they're at a target account (ICP match)

**Current Workaround:**
```
1. Run daily signal check for job changes
2. Manually identify new job changes
3. Filter to target accounts
4. Send to campaign
5. Repeat daily
```

**With Just-In-Time Sequencing:**
```
1. Create Audience Segment:
   - Job Change Signal fired in last 7 days
   - New Company matches ICP criteria
   - Not in active deal
2. Link "Job Change Congratulations" campaign to segment
3. Automatically sequences new job changers daily
```

**Impact:** Enables real-time response to job changes. Increases relevance and response rates.

---

### Use Case 3: Re-Engagement Campaigns
**User:** Marketing Operations

**Scenario:**
- Re-engage leads who went cold after initial outreach
- Target leads who haven't replied but have shown recent website activity
- Exclude anyone already in active outreach

**Current Workaround:**
```
1. Export leads from previous campaign
2. Check website activity in last 30 days
3. Cross-reference with active campaigns to avoid overlap
4. Manually create new list and send to campaign
```

**With Just-In-Time Sequencing:**
```
1. Create Audience Segment:
   - Last Campaign Response > 90 days ago
   - Website Visit in last 30 days
   - Not in "Active Outreach" segment
2. Link "Re-Engagement" campaign to segment
3. Automatically adds qualified leads weekly
```

**Impact:** Automates multi-touch re-engagement strategy. Prevents overlap and double-sends.

---

### Use Case 4: Paced Outreach for Large Lists
**User:** SDR Team Lead

**Scenario:**
- Have 5,000 qualified leads from a conference
- Team capacity: can only handle 50 new conversations/day
- Want to pace outreach to match capacity

**Current Workaround:**
```
1. Manually select 50 leads daily
2. Send to campaign
3. Track who's already been sent (spreadsheet)
4. Repeat daily for 100 days
```

**With Just-In-Time Sequencing:**
```
1. Import all 5,000 leads to table
2. Configure campaign with table reference:
   - Send Pacing: 50 leads/day
   - Filter: Not already sent
3. Campaign automatically pulls 50 new leads daily
```

**Impact:** Eliminates 100 days of manual work. Ensures consistent outreach velocity.

---

### Use Case 5: Dynamic Exclusions (Customer Conversion)
**User:** Revenue Operations

**Scenario:**
- Running ongoing prospecting campaigns
- When deals close, must immediately stop outreach to avoid embarrassment
- Deal data synced from Salesforce to Clay hourly

**Current Workaround:**
```
1. Export customer list from Salesforce daily
2. Manually pause campaigns for converted leads
3. Hope no emails go out between sync and pause
```

**With Just-In-Time Sequencing:**
```
1. Create Audience Segment:
   - Stage = "Prospect" OR "Lead"
   - Exclude: Salesforce Status = "Customer"
2. Link all campaigns to segment
3. Automatic exclusion when Salesforce syncs hourly
```

**Impact:** Prevents embarrassing customer emails. Reduces RevOps manual work by 5 hours/week.

---

## 6. Technical Considerations

### Performance

**Query Load:**
- Sequencing engine would query source (table/segment) on each send cycle
- For high-volume campaigns (10k+ leads), this could be expensive
- **Mitigation:** Cache segment results for short TTL (15 min), use database indices

**Scale:**
- Audience segments already optimized for large-scale queries
- Table queries may need optimization (indexed views, materialized filters)
- **Mitigation:** Impose per-campaign query limits, use async processing

### Data Consistency

**Race Conditions:**
- Lead qualifies for segment → sequence starts → lead becomes ineligible mid-sequence
- **Mitigation:** Lock lead membership when sequence starts (snapshot mode)

**Deduplication:**
- Lead could appear in multiple segments referenced by same campaign
- **Mitigation:** Track "already sent" state per lead + campaign (existing pattern)

### Backwards Compatibility

**Migration Path:**
- Existing campaigns using bulk send continue to work
- New campaigns can opt into JIT mode
- **Recommendation:** Feature flag for gradual rollout

**Data Model Changes:**
```typescript
// Campaign table settings (new fields)
interface ClaySequencerSettings {
  // Existing fields...
  leadEmailFormula: string;

  // NEW: Just-in-time source configuration
  leadSource?: {
    mode: 'bulk' | 'jit';  // Default: 'bulk' for backwards compat

    // Option A: Audience segment
    segment?: {
      segmentId: string;
      snapshotMode?: boolean;  // Lock membership on campaign start
    };

    // Option B: Table reference
    table?: {
      tableId: string;
      viewId?: string;
      eligibilityFormula?: string;
    };

    // Pacing configuration
    sendPacing?: {
      mode: 'immediate' | 'daily' | 'hourly';
      limit?: number;  // Max leads per period
    };
  };
}
```

### Security & Permissions

**Access Control:**
- Campaign must have read access to source table/segment
- What happens if source table is deleted or made private?
- **Mitigation:** Pre-check permissions, graceful degradation (pause campaign with warning)

**Data Visibility:**
- Campaigns can't access fields user doesn't have permission to see
- **Mitigation:** Inherit permissions from table/segment owner

---

## 7. Success Metrics

### User Adoption
- % of new campaigns using JIT mode vs. bulk mode
- Target: 40% adoption within 3 months

### Efficiency Gains
- Reduction in manual campaign management tasks
- Target: 70% reduction in "re-send to campaign" actions

### Campaign Performance
- Increase in response rates (more relevant, timely outreach)
- Target: 15% increase in reply rates for JIT campaigns

### System Performance
- Query latency for segment/table lookups
- Target: <500ms p95 for eligibility checks

---

## 8. Open Questions

1. **Should campaigns support multiple sources?**
   - E.g., "Sequence leads from Segment A OR Segment B"
   - Adds complexity but increases flexibility

2. **How do users debug "why isn't this lead being sequenced"?**
   - Need visibility into filter evaluation results
   - Suggestion: "Eligibility tester" UI showing filter logic

3. **What happens to in-flight sequences when a lead becomes ineligible?**
   - Complete the current sequence? Stop immediately?
   - User-configurable setting?

4. **Should we support lookback windows?**
   - E.g., "Don't re-sequence anyone contacted in last 90 days"
   - Could use existing signal days lookback pattern

5. **How do reporting/analytics work with dynamic membership?**
   - "Campaign stats" calculated on current membership or historical?
   - Need to track membership snapshots over time

---

## 9. Next Steps

### Phase 1: Research & Validation
- [ ] User interviews with 5-10 customers who manually manage dynamic campaigns
- [ ] Prototype UI for both table and segment reference modes
- [ ] Technical spike: performance testing segment queries at scale
- [ ] Define feature flag strategy and rollout plan

### Phase 2: MVP (Option B - Table References)
**Why start here:** Simpler implementation, works with existing tables, validates core concept
- [ ] Backend: Table reference schema in campaign settings
- [ ] Backend: Just-in-time query service with deduplication
- [ ] Backend: Send pacing logic (daily/hourly limits)
- [ ] Frontend: "Reference Table" mode in campaign setup
- [ ] Testing: Load testing with 10k lead tables

### Phase 3: Full Build (Add Option A - Segments)
**After MVP validates demand**
- [ ] Backend: Audience segment integration with campaigns
- [ ] Backend: Segment snapshot/versioning for reporting
- [ ] Frontend: "Reference Segment" mode in campaign setup
- [ ] Frontend: Eligibility debugger UI
- [ ] Documentation: Migration guide from bulk → JIT mode

---

## 10. Appendix: Code References

### Current Implementation
- **Route to Campaign action:** `apps/api/v3/non-lambda-actions/domain/route-to-campaign/`
- **Manual source insertion:** `apps/api/v3/recordFlow/services/manual-source.service.ts:214-249`
- **Campaign table creation:** `apps/api/v3/tables/domain/fields/field-types/route-to-campaign/index.ts:29-255`
- **Clay Sequencer settings:** `apps/api/v3/tables/services/clay-sequencer.service.ts`

### Audience Infrastructure
- **Segment model:** `apps/api/v3/audiences/models/audience-segment.model.ts`
- **Segment queries:** `apps/api/v3/audiences/services/audiences-segments.service.ts`
- **Filter evaluation:** Audiences already supports `ConditionalExpressionGroupWithId` for complex filtering

---

**End of PRD**
