# Weekly cache research report — 2026-06-28

Window (UTC): [2026-06-21 12:00, 2026-06-28 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### CompressKV gives different layers different eviction budgets

2026-06-23 · CompressKV uses semantic retrieval to select cached context and estimates how much error eviction introduces at each layer. On LongBench question answering, the authors retained over 97% of the full-cache score with 3% of the cache. That result measures answer quality at a memory budget. [Paper, first version](https://arxiv.org/abs/2606.24467v1)

### EpiKV scores token eviction without storing an attention matrix

2026-06-25 · EpiKV uses changes in a model’s internal representation to identify tokens worth retaining. At a 4,096-token cache budget the authors report 72% on MATH-500, compared with 71% for ThinKV. The signal can be collected during a forward pass without materializing attention scores. [Paper, first version](https://arxiv.org/abs/2606.26472v1)

## Self-check

A lead on a June 25 Dragonfly release post could not be verified on the project’s site and was left out. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [CompressKV: Semantic-Retrieval-Guided KV-Cache Compression for Resource-Efficient Long-Context LLM Inference](https://arxiv.org/abs/2606.24467v1)
- [Epiphany-Aware KV Cache Eviction Without the Attention Matrix](https://arxiv.org/abs/2606.26472v1)
