---
type: checklist
title: "Quality Checklist: P4 Crystallization Phase"
version: "2.0"
phase: "P4-CRYSTALLIZE"
agent: "vault-engineer"
tags:
  - "#type/checklist"
  - "#phase/crystallization"
---

# Quality Checklist: P4 Crystallization Phase

> Validates vault compliance: templates, frontmatter, tags, links, MOCs.

## Pre-Crystallization Checks

- [ ] Synthesis completed (P3 done)
- [ ] All artifacts enriched with connections
- [ ] Gap report generated
- [ ] Ready to finalize vault outputs

## Template Application

### Template Selection
- [ ] Correct template used for each artifact type:
  - `tpl-methodology.md` for methodologies
  - `tpl-framework.md` for frameworks
  - `tpl-insight.md` for insights
  - `tpl-content-idea.md` for content ideas
  - `tpl-connection.md` for connections (if explicit)

### Template Completeness
- [ ] All required fields filled
- [ ] No `{{placeholder}}` text remaining
- [ ] Optional fields filled or removed (not left as empty placeholders)
- [ ] Template structure preserved

## Frontmatter Validation

### Required Fields (All Artifacts)
- [ ] `type` - Correct artifact type
- [ ] `id` - Format: `{TYPE}-{YYYYMMDD}-{seq}` (e.g., MTH-20260127-001)
- [ ] `title` - Clear, descriptive
- [ ] `domain` - Valid domain or null
- [ ] `confidence` - high|medium|low
- [ ] `extraction_id` - Links to source extraction
- [ ] `created_date` - YYYY-MM-DD format
- [ ] `tags` - Array of valid tags
- [ ] `related_notes` - Array of wikilinks (>= 2)

### Type-Specific Fields

**Methodologies:**
- [ ] `process_type` - defined
- [ ] `application_context` - defined

**Frameworks:**
- [ ] `framework_type` - defined
- [ ] `components` - listed

**Insights:**
- [ ] `insight_type` - defined
- [ ] `evidence_strength` - defined

**Content Ideas:**
- [ ] `format` - defined
- [ ] `target_audience` - defined
- [ ] `value_proposition` - defined

### YAML Validity
- [ ] Valid YAML syntax (no parse errors)
- [ ] Proper indentation (2 spaces)
- [ ] Strings quoted when needed (contains special chars)
- [ ] Arrays formatted correctly
- [ ] Booleans are true/false (not yes/no)

## Tag Compliance

### Tag Taxonomy
- [ ] All tags follow taxonomy (see knowledge/taxonomy.yaml)
- [ ] Type tags present: `#type/{type}`
- [ ] Domain tags present: `#domain/{domain}` (if applicable)
- [ ] Confidence tags present: `#confidence/{level}`
- [ ] Module tags present: `#module/{module}` (if applicable)
- [ ] No custom tags without taxonomy entry

### Tag Format
- [ ] Lowercase
- [ ] Hyphenated (not underscores)
- [ ] Namespaced (category/value)
- [ ] No spaces
- [ ] No special characters

## Link Validation

### Wikilink Format
- [ ] All internal links use `[[wikilink]]` format
- [ ] External links use `[text](url)` format
- [ ] No broken wikilinks
- [ ] No relative file paths

### Link Targets
- [ ] All wikilinked notes exist (or will exist in this extraction)
- [ ] Links are bidirectional (both artifacts link to each other)
- [ ] Link text is clear (not just "see this")

### Connection Minimum
- [ ] Every artifact has >= 2 wikilinks in `related_notes`
- [ ] Links are to different artifacts (not duplicate)
- [ ] Links are meaningful (not superficial)

## Folder Structure

### Correct Placement
- [ ] Methodologies in `30-refined/methodologies/`
- [ ] Frameworks in `30-refined/frameworks/`
- [ ] Insights in `30-refined/insights/`
- [ ] Content Ideas in `30-refined/content-ideas/`
- [ ] Connections in `30-refined/connections/` (if explicit)
- [ ] Gap reports in `40-synthesis/`
- [ ] Normalized source in `20-processing/{slug}/`
- [ ] Decode report in `20-processing/{slug}/`

### Filename Convention
- [ ] Format: `{type}-{slug}-{seq}.md`
- [ ] Slug is URL-safe (lowercase, hyphens, no spaces)
- [ ] Sequence number is 3-digit (001, 002, etc.)
- [ ] Extension is `.md`
- [ ] No special characters in filename

## MOC Updates

