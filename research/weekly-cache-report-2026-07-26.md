# Weekly cache research report — 2026-07-26

Window (UTC): [2026-07-19 12:00, 2026-07-26 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### C²KV composes compressed spans without changing the base model

2026-07-20 · A separately trained extractor converts spans into compressed KV representations that can be concatenated when a request arrives. That makes independently prepared text reusable in new combinations. Across long-context benchmarks, the authors report up to 17× inference speedup. [Paper, first version](https://arxiv.org/abs/2607.17715v1)

### HiKV filters both tokens and elements within tokens

2026-07-24 · HiKV first removes low-importance tokens, then loads selected elements of each surviving token. A hardware sorter serves both stages. The authors report up to 7.95× faster attention computation against the uncompressed baseline. The result covers the attention operation rather than a full serving workload. [Paper, first version](https://arxiv.org/abs/2607.22389v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [C²KV: Compressed and Composable KV Cache Reuse for Efficient LLM Inference](https://arxiv.org/abs/2607.17715v1)
- [HiKV: Hierarchical Importance-Aware KV Cache with Hardware Acceleration for LLM Decoding](https://arxiv.org/abs/2607.22389v1)
