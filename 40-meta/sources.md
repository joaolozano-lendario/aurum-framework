---
type: registry
title: "Source Registry"
status: active
tags:
  - "#type/registry"
  - "#module/system"
---

# Source Registry

> All processed sources tracked here.

## Dataview Query
```dataview
TABLE source_type, density_score, extraction_date, file.outlinks as "Artifacts"
FROM "50-logs/operations"
SORT extraction_date DESC
```

## Sources Processed
*None yet - registry populates automatically after first extraction*

---
*Auto-maintained by Log Chronicler*