### Maps of Content to Update
- [ ] `30-refined/MOC-Methodologies.md`
- [ ] `30-refined/MOC-Frameworks.md`
- [ ] `30-refined/MOC-Insights.md`
- [ ] `30-refined/MOC-Content-Ideas.md`
- [ ] `40-synthesis/MOC-Synthesis.md`
- [ ] Domain-specific MOCs (if applicable)

### MOC Entry Format
- [ ] Artifact linked with wikilink
- [ ] Brief description included
- [ ] Domain tagged (if applicable)
- [ ] Confidence indicated
- [ ] Date added noted

### MOC Statistics
- [ ] Total count updated
- [ ] Domain distribution updated (if tracked)
- [ ] Confidence distribution updated (if tracked)

## File Integrity

### Markdown Validity
- [ ] Valid markdown syntax
- [ ] Headings properly formatted (# H1, ## H2, etc.)
- [ ] Lists formatted correctly
- [ ] Code blocks use triple backticks
- [ ] No HTML (unless necessary)

### Content Quality
- [ ] No Lorem Ipsum or placeholder text
- [ ] No empty sections
- [ ] Self-contained (understandable without source)
- [ ] Professional formatting

## Quality Gate G3 Auto-Checks

### Auto-Pass Criteria
Run automated checks:
- [ ] All frontmatter fields present (Grep check)
- [ ] All wikilinks resolve (Grep + file existence)
- [ ] All tags in taxonomy (Grep against taxonomy.yaml)
- [ ] All files in correct folders (Glob check)
- [ ] All filenames follow convention (Glob + regex)
- [ ] No YAML parse errors (try parse each file)

### Manual Verification (if auto-checks fail)
- [ ] Review failures
- [ ] Fix or document exceptions
- [ ] Re-run auto-checks

## Anti-Pattern Checks

- [ ] AP02: Did NOT create orphan artifacts (all have >= 2 connections)
- [ ] AP05: Did NOT modify extraction IDs
- [ ] AP28: Did NOT skip frontmatter fields
- [ ] AP29: Did NOT use invalid tags
- [ ] AP30: Did NOT break folder structure
- [ ] AP31: Did NOT create malformed filenames

## Normalization Ready (P4.5)

- [ ] All artifacts ready for compliance scan
- [ ] Known issues documented
- [ ] Ready for Normalizer agent

## Handoff to P5

- [ ] All artifacts in vault with full frontmatter
- [ ] All links valid
- [ ] All tags compliant
- [ ] All MOCs updated
- [ ] All files properly named and placed
- [ ] Ready for delivery

---

## Frontmatter Example: Methodology

```yaml
---
type: methodology
id: "MTH-20260127-001"
title: "Progressive Summarization"
domain: "learning"
confidence: "high"
extraction_id: "EXT-20260127-001"
created_date: "2026-01-27"
process_type: "note-taking"
application_context: "knowledge management"
related_notes:
  - "[[FWK-20260120-005]]"  # Zettelkasten framework
  - "[[INS-20260115-023]]"  # Insight about retention
tags:
  - "#type/methodology"
  - "#domain/learning"
  - "#confidence/high"
  - "#module/extraction"
---
```

## Frontmatter Example: Framework

```yaml
---
type: framework
id: "FWK-20260127-002"
title: "Value Equation"
domain: "business"
confidence: "high"
extraction_id: "EXT-20260127-001"
created_date: "2026-01-27"
framework_type: "mental-model"
components:
  - "Dream Outcome"
  - "Perceived Likelihood"
  - "Time Delay"
  - "Effort & Sacrifice"
related_notes:
  - "[[MTH-20260122-008]]"  # Offer design methodology
  - "[[INS-20260125-014]]"  # Insight on pricing psychology
tags:
  - "#type/framework"
  - "#domain/business"
  - "#confidence/high"
  - "#module/extraction"
---
```

## Frontmatter Example: Insight

```yaml
---
type: insight
id: "INS-20260127-003"
title: "Attention is the New Oil"
domain: "marketing"
confidence: "medium"
extraction_id: "EXT-20260127-001"
created_date: "2026-01-27"
insight_type: "trend-observation"
evidence_strength: "anecdotal-strong"
related_notes:
  - "[[FWK-20260118-003]]"  # Attention economy framework
  - "[[CID-20260127-001]]"  # Content idea about attention
tags:
  - "#type/insight"
  - "#domain/marketing"
  - "#confidence/medium"
  - "#module/extraction"
---
```

---

*AURUM v2.0 Quality Checklist*
