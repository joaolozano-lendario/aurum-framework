---
type: dashboard
title: "AURUM Dashboard: System Evolution"
tags:
  - "#type/dashboard"
  - "#module/evolution"
---

# System Evolution Dashboard

## PRDs (Product Requirement Documents)
```dataview
TABLE title as "PRD", status as "Status", file.ctime as "Created"
FROM "70-evolution/prds"
SORT file.ctime DESC
```

## Learning Logs
```dataview
TABLE file.name as "Learning Log", file.ctime as "Created"
FROM "60-meta-learning/logs"
SORT file.ctime DESC
```

## Evolution Files
```dataview
TABLE file.name as "File", file.ctime as "Date"
FROM "70-evolution"
WHERE file.name != "prds"
SORT file.ctime DESC
```

## Vault Growth Summary

### Total Methodologies
```dataview
TABLE WITHOUT ID
  "Methodologies" as "Type",
  length(rows) as "Count"
FROM "20-methodologies"
```

### Total Frameworks
```dataview
TABLE WITHOUT ID
  "Frameworks" as "Type",
  length(rows) as "Count"
FROM "21-frameworks"
```

### Total Insights
```dataview
TABLE WITHOUT ID
  "Insights" as "Type",
  length(rows) as "Count"
FROM "22-insights"
```

### Total Content Ideas
```dataview
TABLE WITHOUT ID
  "Content Ideas" as "Type",
  length(rows) as "Count"
FROM "23-content-ideas"
```

## Recent Artifacts (All Types)
```dataview
TABLE id as "ID", title as "Title", type as "Type"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
SORT file.ctime DESC
LIMIT 15
```

## Anatomies (Structural Analysis)
```dataview
TABLE file.name as "Anatomy", file.ctime as "Created"
FROM "25-anatomies"
SORT file.ctime DESC
LIMIT 10
```

## Quick Links
- [[70-evolution/CHANGELOG|CHANGELOG]]
- [[70-evolution/ROADMAP|ROADMAP]]
- [[STATE|System State]]

---
*AURUM v3.1 Evolution Dashboard - Updated for new vault structure*
