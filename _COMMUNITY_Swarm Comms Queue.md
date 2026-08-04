---
type: community
cohesion: 0.32
members: 14
---

# Swarm Comms Queue

**Cohesion:** 0.32 - loosely connected
**Members:** 14 nodes

## Members
- [[batch_add()]] - code - .claude/helpers/swarm-comms.sh
- [[batch_flush()]] - code - .claude/helpers/swarm-comms.sh
- [[batch_flush_all()]] - code - .claude/helpers/swarm-comms.sh
- [[broadcast_pattern_async()]] - code - .claude/helpers/swarm-comms.sh
- [[enqueue()]] - code - .claude/helpers/swarm-comms.sh
- [[get_comms_stats()]] - code - .claude/helpers/swarm-comms.sh
- [[pool_acquire()]] - code - .claude/helpers/swarm-comms.sh
- [[pool_init()]] - code - .claude/helpers/swarm-comms.sh
- [[pool_release()]] - code - .claude/helpers/swarm-comms.sh
- [[process_queue()]] - code - .claude/helpers/swarm-comms.sh
- [[start_consensus_async()]] - code - .claude/helpers/swarm-comms.sh
- [[swarm-comms.sh]] - code - .claude/helpers/swarm-comms.sh
- [[swarm-comms.sh script]] - code - .claude/helpers/swarm-comms.sh
- [[vote_async()]] - code - .claude/helpers/swarm-comms.sh

## Live Query (requires Dataview plugin)

```dataview
TABLE source_file, type FROM #community/Swarm_Comms_Queue
SORT file.name ASC
```
