---
type: checklist
title: "Quality Checklist: P3 Synthesis Phase"
version: "2.0"
phase: "P3-SYNTHESIZE"
agent: "knowledge-weaver"
tags:
  - "#type/checklist"
  - "#phase/synthesis"
---

# Quality Checklist: P3 Synthesis Phase

> Validates cross-referencing, connection formation, and emergence detection.

## Pre-Synthesis Checks

- [ ] Extraction completed (P2 done)
- [ ] G2 passed (extraction approved)
- [ ] All artifacts have complete frontmatter
- [ ] Artifacts are in correct folders

## Cross-Reference Analysis

### Vault-Wide Cross-Referencing
- [ ] Searched vault for related existing artifacts
- [ ] Used Grep for concept/keyword matching
- [ ] Checked each artifact type for connections:
  - Methodologies → Similar processes, frameworks they use
  - Frameworks → Methodologies that implement them, related models
  - Insights → Supporting/contradicting insights, source frameworks
  - Content Ideas → Related insights, frameworks to explain
  - Connections → Artifacts they bridge

### Connection Quality
- [ ] Each connection is meaningful (not superficial)
- [ ] Connection type is clear:
  - Supports/contradicts
  - Implements/uses
  - Relates to
  - Examples of
  - Complements
  - Synthesizes

### Connection Minimum
- [ ] EVERY artifact has >= 2 connections (H6: Mandatory Connection)
- [ ] Connections are bidirectional (linked both ways)
- [ ] No orphan artifacts (AP02)

## Enrichment

### Related Notes Field
- [ ] Related notes populated with wikilinks
- [ ] Links are valid (notes exist or will exist)
- [ ] Links are relevant
- [ ] Minimum 2 links per artifact

### Citations Field
- [ ] Source extraction cited
- [ ] Original source cited (if known)
- [ ] Related extractions cited (if applicable)

### Tags Enrichment
- [ ] Domain tags complete
- [ ] Type tags correct
- [ ] Confidence tags added
- [ ] Module tags added (if applicable)

## Emergence Detection

### Criteria for Emergence
- [ ] Pattern spans >= 3 artifacts from different sources
- [ ] Pattern was NOT explicit in individual artifacts
- [ ] Pattern has explanatory/predictive power
- [ ] Pattern can be expressed as new artifact

### Emergence Types Checked
- [ ] Cross-domain isomorphisms (same pattern, different domains)
- [ ] Knowledge clusters (highly connected subgraphs)
- [ ] Contradictions (competing frameworks, unresolved tensions)
- [ ] Novel combinations (unexpected connections yielding new insights)
- [ ] Meta-patterns (patterns about patterns)

### Emergence Handling
- [ ] If emergence detected:
  - Flagged for Knowledge Weaver
  - Evidence documented
  - Confidence assessed
  - New artifact drafted (if sufficient confidence)
- [ ] If no emergence:
  - Noted (this is OK)
  - Not forced (AP16)

## Gap Analysis

### Content Gaps
- [ ] Checked for missing pieces in frameworks
- [ ] Identified domains not yet covered
- [ ] Noted sparse areas in knowledge graph

### Connection Gaps
- [ ] Identified weak connections (need strengthening)
- [ ] Found bridge opportunities (should connect but don't)
- [ ] Spotted isolated clusters (need connecting)

### Gap Report
- [ ] Gaps documented in synthesis report
- [ ] Recommendations for future extraction
- [ ] Priority gaps flagged

## Synthesis Outputs

### Enriched Artifacts
- [ ] All original artifacts enriched
- [ ] Connections added
- [ ] Related notes populated
- [ ] Tags complete

### New Artifacts (if emergence)
- [ ] Emergent insight/framework created
- [ ] Confidence level honest (AP03)
- [ ] Traces back to source artifacts
- [ ] Has >= 2 connections (to source artifacts)

### Gap Report
- [ ] Created in `40-synthesis/`
- [ ] Lists content gaps
- [ ] Lists connection gaps
- [ ] Includes recommendations

## Connection Graph Validation

### Graph Integrity
- [ ] No broken wikilinks
- [ ] All references exist
- [ ] Bidirectional links maintained
- [ ] No circular-only clusters (connected to broader graph)

### Graph Density
- [ ] Average connections per artifact >= 2
- [ ] No artifacts with 0-1 connections
- [ ] High-value artifacts have many connections (expected)

## Quality Metrics

### Synthesis Quality Score
Calculate and verify:
- [ ] Connection coverage: (artifacts with >= 2 connections / total artifacts) * 100 >= 100%
- [ ] Connection density: (total connections / total artifacts) >= 2.0
- [ ] Emergence detection: (emergent artifacts / extractions) documented
- [ ] Gap coverage: All gap types checked

### Confidence Distribution
- [ ] Tracked: High / Medium / Low counts
- [ ] No artificial inflation (AP03)
- [ ] Distribution is honest reflection of source quality

## Anti-Pattern Checks

- [ ] AP02: Did NOT create orphan artifacts (all have >= 2 connections)
- [ ] AP03: Did NOT inflate confidence of emergent insights
- [ ] AP16: Did NOT force emergence when not present
- [ ] AP18: Did NOT run synthesis during extraction (separate phase)
- [ ] AP26: Did NOT create superficial connections (all are meaningful)
- [ ] AP27: Did NOT skip gap analysis

## Handoff to P4

- [ ] All artifacts enriched with connections
- [ ] Related notes populated
- [ ] Emergent artifacts created (if any)
- [ ] Gap report generated
- [ ] Ready for crystallization

---

## Connection Strength Guidance

### Strong Connection
- Direct relationship
- Explicit in content
- One implements/uses/supports the other
- Example: Methodology implements Framework

### Medium Connection
- Thematic relationship
- Overlapping concepts
- Complementary
- Example: Two insights from same domain

### Weak Connection
- Tangential relationship
- Same domain only
- Surface similarity
- Example: Both mention "marketing" but unrelated

**Note:** Even "weak" connections are valid if meaningful. Avoid superficial connections just to hit minimum.

---

## Emergence Examples

### Cross-Domain Isomorphism
"Compound interest" pattern appears in:
- Finance (money compounds)
- Learning (knowledge compounds)
- Health (habits compound)
→ Extract: Meta-framework of "Compounding Systems"

### Knowledge Cluster
Multiple artifacts about "attention management" form dense cluster:
- Framework: Attention as currency
- Methodology: Deep Work protocol
- Insight: Attention span declining
→ Recognize cluster, ensure MOC captures it

### Contradiction
Two frameworks conflict:
- Framework A: "Always plan in detail"
- Framework B: "Embrace emergence, don't over-plan"
→ Extract: Insight about planning paradox, context-dependence

### Novel Combination
Methodology from domain A + Framework from domain B:
- Spaced repetition (learning) + Content calendar (marketing)
→ Extract: Content idea for "spaced repetition in audience education"

---

*AURUM v2.0 Quality Checklist*
