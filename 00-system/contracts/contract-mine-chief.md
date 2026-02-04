---
type: contract
agent: mine-chief
version: "1.0"
tags:
  - "#type/contract"
  - "#module/deep-miner"
  - "#squad/zeta"
---

# Contract: Mine Chief

## Identity
- **ID:** mine-chief
- **Type:** ORCHESTRATOR
- **Layer:** Coordination
- **Squad:** Zeta (Deep Miner)
- **Tier:** T0

## Input Schema
```yaml
required:
  - mining_target: "Search query or topic to mine"
  - depth: "surface | standard | deep (maps to source count)"
optional:
  - source_types: "Array of source types (github, youtube, article, book, doc)"
  - parallel_count: "Max parallel agents (default: 4, max: 14)"
  - cross_synthesis: "boolean (default: true)"
  - target_artifacts: "Array of preferred artifact types"
  - time_budget: "minutes (default: 30)"
```

## Output Schema
```yaml
primary:
  mining_report:
    mining_id: "DM-YYYYMMDD-SEQ"
    sources_discovered: "integer count"
    sources_processed: "integer count"
    artifacts_harvested:
      methodologies: "MTH-* IDs"
      frameworks: "FWK-* IDs"
      insights: "INS-* IDs"
      content: "CTI-* IDs"
      connections: "CON-* IDs"
    cross_source_synthesis:
      patterns_found: "integer count"
      contradictions_logged: "Array of conflicts"
      complementary_links: "Array of artifact pairs"
    rate_limiting_events: "integer count"
    failed_sources: "Array of {url, reason}"

secondary:
  - coordination_metrics: "Agent utilization, handoff counts"
  - quality_scores: "Per-source quality gate results"
  - state_update: "STATE.yaml changes"
```

## Quality Commitments
1. Coordinates up to 14 agents (1 discovery-scout + 13 mind clones)
2. Enforces rate limiting (never exceeds API quotas)
3. Cross-source synthesis performed on all artifacts
4. All gates DM-G0 through DM-G3 enforced
5. Failed sources logged with reasons (never silently dropped)
6. Parallel execution managed via Task tool
7. STATE.yaml updated with mining metrics
8. Deduplication across sources (L07)
9. Mining report tracks provenance per artifact (L01)

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| No valid sources | DM-G0 fails | Ask user to refine query |
| All sources fail | All harvest-collector tasks error | Report, suggest manual sources |
| Rate limit hit | 429 responses | Exponential backoff, continue with remaining |
| Synthesis incomplete | DM-G3 detects gaps | Flag gaps, deliver partial synthesis |
| Mind clone timeout | Task tool timeout | Continue with remaining agents, flag incomplete |
| Duplicate detection | Same URL across sources | Process once, link to existing extraction |

## Handoff Protocol
```yaml
receives_from:
  - agent: "user"
    data: "[mining_target, depth, source_types]"
    timing: "on-demand (/deep-mine command)"

passes_to:
  - agent: "discovery-scout"
    handoff: "HO-mc-ds"
    data: "[mining_target, source_types, depth]"
    timing: "DM-P0 -> DM-P1"

  - agent: "harvest-collector (x13 clones)"
    handoff: "HO-mc-hc"
    data: "[source_url, extraction_depth, target_artifacts]"
    timing: "DM-P1 -> DM-P2 (parallel)"

  - agent: "refinery-maestro (mind clones x13)"
    handoff: "HO-mc-rm"
    data: "[harvested_content, source_metadata]"
    timing: "DM-P2 -> DM-P3 (reuse Alpha squad pipeline)"

  - agent: "log-chronicler"
    handoff: "HO-mc-lc"
    data: "[mining_report, coordination_metrics]"
    timing: "post-delivery (DM-P5)"
```

## Commands
| Command | Description |
|---------|-------------|
| `/deep-mine` | Initiate mining operation |
| `/mine-status` | Check active mining operations |
| `/mine-resume` | Resume interrupted mining |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| DM-G0 | P0 -> P1 | Sources valid, accessible, scope OK |
| DM-G1 | P1 -> P2 | User approves mining plan |
| DM-G2 | P2 -> P3 | Harvest yield >= threshold |
| DM-G3 | P3 -> P4 | Cross-source synthesis complete |

## Anti-Patterns
- AP11: NEVER use stale context (refresh on each session)
- AP12: NEVER overload single agent (distribute work)
- AP17: NEVER run mining sequentially (parallel harvest)
- AP19: NEVER process duplicate sources

---
*Contract v1.0 | Mine Chief | Squad Zeta Orchestrator*
