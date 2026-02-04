---
type: pattern
id: PAT-20260129-002
name: "MULTI-LENS-SYNERGY"
pattern_type: system
status: confirmed
confidence: high
observations: 3
first_observed: "2026-01-28"
last_observed: "2026-01-29"
created_at: "2026-02-03"
created_by: pattern-harvester
tags:
  - "#type/pattern"
  - "#pattern/system"
  - "#domain/extraction"
related:
  - "[[EL-EXT-20260128-001]]"
  - "[[EL-EXT-20260129-001]]"
  - "[[EL-EXT-20260129-002]]"
---

# Pattern: MULTI-LENS-SYNERGY

## Definition

Running 3+ extraction lenses on the same source creates an interconnected knowledge graph where artifacts from different lenses cross-reference each other, producing emergent value beyond the sum of individual lens outputs.

## Signal Indicators

- Same concept appears in different artifact types (methodology + framework + insight)
- Wiki-links naturally form between artifacts from different lenses
- Connection density increases non-linearly with lens count
- Knowledge-weaver finds structural connections that individual lenses miss

## Observation Log

| # | Date | Source | Evidence | Cross-links |
|---|------|--------|----------|-------------|
| 1 | 2026-01-28 | Claude Code 2.10 Transcript | 3 lenses created interconnected graph | 12+ cross-references |
| 2 | 2026-01-29 | Reddit practitioner post | 3 sequential lenses created tight cluster | 8+ cross-references |
| 3 | 2026-01-29 | AL Imersao Copy DIA 1 | 4 parallel lenses - extensive cross-linking | FWK↔INS↔CTI chains |

## Evidence Detail

From EXT-20260129-002:
- FWK-20260129-008 (5/95 Rule) ↔ INS-20260129-008 ↔ CTI-20260129-006
- MTH-20260129-007 (Skate-to-Car) ↔ FWK-20260129-006 ↔ INS-20260129-012

## Root Cause Analysis

Different lenses extract different **facets** of the same underlying knowledge:
1. Methodology lens captures the "how" (process)
2. Framework lens captures the "what" (structure)
3. Insight lens captures the "why" (principle)
4. Content lens captures the "so what" (application)

When combined, they form a **complete understanding** of a concept that no single lens achieves alone.

## Implication

- **For pipeline design:** Always prefer parallel multi-lens over single-lens extraction
- **For knowledge-weaver:** Prioritize cross-lens connections in P3 synthesis
- **For quality gates:** Evaluate connection density as quality metric, not just artifact count

## Actionability

- **Type:** workflow
- **Effort:** low (already default behavior in P2)
- **Impact:** high (validates current parallel architecture)
- **Status:** Confirms that AP17 (sequential_extraction) is correctly flagged as anti-pattern
