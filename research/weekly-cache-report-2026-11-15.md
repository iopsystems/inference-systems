# Weekly cache research report — 2026-11-15

Window (UTC): [2026-11-08 12:00, 2026-11-15 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### A brief arrival burst can keep a prefix cache cold for an hour

2026-11-10 · The authors ran Qwen3-8B on vLLM in pairs with the same base arrivals. One server received about 16 extra sessions over five minutes. In nine of twelve pairs, only the burst server degraded. Its hit ratio fell to 10–12% while its no-burst twin sustained 95%. In two pairs both servers degraded, and in one neither did. In the degraded runs, sessions continued to displace one another’s prefixes as the backlog grew through the remaining 70 minutes of the 90-minute run. In seven separate recovery tests, throttling new arrivals restored one run. Suspending admitted sessions until their state fit restored all seven. [Paper, first version](https://arxiv.org/abs/2611.13412v1)

### LMCache coordinates reusable prefixes across servers

2026-11-11 · LMCache's multi-process mode, mentioned in the [May 31 report](./weekly-cache-report-2026-05-31.md), gives every node its own KV cache server. Each server now sends batches of cache events about once a second to an optional coordinator. Pluggable policies can use the resulting fleet-wide view to manage placement. The coordinator stays outside the request path, so if it goes down, inference continues on every node. The post gives no benchmark. [LMCache blog post](https://blog.lmcache.ai/en/2026/11/11/the-lmcache-coordinator-a-control-plane-for-fleet-wide-kv-cache/)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving](https://arxiv.org/abs/2611.13412v1)
- [The LMCache Coordinator: A Control Plane for Fleet-Wide KV Cache](https://blog.lmcache.ai/en/2026/11/11/the-lmcache-coordinator-a-control-plane-for-fleet-wide-kv-cache/)
