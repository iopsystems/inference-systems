# Weekly cache research report — 2026-11-22

Window (UTC): [2026-11-15 12:00, 2026-11-22 12:00).

## Production measurements and empirical studies

### TripleKV prefetches while an agent waits for a tool

2026-11-18 · TripleKV predicts when a tool call will return and reads the agent’s next prefix from SSD into host memory ahead of that deadline. Across data, web, and coding agents, critical-path SSD reads fell from 45–76% of requests to under 10%. Tail time to first token fell by up to 49% against vLLM with DRAM and SSD cache tiers. [Paper, first version](https://arxiv.org/abs/2611.25112v1)

### RoCoKV measures compressed decoding on a reasoning benchmark

2026-11-19 · The authors integrated their compression method into vLLM’s paged cache so they could measure end-to-end serving. On AIME25 with DeepSeek-R1-Distill-Llama-8B, they report 38% more throughput than a full KV cache. The result is specific to that reasoning workload and model. [Paper, first version](https://arxiv.org/abs/2611.25433v1)

## Self-check

The preprints first appeared November 18 and 19. The SSD-prefetch and compressed-decoding results have different baselines. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [TripleKV: Predict, Prefetch, Protect -- KV Cache Management for AI Agents](https://arxiv.org/abs/2611.25112v1)
- [RoCoKV: Accelerating LLM Inference Serving through Uncertainty and Redundancy Aware KV Cache Compression](https://arxiv.org/abs/2611.25433v1)
