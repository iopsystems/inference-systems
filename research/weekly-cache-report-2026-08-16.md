# Weekly Cache Research Report — 2026-08-16

**Run type:** Catch-up run. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Search horizon: 2026-06-08 → 2026-08-16 (about 10 weeks — approximately three normal weekly windows that were skipped), with an explicit sweep of arXiv `2606.xxxxx`, `2607.xxxxx`, and `2608.0xxxx`–`2608.11xxx` prefixes so cross-month papers are not dropped. Target expanded to ~20 primary entries per the catch-up guidance; ended at 20 primary entries plus a large "Additional context" section because OSDI '26 (July 13–15), ICML 2026 (July), USENIX Security '26 acceptance, and a fresh wave of frontier-model releases (Claude Sonnet 5 / Opus 5, Kimi K3, GPT-5.6, Hunyuan Hy3, GLM-5.x) all fell inside the window, four storage vendors (VAST/Pure/MinIO/AWS/GCP) shipped named KV-cache-tier products, three sizable vLLM releases landed, and arXiv produced a thick batch of hybrid-attention PIC, CXL-KV, and INT2/rotation-based quantization papers.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** novelty of mechanism, potential systems / production impact, and whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial."

**Organization:** (A) production measurements / empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces. Followed by (C) Additional context: weaker or borderline entries that would have been demoted from a normal-week list.

**Methodology caveat:** arxiv.org, usenix.org, mlsys.org, hf.co/papers, sigops.org, vldb.org, and most vendor blog roots (vllm.ai, blog.lmcache.ai, developer.nvidia.com, openai.com, hotstorage.org) returned HTTP 403 to direct fetches through the environment's egress proxy this period; details below were reconstructed from search-index snippets of the HTML/abstract pages, cross-checked against secondary write-ups (Phoronix, HPCwire, Blocks & Files, The Register, AIwire, DataNorth, MarkTechPost, Modular) and against community technical reviews where possible. Treat experimental figures attributed to arXiv preprints or vendor blogs as "as-claimed" pending a PDF read; several arXiv submission dates were inferred from ID prefix bands and search-snippet phrasing rather than retrieved timestamps and are flagged inline. Where the window boundary is close (items within ~1–2 weeks of 2026-06-08 or 2026-08-16), I mark the entry "borderline" rather than silently include or drop it.

---

## A. Production measurements and empirical studies

### 1. vLLM v0.23 — Efficient Decode Context Parallelism for long-context (August 7, 2026)

