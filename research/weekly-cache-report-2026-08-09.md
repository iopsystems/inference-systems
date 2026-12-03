# Weekly cache research report — 2026-08-09

Window (UTC): [2026-08-02 12:00, 2026-08-09 12:00).

## Production measurements and empirical studies

### PrefixShield tracks which tenant admitted a prefix

2026-08-03 · A brief burst of one-use prefixes can evict another tenant’s reusable blocks. PrefixShield keeps track of which tenant consumed capacity so that eviction can reclaim that tenant’s share. Under one-touch pollution, the authors report a 9.39 percentage-point improvement in the victim’s hit rate over least-recently-used eviction across their runs. [Paper, first version](https://arxiv.org/abs/2608.01657v1)

### vLLM partitions the decode cache across context positions

2026-08-07 · Tensor parallelism alone can duplicate cache data once there are more GPUs than KV heads. Decode context parallelism splits the cached sequence across GPUs so the freed memory can hold more concurrent requests. The team benchmarks long-context serving and identifies Kimi K3 measurements as future work. [Publisher’s report](https://vllm.ai/blog/2026-08-07-decode-context-parallelism)

## Self-check

The vLLM item is the August 7 engineering study. Its date is independent of the earlier engine release. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [Preserving Admission Responsibility in Multi-Tenant Large Language Model Prefix Caches](https://arxiv.org/abs/2608.01657v1)
- [vLLM partitions the decode cache across context positions](https://vllm.ai/blog/2026-08-07-decode-context-parallelism)
