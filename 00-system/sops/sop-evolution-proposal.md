---
type: sop
title: "SOP: Evolution Proposal Management"
version: "2.0"
tags:
  - "#type/sop"
  - "#module/evolution"
---

# SOP: Evolution Proposal Management

## Purpose
Standard procedure for creating, reviewing, and implementing system evolution proposals.

## Trigger
- Actionable learning captured (from meta-learning)
- User requests system enhancement
- Critical issue detected
- Recurring pattern identified

## Pre-Conditions
- [ ] STATE.yaml read
- [ ] Source learning(s) exist (if from meta-learning)
- [ ] Evidence gathered
- [ ] Change is traceable to need

## Procedure

### Step 1: Gather Evidence
**Agent:** Evolution Architect
**Action:** Collect supporting evidence
**Sources:**
- Learning record(s)
- Operation logs
- Extraction notes
- User feedback
- Vault statistics
- Gate failure history

**Output:** Evidence package

### Step 2: Analyze Impact
**Agent:** Evolution Architect
**Action:** Assess change impact
**Analysis:**
1. **What breaks?**
   - Affected agents
   - Affected files
   - Affected workflows
   - Breaking changes?
2. **What improves?**
   - Quality metrics
   - Efficiency gains
   - User experience
   - Principle alignment
3. **What risks?**
   - Implementation complexity
   - Rollback difficulty
   - User disruption

**Output:** Impact analysis

### Step 3: Generate PRD
**Agent:** Evolution Architect
**Action:** Create evolution proposal document
**Output:** `50-logs/evolutions/EVO-{date}-{seq}.md`
**Sections:**
- Context (why needed)
- Problem (what's wrong)
- Proposal (what to change)
- Impact analysis (what's affected)
- Implementation steps (how to do it)
- Success criteria (how to verify)
- Rollback plan (how to undo)
- Traceability (evidence links)
- Approval checklist

### Step 4: Principle Validation
**Agent:** Evolution Architect
**Action:** Validate against 10 Hermetic Principles
**Checklist:**
- [ ] H1: Perception Before Judgment (preserves)
- [ ] H2: Parallelism-First (preserves)
- [ ] H3: Quality Gates Inviolable (preserves)
- [ ] H4: Total Traceability (preserves)
- [ ] H5: Atomic Modularity (preserves)
- [ ] H6: Mandatory Connection (preserves)
- [ ] H7: Honest Confidence (preserves)
- [ ] H8: Graceful Degradation (preserves)
- [ ] H9: Continuous Reflection (preserves)
- [ ] H10: Traceable Evolution (preserves)

**Decision:**
- All preserved → PROCEED
- Any violated → REJECT (document why, END)

### Step 5: Priority Assignment
**Agent:** Evolution Architect
**Action:** Set priority level
**Criteria:**

| Priority | When | Examples |
|----------|------|----------|
| critical | System broken or principle violated | Pipeline fails, data loss risk |
| high | Significant quality/efficiency impact | Gate failure rate high |
| medium | Incremental improvement | Template enhancement |
| low | Nice-to-have | UI polish |

### Step 6: Quality Gate E1
**Decision:** Present to user for approval
**Always ASK USER** (present PRD, show impact, get explicit approval)
**Options:**
- Approve → PROCEED to Step 7
- Revise → Return to Step 3
- Reject → Archive proposal, END

### Step 7: Implementation
**Agent:** Evolution Architect
**Action:** Execute implementation steps
**Process:**
1. Backup affected files
2. Apply changes sequentially
3. Verify each step
4. Document what changed
5. Update STATE.yaml

**Output:** Implementation log

### Step 8: Verification
**Agent:** Evolution Architect
**Action:** Verify success criteria
**Checks:**
- Success criteria met?
- No regressions?
- Principles still intact?
- Documentation updated?

**Decision:**
- Success → PROCEED
- Failure → Execute rollback, return to Step 3

### Step 9: Rollback Plan Test
**Agent:** Evolution Architect
**Action:** Verify rollback plan is viable
**Note:** Don't actually rollback (just verify it's possible)

### Step 10: Update Proposal Status
**Agent:** Evolution Architect
**Action:** Mark proposal as completed
**Fields:**
- status → "completed"
- approved_date → {date}
- completed_date → {date}

### Step 11: Log & Reflect
**Agent:** Log Chronicler + Reflexion Engine
**Action:** Log evolution operation
**Outputs:**
- Operation log
- Optional: Learning about the evolution process itself

## Post-Conditions
- [ ] Evolution proposal created (or updated)
- [ ] Principles validated
- [ ] User approval obtained (if implementing)
- [ ] Changes applied (if approved)
- [ ] Success verified (if implemented)
- [ ] Rollback plan confirmed
- [ ] STATE.yaml updated
- [ ] Operation logged

## Status Lifecycle

```
draft → proposed → [approved/rejected]
                         ↓
                   implementing → [completed/failed]
                                       ↓
                                  (if failed: revise OR archive)
```

## Anti-Patterns to Watch
- AP11: Never implement without user approval
- AP12: Never skip rollback plan
- AP13: Never violate principles for convenience
- AP14: Never lose traceability to source learnings
- AP15: Never apply breaking changes without warning

## Evolution Types

| Type | Impact Area | Examples |
|------|------------|----------|
| agent | Agent behavior | Prompt changes, new capabilities |
| workflow | Pipeline flow | Phase reordering, gate logic |
| knowledge | Knowledge base | New domain patterns, examples |
| template | Templates | New fields, structure changes |
| taxonomy | Tags/structure | New categories, hierarchy |
| pipeline | Architecture | New phases, parallelism |
| vault-structure | Folder layout | New directories, organization |

---
*AURUM v2.0 SOP*
