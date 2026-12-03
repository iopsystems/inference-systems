# Weekly cache research report — 2026-10-25

Window (UTC): [2026-10-18 12:00, 2026-10-25 12:00).

## Production measurements and empirical studies

### llm-d 1.0 adds flow control to cache-aware routing

2026-10-20 · Earlier [llm-d coverage](./weekly-cache-report-2026-04-21.md) described routing a request to a replica that holds its prefix. Version 1.0 now queues by tenant and priority before dispatch so an overloaded backend need not accept more work. The project describes production use and distinguishes flow control from its existing cache-aware routing. [Publisher’s report](https://llm-d.ai/blog/llm-d-v1.0-state-of-the-art-inference-ready-for-day-2)

### Gandalf accounts for flash wear when admitting KV blocks

2026-10-22 · Gandalf prioritizes SSD writes for full-attention layers because the value of retaining cached state varies by attention type. Across workload traces and hardware capacities, the authors estimate 7.3× longer SSD life on average with little change in hit rate. Lifetime is a trace-based estimate. [Paper, first version](https://arxiv.org/abs/2610.30791v1)

### Cloudflare fetches only the requested parts of large objects

2026-10-23 · Cloudflare’s edge cache can satisfy a partial read by asking the origin for byte ranges. It checks the object size and entity tag across responses before assembling them. On Cloudflare R2 traffic, the operator measured roughly half the previous 99th-percentile time to first byte. [Publisher’s report](https://blog.cloudflare.com/origin-range-requests/)

## Self-check

Cloudflare dates its range-request measurements October 23. The llm-d release and flash-wear paper also fall within this window. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [llm-d 1.0 adds flow control to cache-aware routing](https://llm-d.ai/blog/llm-d-v1.0-state-of-the-art-inference-ready-for-day-2)
- [Gandalf: Flash Shall Not Die! Increasing Flash Storage Lifetime for KV Cache Offloading in LLM Serving](https://arxiv.org/abs/2610.30791v1)
- [Cloudflare fetches only the requested parts of large objects](https://blog.cloudflare.com/origin-range-requests/)
