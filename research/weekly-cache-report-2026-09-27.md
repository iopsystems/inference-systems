# Weekly cache research report — 2026-09-27

Window (UTC): [2026-09-20 12:00, 2026-09-27 12:00).

## Production measurements and empirical studies

### WEKA and Nebius replay eight hours of coding traffic

2026-09-24 · The [June 7 report](./weekly-cache-report-2026-06-07.md) covered WEKA’s shared cache on Oracle Cloud. Nebius and WEKA now report an eight-hour DeepSeek-V4-Pro replay on HGX B300. Adding the shared tier raised the hit rate from 40% to 93% and served 2.4× as many requests on the same node. [Publisher’s report](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300)

### KVSET estimates the memory needed for a target hit rate

2026-09-23 · KVSET counts how many distinct pages a workload touches between uses of a cache page. That lets it estimate the hit rate at many capacities in one pass and account for all pages in a prefix. The authors compared its predictions with production traces and measurements from deployed caches. [Paper, first version](https://arxiv.org/abs/2609.27746v1)

### RR-Evict retains partial histories for idle agents

2026-09-26 · When the cache fills, RR-Evict cycles through idle agents and removes a chunk from each history’s tail. Returning agents can still reuse the surviving prefix. In SGLang tests on conversational and coding workloads, the authors report up to 75.4% lower 99th-percentile first-token latency than least-recently-used eviction. [Paper, first version](https://arxiv.org/abs/2609.32278v1)

## Self-check

Both papers have first submissions in this window. Capacity estimation and eviction policy are distinct contributions. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [WEKA and Nebius replay eight hours of coding traffic](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300)
- [The KV Cache Working Set: Online Capacity Planning for LLM Inference Systems](https://arxiv.org/abs/2609.27746v1)
- [RR-Evict: Fine-Grained Prefix Cache Eviction beyond LRU for Agentic LLM Serving](https://arxiv.org/abs/2609.32278v1)
