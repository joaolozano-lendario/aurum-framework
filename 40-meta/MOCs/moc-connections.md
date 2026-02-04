---
type: moc
title: "MOC: Connections"
status: active
tags:
  - "#type/moc"
  - "#type/connection"
---

# MOC: Connections

> Cross-references and relationships between artifacts

## By Connection Type

### Reinforces
*Artifacts that support/validate each other*

### Contradicts
*Artifacts in tension or disagreement*

### Extends
*One artifact builds upon another*

### Analogous
*Similar patterns across different domains*

### Causal
*One artifact explains/causes another*

## Statistics
- Total connections: 0
- Last updated: 2026-01-27

## Dataview Query
```dataview
TABLE type, source_artifact, target_artifact, connection_type, extraction_date
FROM "30-refined/connections"
SORT extraction_date DESC
```

---
*Auto-maintained by Vault Engineer*
