---
type: community
cohesion: 0.60
members: 6
---

# V3 Config Validator

**Cohesion:** 0.60 - moderately connected
**Members:** 6 nodes

## Members
- [[log_error()]] - code - .claude/helpers/validate-v3-config.sh
- [[log_info()]] - code - .claude/helpers/validate-v3-config.sh
- [[log_success()]] - code - .claude/helpers/validate-v3-config.sh
- [[log_warning()]] - code - .claude/helpers/validate-v3-config.sh
- [[validate-v3-config.sh]] - code - .claude/helpers/validate-v3-config.sh
- [[validate-v3-config.sh script]] - code - .claude/helpers/validate-v3-config.sh

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/V3_Config_Validator
SORT file.name ASC
```
