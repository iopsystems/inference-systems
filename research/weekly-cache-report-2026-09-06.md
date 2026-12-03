# Weekly cache research report — 2026-09-06

Window (UTC): [2026-08-30 12:00, 2026-09-06 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### MLPerf Storage adds a KV-cache test

2026-09-01 · MLCommons published version 3.0 results with a test for reading and writing inference KV state. It gives storage teams a common workload for comparing cache I/O. An application’s time to first token also depends on hit rate and the cost of recomputing a missed prefix. [MLCommons benchmark announcement](https://mlcommons.org/2026/09/mlperf-storage-v3-0-results/)

## Academic and idea-forward work

### Random eviction tests what reasoning caches need to preserve

2026-09-03 · Random Attention keeps the prompt intact and samples reasoning tokens independently within each attention head. Across four models and six reasoning tasks it matched TriAttention, the strongest prior eviction method the authors tested, on quality. In vLLM with 32,000-token generations, it served 32–43% more tokens per second than TriAttention by avoiding the scoring step. [Paper, first version](https://arxiv.org/abs/2609.03430v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [MLCommons Releases New MLPerf Storage v3.0 Benchmark Results](https://mlcommons.org/2026/09/mlperf-storage-v3-0-results/)
- [Random Attention: Rethinking KV Cache Eviction for Efficient Reasoning](https://arxiv.org/abs/2609.03430v1)
