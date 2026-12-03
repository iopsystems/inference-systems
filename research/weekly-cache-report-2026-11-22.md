# Weekly cache research report — 2026-11-22

Window (UTC): [2026-11-15 12:00, 2026-11-22 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### TripleKV prefetches while an agent waits for a tool

2026-11-18 · TripleKV predicts when a tool call will return and reads the agent’s next prefix from SSD into host memory ahead of that deadline. Across data, web, and coding agents, critical-path SSD reads fell from 45–76% of requests to under 10%. 95th-percentile time to first token fell by up to 49% against vLLM with DRAM and SSD cache tiers. [Paper, first version](https://arxiv.org/abs/2611.25112v1)

### FlatCake expands the comparison to three storage baselines

2026-11-18 · The [November 1 report](./weekly-cache-report-2026-11-01.md) covered the original Mooncake comparison. The revision adds Mooncake-GDS, which reads through GPUDirect Storage, and Tutti, an SSD-direct store covered in the [May 17 report](./weekly-cache-report-2026-05-17.md). On the Claude Code trace with DeepSeek-V4-Flash, the revised evaluation reports a 91.6% hit rate for FlatCake, compared with 94% in v1. Under load, each of the three baselines reached a 71.1% delivered hit rate. FlatCake delivers up to 2.16× their token throughput. [Revised paper, version 2](https://arxiv.org/abs/2610.38355v2)

### RoCoKV measures compressed decoding on a reasoning benchmark

2026-11-19 · RoCoKV prunes more aggressively when a reasoning model is confident and discounts tokens similar to its recent reasoning. On AIME25 with DeepSeek-R1-Distill-Llama-8B in vLLM, the authors measured 38% more throughput than with a full cache at a 512-token budget. In a separate accuracy test with a larger budget averaging 649 tokens, RoCoKV scored 23.75%, 7.5 percentage points below the full cache. [Paper, first version](https://arxiv.org/abs/2611.25433v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [TripleKV: Predict, Prefetch, Protect -- KV Cache Management for AI Agents](https://arxiv.org/abs/2611.25112v1)
- [RoCoKV: Accelerating LLM Inference Serving through Uncertainty and Redundancy Aware KV Cache Compression](https://arxiv.org/abs/2611.25433v1)
- [A Flat KV Cache Storage Architecture for LLM Serving (v2)](https://arxiv.org/abs/2610.38355v2)
