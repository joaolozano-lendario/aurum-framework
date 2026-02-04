---
type: checklist
title: "Quality Checklist: P2 Extraction Phase"
version: "2.0"
phase: "P2-EXTRACT"
agent: "pattern-lens, narrative-lens, meta-lens, tactical-lens"
tags:
  - "#type/checklist"
  - "#phase/extraction"
---

# Quality Checklist: P2 Extraction Phase

> Validates artifact extraction quality across all four lenses.

## Pre-Extraction Checks

- [ ] Decode report exists and is approved (G1 passed)
- [ ] Lenses to activate are clear
- [ ] Extraction threshold is set
- [ ] Using Task tool for parallelism (AP17: never sequential)

## General Artifact Quality (All Lenses)

### Artifact Completeness
- [ ] Title is clear and descriptive
- [ ] Type is correct (methodology/framework/insight/content-idea/connection)
- [ ] Domain is assigned (or null if meta/universal)
- [ ] Confidence level is set (high/medium/low)
- [ ] Confidence is HONEST (AP03: never inflated)
- [ ] Source extraction ID is referenced
- [ ] Created date is set

### Content Quality
- [ ] Description is complete and self-contained
- [ ] No vague language ("this technique", "the method" without context)
- [ ] Actionable (can be applied/understood standalone)
- [ ] Not a duplicate of existing artifact
- [ ] Adds value to vault

### Connection Minimum
- [ ] Will have >= 2 connections after synthesis
- [ ] Related notes field populated (or will be in P3)
- [ ] Not creating orphan (AP02)

## Pattern Lens Quality Checks

**Activated when:** density >= 7 OR structural/systematic content

### Methodologies
- [ ] Is actually a methodology (process/approach/system)
- [ ] Steps or structure are clear
- [ ] Context of use is defined
- [ ] Not just a vague principle
- [ ] Applicable in specific domains
- [ ] Examples included (if available)

### Frameworks
- [ ] Is actually a framework (model/structure/schema)
- [ ] Components are defined
- [ ] Relationships between components are clear
- [ ] Mental model is coherent
- [ ] Applicable to problems
- [ ] Visual representation included (if available)

### Pattern Extraction Quality
- [ ] Patterns are structural (not just insights)
- [ ] Reusable across contexts
- [ ] Abstracted appropriately (not too specific, not too vague)

## Narrative Lens Quality Checks

**Activated when:** density >= 5 OR story-driven/case-study content

### Insights
- [ ] Is actually an insight (non-obvious realization)
- [ ] Not just a fact or definition
- [ ] Context is provided
- [ ] Implications are clear or can be inferred
- [ ] Novel or counterintuitive
- [ ] Supported by evidence/reasoning

### Content Ideas
- [ ] Is actually a content idea (not an insight about content)
- [ ] Format is specified (blog/video/tweet/course/etc)
- [ ] Target audience is clear or implied
- [ ] Value proposition is evident
- [ ] Actionable (can be created)
- [ ] Not a vague "write about X" (specific angle included)

### Narrative Extraction Quality
- [ ] Stories are preserved with context
- [ ] Quotes attributed correctly
- [ ] Examples tied to insights
- [ ] Human element captured (not stripped away)

## Meta Lens Quality Checks

**Activated when:** content is about thinking/learning/systems

### Meta-Insights
- [ ] Is actually meta (about the doing, not the thing itself)
- [ ] Applies across domains
- [ ] About process, cognition, or systems
- [ ] Not domain-specific (unless explicitly domain-meta)

### Meta-Frameworks
- [ ] Models thought/learning/systems
- [ ] Universal or widely applicable
- [ ] Not just a restatement of object-level framework

### Meta Extraction Quality
- [ ] Correctly identified as meta vs. object-level
- [ ] Cross-domain applicability noted
- [ ] Level of abstraction appropriate

## Tactical Lens Quality Checks

**Activated when:** density >= 4 OR concrete how-to content

### Tactical Insights
- [ ] Immediately actionable
- [ ] Concrete (not abstract)
- [ ] Specific steps or actions clear
- [ ] Context for application provided

### Tactical Methodologies
- [ ] Step-by-step process defined
- [ ] Practical and implementable
- [ ] Tools/resources mentioned (if needed)
- [ ] Not overly abstract

### Tactical Extraction Quality
- [ ] Tactical vs. strategic correctly classified
- [ ] Actionability preserved
- [ ] Not inflated to strategic when it's just tactical

## Cross-Lens Validation

- [ ] No duplicate artifacts across lenses (same content, different lens)
- [ ] Complementary, not overlapping
- [ ] Each artifact has clear lens ownership
- [ ] Types correctly assigned (methodology from Pattern, insight from Narrative, etc.)

## Extraction Threshold Met

- [ ] Total artifacts >= threshold (from decode plan)
- [ ] If below threshold:
  - Confidence in all is high → May still pass
  - Source was genuinely sparse → Acceptable
  - Lenses missed content → FAIL, re-extract

## Quality Gate G2 Preparation

### Auto-Pass Criteria
- [ ] Total artifacts >= 5
- [ ] All have confidence level
- [ ] No obvious errors
- [ ] Ready for synthesis

### Ask User Criteria
- [ ] Total artifacts 3-4 (borderline)
- [ ] Some low confidence
- [ ] Source was dense but extraction seems light

### Fail Criteria
- [ ] Total artifacts < 3
- [ ] Multiple missing confidence levels
- [ ] Obvious quality issues

## Anti-Pattern Checks

- [ ] AP01: Did NOT skip any quality checks
- [ ] AP02: Did NOT create artifacts that will be orphans
- [ ] AP03: Did NOT inflate confidence levels
- [ ] AP17: Did NOT extract sequentially (used Task tool)
- [ ] AP24: Did NOT extract beyond lens scope
- [ ] AP25: Did NOT create vague/unusable artifacts

## Handoff to P3

- [ ] All artifacts created in `30-refined/{type}/`
- [ ] Filenames match convention: `{type}-{slug}-{seq}.md`
- [ ] Frontmatter is complete
- [ ] Content is self-contained
- [ ] Ready for synthesis

---

## Confidence Level Guidance

### High Confidence
- Explicit in source
- Clear and unambiguous
- Directly stated or strongly implied
- Evidence provided
- Expert authority evident

### Medium Confidence
- Inferred from context
- Reasonable interpretation
- Some ambiguity
- Derived from synthesis of points
- Plausible but not certain

### Low Confidence
- Speculative extraction
- Weak evidence
- Multiple interpretations possible
- Edge of what source supports
- Tag for review

---

*AURUM v2.0 Quality Checklist*
