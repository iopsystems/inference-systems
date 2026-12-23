# Weekly cache research report — 2026-12-20

Window (UTC): [2026-12-13 12:00, 2026-12-20 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### TikTok layers a result cache over prefix caching for recommendations

2026-12-16 · TikTok serves its OneTrans recommendation model with vLLM-GR. Consistent hashing on user ID sends repeat requests to the same replica, with a bounded share allowed to spill to other replicas under load. In production, a result cache answers 30–50% of requests without running the model. For the rest, the prefix cache reuses 35–60% of input tokens. The authors estimate that the two together avoid prefill for 55–80% of input tokens. GPUs in a replica also share KV through host memory. On one H20 with a 4K-token history and a batch of four, a full prefix hit cut engine latency from 103.83 ms to 37.75 ms from host memory and 33.91 ms from HBM. The shared host-memory cache and the batcher that holds the result cache are not yet upstream. [vLLM blog post](https://vllm.ai/blog/2026-12-16-vllm-gr-onetrans-production-serving)

### When a peer’s KV cache is slower than recomputing

2026-12-15 · LMCache loads every peer hit it finds, even when recomputing would be faster. Its developers compared the two on two 8×H200 nodes with four models. Over RDMA, a peer hit won every test and was 4.4–6.2× faster at the heaviest load. Over TCP, Qwen3-8B hits lost every test. With 32 requests of about 7,000 tokens in flight, time to first token was 0.56 s over RDMA, 2.87 s with recomputation, and 12.8 s over TCP. One transfer thread limits each LMCache server to about 2.3 GB/s over TCP, so a faster network card does not help. Models with smaller caches can still gain: gpt-oss-20b over TCP was 1.6× faster than recomputing with eight requests in flight, but slower with 24. [LMCache blog post](https://blog.lmcache.ai/en/2026/12/15/p2p-peer-or-recompute/)

### A short surge can leave prefix caches thrashing for hours

2026-12-17 · The authors ran SGLang and vLLM above the session rate they could sustain with no cache hits, which works only while follow-up turns keep hitting. Adding 200 sessions over one minute pushed all 30 runs in five setups into thrashing that lasted to the end of the run. Median session latency was at least 20.8–35.4× that of runs with a session cap. The paper proves that, under first-come-first-served scheduling and LRU eviction, the no-hit capacity sets the stability limit however cheap hits are. A cap on active sessions prevented thrashing in all 30 burst runs. The finding agrees with [SALT’s overload results](./weekly-cache-report-2026-12-13.md). The main workload uses synthetic sessions without shared prefixes. [Paper, first version](https://arxiv.org/abs/2612.29390v1)

### Measuring phase-change memory behind CXL

2026-12-15 · The authors characterized a real CXL phase-change memory (PCM) device as a tier between DRAM and SSD. Idle read latency was 567 ns, against 138 ns for local DRAM, 295 ns for CXL DRAM, and 352 ns for Optane. Its read bandwidth was 9.3 GB/s and its write bandwidth 2.2 GB/s. Used as the only memory, it kept 18.6% of DRAM performance on average across eight applications. With Linux’s TPP page placement, the best application reached 82.2%. After a power cycle, reloading 32 saved prefixes of 8,192 tokens and finishing their requests was 2.49× faster than GPU recomputation and 3.18× faster than SSD reload. At 1,024 tokens, recomputation was faster than any reload. [Paper, first version](https://arxiv.org/abs/2612.24477v1)

## Academic and idea-forward work

### MonoKV merges the prefix and decode KV pools

2026-12-19 · Disaggregated serving often keeps one host-memory pool for prefix reuse and another for decode offload, which duplicates KV and discards generated tokens’ cache entries. MonoKV uses one pool across all nodes and lets decode workers read it directly over the Ascend 910C SuperPOD fabric. The authors replayed two coding-agent traces with GLM-5.2 on six nodes with 3 TB of host memory. Against Mooncake combined with HiSparse at equal memory, output throughput was 2.90× on AgentX and 1.96× on Open-SWE. Prefix hit rate rose from 50.9% to 93.2% and from 90.2% to 98.7%. Mean time per output token rose 4.5–9.1% with larger decode batches. The design depends on low cross-node memory latency. [Paper, first version](https://arxiv.org/abs/2612.31925v1)

## Additional context

2026-12-16 · Vercel traced slow build-cache restores to a Linux 6.15 change that flushes a file’s dirty pages whenever it is attached to a loop device. Its patch restores the earlier behavior for devices that read through the page cache. In production, build initialization became 2.3 seconds faster on average and 14 seconds faster at p99. [Vercel blog post](https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization)

2026-12-14 · With confidential computing enabled on an H100, background KV movement cut vLLM decode throughput by roughly 30%. BOLT-KV splits transfers into small chunks. During GPU-to-CPU movement, it raised SGLang throughput from 78.5% to 99.7% of the rate without movement and cut p99 inter-token latency from 101 to 8 ms. [Paper, first version](https://arxiv.org/abs/2612.22447v1)

## Self-check

Searches covered the arXiv API, GitHub releases, lab, inference, and storage blogs, venue pages, Hugging Face Papers, Hacker News, and curated lists. Checked each entry’s primary source, and searched earlier reports for repeats.

- The thrashing paper says it supersedes a November technical report ([2611.08902](https://arxiv.org/abs/2611.08902)), which no earlier report covers. The two were not compared. A second version of the paper appeared on 2026-12-21, after this cutoff. The figures here come from the first.
- Direct requests failed for the Red Hat developer, Snowflake, Pure Storage/Everpure, Microsoft Research, Azure storage, xAI, and Uber sites. Domain-restricted searches found nothing dated in this window for the sites they covered. The FAST ’27 and NSDI ’27 accepted-paper pages were not available.
- Listing pages for Qwen, ByteDance Seed, CoreWeave, Fireworks, Together AI, and MinIO gave few or no readable dates, and the AWS machine learning feed reached back only to December 18.

## References

- [vLLM-GR in Production: Serving OneTrans at TikTok](https://vllm.ai/blog/2026-12-16-vllm-gr-onetrans-production-serving)
- [When Loading KV Cache From a Peer Beats Recomputing It](https://blog.lmcache.ai/en/2026/12/15/p2p-peer-or-recompute/)
- [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390v1)
- [Reviving Persistent Memory in the AI Era: Characterization and Guidelines for CXL-PCM](https://arxiv.org/abs/2612.24477v1)
- [MonoKV: A SuperPOD-Native Unified KVCache Pool for Efficient LLM Serving](https://arxiv.org/abs/2612.31925v1)
- [Patching the Linux kernel for 99% faster build cache initialization](https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization)
- [BOLT-KV: Rethinking KV Movement in Confidential LLM Serving](https://arxiv.org/abs/2612.22447v1)
