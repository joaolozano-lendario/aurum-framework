---
type: checklist
title: "Quality Checklist: P0 Intake Phase"
version: "2.0"
phase: "P0-INTAKE"
agent: "source-decoder"
tags:
  - "#type/checklist"
  - "#phase/intake"
---

# Quality Checklist: P0 Intake Phase

> Validates source normalization before extraction pipeline begins.

## Pre-Flight Checks

- [ ] STATE.yaml has been read
- [ ] Vault structure exists (folders created)
- [ ] No duplicate extraction in progress

## Format Detection

- [ ] Input format correctly identified
  - `transcript` - Conversation/interview/podcast
  - `article` - Blog post/essay/written content
  - `video` - Video transcript/presentation
  - `social` - Twitter thread/LinkedIn post
  - `book` - Book excerpt/chapter
  - `podcast` - Podcast transcript
  - `conversation` - Direct conversation/chat
  - `academic` - Research paper/academic content

- [ ] Format-specific parsing applied correctly
- [ ] Source metadata extracted (author, date, title, URL if applicable)

## Noise Filtering

- [ ] Ads removed (if article/web content)
- [ ] Navigation elements removed
- [ ] Footer/header boilerplate removed
- [ ] Duplicate sections removed
- [ ] Irrelevant tangents flagged (not removed)
- [ ] Transcript artifacts cleaned (if video/podcast)
  - Speaker labels normalized
  - Timing markers handled
  - Filler words noted (not removed)

## Content Normalization

- [ ] Output is valid markdown
- [ ] Sections properly headered (H1-H6)
- [ ] Lists formatted correctly
- [ ] Code blocks preserved (if present)
- [ ] Links preserved in markdown format
- [ ] Images referenced (not embedded)
- [ ] Tables formatted (if present)

## Metadata Extraction

- [ ] Source name captured
- [ ] Source type assigned
- [ ] Author identified (if available)
- [ ] Date identified (if available)
- [ ] URL preserved (if web source)
- [ ] Context noted (where found, why relevant)

## Density Calculation

- [ ] Word count calculated
- [ ] Actionable insight density estimated (0-10)
  - 0-2: Fluff, no actionable insights
  - 3-4: Low density, some value
  - 5-6: Medium density, worth extracting
  - 7-8: High density, rich content
  - 9-10: Extreme density, every paragraph valuable

- [ ] Density score is HONEST (not inflated)
- [ ] Justification for score documented

## Segmentation

- [ ] Content broken into logical segments
  - Introduction/context
  - Main sections
  - Conclusion/summary
- [ ] Each segment labeled with topic
- [ ] Segment boundaries make sense
- [ ] No segments too large (>2000 words)
- [ ] No segments too small (<100 words, unless quote)

## Output File

- [ ] Saved to `20-processing/{slug}/normalized.md`
- [ ] Slug is URL-safe (lowercase, hyphens, no spaces)
- [ ] Frontmatter included with:
  - type: normalized-source
  - source_name
  - source_type
  - density_score
  - word_count
  - extraction_id
  - normalized_date

## Duplicate Detection

- [ ] Checked against extraction log
- [ ] If duplicate source:
  - Same URL → Flag as duplicate
  - Same title + author → Check content similarity
  - Different version → Note and proceed

## Quality Gate G0 Preparation

- [ ] Density score >= 3 (if < 3, flag for user decision)
- [ ] Source is not duplicate (if duplicate, flag for user)
- [ ] Format is processable (if unrecognized, flag for user)
- [ ] Output is valid markdown (if malformed, flag for user)

## Anti-Pattern Checks

- [ ] AP20: Did NOT remove valuable context as "noise"
- [ ] AP21: Did NOT inflate density score
- [ ] AP22: Did NOT skip format detection
- [ ] AP23: Did NOT create malformed markdown

## Handoff to P1

- [ ] Normalized file exists and is readable
- [ ] Density score is calculated
- [ ] Metadata is complete
- [ ] Ready for decode phase

---

## Scoring Guidance

### Density 9-10: Extreme Density
- Multiple actionable insights per paragraph
- Novel frameworks or methodologies
- Deep expertise evident
- Little to no fluff
- Examples: Academic papers, expert interviews, dense books

### Density 7-8: High Density
- Clear actionable insights throughout
- Structured knowledge
- Expert-level content
- Some supporting context
- Examples: Quality blog posts, professional talks

### Density 5-6: Medium Density
- Several actionable insights
- Mixed with stories/examples
- Valuable but not dense
- Examples: Good articles, podcast episodes

### Density 3-4: Low Density
- A few useful points
- Mostly contextual or narrative
- Some extraction value
- Examples: Casual conversations, light articles

### Density 0-2: Fluff
- No actionable insights
- Pure entertainment or filler
- Not worth extracting
- Examples: Clickbait, shallow content

---

*AURUM v2.0 Quality Checklist*
