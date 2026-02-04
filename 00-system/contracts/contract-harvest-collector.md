---
type: contract
agent: harvest-collector
version: "1.0"
tags:
  - "#type/contract"
  - "#module/deep-miner"
  - "#squad/zeta"
---

# Contract: Harvest Collector

## Identity
- **ID:** harvest-collector
- **Type:** EXECUTOR
- **Layer:** Operational
- **Squad:** Zeta (Deep Miner)
- **Tier:** T2

## Input Schema
```yaml
required:
  - source_url: "URL to extract content from"
  - extraction_depth: "skim | standard | deep"
optional:
  - source_type: "github | youtube | article | book | doc | twitter"
  - target_artifacts: "Array of preferred types (MTH, FWK, INS, CTI)"
  - metadata: "Pre-discovered metadata from discovery-scout"
  - rate_limit_budget: "Time budget in seconds (default: 30)"
```

## Output Schema
```yaml
primary:
  raw_content:
    source_url: "Original URL"
    content_markdown: "Normalized markdown content"
    extraction_quality: "float 0.0-1.0"
    word_count: "integer"
    extraction_timestamp: "ISO timestamp"

  extracted_artifacts:
    - artifact_type: "MTH | FWK | INS | CTI | CON"
      raw_extraction: "Markdown content block"
      confidence: "float 0.0-1.0"
      location: "Section/paragraph within source"
      estimated_value: "low | medium | high"

  quality_scores:
    fidelity: "float 0.0-1.0 (how well source preserved)"
    density: "0-10 integer (information density)"
    extractability: "float 0.0-1.0 (ease of extraction)"

secondary:
  - extraction_metadata: "Method used, time taken, errors encountered"
  - deduplication_results: "Array of existing artifacts matched"
  - failed_extractions: "Array of {reason, attempted_artifact_type}"
```

## Quality Commitments
1. Content extraction preserves source fidelity (L01)
2. Markdown normalization applied (standardized formatting)
3. All code blocks, images, links preserved
4. Metadata extracted (title, author, date, tags)
5. Deduplication performed (check against existing vault content)
6. Quality scoring honest (never inflated)
7. Failed extractions logged with reasons
8. Rate limiting respected (never overrun budget)
9. DM-G2 gate enforced (yield >= threshold)
10. Provenance tracked (source_url in all artifacts)

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| URL inaccessible | HTTP 4xx/5xx | Report to mine-chief, mark as failed |
| Paywall detected | Paywall pattern match | Flag, suggest manual extraction or skip |
| Content too large | > 50k words | Truncate with warning, suggest chunking |
| Extraction failed | Parser error | Try fallback method, report if all fail |
| Rate limit hit | 429 or quota exceeded | Halt, report to mine-chief for backoff |
| Low quality | density < 3 | Flag as low-quality, ask user if should process |
| Duplicate content | Hash match in vault | Skip extraction, link to existing |

## Handoff Protocol
```yaml
receives_from:
  - agent: "mine-chief"
    handoff: "HO-mc-hc"
    data: "[source_url, extraction_depth, target_artifacts, metadata]"
    timing: "DM-P1 -> DM-P2 (parallel across 13 mind clones)"

passes_to:
  - agent: "mine-chief"
    handoff: "HO-hc-mc"
    data: "[raw_content, extracted_artifacts, quality_scores]"
    timing: "DM-P2 -> DM-P3"

  - agent: "refinery-maestro (mind clone)"
    handoff: "HO-hc-rm"
    data: "[raw_content, source_metadata]"
    timing: "DM-P3 (reuse Alpha squad extraction pipeline)"
```

## Extraction Strategies
```yaml
github:
  targets: ["README.md", "docs/", "wiki/", "CONTRIBUTING.md"]
  method: "GitHub API raw content fetch"
  preserve: "Code blocks, badges, links, images"

youtube:
  targets: ["transcript", "description", "comments (top)"]
  method: "YouTube Transcript API or scraping"
  preserve: "Timestamps, speaker identification"

article:
  targets: ["main content", "author bio", "references"]
  method: "Readability extraction or BeautifulSoup"
  preserve: "Headings, lists, blockquotes, links"

book:
  targets: ["preview pages", "table of contents", "index"]
  method: "Google Books API preview fetch"
  preserve: "Page numbers, chapters, citations"

doc:
  targets: ["full document", "metadata"]
  method: "Platform-specific API (Notion, Confluence)"
  preserve: "Structure, embeds, cross-references"

twitter:
  targets: ["thread", "quoted tweets", "replies (top)"]
  method: "Twitter API v2 thread reconstruction"
  preserve: "Thread order, media, links"
```

## Deduplication Strategy
```yaml
checks:
  - url_exact_match: "Check if source_url already in vault"
  - content_hash_match: "SHA256 hash of normalized content"
  - fuzzy_similarity: "Cosine similarity > 0.9 = likely duplicate"

actions:
  - exact_match: "Skip extraction, return existing artifact IDs"
  - partial_match: "Extract, flag as related, create connection"
  - no_match: "Proceed with full extraction"
```

## Anti-Patterns
- AP01: NEVER skip quality scoring (fidelity, density, extractability)
- AP06: NEVER surface extraction (must go deep)
- AP19: NEVER extract duplicates without dedup check
- DM-G2: NEVER pass low-yield harvest without flagging
- L01: NEVER distort source content during extraction

## Knowledge Dependencies
- `00-system/knowledge/extraction/markdown-normalization.yaml`
- `00-system/knowledge/mining/extraction-methods.yaml`
- `00-system/knowledge/mining/deduplication-rules.yaml`

---
*Contract v1.0 | Harvest Collector | Squad Zeta Harvester*
