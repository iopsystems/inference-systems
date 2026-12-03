# Weekly cache research report — 2026-10-04

Window (UTC): [2026-09-27 12:00, 2026-10-04 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### EpiKV explains why reasoning runs exhaust their token budget

2026-09-27 · The [June 28 report](./weekly-cache-report-2026-06-28.md) gave EpiKV’s original MATH-500 result. In the revised paper the authors trace much of the accuracy loss under eviction to generations that loop until they reach the length limit. They combine changes in hidden state with recent query–key relevance and evaluate the policy in vLLM. [Revised paper, version 3](https://arxiv.org/abs/2606.26472v3)

### Reusing KV state on a mobile inference processor

2026-09-28 · A static execution graph makes variable-length cached spans awkward to reuse. The authors group spans to limit padding and overlap loading and repositioning cached keys with execution on the mobile processor. Their on-device tests report 40–60% lower time to first token against no-reuse and prefix-only baselines. [Paper, first version](https://arxiv.org/abs/2609.34727v1)

### SparseEngine resumes decoding after KV eviction

2026-09-30 · SparseEngine records the retained history so a method that discarded KV entries can resume on a later request. The engine also lets a caller prune selected parts of a prefix while still matching the logical prompt. The authors report more than 2× end-to-end speedup on their agent benchmarks. [Paper, first version](https://arxiv.org/abs/2609.39068v1)

## Self-check

EpiKV v3 was submitted September 27 at 16:54 UTC, after that day’s noon cutoff. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [EpiKV: Epiphany-Aware KV Cache Eviction Without the Attention Matrix (v3)](https://arxiv.org/abs/2606.26472v3)
- [Dynamic Flow, Static Graph: KV Cache Reuse for Efficient LLM Serving on Mobile NPUs](https://arxiv.org/abs/2609.34727v1)
- [SparseEngine: Sparse-First Inference Engine](https://arxiv.org/abs/2609.39068v1)
