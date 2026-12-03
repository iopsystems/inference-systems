# Weekly cache research report — 2026-08-30

Window (UTC): [2026-08-23 12:00, 2026-08-30 12:00).

## Production measurements and empirical studies

### A smaller prefill chunk beats an elastic cache in a controlled test

2026-08-24 · An experimental allocator lends prefill’s GPU memory reserve to decoding and takes it back before the next large prefill. In the authors’ mixed-load test, lowering the batched-token limit recovered more cache capacity. Median time to first token differed by about 1% between 8,192- and 32,768-token chunks. [Paper, first version](https://arxiv.org/abs/2608.23658v1)

### RocksDB overlaps reads after a block-cache miss

2026-08-24 · The experimental coroutine APIs in RocksDB 11.10.0 let a worker run another lookup while the filesystem reads a missing block. This targets throughput on I/O-bound lookups. The individual device read still takes as long. [Publisher’s report](https://rocksdb.org/blog/2026/08/24/native-coroutine-reads.html)

### Cloudflare shrinks DNS records in its resolver cache

2026-08-27 · Cloudflare replaced per-record parsed objects with a compact byte representation. Across a fleet holding more than 250 billion DNS cache entries, it measured roughly 100 TB less working-set memory after rollout. The August post supplies the fleet measurement for a rollout completed in July. [Publisher’s report](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)

## Self-check

Cloudflare published the fleet measurements August 27, several weeks after deployment ended. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [Elastic KV Cache for LLM Serving:A Working Reclamation Mechanism, and Why Chunked Prefill Already Closes the Gap](https://arxiv.org/abs/2608.23658v1)
- [RocksDB overlaps reads after a block-cache miss](https://rocksdb.org/blog/2026/08/24/native-coroutine-reads.html)
- [Cloudflare shrinks DNS records in its resolver cache](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)
