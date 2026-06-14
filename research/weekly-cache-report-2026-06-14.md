# Weekly Cache Research Report — 2026-06-14

**Run type:** Normal weekly run. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Search horizon: 2026-06-08 → 2026-06-14 (the 7 days following the prior report), with an explicit sweep of arXiv prefixes `2606.07xxx`–`2606.14xxx` so cross-boundary papers are not dropped. Target was ~5 entries; expanded to 11 primary entries because four inference engines cut releases in window (vLLM v0.23.0, SGLang v0.5.13, TensorRT-LLM v1.3.0rc18, FlashInfer v0.6.13rc1), WEKA's OCI Augmented Memory Grid validation finally landed as a peer-cited wire release, three frontier-lab model events (Apple WWDC, Moonshot Kimi K2.7-Code, Zhipu GLM-5.2) shipped cache-relevant mechanisms, four storage / data-platform vendors (Microsoft Build, Databricks, VAST × Megaport, Redis × AWS) anchored the agentic-storage tier, vLLM landed the first diffusion-LLM serving path in a major engine, and a thick arXiv batch of long-context KV papers landed (Can I Buy Your KV Cache?, ReasonAlloc, Prefilling-dLLM, VIA-SD, EntropyInfer, FlashMemory, SpectrumKV, SIFT, …).

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** novelty of mechanism, potential systems / production impact, and whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial."

**Organization:** (A) production measurements / empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces.

**Methodology caveat:** As in prior weeks, arxiv.org, vllm.ai, lmsys.org/blog, blog.lmcache.ai, weka.io, vastdata.com, and several vendor blog roots returned 403 to direct fetches this period; details were reconstructed from search-index snippets cross-checked against secondary write-ups (Marktechpost, PR Newswire, Blocks & Files, AIwire, Phoronix) and against GitHub release pages where reachable. Treat experimental figures attributed to arXiv preprints and vendor press releases as "as-claimed" pending a PDF / source read. Several arXiv submission dates were inferred from ID prefix bands and search-snippet phrasing rather than retrieved timestamps — those are flagged inline as borderline. The Zhipu GLM-5.2 date is sourced via a secondary aggregator (aitoolly.com) and should be reverified against zhipuai.cn when reachable.

---

## A. Production measurements and empirical studies

### 1. vLLM v0.23.0 — multi-tier KV offload + object-store secondary tier shipped as default; first diffusion-LLM serving path (June 13, 2026)

