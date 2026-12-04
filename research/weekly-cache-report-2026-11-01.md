# Weekly cache research report — 2026-11-01

Window (UTC): [2026-10-25 12:00, 2026-11-01 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### FlatCake separates SSD reads from the DRAM queue

2026-10-28 · FlatCake reads KV state directly into a bounded GPU window and gives DRAM and SSD independent queues. On a Claude Code trace with DeepSeek-V4-Flash, the authors report a 94% hit rate under load versus 64% for Mooncake. At one request per second, FlatCake delivered 98,300 tokens per second versus Mooncake’s 61,600, or 1.6 times the total token throughput. [Paper, first version](https://arxiv.org/abs/2610.38355v1)

### HiState stores recurrent checkpoints separately from token KV

2026-10-30 · A hybrid model needs only one matching recurrent checkpoint on a prefix hit. HiState keeps historical checkpoints on SSD and reserves faster memory for token KV. On coding-agent traces, the authors report up to 5.73× faster 99th-percentile time to first token than vLLM-Marconi and 5.44× faster than SGLang-HiCache. The first baseline uses vLLM 0.27.1 with Marconi’s turn-boundary checkpoints and retains cached prefixes on the GPU. [Paper, first version](https://arxiv.org/abs/2610.41508v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [FlatCake: A Flat KVCache Storage Architecture for LLM Serving](https://arxiv.org/abs/2610.38355v1)
- [HiState: Hierarchical Prefix Cache Management for Hybrid LLM Serving in Agentic Workloads](https://arxiv.org/abs/2610.41508v1)
