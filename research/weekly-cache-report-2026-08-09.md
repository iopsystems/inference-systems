# Weekly Cache Research Report — 2026-08-09

**Run type:** Normal weekly run. Most recent report merged to `main`: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Weekly reports for 2026-06-14 through 2026-08-02 have been drafted on their own branches (PRs #4–#11) but not yet merged, so this report covers only the seven days since the most recent unmerged report: **2026-08-03 → 2026-08-09**. arXiv sweep extends across the `2607.xxxxx` and `2608.0xxxx` prefixes to catch boundary papers.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** novelty of mechanism, potential systems / production impact, and whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial."

**Organization:** (A) production measurements / empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces.

**Methodology caveat:** Direct fetches to arxiv.org, most vendor blog roots (vllm.ai, blog.lmcache.ai, developer.nvidia.com, developers.redhat.com, docs.ceph.com, redis.io, www.min.io, blog.cloudflare.com, aws.amazon.com, azure.microsoft.com), and Hacker News all returned HTTP 403 through the egress proxy this period. Details below were reconstructed from search-index snippets of the HTML/abstract pages, cross-checked against secondary write-ups (Phoronix, HPCwire, AIwire, latent.space, releasebot.io, kie.ai, aitoolsreview) and against GitHub releases pages where reachable. Treat experimental figures attributed to arXiv preprints as "as-claimed" pending a PDF read. Several arXiv submission dates were inferred from ID prefix bands rather than retrieved timestamps.

---

## A. Production measurements and empirical studies

### 1. SGLang v0.5.17 — Session-Reference-Aware Unified Radix Cache, KDA prefix caching for Kimi K3, HiCache L2 write-back over DCP (Aug 8, 2026)

- Reference: [SGLang v0.5.17 release notes (GitHub, Aug 8, 2026)](https://github.com/sgl-project/sglang/releases/tag/v0.5.17). Context: [SGLang v0.5.16 release (Jul 30, 2026)](https://github.com/sgl-project/sglang/releases/tag/v0.5.16), [vLLM Kimi K3 Day-0 support post (Jul 27, 2026)](https://vllm.ai/blog/2026-07-27-k3).
- Summary: The strongest cache-mechanism release in-window. Four cache-relevant changes ship together. **Session-reference-aware Unified Radix Cache** — requests now carry a stable `session_id`, and the radix eviction policy tracks which prefixes an active session still references rather than evicting purely by LRU; opt-in via `--enable-session-radix-cache`, explicit release via `/close_session`. Targeted at agentic and RL-rollout workloads where a session's own prefix is silently the victim of LRU under bursty co-tenants. **KDA-aware prefix caching for Kimi K3** — chunked cached-prefix prefill under full CUDA graph is now correct for Kimi's hybrid linear-attention state (KDA layers), i.e. the recurrent state is cached across calls instead of being re-materialized. **HiCache L2 over DCP** — the L2 hierarchical cache adds write-back with optimistic prefill, model-aware key isolation in Mooncake Store, hybrid/DSA L3 prefetch result-sync improvements, and staged write-back for asymmetric-MHA models. **DCP (Decode Context-Parallel)** — pluggable comm backends (`a2a`, `fi_a2a`, `ag_rs`), FlashInfer-MNNVL kernels, Q-projection replication (`--dcp-replicate-q-proj`) to reduce per-layer comm, and KV-pool page-granularity matching.
- Novelty: Medium-high. Session-reference-aware radix eviction is the first eviction policy in a mainstream engine that treats an in-flight session as protective state rather than a query with LRU age — exactly the shape needed for long-horizon agents. KDA-aware prefix caching is the first cross-layer chunked-prefill correctness fix for hybrid linear attention shipped to a serving engine.
- Impact: High and immediate for SGLang operators serving agentic workloads and Kimi K3 (~1T MoE, hybrid attention). The session cache addresses a real production complaint from the multi-tenant agent-serving cluster shape that Tensormesh/LMCache have been arguing about all year.
- Runtime evaluation: Partial. Kernel-level and comm-backend microbenchmarks land with the release, but no headline throughput/TTFT number is attached to the session-radix or HiCache-write-back features; those will come with the next SGLang benchmarking post.

### 2. Alibaba — Qwen3.8-Max ships with hybrid linear + full attention, 1M-token context, $0.25/MTok cached-read price (Aug 3, 2026)

- Reference: [Qwen 3.8 Max release recap — DataCamp (Aug 3, 2026)](https://www.datacamp.com/blog/qwen3-8-max) · [Developers Digest recap](https://www.developersdigest.tech/blog/qwen-3-8-max-release-2026) · [AIToolsReview](https://aitoolsreview.co.uk/insights/qwen-3-8-max). Alibaba's own tech report on the exact attention layer ratio for 3.8-Max was not published as of writing — architectural details below are as-claimed by third parties, cross-checked against the Qwen3.5/3.6 pattern.
- Summary: 2.4T-param MoE, 95B active per token, 1M-token context, MIT-licensed weights. The cache-relevant piece is the attention design: **Gated DeltaNet linear-attention layers interleaved with Gated Attention full-attention layers**, extending the Qwen3.5/3.6 hybrid pattern. Community measurement on the same-stack Qwen3.5-35B-A3B reported roughly 800 MB additional VRAM going from 4K to 65K context — meaning only ~1 in 4 layers carry a growing KV cache in this hybrid design, i.e. the KV growth curve is being explicitly re-shaped rather than compressed. API pricing lands with a specific KV-cache economics signal: **$2 input / $6 output per MTok, cached-read tier at $0.25/MTok** on a 1M-token window — the aggressive cached/uncached ratio suggests provider-side KV reuse is now assumed default.
- Novelty: Medium. Hybrid linear + full attention with a fractional full-attention ratio is now the frontier pattern (DeepSeek DSA, Kimi K3 KDA, Meituan LongCat Sparse, Google Gemma 4). Qwen3.8-Max is not the mechanism inventor but is the first 2T+-parameter, open-weights MoE to ship it with a 1M context window.
- Impact: High. Every downstream serving stack (vLLM, SGLang, TRT-LLM, llm-d) will spend the next two months integrating and measuring; the $0.25/MTok cached-read tier is the number operators actually compare against DeepSeek V4 (75% cached discount permanent) and Anthropic Opus 4.8 (1024-token cache-min).
- Runtime evaluation: No formal runtime paper released with the launch. Per-layer KV footprint and the 800 MB figure are inferred by third parties from Qwen3.5. Flag as "as-claimed" until Alibaba publishes a serving benchmark or the vLLM/SGLang benchmarking posts land.

### 3. RocksDB v11.8.1 — HyperClockCache production-ready, `kFlushAndCompaction` block-cache prepopulate, async multi-get (Aug 7, 2026)

- Reference: [RocksDB v11.8.1 release (GitHub, Aug 7, 2026)](https://github.com/facebook/rocksdb/releases/tag/v11.8.1). Context: [RocksDB releases index](https://github.com/facebook/rocksdb/releases).
- Summary: Cache-relevant items in a routine point release. **HyperClockCache** (the sharded, low-contention block-cache replacement) is reaffirmed as production-ready and preferred over the legacy LRUCache. `BlockBasedTableOptions::PrepopulateBlockCache::kFlushAndCompaction` extends block-cache prepopulate to both flushes *and* compactions; compaction-warmed blocks are inserted at a lower priority for predictable eviction under mixed workloads. Also lands async read APIs (`DB::GetAsync()` / `DB::MultiGetAsync()`) and further enhancements to the FS read-I/O executor.
- Novelty: Low as an individual mechanism, medium as an accumulated shift: the LRU-to-clock-cache transition in block-cache design is nearly complete in the mainline OLTP-adjacent KV store, and `kFlushAndCompaction` is the natural extension of what CacheLib and MongoDB WiredTiger already have.
- Impact: Medium-high for RocksDB deployments (LSM-storage-as-cache, KV-index-storage-in-inference). The async multi-get APIs also intersect with the storage-tier work in cache-hierarchy inference stacks (WEKA/MinIO/VAST/CacheLib-FDP), where per-request I/O parallelism is now the bottleneck.
- Runtime evaluation: Partial. No quantified benchmark in-release for the new features; the HyperClockCache-vs-LRUCache curves come from earlier RocksDB posts.

### 4. Red Hat Developer — Trace Kubernetes resources for llm-d model serving (Aug 5, 2026)

- Reference: [Red Hat Developer — Trace Kubernetes resources for llm-d model serving (Alexa Griffith, Aug 5, 2026)](https://developers.redhat.com/articles/2026/08/05/trace-kubernetes-resources-llm-d-model-serving) (reconstructed from search snippet; direct fetch blocked). Related: [llm-d v0.6.0 roadmap issue #837](https://github.com/llm-d/llm-d/issues/837).
- Summary: Operator-side walkthrough that deploys a model twice — first as a bare inference workload, then with the llm-d router enabled — and traces the Kubernetes resources created in each configuration to show how llm-d wires KV-cache-aware routing on top of vLLM. Not itself a benchmark, but the fact that the second half is scoped to *how the KV-cache-aware routing appears as a K8s object* is a signal that the operator concern has moved from "does routing help TTFT" to "how do I audit it in production."
- Novelty: Low. Documentation piece.
- Impact: Medium as a maturity signal. When a hyperscaler-adjacent vendor's docs treat KV-cache-aware routing as a routine K8s object, the pattern has crossed from research to platform default.
- Runtime evaluation: No benchmarks; this is a deployment walk-through.

### 5. Mistral × VAST Data — Vibe agent + NVIDIA AI factories in Europe, KV cache framed as data-platform primitive (early Aug 2026, in-window; exact day uncertain)

- Reference: [VAST Data — Powers Mistral's NVIDIA-accelerated AI factories in Europe](https://www.vastdata.com/press-releases/vast-data-mistral-nvidia-ai-factories-europe) · [Releasebot Mistral updates](https://releasebot.io/updates/mistral).
- Summary: Announcement of the unified Vibe agent, a new Les Ulis inference data center, and a joint statement with VAST Data that the underlying platform must carry **"files, tables, vectors, KV cache, event streams and persistent agent memory across the sites and geographies a frontier program now spans."** Mistral Compute is publicly named as an early adopter of NVIDIA STX-style context-memory tiering. Companion to the earlier (out-of-window) Mistral × VAST × NVIDIA AI-factories announcement.
- Novelty: Low as engineering (no new mechanism), high as an industry-position claim. "KV cache" is now bulleted alongside files, tables, and vectors in a joint hyperscaler-vendor press release — the same architectural framing the Tensormesh Series A used in June, now landing as vendor marketing language.
- Impact: High and architectural. This period completes the messaging arc that started with the "G3.5" CMX tier disclosures in May and the Tensormesh Series A in June: KV cache is being sold as a first-class datacenter primitive, not an engine-local buffer.
- Runtime evaluation: No new runtime numbers in the announcement — positioning only. Underlying VAST claims (Augmented Memory Grid, ~20× faster TTFT at 128K, 252 GB/s per node with NIXL) are earlier 2026 material.

---

## B. Academic / idea-forward work

### 6. NOVA-KV — "Spend Bits Where Queries Look": KV cache vector quantization with attention-preserving transforms ([arXiv:2608.04074](https://arxiv.org/abs/2608.04074); early Aug 2026)

- Reference: [arXiv:2608.04074](https://arxiv.org/abs/2608.04074). Authors (as-claimed from snippet): Samuel Fernández-Menduiña, Amir Ziashahabi, Eduardo Pavez, Antonio Ortega, Salman Avestimehr (USC).
- Summary: Frames KV quantization as **transform coding where the distortion is attention-product error**, not per-tensor MSE — and derives a non-orthogonal optimal key transform satisfying a generalized Parseval relation. In effect: rotate keys into a basis that preserves the queries' likely attention patterns, then quantize scalar-wise. Reports recovery of most long-context retrieval accuracy lost by scalar quantization at ~2 bits/element and comparable throughput.
- Novelty: High. Most KV quantization work (SmoothQuant-style, Hadamard rotation, dual-scaling) targets tensor-level MSE or block-level outliers; NOVA-KV's contribution is the observation that the *right* loss for a KV quantizer is attention-product error, and that this admits a closed-form transform. Composes cleanly with any downstream scalar quantizer.
- Impact: Potentially high. If the "comparable throughput" claim survives independent measurement, this becomes the theoretical justification for the past year of attention-preserving-transform work (QuaRot, SpinQuant, KVarN) and a baseline the next generation of KV quantizers will be measured against.
- Runtime evaluation: Partial. Long-context retrieval accuracy is measured; end-to-end serving throughput is claimed "comparable" but not broken out per stage. No integration into a specific engine is claimed yet.

### 7. OptR — Output-Aware Rotation for INT2 KV-Cache Quantization ([arXiv:2608.02691](https://arxiv.org/abs/2608.02691); early Aug 2026)

- Reference: [arXiv:2608.02691](https://arxiv.org/abs/2608.02691). Authors (as-claimed): Vincent-Daniel Yun, Woosang Lim, Minsoo Cheong, Sunwoo Lee, Murali Annavaram, Sai Praneeth Karimireddy, Sungjoo Yoo (USC / SNU implied).
- Summary: Learns per-head orthogonal rotations that minimize **post-W_O attention-output error** under INT2 K/V quantization, preserving the paged KV format required by vLLM/SGLang. Claims "negligible inference overhead" over baseline paged INT2 storage. Sits alongside NOVA-KV as an "attention-preserving transform" family, but chooses a different loss (post-projection output rather than attention-product) and stays at strict INT2.
- Novelty: Medium-high. INT2 KV has been a known throughput-Pareto frontier for a year; the per-head, output-aware rotation is a cleaner objective than the dual-scaling family (KVarN) and stays paged-compatible.
- Impact: Strong if it composes with the vLLM / SGLang KV connector stack. INT2 KV that beats INT4 accuracy at parity throughput is the missing piece before 2-bit becomes production-default.
- Runtime evaluation: Partial. Overhead is claimed low over paged INT2 baseline; no specific throughput sweep surfaced in the snippet.

### 8. AnchorKV — Anchor-Residual KV Cache Compression, no token dropped ([arXiv:2608.02901](https://arxiv.org/abs/2608.02901); early Aug 2026)

- Reference: [arXiv:2608.02901](https://arxiv.org/abs/2608.02901). Authors (as-claimed): Malik Khalaf, Yara Shamshoum, Nitzan Hodos, Yuval Sieradzki, Assaf Schuster (Technion).
- Summary: Stores a small **anchor** set of KV entries exactly, encodes every other token as `anchor + selectively refined residuals`. **No token is evicted.** Reports up to **20× cache shrink at no-token-drop**, with accuracy trade-offs benchmarked against eviction baselines.
- Novelty: High. Almost all sub-1× KV compression assumes some eviction; anchor-residual is the first no-drop lossy compressor with a compression ratio in this range and a clean falsifier ("if you evict, I still keep every token").
- Impact: Potentially high for reasoning / agentic workloads where the "Structural Protection Dominates Scoring" negative result (prior report) is now the operating assumption — if you cannot afford to drop tokens, anchor-residual is the natural mechanism.
- Runtime evaluation: Partial. Compression ratio is the headline; end-to-end decode speedup was not surfaced in the snippet.

### 9. PrefixShield — Preserving admission responsibility in multi-tenant LLM prefix caches ([arXiv:2608.01657](https://arxiv.org/abs/2608.01657); Aug 2026)

- Reference: [arXiv:2608.01657](https://arxiv.org/abs/2608.01657). Authors (as-claimed): Zhiyu Wang, Rajkumar Buyya (Melbourne CLOUDS Lab).
- Summary: Identifies an **"admission-responsibility gap"** — a tenant that materializes new KV blocks can evict another tenant's reusable state, and the cost is not accounted for at admission time. Meters per-group new-block cost, carries the debt across requests, gates reuse promotion until the debt recovers, and uses projected debt to pick eviction victims. Reports **+9.39 pp victim cache hit-ratio over LRU; +8.64 pp over S3-FIFO** on serving traces.
- Novelty: Medium-high. Multi-tenant prefix-cache fairness has been an under-served area — most eviction policies are single-tenant-optimal. Framing admission responsibility as an accounted debt is a clean and CS-classical formulation.
- Impact: High for public inference APIs (OpenAI/Anthropic/Databricks/Together) and for shared vLLM/SGLang clusters. This is the shape the "noisy neighbor" complaint has taken in KV land, and PrefixShield is the first mechanism to state it in cache-accounting terms.
- Runtime evaluation: Yes. Cache-hit-ratio numbers on serving traces; no end-to-end TTFT/throughput number surfaced in the snippet.

### 10. Cross-Model KV Cache Transfer — closed-form linear mapping for prefill reuse across a model family ([arXiv:2608.03893](https://arxiv.org/abs/2608.03893); Aug 2026)

- Reference: [arXiv:2608.03893](https://arxiv.org/abs/2608.03893). Authors (as-claimed): Taekyung Heo, Rasoul Shafipour, Ritchie Zhao, Maximilian Golub, Mohammad Mahdi Kamani, Ritika Borkar, Makesh Tarun Chandran, Pantea Zardoshti, Bita Darvish Rouhani (NVIDIA).
- Summary: Learns a **closed-form linear map between the KV caches of same-family models** that share KV-head count and per-head dimension, so a receiver model can skip prefill on a model switch (cascading, routing, mid-conversation swap). Claim is that the linear structure is substantial enough to make a single learned matrix sufficient. Complements the earlier AVP protocol (recently added to the Awesome-KV-Cache-Management tracker) as the second cross-model KV transfer paper in weeks.
- Novelty: High. If cross-model KV transfer works with a *closed-form* linear map (rather than a learned neural encoder), the implication is that KV state is far more model-family-portable than the field has assumed, and per-tenant KV caches survive model version bumps.
- Impact: Potentially very high. It removes the largest objection to durable KV state (raised in the Tensormesh Series A framing): model updates would no longer invalidate the cache tier. Pair with NVIDIA's Dynamo Snapshot from May — cache-durable-across-restart *and* cross-model-portable — and the "KV as first-class datacenter object" thesis becomes structurally cheap to deploy.
- Runtime evaluation: Partial. The prefill-skip framing implies latency savings; end-to-end serving numbers were not surfaced in the snippet.

### 11. Meituan LongCat Sparse Attention — Streaming-aware hierarchical cross-layer indexing ([arXiv:2608.01662](https://arxiv.org/abs/2608.01662); early Aug 2026)

- Reference: [arXiv:2608.01662](https://arxiv.org/abs/2608.01662). Companion: [LongCat-Flash-Lite-Sparse model card](https://huggingface.co/meituan-longcat/LongCat-Flash-Lite-Sparse).
- Summary: Attacks the O(L²) Lightning Indexer bottleneck of DeepSeek Sparse Attention (DSA) with three co-designed pieces: **streaming-aware indexing** (contiguous HBM layouts optimized for the actual access pattern), **cross-layer indexing reuse** with distillation (a single index amortized across a layer group), and **hierarchical coarse-to-fine scoring**. Powers the released LongCat-Flash-Lite-Sparse model with a 1M-token context. Positioned as a hardware-aligned replacement for the MLA/DSA indexer.
- Novelty: Medium-high. The indexer-cost problem was the acknowledged Achilles heel of DSA; solving it via cross-layer sharing plus a streaming-friendly layout is the natural next step.
- Impact: High for the sparse-attention wave. If cross-layer indexer sharing generalizes, the marginal cost of sparse attention drops materially, closing the last gap with dense-attention baselines.
- Runtime evaluation: Partial. Deployed in a released model (a real-serving test); no explicit speedup number in the snippet, but the hardware-aware framing implies wall-clock evaluation.

### 12. Bole — Efficient tree speculation for hybrid-attention language models ([arXiv:2608.01651](https://arxiv.org/abs/2608.01651); early Aug 2026)

- Reference: [arXiv:2608.01651](https://arxiv.org/abs/2608.01651). Authors (as-claimed): Li Wang, Yi Su, Xiabao Wu, Chiran You, Yongchao Liu, Zhan Qiu, Juelu Zhang, Jiajun Zheng, Fangxin Liu, Jie Zhang, Chen Tian, Chengying Huan.
- Summary: A kernel + runtime co-design that rewrites the **linear-attention recurrence into a tree-structured closed form** so all proposal nodes verify in parallel — adapting tree speculation to hybrid (full + linear) attention. Reports **3.4×–7.7× faster linear-attention tree verification** vs. baseline in GPU kernel benchmarks.
- Novelty: High. Tree speculative decoding has been well studied for dense attention (EAGLE 3.x); the failure mode for linear attention is that the recurrence serializes verification. Rewriting the recurrence into a tree-parallel form is a genuinely new contribution — and it lands exactly when hybrid-attention models (Qwen3.8-Max, Kimi K3, LongCat) become the norm.
- Impact: High. If this integrates into vLLM/SGLang alongside their existing EAGLE stack, hybrid-attention decoders inherit the same 2× speculative gains dense-attention decoders already have.
- Runtime evaluation: Yes — GPU kernel microbenchmarks with a specific range claim (3.4–7.7×); end-to-end decoder wall-clock not surfaced.

### 13. Does Accuracy Equal Evidence? Reasoning faithfulness under KV cache compression ([arXiv:2608.01631](https://arxiv.org/abs/2608.01631); early Aug 2026)

- Reference: [arXiv:2608.01631](https://arxiv.org/abs/2608.01631). Authors (as-claimed): Mengting Ai, Jingrui He, Yue Guo (UIUC).
- Summary: Empirical audit of **10 token-eviction methods + 1 quantization method across 3 models** on math, science QA, clinical calculation, and long-context retrieval. Separates **final-answer accuracy from rationale validity** and argues the two dissociate — a model can be right for the wrong reasons under aggressive KV compression, which most benchmark suites will miss.
- Novelty: High as a measurement contribution. The Structural-Protection negative result from May flagged that scoring is dominated by structural artifacts; this paper flags that *accuracy* is dominated by luck when the rationale is invalid.
- Impact: Medium-high on evaluation methodology. If accepted, "match FullKV on GSM8K" will no longer be a sufficient rollout gate for KV compressors targeting reasoning models — a rationale-validity axis is needed.
- Runtime evaluation: No — this is a measurement paper, but it evaluates the runtime-relevant question of whether compressed decoders can be trusted for reasoning.

---

## Additional context (noted this period, not selected as top entries)

- **More in-window arXiv KV-cache work, algorithmic-led:**
  - [S⁴R (arXiv:2608.00528)](https://arxiv.org/abs/2608.00528) — ShanghaiTech; selective sampling + subspace projection + sparse reconstruction; up to 5× KV compression at near-full-cache accuracy.
  - [SAKI (arXiv:2608.03228)](https://arxiv.org/abs/2608.03228) — Cotality; low-rank key indexing optimized for attention-score fidelity plus a random-matrix noise correction.
  - [QEvict (arXiv:2608.05326)](https://arxiv.org/abs/2608.05326) — three-tier scheme: high-confidence windows full precision, mid tier held quantized as "recoverable" (promotable if attention mass rises), lowest tier hard-deleted; drives decisions via cumulative attention.
  - [RestoreKV (arXiv:2608.01247)](https://arxiv.org/abs/2608.01247) — recovers full-cache behavior at very tight budgets via a lightweight correction pass.
  - [Practical Online KV Cache Compaction for LLM Agents (arXiv:2608.00902)](https://arxiv.org/abs/2608.00902) — UCSB + LinkedIn; empirical study aimed specifically at long agent trajectories (tool calls + feedback), not chat prompts.
  - [Spatial Prefix Caching for Wireless Edge LLM Inference (arXiv:2608.01126)](https://arxiv.org/abs/2608.01126) — Southeast University; stochastic-geometry + queueing framework for TTFT-aware edge prefix caching (analytical, no runtime numbers).
  - [Understanding Sparse Attention Selectivity via Counterfactual Evaluation (arXiv:2608.01676)](https://arxiv.org/abs/2608.01676) — CUHK + UMD; dense-calibrated counterfactuals with matched Gold/Poison/Benign probe cards, six-layout position symmetry.
  - [xPress (arXiv:2608.02438)](https://arxiv.org/abs/2608.02438) — UIUC + IBM; lightweight causal refiner reconciling diffusion-drafted blocks in one parallel pass for speculative decoding.
  - [PCTree (arXiv:2608.02123)](https://arxiv.org/abs/2608.02123) — OPPO AI Center; parent-conditioned Markov-scored tree replacing the linear semi-AR chain in DSpark-style drafting.
  - [AcceptMoE (arXiv:2608.02989)](https://arxiv.org/abs/2608.02989) — Imperial (likely MSR-Asia); commitment-weighted self-sizing verifier expert sets for MoE speculative decoding.
  - [DBLAST (arXiv:2608.05448)](https://arxiv.org/abs/2608.05448) — dependent block drafting for stochastic speculative decoding (details thin; flagged for follow-up).
- **Boundary items (July 2607.xxxxx prefix, just before strict window):**
  - [HyMCache (arXiv:2607.18141)](https://arxiv.org/abs/2607.18141) — multi-turn LLM serving with a CXL-hybrid memory tier: SSD-backed CXL layer + coordinated metadata; A100 + 100 Gbps RDMA testbed as-claimed. First-class CXL-KV work.
  - [Robust KV Cache Management under Output-Length Uncertainty (arXiv:2607.16892)](https://arxiv.org/abs/2607.16892) — Cheng/Do/Nguyen; policy work for uncertain-length outputs.
  - [System-Aware KV Cache Optimization survey (arXiv:2607.08057)](https://arxiv.org/abs/2607.08057) — ACL 2026 survey; broad review.
  - [From Tensor Buffer to Distributed KV Memory Hierarchy survey (arXiv:2607.02574)](https://arxiv.org/abs/2607.02574) — 5-archetype taxonomy (local-paged, disaggregated-pipeline, shared-store, memory-pool, hybrid-tier); useful reference framing.
  - [SpecLA (arXiv:2607.16673)](https://arxiv.org/abs/2607.16673) — speculative decoding tailored to linear-attention models.
  - [Lossless but Not Free (arXiv:2607.17283)](https://arxiv.org/abs/2607.17283) — empirical anatomy of speculative decoding on consumer hardware.
  - [MosaicKV (arXiv:2607.00760)](https://arxiv.org/abs/2607.00760) — dynamic 2-D KV compression.
  - [Fractal KV-Cache Archives (arXiv:2607.07144)](https://arxiv.org/abs/2607.07144) — symbolic lossless storage.
  - [Adversarial prompts causing acceptance collapse in speculative decoding (arXiv:2607.21804)](https://arxiv.org/abs/2607.21804) — robustness / security angle.
- **Storage-system caching, non-LLM:**
  - [CacheLib v2026.08.03.00 release](https://github.com/facebook/CacheLib/releases/tag/v2026.08.03.00) — automated TagIt release, no user-facing changelog (Meta internal-first monorepo). Prior in-family tag was v2026.07.27.00.
  - [Ceph Tentacle v20.2.3 (Aug 5, 2026)](https://docs.ceph.com/en/latest/releases/) — third point release of the 20.x line; release notes not directly fetched this period (docs.ceph.com blocked). BlueStore-cache or RGW-cache impact unverified.
  - [Dragonfly v1.40.1 (Aug 6, 2026)](https://github.com/dragonflydb/dragonfly/releases/tag/v1.40.1) — patch release; connection-state fix for squashed pipelines (`AUTH`, `SELECT`, `HELLO`, `CLIENT`, `RESET`), compressed QList node memory-accounting and defrag fixes.
  - Redis, Memcached, Microsoft Garnet, KeyDB, Valkey, MinIO, AWS/Azure/GCP storage blogs, Cloudflare Workers/Fastly cache — no in-window release or blog post surfaced; Redis "What's new — August edition" post surfaced in search but publication date could not be verified through the blocked domain.
- **Inference-stack vendor activity (unverified but flagged):**
  - [vLLM Blog homepage](https://vllm.ai/blog) — listing shows two posts on 2026-08-06 and 2026-08-07 (proxy-blocked; titles/contents not verified). Recommend re-fetching next cycle; do NOT quote figures.
  - [TensorRT-LLM releases](https://github.com/NVIDIA/TensorRT-LLM/releases) — search snippets reference "RocketKV FP8 byte accounting," "VSWA gate," "worst-case SWA slot reservation," and "per-conversation KV cache block reuse" in adjacent releases; specific in-window release dates ambiguous.
  - No in-window release for llm-d (v0.6.0 still on roadmap), KServe, LMCache blog, Together AI, Fireworks, Anyscale, Modal, Replicate, RunPod, CoreWeave, VAST engineering blog, Pure Storage, WEKA.
- **Frontier-lab non-cache-primary releases noted for context:**
  - [Grok 4.6 (xAI, Aug 7, 2026)](https://kie.ai/blog/what-is-grok-4-6) — post-training on the same Grok 4.5 base; no new KV/attention arch, no cache mechanism. Included for completeness.
  - Anthropic, OpenAI, Google DeepMind, Meta AI / FAIR, Cohere, NVIDIA Research, Microsoft Research, DeepSeek, Kimi/Moonshot, Zhipu / GLM, 01.AI, Apple Intelligence, Amazon Science, Tencent AI Lab, ByteDance Seed, Baidu Research — checked, no in-window cache-relevant post. Kimi K3 was Jul 16 (weights Jul 27), out-of-window. GLM-5.5 unannounced. Anthropic's most recent cache-related post is the Feb 5 workspace-scoped prompt-cache change; OpenAI's most recent cache-related item is the May 29 `prompt_cache_retention` 24h default (both out-of-window).
- **Conference venue accepted-paper lists / new items:**
  - [OSDI '26 (concluded Jul 13–15, Seattle)](https://www.usenix.org/conference/osdi26) — no new in-window publication event; full proceedings now indexed but no dedicated new fetch this cycle.
  - [USENIX Security '26 (starts Aug 10–12)](https://www.usenix.org/conference/usenixsecurity26/technical-sessions) — abstracts already public but conference begins one day after the window closes. No in-window KV-cache-side-channel paper newly disclosed; the prior "Selective KV-Cache Sharing to Mitigate Timing Side-Channels" remains the reference.
  - [SOSP '26 (Sep 28 – Oct 1) accepted list](https://sigops.org/s/conferences/sosp/2026/accepted.html) — snippets surfaced "VoliStorM: crash-consistent I/O cache" and "XTRA: cache-coherence + concurrency control on CXL pod"; no explicit new KV-cache paper title surfaced from snippets. Direct fetch of the accepted list is a follow-up.
  - [HotStorage '26 (co-located with SOSP)](https://www.hotstorage.org/2026/) — no in-window accepted-list surfaced.
  - [SIGCOMM '26 accepted](https://conferences.sigcomm.org/sigcomm/2026/accepted/) — 110 papers; KV/inference-specific items not fully surfaced by snippet; direct fetch is follow-up.
  - [SIGMOD '26 accepted](https://2026.sigmod.org/sigmod_papers.shtml) — "From Prefix Cache to Fusion RAG Cache" (arXiv:2601.12904) and "KVDrive: Holistic Multi-Tier KV Cache Management" indexed as accepted (pre-window).
  - [FAST '26 CacheSlide](https://www.usenix.org/system/files/fast26-liu-yang.pdf) — SJTU / Inspur / PKU / Huawei Cloud; cross-position-aware KV cache reuse for LLM serving. Not new this week but not previously highlighted.
  - [EuroSys '26 — AdaServe (CMU, Zhihao Jia group)](https://www.cs.cmu.edu/~zhihaoj2/papers/AdaServe_EuroSys26.pdf) — adaptive KV caching for LLM serving; pre-window, not previously flagged.
  - NeurIPS '26, ICLR '26, ICML '26 — no in-window accepted-list update; ICML '26 STAR-KV press release (Dnotitia) mentions 20× KV compression / 6.9× attention speedup / 3.1× throughput speedup on the ICML page but was published pre-window.
- **Curated trackers and HN:**
  - [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) — active this week: 4 commits on 2026-08-07 (`c136b0b`, `b4a5141`, `73aea05`, `7a85993`); two "add arXiv" commits, website nav update, and merge of PR #7 from `ryan-utopia`. Curation of the accompanying ACL 2026 system-aware KV cache optimization survey.
  - [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management) — quiet in-window; last commit 2026-07-16 (added AVP: cross-model KV-cache transfer protocol, PR #5).
  - [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression) — quiet in-window; last visible commit 2026-04-15.
  - Hacker News — direct enumeration blocked (`news.ycombinator.com`, `hn.algolia.com` both 403); no cache-relevant thread surfaced via search this cycle. Explicit gap.
- **Non-cache posts flagged for date-consistency only:**
  - [Snowflake — data-eng-bench announcement (Aug 6)](https://www.snowflake.com/en/blog/engineering/data-eng-bench-data-engineering-agent-benchmark/) — agent benchmark, not caching.
  - [Databricks — Panther acquisition close (Aug 3)](https://www.databricks.com/blog/databricks-completes-acquisition-panther-accelerating-security-lakehouse-era) — security lakehouse, not caching.

---

## Cross-cutting observations (this period)

- **Frontier attention is finishing its transition to hybrid linear + full.** Qwen3.8-Max shipping 2.4T params / 1M context with Gated DeltaNet interleaved with Gated Attention (entry #2), Meituan LongCat's sparse-attention indexer overhaul deployed alongside a released 1M-context model (entry #11), Kimi K3's KDA layers now first-class in SGLang's prefix-cache path (entry #1), and Bole rewriting the linear-attention recurrence for tree speculation (entry #12) collectively say: the KV growth curve is being re-shaped by architecture, not just compressed by the cache tier. The "1 in 4 layers carries growing KV" community measurement on Qwen3.5 is a striking data point on what the effective per-token KV footprint will be in production 2026 stacks.
- **"KV cache as first-class datacenter object" has become vendor marketing language.** Two independent in-window signals: (a) Mistral × VAST bullets "KV cache" alongside files, tables, vectors, and event streams in a joint press release (entry #5); (b) SGLang v0.5.17 introduces a `session_id`-carrying radix eviction policy (entry #1) — the engine-side counterpart to treating KV as a durable, referenceable object rather than an ephemeral buffer. Pair with the closed-form cross-model KV transfer paper from NVIDIA (entry #10) — the same object survives model-version bumps — and the "durable KV" thesis now has both mechanism and marketing.
- **Attention-preserving transforms are the emerging KV quantization frontier.** NOVA-KV (entry #6, transform coding under attention-product distortion) and OptR (entry #7, per-head output-aware rotation) both re-derive the loss a KV quantizer should minimize. Combined with the (out-of-window) KVarN, QuaRot, and SpinQuant family, the sub-thesis is that scalar-MSE was the wrong objective for KV, and rotating into an attention-preserving basis is the right one. Expect this to be the arXiv sub-theme for the rest of 2026.
- **Multi-tenant admission responsibility surfaces as a research area.** PrefixShield (entry #9) is the first serving-cache paper this year that treats admission fairness as an accounted debt — the natural formalism for the "noisy neighbor" complaint in shared prefix caches. It also complements the DevOps signal that KV-cache-aware routing is now a K8s object operators trace and audit (entry #4). If Anthropic's cache-workspace scoping in Feb and Databricks' default prompt caching in May were the pricing side, PrefixShield is the accounting side of the same problem.
- **Storage-tier cache is on pause; the pulse this week is at the engine layer.** No new hyperscaler storage-cache disclosure landed in-window (contrast with June's MinIO MemKV / WEKA / VAST triangulation). RocksDB 11.8.1 (entry #3) is an incremental block-cache improvement; CacheLib's release is an opaque TagIt tag; Ceph Tentacle is a routine point release. The action moved to the engine and the arXiv frontier — a healthy sign that the storage-tier product category has stabilized enough to breathe.

## References

- [SGLang v0.5.17 release notes (Aug 8, 2026)](https://github.com/sgl-project/sglang/releases/tag/v0.5.17) · [SGLang v0.5.16 (Jul 30, 2026)](https://github.com/sgl-project/sglang/releases/tag/v0.5.16) · [vLLM — Kimi K3 Day-0 support (Jul 27, 2026)](https://vllm.ai/blog/2026-07-27-k3) · [vLLM Blog homepage](https://vllm.ai/blog)
- [Qwen 3.8 Max release recap — DataCamp](https://www.datacamp.com/blog/qwen3-8-max) · [Developers Digest](https://www.developersdigest.tech/blog/qwen-3-8-max-release-2026) · [AIToolsReview](https://aitoolsreview.co.uk/insights/qwen-3-8-max)
- [RocksDB v11.8.1 release (Aug 7, 2026)](https://github.com/facebook/rocksdb/releases/tag/v11.8.1) · [RocksDB releases index](https://github.com/facebook/rocksdb/releases)
- [Red Hat Developer — Trace Kubernetes resources for llm-d model serving (Aug 5, 2026)](https://developers.redhat.com/articles/2026/08/05/trace-kubernetes-resources-llm-d-model-serving) · [llm-d v0.6.0 roadmap issue #837](https://github.com/llm-d/llm-d/issues/837)
- [VAST Data — Powers Mistral's NVIDIA-accelerated AI factories in Europe](https://www.vastdata.com/press-releases/vast-data-mistral-nvidia-ai-factories-europe) · [Releasebot Mistral updates](https://releasebot.io/updates/mistral)
- [arXiv:2608.04074 — NOVA-KV: Spend Bits Where Queries Look](https://arxiv.org/abs/2608.04074)
- [arXiv:2608.02691 — OptR: Output-Aware Rotation for INT2 KV-Cache Quantization](https://arxiv.org/abs/2608.02691)
- [arXiv:2608.02901 — AnchorKV: Anchor-Residual KV Cache Compression](https://arxiv.org/abs/2608.02901)
- [arXiv:2608.01657 — PrefixShield: Preserving Admission Responsibility in Multi-Tenant LLM Prefix Caches](https://arxiv.org/abs/2608.01657)
- [arXiv:2608.03893 — Cross-Model KV Cache Transfer](https://arxiv.org/abs/2608.03893)
- [arXiv:2608.01662 — LongCat Sparse Attention](https://arxiv.org/abs/2608.01662) · [LongCat-Flash-Lite-Sparse model card](https://huggingface.co/meituan-longcat/LongCat-Flash-Lite-Sparse)
- [arXiv:2608.01651 — Bole: Efficient Tree Speculation for Hybrid-Attention Language Models](https://arxiv.org/abs/2608.01651)
- [arXiv:2608.01631 — Does Accuracy Equal Evidence?](https://arxiv.org/abs/2608.01631)
- [arXiv:2608.00528 — S⁴R](https://arxiv.org/abs/2608.00528) · [arXiv:2608.03228 — SAKI](https://arxiv.org/abs/2608.03228) · [arXiv:2608.05326 — QEvict](https://arxiv.org/abs/2608.05326) · [arXiv:2608.01247 — RestoreKV](https://arxiv.org/abs/2608.01247) · [arXiv:2608.00902 — Practical Online KV Cache Compaction for LLM Agents](https://arxiv.org/abs/2608.00902) · [arXiv:2608.01126 — Spatial Prefix Caching for Wireless Edge](https://arxiv.org/abs/2608.01126) · [arXiv:2608.01676 — Sparse Attention Selectivity via Counterfactuals](https://arxiv.org/abs/2608.01676) · [arXiv:2608.02438 — xPress](https://arxiv.org/abs/2608.02438) · [arXiv:2608.02123 — PCTree](https://arxiv.org/abs/2608.02123) · [arXiv:2608.02989 — AcceptMoE](https://arxiv.org/abs/2608.02989) · [arXiv:2608.05448 — DBLAST](https://arxiv.org/abs/2608.05448)
- [arXiv:2607.18141 — HyMCache](https://arxiv.org/abs/2607.18141) · [arXiv:2607.16892 — Robust KV Cache Management under Output-Length Uncertainty](https://arxiv.org/abs/2607.16892) · [arXiv:2607.08057 — System-Aware KV Cache Optimization Survey](https://arxiv.org/abs/2607.08057) · [arXiv:2607.02574 — From Tensor Buffer to Distributed KV Memory Hierarchy Survey](https://arxiv.org/abs/2607.02574) · [arXiv:2607.16673 — SpecLA](https://arxiv.org/abs/2607.16673) · [arXiv:2607.17283 — Lossless but Not Free](https://arxiv.org/abs/2607.17283) · [arXiv:2607.00760 — MosaicKV](https://arxiv.org/abs/2607.00760) · [arXiv:2607.07144 — Fractal KV-Cache Archives](https://arxiv.org/abs/2607.07144) · [arXiv:2607.21804 — Adversarial Speculative Decoding Acceptance Collapse](https://arxiv.org/abs/2607.21804)
- [CacheLib v2026.08.03.00 release](https://github.com/facebook/CacheLib/releases/tag/v2026.08.03.00) · [Ceph release index](https://docs.ceph.com/en/latest/releases/) · [Dragonfly v1.40.1](https://github.com/dragonflydb/dragonfly/releases/tag/v1.40.1)
- [OSDI '26](https://www.usenix.org/conference/osdi26) · [USENIX Security '26](https://www.usenix.org/conference/usenixsecurity26/technical-sessions) · [SOSP '26 accepted](https://sigops.org/s/conferences/sosp/2026/accepted.html) · [HotStorage '26](https://www.hotstorage.org/2026/) · [SIGCOMM '26 accepted](https://conferences.sigcomm.org/sigcomm/2026/accepted/) · [SIGMOD '26 accepted](https://2026.sigmod.org/sigmod_papers.shtml) · [FAST '26 CacheSlide PDF](https://www.usenix.org/system/files/fast26-liu-yang.pdf) · [EuroSys '26 AdaServe PDF](https://www.cs.cmu.edu/~zhihaoj2/papers/AdaServe_EuroSys26.pdf)
- [TensorRT-LLM releases](https://github.com/NVIDIA/TensorRT-LLM/releases)
- [Grok 4.6 recap (kie.ai)](https://kie.ai/blog/what-is-grok-4-6) · [Grok (X AI) News August 2026 (mean.ceo)](https://blog.mean.ceo/grok-x-ai-news-august-2026/)
- [Snowflake — data-eng-bench (Aug 6, 2026)](https://www.snowflake.com/en/blog/engineering/data-eng-bench-data-engineering-agent-benchmark/) · [Databricks — Panther acquisition close (Aug 3, 2026)](https://www.databricks.com/blog/databricks-completes-acquisition-panther-accelerating-security-lakehouse-era)
- [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) · [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management) · [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression)
