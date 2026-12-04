# Weekly cache research report — 2026-06-21

Window (UTC): [2026-06-14 12:00, 2026-06-21 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, GitHub publication for releases).

## Production measurements and empirical studies

### vLLM 0.23.0 adds an object-storage tier

2026-06-15 · Building on [vLLM 0.21.0’s offloading integration](./weekly-cache-report-2026-05-17.md), vLLM adds a storage option. The offloading framework can retain KV blocks in an object store after they leave GPU memory. The new `on_new_request` hook sets the offload policy for each request. The release establishes availability and gives no isolated benchmark for the object-storage tier. [vLLM release notes](https://github.com/vllm-project/vllm/releases/tag/v0.23.0)

## Academic and idea-forward work

### SwiftCache borrows idle memory from neighboring models

2026-06-15 · A model served on GPUs with idle memory can donate that memory to hold the reusable prefixes of a high-demand model. SwiftCache retrieves them over NVLink and keeps only the active layer’s state local. In multi-turn workload tests against vLLM and SGLang, the authors report up to a 69% reduction in 99th-percentile time to first token. [Paper, first version](https://arxiv.org/abs/2606.16135v1)

## Self-check

GitHub dates vLLM 0.23.0 to June 15 at 05:27 UTC. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [SwiftCache: Efficient LLM Serving for Multi-turn Conversations with Heterogeneous KV Cache Sharing](https://arxiv.org/abs/2606.16135v1)
- [vLLM v0.23.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.23.0)
