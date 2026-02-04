---
type: dashboard
title: "AURUM Dashboard: Extraction History"
tags:
  - "#type/dashboard"
  - "#module/extraction"
---

# Extraction History Dashboard

## All Artifacts by Creation Date
```dataview
TABLE id as "ID", title as "Title", type as "Type", source as "Source"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
SORT file.ctime DESC
LIMIT 30
```

## Extraction Counts by Type
```dataview
TABLE WITHOUT ID
  type as "Artifact Type",
  length(rows) as "Total Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
GROUP BY type
SORT length(rows) DESC
```

## Extraction by Source
```dataview
TABLE WITHOUT ID
  source as "Source",
  length(rows) as "Artifacts Extracted"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE source != null
GROUP BY source
SORT length(rows) DESC
LIMIT 20
```

## Extraction Timeline (by Month)
```dataview
TABLE WITHOUT ID
  dateformat(file.ctime, "yyyy-MM") as "Month",
  length(rows) as "Artifacts Created"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
GROUP BY dateformat(file.ctime, "yyyy-MM")
SORT dateformat(file.ctime, "yyyy-MM") DESC
```

## Today's Extractions
```dataview
TABLE id as "ID", title as "Title", type as "Type"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE file.cday = date(today)
SORT file.ctime DESC
```

## Recent Methodologies
```dataview
TABLE id as "ID", title as "Title", source as "Source"
FROM "20-methodologies"
SORT file.ctime DESC
LIMIT 10
```

## Recent Frameworks
```dataview
TABLE id as "ID", title as "Title", source as "Source"
FROM "21-frameworks"
SORT file.ctime DESC
LIMIT 10
```

## Recent Insights
```dataview
TABLE id as "ID", title as "Title", source as "Source"
FROM "22-insights"
SORT file.ctime DESC
LIMIT 10
```

## Recent Content Ideas
```dataview
TABLE id as "ID", title as "Title", source as "Source"
FROM "23-content-ideas"
SORT file.ctime DESC
LIMIT 10
```

---
*AURUM v3.1 Extraction History Dashboard - Updated for new vault structure*
