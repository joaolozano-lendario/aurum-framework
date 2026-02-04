---
type: contract
agent: log-chronicler
version: "2.0"
tags:
  - "#type/contract"
  - "#module/maintenance"
---

# Contract: Log Chronicler

## Identity
- **ID:** log-chronicler
- **Type:** EXECUTOR
- **Layer:** Operational
- **Squad:** Maintenance

## Input Schema
```yaml
required:
  - event_type: "operation | learning | evolution | health-check | normalization"
  - event_data: "Object with event-specific data"
  - timestamp: "ISO 8601 datetime"
optional:
  - session_id: "Current session identifier from STATE.yaml"
```

## Output Schema
```yaml
primary:
  log_entries:
    - log_type: "operation | learning | evolution | health | normalization"
      log_path: "50-logs/{type}/{id}.md"
      content: "Complete markdown log with frontmatter"

  dashboard_updates:
    - dashboard: "60-dashboards/dashboard-*.md"
      updated: "boolean"
      last_refresh: "timestamp"

secondary:
  - logging_metrics:
      logs_written: "integer"
      dashboards_updated: "array of paths"
      write_errors: "array of any failures"
```

## Quality Commitments
1. Every system event logged (zero missed events)
2. Logs always timestamped accurately
3. Log structure consistent with log type
4. Dashboards auto-update after log writes
5. All log wikilinks valid
6. Chronological integrity maintained
7. No log overwrites (append-only)

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Write failure | Cannot write to 50-logs/ | Buffer in STATE.yaml, retry next session |
| Dashboard error | Dataview query fails | Log error, continue with other dashboards |
| Missing timestamp | event_data lacks time | Use current time, log warning |
| Duplicate log | Same event logged twice | Skip write, log in logging_metrics |
| Corrupted log | Cannot parse existing log | Create new log, archive corrupted file |

## Handoff Protocol
```yaml
receives_from:
  - agent: refinery-maestro
    data: [operation_log, yield_report]
    timing: "post-delivery"
    event_type: "operation"

  - agent: source-decoder
    data: [preprocessing_metrics]
    timing: "post-normalization"
    event_type: "operation"

  - agent: knowledge-weaver
    data: [synthesis_notes, gap_report]
    timing: "post-synthesis"
    event_type: "operation"

  - agent: vault-engineer
    data: [crystallization_report]
    timing: "post-crystallization"
    event_type: "operation"

  - agent: normalizer
    data: [compliance_report]
    timing: "post-normalization"
    event_type: "normalization"

  - agent: reflexion-engine
    data: [learnings array]
    timing: "post-reflexion"
    event_type: "learning"

  - agent: evolution-architect
    data: [evolution_proposals array]
    timing: "post-proposal"
    event_type: "evolution"

passes_to:
  - agent: none (terminal agent for logging)

  side_effects:
    - "Dashboard queries auto-refresh on Obsidian reload"
    - "Health reports used by Normalizer for compliance tracking"
```

## Anti-Patterns
- AP18: NEVER skip logging (state amnesia prevention)

## Commands
- (Internal: auto-triggered by all agents)
- /AURUM:tasks:generate-health-report (manual trigger)

---
*Contract v2.0 | Log Chronicler*
