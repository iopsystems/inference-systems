# Weekly cache research report — 2026-06-14

Window (UTC): [2026-06-07 12:00, 2026-06-14 12:00).

## Production measurements and empirical studies

### SGLang 0.5.13 enables hierarchical caching for hybrid models

2026-06-13 · Since the [May 31 report on SGLang 0.5.12.post1](./weekly-cache-report-2026-05-31.md), the hybrid-model default has changed. SGLang now launches HiCache by default for hybrid sliding-window and Mamba models through its unified cache tree. Operators can offload their state without enabling a separate hybrid path. The release notes document the default change without isolating its latency effect. [Release notes](https://github.com/sgl-project/sglang/releases/tag/v0.5.13)

## Academic and idea-forward work

### MiniPIC reuses document spans after their position changes

2026-06-11 · MiniPIC stores keys before applying positional encoding. That lets vLLM reuse a document’s cached state when a later prompt puts different text ahead of it. On 2WikiMultihopQA, the authors measured 49% higher prefill throughput than baseline vLLM with interleaved scheduling. [Paper, first version](https://arxiv.org/abs/2606.13126v1)

## Self-check

SGLang published its release June 13. vLLM 0.23.0 appeared after this cutoff. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [MiniPIC paper and submission history](https://arxiv.org/abs/2606.13126v1)
- [SGLang 0.5.13 enables hierarchical caching for hybrid models](https://github.com/sgl-project/sglang/releases/tag/v0.5.13)
