# Weekly cache research report — 2026-11-29

Window (UTC): [2026-11-22 12:00, 2026-11-29 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### An NVMe KV pool keeps pace with DRAM on Kimi K3

2026-11-23 · The [August 2 report](./weekly-cache-report-2026-08-02.md) described K3's hybrid cache. In a post on the vLLM blog, AMD and Embedded LLM test where to keep that cache between agent turns. They replayed AgentX, SemiAnalysis's benchmark of recorded Claude Code sessions, on AMD MI355X systems. A 1.8 TB NVMe pool in MoRI UMBP matched the throughput of an equal-size DRAM pool within 1% on Kimi K3. In most runs UMBP used a 64 GB write buffer and a 16 GiB read-staging buffer. With the write buffer cut to 4 MiB, the smallest UMBP accepts, NVMe served 3.5% and 2.5% more tokens per second per GPU than DRAM at 70 sessions on two machine pairs, and 6.7% fewer at 96 sessions (12,403 versus 13,296). [vLLM blog post](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)

### Choosing a replacement policy for a cloud analytics cache

2026-11-25 · For a database reading remote objects, a hit on a tiny object and a hit that avoids a long download have different values. The authors compared policies using remote-download latency saved alongside object and byte hit ratios. Filtering objects with no reuse drove byte efficiency, while simple size-aware policies remained competitive across workloads. [Paper, first version](https://arxiv.org/abs/2611.33977v1)

## Academic and idea-forward work

### LoomKV compresses KV records across memory tiers

2026-11-24 · LoomKV stores variable-length records and decompresses them directly into GPU pages. On AgentX, at capacities where LMCache’s least-recently-used policy loses most cache hits, LoomKV’s tier mode delivered 2.7–3.6× the goodput of uncompressed LMCache tiers. When raw capacity was sufficient, compression cost up to 2.2% throughput. [Paper, first version](https://arxiv.org/abs/2611.32954v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Skip the DRAM Tier: MoRI UMBP Runs the Agentic KV Cache on NVMe](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)
- [LoomKV: Lossless KV Cache Compression from GPU Memory to SSD for LLM Serving](https://arxiv.org/abs/2611.32954v1)
- [Cache Replacement in Direct-Access Cloud OLAP-An Experimental Comparison and Practical Guidance](https://arxiv.org/abs/2611.33977v1)
