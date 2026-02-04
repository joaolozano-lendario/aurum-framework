---
type: sop
title: "SOP: Cross-Vault Synthesis"
version: "2.0"
tags:
  - "#type/sop"
  - "#module/synthesis"
---

# SOP: Cross-Vault Synthesis

## Purpose
Standard procedure for synthesizing knowledge across the entire vault to detect emergence and cross-domain connections.

## Trigger
- User runs `/AURUM:tasks:synthesize`
- Manual synthesis request
- Post-extraction (if emergence detected)
- Scheduled: After N extractions

## Pre-Conditions
- [ ] STATE.yaml read
- [ ] Vault has minimum artifacts (>= 10)
- [ ] Scope defined (full vault OR specific domain/date range)

## Procedure

### Step 1: Scope Definition
**Agent:** Knowledge Weaver
**Action:** Define synthesis scope
**Options:**
- Full vault (all artifacts)
- Specific domain(s)
- Date range
- Artifact type(s)
- Minimum confidence level

**Output:** Scope parameters

### Step 2: Artifact Collection
**Agent:** Knowledge Weaver (uses Glob)
**Action:** Collect all in-scope artifacts
**Process:**
1. Glob artifacts by type
2. Filter by scope parameters
3. Load frontmatter + content
4. Build artifact index

**Output:** Artifact collection

### Step 3: Cross-Reference Analysis
**Agent:** Knowledge Weaver
**Action:** Analyze relationships between artifacts
**Analysis:**
1. **Explicit connections**
   - Follow wikilinks
   - Map related_notes
   - Track citations
2. **Implicit connections**
   - Shared domains
   - Overlapping tags
   - Similar concepts
   - Complementary insights
3. **Temporal patterns**
   - Evolution of ideas
   - Recurring themes
   - Knowledge gaps over time

**Output:** Connection graph

### Step 4: Emergence Detection
**Agent:** Knowledge Weaver
**Action:** Detect emergent patterns
**Look for:**
1. **Cross-domain isomorphisms**
   - Same pattern in different domains
   - Universal principles
   - Transferable frameworks
2. **Knowledge clusters**
   - Highly connected subgraphs
   - Thematic groupings
   - Conceptual families
3. **Gap patterns**
   - Missing links
   - Incomplete frameworks
   - Unexplored connections
4. **Contradictions**
   - Conflicting insights
   - Competing frameworks
   - Unresolved tensions
5. **Novel combinations**
   - Unexpected connections
   - Synthesis opportunities
   - New frameworks

**Output:** Emergence report

### Step 5: Gap Analysis
**Agent:** Knowledge Weaver
**Action:** Identify systematic gaps
**Analysis:**
1. **Content gaps**
   - Missing domains
   - Underrepresented topics
   - Sparse areas
2. **Connection gaps**
   - Orphaned artifacts
   - Isolated clusters
   - Bridge opportunities
3. **Quality gaps**
   - Low-confidence artifacts
   - Incomplete frameworks
   - Unvalidated insights

**Output:** Gap report

### Step 6: Synthesis Artifacts
**Agent:** Knowledge Weaver
**Action:** Create synthesis outputs
**Artifacts:**
1. **Cross-Domain Insight** (if emergence detected)
   - Type: insight
   - Confidence: based on evidence
   - Connects: multiple source artifacts
2. **Meta-Framework** (if pattern significant)
   - Type: framework
   - Domain: meta (or multi-domain)
   - Synthesizes: multiple frameworks
3. **Gap Report**
   - Type: gap-report
   - Recommendations for future extraction

**Output:** New artifacts in vault

### Step 7: MOC Update
**Agent:** Knowledge Weaver
**Action:** Update Maps of Content
**Updates:**
- Add new synthesis artifacts
- Update connection counts
- Highlight emergent clusters
- Flag gaps

### Step 8: Quality Gate S1
**Decision:** Is synthesis meaningful?
- emergence detected AND artifacts created → AUTO PASS
- connections strengthened (even without emergence) → PASS
- no meaningful patterns → PASS (still log)

### Step 9: Deliver Synthesis Report
**Agent:** Knowledge Weaver
**Action:** Generate human-readable report
**Output:** `40-synthesis/synthesis-{date}-{seq}.md`
**Sections:**
- Scope summary
- Emergence detected
- Key connections
- Gaps identified
- Recommendations
- Artifacts created

### Step 10: Log & Reflect
**Agent:** Log Chronicler + Reflexion Engine
**Action:** Log synthesis operation
**Outputs:**
- Operation log
- Learning (if synthesis revealed system behavior)

## Post-Conditions
- [ ] Synthesis completed
- [ ] Emergence detected (if exists)
- [ ] New artifacts created (if emergence)
- [ ] Gap report generated
- [ ] MOCs updated
- [ ] Report delivered
- [ ] Operation logged

## Synthesis Modes

| Mode | Scope | Purpose |
|------|-------|---------|
| Full Vault | All artifacts | Quarterly deep dive |
| Domain-Specific | Single domain | Domain mastery |
| Recent | Last N extractions | Track evolution |
| Cross-Domain | 2+ domains | Find isomorphisms |
| Gap-Focused | Low-connection areas | Fill holes |

## Emergence Criteria

For emergence to be "detected" (not just suspected):
- Must connect >= 3 artifacts from different sources
- Must reveal pattern not explicit in individual artifacts
- Must have confidence level (based on evidence strength)
- Must be expressible as new artifact (insight/framework/methodology)

## Anti-Patterns to Watch
- AP16: Never force emergence (if not there, say so)
- AP02: Never create orphan synthesis artifacts
- AP03: Never inflate confidence of emergent insights
- AP18: Never synthesize during extraction (separate phase)

## Output Artifacts

| Type | When Created | Example |
|------|-------------|---------|
| Cross-Domain Insight | Isomorphism detected | "Pattern X appears in domains A, B, C" |
| Meta-Framework | Multiple frameworks synthesize | "Unified model of Y across contexts" |
| Gap Report | Always | "Missing: Z domain coverage" |
| Connection Cluster | High-density subgraph | "Knowledge cluster: Topic Q" |

---
*AURUM v2.0 SOP*
