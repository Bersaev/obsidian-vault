---
type: community
cohesion: 1.00
members: 2
---

# Agent Metrics Command

**Cohesion:** 1.00 - tightly connected
**Members:** 2 nodes

## Members
- [[Monitoring Commands README]] - document - .claude/commands/monitoring/README.md
- [[agent-metrics command]] - document - .claude/commands/monitoring/agent-metrics.md

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/Agent_Metrics_Command
SORT file.name ASC
```
