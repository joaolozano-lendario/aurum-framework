---
type: pattern
id: PAT-20260129-004
name: "ACADEMIC-HIGH-YIELD"
pattern_type: system
status: confirmed
confidence: high
observations: 2
first_observed: "2026-01-29"
last_observed: "2026-01-29"
created_at: "2026-02-03"
created_by: pattern-harvester
tags:
  - "#type/pattern"
  - "#pattern/system"
  - "#domain/extraction"
related:
  - "[[EL-EXT-20260129-002]]"
---

# Pattern: ACADEMIC-HIGH-YIELD

## Definition

Academic framework papers (survey papers, architectural papers, taxonomy papers) produce consistently high yield with high confidence. Their structured nature maps directly to AURUM's extraction lenses, making them ideal extraction sources.

## Signal Indicators

- Paper proposes or surveys frameworks/architectures
- Contains taxonomy or classification
- Includes formal definitions and properties
- References multiple prior works (synthesis)
- Structured sections map to extraction lenses

## Observation Log

| #   | Date       | Source                         | Evidence                                        | Yield                                                      |
| --- | ---------- | ------------------------------ | ----------------------------------------------- | ---------------------------------------------------------- |
| 1   | 2026-01-29 | CoALA Paper (arXiv 2309.02427) | 15 artifacts, density 9/10, all high confidence | MTH-008..010, FWK-009..011, INS-018..022, CTI-015..018     |
| 2   | 2026-01-29 | CoALA Extended Analysis        | TRANSFER mode applied successfully              | FWK-20260129-010-TRANSFORMED, INS-20260129-018-TRANSFORMED |

## Root Cause Analysis

Academic framework papers are structurally aligned with AURUM's extraction model:
1. **Methodology lens:** Papers describe processes and algorithms explicitly
2. **Framework lens:** Papers propose models and taxonomies as primary contribution
3. **Insight lens:** Papers state principles and properties formally
4. **Content lens:** Papers provide examples, comparisons, and future directions

The formal rigor reduces extraction ambiguity and increases confidence.

## Implication

- **For source selection:** Academic framework papers are premium extraction targets (density 8-10)
- **For density estimation:** Auto-assign density >= 8 for survey/framework papers
- **For quality:** Expect high confidence on all artifacts (formal definitions = verifiable)

## Actionability

- **Type:** routing
- **Effort:** low (add source-type heuristic to source-decoder)
- **Impact:** high (reliable high-yield source identification)
- **Status:** Ready for integration - suggest adding "academic_framework" to input classification types
