# Weekly cache research report — 2026-07-26

Window (UTC): [2026-07-19 12:00, 2026-07-26 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### C²KV composes compressed spans without changing the base model

2026-07-20 · A separately trained extractor converts spans into compressed KV representations that can be concatenated when a request arrives. That makes independently prepared text reusable in new combinations. On seven LongBench tasks, the authors compared time to first token against recomputing the entire prompt and other reuse methods. The abstract reports up to 17× faster inference on long contexts without identifying the model, comparator, or timing metric for that figure. [Paper, first version](https://arxiv.org/abs/2607.17715v1)

### HiKV filters both tokens and elements within tokens

2026-07-24 · HiKV first removes low-importance tokens, then loads selected elements of each surviving token. A hardware sorter serves both stages. The authors synthesized the accelerator design and modeled decoding and DRAM access on the same simulated hardware for every method. With 4,096-token prompts and one request at a time, they selected compression settings that kept the average task score within 1% of the uncompressed FP16 baseline. On Mistral-7B they report 7.95× faster modeled decoding than that baseline. The abstract attributes the same figure to attention computation alone. [Paper, first version](https://arxiv.org/abs/2607.22389v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [C²KV: Compressed and Composable KV Cache Reuse for Efficient LLM Inference](https://arxiv.org/abs/2607.17715v1)
- [HiKV: Hierarchical Importance-Aware KV Cache with Hardware Acceleration for LLM Decoding](https://arxiv.org/abs/2607.22389v1)
