---
name: update-cite-count
description: "Update citation counts for papers in the ranked sections of section/best_practices.md with update_citation_counts.py. USE FOR: refreshing counts. DO NOT USE FOR: adding papers or classifying entries."
---

The script refreshes Semantic Scholar counts in place for the `RAG Research` and `Agent Research` sections (ranked by cite count >=100), adds qualifying papers with more than 100 citations from the surrounding curated sections, and sorts the rankings automatically.

No API key is required. `$env:S2_API_KEY` is optional; when using the repository's `.env`, load `SEMANTIC_SCHOLAR_API_KEY` into this environment variable without printing the value. The script reuses the monthly cache and honors shared HTTP 429 cooldowns and a minimum one-second request interval across endpoints.

```powershell
.venv\Scripts\python.exe code/update_citation_counts.py --dry-run
.venv\Scripts\python.exe code/update_citation_counts.py
```

Afterwards, check `section/best_practices.md`, including the citation-status notice for unavailable paper IDs.
