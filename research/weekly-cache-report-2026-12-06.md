# Weekly cache research report — 2026-12-06

Window (UTC): [2026-11-29 12:00, 2026-12-06 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### Expired prompt caches took 23% of a gateway’s Claude coding bill

2026-12-01 · Requesty, an LLM gateway vendor, analyzed 30 days of coding-agent traffic (October 24 to November 22) from token and billing counters. Rebuilding caches that expired during pauses longer than five minutes took 23.1% of the Claude bill and 9.3% of the GPT bill. The gap came from 5–30 minute pauses, which fall between Claude’s default five-minute lifetime and GPT’s 30-minute minimum. Replaying both sets of sessions with a 30-minute lifetime gave the same 8.7% loss for each. In a replay, keep-alive requests scheduled by turn depth cut the Claude bill by about 8–9% net. The post does not report the number of sessions, and Requesty sells caching and routing. [Requesty blog post](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

### Reasoning models can erase the savings of position-independent caching

2026-11-30 · Position-independent caching reuses the KV of a text chunk wherever it appears in a prompt, then recomputes a few tokens to repair the result. The authors reimplemented eight methods and tested them on four reasoning models and three question-answering benchmarks, 12 model-benchmark cells in all. At 20% recomputation or less, published methods lost accuracy in 9–12 cells and generated more tokens in 10 or 11. In SGLang on one H20, ProphetKV and CacheBlend reached the first token sooner on Qwen3-8B with RULER 32K, but their mean completion time was 1.88–2.09× that of full prefill. Both still finished sooner on the other two workloads served. The authors’ training-free recipe reached 1.6–2.5× full prefill’s peak completion rate at 20% recomputation. Time to first token alone is therefore a poor test of these caches. [Paper, first version](https://arxiv.org/abs/2611.41720v1)

### Checking semantic-cache hits before serving them

2026-11-30 · A semantic cache returns a stored answer when a new query is similar enough to an old one. On two public benchmarks, a loose similarity threshold served a wrong answer on 11–34% of requests. The study put a verifier in the serving path for borderline matches. A perfect verifier would raise hit rate by 20–28 percentage points at the same error rate. An off-the-shelf cross-encoder gained only 0.9–3.1 points on LmArena and did worse than a plain threshold on SearchQueries. After fine-tuning on each workload, it beat the threshold at all 18 calibrated operating points across three datasets. A co-located verifier added about 9–19 ms per request, measured without concurrent load. On multi-year customer-support traffic, drift made fine-tuning harmful, so a deployment needs drift detection. [Paper, first version](https://arxiv.org/abs/2611.40702v1)

### Scattered hot objects defeat Linux proactive reclaim

2026-12-01 · Linux reclaims whole pages, so one hot object keeps the cold data around it in memory. The author placed the same 64-byte objects in packed and scattered layouts within a 4 GiB arena, then reclaimed memory into compressed swap (zswap) through cgroup v2. Across 36 runs, packing hot objects together let the kernel save 40.0–69.7% of memory, against 0–37.0% when they were scattered. With 5% of objects hot and lz4 compression, the savings were 48.0% and 1.9%. Reclaiming after the cold pages ran out saved nothing and slowed the loop by a median 1.3–2.7×. The workload is synthetic and ran on one cloud VM. [Paper, first version](https://arxiv.org/abs/2612.02176v1)

### Valkey moves large values off the main thread

2026-11-30 · The Valkey Large Object module 0.1 transfers values on worker threads over RDMA and can store them on NVMe behind a DRAM read cache. The maintainers target large payloads such as KV blocks. On one i8ge.48xlarge, the module sustained 372–399 Gbps of combined reads and writes for 1–500 MiB objects. Stock Valkey 9.2.0 fell from 305 to 89 Gbps as objects grew. A concurrent PING took at most 0.4 ms at p99 with the module and 1.2–48 ms without it. The comparison sets RDMA and NVMe against TCP and DRAM, so it does not isolate the module’s design. The load is synthetic, and the post gives no LLM serving result. [Valkey blog post](https://valkey.io/blog/valkey-large-object-module/)

## Academic and idea-forward work

### MFlashKV trains the model to announce its SSD reads early

2026-12-06 · Sparse attention reads only selected KV blocks, but fetching them from SSD after selection stalls decoding. MiniMax trained M4 to produce each layer’s selection two layers ahead, which gives the GPU time to read the blocks from remote NVMe without a DRAM tier. The authors replayed 429 recorded DeepSWE sessions on a multi-node testbed. At 768 sessions, where all KV fits in HBM, MFlashKV reached 99.3% of all-HBM throughput. At 1,536 and 1,920 sessions, it delivered 1.5–1.6× the throughput of Janus, an SSD baseline, at about half the median time per output token. Under a 25 ms limit on that median, it delivered 1.25× the throughput of its own DRAM-backed variant, which stands in for HiSparse. The paper says the system runs in production but reports testbed results. The method requires a model trained for it. [Paper, first version](https://arxiv.org/abs/2612.09588v1)

## Additional context

2026-12-04 · StateTier keeps one full-precision recurrent state per running request and stores resting checkpoints in int8. It matched fp32 accuracy and served up to 2.2× the throughput of the best exact SGLang configuration, with the largest gain on Nemotron-Nano-9B-v2. [Paper, first version](https://arxiv.org/abs/2612.07603v1)

2026-11-30 · PrefixChain stores recurrent-state checkpoints as compressed differences, much as video codecs store frames. It compressed checkpoints 31.3–55.7× and cut time to first token by up to 5.03× in SGLang. The authors report accuracy matching BF16 up to 32K tokens of context. [Paper, first version](https://arxiv.org/abs/2611.40264v1)

## Self-check

Searches covered the arXiv API, GitHub releases, lab, inference, and storage blogs, venue pages, Hugging Face Papers, Hacker News, and curated lists. Checked each entry’s primary source, and searched earlier reports for repeats. The MFlashKV submission time (Sunday, 10:15 UTC) falls before the cutoff.

- Direct requests failed for the Red Hat developer, Snowflake, Pure Storage/Everpure, Microsoft Research, Azure storage, xAI, and Uber sites. Domain-restricted searches found nothing dated in this window for the sites they covered. The FAST ’27 and NSDI ’27 accepted-paper pages were not available.
- Listing pages for Qwen, ByteDance Seed, CoreWeave, Fireworks, Together AI, and MinIO gave few or no readable dates, and the AWS machine learning feed did not reach back to this week.
- Revisions of three papers from earlier reports ([2606.03928](https://arxiv.org/abs/2606.03928v2), [2605.09649](https://arxiv.org/abs/2605.09649v2), and [2609.39068](https://arxiv.org/abs/2609.39068v2)) appeared this week. Only their abstracts were compared. The third restates its headline speedups and needs a full comparison.

## References

- [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)
- [Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models](https://arxiv.org/abs/2611.41720v1)
- [Synchronous Verified Semantic Caching: An Empirical Study](https://arxiv.org/abs/2611.40702v1)
- [Hotness Fragmentation Limits Linux Proactive Reclaim: An Experimental Study of Object Placement, zswap, and cgroup v2 memory.reclaim](https://arxiv.org/abs/2612.02176v1)
- [Introducing the Valkey Large Object Module: As Fast as Your Hardware](https://valkey.io/blog/valkey-large-object-module/)
- [MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588v1)
- [Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving](https://arxiv.org/abs/2612.07603v1)
- [PrefixChain: Compact Prefix Caching for Hybrid LLMs](https://arxiv.org/abs/2611.40264v1)
