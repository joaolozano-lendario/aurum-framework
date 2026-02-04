---
type: pattern
id: PAT-20260129-001
name: "PRACTITIONER-GOLDMINE"
pattern_type: content
status: confirmed
confidence: high
observations: 3
first_observed: "2026-01-28"
last_observed: "2026-01-29"
created_at: "2026-02-03"
created_by: pattern-harvester
tags:
  - "#type/pattern"
  - "#pattern/content"
  - "#domain/source-selection"
related:
  - "[[EL-EXT-20260128-001]]"
  - "[[EL-EXT-20260129-001]]"
  - "[[EL-EXT-20260129-002]]"
---

# Pattern: PRACTITIONER-GOLDMINE

## Definition

Sources from practitioners with extended practice (6+ months intensive use) produce exceptionally dense, high-quality extractable knowledge that consistently exceeds yield estimates.

## Signal Indicators

- Author/speaker has 6+ months of intensive practice
- Content shares hard-won lessons (not theoretical)
- Includes specific examples from real usage
- Mentions failures and workarounds (tacit knowledge surfaced)
- High ratio of actionable advice to filler content

## Observation Log

| # | Date | Source | Evidence | Yield |
|---|------|--------|----------|-------|
| 1 | 2026-01-28 | Claude Code 2.10 Update Transcript | Tech reviewer with deep product knowledge | 39 artifacts (325% of estimate) |
| 2 | 2026-01-29 | Reddit practitioner (6 months intensive use) | Single user with deep practice | 15 high-quality artifacts |
| 3 | 2026-01-29 | AL Imersao Copy DIA 1 (5 experts) | Team of practitioners with years of experience | 36 artifacts (180% of estimate) |

## Root Cause Analysis

Extended practice surfaces **tacit knowledge** that practitioners cannot easily articulate in theoretical contexts. When they describe their workflow, they reveal:
1. Decision heuristics developed through repetition
2. Anti-patterns learned through failure
3. Workflow optimizations invisible in documentation
4. Mental models refined by real-world feedback

## Implication

- **For source selection:** Prioritize practitioner-authored content over theoretical/tutorial content
- **For density estimation:** Add +50% multiplier for confirmed practitioner sources
- **For extraction strategy:** Use all 4 lenses on practitioner content (high yield across all types)

## Actionability

- **Type:** routing
- **Effort:** low (adjust density estimation heuristic)
- **Impact:** high (better source prioritization, more accurate yield estimates)
- **Status:** Ready for integration into source-decoder density rubric
