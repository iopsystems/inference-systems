# Weekly cache research report — 2026-08-09

Window (UTC): [2026-08-02 12:00, 2026-08-09 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### vLLM measures long-context throughput with decode context parallelism

2026-08-07 · Tensor parallelism alone can duplicate cache data once there are more GPUs than KV heads. Decode context parallelism splits the cached sequence across GPUs so the freed memory can hold more concurrent requests. The [May 17 report](./weekly-cache-report-2026-05-17.md) noted support for decode context parallelism. The August post measures recent improvements on Kimi K2.6 in NVFP4 on one node with eight B200 GPUs. With median input length around 67,000 tokens and outputs around 400 tokens, tensor parallelism alone filled KV memory at 64 concurrent requests and plateaued near 1,863 tokens per second per GPU. Decode context parallelism reached 6,091 tokens per second per GPU at 512 concurrent requests with KV memory 82% full. The team identifies Kimi K3 measurements as future work. [vLLM blog post](https://vllm.ai/blog/2026-08-07-decode-context-parallelism)

## Academic and idea-forward work

### PrefixShield tracks which tenant admitted a prefix

2026-08-03 · A brief burst of one-use prefixes can evict another tenant’s reusable blocks. PrefixShield keeps track of which tenant consumed capacity so that eviction can reclaim that tenant’s share. Under one-touch pollution, the authors report a 9.39 percentage-point improvement in the victim’s hit rate over least-recently-used eviction across their runs. [Paper, first version](https://arxiv.org/abs/2608.01657v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Preserving Admission Responsibility in Multi-Tenant Large Language Model Prefix Caches](https://arxiv.org/abs/2608.01657v1)
- [Efficient Decode Context Parallelism with vLLM for Long Context Workloads](https://vllm.ai/blog/2026-08-07-decode-context-parallelism)
