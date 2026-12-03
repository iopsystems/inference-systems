# Weekly cache research report — 2026-11-29

Window (UTC): [2026-11-22 12:00, 2026-11-29 12:00).

## Production measurements and empirical studies

### An NVMe KV pool keeps pace with DRAM on Kimi K3

2026-11-23 · The [August 2 report](./weekly-cache-report-2026-08-02.md) described K3’s hybrid cache. This vLLM study measures where to store it between agent turns. On AMD MI355X systems with equal-capacity pools, the team measured NVMe throughput within 1% of DRAM on Kimi K3. Small host buffers still handled writes and staging. [Publisher’s report](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)

### LoomKV compresses KV records across memory tiers

2026-11-24 · LoomKV stores variable-length records and decompresses them directly into GPU pages. On AgentX, when uncompressed prefixes just exceeded tier capacity, the authors measured 2.7–3.6× the goodput of the uncompressed system. When raw capacity was sufficient, compression cost up to 2.2% throughput. [Paper, first version](https://arxiv.org/abs/2611.32954v1)

### Choosing a replacement policy for a cloud analytics cache

2026-11-25 · For a database reading remote objects, a hit on a tiny object and a hit that avoids a long download have different values. The authors compared policies using remote-download latency saved alongside object and byte hit ratios. Filtering objects with no reuse drove byte efficiency, while simple size-aware policies remained competitive across workloads. [Paper, first version](https://arxiv.org/abs/2611.33977v1)

## Self-check

The first submissions and the NVMe study predate November 29 at noon. The NVMe comparison adds measurements to the earlier K3 coverage. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [An NVMe KV pool keeps pace with DRAM on Kimi K3](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)
- [LoomKV: Lossless KV Cache Compression from GPU Memory to SSD for LLM Serving](https://arxiv.org/abs/2611.32954v1)
- [Cache Replacement in Direct-Access Cloud OLAP-An Experimental Comparison and Practical Guidance](https://arxiv.org/abs/2611.33977v1)
