# Weekly cache research report — 2026-09-06

Window (UTC): [2026-08-30 12:00, 2026-09-06 12:00).

## Production measurements and empirical studies

### MLPerf Storage adds a KV-cache test

2026-09-01 · MLCommons published version 3.0 results with a test for reading and writing inference KV state. It gives storage teams a common workload for comparing cache I/O. An application’s time to first token also depends on hit rate and the cost of recomputing a missed prefix. [Publisher’s report](https://mlcommons.org/2026/09/mlperf-storage-v3-0-results/)

## Academic and idea-forward work

### Random eviction tests what reasoning caches need to preserve

2026-09-03 · Random Attention keeps the prompt intact and samples reasoning tokens independently within each attention head. Across four models and six reasoning tasks it matched the authors’ strongest eviction baseline on quality. In vLLM it served 32–43% more throughput than that baseline by avoiding the scoring step. [Paper, first version](https://arxiv.org/abs/2609.03430v1)

## Self-check

The benchmark entry uses the September 1 results announcement. The eviction paper was first submitted September 3. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [MLPerf Storage adds a KV-cache test](https://mlcommons.org/2026/09/mlperf-storage-v3-0-results/)
- [Random Attention: Rethinking KV Cache Eviction for Efficient Reasoning](https://arxiv.org/abs/2609.03430v1)
