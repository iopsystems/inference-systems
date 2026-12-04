# Weekly cache research report — 2026-09-27

Window (UTC): [2026-09-20 12:00, 2026-09-27 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### WEKA and Nebius replay eight hours of coding traffic

2026-09-24 · The [June 7 report](./weekly-cache-report-2026-06-07.md) covered WEKA’s shared cache on Oracle Cloud. Nebius and WEKA now report an eight-hour DeepSeek-V4-Pro replay on HGX B300. Both runs used one eight-GPU node, the same vLLM stack, and 512 active sessions. Adding the shared tier raised the hit rate from 40% with GPU memory alone to 93%. Over eight hours the node served 55,694 requests versus 23,015, or 2.4 times as many. With the shared tier, 97% of requests produced their first token within five seconds, versus 44% with GPU memory alone. [Nebius benchmark report](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300)

## Academic and idea-forward work

### KVSET estimates the memory needed for a target hit rate

2026-09-23 · KVSET counts how many distinct pages a workload touches between uses of a cache page. That lets it estimate the hit rate at many capacities in one pass and account for all pages in a prefix. On 10,000 requests from the authors’ internal coding-agent service, predicted hit rates closely tracked those measured with SGLang and Mooncake at the tested capacities. Figure 3 plots the comparison without reporting a numerical prediction error. In a 24,000-request trace, KVSET estimated that 1 TiB would preserve the unlimited-cache hit rate for 95% of requests and 5 TiB for 99%. [Paper, first version](https://arxiv.org/abs/2609.27746v1)

### RR-Evict retains partial histories for idle agents

2026-09-26 · When the cache fills, RR-Evict cycles through idle agents and removes a chunk from each history’s tail. Returning agents can still reuse the surviving prefix. In SGLang tests on conversational and coding workloads, the authors report up to 75.4% lower 99th-percentile first-token latency than least-recently-used eviction. [Paper, first version](https://arxiv.org/abs/2609.32278v1)

## Self-check

A lead on a September 22 LMCache raw-block post could not be verified on the project’s site and was left out. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Nebius and WEKA benchmark distributed KV cache for agentic inference on NVIDIA HGX B300](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300)
- [The KV Cache Working Set: Online Capacity Planning for LLM Inference Systems](https://arxiv.org/abs/2609.27746v1)
- [RR-Evict: Fine-Grained Prefix Cache Eviction beyond LRU for Agentic LLM Serving](https://arxiv.org/abs/2609.32278v1)
