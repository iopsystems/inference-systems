# Weekly cache research report — 2026-07-19

Window (UTC): [2026-07-12 12:00, 2026-07-19 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, public proceedings release for the OSDI paper).

## Academic and idea-forward work

### S4-FIFO uses a learned model to set S3-FIFO's parameters

2026-07-13 · The OSDI paper "Learning-Augmented Heuristics" trains a model on 4,140 production traces to set the cache-level parameters of a FIFO-based eviction policy. The data path keeps the policy's simple reads and writes. On 1,035 evaluation traces, the authors' S4-FIFO improved mean efficiency, by their metric, 26% over S3-FIFO and 8% over 3L-Cache. [OSDI paper](https://www.usenix.org/conference/osdi26/presentation/xia)

### Token roles can bias an eviction policy

2026-07-14 · To test whether eviction preserves the answer to a question about nested JSON, the author allocated SnapKV’s retention budget by token role. With 5–20% of the cache, this closed 63–98% of the exact-match accuracy gap between H2O eviction and the full cache. Matching the downstream accuracy of parser-provided role labels with a learned labeler remains open. [Paper, first version](https://arxiv.org/abs/2607.13205v1)

### Reserving cache space when output length is unknown

2026-07-18 · Under-reserving memory can force a server to interrupt generation. Over-reserving leaves capacity idle. The authors jointly choose reservations, routing, and GPU parallelism using uncertainty in output length. In production-trace replay they report up to 56% lower cost than fixed-quantile reservations with competitive tail latency. [Paper, first version](https://arxiv.org/abs/2607.16892v1)

## Self-check

USENIX opened the [OSDI proceedings](https://www.usenix.org/conference/osdi26/technical-sessions) to the public on July 13. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Learning-Augmented Heuristics: Simple Yet Smart, Robust and Interpretable Cache Eviction](https://www.usenix.org/conference/osdi26/presentation/xia)
- [Adaptive Filtering of the KV Cache: Diagnosing and Correcting Structural-Role Bias in LLM Inference](https://arxiv.org/abs/2607.13205v1)
- [Robust KV Cache Management for LLM Serving under Output Token Length Uncertainty](https://arxiv.org/abs/2607.16892v1)
