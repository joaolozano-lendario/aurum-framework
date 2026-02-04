---
type: moc
title: "MOC: By Domain"
status: active
tags:
  - "#type/moc"
---

# MOC: Artifacts by Domain

> All artifacts organized by domain (marketing, psychology, technology, etc.)

## Dataview Query
```dataview
TABLE type, confidence, extraction_date
FROM "30-refined"
WHERE domain
GROUP BY domain
SORT domain ASC
```

## Domain Distribution
*Populates automatically as artifacts are extracted*

---
*Auto-maintained by Vault Engineer*
