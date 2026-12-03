# Weekly cache research report — 2026-07-05

Window (UTC): [2026-06-28 12:00, 2026-07-05 12:00).

## Production measurements and empirical studies

### vLLM 0.24.0 changes hybrid-cache admission

2026-06-29 · Following the [June 21 offloading release](./weekly-cache-report-2026-06-21.md), vLLM added a policy for deciding which hybrid prefixes earn cache space and a watermark to reduce preemptions. The release also batches lookups across tiers asynchronously. Its cache changelog gives no per-feature latency figure. [Release notes](https://github.com/vllm-project/vllm/releases/tag/v0.24.0)

## Academic and idea-forward work

### SeKV restores detail from host memory during decoding

2026-06-30 · SeKV keeps a summary of each span on the GPU and a low-rank representation on the CPU. The decoder can expand a span when a later token needs its details. At 128K context, the authors measured 53.3% less GPU memory than full KV caching. The design trades GPU residency for host storage and selective reconstruction. [Paper, first version](https://arxiv.org/abs/2606.31145v1)

## Self-check

The vLLM release timestamp is June 29. The June 30 arXiv submission falls in the same week. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [vLLM 0.24.0 changes hybrid-cache admission](https://github.com/vllm-project/vllm/releases/tag/v0.24.0)
- [SeKV: Resolution-Adaptive KV Cache with Hierarchical Semantic Memory for Long-Context LLM Inference](https://arxiv.org/abs/2606.31145v1)
