# Weekly cache research report — 2026-08-02

Window (UTC): [2026-07-26 12:00, 2026-08-02 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### vLLM serves Kimi K3’s two kinds of cached state

2026-07-27 · Most K3 layers maintain recurrent state of fixed size. Periodic full-attention layers retain token-by-token keys and values. A hybrid KV-cache manager new in vLLM core holds both kinds of state. vLLM offloads them to Mooncake through its existing KV Connector APIs. The post gives no cache or offload measurement. Its 3.14× speedup, from 118 to 370 tokens per second for a single user, comes from speculative decoding. [vLLM blog post](https://vllm.ai/blog/2026-07-27-k3)

## Academic and idea-forward work

### Predicting old tokens to decide which ones to evict

2026-07-30 · The authors score an old token by how well the model can predict it from later context. A version that scores only the final layer reduces the cost of refreshing the eviction ranking. On MATH500 with Qwen2.5-7B and a 512-token cache budget, the full counter-causal method scored 74.4%, the fast variant 73.6%, and H2O eviction 76.2%. On an RTX 4090 in FP16, the final-layer approximation cut mean refresh time from 54 to 7.9 ms over five runs with a synthetic 512-token cache. [Paper, first version](https://arxiv.org/abs/2607.27600v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Kimi K3 Is Here: Efficient Day-0 Support on vLLM](https://vllm.ai/blog/2026-07-27-k3)
- [Back from the Future: Key-Value Cache Management by Counter-Causal Surprise](https://arxiv.org/abs/2607.27600v1)
