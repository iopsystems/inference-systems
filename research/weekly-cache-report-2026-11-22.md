# Weekly cache research report — 2026-11-22

Window (UTC): [2026-11-15 12:00, 2026-11-22 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### TripleKV prefetches while an agent waits for a tool

2026-11-18 · TripleKV predicts when a tool call will return and reads the agent’s next prefix from SSD into host memory ahead of that deadline. Across data, web, and coding agents, critical-path SSD reads fell from 45–76% of requests to under 10%. 95th-percentile time to first token fell by up to 49% against vLLM with DRAM and SSD cache tiers. [Paper, first version](https://arxiv.org/abs/2611.25112v1)

### FlatCake expands the comparison to three storage baselines

2026-11-18 · The [November 1 report](./weekly-cache-report-2026-11-01.md) covered the original Mooncake comparison. The revised evaluation includes Mooncake-GDS and Tutti. On the Claude Code trace, FlatCake now reports a 91.6% hit rate versus 71.1% for all three baselines, and up to 2.16× their token throughput. [Revised paper, version 2](https://arxiv.org/abs/2610.38355v2)

### RoCoKV measures compressed decoding on a reasoning benchmark

2026-11-19 · The authors integrated their compression method into vLLM’s paged cache so they could measure end-to-end serving. On AIME25 with DeepSeek-R1-Distill-Llama-8B, they report 38% more throughput than a full KV cache. The result is specific to that reasoning workload and model. [Paper, first version](https://arxiv.org/abs/2611.25433v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [TripleKV: Predict, Prefetch, Protect -- KV Cache Management for AI Agents](https://arxiv.org/abs/2611.25112v1)
- [RoCoKV: Accelerating LLM Inference Serving through Uncertainty and Redundancy Aware KV Cache Compression](https://arxiv.org/abs/2611.25433v1)
- [A Flat KV Cache Storage Architecture for LLM Serving (v2)](https://arxiv.org/abs/2610.38355v2)
