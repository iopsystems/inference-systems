# Weekly cache research report — 2026-07-19

Window (UTC): [2026-07-12 12:00, 2026-07-19 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, public proceedings release for the OSDI paper).

## Academic and idea-forward work

### S4-FIFO uses a learned model to set S3-FIFO's parameters

2026-07-13 · The authors trained S4-FIFO on 4,140 production traces. S3-FIFO admits new objects to a small first-in, first-out queue, promotes reused objects to a main queue, and remembers recent evictions in a ghost queue. S4-FIFO’s model sets the sizes of the small and ghost queues, the access counts needed for promotion from either queue, and the fraction of the small queue where repeat hits do not increment the count. The authors measure the fraction of FIFO’s misses an eviction policy avoids. Across 1,035 evaluation traces with cache capacity set to 10% of each trace’s working set, S4-FIFO’s mean miss-ratio reduction was 26% greater than S3-FIFO’s and 8% greater than 3L-Cache’s. The latter learns how far in the future each object will be reused. [OSDI paper](https://www.usenix.org/conference/osdi26/presentation/xia)

### Token roles can bias an eviction policy

2026-07-14 · On Llama-3.1-8B-Instruct, the author used labels from a JSON parser to split SnapKV’s retention budget by each token’s structural role. On questions about values in nested JSON, with 5–20% of the cache, the fraction of answers matching exactly was 0.56–0.86. H2O eviction scored 0.00–0.02 and the full cache scored 0.88. The policy closed 63–98% of the gap between H2O and the full cache. Matching the parser-labeled result with a learned labeler remains open. [Paper, first version](https://arxiv.org/abs/2607.13205v1)

### Reserving cache space when output length is unknown

2026-07-18 · Under-reserving memory can force a server to interrupt generation. Over-reserving leaves capacity idle. The authors jointly choose reservations, routing, and GPU parallelism using uncertainty in output length. In trace-driven evaluation on BurstGPT, Azure, and ShareGPT workloads, they report up to 56% lower cost than reserving memory at a fixed percentile of observed output lengths. When preemption cost ten times as much as unused capacity, reserving at the 90th percentile gave 0.7% lower 99th-percentile latency than the adaptive method. [Paper, first version](https://arxiv.org/abs/2607.16892v1)

## Self-check

USENIX opened the [OSDI proceedings](https://www.usenix.org/conference/osdi26/technical-sessions) to the public on July 13. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Learning-Augmented Heuristics: Simple Yet Smart, Robust and Interpretable Cache Eviction](https://www.usenix.org/conference/osdi26/presentation/xia)
- [Adaptive Filtering of the KV Cache: Diagnosing and Correcting Structural-Role Bias in LLM Inference](https://arxiv.org/abs/2607.13205v1)
- [Robust KV Cache Management for LLM Serving under Output Token Length Uncertainty](https://arxiv.org/abs/2607.16892v1)
