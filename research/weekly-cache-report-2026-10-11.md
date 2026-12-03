# Weekly cache research report — 2026-10-11

Window (UTC): [2026-10-04 12:00, 2026-10-11 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Production measurements and empirical studies

### Prior request order can change the answer after partial KV reuse

2026-10-05 · Two requests with the same prompt can inherit different cached state from earlier requests. On a rolling-agent workload with a fixed 5% recomputation budget, recomputing document-aligned regions reduced answer variation from 69.0% with CacheBlend’s token-level top-k policy to 26.1%. For each request, the authors compared answers across all ten pairs of five request orders and counted how often the answers differed. Both policies achieved about a 5.7× median first-token speedup relative to full prefill. [Paper, first version](https://arxiv.org/abs/2610.05833v1)

## Academic and idea-forward work

### KV-Repurpose measures reuse beyond identical prefixes

2026-10-09 · The testbed lets researchers compare segment reuse and prefix caching at the same capacity. At 30 GB on a skewed retrieval workload, token hit rates were 63.9% for segment reuse and 3.3% for prefix caching. Quality held up better on single-document tasks than on reasoning across documents. [Paper, first version](https://arxiv.org/abs/2610.13060v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Request Order Matters: Cache-History Sensitivity in Selective KV-Cache Reuse for Rolling Agents](https://arxiv.org/abs/2610.05833v1)
- [KV-Repurpose: A Testbed for Evaluating Non-Prefix KV-Cache Reuse](https://arxiv.org/abs/2610.13060v1)
