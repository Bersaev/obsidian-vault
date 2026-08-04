---
type: community
cohesion: 0.22
members: 23
---

# Swarm Hooks (Handoff/Broadcast)

**Cohesion:** 0.22 - loosely connected
**Members:** 23 nodes

## Members
- [[accept_handoff()]] - code - .claude/helpers/swarm-hooks.sh
- [[broadcast_context()]] - code - .claude/helpers/swarm-hooks.sh
- [[broadcast_pattern()]] - code - .claude/helpers/swarm-hooks.sh
- [[complete_handoff()]] - code - .claude/helpers/swarm-hooks.sh
- [[get_agents()]] - code - .claude/helpers/swarm-hooks.sh
- [[get_consensus_status()]] - code - .claude/helpers/swarm-hooks.sh
- [[get_messages()]] - code - .claude/helpers/swarm-hooks.sh
- [[get_pattern_broadcasts()]] - code - .claude/helpers/swarm-hooks.sh
- [[get_pending_handoffs()]] - code - .claude/helpers/swarm-hooks.sh
- [[get_stats()_1]] - code - .claude/helpers/swarm-hooks.sh
- [[import_pattern()]] - code - .claude/helpers/swarm-hooks.sh
- [[init_stats()]] - code - .claude/helpers/swarm-hooks.sh
- [[initiate_consensus()]] - code - .claude/helpers/swarm-hooks.sh
- [[initiate_handoff()]] - code - .claude/helpers/swarm-hooks.sh
- [[post_task_swarm_update()]] - code - .claude/helpers/swarm-hooks.sh
- [[pre_task_swarm_context()]] - code - .claude/helpers/swarm-hooks.sh
- [[register_agent()]] - code - .claude/helpers/swarm-hooks.sh
- [[resolve_consensus()]] - code - .claude/helpers/swarm-hooks.sh
- [[send_message()]] - code - .claude/helpers/swarm-hooks.sh
- [[swarm-hooks.sh]] - code - .claude/helpers/swarm-hooks.sh
- [[swarm-hooks.sh script]] - code - .claude/helpers/swarm-hooks.sh
- [[update_stat()]] - code - .claude/helpers/swarm-hooks.sh
- [[vote_consensus()]] - code - .claude/helpers/swarm-hooks.sh

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/Swarm_Hooks_Handoff/Broadcast
SORT file.name ASC
```
