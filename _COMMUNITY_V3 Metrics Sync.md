---
type: community
cohesion: 0.22
members: 11
---

# V3 Metrics Sync

**Cohesion:** 0.22 - loosely connected
**Members:** 11 nodes

## Members
- [[calculate_ddd_progress()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[calculate_module_progress()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[check_security_status()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[count_domains()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[count_modules()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[count_total_files()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[count_total_lines()]] - code - .claude/helpers/sync-v3-metrics.sh
- [[log()_5]] - code - .claude/helpers/sync-v3-metrics.sh
- [[sync-v3-metrics.sh]] - code - .claude/helpers/sync-v3-metrics.sh
- [[sync-v3-metrics.sh script]] - code - .claude/helpers/sync-v3-metrics.sh
- [[sync_metrics()]] - code - .claude/helpers/sync-v3-metrics.sh

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/V3_Metrics_Sync
SORT file.name ASC
```
