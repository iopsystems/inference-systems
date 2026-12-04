# Weekly cache research report — 2026-07-05

Window (UTC): [2026-06-28 12:00, 2026-07-05 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, GitHub publication for releases).

## Production measurements and empirical studies

### vLLM 0.24.0 changes hybrid-cache admission

2026-06-29 · Following [vLLM 0.23.0’s object-storage tier](./weekly-cache-report-2026-06-21.md), vLLM added a Marconi-style admission policy for deciding which hybrid prefixes earn cache space and a watermark to reduce preemptions. The release also batches lookups across tiers asynchronously. Its cache changelog gives no per-feature latency figure. [vLLM release notes](https://github.com/vllm-project/vllm/releases/tag/v0.24.0)

## Academic and idea-forward work

### SeKV restores detail from host memory during decoding

2026-06-30 · SeKV keeps a summary of each span on the GPU and a low-rank representation on the CPU. The decoder can expand a span when a later token needs its details. At 128K context, the authors measured 53.3% less GPU memory than full KV caching. The design trades GPU residency for host storage and selective reconstruction. [Paper, first version](https://arxiv.org/abs/2606.31145v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [vLLM v0.24.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.24.0)
- [SeKV: Resolution-Adaptive KV Cache with Hierarchical Semantic Memory for Long-Context LLM Inference](https://arxiv.org/abs/2606.31145v1)
