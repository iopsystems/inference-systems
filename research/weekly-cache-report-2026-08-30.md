# Weekly cache research report — 2026-08-30

Window (UTC): [2026-08-23 12:00, 2026-08-30 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### RocksDB overlaps reads after a block-cache miss

2026-08-24 · RocksDB 11.10.0 adds experimental async Get and MultiGet APIs built on C++ coroutines. When a lookup misses the block cache, its read-executor worker runs another ready task while the read completes. The author benchmarked an 11 GB database with direct I/O and the block cache disabled. With 4 tasks and batch size 8, coroutine MultiGet reached 105,366 key lookups per second against 26,019 for synchronous MultiGet. At batch size 1 it was 14% slower. The device read itself is no faster. [RocksDB blog post](https://rocksdb.org/blog/2026/08/24/native-coroutine-reads.html)

### Cloudflare shrinks DNS records in its resolver cache

2026-08-27 · Cloudflare replaced per-record parsed objects with a compact byte representation. In the benchmark, five changes together reduced each entry from 953 to 420 bytes. Across a fleet holding more than 250 billion DNS cache entries, it measured roughly 100 TB less working-set memory after rollout. The August post supplies the fleet measurement for a rollout completed in July. [Cloudflare engineering post](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)

## Academic and idea-forward work

### Smaller prefill chunks recover more KV memory than an elastic allocator

2026-08-24 · The author built a mechanism that lends the GPU memory reserved for prefill to the KV cache during decoding and returns it before the next prefill. With long prompts injected into a live decode load, lowering `max_num_batched_tokens` recovered more KV memory than the mechanism at nearly equal latency. Median time to first token differed by about 1% between 8,192- and 32,768-token chunks. The paper presents this as a negative result for elastic reclamation. [Paper, first version](https://arxiv.org/abs/2608.23658v1)

## Self-check

Cloudflare’s fleet rollout ended in July. It published the cited measurements on August 27. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Elastic KV Cache for LLM Serving: A Working Reclamation Mechanism, and Why Chunked Prefill Already Closes the Gap](https://arxiv.org/abs/2608.23658v1)
- [Native Async/Coroutine Reads in RocksDB](https://rocksdb.org/blog/2026/08/24/native-coroutine-reads.html)
- [How we saved 100 terabytes of memory by optimizing 1.1.1.1’s DNS cache](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)
