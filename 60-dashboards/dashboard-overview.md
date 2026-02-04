---
type: dashboard
title: "AURUM Dashboard: Overview"
tags:
  - "#type/dashboard"
  - "#module/system"
---

# AURUM Cognitive Refinery - Overview Dashboard

## Vault Summary

```dataview
TABLE WITHOUT ID
  length(rows) as "Total Artifacts"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
```

### Artifacts by Type
```dataview
TABLE WITHOUT ID
  type as "Type",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
GROUP BY type
SORT length(rows) DESC
```

### Artifacts by Confidence
```dataview
TABLE WITHOUT ID
  confidence as "Confidence",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
GROUP BY confidence
```

### Artifacts by Domain
```dataview
TABLE WITHOUT ID
  domain as "Domain",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE domain != null
GROUP BY domain
SORT length(rows) DESC
```

## Recent Artifacts
```dataview
TABLE id as "ID", title as "Title", type as "Type", confidence as "Conf"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
SORT file.ctime DESC
LIMIT 10
```

## Methodologies
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "20-methodologies"
SORT file.ctime DESC
LIMIT 5
```

## Frameworks
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "21-frameworks"
SORT file.ctime DESC
LIMIT 5
```

## Insights
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "22-insights"
SORT file.ctime DESC
LIMIT 5
```

## Content Ideas
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "23-content-ideas"
SORT file.ctime DESC
LIMIT 5
```

## Quick Links
- [[00-system/agents/_index|Agent Registry]]
- [[40-meta/tags|Tag Taxonomy]]
- [[40-meta/sources|Source Registry]]
- [[40-meta/glossary|Glossary]]
- [[60-dashboards/dashboard-quality|Quality Dashboard]]
- [[60-dashboards/dashboard-evolution|Evolution Dashboard]]

---
*AURUM v2.0 Overview Dashboard*
