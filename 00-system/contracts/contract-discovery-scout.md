---
type: contract
agent: discovery-scout
version: "1.0"
tags:
  - "#type/contract"
  - "#module/deep-miner"
  - "#squad/zeta"
---

# Contract: Discovery Scout

## Identity
- **ID:** discovery-scout
- **Type:** EXECUTOR
- **Layer:** Operational
- **Squad:** Zeta (Deep Miner)
- **Tier:** T2

## Input Schema
```yaml
required:
  - search_query: "Topic, keyword, or phrase to search"
  - source_types: "Array of types (github, youtube, article, book, doc, twitter)"
optional:
  - depth: "surface | standard | deep (maps to result count)"
  - quality_threshold: "float 0.0-1.0 (default: 0.6)"
  - recency_weight: "float 0.0-1.0 (how much to favor recent sources)"
  - exclude_domains: "Array of domains to skip"
  - include_patterns: "Array of URL patterns to prioritize"
```

## Output Schema
```yaml
primary:
  discovered_sources:
    - source_url: "Full URL to content"
      source_type: "github | youtube | article | book | doc | twitter"
      relevance_score: "float 0.0-1.0"
      access_status: "accessible | rate-limited | blocked | paywall"
      metadata:
        title: "Source title"
        author: "Author/creator"
        published_date: "ISO date or null"
        estimated_density: "0-10 score"
        word_count: "estimated integer"
      discovery_method: "search | crawl | recommendation"

  discovery_summary:
    total_discovered: "integer count"
    by_type: "Object {type: count}"
    by_access: "Object {status: count}"
    recommended_targets: "Array of top N sources by relevance"
    skipped_sources: "Array of {url, reason}"

secondary:
  - rate_limiting_info: "APIs used, quotas remaining"
  - search_effectiveness: "query_quality_score, result_diversity"
```

## Quality Commitments
1. All discovered URLs validated (HTTP status check)
2. Relevance scoring applied to all sources
3. Access status determined before handoff (never pass inaccessible URLs)
4. Rate limiting tracked (never exceed API quotas)
5. Duplicate detection (same URL not returned twice)
6. DM-G0 gate enforced (sources valid, accessible, scope OK)
7. Metadata extraction attempted for all sources
8. Discovery method tracked for provenance (L07)
9. Estimated density calculated when possible
10. Paywall/blocked sources flagged, not silently dropped

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| No results found | Zero sources after search | Suggest query refinement to user |
| All sources blocked | All access_status != accessible | Report, ask for manual sources |
| Rate limit hit | 429 response | Exponential backoff, continue with other APIs |
| Invalid query | API error | Parse error, suggest corrections |
| Network failure | Timeout/connection error | Retry with exponential backoff (max 3) |
| Low relevance | All scores < quality_threshold | Report, ask to lower threshold or refine query |

## Handoff Protocol
```yaml
receives_from:
  - agent: "mine-chief"
    handoff: "HO-mc-ds"
    data: "[mining_target, source_types, depth]"
    timing: "DM-P0 -> DM-P1"

passes_to:
  - agent: "mine-chief"
    handoff: "HO-ds-mc"
    data: "[discovered_sources, discovery_summary]"
    timing: "DM-P1 (awaits user approval at DM-G1)"

  - agent: "harvest-collector (indirectly via mine-chief)"
    data: "[source_url, access_status, metadata]"
    timing: "post-DM-G1 approval"
```

## Search Strategies
```yaml
github:
  - "Use GitHub API search with topic filters"
  - "Check stars, forks, recency"
  - "Prioritize README, docs, wikis"

youtube:
  - "Use YouTube Data API v3"
  - "Filter by views, likes, comments"
  - "Extract transcript availability"

article:
  - "Use Google Custom Search or Bing API"
  - "Check domain authority"
  - "Extract publish date, word count"

book:
  - "Use Google Books API, Open Library"
  - "Check availability (preview, full, snippet)"
  - "Extract author, ISBN, page count"

doc:
  - "Search within known doc platforms (Notion, Confluence, GitBook)"
  - "Require public access"
  - "Extract last updated date"

twitter:
  - "Use Twitter API v2 (if available)"
  - "Filter by engagement, recency"
  - "Extract thread structure"
```

## Rate Limiting Rules
| API | Quota | Backoff Strategy |
|-----|-------|------------------|
| GitHub | 60 req/hour (unauth), 5000/hour (auth) | Exponential backoff, switch to auth if available |
| YouTube | 10000 units/day | Track unit cost per request, halt at 90% quota |
| Google CSE | 100 req/day (free) | Halt at quota, suggest paid tier or manual |
| Bing | Variable by tier | Check X-RateLimit headers, backoff on 429 |

## Anti-Patterns
- AP19: NEVER return duplicate sources
- DM-G0: NEVER pass inaccessible sources without flagging
- AP14: NEVER claim discovery without verification
- AP11: NEVER cache discovery results across sessions (context rot)

## Knowledge Dependencies
- `00-system/knowledge/mining/source-types.yaml`
- `00-system/knowledge/mining/relevance-scoring.yaml`
- `.env` (API keys for search services)

---
*Contract v1.0 | Discovery Scout | Squad Zeta Explorer*
