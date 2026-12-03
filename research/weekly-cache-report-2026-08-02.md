# Weekly cache research report — 2026-08-02

Window (UTC): [2026-07-26 12:00, 2026-08-02 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### vLLM serves Kimi K3’s two kinds of cached state

2026-07-27 · Most K3 layers maintain recurrent state of fixed size. Periodic full-attention layers retain token-by-token keys and values. A single hybrid KV-cache manager holds both kinds side by side. vLLM offloads them to Mooncake through its existing KV Connector APIs. The headline 3.14× speedup measures speculative decoding. [vLLM blog post](https://vllm.ai/blog/2026-07-27-k3)

## Academic and idea-forward work

### Predicting old tokens to decide which ones to evict

2026-07-30 · The authors score an old token by how well the model can predict it from later context. A version that scores only the final layer reduces the cost of refreshing the eviction ranking. Their open-model benchmarks compare output quality with other eviction methods. [Paper, first version](https://arxiv.org/abs/2607.27600v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Kimi K3 Is Here: Efficient Day-0 Support on vLLM](https://vllm.ai/blog/2026-07-27-k3)
- [Back from the Future: Key-Value Cache Management by Counter-Causal Surprise](https://arxiv.org/abs/2607.27600v1)
