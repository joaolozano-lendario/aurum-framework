---
type: sop
title: "SOP: Meta-Learning & Reflection"
version: "2.0"
tags:
  - "#type/sop"
  - "#module/meta-learning"
---

# SOP: Meta-Learning & Reflection

## Purpose
Standard procedure for capturing operational learnings and evolving the system.

## Trigger
- Automatic: After every extraction (P5.5)
- Manual: User runs `/AURUM:tasks:reflect`
- Scheduled: Weekly vault health review
- Event-driven: After errors or exceptional results

## Pre-Conditions
- [ ] STATE.yaml read
- [ ] Operation log exists (if post-extraction)
- [ ] Scope defined (what to reflect on)

## Procedure

### Step 1: Data Collection
**Agent:** Reflexion Engine
**Action:** Gather reflection data
**Sources:**
- Latest operation log (if post-extraction)
- Extraction quality metrics
- Gate pass/fail history
- User feedback
- Vault statistics
- Previous learnings

**Output:** Data snapshot

### Step 2: Reflection Analysis
**Agent:** Reflexion Engine
**Action:** Analyze operation for learnings
**Questions to answer:**
1. **What worked well?**
   - High-quality extractions
   - Efficient gate passage
   - Good connection formation
   - Unexpected emergence
2. **What didn't work?**
   - Low-quality outputs
   - Gate failures
   - Missing connections
   - Errors or warnings
3. **What patterns emerge?**
   - Recurring issues
   - Content type performance
   - Domain-specific behaviors
   - Lens effectiveness
4. **What gaps exist?**
   - Missing domains
   - Sparse connections
   - Underutilized lenses
5. **What could improve?**
   - Process optimizations
   - Template enhancements
   - Agent calibrations
   - Gate thresholds

### Step 3: Learning Capture
**Agent:** Reflexion Engine
**Action:** Create learning record
**Output:** `50-logs/learnings/LRN-{date}-{seq}.md`
**Fields:**
- Observation (what happened)
- Analysis (why it happened)
- Pattern (recurring or isolated?)
- Implications (impact on system)
- Recommended action (if actionable)
- Evidence (links to source data)

### Step 4: Learning Classification
**Agent:** Reflexion Engine
**Action:** Classify learning type
**Types:**
- **extraction-quality** - About output quality
- **content-pattern** - About input characteristics
- **gap-detection** - About missing knowledge
- **pipeline-efficiency** - About process performance
- **connection-emergence** - About knowledge graph
- **system-behavior** - About agent/workflow behavior

### Step 5: Actionability Assessment
**Agent:** Reflexion Engine
**Action:** Determine if actionable
**Criteria:**
- Does it suggest a specific change?
- Would the change improve the system?
- Is it implementable?
- Does it align with principles?

**Decision:**
- actionable=true → Proceed to Step 6
- actionable=false → Archive learning, END

### Step 6: Evolution Proposal (if actionable)
**Agent:** Evolution Architect
**Action:** Create evolution proposal
**Output:** `50-logs/evolutions/EVO-{date}-{seq}.md`
**See:** SOP-evolution-proposal.md

### Step 7: Log Reflection
**Agent:** Log Chronicler
**Action:** Log reflection operation
**Output:** `50-logs/operations/OP-{date}-{seq}.md`

### Step 8: Update Vault Health
**Agent:** Log Chronicler
**Action:** Update running vault statistics
**Metrics:**
- Total learnings captured
- Actionable learnings
- Evolution proposals created
- Learnings applied

## Post-Conditions
- [ ] Learning captured (if exists)
- [ ] Learning classified
- [ ] Evolution proposal created (if actionable)
- [ ] Operation logged
- [ ] Vault health updated

## Learning Quality Checklist
- [ ] Observation is specific and factual
- [ ] Analysis explains the observation
- [ ] Pattern status is clear
- [ ] Implications are stated
- [ ] Recommendation is clear (if actionable)
- [ ] Evidence is linked
- [ ] Type is correct
- [ ] Confidence is honest

## Anti-Patterns to Watch
- AP07: Never capture vague learnings
- AP08: Never skip reflection after extraction
- AP09: Never inflate actionability
- AP10: Never create evolution proposals without evidence

## Reflection Triggers

| Trigger | Frequency | Scope |
|---------|-----------|-------|
| Post-extraction | Every extraction | Single operation |
| Manual | On demand | User-defined |
| Weekly review | Every 7 days | Full vault |
| Error event | On error | Failed operation |
| Exceptional result | Ad-hoc | Notable operation |

---
*AURUM v2.0 SOP*
