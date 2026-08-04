---
type: community
cohesion: 0.38
members: 7
---

# Security Scanner

**Cohesion:** 0.38 - loosely connected
**Members:** 7 nodes

## Members
- [[check_npm_audit()]] - code - .claude/helpers/security-scanner.sh
- [[run_scan()]] - code - .claude/helpers/security-scanner.sh
- [[scan_secrets()]] - code - .claude/helpers/security-scanner.sh
- [[scan_vulnerabilities()]] - code - .claude/helpers/security-scanner.sh
- [[security-scanner.sh]] - code - .claude/helpers/security-scanner.sh
- [[security-scanner.sh script]] - code - .claude/helpers/security-scanner.sh
- [[should_run()_6]] - code - .claude/helpers/security-scanner.sh

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/Security_Scanner
SORT file.name ASC
```
