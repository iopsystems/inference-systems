# Weekly cache research report — 2026-06-21

Window (UTC): [2026-06-14 12:00, 2026-06-21 12:00).

## Production measurements and empirical studies

### vLLM 0.23.0 adds an object-storage tier

2026-06-15 · Building on the [May 17 offloading release](./weekly-cache-report-2026-05-17.md), vLLM adds a storage option. After a request’s KV blocks leave GPU memory, a connector can keep them in an object store for later reuse. A new per-request hook lets the connector decide which requests to offload. The release establishes availability and gives no isolated benchmark for the object-storage tier. [Release notes](https://github.com/vllm-project/vllm/releases/tag/v0.23.0)

## Academic and idea-forward work

### SwiftCache borrows idle memory from neighboring models

2026-06-15 · A model with spare GPU memory can hold another model’s reusable prefixes. SwiftCache retrieves them over NVLink and keeps only the active layer’s state local. In multi-turn workload tests against vLLM and SGLang, the authors report up to a 69% reduction in 99th-percentile time to first token. [Paper, first version](https://arxiv.org/abs/2606.16135v1)

## Self-check

The vLLM release record dates 0.23.0 to June 15. Some draft reports used June 13. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [SwiftCache: Efficient LLM Serving for Multi-turn Conversations with Heterogeneous KV Cache Sharing](https://arxiv.org/abs/2606.16135v1)
- [vLLM 0.23.0 adds an object-storage tier](https://github.com/vllm-project/vllm/releases/tag/v0.23.0)
