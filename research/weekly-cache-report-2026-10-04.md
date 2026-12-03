# Weekly cache research report — 2026-10-04

Window (UTC): [2026-09-27 12:00, 2026-10-04 12:00).

## Academic and idea-forward work

### Reusing KV state on a mobile inference processor

2026-09-28 · A static execution graph makes variable-length cached spans awkward to reuse. The authors group spans to limit padding and overlap loading and repositioning cached keys with execution on the mobile processor. Their on-device tests report 40–60% lower time to first token against no-reuse and prefix-only baselines. [Paper, first version](https://arxiv.org/abs/2609.34727v1)

### SparseEngine resumes decoding after KV eviction

2026-09-30 · SparseEngine records the retained history so a method that discarded KV entries can resume on a later request. The engine also lets a caller prune selected parts of a prefix while still matching the logical prompt. The authors report more than 2× end-to-end speedup on their agent benchmarks. [Paper, first version](https://arxiv.org/abs/2609.39068v1)

## Self-check

Both papers first appeared in the last days of September, before the October cutoff. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [Dynamic Flow, Static Graph: KV Cache Reuse for Efficient LLM Serving on Mobile NPUs](https://arxiv.org/abs/2609.34727v1)
- [SparseEngine: Sparse-First Inference Engine](https://arxiv.org/abs/2609.39068v1)
