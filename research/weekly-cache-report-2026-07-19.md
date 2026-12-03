# Weekly cache research report — 2026-07-19

Window (UTC): [2026-07-12 12:00, 2026-07-19 12:00).

## Production measurements and empirical studies

### S4-FIFO learns how to configure cache eviction

2026-07-13 · The OSDI proceedings describe a model that tunes the parameters of a FIFO-based policy. It learns from production traces while the cache continues to serve requests with a simple eviction rule. On 1,035 held-out traces, the authors report 26% higher mean efficiency by their metric than S3-FIFO. [OSDI paper](https://www.usenix.org/conference/osdi26/presentation/xia)

## Academic and idea-forward work

### Token roles can bias an eviction policy

2026-07-14 · The researchers tested whether an attention-based policy kept the parts of a structured prompt needed to answer a question. Adjusting the retention budget by token role closed 63–98% of the reported gap to H2O at budgets below 20%. A learned role labeler still fell short of parser-provided labels. [Paper, first version](https://arxiv.org/abs/2607.13205v1)

### Reserving cache space when output length is unknown

2026-07-18 · Under-reserving memory can force a server to interrupt generation. Over-reserving leaves capacity idle. The authors jointly choose reservations, routing, and GPU parallelism using uncertainty in output length. In production-trace replay they report up to 56% lower cost than fixed-quantile reservations with competitive tail latency. [Paper, first version](https://arxiv.org/abs/2607.16892v1)

## Self-check

USENIX opened the [OSDI proceedings](https://www.usenix.org/conference/osdi26/technical-sessions) to the public on July 13. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [S4-FIFO learns how to configure cache eviction](https://www.usenix.org/conference/osdi26/presentation/xia)
- [Adaptive Filtering of the KV Cache: Diagnosing and Correcting Structural-Role Bias in LLM Inference](https://arxiv.org/abs/2607.13205v1)
- [Robust KV Cache Management for LLM Serving under Output Token Length Uncertainty](https://arxiv.org/abs/2607.16892v1)
