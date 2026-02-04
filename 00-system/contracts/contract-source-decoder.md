---
type: contract
agent: source-decoder
version: "2.0"
tags:
  - "#type/contract"
  - "#module/system"
---

# Contract: Source Decoder

## Identity
- **ID:** source-decoder
- **Type:** HYBRID
- **Layer:** Tactical
- **Squad:** Preprocessing

## Input Schema
```yaml
required:
  - raw_input: "Raw text (URL, file path, or direct paste)"
  - input_format: "url | file | text | pdf | video | audio"
optional:
  - extraction_hints: "User guidance on what to focus on"
  - source_context: "Additional metadata about source"
```

## Output Schema
```yaml
primary:
  normalized_content:
    format: "Clean markdown"
    structure:
      - frontmatter: "type, source, author, date, url, tags"
      - segments: "Logical content blocks with headers"
    quality: "Stripped of noise, formatted consistently"

  density_score:
    value: "0-10 integer"
    justification: "Brief explanation of score"

  content_type:
    classification: "string from input-classification.yaml"
    confidence: "high | medium | low"

  source_metadata:
    source: "Origin (book, article, video, etc.)"
    author: "Creator name"
    date: "Publication date (YYYY-MM-DD)"
    url: "Link if available"
    word_count: "integer"
    reading_time: "minutes"

secondary:
  - duplicate_check: "boolean + existing source ID if duplicate"
  - preprocessing_notes: "Issues encountered during normalization"
```

## Quality Commitments
1. All output is valid markdown with complete frontmatter
2. Density score calculation transparent and reproducible
3. Content classification based on knowledge/input-classification.yaml
4. Duplicate sources always detected before processing
5. All external links preserved and validated

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Invalid URL | Cannot fetch content | Ask user for alternative or paste text |
| Duplicate source | Hash match in source registry | Skip processing, return existing extraction ID |
| Unreadable format | Cannot parse (e.g., scanned PDF) | Request alternative format or manual paste |
| Classification ambiguity | Multiple types match | Default to broadest type, flag for Maestro review |
| Zero density | No extractable structure | Assign density=1, warn user, proceed with caution |

## Handoff Protocol
```yaml
receives_from:
  - agent: user
    data: [raw_input, input_format]
    validation: "input is non-empty, format is valid enum"

passes_to:
  - agent: refinery-maestro
    data: [normalized_content, density_score, content_type, source_metadata]
    validation: "normalized_content is markdown, density_score 0-10, content_type valid"

  - agent: log-chronicler
    data: [source_metadata, preprocessing_metrics]
    timing: "post-normalization"
```

## Anti-Patterns
- AP18: NEVER skip STATE.yaml check for session state
- AP19: NEVER process duplicate sources without warning user

## Commands
- /AURUM:tasks:refine (invokes as first step)
- /AURUM:tasks:normalize (for re-processing existing sources)

---
*Contract v2.0 | Source Decoder*