- Reference: [vLLM v0.23.0 release notes (June 13, 2026)](https://github.com/vllm-project/vllm/releases). Companions: [vLLM blog — DiffusionGemma (June 10)](https://blog.vllm.ai/2026/06/10/diffusion-gemma.html), [vLLM × DeepLearning.AI course (June 3)](https://vllm.ai/blog/2026-06-03-deeplearning-ai-vllm-course).
- Summary: v0.23.0 is the next minor after v0.22.x and continues the HMA/Mooncake consolidation of the prior cycle. The cache-relevant changes are (a) **multi-tier KV-cache offloading with an object-store secondary tier enabled by default through the unified connector API**, (b) **selective prefix-cache retention for the sliding-window KV cache** in DeepSeek-V4 (which previously interacted poorly with HiCache-style schemes), (c) per-request offload policies via lifecycle hooks, (d) **token-offset selective offload and block-aligned page sizing**, (e) Model Runner V2 advancing toward default with a FlashInfer sampler and breakable CUDA graphs, (f) +20% from a CUTLASS FP8 scaled-mm padding-bypass and 9–14% from MoE permutation-buffer pre-allocation. Headline counts (per the release notes): 408 commits, ~200 contributors. The companion **DiffusionGemma** post on June 10 is the more architecturally novel item: it is **the first diffusion-LLM (dLLM) supported natively by vLLM**, requiring bidirectional attention, iterative block-based refinement, and a custom sampling path exposed through a new `ModelState` abstraction — i.e., the first time a major serving engine had to break the autoregressive-KV-cache assumption itself. Reported wall-clock: ~1,288 tok/s on H200 (FP8) for a 26B Gemma-4-backbone dLLM, ~700 tok/s on RTX 5090, ~1,000+ tok/s on H100, with a claimed 4× speedup vs. autoregressive Gemma at iso-quality.
- Novelty: Medium-high. The connector-driven multi-tier offload is the natural completion of the prior cycle's HMA work and brings vLLM in line with what LMCache, Mooncake, and the storage-vendor connectors have been pitching. The dLLM path is the genuinely new piece — the first time the assumption that "KV cache = causal, append-only" gets challenged inside a production serving runtime.
- Impact: High and immediate. v0.23.x is the production line operators will run for the next quarter; the default-on object-store tier finally removes the "you have to opt in to use disk" friction that kept HMA gated. The dLLM path is small-volume today but is the right substrate for the diffusion-LLM wave (DiffusionGemma, Inception, Mercury Coder follow-ons).
- Runtime evaluation: Partial. Release notes ship per-feature micro-numbers (CUTLASS +20%, MoE +9–14%) but no end-to-end TTFT/throughput sweep for the offload path; DiffusionGemma blog publishes wall-clock tok/s on three SKUs at FP8 but not at long context.

### 2. SGLang v0.5.13 — Spec V2 default, HiCache default for hybrid models, MLA sparse-attention kernels (June 13, 2026)

- Reference: [SGLang v0.5.13 release notes (June 13, 2026)](https://github.com/sgl-project/sglang/releases). Companions: [LMSYS — Heterogeneous CPU+GPU EPD Disaggregation (June 1)](https://www.lmsys.org/blog/2026-06-01-hetero-epd/), [LMSYS PhD Fellowship (June 8)](https://www.lmsys.org/blog/2026-06-08-lmsys-phd-fellowship/).
- Summary: A minor with three cache-relevant defaults flipped. **Spec V2** (tree-drafted speculative decoding) becomes the default speculative path; **HiCache** is enabled by default for hybrid (state-space + transformer) models, which was previously the long-standing blocker for getting hierarchical KV to compose with Mamba/RWKV layers; piecewise / breakable CUDA-graph coverage extends across more shapes; **DeepSeek-V4 context parallelism and MLA sparse-attention kernels** ship; Day-0 support for Nemotron 3 Ultra, Step-3.7-Flash, Cosmos3, FLUX.2-Klein; **decode-side radix caching for PD-disaggregated serving**. The decode-side radix-cache piece matters because radix caching on the prefill side has been canonical SGLang behavior since 0.4 but extending it across the PD boundary is what lets a disaggregated cluster serve agentic workloads without re-fingerprinting prefixes per stage.
- Novelty: Low–medium as engineering; high as a defaults change. Flipping HiCache to default-on for hybrid models is the kind of change that quietly fixes regressions across a fleet without operator action.
- Impact: High for SGLang HiCache/HiSparse operators (continuing the May 26 v0.5.12.post1 accuracy-fix story from the prior report). Decode-side radix caching is a real fix to a recurrent disaggregation pain point.
- Runtime evaluation: No new headline numbers in the notes; the operational improvements are framed as defaults rather than benchmarked deltas. The independent Heterogeneous CPU+GPU EPD post (June 1, pre-window context) reported ~1.2–1.3× P99 TTFT improvement at saturation for vision-encoder-offloaded multimodal serving.

### 3. TensorRT-LLM v1.3.0rc18 + FlashInfer v0.6.13rc1 — MLA sparse-attention backends, NIXL 1.0.1, CUDA-VMM zero-copy KV, Blackwell GQA decode kernel (June 10, 2026)

- References: [TensorRT-LLM v1.3.0rc18 release notes (June 10, 2026)](https://github.com/NVIDIA/TensorRT-LLM/releases) · [FlashInfer v0.6.13rc1 (June 10, 2026)](https://github.com/flashinfer-ai/flashinfer/releases). Companion: [NVIDIA Tech Blog — Scaling Expert Parallelism Part 1 (June 5, pre-window)](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/).
- Summary: TRT-LLM rc18 lands two cache-relevant pieces. First, the prior cycle's CUDA-IPC-based DWDP (Dynamic Worker Data Path) was refactored to **CUDA VMM + MNNVL**, which is what enables **zero-copy KV-cache sharing across nodes** without copying through host memory — the missing piece for fully disaggregated multi-node serving on Hopper/Blackwell. Second, **two new MLA sparse-attention backends** (`FLASHMLA_SPARSE_DSV4`, `FLASHINFER_MLA_SPARSE_DSV4`) for DeepSeek-V4-class models, plus a fused masked-gather + finalize-scale Triton kernel in the DeepGemmFusedMoE path, plus a Nemotron-H NVFP4-on-Hopper checkpoint path, plus a NIXL upgrade to v1.0.1 and UCX to 1.21. FlashInfer rc1 lands the **Blackwell GQA decode kernel via cute-dsl**, the **recurrent-KDA decode kernel with per-K gating**, and — most importantly for correctness — a fix preventing **silent corruption of scale factors when `global_scale` is not float32**. Both projects continue to use the **block-sparse-row (BSR)** KV representation as a unifying abstraction across paged, radix-tree, and tree-mask layouts.
- Novelty: Medium. CUDA VMM + MNNVL for zero-copy distributed KV is the technically novel piece; the MLA sparse backends and NVFP4 paths are increments. The FlashInfer scale-factor-corruption fix is a quiet correctness story of the kind that under-reports the field's actual reliability gap (compare the SGLang HiCache GSM8K 0.825 → 0.960 fix in the prior report).
- Impact: High for the NVIDIA serving stack. Zero-copy multi-node KV is the precondition for production NVL72-scale disaggregation; the two MLA sparse backends are what TRT-LLM operators will pick up for DeepSeek-V4 long-context serving.
- Runtime evaluation: No headline numbers in the rc release notes themselves; the MLA sparse-backend gains will arrive in the next tech-blog post. The FlashInfer scale-factor fix is binary (silent corruption → no corruption), which is the right way to report a correctness fix.

### 4. WEKA × Oracle Cloud Infrastructure validation — Augmented Memory Grid hits 10× users / 7× tokens-per-GPU on 9-node H100 (June 9–10, 2026)

- Reference: [WEKA — WEKA and Oracle Cloud Infrastructure Validate 10× Throughput Gains for Long-Context AI Inference (PR Newswire, June 9–10, 2026)](https://www.prnewswire.com/apac/news-releases/weka-and-oracle-cloud-infrastructure-validate-10x-throughput-gains-for-long-context-ai-inference-302793789.html). Companions: [WEKA — Memory Wall Solved: 4.2× More Tokens per GPU (June 9)](https://www.weka.io/article/agents-at-scale-escaping-upside-down-tokenomics-with-up-to-4-2x-efficiency), [Unlocking Scalable Inference with WEKA Augmented Memory Grid (June 9)](https://www.weka.io/article/unlocking-scalable-inference-with-weka-augmented-memory-grid), [VAST × Megaport press release (June 9)](https://www.vastdata.com/press-releases/megaport-selects-vast-data-as-the-ai-data-layer).
- Summary: The Augmented-Memory-Grid story that was teased in the May 13 / June 7 prior-report entries hardened into a multi-blog, peer-cited release this week with **9-node OCI bare-metal H100 numbers**: 10× concurrent users, 10× higher token throughput, **7× more tokens per GPU vs. DRAM-only**, 100K-token context windows, and 160–200 Gb/s aggregate KV-cache throughput across the cluster. A separate WEKA blog on a 128-GPU enterprise deployment reports the **GPU-util headline number — 50% → 90%, ~$2M/year compute savings** — alongside a 41× prefill-time reduction at 105K-token input (23.97 s → 0.58 s) and a 153.1 tok/s vs. 55.9 baseline under memory pressure (2.7×). On the same day, **VAST Data announced a Megaport partnership** that exposes VAST's NVIDIA-CMX-style KV tier across Megaport's **1,100+ datacenters** with BlueField-4 DPU acceleration and Spectrum-X Ethernet — i.e., the cross-region KV-cache footprint expands from one cloud to a global fabric.
- Novelty: Medium. The mechanism is the same Augmented Memory Grid / NVIDIA-NIXL plug-in from the prior cycle; the news is the **third-party (OCI) wire-validated number** at 9-node H100 scale, and the cross-region distribution via Megaport. Treat the per-GPU numbers as vendor-attributed but the OCI validation makes the triangulation tighter.
- Impact: High. With MinIO MemKV, WEKA AMG, and VAST CMX all having public production-style numbers by now, the "G3.5" KV tier is no longer aspirational — it is something operators will quote in RFPs.
- Runtime evaluation: Yes — vendor and cloud-provider-attributed TTFT, throughput, tokens/GPU, GB/s, and dollar-cost numbers on real OCI hardware. Aggregate cluster-level numbers; per-tenant fairness and tail-latency-under-failure are the natural next cuts.

### 5. Frontier-lab model-release week — Apple Intelligence WWDC, Moonshot Kimi K2.7-Code, Zhipu GLM-5.2 (June 8–14, 2026)

- References: [Apple — Apple unveils next generation of Apple Intelligence (June 8, 2026)](https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/) · [Marktechpost — Moonshot AI Releases Kimi K2.7-Code (June 12, 2026)](https://www.marktechpost.com/2026/06/12/moonshot-ai-releases-kimi-k2-7-code-a-coding-model-reporting-21-8-on-kimi-code-bench-v2-over-k2-6/) · [aitoolly — Zhipu releases GLM-5.2 (June 13, 2026)](https://aitoolly.com/ai-news/article/2026-06-14-zhipu-ai-releases-glm-52-a-fully-open-source-model-featuring-a-1m-context-window).
- Summary: Three model events in window each landed cache-relevant mechanisms. **Apple WWDC '26** detailed the next-generation on-device 3B model with **KV-cache sharing across transformer blocks (claimed ~37.5% memory reduction)**, 2-bit quantization-aware training, and server-side 8-bit KV-cache quantization with LoRA-based quality recovery — the most architecturally aggressive on-device KV-cache disclosure to date and the direct production sibling of the prior cycle's Apple "KV Prediction" research paper. **Moonshot Kimi K2.7-Code** (1T MoE, 32B active, 256K context, June 12) is the first major Chinese-lab model release in 2026 to ship **explicit cache control with aggressive cache-hit pricing — $0.19/M cached tokens (~80% discount vs. $0.95/M input)** — aligning Chinese frontier-lab API economics with Anthropic/OpenAI's cache-pricing template (and matching the Anthropic Opus 4.8 cache-minimum cut from the prior cycle). **Zhipu GLM-5.2** (744B MoE, 1M-token context, two thinking-effort levels, MIT-licensed open-weights forthcoming) is the new long-context open-weights point — the cache implications (cache-friendly architecture / KV layout at 1M tokens) are not yet disclosed but the 1M-context-on-open-weights datapoint matters for everyone building self-hosted long-context tiers.
- Novelty: Medium-high overall. Apple's cross-block KV sharing as the production default on-device is the most distinctive piece. Kimi's cache-priced API is novelty as economics rather than mechanism — and economics is what drives operator adoption. GLM-5.2's 1M context on open weights matters mostly as a deployment shape.
- Impact: High. The Apple on-device economics (and the 2-bit decoder + KV-sharing combo) will be cited as the on-device reference architecture. The Kimi K2.7-Code cache pricing resets the Chinese-cloud floor for agentic-code economics. GLM-5.2 (if its KV layout is friendly to existing engines) accelerates the open-weights 1M-context tier.
- Runtime evaluation: Partial for Apple (claimed memory-reduction numbers but no end-to-end TTFT under serving), partial for Kimi (pricing as a proxy for cache hit-rate impact, but no published hit-rate distribution), architectural-only for GLM-5.2.

### 6. Microsoft Build 2026 + Databricks Storage Ecosystem + Redis × AWS — the agentic-storage tier as a product category (June 8–10, 2026)

- References: [Microsoft — Building agentic apps with Microsoft Fabric and Microsoft Databases (Build 2026, June 10, 2026)](https://azure.microsoft.com/en-us/blog/microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-microsoft-databases) · [Databricks — Announcing the Databricks storage ecosystem (June 10, 2026)](https://www.databricks.com/blog/announcing-databricks-storage-ecosystem-governing-enterprise-data-estate-wherever-it-lives) · [Redis — What's new in two with Redis: June edition (June 8, 2026)](https://redis.io/blog/whats-new-in-two-with-redis-june-edition).
- Summary: Three vendor announcements within 48 hours all reframe **storage as a cache-first substrate for agents** (vs. the prior decade's storage-as-capacity framing). **Microsoft Build 2026 / Azure** explicitly pitches Azure Blob Storage as a unified cache tier across the AI lifecycle (ingest → checkpoint → inference → agent execution) and quotes per-core (3 MB L2) and system-level (192 MB L3 chiplet) cache budgets as part of the agentic-storage architecture. **Databricks Storage Ecosystem** launches an **OpenSharing** protocol for zero-copy, secure data sharing from on-premises SDS (Pure Storage Everpure private preview now, Qumulo July, VAST August) into Databricks workspaces — explicitly framed as "pull-as-needed cache" instead of replicate-and-cache to address the 2+ ZB enterprise data estate. **Redis Data Integration (RDI)** went GA on AWS with CDC-based continuous sync from primary databases into Redis, framed as **agent-memory freshness** (agents read the latest data without polling), with the Iris/Flex SSD tier from the prior cycle as the persistence backstop.
- Novelty: Medium individually; high as a category-formation week. The "agentic-storage tier" was a marketing phrase a quarter ago and is now three product launches with overlapping language.
- Impact: High and architectural. Combined with the storage-vendor KV-tier announcements from the prior cycle (MinIO MemKV, WEKA AMG, VAST CMX, this week's WEKA × OCI and VAST × Megaport), the picture for 2026-H2 is that **the storage tier and the KV cache tier are converging into a single product category** — and the data-platform vendors (Databricks, Snowflake, Azure, AWS) are racing to own the agent-facing surface of it.
- Runtime evaluation: No (positioning, not benchmarked). The cache-economics claims in the Microsoft Build talk are presented as architecture rather than measured deltas; Databricks OpenSharing has no published cache-hit numbers yet; Redis RDI has no published end-to-end agent-loop latency numbers.

### 7. LMCache joins the PyTorch Ecosystem; CacheBlend roadmap surfaces (week of June 8, 2026)

- References: [PyTorch — LMCache joins PyTorch Ecosystem (~June 2026)](https://pytorch.org/blog/lmcache-joins-pytorch-ecosystem/). Background: [LMCache — A New Chapter for LMCache and the KV Cache Community (June 2, pre-window)](https://blog.lmcache.ai/en/2026/06/02/a-new-chapter-for-lmcache-and-the-kv-cache-community/).
- Summary: One week after the Tensormesh $20M Series A (covered in the prior report), LMCache was admitted to the **PyTorch Ecosystem** — a governance signal more than a code change, but a notable one because it institutionalizes "KV cache as a first-class PyTorch-adjacent object" rather than a per-engine library. The Q2 2026 roadmap published alongside the announcement names **CacheBlend** as the headline feature: KV-cache reuse beyond strict prefix-boundary matching (any contiguous token block can be reused), enabling cache hits in RAG, multi-document, and branched-agent workflows where prefix-only caching gets ~0% hit rate. Claimed gains (per the LMCache messaging): **2.2–3.3× TTFT reduction, 2.8–5× throughput gain** on non-prefix-hit workloads.
- Novelty: Medium. Cache-Blend-style mid-stream reuse has been a research direction (CacheBlend at NSDI '24, AttentionStore, etc.); shipping it inside the LMCache production path is the operational news. The PyTorch-Ecosystem admission is institutional rather than technical.
- Impact: Medium-high. If CacheBlend ships and the 2-3× TTFT numbers survive independent measurement, this is the kind of change that materially extends the workloads for which prefix caching pays off (today: chat; tomorrow: RAG and agent-branch reuse).
- Runtime evaluation: No new in-window numbers — the cited TTFT / throughput figures are aspirational pulled forward from the CacheBlend research paper. Real numbers will follow with the v0.x release.

---

## B. Academic / idea-forward work

### 8. "Can I Buy Your KV Cache?" — KV-cache as a commodity ([arXiv:2606.13361](https://arxiv.org/abs/2606.13361); June 11, 2026)

- Reference: [arXiv:2606.13361](https://arxiv.org/abs/2606.13361). Affiliation: Harbin Institute of Technology Shenzhen. Discussion: [Hacker News item 48508949](https://news.ycombinator.com/item?id=48508949).
- Summary: A marketplace mechanism where **document publishers precompute KV caches once and sell/license them to downstream agents** who load the token-exact KV at inference time and skip prefill entirely. The illustrative economics: serving a 3,774-token document to 80M agent calls drops from ~$1.5M to ~$30K (≈50×) at iso-quality. The "shipping problem" (how do you actually transport precomputed KV across providers / model versions) is finessed via provider-side hosting — i.e., the existing production prompt-caching surface area is repurposed as a publisher-controlled cache offer.
- Novelty: High. The first paper to propose a **publisher → agent KV cache market** with explicit pricing math, distinct from prior "free KV reuse inside a provider" framings (Anthropic/OpenAI prompt-caching) and from prior "share KV across requests within a provider" framings (LMCache, Mooncake). It also reframes who owns the KV cache (the document publisher, not the inference provider).
- Impact: Potentially high if the cross-org-transfer + model-version-binding details survive scrutiny; the paper appears to lean on provider-side hosting precisely because cross-provider KV transfer is not yet a solved problem (different tokenizers, different RoPE bases, different quantization). HN discussion was substantive.
- Runtime evaluation: Partial. Token-exact loading and vLLM-style integration are described; the economic argument is computed at illustrative scale rather than measured on a real publisher trace.

### 9. ReasonAlloc — hierarchical layer-/head-wise KV budget for CoT reasoning ([arXiv:2606.11164](https://arxiv.org/abs/2606.11164); June 9, 2026)

- Reference: [arXiv:2606.11164](https://arxiv.org/abs/2606.11164). Affiliation: multi-institutional (Tsinghua, CUHK, Peking U).
- Summary: Training-free decoding-time KV budget allocator that captures the **"Reasoning Wave"** — the observation that CoT reasoning produces distinct, time-varying per-layer KV-demand profiles instead of the static profiles assumed by SnapKV / H2O / Ada-KV. Hierarchical: per-layer first, then per-head within layer, reallocating to information-rich heads online. Claimed to maintain reasoning accuracy at aggressive global KV-budget caps where uniform-budget methods collapse.
- Novelty: High. First eviction policy to model the *temporal* layer-budget pattern specific to reasoning models — pairs naturally with the prior cycle's SkipKV (sentence-level eviction for reasoning) and with the "Structural Protection Dominates Scoring" negative result (which showed prompt-boundary structure is what matters at extreme cap rates).
- Impact: Medium-high. Reasoning models (R1, o-class, Nemotron Reasoning, MAI-Thinking) are exactly the workload where vanilla eviction policies regress the most, so a reasoning-tuned default has real production headroom.
- Runtime evaluation: Yes — measured at multiple cap ratios on standard reasoning benchmarks; serving-runtime integration (vLLM/SGLang) not yet in window but the policy slots into existing eviction APIs.

### 10. Prefilling-dLLM — predictive prefill / decode disaggregation for diffusion LLMs ([arXiv:2606.10537](https://arxiv.org/abs/2606.10537); June 9, 2026)

- Reference: [arXiv:2606.10537](https://arxiv.org/abs/2606.10537). Affiliation: University of Hong Kong, U Michigan, LMSYS.
- Summary: Training-free **prefill–decode disaggregation for diffusion LLMs**: chunks the prompt KV, caches chunked KV representations, and at decode time selectively reuses top-K chunks with intra-chunk sparsity. Reduces decoding from O(n²) over the full context to O(k²) over a much smaller decode window. Reports **9.1×–28.0× speedup at 8K–32K contexts on LongBench / InfiniteBench**, SOTA among dLLM methods.
- Novelty: High. First disaggregation system tuned to the dLLM execution shape — a direct counterpart on the academic side to the same week's DiffusionGemma in vLLM (entry #1), which is the production-runtime counterpart. Together they mark the moment when the PD-disaggregation literature stops assuming autoregressive decoding.
- Impact: Medium-high if dLLMs continue to mature. With DiffusionGemma now in vLLM, Prefilling-dLLM has an obvious integration target.
- Runtime evaluation: Yes — custom attention kernel with end-to-end speedup measured at multiple context lengths.

### 11. VIA-SD — verification via intra-model routing for speculative decoding ([arXiv:2606.12243](https://arxiv.org/abs/2606.12243); June 10, 2026)

- Reference: [arXiv:2606.12243](https://arxiv.org/abs/2606.12243).
- Summary: A multi-tier speculative-decoding verifier that routes draft tokens through a **"slim verifier" built from a subset of the base model's own layers** for medium-confidence rejections before escalating to the full model. Hierarchical: cheap accept → slim regenerate → full verify. Reports **2.73× mean speedup on agentic workflows, ~30% reduction in full-model calls, outperforms EAGLE3 across 16 datasets**.
- Novelty: High. Intra-model routing as a verifier is a fresh angle — it reuses base-model substructure as the verifier ladder, avoiding the separate draft-model training cost that EAGLE-style speculative decoding has been paying. Composes naturally with EAGLE 3.1 (the long-context acceptance-length fix from the prior cycle).
- Impact: Medium-high. Speculative decoding has been the most volatile of the serving optimizations (acceptance-length regressions, training drift, MoE-specific failure modes); a verifier that needs no separately trained draft model removes a class of operational risk.
- Runtime evaluation: Yes — latency, throughput, and full-model call-rate measured on agentic workloads; engine integration not yet stated in window.

### 12. EntropyInfer (From Rigid to Dynamic) — entropy-guided sparse prefill ([arXiv:2606.09508](https://arxiv.org/abs/2606.09508); June 8, 2026)

- Reference: [arXiv:2606.09508](https://arxiv.org/abs/2606.09508).
- Summary: Characterizes attention heads as **"Rigid Heads"** (consistently low entropy, stable focus) vs. **"Dynamic Heads"** (high or fluctuating entropy) and sparsifies prefill at the head-and-segment granularity accordingly; pairs with a latent-KV compression for decode that conditions on output tokens. Reports **up to 2.39× end-to-end speedup beyond 100K tokens** vs. SnapKV / AdaKV / CritiPrefill on Llama, Qwen, openPangu.
- Novelty: Medium-high. Entropy as the head-classification signal is a clean primitive — orthogonal to the prior cycle's "Structural Protection" negative result (which was about boundary protection) and to ReasonAlloc (which is about temporal allocation). The three together amount to a more mature head/segment-level taxonomy than the field had a month ago.
- Impact: Medium-high if the entropy signal is cheap to compute online (which the paper claims it is).
- Runtime evaluation: Yes — end-to-end measurement at 100K+ context across three model families.

### 13. FlashMemory-DeepSeek-V4 — lookahead sparse attention for ultra-long context decode ([arXiv:2606.09079](https://arxiv.org/abs/2606.09079); June 8–9, 2026)

- Reference: [arXiv:2606.09079](https://arxiv.org/abs/2606.09079).
- Summary: **Proactively keeps only query-critical KV chunks resident on the GPU** during decode by using a lookahead sparse-attention scoring pass. Targets the DeepSeek-V4 / MLA shape and addresses the residual KV-on-HBM bottleneck for ultra-long-context decoding directly. Pairs naturally with the TRT-LLM rc18 MLA sparse backends and the SGLang v0.5.13 MLA sparse kernels of the same week (entries #2, #3).
- Novelty: Medium. Lookahead-guided sparse attention is incremental over Quest / MagicDec / RetrievalAttention; the MLA-specific design and the DeepSeek-V4 tie-in are what make it timely.
- Impact: Medium-high — converges with the engine-side MLA-sparse rollout, so adoption path is clear.
- Runtime evaluation: Yes — GPU-memory reduction and decode quality measured; serving-stack integration not yet stated.

### 14. SpectrumKV — per-token mixed-precision KV for PD-disaggregated transfer ([arXiv:2606.08635](https://arxiv.org/abs/2606.08635); ~June 8–10, 2026)

- Reference: [arXiv:2606.08635](https://arxiv.org/abs/2606.08635). Submission date is at the band boundary and inferred from ID prefix.
- Summary: Assigns **per-token KV precision (FP16 / INT8 / INT4)** across the cache when transferring KV from prefill to decode in a disaggregated serving cluster. Minimizes inter-server transfer volume while preserving model quality. Slots in alongside Runtime-Certified Bounded-Error Quantized Attention (prior cycle) and SpectrumKV's contribution is the per-token (rather than per-layer or per-head) granularity, calibrated to attention-score importance.
- Novelty: Medium. Per-token precision is a finer-grained variant of well-known mixed-precision KV; the disaggregation-transfer framing is where the operational payoff is.
- Impact: Medium-high for disaggregated clusters where the prefill→decode interconnect is the bottleneck.
- Runtime evaluation: Yes — transfer-bandwidth and latency measured; accuracy preserved on standard benchmarks.

---

## Additional context (noted this period, not selected as top entries)

- **More in-window arXiv KV-cache work:**
  - [SIFT — Selective-Index For Fast RAG Prefill (arXiv:2606.09441)](https://arxiv.org/abs/2606.09441): offline fine-grained attention-score indexing for recurring RAG documents; addresses the TTFT / KV-precomputation accuracy gap.
  - [End-to-End Context Compression at Scale (arXiv:2606.09659)](https://arxiv.org/abs/2606.09659): long-context KV compression preserving quality at 100K+ tokens, end-to-end system framing.
  - [Teaching Diffusion to Speculate Left-to-Right (arXiv:2606.11552)](https://arxiv.org/abs/2606.11552): aligns bidirectional block-diffusion drafters with left-to-right AR verifiers via position-wise loss decay and auxiliary cross-entropy.
  - [MiniMax Sparse Attention (arXiv:2606.13392)](https://arxiv.org/abs/2606.13392): group-wise sparse attention on GQA where a lightweight Index Branch scores KV blocks per GQA group and selects top-k — paper companion to the Together-AI-served MiniMax-M3 model from the prior cycle.
  - [Unified Energy for Invariant & Independent Decoding in dLLMs (arXiv:2606.09159)](https://arxiv.org/abs/2606.09159): theoretical analysis of why dLLM decoding under-performs AR, with a sampling-based estimator for the invariant-energy correction.
  - [HybridThinker (arXiv:2606.03768)](https://arxiv.org/abs/2606.03768): hybrid CoT compression mixing transient detail steps with compressed memory tokens; +5.8 point average accuracy gain over prior CoT compression at iso-budget (submission date at band boundary, may be borderline).
  - [Oracle-Guided Sparse Prefill for Hybrid Long-Context Models (arXiv:2606.07703)](https://arxiv.org/abs/2606.07703): diagnostic oracle that separates sparse-budget feasibility from indexer/runtime realization.
  - [LongRTL (arXiv:2606.08944)](https://arxiv.org/abs/2606.08944): long-context KV/attention applied to RTL design (CUHK/NCU/SEU) — out of core topic, noted for completeness.
- **Borderline-but-just-outside arXiv items worth flagging:**
  - [Still — Amortized KV Cache Compaction in a Single Forward Pass (arXiv:2606.07878, June 5)](https://arxiv.org/abs/2606.07878): per-layer Perceiver trained once against a frozen base model produces compact K/V in one forward pass; 8–200× compression on Qwen / Gemma; +8–22 points over strongest baseline on RULER.
  - [Tangram (arXiv:2606.06302, June 6)](https://arxiv.org/abs/2606.06302): static head-budget allocation + head-group page clustering + ahead-of-time load balancing; **2.6× throughput** at preserved accuracy.
  - [LazyAttention (arXiv:2606.04302, June 3)](https://arxiv.org/abs/2606.04302): kernelized deferred positional encoding enabling zero-copy, position-agnostic KV reuse for RAG; ICML 2026.
  - [Rethinking LoRA Memory Through KV-Cache Compression (arXiv:2606.05698, June 4)](https://arxiv.org/abs/2606.05698): LoRA recovers 13–21 ROUGE-L when KV cache is fully compressed.
- **More inference-stack vendor activity this period:**
  - [vLLM blog — DiffusionGemma in vLLM (June 10, 2026)](https://blog.vllm.ai/2026/06/10/diffusion-gemma.html): first dLLM serving path (covered as part of entry #1).
  - [LMSYS — Heterogeneous CPU+GPU EPD Disaggregation (June 1, pre-window)](https://www.lmsys.org/blog/2026-06-01-hetero-epd/): vision encoder offloaded to CPU; ~1.2–1.3× P99 TTFT at saturation.
  - [LMSYS — PhD Fellowship for Will Lin (June 8)](https://www.lmsys.org/blog/2026-06-08-lmsys-phd-fellowship/): governance/recognition, no technical content.
  - [Red Hat — Learn, Optimize, Deploy and Benchmark LLMs with vLLM new free course (June 3, pre-window)](https://developers.redhat.com/blog/2026/06/03/learn-optimize-deploy-and-benchmark-llms-vllm-new-free-course/): mentions PagedAttention KV-cache telemetry (TTFT, hit rate, throughput, GPU util) as a first-class operator-facing surface.
- **Storage-system caching, non-LLM:**
  - [AWS — Incremental snapshot billing for Amazon Redshift Serverless and RG (June 8, 2026)](https://aws.amazon.com/blogs/big-data/unlock-cost-savings-with-incremental-snapshot-billing-for-amazon-redshift-serverless-and-amazon-redshift-rg): meters unique data blocks across snapshots rather than per-snapshot size — adjacent to "checkpoint-as-cache" mindset; not KV-cache.
  - [Fastly — Give AI Agents the Markdown They Actually Want (June 2, pre-window)](https://www.fastly.com/blog/give-ai-agents-markdown-they-actually-want): semantic-similarity caching for LLM APIs + HTML→Markdown edge cache for AI crawlers; 9× claimed average response-time improvement.
  - [Cloudflare — Pingora-powered cache changelog (May 4, pre-window context)](https://developers.cloudflare.com/changelog/post/2026-05-04-pingora-powers-cache): 70% CPU / 67% memory reduction vs. prior C cache service — already noted last week, still actively cited.
- **Conference venue activity in window:**
  - [USENIX OSDI '26 final-paper deadline (June 9, 2026)](https://www.usenix.org/conference/osdi26) — final accepted paper-list public soon; conference July 13–15 (Seattle). Watch for KV/cache items beyond OpenTela.
  - [USENIX FAST '27 spring notifications and artifact-submission deadline (June 4 / June 16, 2026)](https://www.usenix.org/conference/fast27/call-for-papers).
  - [ACM SOSP 2026 workshop-submission deadline (June 10, 2026)](https://sigops.org/s/conferences/sosp/2026/).
  - [VLDB 2026 deadline for Volume 19 inclusion (June 15, 2026)](https://www.vldb.org/2026/call-for-research-track.html).
  - [ACL / EACL 2026 main + findings (concluded May 31–June 5)](https://2026.aclweb.org/): notable KV-relevant accepts include the survey "Towards Efficient Large Language Model Serving: A Survey on System-Aware KV Cache Optimization" (jjiantong et al.) and the eviction paper [PagedEviction: Structured Block-wise KV Cache Pruning (Findings of EACL 2026)](https://aclanthology.org/2026.findings-eacl.168/) — the survey institutionalizes "system-aware" as the framing for KV-cache optimization in the NLP venue lineage.
- **Curated trackers:** [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management), [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression), [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) — incremental updates only; jjiantong's is tied to the ACL 2026 survey above.
- **Explicit negatives this period:** OpenAI (no in-window cache disclosure beyond existing GPT-5 prompt caching), Google DeepMind / Google Research (no in-window cache post; the Gemini 3.5 Flash and TurboQuant items were covered in the prior cycle), Meta AI / FAIR (no new drop), Mistral (no cache-specific post; data-center / inference-factory news only), Cohere (no in-window drop; Command A+ was prior cycle), xAI (no new cache disclosure beyond existing Grok pricing surface), Amazon Science (no in-window post), Tencent / ByteDance / Baidu / 01.AI (no in-window cache disclosure). KServe quiet (latest is v0.19.0-rc0 from May 28). NVIDIA Dynamo quiet (Snapshot was the May 27 / June 2 cycle from the prior report). Modal quiet. Replicate quiet (now under Cloudflare). Mooncake quiet. Anyscale quiet on the open-source side (Azure GA was prior cycle). RocksDB blog quiet (the resumable remote-compaction post was May 19). MinIO blog quiet (MemKV launch coverage continues to ripple but no new mechanism post). CacheLib quiet (no new tag after v2026.05.25.00).

---

## References

- vLLM v0.23.0 release notes (June 13, 2026): https://github.com/vllm-project/vllm/releases
- vLLM blog — DiffusionGemma in vLLM (June 10, 2026): https://blog.vllm.ai/2026/06/10/diffusion-gemma.html
- SGLang v0.5.13 release notes (June 13, 2026): https://github.com/sgl-project/sglang/releases
- TensorRT-LLM v1.3.0rc18 release notes (June 10, 2026): https://github.com/NVIDIA/TensorRT-LLM/releases
- FlashInfer v0.6.13rc1 release notes (June 10, 2026): https://github.com/flashinfer-ai/flashinfer/releases
- WEKA × OCI press release (June 9–10, 2026): https://www.prnewswire.com/apac/news-releases/weka-and-oracle-cloud-infrastructure-validate-10x-throughput-gains-for-long-context-ai-inference-302793789.html
- WEKA — Memory Wall Solved: 4.2× More Tokens per GPU (June 9, 2026): https://www.weka.io/article/agents-at-scale-escaping-upside-down-tokenomics-with-up-to-4-2x-efficiency
- WEKA — Unlocking Scalable Inference with Augmented Memory Grid (June 9, 2026): https://www.weka.io/article/unlocking-scalable-inference-with-weka-augmented-memory-grid
- VAST × Megaport press release (June 9, 2026): https://www.vastdata.com/press-releases/megaport-selects-vast-data-as-the-ai-data-layer
- Apple — Apple unveils next generation of Apple Intelligence (June 8, 2026): https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/
- Marktechpost — Moonshot AI Releases Kimi K2.7-Code (June 12, 2026): https://www.marktechpost.com/2026/06/12/moonshot-ai-releases-kimi-k2-7-code-a-coding-model-reporting-21-8-on-kimi-code-bench-v2-over-k2-6/
- aitoolly — Zhipu releases GLM-5.2 (June 13–14, 2026): https://aitoolly.com/ai-news/article/2026-06-14-zhipu-ai-releases-glm-52-a-fully-open-source-model-featuring-a-1m-context-window
- Microsoft — Microsoft Build 2026: Building agentic apps with Microsoft Fabric and Microsoft Databases (June 10, 2026): https://azure.microsoft.com/en-us/blog/microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-microsoft-databases
- Databricks — Announcing the Databricks storage ecosystem (June 10, 2026): https://www.databricks.com/blog/announcing-databricks-storage-ecosystem-governing-enterprise-data-estate-wherever-it-lives
- Redis — What's new in two with Redis: June edition (June 8, 2026): https://redis.io/blog/whats-new-in-two-with-redis-june-edition
- PyTorch — LMCache joins PyTorch Ecosystem: https://pytorch.org/blog/lmcache-joins-pytorch-ecosystem/
- LMCache — A New Chapter for LMCache (June 2, 2026, pre-window): https://blog.lmcache.ai/en/2026/06/02/a-new-chapter-for-lmcache-and-the-kv-cache-community/
- LMSYS — Heterogeneous CPU+GPU EPD (June 1, 2026, pre-window): https://www.lmsys.org/blog/2026-06-01-hetero-epd/
- LMSYS — PhD Fellowship (June 8, 2026): https://www.lmsys.org/blog/2026-06-08-lmsys-phd-fellowship/
- Red Hat — Learn, Optimize, Deploy and Benchmark LLMs with vLLM (June 3, 2026, pre-window): https://developers.redhat.com/blog/2026/06/03/learn-optimize-deploy-and-benchmark-llms-vllm-new-free-course/
- AWS — Incremental snapshot billing for Amazon Redshift (June 8, 2026): https://aws.amazon.com/blogs/big-data/unlock-cost-savings-with-incremental-snapshot-billing-for-amazon-redshift-serverless-and-amazon-redshift-rg
- Fastly — Give AI Agents the Markdown They Actually Want (June 2, 2026, pre-window): https://www.fastly.com/blog/give-ai-agents-markdown-they-actually-want
- Cloudflare — Pingora-powered cache changelog (May 4, 2026, pre-window): https://developers.cloudflare.com/changelog/post/2026-05-04-pingora-powers-cache
- USENIX OSDI '26 site: https://www.usenix.org/conference/osdi26
- USENIX FAST '27 CFP: https://www.usenix.org/conference/fast27/call-for-papers
- ACM SOSP 2026 site: https://sigops.org/s/conferences/sosp/2026/
- VLDB 2026 CFP: https://www.vldb.org/2026/call-for-research-track.html
- ACL 2026 site: https://2026.aclweb.org/
- PagedEviction (Findings of EACL 2026): https://aclanthology.org/2026.findings-eacl.168/
- TreeAI-Lab/Awesome-KV-Cache-Management: https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management
- October2001/Awesome-KV-Cache-Compression: https://github.com/October2001/Awesome-KV-Cache-Compression
- jjiantong/Awesome-KV-Cache-Optimization: https://github.com/jjiantong/Awesome-KV-Cache-Optimization

### arXiv (in-window primary)

- arXiv:2606.13361 — Can I Buy Your KV Cache?: https://arxiv.org/abs/2606.13361
- arXiv:2606.11164 — ReasonAlloc: Hierarchical Decoding-Time KV Cache Budget Allocation: https://arxiv.org/abs/2606.11164
- arXiv:2606.10537 — Prefilling-dLLM: Predictive Prefilling for Long-Context Diffusion Language Models: https://arxiv.org/abs/2606.10537
- arXiv:2606.12243 — VIA-SD: Verification via Intra-Model Routing for Speculative Decoding: https://arxiv.org/abs/2606.12243
- arXiv:2606.09508 — From Rigid to Dynamic: Entropy-Guided Adaptive Inference for Long-Context LLMs (EntropyInfer): https://arxiv.org/abs/2606.09508
- arXiv:2606.09079 — FlashMemory-DeepSeek-V4 Lookahead Sparse Attention: https://arxiv.org/abs/2606.09079
- arXiv:2606.08635 — SpectrumKV: Per-Token Mixed-Precision KV Cache Transfer: https://arxiv.org/abs/2606.08635
- arXiv:2606.09441 — SIFT: Selective-Index for Fast RAG Prefill: https://arxiv.org/abs/2606.09441
- arXiv:2606.09659 — End-to-End Context Compression at Scale: https://arxiv.org/abs/2606.09659
- arXiv:2606.11552 — Teaching Diffusion to Speculate Left-to-Right: https://arxiv.org/abs/2606.11552
- arXiv:2606.13392 — MiniMax Sparse Attention: https://arxiv.org/abs/2606.13392
- arXiv:2606.09159 — Unified Energy for Invariant & Independent Decoding in dLLMs: https://arxiv.org/abs/2606.09159
- arXiv:2606.03768 — HybridThinker (borderline submission date): https://arxiv.org/abs/2606.03768
- arXiv:2606.07703 — Oracle-Guided Sparse Prefill for Hybrid Long-Context Models: https://arxiv.org/abs/2606.07703
- arXiv:2606.08944 — LongRTL (off-topic, noted for completeness): https://arxiv.org/abs/2606.08944

### arXiv (borderline / just outside window, noted for continuity)

- arXiv:2606.07878 — Still: Amortized KV Cache Compaction (June 5): https://arxiv.org/abs/2606.07878
- arXiv:2606.06302 — Tangram: Non-Uniform KV Cache for Multi-Turn Serving (June 6): https://arxiv.org/abs/2606.06302
- arXiv:2606.05698 — Rethinking LoRA Memory Through KV Cache Compression (June 4): https://arxiv.org/abs/2606.05698
- arXiv:2606.04302 — LazyAttention: Deferred Positional Encoding for RAG (June 3): https://arxiv.org/abs/2606.04302
