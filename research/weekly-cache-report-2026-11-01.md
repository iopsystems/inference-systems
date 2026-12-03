# Weekly cache research report — 2026-11-01

Window (UTC): [2026-10-25 12:00, 2026-11-01 12:00).

## Production measurements and empirical studies

### FlatCake separates SSD reads from the DRAM queue

2026-10-28 · FlatCake reads KV state directly into a bounded GPU window and gives DRAM and SSD independent queues. On a Claude Code trace with DeepSeek-V4-Flash, the authors report a 94% hit rate under load versus 64% for Mooncake. At peak load they also measured 1.6× token throughput. [Paper, first version](https://arxiv.org/abs/2610.38355v1)

### HiState stores recurrent checkpoints separately from token KV

2026-10-30 · A hybrid model needs only one matching recurrent checkpoint on a prefix hit. HiState keeps historical checkpoints on SSD and reserves faster memory for token KV. On coding-agent traces its vLLM prototype reduced 99th-percentile first-token latency by up to 5.73× versus vLLM-Marconi. [Paper, first version](https://arxiv.org/abs/2610.41508v1)

## Self-check

FlatCake and HiState first appeared October 28 and 30. Their experiments target different storage bottlenecks. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [FlatCake: A Flat KVCache Storage Architecture for LLM Serving](https://arxiv.org/abs/2610.38355v1)
- [HiState: Hierarchical Prefix Cache Management for Hybrid LLM Serving in Agentic Workloads](https://arxiv.org/abs/2610.41508v1)
