# Weekly cache research report — 2026-11-15

Window (UTC): [2026-11-08 12:00, 2026-11-15 12:00).

## Production measurements and empirical studies

### A brief arrival burst can keep a prefix cache cold for an hour

2026-11-10 · In nine of twelve paired tests, the burst left vLLM with roughly a 10% hit ratio and a growing backlog for the remaining 70 minutes. The extra active sessions displaced one another’s prefixes. In a separate recovery test, suspending already-admitted sessions until their state fit restored all seven runs within minutes. [Paper, first version](https://arxiv.org/abs/2611.13412v1)

### LMCache coordinates reusable prefixes across servers

2026-11-11 · Building on [LMCache’s multi-process design](./weekly-cache-report-2026-08-23.md), each cache server reports local cache events to an optional coordinator. Policies can use the resulting fleet-wide view to manage placement. The coordinator stays outside the inference request path, so a coordinator outage leaves local serving available. This is a design and availability report. [Publisher’s report](https://blog.lmcache.ai/en/2026/11/11/the-lmcache-coordinator-a-control-plane-for-fleet-wide-kv-cache/)

## Self-check

LMCache dates its coordinator post November 11. The burst study first appeared November 10. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving](https://arxiv.org/abs/2611.13412v1)
- [LMCache coordinates reusable prefixes across servers](https://blog.lmcache.ai/en/2026/11/11/the-lmcache-coordinator-a-control-plane-for-fleet-wide-kv-cache/)