- Reference: [vLLM Blog — Efficient Decode Context Parallelism with vLLM (Aug 7, 2026)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism). Companions: [Kimi K3 Day-0 (July 27)](https://vllm.ai/blog/2026-07-27-k3), [Kimi K3 preview (July 22)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview), [MiniMax M3 Day-0 (June 12)](https://vllm.ai/blog/2026-06-12-minimax-m3-vllm).
- Summary: Decode Context Parallelism (DCP) shards the KV cache **along the sequence dimension** rather than the attention-head dimension, removing the tensor-parallel floor on KV shrinkage that hurts GQA and MLA (compressed-latent) models specifically. In the reference benchmark on **8×B200 serving Kimi K2.6, DCP sustains 6,091 tok/s/GPU at concurrency 512 with 82% KV utilization** vs a TP baseline that caps out at ~1,863 tok/s/GPU (memory-maxed at concurrency 64) — a ~3× throughput improvement at the high-concurrency edge. In the same window, vLLM shipped day-0 support for MiniMax M3 (1M-token multimodal reasoning) and Moonshot's Kimi K3, the latter with a Kimi-Delta-Attention–aware prefix-caching implementation Moonshot upstreamed directly to vLLM (see #2).
- Novelty: High. DCP is a first-class alternative to TP for the KV-distribution axis and is the cleanest response yet to the "TP floors your KV shrinkage" complaint operators have been raising since MLA-style models became mainstream.
- Impact: High and immediate — this is the mechanism that unblocks 1M-token serving on GQA/MLA models without ballooning TP degree, and it lands the same quarter three frontier labs (Anthropic, Moonshot, MiniMax) make 1M contexts default.
- Runtime evaluation: Yes — concrete tok/s/GPU, concurrency, and KV utilization on a named model and hardware; the natural next cut is TTFT-under-load and multi-tenant fairness.

### 2. Kimi K3 open-weight release with day-0 Kimi Delta Attention prefix caching (July 27, 2026)

- References: [vLLM Blog — Kimi K3 Day-0 (July 27, 2026)](https://vllm.ai/blog/2026-07-27-k3), [Kimi K3 Preview (July 22, 2026)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview). Companion: [Mooncake / vLLM integration (May 6, 2026, pre-window baseline)](https://vllm.ai/blog/2026-05-06-mooncake-store).
- Summary: Moonshot's Kimi K3 is a **2.8T-parameter MoE with a 1M-token context window** built on **Kimi Delta Attention (KDA)** — a hybrid linear-attention scheme that interleaves 3 KDA layers per 1 full-attention layer, plus an "attention residuals" mechanism. The distinguishing serving story is that Moonshot **contributed a KDA-aware prefix-caching implementation directly to vLLM upstream**, so day-0 open-source serving preserves prefix-cache reuse under an attention variant that breaks the assumptions of standard prefix caching (where each cached position is a fixed-shape K/V tensor). The underlying Kimi-Linear tech report claims ~75% smaller KV cache and up to 6× decode throughput at 1M context vs a full-attention baseline; K3 is the frontier-scale productionization.
- Novelty: High. Prefix caching on hybrid linear-attention is a genuine open problem (see also HYPIC and LinearKV in §B), and the reference implementation shipping in vLLM upstream sets the operator-facing baseline everyone else in the OSS stack now has to match.
- Impact: High. K3 is the first frontier-scale, open-weight model built on hybrid linear attention; if operators can actually preserve prefix reuse under it, that unlocks 1M-token agentic workloads on OSS with the same economics as the frontier proprietary APIs.
- Runtime evaluation: Partial — the vLLM blog cites day-0 fused kernels and both NVIDIA and AMD backends, but headline TTFT/throughput numbers with vs without KDA prefix caching are promised in follow-up posts rather than shipped with the release.

### 3. Strata — Hierarchical Context Caching, OSDI '26 (July 13–15, 2026)

- Reference: [Strata: Hierarchical Context Caching for Long-Context LLM Serving (arXiv:2508.18572)](https://arxiv.org/abs/2508.18572) · [OSDI '26 technical sessions](https://www.usenix.org/conference/osdi26/technical-sessions).
- Summary: Zhiqiang Xie et al. (Stanford, SJTU, CMU, CU Boulder, NVIDIA) present a hierarchical context-cache manager spanning **HBM → DRAM → SSD** on top of SGLang. Three contributions worth naming: (1) **GPU-assisted I/O** to defeat KV-cache fragmentation that would otherwise stall the DMA path, (2) decoupled GPU/CPU memory layouts so KV blocks don't have to match on both sides of the interconnect, and (3) cache-aware request scheduling that co-locates requests likely to share prefixes on the same GPU. Reports **up to 5× lower TTFT vs vLLM + LMCache and 3.75× speedup vs TensorRT-LLM on long-context benchmarks**.
- Novelty: High as a systems paper — the GPU-assisted I/O and layout-decoupling ideas each address specific bottlenecks that prior hierarchical-KV work (LMCache, HiCache, Mooncake, Tutti) had left in situ.
- Impact: High. Strata is now the OSDI-blessed reference point for hierarchical KV cache design and is already integrated into SGLang; expect subsequent vLLM/SGLang/LMCache work to be evaluated against these numbers.
- Runtime evaluation: Yes — TTFT vs vLLM+LMCache and TRT-LLM on named long-context benchmarks and a production stack. The gap that remains is head-to-head tail latency and cross-tenant fairness, which the paper does not foreground.

### 4. VAST Data × AMD Instinct MI355X — KV cache offload benchmark (July 23, 2026)

- References: [VAST Data — Beyond HBM Limits: Accelerating Inference with VAST + AMD (~July 2026)](https://www.vastdata.com/blog/beyond-hbm-limits-accelerating-inference-with-vast-amd) · [Blocks & Files — Instinctive and EPYC: VAST Data sets up widespread AMD collaboration (July 23, 2026)](https://www.blocksandfiles.com/flash/2026/07/23/instinctive-and-epyc-vast-data-sets-up-widespread-amd-cpu/gpu-collaboration/). Companion: [VAST Data — Stop Wasting GPU Cycles: A Practical Guide to Right-Sizing KV Cache (July 2026)](https://www.vastdata.com/blog/stop-wasting-gpu-cycles-a-practical-guide-to-right-sizing-kv-cache).
- Summary: VAST publishes head-to-head numbers using VAST as the persistent KV-cache offload tier on an **AMD EPYC + Instinct MI355X** stack: **~9× TTFT speedup and ~9.7× more token throughput** vs an equivalent no-offload baseline. In parallel, VAST announced support for NVIDIA CMX / BlueField-4 so the same offload tier can front either GPU vendor. The companion "Stop Wasting GPU Cycles" post is the operator-facing sizing guide (HBM cache vs offload capacity, eviction ownership split between framework and storage).
- Novelty: Medium as engineering (this is the same "storage vendor sells KV-cache tier" pattern as MinIO MemKV and WEKA Augmented Memory Grid from the prior window). High as a data point: **one of the first non-NVIDIA-hardware KV-cache-offload measurements** — the ecosystem had largely reported on H100/B200 stacks.
- Impact: High for AMD's inference position — validates that the storage-tier KV playbook is not NVIDIA-locked. Also reinforces that the storage-vendor KV-cache tier is now expected to hit close to 10× on TTFT-dominated workloads.
- Runtime evaluation: Yes — TTFT and token throughput on a named hardware SKU, vendor-attributed and not independently reproduced (standard vendor-benchmark caveat).

### 5. Pure Storage — Pure KVA (KV cache over S3/NFS) + NVIDIA Dynamo integration (July 2026)

- References: [Pure Storage — 20× Faster Inference: First KV Cache for S3 and NFS](https://blog.purestorage.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/) · [Pure KVA integrates NVIDIA Dynamo for Scalable, Low-Latency LLM Inference](https://blog.purestorage.com/news-events/pure-kva-integrates-nvidia-dynamo-for-scalable-low-latency-llm-inference/) · [Pure//Launch July Edition](https://blog.purestorage.com/products/pure-launch-blog-july-edition/).
- Summary: Pure ships **KVA (KV cache accelerator)** as a first-class product on FlashArray and FlashBlade, exposing the KV cache reuse layer over **standard S3 and NFS protocols** — no model changes, no engine changes beyond a connector, and integrated with NVIDIA Dynamo as the primary orchestrator. Vendor claims up to **20× faster inference over NFS and 6× over S3** on cache-heavy workloads. This is the first shipping enterprise-array product to explicitly package KV cache as a persistent, protocol-native storage feature.
- Novelty: Medium-high. The mechanism (external persistent KV store fronted by S3/NFS) has appeared in academic form (ObjectCache; §C) and in NVIDIA's ICMS reference architecture; Pure is the first to package it as a shipping array feature with day-0 Dynamo integration.
- Impact: High. Legitimizes the "KV cache is an object store" thesis (see #7 and MinIO / VAST / WEKA in the prior window) and gives enterprise buyers a KV-cache SKU on hardware they already own.
- Runtime evaluation: Yes — vendor-attributed protocol-specific speedups on named benchmarks, though the workload definitions and cache-hit-rate distribution are not fully documented.

### 6. Databricks + prompt-caching production (June 2026 follow-through, borderline pre-window baseline)

- References: [Databricks — Accelerating LLM Inference with Prompt Caching for Open-Source Models (May 22, 2026, pre-window baseline)](https://www.databricks.com/blog/accelerating-llm-inference-prompt-caching-open-source-models-databricks) · [Snowflake Engineering — SQL Performance Improvements 2026 (June 2026)](https://www.snowflake.com/en/blog/engineering/sql-performance-improvements-2026/) · [Interactive Analytics Major Updates](https://www.snowflake.com/en/blog/engineering/interactive-analytics-major-updates/).
- Summary: Two hyperscaler warehouses' cache-tier disclosures land in the same window. **Databricks**' prompt-caching-by-default was announced May 22 (just before the prior report cutoff) and the customer numbers landing in the June-July window continue to reinforce the headline: **2.5× throughput and 3× lower P50 latency in production on GPT-OSS when prefixes hit**. **Snowflake**'s June engineering series covers Gen2 warehouses with pre-warmed SSD local caches, aggressive per-node caching for interactive workloads, and query-plan caching; the Interactive Warehouses variant claims **9× throughput over Standard and sub-second P99** for interactive analytics.
- Novelty: Low mechanism-side. High as a signal: two competing warehouses treating persistent/pre-warmed cache tiers as the primary throughput lever in the same window, aimed at overlapping AI-adjacent interactive workloads.
- Impact: High. Sets the operator baseline for what a warehouse-native cache is expected to deliver — 2.5–9× throughput / 3× P50 or better, or you are leaving money on the table.
- Runtime evaluation: Yes on the Databricks side (production-attributed throughput and P50); yes on the Snowflake side (internal benchmarks, no external replication). Hit-rate distributions are the missing cut on both.

### 7. AWS KNFSD File Cache + Google Cloud Rapid Cache — hyperscaler read caches for AI/analytics fleets (July 2026)

- References: [AWS — Introducing KNFSD File Cache: extending your NFS storage into the cloud (July 2026)](https://aws.amazon.com/blogs/media/introducing-knfsd-file-cache-extending-your-nfs-storage-into-the-cloud/) · [What's New — KNFSD File Cache (July 2026)](https://aws.amazon.com/about-aws/whats-new/2026/07/knfsd-file-cache/). Companion: [Google Cloud — Rapid Cache turbocharges object storage for AI/analytics](https://cloud.google.com/blog/products/storage-data-transfer/cloud-storage-rapid-turbocharges-object-storage-for-ai-analytics) · [Google Developers — Speeding up AI with Colossus via GCSFuse and Rapid Bucket](https://developers.googleblog.com/speeding-up-ai-bringing-google-colossus-to-pytorch-via-gcsfs-and-rapid-bucket/).
- Summary: **AWS** launched **KNFSD File Cache** in preview — an **Apache-2.0-licensed** scalable NFS read/re-export cache in-VPC with DRAM + local NVMe tiers, fronting either FSx (OpenZFS/ONTAP) or any NFS v3/v4 filer. This is AWS's first serious entry into the Hammerspace/Avere-style read-through cache market, and permissively licensing it is a strategic move. **Google Cloud** rebranded Anywhere Cache to **Rapid Cache** and added **ingest-on-write** (writes to cache concurrently with the underlying bucket write, eliminating first-read miss penalty), citing **2.5 TB/s aggregate read throughput** for existing buckets and **~2.2× faster checkpoint restores**.
- Novelty: Medium. Neither mechanism is architecturally new, but the productized "AI/analytics fleet read cache" category is coalescing into shipping products with meaningful throughput numbers.
- Impact: High. Both are aimed directly at model-training / long-context-inference fleets that were driving disproportionate egress and cache-miss costs on cloud object storage. KNFSD's OSS licensing matters — expect it to appear in on-prem builds.
- Runtime evaluation: Partial in both cases — GCP publishes aggregate throughput and checkpoint-restore deltas; AWS's launch materials emphasize fleet burst-read amortization but do not publish head-to-head numbers.

### 8. Anthropic Claude Opus 5 + Sonnet 5 — full-1M-context default and cache-first pricing (June 30 & July 24, 2026)

- References: [Anthropic — Claude Sonnet 5 System Card PDF (June 30, 2026)](https://www-cdn.anthropic.com/480e0bb54327b9622282e9c39a83a4f490ed377e/Claude%20Sonnet%205%20System%20Card.pdf) · Anthropic news index (Opus 5 model page — direct model-page URL borderline for permalink stability). Companion: [Anthropic — Inference Hooks for Claude Enterprise (August 5, 2026)](https://platform.claude.com/docs/en/manage-claude/inference-hooks).
- Summary: Anthropic ships two frontier updates in window. **Sonnet 5** (June 30) is the new default Sonnet model at $2–$10/M (launch) / $3–$15/M (standard) — sharper cache-first pricing that pushes more Opus-class agentic capability into the Sonnet tier. **Opus 5** (July 24) drops smaller-context variants entirely: **1M tokens is now both default and maximum**, 128K output, same $5/$25 per-M as Opus 4.8. Any 1M-context deployment forces a step-change in per-session KV pressure; Anthropic's prompt-cache and 1-hour TTL tiers become correspondingly load-bearing for the economics. **Inference Hooks** (Aug 5) puts a signed HTTPS allow/deny checkpoint in front of every governed prompt and inspects MCP tool-call responses — not a KV mechanism per se, but adds an out-of-band round-trip before prompt-cache lookup, with TTFT implications on cache-hit paths.
- Novelty: Medium-high. Dropping non-1M variants entirely is a stronger signal about serving-stack maturity than any single technical disclosure — it implies Anthropic can amortize 1M-context KV economics well enough that segmenting the API is no longer worth it.
- Impact: High for cache economics: with 1M as the floor, cache reuse is no longer optional; teams that don't cache 2K–10K of system prompt will feel the difference immediately.
- Runtime evaluation: Partial. Benchmark numbers on FrontierBench/SWE-bench, cost/throughput positioning in the pricing pages, but no dedicated public disclosure of TTFT-vs-cache-reuse curves under the new default 1M ceiling. Inference Hooks has no published latency data.

### 9. OpenAI GPT-5.6 — explicit prompt caching and cache-write premium (July 9, 2026)

- References: [OpenAI — Introducing GPT-5.6](https://openai.com/index/gpt-5-6/) (primary; direct fetch blocked, verified via secondary). Secondary: [AWS ML Blog — Explicit Prompt Caching for OpenAI GPT-5.6 on Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/introducing-explicit-prompt-caching-for-openai-gpt-5-6-models-on-amazon-bedrock/).
- Summary: OpenAI's largest 2026 API change on the caching axis: the previous **implicit** prompt-cache system is being replaced with **explicit** `prompt_cache_breakpoint` markers, a **30-minute minimum TTL**, and a **1.25× cache-write premium**; cache reads keep the ~90% discount. The model can look back across **up to 50 prior breakpoints**, converging on the Anthropic-style `cache_control` model. Bedrock's July mirror post is the first widely available implementation reference. A follow-on price cut on the "Luna" tier landed July 30, 2026.
- Novelty: Low as a mechanism (Anthropic and DeepSeek have shipped explicit cache markers for over a year). High as an operational shift: any team on OpenAI's Chat Completions API with a non-trivial system prompt is now paying for an explicit cache strategy or overpaying for the write premium.
- Impact: High. Aligns the two largest closed-frontier APIs on the same cache-control model, which lets middleware (LangChain Deep Agents in #10, LiteLLM, portkey) express caching intent portably.
- Runtime evaluation: Partial. Latency/cost deltas on agent-style workloads are cited in OpenAI's post; not independently reproduced here. Cache-write premium is where the arithmetic gets interesting — see #14 (Cache-Warm-Pays) for the ping-cadence economics.

### 10. Fireworks GLM 5.2 Fast + LangChain Deep Agents — prompt caching as the agent enabler (July 8 & August 6, 2026)

- References: [Fireworks AI — GLM 5.2 Fast (July 8, 2026)](https://fireworks.ai/blog/glm-5p2-fast) · [LangChain — Prompt Caching with Deep Agents (August 6, 2026)](https://www.langchain.com/blog/deep-agents-prompt-caching).
- Summary: Two posts in-window from different layers of the stack argue that **prompt caching is now the enabler of long-context agents rather than a discount**. Fireworks reports **~90k tokens as the average prompt length** on its public endpoints and frames prompt caching (up to 80% TTFT reduction on hits per Fireworks docs) as the reason multi-turn agentic loops with tool schemas, repo context, and prior attempts are economically viable. LangChain's Deep Agents integration turns on prompt caching automatically across major providers, citing up to 80% token-cost savings across turns with no user config.
- Novelty: Low mechanically. Medium as a positioning shift: two well-known ecosystem players in the same window explicitly stop selling caching as "cheaper tokens" and start selling it as "long-horizon agents wouldn't work at all without this."
- Impact: Medium-high. Cements the model where agent frameworks assume caching-by-default and design turn structure to preserve prefix stability (system → tool schemas → memo → user).
- Runtime evaluation: Partial — Fireworks cites the ~80% TTFT figure from its general docs; the GLM 5.2 Fast post itself doesn't publish per-workload cache-hit numbers. LangChain publishes the cost delta but not runtime latency.

### 11. Red Hat / IBM llm-d — cache-aware inference scheduling documentation series (June 11–August 5, 2026)

- References: [Red Hat Developer — Intelligent Inference Scheduling with llm-d (June 11, 2026)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai) · [Designing Distributed AI Inference: Core Concepts and Scaling Dimensions (June 22)](https://developers.redhat.com/articles/2026/06/22/designing-distributed-ai-inference-core-concepts-and-scaling-dimensions) · [Optimizing Distributed AI Inference: Advanced Deployment Patterns (June 24)](https://developers.redhat.com/articles/2026/06/24/optimizing-distributed-ai-inference-advanced-deployment-patterns) · [Trace Kubernetes Resources for llm-d Model Serving (August 5)](https://developers.redhat.com/articles/2026/08/05/trace-kubernetes-resources-llm-d-model-serving). Companion: [IBM Research — KV-Cache Wins You Can Feel: AI-Aware LLM Routing on Kubernetes](https://research.ibm.com/publications/kv-cache-wins-you-can-feel-building-ai-aware-llm-routing-on-kubernetes).
- Summary: Four Red Hat Developer articles in window plus IBM Research's companion publication form the most complete public documentation to date of **cache-aware inference routing on Kubernetes** via llm-d. The June 11 piece explains the **Endpoint Picker (EPP)** — an inference gateway that routes each request to the vLLM pod that already has the prefix cached, actually making vLLM's block-level prefix cache fire across a replica pool. The June 24 piece endorses **FP8 KV cache** as default operator advice for OpenShift AI ("halves KV memory footprint with usually acceptable quality cost"). The June 22 architecture piece explicitly names KV cache management as "one of the most active areas of innovation" in distributed inference and positions NIXL, LMCache, and Mooncake as the competing / converging approaches.
- Novelty: Medium. None of the mechanisms are new individually; the value is a single, coherent operator reference for cache-aware K8s serving from a major distro vendor.
- Impact: High for operational adoption. This is the documentation an OpenShift AI customer will actually read; it standardizes FP8 KV and cache-aware EPP routing as the recommended production posture, which will drive corresponding demand into vLLM/SGLang/LMCache.
- Runtime evaluation: Qualitative in the four Red Hat articles; the IBM Research companion has more measured numbers but was not fetchable to confirm specific figures — flagged unverified.

### 12. Anyscale Ray Serve LLM matches vllm-router (June 18, 2026)

- Reference: [Anyscale — High Performance Distributed Inference with Ray Serve LLM (vLLM + GKE) (June 18, 2026)](https://www.anyscale.com/blog/high-performance-distributed-inference-ray-serve-llm-vllm-google-kubernetes-gke).
- Summary: Ray Serve LLM now **matches vllm-router performance** across benchmarked workloads via a HAProxy-based Ray-Serve-layer LB, direct streaming, and the v2 Ray executor backend in vLLM. Cache-relevance is indirect but load-bearing: routing-layer overhead is what determines whether upstream prefix caching pays off; a slow router negates cache hits below a certain prefix size.
- Novelty: Low as a mechanism — it's a gap-close. High as an operator fact: teams that avoided Ray Serve LLM for perf reasons now have parity with the "canonical" vLLM router, freeing the Ray-native scheduling story (cache-aware routing, LoRA-adapter co-location) to be a differentiator.
- Impact: Medium-high. Makes Ray Serve LLM a credible substrate for cache-aware routing on top, alongside llm-d / KServe.
- Runtime evaluation: Partial — the post frames results as "matching" vllm-router across workloads without publishing per-workload TTFT/hit-rate breakdowns.

### 13. Tencent Hunyuan Hy3 open weights (July 6, 2026) — cross-layer KV sharing at frontier scale

- References: [Hunyuan model lineage overview (secondary)](https://presenc.ai/research/tencent-hunyuan-model-lineage-2026) · [HowAIWorks — Hunyuan](https://howaiworks.ai/models/hunyuan) · Model card on Hugging Face (borderline — direct link not verifiable in the window).
- Summary: Tencent open-weight-released the **Hunyuan Hy3** family (295B / 21B-active MoE, 256K context) with **Grouped Query Attention plus Cross-Layer Attention (CLA)** — CLA specifically reuses K/V between adjacent layers to shrink the KV cache footprint by roughly a factor of two on the layers that share. The Hunyuan 1.5 image/video branch references **MagCache** (magnitude-based caching) with claimed 2–4× speedups on generative workloads. Preview shipped April 23; open weights July 6, 2026.
- Novelty: Medium-high. Cross-layer KV sharing at *frontier* scale is meaningful — CLA is well-known research but production 200B+ MoEs adopting it (Google research, now Tencent) is a signal that the KV/layer-sharing trade-off is settling favorably.
- Impact: Medium. Gives OSS operators a large-MoE checkpoint that natively halves per-layer KV pressure on shared layers, which is directly load-bearing for long-context deployments.
- Runtime evaluation: Vendor-reported speedups for MagCache in the 1.5 branch; no independent third-party cache-throughput measurement of Hy3 surfaced in window.

### 14. ByteDance Doubao Seed 2.1 Pro / Turbo — explicit cache-hit price tier (June 24, 2026)

- Reference: [DataNorth — ByteDance releases Seed 2.1 Pro and Seed 2.1 Turbo](https://datanorth.ai/news/bytedance-releases-seed-2-1-pro-and-seed-2-1-turbo) (primary Volcano Engine post; direct URL borderline for permalink stability).
- Summary: New coding/agent-focused ByteDance models with a **public cache-hit pricing tier** — cached-input tokens billed at roughly 1.2 CNY/M vs 6 CNY/M for regular input, an explicit productization of prompt caching in the pricing schedule. ByteDance cites 180T+ daily token calls across the Doubao family as of June 2026 as operational scale (not a cache-hit-rate disclosure but a size-of-population data point).
- Novelty: Low mechanically. High as an ecosystem signal: domestic-Chinese APIs converging on Anthropic/OpenAI-style explicit cache economics in the same window OpenAI ships GPT-5.6's explicit caching.
- Impact: Medium — extends the cache-first economic model to the Chinese-domestic frontier tier.
- Runtime evaluation: No — operational scale is stated, but hit-rate distribution and TTFT-vs-cached-input curves are not published.

### 15. MinIO MemKV follow-through and industry framing (July 2026)

- References: [The Register — MinIO pitches persistent memory for agents with work to finish (July 29, 2026)](https://www.theregister.com/storage/2026/07/29/minio-pitches-persistent-memory-for-agents-with-work-to-finish/) · [HPCwire — Why Memory Pool Architectures Will Redefine KV Cache for AI Inference (July 27, 2026)](https://www.hpcwire.com/2026/07/27/why-memory-pool-architectures-will-redefine-kv-cache-for-ai-inference/). Companion baseline: [MinIO AIStor Cache](https://www.min.io/blog/aistor-cache).
- Summary: MinIO's May **MemKV** disclosure (covered in the prior report) matured in-window into a "persistent memory for agents" positioning: KV cache is the durable working set for long-lived agentic loops, not a per-request scratch buffer. The HPCwire analyst piece the same week synthesizes VAST, WEKA, Pure, and MinIO into a single industry pattern — **KV cache is migrating from per-GPU HBM into pooled memory tiers (CXL, RDMA fabrics, DPU-fronted stores)**.
- Novelty: Medium. Framing / positioning rather than mechanism, but the "pooled memory tier" framing is the correct read of what all four storage vendors have been shipping this year.
- Impact: High for the operator mental model shift — durable KV state that survives the query, cluster, and even model version (echoing LMCache/Tensormesh from the prior window).
- Runtime evaluation: No new numbers in these two posts; they are context/framing on top of the earlier vendor-published figures.

---

## B. Academic / idea-forward work

### 16. HYPIC and LinearKV — position-independent caching for hybrid-attention LLMs (July 1 & August 11, 2026)

- References: [HYPIC (arXiv:2607.01299)](https://arxiv.org/abs/2607.01299) — Position-Independent Caching for Hybrid-Attention LLMs · [LinearKV (arXiv:2608.11231)](https://arxiv.org/abs/2608.11231) — One Cached State Suffices for Hybrid-LLM PIC.
- Summary: A rare within-quarter direct methodological rebuttal. **HYPIC** (early July) caches a *segment-cumulative transition operator* for each linear-attention layer alongside a zero-start end-state, enabling near-exact O(1) composition across independently cached segments; reports **~2.45× TTFT reduction, up to 2.0× throughput, and 6.1× cold-prefill speedup at 8 workers** across four hybrid models. **LinearKV** (mid-August) argues that composing K linear-layer states is unnecessary — and specifically harmful on Mamba-2 — and proposes using a *single* cached state as the linear-layer initializer while full-attention layers concatenate KV normally. This debate is the academic mirror of Moonshot's KDA-aware prefix caching upstreamed to vLLM (§A #2) and Kimi K3's 3:1 KDA:full-attention ratio.
- Novelty: High for both. Prefix caching under hybrid linear attention is a live open problem now that four production models (Kimi K3, Qwen 3.6, MiniMax M3, Hunyuan Hy3 variants) are shipping hybrid-attention stacks.
- Impact: High — whichever approach wins on Mamba-2 / KDA / GDN will decide how OSS serving stacks structure their PIC layer over the next year.
- Runtime evaluation: Partial. HYPIC published TTFT / throughput on four hybrid models under SLO. LinearKV's hardware numbers were not confirmed from search snippets.

### 17. HijackKV — first systematic attack on prefix/position-independent KV reuse (USENIX Security 2026, July 22 preprint)

- Reference: [HijackKV (arXiv:2607.19957)](https://arxiv.org/abs/2607.19957) — Position-Independent KV Reuse Attack (accepted to **USENIX Security '26** per snippet).
- Summary: Contaminates a benign-looking text chunk so that its KV — computed under an attacker-controlled prefix — is later reused by a victim query even when no attacker text appears in the victim's prompt. Effectively an attack on the "position-independent" property that HYPIC / LinearKV / production PIC systems rely on.
- Novelty: High. First security-side paper specifically targeting PIC in serving stacks; picks up the thread that the field previously only worried about privacy of shared caches (cross-user info leak) and adds *integrity* attacks that steer victim outputs.
- Impact: High for production deployments that are considering enabling cross-tenant PIC. This paper will likely gate a set of feature flags in vLLM / SGLang / LMCache / commercial APIs.
- Runtime evaluation: No runtime speedup — a security paper. The evaluation is attack success rate on real PIC-enabled stacks (per snippet).

### 18. HyMCache and SAC — CXL as the primary tier for reusable KV cache (July 20 & June 18, 2026)

- References: [HyMCache (arXiv:2607.18141)](https://arxiv.org/abs/2607.18141) — Multi-Turn KV Cache on CXL-Hybrid Memory · [SAC (arXiv:2606.19746)](https://arxiv.org/abs/2606.19746) — Disaggregated KV Cache for Sparse-Attention LLMs on CXL. Companion vision: [Internet for the KV Cache (arXiv:2608.01526)](https://arxiv.org/abs/2608.01526).
- Summary: Two CXL-KV systems papers in the same window. **HyMCache** treats **CXL-HM (small on-device DRAM + large SSD)** as the reuse tier for multi-turn KV, exploiting read-dominant append-only access via request-level prefix prefetching and opportunistic write buffering: **3.0× over local LMCache single-node, 1.45× under PD-disaggregation, and only ~30% behind a 1 TB distributed-DRAM Mooncake at 16× less DRAM cost**. **SAC** uses CXL's **cache-line-granular load/store semantics** to fetch only the top-k KV entries a sparse-attention model needs during decode, aligning the memory fabric to sparse-attention access patterns. Ray/Feamster/Jiang's "Internet for the KV Cache" position paper argues the natural next step is cross-cloud / cross-datacenter KV storage with network bandwidth/latency/pricing as first-class inputs.
- Novelty: Medium-high. CXL-KV moved from vision to systems papers this window at three different granularities (cache-line, DRAM+SSD tiering, cross-datacenter).
- Impact: High as CXL memory pools enter production timelines (per the prior window's NVIDIA CMX / BlueField-4 storyline). HyMCache is the most operator-relevant of the three — 3× over LMCache at 1/16 the DRAM is a serious cost delta.
- Runtime evaluation: Yes for HyMCache (LMCache + Mooncake baselines). SAC: hardware-vs-emulation distinction unclear from snippets — flagged unverified. Internet-for-KV: no runtime, position piece.

### 19. Tutti and ObjectCache — SSD-backed and object-storage KV reuse (May preprint, in-window discussion)

- References: [Tutti (arXiv:2605.03375)](https://arxiv.org/abs/2605.03375) — Making SSD-Backed KV Cache Practical for Long-Context LLM Serving · [ObjectCache (arXiv:2605.22850)](https://arxiv.org/abs/2605.22850) — Layerwise Object-Storage Retrieval for KV Cache Reuse. Companion technical review (in window): [Tutti technical review (June 21, 2026)](https://www.zhongzhuzhou.org/blog/2026-06-21-tutti-technical-review-en/).
- Summary: Two May 2026 preprints (borderline pre-window) whose reception and follow-up landed in the June-August window. **Tutti** removes the CPU from the KV-cache critical path via a GPU-side `io_uring` for async GPU-direct object I/O plus slack-aware I/O scheduling: **78.3% lower TTFT vs GDS-enabled LMCache, 2× higher achievable request rate, 27% lower serving cost**. **ObjectCache** (HPE + ETH) co-designs an S3-compatible protocol where a request carries a descriptor naming hash-addressed KV chunks, model layout, delivery order, and RDMA target — the server gathers ranges and delivers layer-major payloads directly to serving nodes. Together they are the academic counterparts to Pure KVA and MinIO MemKV (§A #5, #15).
- Novelty: High. Tutti's GPU-io_uring path is the cleanest published implementation of removing the CPU intermediary from KV-cache I/O; ObjectCache is the first serious protocol design for KV over S3.
- Impact: High. Both directly inform what a production "KV cache is a storage tier" product should look like.
- Runtime evaluation: Yes for both — Tutti vs LMCache+GDS on named workloads; ObjectCache reports only 5.6% latency over local DRAM at 64K context.

### 20. KVDrive — holistic multi-tier KV cache in SIGMOD/PACMMOD 2026 (June 2026)

- Reference: [KVDrive: Holistic Multi-Tier KV Cache Management for Long-Context LLM Inference (PACMMOD June 2026 issue)](https://dl.acm.org/doi/10.1145/3802077) · [arXiv:2605.18071](https://arxiv.org/abs/2605.18071).
- Summary: Multi-tier (GPU/DRAM/SSD) cache manager that jointly orchestrates placement, pipeline scheduling, and cross-tier coordination; restructures the decoding pipeline to overlap I/O with compute. Adapts cache management to attention behavior. Reports **up to 1.74× throughput vs state-of-the-art baselines** while preserving accuracy. Notable as the first DB-venue paper to tackle KV cache placement holistically, complementing the concurrent OS/systems work (Strata, HyMCache, Tutti).
- Novelty: Medium-high. The DB-venue framing is the fresh angle — treats KV cache as a storage-hierarchy scheduling problem, which lets it borrow query-optimizer intuitions.
- Impact: Medium-high for cross-community exchange between the DB and ML-systems literatures.
- Runtime evaluation: Yes — vs multiple named baselines on long-context workloads.

---

## C. Additional context (demoted / borderline / non-primary entries)

Weaker or borderline items that would be omitted from a normal-week list but merit mention in a catch-up run.

- **Cache-Warm-Pays / provider TTL economics** — [arXiv:2607.19214](https://arxiv.org/abs/2607.19214) (late July 2026). Client-side keepalive that replays a prefix on a timer to keep the provider's prefix cache warm; quantifies that the community-standard 30-second ping is ~8× more expensive than necessary and recommends pings just under provider TTL (~4 min for Anthropic's 5-min TTL) for up to 12.5× cost reduction on post-pause requests. Directly relevant to the GPT-5.6 30-min TTL and 1.25× cache-write premium in §A #9.
- **CompressKV (semantic retrieval heads)** — [arXiv:2606.24467](https://arxiv.org/abs/2606.24467) (June 23). Attacks a real GQA-specific failure mode of H2O by evicting on semantic-retrieval-head attention only rather than all-head averages; keeps ≥97% of full-cache LongBench QA at 3% budget. Quality-focused (no runtime).
- **Block-GTQ RoPE-aware bit allocation** — [arXiv:2606.24033](https://arxiv.org/abs/2606.24033) (June 23). First KV-quant bit-allocation aware of RoPE geometry; 32–80% MAE reduction at 2–3 bpv for K-only. Diagnostic-quality only.
- **OptR (output-aware INT2 KV rotation)** — [arXiv:2608.02691](https://arxiv.org/abs/2608.02691) (August 3). Argues prior rotation-based INT2 KV (OSCAR, QuaRot) optimize the wrong objective; learns per-head rotations minimizing post-W_O attention-output error under INT2.
- **MemDecay (region-aware eviction for agents)** — [arXiv:2607.10582](https://arxiv.org/abs/2607.10582) (July 12). Training-free eviction with region labels (system, plan, user, tool-in, tool-out, retrieval, scratchpad). Small-model quality only.
- **Structural-role bias in H2O-style eviction** — [arXiv:2607.13205](https://arxiv.org/abs/2607.13205) (July 14). Diagnoses ~1.8× over-retention of JSON delimiter tokens; documents a catastrophic 88%→0% exact-match drop and closes 63–98% of the gap retraining-free.
- **Error certificates for KV eviction (randomized design)** — [arXiv:2607.21475](https://arxiv.org/abs/2607.21475) (July 23). Poisson-sampled tail retention + Hájek softmax correction + variance estimator → per-step, per-token error certificates with ~0.97 empirical coverage. Rare statistical-rigor entry in the eviction literature.
- **The Risk of KV Cache Compression (theory)** — [arXiv:2607.01520](https://arxiv.org/abs/2607.01520) (July 1). Casts KV compression as sparse approximation; derives minimax risk bounds under causal masking. Theory-only.
- **Spatial prefix caching for wireless-edge LLM inference** — [arXiv:2608.01126](https://arxiv.org/abs/2608.01126) (August 2). Stochastic geometry + queueing model of prefix-cache placement across geographically dispersed edge GPUs. Analytical, no hardware.
- **CacheWise (KVCache for LLM coding agents)** — [arXiv:2606.16824](https://arxiv.org/abs/2606.16824) (June 15). Prefix-aware scheduling + reuse-aware eviction from tool-call metadata; **2–2.6× fewer evictions and up to 3.5× shorter session-completion time on collected traces**, on top of vLLM.
- **Topology-aware data movement for disaggregated GPU inference** — [arXiv:2607.28633](https://arxiv.org/abs/2607.28633) (late July). Discovers interconnect hierarchy at startup, picks per-transfer transport (NVLink / IB / TCP — 72× bandwidth spread), pipelines layer-by-layer KV transmission with compute. Argues DistServe/Splitwise/Mooncake leave 60–85% of transfer latency hideable behind compute.
- **HiLS-Attention (Tencent Hunyuan)** — [arXiv:2607.02980](https://arxiv.org/abs/2607.02980) (July 3). End-to-end trainable chunk-wise sparse attention with per-query independent chunk attention; extrapolates >64× training-context length at 90% retrieval accuracy. Model release `tencent/HiLS-Attention-7B`.
- **CoSA (proxy-kernel co-designed sparse attention)** — [arXiv:2607.25291](https://arxiv.org/abs/2607.25291) (July 28). Two-stage training-free sparse attention with a kernel-aware proxy plus ordered-skipping kernel that uses in-kernel exact logits to push effective sparsity budget lower.
- **HiKV (importance-aware KV accelerator, IEEE TCAS-I)** — [arXiv:2607.22389](https://arxiv.org/abs/2607.22389) (July 24). Algorithm/hardware co-design; reconfigurable importance sorter across two-stage eviction; **up to 7.95× attention speedup and 90% energy reduction** vs vanilla KV cache.
- **Counterfactual audit of Block-Sparse Flash Attention** — [arXiv:2608.01676](https://arxiv.org/abs/2608.01676) (August 2). Dense-calibrated audit injecting Gold/Poison/Benign probe blocks; documents BSFA changing output decisions in 13/16 tested cells.
- **Robust KV cache management under output-length uncertainty** — [arXiv:2607.16892](https://arxiv.org/abs/2607.16892) (July 18). Jointly optimizes parallelism config, per-class KV reservation, cross-heterogeneous routing, and prefix caching.
- **Survey — From Tensor Buffer to Distributed Memory Hierarchy** — [arXiv:2607.02574](https://arxiv.org/abs/2607.02574) (late June / early July). Classifies 30+ KV systems along locality / lifetime / ownership / substrate; identifies five archetypes (local-paged, disaggregated-pipeline, shared-store, memory-pool, hybrid-tier).
- **Survey — System-Aware KV Cache Optimization (Findings of ACL 2026)** — [arXiv:2607.08057](https://arxiv.org/abs/2607.08057) (July 9). Temporal × spatial × structural taxonomy. Companion GitHub: [Awesome-KV-Cache-Optimization](https://github.com/DefTruth/Awesome-KV-Cache-Optimization).
- **Workload-aware caching for multi-agent systems** — [arXiv:2607.20495](https://arxiv.org/abs/2607.20495). Eviction score combining recomputation cost + DAG dependency count + agent invocation frequency; **up to 64.7% latency reduction vs uncached, 31.1% vs next-best finite policy**.
- **SOSP '26 accepted lists (borderline — conference in October, acceptance in-window)** — [SOSP '26 accepted papers](https://sigops.org/s/conferences/sosp/2026/accepted.html). Two cache-adjacent items worth watching: **VoliStorM** (a crash-consistent I/O cache with two kernels sharing one cache instead of two mirrored buffers) and **XTRA** (unifying cache coherence and concurrency control for distributed transactions in a CXL pod). Titles only; PDFs not yet distributed.
- **CacheLib 2026.05.25 release (Meta)** — [Phoronix coverage](https://www.phoronix.com/news/CacheLib-2026.05.25) · [github.com/facebook/CacheLib](https://github.com/facebook/CacheLib). First tagged release since June 2024; ships two years of accumulated changes without a formal changelog, promoted publicly because 2026 DRAM prices are making hybrid DRAM+SSD caching acutely attractive again. Signals Meta re-committing to OSS after a long hiatus. Borderline (May 25 is 2 weeks pre-window) but the follow-on community discussion continued through June.
- **SGLang v0.5.17 (August 8, 2026)** — release-only, no dedicated cache blog. HiCache/HiSparse tuning continues issue/PR-tracked.
- **xAI Grok 4.20 shared KV cache for multi-agent council** — [xAI docs](https://docs.x.ai/). Grok 4.20 reuses a **shared KV cache across a four-agent council on Colossus** so overhead is ~1.5–2.5× a single call rather than 4×; xAI routes a conversation's requests to the same server (cache affinity). Borderline for the window — I could not pin a June–August 2026 primary post; inclusion depends on when the shared-KV disclosure landed.
- **Mistral Regional Endpoints + Priority Tier** — [Mistral changelog](https://docs.mistral.ai/resources/changelogs) (August 11, 2026). Regional pinning (EU/US, 10% surcharge) plus a Priority Tier at 1.75× list with 99.5% SLA. Regional pinning is what makes prefix-cache hits reliable at all — necessary infrastructure for serious cache-affinity, though not a caching mechanism itself. `mistral-inference` repo was archived June 16, 2026 in favor of hosted APIs.
- **GLM-5.x with DeepSeek Sparse Attention** — [glm5.ai](https://glm5.ai/). GLM-5 adopted DeepSeek Sparse Attention (DSA) for 200K context; GLM-5.1/5.2 layered in IndexShare attention and MTP speculative decoding. **GLM-5.5 launch was announced for August 2026** with trillion-parameter scaling — flagged borderline because verification that it shipped before 2026-08-16 could not be established.
- **NVIDIA developer.nvidia.com in-window content** — direct fetches blocked. Search snippets reference July 2026 posts on Dynamo + NIXL, KV cache offload to NVMe, and extensions of the "5× faster TTFT with early KV reuse" story. Flagged unverified; needs a direct read before quoting.
- **Google DeepMind / Google Research / Meta FAIR** — no in-window DeepMind or FAIR blog post specifically focused on KV cache surfaced in this sweep. ICML 2026 (July) papers on hierarchical sparse attention and memory-caching RNNs exist but their DeepMind attribution and headline dates were not independently confirmed — flagged as a gap to backfill next week rather than fabricate.

---

## Cross-cutting observations

- **"KV cache is a storage product" is now shipping, not aspirational.** VAST × AMD, Pure KVA over S3/NFS, MinIO MemKV, AWS KNFSD, and Google Rapid Cache all shipped named, priceable in-window offerings. The HPCwire piece (§A #15) is the correct read: HBM is being pushed up, and everything from CXL DRAM to NVMe to S3-fronted object stores is being pulled in as the durable KV-cache tier. Academic (Strata, HyMCache, Tutti, ObjectCache, KVDrive) and vendor tracks are converging on the same operator interface.
- **Hybrid linear-attention PIC is the year's live open problem.** Kimi K3 shipping with a KDA-aware prefix-caching implementation upstreamed to vLLM (§A #2) collides with HYPIC vs LinearKV (§B #16), which take opposite methodological positions six weeks apart on the same design space. The next quarter will pick a de facto answer.
- **Two frontier-lab consequences to watch:** (1) Anthropic dropping non-1M Opus variants (§A #8) turns prompt caching from an optimization into a requirement — cache economics are load-bearing when 1M is the floor. (2) OpenAI's move to *explicit* prompt-cache breakpoints (§A #9) aligns the two largest closed APIs on the same cache-control model, which is the substrate LangChain Deep Agents (§A #10) and similar middleware exploit.
- **Cache-aware Kubernetes routing crossed into "recommended default" this window.** The Red Hat / llm-d documentation series (§A #11) codifies EPP-based cache-affinity routing and FP8 KV as standard operator advice for OpenShift AI; Ray Serve LLM (§A #12) matched vllm-router perf. This is what the OSDI-blessed Strata (§A #3) plugs into on the K8s side.
- **CXL-KV is transitioning from vision to systems papers.** SAC (cache-line), HyMCache (DRAM+SSD), and Internet-for-KV (cross-datacenter) all landed in-window at three different granularities. This is where the next wave of academic cache work is aimed.
- **Security and economics have joined the caching conversation.** HijackKV (USENIX Sec '26; §B #17) is the first real attack on PIC; Cache-Warm-Pays (§C) is the first careful economic analysis of provider TTLs. These are the non-throughput frontiers.
- **Statistical rigor entering the eviction literature.** Error-Certificates (§C) and Risk-of-KV-Compression (§C) together mark a theory step-up beyond H2O-style empiricism.

---

## Coverage self-check

Explicit checks against the source list in the task prompt:

- Frontier AI labs: Anthropic (Sonnet 5, Opus 5, Inference Hooks — §A #8), OpenAI (GPT-5.6 — §A #9), Moonshot / Kimi (K3 — §A #2), ByteDance (Doubao Seed 2.1 — §A #14), Tencent (Hunyuan Hy3 — §A #13), xAI (Grok 4.20 — §C, borderline), Mistral (Regional Endpoints — §C), Zhipu / Z.ai (GLM-5.x — §C, borderline). **Gaps:** Google DeepMind / Google Research (no confirmed in-window KV-cache blog surfaced), Meta / FAIR (no confirmed in-window post), Cohere, Apple ML Research, Amazon Science, Baidu. Flagged in §C.
- Inference-stack vendors: vLLM (§A #1, #2), SGLang (§C — v0.5.17, no dedicated cache blog), TensorRT-LLM (no in-window post confirmed), NVIDIA Dynamo (§A #5 Pure integration; §C developer-blog unverified), llm-d (§A #11), LMCache (§C, mostly quiet in window after June 2 positioning post), KServe (no in-window blog confirmed), Red Hat AI (§A #11), Together AI (no in-window post confirmed after OSCAR from prior window), Fireworks (§A #10), Anyscale (§A #12), Databricks (§A #6), Modal / Replicate / RunPod (no in-window cache blog confirmed).
- Storage vendors: CacheLib (§C, borderline), MinIO (§A #15), AWS (§A #7), Azure (no in-window cache-specific post surfaced), GCP (§A #7), Snowflake (§A #6), Databricks (§A #6), VAST (§A #4), WEKA (no fresh in-window post — coverage in prior report stands), Pure (§A #5). RocksDB / Ceph: no in-window cache-specific post surfaced.
- Systems and ML venues: OSDI '26 covered (§A #3 Strata); ACL 2026 Findings covered (§C — Jiang survey); SIGMOD / PACMMOD 2026 covered (§A #20 KVDrive); USENIX Security '26 covered (§B #17 HijackKV); SOSP '26 acceptance list covered (§C VoliStorM, XTRA); IEEE TCAS-I covered (§C HiKV). ATC '26 / SIGCOMM '26 / HotStorage '26 / VLDB '26: agent search budget exhausted before program lists could be enumerated — flagged as sweep gaps.
- arXiv: 2606, 2607, 2608 prefixes swept for KV/cache/attention/inference keywords across cs.DC, cs.LG, cs.CL, cs.OS, cs.AR (§B / §C).
- Trackers: Awesome-KV-Cache-Optimization (§C, referenced in Jiang survey entry). Hacker News not swept end-to-end this run.

---

## References

- [vLLM Blog — Efficient Decode Context Parallelism with vLLM (Aug 7, 2026)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism)
- [vLLM Blog — Kimi K3 Day-0 (July 27, 2026)](https://vllm.ai/blog/2026-07-27-k3)
- [vLLM Blog — Kimi K3 Preview (July 22, 2026)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview)
- [vLLM Blog — MiniMax M3 Day-0 (June 12, 2026)](https://vllm.ai/blog/2026-06-12-minimax-m3-vllm)
- [vLLM Blog — Mooncake Store integration (May 6, 2026, baseline)](https://vllm.ai/blog/2026-05-06-mooncake-store)
- [Strata: Hierarchical Context Caching for Long-Context LLM Serving (OSDI '26; arXiv:2508.18572)](https://arxiv.org/abs/2508.18572)
- [OSDI '26 technical sessions](https://www.usenix.org/conference/osdi26/technical-sessions)
- [VAST Data — Beyond HBM Limits: Accelerating Inference with VAST + AMD](https://www.vastdata.com/blog/beyond-hbm-limits-accelerating-inference-with-vast-amd)
- [Blocks & Files — Instinctive and EPYC: VAST Data / AMD collaboration (July 23, 2026)](https://www.blocksandfiles.com/flash/2026/07/23/instinctive-and-epyc-vast-data-sets-up-widespread-amd-cpu/gpu-collaboration/)
- [VAST Data — Stop Wasting GPU Cycles: Practical Guide to Right-Sizing KV Cache](https://www.vastdata.com/blog/stop-wasting-gpu-cycles-a-practical-guide-to-right-sizing-kv-cache)
- [Pure Storage — 20× Faster Inference: First KV Cache for S3 and NFS](https://blog.purestorage.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/)
- [Pure Storage — Pure KVA integrates NVIDIA Dynamo](https://blog.purestorage.com/news-events/pure-kva-integrates-nvidia-dynamo-for-scalable-low-latency-llm-inference/)
- [Pure//Launch July Edition](https://blog.purestorage.com/products/pure-launch-blog-july-edition/)
- [Databricks — Accelerating LLM Inference with Prompt Caching for Open-Source Models (May 22, 2026)](https://www.databricks.com/blog/accelerating-llm-inference-prompt-caching-open-source-models-databricks)
- [Snowflake Engineering — SQL Performance Improvements 2026](https://www.snowflake.com/en/blog/engineering/sql-performance-improvements-2026/)
- [Snowflake Engineering — Interactive Analytics Major Updates](https://www.snowflake.com/en/blog/engineering/interactive-analytics-major-updates/)
- [AWS — Introducing KNFSD File Cache](https://aws.amazon.com/blogs/media/introducing-knfsd-file-cache-extending-your-nfs-storage-into-the-cloud/)
- [AWS What's New — KNFSD File Cache (July 2026)](https://aws.amazon.com/about-aws/whats-new/2026/07/knfsd-file-cache/)
- [Google Cloud — Rapid Cache turbocharges object storage for AI/analytics](https://cloud.google.com/blog/products/storage-data-transfer/cloud-storage-rapid-turbocharges-object-storage-for-ai-analytics)
- [Google Developers Blog — Colossus to PyTorch via GCSFuse + Rapid Bucket](https://developers.googleblog.com/speeding-up-ai-bringing-google-colossus-to-pytorch-via-gcsfs-and-rapid-bucket/)
- [Anthropic — Claude Sonnet 5 System Card PDF](https://www-cdn.anthropic.com/480e0bb54327b9622282e9c39a83a4f490ed377e/Claude%20Sonnet%205%20System%20Card.pdf)
- [Anthropic — Inference Hooks for Claude Enterprise](https://platform.claude.com/docs/en/manage-claude/inference-hooks)
- [OpenAI — Introducing GPT-5.6](https://openai.com/index/gpt-5-6/)
- [AWS ML Blog — Explicit Prompt Caching for GPT-5.6 on Bedrock](https://aws.amazon.com/blogs/machine-learning/introducing-explicit-prompt-caching-for-openai-gpt-5-6-models-on-amazon-bedrock/)
- [Fireworks AI — GLM 5.2 Fast on Fireworks (July 8, 2026)](https://fireworks.ai/blog/glm-5p2-fast)
- [LangChain — Prompt Caching with Deep Agents (August 6, 2026)](https://www.langchain.com/blog/deep-agents-prompt-caching)
- [Red Hat Developer — Intelligent Inference Scheduling with llm-d (June 11, 2026)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai)
- [Red Hat Developer — Designing Distributed AI Inference (June 22, 2026)](https://developers.redhat.com/articles/2026/06/22/designing-distributed-ai-inference-core-concepts-and-scaling-dimensions)
- [Red Hat Developer — Optimizing Distributed AI Inference (June 24, 2026)](https://developers.redhat.com/articles/2026/06/24/optimizing-distributed-ai-inference-advanced-deployment-patterns)
- [Red Hat Developer — Trace Kubernetes Resources for llm-d Model Serving (August 5, 2026)](https://developers.redhat.com/articles/2026/08/05/trace-kubernetes-resources-llm-d-model-serving)
- [IBM Research — KV-Cache Wins You Can Feel: AI-Aware LLM Routing on Kubernetes](https://research.ibm.com/publications/kv-cache-wins-you-can-feel-building-ai-aware-llm-routing-on-kubernetes)
- [Anyscale — High Performance Distributed Inference with Ray Serve LLM (June 18, 2026)](https://www.anyscale.com/blog/high-performance-distributed-inference-ray-serve-llm-vllm-google-kubernetes-gke)
- [Tencent Hunyuan lineage overview (secondary)](https://presenc.ai/research/tencent-hunyuan-model-lineage-2026)
- [HowAIWorks — Hunyuan model reference](https://howaiworks.ai/models/hunyuan)
- [DataNorth — ByteDance Doubao Seed 2.1 Pro & Turbo](https://datanorth.ai/news/bytedance-releases-seed-2-1-pro-and-seed-2-1-turbo)
- [The Register — MinIO pitches persistent memory for agents (July 29, 2026)](https://www.theregister.com/storage/2026/07/29/minio-pitches-persistent-memory-for-agents-with-work-to-finish/)
- [MinIO AIStor Cache blog](https://www.min.io/blog/aistor-cache)
- [HPCwire — Why Memory Pool Architectures Will Redefine KV Cache (July 27, 2026)](https://www.hpcwire.com/2026/07/27/why-memory-pool-architectures-will-redefine-kv-cache-for-ai-inference/)
- [HYPIC (arXiv:2607.01299)](https://arxiv.org/abs/2607.01299)
- [LinearKV (arXiv:2608.11231)](https://arxiv.org/abs/2608.11231)
- [HijackKV (arXiv:2607.19957)](https://arxiv.org/abs/2607.19957)
- [HyMCache (arXiv:2607.18141)](https://arxiv.org/abs/2607.18141)
- [SAC — CXL disaggregated KV (arXiv:2606.19746)](https://arxiv.org/abs/2606.19746)
- [Internet for the KV Cache (arXiv:2608.01526)](https://arxiv.org/abs/2608.01526)
- [Tutti — SSD-backed KV cache (arXiv:2605.03375)](https://arxiv.org/abs/2605.03375)
- [Tutti technical review (June 21, 2026)](https://www.zhongzhuzhou.org/blog/2026-06-21-tutti-technical-review-en/)
- [ObjectCache — S3 KV retrieval (arXiv:2605.22850)](https://arxiv.org/abs/2605.22850)
- [KVDrive (PACMMOD June 2026)](https://dl.acm.org/doi/10.1145/3802077) · [arXiv:2605.18071](https://arxiv.org/abs/2605.18071)
- [Cache-Warm-Pays (arXiv:2607.19214)](https://arxiv.org/abs/2607.19214)
- [CompressKV (arXiv:2606.24467)](https://arxiv.org/abs/2606.24467)
- [Block-GTQ (arXiv:2606.24033)](https://arxiv.org/abs/2606.24033)
- [OptR (arXiv:2608.02691)](https://arxiv.org/abs/2608.02691)
- [MemDecay (arXiv:2607.10582)](https://arxiv.org/abs/2607.10582)
- [Structural-role bias in H2O eviction (arXiv:2607.13205)](https://arxiv.org/abs/2607.13205)
- [Error certificates for KV eviction (arXiv:2607.21475)](https://arxiv.org/abs/2607.21475)
- [Risk of KV Cache Compression (arXiv:2607.01520)](https://arxiv.org/abs/2607.01520)
- [Spatial prefix caching for wireless edge (arXiv:2608.01126)](https://arxiv.org/abs/2608.01126)
- [CacheWise (arXiv:2606.16824)](https://arxiv.org/abs/2606.16824)
- [Topology-aware data movement (arXiv:2607.28633)](https://arxiv.org/abs/2607.28633)
- [HiLS-Attention (arXiv:2607.02980)](https://arxiv.org/abs/2607.02980)
- [CoSA (arXiv:2607.25291)](https://arxiv.org/abs/2607.25291)
- [HiKV (arXiv:2607.22389)](https://arxiv.org/abs/2607.22389)
- [BSFA counterfactual audit (arXiv:2608.01676)](https://arxiv.org/abs/2608.01676)
- [Robust KV cache mgmt under output-length uncertainty (arXiv:2607.16892)](https://arxiv.org/abs/2607.16892)
- [Survey — From Tensor Buffer to Distributed Memory Hierarchy (arXiv:2607.02574)](https://arxiv.org/abs/2607.02574)
- [Survey — System-Aware KV Cache Optimization (arXiv:2607.08057)](https://arxiv.org/abs/2607.08057)
- [Workload-aware caching for multi-agent systems (arXiv:2607.20495)](https://arxiv.org/abs/2607.20495)
- [SOSP '26 accepted papers](https://sigops.org/s/conferences/sosp/2026/accepted.html)
- [CacheLib 2026.05.25 (Phoronix)](https://www.phoronix.com/news/CacheLib-2026.05.25) · [github.com/facebook/CacheLib](https://github.com/facebook/CacheLib)
- [Mistral changelog](https://docs.mistral.ai/resources/changelogs)
- [xAI docs](https://docs.x.ai/)
- [glm5.ai](https://glm5.ai/)
- [Awesome-KV-Cache-Optimization](https://github.com/DefTruth/Awesome-KV-Cache-Optimization)
