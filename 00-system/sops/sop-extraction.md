---
type: sop
title: "SOP: Knowledge Extraction Pipeline"
version: "2.0"
tags:
  - "#type/sop"
  - "#module/extraction"
---

# SOP: Knowledge Extraction Pipeline

## Purpose
Standard procedure for processing raw input through the AURUM extraction pipeline.

## Trigger
User runs `/AURUM:tasks:refine` or provides raw content.

## Pre-Conditions
- [ ] STATE.yaml read
- [ ] Vault structure exists
- [ ] Extraction log checked for duplicates

## Procedure

### Step 1: Intake (P0)
**Agent:** Source Decoder
**Action:** Normalize input to standard markdown
**Output:** `20-processing/{slug}/normalized.md`
**Checklist:**
- [ ] Format detected correctly
- [ ] Noise filtered
- [ ] Metadata extracted
- [ ] Density calculated
- [ ] Segments created

### Step 2: Quality Gate G0
**Decision:** Is source processable?
- density >= 5 AND not duplicate → AUTO PASS
- density 3-4 OR uncertain → ASK USER
- density < 3 → FAIL (ask user)

### Step 3: Decode (P1)
**Agent:** Refinery Maestro
**Action:** Classify content, create routing plan
**Output:** `20-processing/{slug}/decode-report.md`

### Step 4: Quality Gate G1
**Decision:** Is routing plan correct?
- ALWAYS ask user (present: type, density, lenses, threshold)

### Step 5: Extract (P2)
**Agent:** 4 Lens agents IN PARALLEL (Task tool)
**Action:** Each lens extracts typed artifacts
**Output:** Artifacts in `30-refined/{type}/`
**CRITICAL:** Must use Task tool for parallelism (AP17)

### Step 6: Quality Gate G2
**Decision:** Is extraction quality sufficient?
- total >= 5 AND all have confidence → AUTO PASS
- total 3-4 → ASK USER
- total < 3 → FAIL

### Step 7: Synthesize (P3)
**Agent:** Knowledge Weaver
**Action:** Cross-reference, connect, detect emergence
**Output:** Enriched artifacts + connections + gap report

### Step 8: Crystallize (P4)
**Agent:** Vault Engineer
**Action:** Apply templates, frontmatter, tags, links, MOCs

### Step 9: Quality Gate G3
**Decision:** Are vault outputs correct?
- Auto-check: frontmatter, links, tags, folders, naming

### Step 10: Normalize (P4.5) - NEW v2.0
**Agent:** Normalizer
**Action:** Post-crystallization compliance check
**Output:** Compliance report

### Step 11: Deliver (P5)
**Agent:** Refinery Maestro
**Action:** Yield report, suggestions, STATE update

### Step 12: Log & Reflect (P5.5) - NEW v2.0
**Agent:** Log Chronicler + Reflexion Engine
**Action:** Log operation, capture learnings

## Post-Conditions
- [ ] Artifacts in vault with full frontmatter
- [ ] MOCs updated
- [ ] Extraction log updated
- [ ] Operation logged
- [ ] Learning captured
- [ ] STATE.yaml updated

## Anti-Patterns to Watch
- AP01: Never skip gates
- AP02: Never create orphans (min 2 connections)
- AP03: Never inflate confidence
- AP17: Never extract sequentially

---
*AURUM v2.0 SOP*
