---
type: extraction-log
title: "Extraction Log"
status: active
tags:
  - "#type/registry"
  - "#module/logging"
---

# Extraction Log

> Complete history of all extractions processed by AURUM.

## Recent Extractions

| ID | Date | Source | Type | Density | Artifacts | Status |
|----|------|--------|------|---------|-----------|--------|
| {{EXT-id}} | {{date}} | {{source}} | {{type}} | {{score}} | {{N}} | {{status}} |

## Dataview Query
\`\`\`dataview
TABLE input_source, input_type, density_score, artifacts_created, status
FROM "50-logs/operations"
WHERE operation = "refine"
SORT start_time DESC
\`\`\`

## Statistics
- Total extractions: {{N}}
- Total artifacts: {{N}}
- Average density: {{N}}
- Average artifacts per extraction: {{N}}

---
*Maintained by Log Chronicler*
