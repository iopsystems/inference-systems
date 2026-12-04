# Weekly cache research report — 2026-06-14

Window (UTC): [2026-06-07 12:00, 2026-06-14 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, GitHub publication for releases).

## Production measurements and empirical studies

### SGLang 0.5.13 enables hierarchical caching for hybrid models

2026-06-13 · The [May 31 report](./weekly-cache-report-2026-05-31.md) covered SGLang 0.5.12.post1, a stability patch. In 0.5.13, SGLang launches HiCache by default for hybrid sliding-window and Mamba models through UnifiedTree, its unified cache tree. Operators can offload their state without enabling a separate hybrid path. The release notes document the default change without isolating its latency effect. [SGLang release notes](https://github.com/sgl-project/sglang/releases/tag/v0.5.13)

## Academic and idea-forward work

### MiniPIC reuses document spans after their position changes

2026-06-11 · MiniPIC stores keys before applying positional encoding. That lets vLLM reuse a document’s cached state when a later prompt puts different text ahead of it. On 2WikiMultihopQA, MiniPIC with interleaved scheduling delivered 49% higher prefill throughput than baseline vLLM. [Paper, first version](https://arxiv.org/abs/2606.13126v1)

## Self-check

A lead on vLLM’s June 12 MiniMax M3 support could not be verified at a primary source and was left out. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [MiniPIC: Flexible Position-Independent Caching in &lt;100LOC](https://arxiv.org/abs/2606.13126v1)
- [SGLang v0.5.13 release notes](https://github.com/sgl-project/sglang/releases/tag/v0.5.13)
