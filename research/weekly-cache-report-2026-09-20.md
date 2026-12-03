# Weekly cache research report — 2026-09-20

Window (UTC): [2026-09-13 12:00, 2026-09-20 12:00).

## Production measurements and empirical studies

### SGLang measures four-bit KV storage under load

2026-09-16 · The SGLang, Qwen, and NVIDIA teams compared NVFP4 and FP8 caches. At one million tokens, the smaller format admitted two complete requests where FP8 admitted one. Under capacity pressure mean first-token latency fell by 0.74–10.72%, even though quantization added overhead in the prefill tests. [Publisher’s report](https://www.lmsys.org/blog/2026-09-16-nvfp4-kv-cache/)

### PrefixBench-H100 separates cache pressure from scheduler effects

2026-09-17 · The authors varied prefix length, concurrency, suffix diversity, and memory pressure across two serving engines on a single H100. Cache pressure eroded the first-token benefit of prefix reuse. Changing concurrency and output length had little effect on the cache itself, helping distinguish scheduler delays from cache misses. [Paper, first version](https://arxiv.org/abs/2609.19657v1)

## Self-check

The SGLang comparison and the H100 study use different hardware and workloads. Their first-token results are reported separately. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [SGLang measures four-bit KV storage under load](https://www.lmsys.org/blog/2026-09-16-nvfp4-kv-cache/)
- [PrefixBench-H100: Characterizing Prefix Reuse and Time-to-First-Token in H100 LLM Serving](https://arxiv.org/abs/2609.19657v1)
