# Weekly cache research report — 2026-08-02

Window (UTC): [2026-07-26 12:00, 2026-08-02 12:00).

## Production measurements and empirical studies

### vLLM serves Kimi K3’s two kinds of cached state

2026-07-27 · Most K3 layers maintain recurrent state of fixed size. Periodic full-attention layers retain token-by-token keys and values. The vLLM team describes how one manager handles both kinds for prefix hits and offload. Its release benchmarks include other engine optimizations, so they do not isolate cache-management speed. [Publisher’s report](https://vllm.ai/blog/2026-07-27-k3)

## Academic and idea-forward work

### Predicting old tokens to decide which ones to evict

2026-07-30 · The authors score an old token by how well the model can predict it from later context. A version that scores only the final layer reduces the cost of refreshing the eviction ranking. Their open-model benchmarks compare output quality with other eviction methods. The result applies to a bounded cache within a request. [Paper, first version](https://arxiv.org/abs/2607.27600v1)

## Self-check

The K3 entry uses the July 27 serving release. The July 22 preview supplies background on its architecture. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [vLLM serves Kimi K3’s two kinds of cached state](https://vllm.ai/blog/2026-07-27-k3)
- [Back from the Future: Key-Value Cache Management by Counter-Causal Surprise](https://arxiv.org/abs/2607.27600v1)
