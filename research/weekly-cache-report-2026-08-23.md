# Weekly cache research report — 2026-08-23

Window (UTC): [2026-08-16 12:00, 2026-08-23 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### LMCache encrypts the durable copy of KV state

2026-08-19 · The [earlier LMCache report](./weekly-cache-report-2026-04-21.md) described moving KV beyond individual engines. LMCache now applies authenticated encryption between host memory and durable storage. Host and GPU copies remain readable by the serving process. The authors report 29 extra bytes per stored chunk. They cite roughly 4–8 GB/s per core for AES-128-GCM on processors with AES-NI. The post gives no workload measurement of LMCache throughput or latency with encryption enabled. [LMCache blog post](https://blog.lmcache.ai/en/2026/08/19/encrypt-kv-cache-at-rest-lmcache/)

## Academic and idea-forward work

### CacheRoute balances prefix affinity against queueing

2026-08-20 · CacheRoute periodically assigns frequently reused keys to servers based on expected load. On the main semi-synthetic workload, Llama-3.3-70B in FP8 on 60 H100 GPUs sustained 176 queries per second with CacheRoute under a 3.5-second 99th-percentile time-to-first-token target. That was 2.3 times the 76 queries per second sustained by Preble, the strongest of five baselines. On two Qwen3-32B workloads, CacheRoute raised the cache hit rate by only 8–11 percentage points, too little to offset the uneven load it created. On one it reached half the capacity of a cache-blind load balancer at the 3.5-second target. On the other it tied that balancer at a 5-second target. [Paper, first version](https://arxiv.org/abs/2608.19677v1)

### ReCache prepares tool schemas once for reuse by agents

2026-08-20 · ReCache encodes reusable tool descriptions separately, then selects the fields needed for each invocation. Across seven public tool-use datasets, its resource-wise attention test achieved an invocation F1 score of 82.3% versus 82.4% for dense attention, while improving first-token latency by 3.655×. [Paper, first version](https://arxiv.org/abs/2608.19662v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Encrypting KV cache at rest using LMCache](https://blog.lmcache.ai/en/2026/08/19/encrypt-kv-cache-at-rest-lmcache/)
- [CacheRoute: Planned Prefix-Affinity Routing for Large-Scale LLM Serving](https://arxiv.org/abs/2608.19677v1)
- [ReCache: Efficient KV Cache Reuse and Compression for Tool-Augmented LLM Agents](https://arxiv.org/abs/2608.19662v1)
