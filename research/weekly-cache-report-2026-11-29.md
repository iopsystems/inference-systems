# Weekly cache research report — 2026-11-29

Window (UTC): [2026-11-22 12:00, 2026-11-29 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### An NVMe KV pool keeps pace with DRAM on Kimi K3

2026-11-23 · The [August 2 report](./weekly-cache-report-2026-08-02.md) described K3’s hybrid cache. AMD and Embedded LLM replayed [AgentX’s recorded coding sessions](./weekly-cache-report-2026-09-13.md) on MI355X GPUs. They used UMBP, the unified memory and bandwidth pool in AMD’s MoRI library, to place KV blocks on DRAM or NVMe. Most runs used a 64 GB write buffer and a 16 GiB read-staging buffer, together under 5% of the pool. With those buffers, a 1.8 TB NVMe pool matched an equal-size DRAM pool’s tokens per second per GPU within 1% on Kimi K3 across two machine pairs. With the write buffer reduced to 4 MiB, NVMe served 3.5% and 2.5% more tokens per second per GPU than DRAM at 70 sessions on two machine pairs, and 6.7% fewer at 96 sessions on the second pair (12,403 versus 13,296). [vLLM blog post](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)

### Choosing a replacement policy for a cloud analytics cache

2026-11-25 · For a database reading remote objects, a hit on a tiny object and a hit that avoids a long download have different values. The authors compared 22 replacement policies on SAP HANA traces of CAB, MTD-DS, Redbench, and Lineitem workloads accessing S3. They measured the fraction of remote-download latency avoided alongside object and byte hit ratios. Across configurations, their LARA policy ranked first on average for the fraction of download latency saved. Filtering objects with no reuse drove byte efficiency. Size-aware policies including GreedyDual-Size (GDS) and its frequency-aware variant (GDSF) consistently retained more objects at a fixed cache size and improved object hit ratio. [Paper, first version](https://arxiv.org/abs/2611.33977v1)

## Academic and idea-forward work

### LoomKV compresses KV records across memory tiers

2026-11-24 · LoomKV’s tier mode stores losslessly compressed records in host memory or SSD and restores them directly into GPU pages. Its pool mode also keeps variable-length records on the GPU and matches FlashAttention-3’s numerical accuracy. The authors count goodput as requests per minute with time to first token at most two seconds and inter-token latency at most 40 ms. On AgentX, where uncompressed LMCache tiers ran short of capacity, compressed tiers delivered 2.7–3.6× their goodput. With ample capacity, compression cost up to 2.2% throughput. [Paper, first version](https://arxiv.org/abs/2611.32954v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Skip the DRAM Tier: MoRI UMBP Runs the Agentic KV Cache on NVMe](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)
- [LoomKV: Lossless KV Cache Compression from GPU Memory to SSD for LLM Serving](https://arxiv.org/abs/2611.32954v1)
- [Cache Replacement in Direct-Access Cloud OLAP-An Experimental Comparison and Practical Guidance](https://arxiv.org/abs/2611.33977v1)
