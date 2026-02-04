---
type: moc
title: "MOC: By Source"
status: active
tags:
  - "#type/moc"
---

# MOC: Artifacts by Source

> All artifacts organized by source material

## Dataview Query
```dataview
TABLE type, domain, confidence, extraction_date
FROM "30-refined"
WHERE source
GROUP BY source
SORT extraction_date DESC
```

## Source Distribution
*Populates automatically as artifacts are extracted*

---
*Auto-maintained by Vault Engineer*
