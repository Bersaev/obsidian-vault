---
type: community
cohesion: 0.24
members: 10
---

# ADR Compliance Checker

**Cohesion:** 0.24 - loosely connected
**Members:** 10 nodes

## Members
- [[ADRS]] - code - .claude/helpers/adr-compliance.sh
- [[adr-compliance.sh]] - code - .claude/helpers/adr-compliance.sh
- [[adr-compliance.sh script]] - code - .claude/helpers/adr-compliance.sh
- [[check_adr_001()]] - code - .claude/helpers/adr-compliance.sh
- [[check_adr_002()]] - code - .claude/helpers/adr-compliance.sh
- [[check_adr_003()]] - code - .claude/helpers/adr-compliance.sh
- [[check_adr_005()]] - code - .claude/helpers/adr-compliance.sh
- [[check_adr_008()]] - code - .claude/helpers/adr-compliance.sh
- [[check_compliance()]] - code - .claude/helpers/adr-compliance.sh
- [[should_run()]] - code - .claude/helpers/adr-compliance.sh

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/ADR_Compliance_Checker
SORT file.name ASC
```
