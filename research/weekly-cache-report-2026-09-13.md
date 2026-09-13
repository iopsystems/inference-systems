# Weekly Cache Research Report — 2026-09-13

**Run type:** Catch-up run after an unscheduled 14-week gap. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Search horizon: **2026-06-08 → 2026-09-13** (~14 weeks), with an explicit sweep of arXiv `2606.10xxx`–`2609.xxxxx` prefixes and the OSDI '26 (July 13–15), SOSP '26 accepted-papers announcement (Aug 3), SIGCOMM '26 (Sept 8–11), and ICML 2026 (July 6–11) windows. Target for a catch-up run is up to 20 entries; landed at **20 primary + a thick Additional Context** section because MLPerf Storage v3.0 added the first industry-standard KV-cache benchmark, four frontier model tech reports (DeepSeek V4, GLM-5.2, GLM-5.3-Flash, Kimi K3) landed with new attention/cache mechanisms, six storage vendors (Pure, WEKA, VAST, DDN, IBM, Lightbits) shipped or refreshed first-class KV-cache products, vLLM formalized Tiered Offloading and Decode Context Parallelism, llm-d hardened cache-aware routing with P2P pull, and OSDI/SOSP/NSDI/SIGCOMM/HotInfra collectively produced ~10 new KV/cache systems papers.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** novelty of mechanism, potential systems / production impact, and whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial."

**Organization:** (A) production measurements / empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces.

**Methodology caveat:** arxiv.org, usenix.org, sigops.org, vldb.org, mlsys.org, hf.co/papers, and several vendor blog roots continued to return HTTP 403 to direct fetches this period; details below were reconstructed from search-index snippets, secondary press coverage (HPCwire, AIwire, Blocks & Files, Phoronix, Sebastian Raschka's deep-dive, MindStudio, ETH Zurich systems group notes) and cross-checked against the OSDI '26 contents PDF, USENIX session pages, and the Modular MLSys-recap where possible. Treat vendor-attributed benchmark figures as "as-claimed" pending independent measurement, and treat several arXiv submission dates as inferred from ID prefix bands rather than retrieved timestamps — those are flagged inline as borderline.

---

## A. Production measurements and empirical studies

### 1. MLPerf Storage v3.0 — first industry-standard KV cache benchmark (Sept 1, 2026)

- Reference: [MLCommons — MLPerf Storage v3.0 Results (Sept 1, 2026)](https://mlcommons.org/2026/09/mlperf-storage-v3-0-results/). Press: [Blocks & Files — MLPerf Storage benchmark updated for modern AI (Sept 1)](https://www.blocksandfiles.com/ai-ml/2026/09/01/mlperf-storage-benchmark-updated-for-modern-ai/5293617).
- Summary: MLPerf Storage v3.0 adds two new tests directly relevant to inference infrastructure: a **KV Cache test** (storage performance for LLM inference cache read/write) and a **Vector Database test** (indexing + query throughput), alongside a new **S3 object-storage access layer** complementing the existing POSIX path. The accompanying results table lists Everpure (FlashBlade//EXA) topping the 405B and 1.25T checkpoint tests.
- Novelty: High as a benchmark event. This is the first reproducible cross-vendor KV cache storage benchmark. Every KV-tier vendor covered in entries #2–#7 will publish v3.0 numbers next quarter; the era of vendor-defined single-workload numbers ends here.
- Impact: Very high. Buyers have finally been handed a comparable metric for the inference-cache tier that has consolidated as a product category over the past year (WEKA AMG, VAST, Pure KVA, MinIO MemKV, DDN, Lightbits Inferra). The buyer's Q4 evaluation matrix will lean on v3.0.
- Runtime evaluation: Yes — the release itself is the metric framework; submitter numbers exist per vendor in the results table. Independent reproducibility is the next test of the benchmark's usefulness.

### 2. Pure KVA 1.0 GA + Enterprise KV Cache Visibility (July 6–7, 2026)

- References: [Everpure — Pure KVA 1.0 Solution (July 6, 2026)](https://blog.everpuredata.com/perspectives/pure-kva-1-solution/) · [Pure Storage — 20× Faster Inference: First KV Cache for S3 and NFS (July 2026)](https://blog.purestorage.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/) · [Everpure — Enterprise KV Cache Visibility (July 7, 2026)](https://blog.everpuredata.com/perspectives/enterprise-kv-cache-visibility/).
- Summary: GA of Pure Key-Value Accelerator on FlashBlade — captures, compresses, and persists K/V tensors from LLM inference to **NFS/S3-backed FlashBlade**, RDMA-injecting them directly into GPU memory (bypassing CPU + kernel networking). Reports **~20× TTFT improvement** (10s recompute → ~500ms cache injection), prefill going from O(n²) GPU compute to O(n) storage I/O, vendor-claimed ~95% TTFT reduction and 2–3× lead vs. competing KV cache systems. The companion **Visibility** post (July 7) adds cache hit-rate, latency, and health telemetry — one of the first vendor products to make cache-hit rate a first-class SLO signal.
- Novelty: Medium-high. First enterprise KV cache product built on an S3/NFS backend rather than a purpose-built RDMA protocol on JBOF (MinIO MemKV's design point). The Visibility post is the more consequential contribution over the medium term: the industry as a whole still lacks standard cache-tier observability.
- Impact: High for Pure customers. Lowers the operational bar to KV cache reuse without a specialized storage stack. The observability piece is the shape the rest of the tier will need to converge on.
- Runtime evaluation: Yes — 20× TTFT, prefill complexity shift, vendor 2–3× lead figures. Visibility metrics are behavioral, not benchmarks.

### 3. WEKA NeuralMesh 6 + WEKApod launch (July 22, 2026)

- Reference: [HPCwire — WEKA launches NeuralMesh 6 and WEKApod as AI inference pushes infrastructure limits (July 22, 2026)](https://www.hpcwire.com/2026/07/22/weka-launches-neuralmesh-6-and-wekapod-as-ai-inference-pushes-infrastructure-limits/). Companion: [WEKA — Augmented Memory Grid product page](https://www.weka.io/product/augmented-memory-grid/).
- Summary: NeuralMesh 6 adds native multi-tenancy, data reduction, and the **Augmented Memory Grid** (AMG) KV-cache-in-storage tier as first-class features. **WEKApod** ships factory-loaded with the same stack — a turnkey KV-cache-extension appliance rather than a WEKA-plus-integrator project. Vendor claims: **10× token throughput, 10× concurrent users, 7× tokens/GPU vs. DRAM-only** baseline on OCI H100s; separate figures cite **up to 41× TTFT improvement at 128K context** and 20× TTFT with the Andromeda integration.
- Novelty: Medium-high as a product move. AMG has been in market; the shift to a purchasable appliance form-factor is the news, and completes the vendor tier consolidation that started with MinIO MemKV.
- Impact: High for AI-factory buyers; removes the "who runs WEKA for us" objection.
- Runtime evaluation: Yes — 10× / 20× / 41× vendor-attributed numbers with baselines named. MLPerf Storage v3.0 (entry #1) becomes the natural triangulation target.

### 4. VAST Data + AMD — "Beyond HBM Limits" KV cache offload (July 23–24, 2026)

- References: [VAST Data — Beyond HBM Limits: Accelerating Inference with VAST and AMD (July 23)](https://www.vastdata.com/blog/beyond-hbm-limits-accelerating-inference-with-vast-amd) · [HPCwire — VAST Data expands collaboration with AMD (July 24)](https://www.hpcwire.com/off-the-wire/vast-data-expands-collaboration-with-amd-to-advance-ai-infrastructure-for-the-inference-era/). Companion: [VAST Data × Lablup — KV cache offload benchmark on Backend.AI (June 24)](https://www.vastdata.com/blog/vastdata-lablup-kvcache-offload-benchmark).
- Summary: KV cache offload from **AMD Instinct MI355X HBM** into VAST via ROCm/Infinity Context integration with VAST AI OS, shown at AMD Advancing AI 2026. Two headline numbers on MI355X: baseline **5.8× lower TTFT + 6.2× more token throughput**; high-concurrency + extended-context configuration **9× TTFT / 9.7× throughput**. The earlier Backend.AI benchmark (June 24) with Lablup cycles 10 distinct agent contexts, mounting a KV Cache VFolder into a Backend.AI inference session backed by VAST + NVIDIA Dynamo: reports **~90% inference-efficiency improvement, 20× TTFT** on agent-coding workloads.
- Novelty: High as a category move. First serious non-NVIDIA KV cache offload stack with measured numbers — matters for buyers pursuing GPU diversification. The Backend.AI multi-agent cycling test is the most realistic evaluation shape seen for this product tier this year.
- Impact: High. VAST is now cross-vendor for the inference tier; establishes a non-NVIDIA path for cache-persistence infrastructure, and the Backend.AI benchmark is the closest thing to an "agent SPECint" for KV cache.
- Runtime evaluation: Yes on both — headline TTFT/throughput ratios with named baselines; the Backend.AI evaluation uses a real agent workload rather than synthetic prefix reuse.

### 5. DDN AI400X3M + Distributed KV Cache (ISC 2026, June 22, 2026)

- References: [HPCwire — DDN preps for AI wave with speedy new appliance & KV cache solution (June 24)](https://www.hpcwire.com/2026/06/24/ddn-preps-for-ai-wave-with-speedy-new-appliance-kv-cache-solution/) · [StorageReview — DDN launches AI400X3M and Dynamo-integrated KV cache acceleration at ISC 2026](https://www.storagereview.com/news/ddn-launches-ai400x3m-and-dynamo-integrated-kv-cache-acceleration-at-isc-2026).
- Summary: New **AI400X3M** appliance rated at **160M IOPS/rack**, paired with a distributed **KV Cache acceleration** architecture integrated with NVIDIA Dynamo across DDN Infinia and EXAScaler. Announced at ISC Hamburg (June 22, 2026); GA end of Q3 2026.
- Novelty: Medium. DDN's first product-level KV cache offload; extends the existing shared-parallel-FS play into the inference tier.
- Impact: High for existing DDN accounts (national labs, top-tier AI infra) and competitive pressure on VAST/WEKA/Pure for the KV cache tier deals.
- Runtime evaluation: Partial — hardware IOPS figure (160M/rack) is quoted; inference-level metrics (TTFT, tokens/s) were not disclosed in the initial coverage. This is a MLPerf Storage v3.0 submission candidate.

### 6. IBM Redbook — "Context Without Limits" reference architecture (June 5–9, 2026)

- References: [IBM Redbook — Context Without Limits: A High-Performance KV Cache Platform for Large-Scale AI Inference (June 5)](https://www.redbooks.ibm.com/docs/MD260021/MD260021.html) · [Blocks & Files — Big Blue's Redbook on Storage Scale KV Cache management (June 9)](https://www.blocksandfiles.com/file/2026/06/09/big-blues-redbook-on-storage-scale-kv-cache-management/5252866).
- Summary: Validated reference architecture pairing **NVIDIA Dynamo for distributed KV cache management** with **IBM Storage Scale Erasure Coding Edition (ECE)** as the shared storage tier, Supermicro Petascale servers, and Spectrum-X Ethernet. Positions Storage Scale ECE as the "G3/G3.5" tier below GPU HBM and CPU DRAM. Reports **56× TTFT speedup at 130K-token input** vs. recompute baseline and near-flat TTFT across prompt sizes.
- Novelty: Medium. First formal IBM reference architecture treating Storage Scale as the persistent KV cache substrate, with sizing guidance from PoC to full AI factory. The "G3/G3.5" terminology aligns with the CMX-tier framing MinIO/VAST/WEKA converged on.
- Impact: High for existing Storage Scale shops (national labs, banks, HPC-heavy enterprises); gives operators a supported blueprint rather than DIY glue.
- Runtime evaluation: Yes — TTFT scaling curve with a named baseline (recompute at GPU) on realistic prompt sizes. The 56× number lands in the same 20–50× band as WEKA/Pure/VAST at long context.

### 7. Lightbits Inferra (AI Infra Summit debut, September 9–10, 2026)

- References: [Blocks & Files — Inferra is Lightbits' inferencing memory-wall buster (Sept 9)](https://www.blocksandfiles.com/ai-ml/2026/09/09/inferra-is-lightbits-inferencing-memory-wall-buster/5295282) · [AIwire — Lightbits Inferra targets KV cache bottlenecks in long-context AI (Sept 9)](https://www.hpcwire.com/aiwire/2026/09/09/lightbits-inferra-targets-kv-cache-bottlenecks-in-long-context-ai/) · [Lightbits — Inferra product page](https://www.lightbitslabs.com/inferra-by-lightbits-storage-for-kvcache/).
- Summary: KV cache orchestration engine spanning GPU HBM, DRAM, and NVMe. Uses "**sublinear attention prefetch**" — predictive prefetch that lands KV blocks near the GPU before the next attention step needs them. Validated with Solidigm D7-PS1010 NVMe SSDs in the Solidigm AI Central Lab. Announced 2026-09-09/10; product debut at AI Infra Summit 2026-09-15 (just outside the window).
- Novelty: Medium-high. The **prefetch model** is the differentiator — most competitors evict/promote on hit; Lightbits schedules ahead of the request. Independently echoes OasisKV (entry #17) and PEEK (entry #18) on the "queue/lookahead is a prefetch oracle" thesis.
- Impact: Strong fit for long-context and agentic multi-session workloads on existing Lightbits NVMe/TCP customers.
- Runtime evaluation: Partial. Public materials reference "10 million tokens in production" and near-infinite effective KV capacity via tiering; specific TTFT/throughput multipliers had not been published as of Sept 10.

### 8. vLLM v0.28.0 + Decode Context Parallelism + Tiered KV Offloading (Aug 7 → Sept 10, 2026)

- References: [vLLM blog — Decode Context Parallelism (Aug 7)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) · [vLLM v0.28.0 release (Aug 26)](https://github.com/vllm-project/vllm/releases/tag/v0.28.0) · [vLLM blog — Tiered KV Cache Offloading (Sept 10)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) · [Tiered offload API docs](https://docs.vllm.ai/en/latest/api/vllm/v1/kv_offload/tiering/) · [vLLM Hybrid HiSparse Offloading for GLM 5.3 (Sept 8)](https://vllm.ai/blog/2026-09-08-glm53-part1-hybrid-sparse-offloading).
- Summary: Three consequential vLLM landings in-window. **Decode Context Parallelism (DCP)** (Aug 7, jointly NVIDIA + Red Hat AI) shards the KV cache across GPUs by the sequence dimension so each rank holds a slice of the context during decode — aimed at multi-million-token agentic workloads that overflow a single GPU (claim: ~**3× throughput on long-context agentic workloads** vs. standard TP). **v0.28.0** (Aug 26) ships 584 commits from 270 contributors and shifts the default batched-token budget, reserving more activation memory ahead of KV cache — a policy break that broke tight-VRAM deployments unless retuned. **Tiered KV Cache Offloading** (Sept 10) formalizes `TieringOffloadingSpec`: HBM → CPU DRAM primary tier → one or more secondary tiers (filesystem, object storage, remote peers); the first upstream in-tree multi-tier offload contract. **Hybrid HiSparse Offloading for GLM 5.3** (Sept 8) is the first model-architecture-aware offload policy in vLLM, exploiting sparse-attention sparsity to shrink HBM-resident KV footprint.
- Novelty: High collectively. DCP is a genuinely new parallelism mode beyond TP/PP/EP. The tiering spec ends the era where each connector (LMCache, MoonCake, Pure/VAST/WEKA connectors) reinvented the wheel — every storage vendor above will now integrate against one API.
- Impact: Very high. DCP removes the "KV won't fit even after offload" ceiling for long-context serving; the tiering spec is likely to be the de-facto vLLM offload API and pulls entries #2–#7 into one integration surface.
- Runtime evaluation: Yes for DCP (3× number, baseline named). Partial for Tiered Offloading (the value proposition is described in terms of compute-saved vs. transfer-cost but no single headline number). Partial for HiSparse.

### 9. SGLang v0.5.16 + FlexKV connector (July 25, 2026)

- Reference: [SGLang v0.5.16 release (July 25, 2026)](https://github.com/sgl-project/sglang/releases/tag/v0.5.16). Companion: [FlexKV in NVIDIA Dynamo integration docs](https://docs.nvidia.com/dynamo/v1.2.1/integrations/kv-cache-integrations/flex-kv).
- Summary: Adds a **FlexKV storage connector** for HiCache that routes KV through FlexKV's KVManager for host-tier offload (`--enable-flexkv`, `--flexkv-config-file`), plus a **client-side metadata cache for the HiCacheFile backend** that skips directory traversal on lookups.
- Novelty: Medium-high. New storage backend and hot-path lookup optimization for the L2/L3 tiers — a direct SGLang counterpart to the vLLM Tiered Offload API landing six weeks later (entry #8).
- Impact: High for SGLang users; more options for host-tier offload without leaving RadixAttention, and the metadata cache noticeably reduces lookup latency at high fan-out.
- Runtime evaluation: No specific numbers in-release; implied lookup-latency win.

### 10. llm-d v0.9 "Hardened for Scale" + P2P KV pull + flow control (August 13–27, 2026)

- References: [llm-d v0.9 — Hardened for Scale (Aug 13)](https://llm-d.ai/blog/llm-d-v0.9-hardened-for-scale) · [llm-d — Pull, Don't Recompute: P2P KV Cache Sharing (Aug 15, IBM Research authors)](https://llm-d.ai/blog/p2p-kv-cache-sharing-llm-d) · [Red Hat Developer — llm-d flow control: priority queuing for shared GPU inference (Aug 27)](https://developers.redhat.com/articles/2026/08/27/llm-d-flow-control-priority-queuing-for-shared-gpu-inference) · [Red Hat Developer — How llm-d routes traffic on Amazon EKS (Aug 13)](https://developers.redhat.com/articles/2026/08/13/how-llm-d-routes-model-inference-traffic-amazon-eks) · [Red Hat Developer — Trace Kubernetes resources for llm-d (Aug 5)](https://developers.redhat.com/articles/2026/08/05/trace-kubernetes-resources-llm-d-model-serving) · [Red Hat Developer — Intelligent inference scheduling with llm-d (June 11)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai).
- Summary: llm-d turned into an actual production distribution in-window. **v0.9** brings router HA, formal plugin lifecycle, flow control with bounded defaults, KEDA replacing Prometheus Adapter for autoscaling. **P2P KV Cache Sharing** ("Pull, Don't Recompute") lets the router pull a 48K-token prefix's KV blocks from a busy peer's CPU offload tier to whatever endpoint the load balancer picked — instead of recomputing prefill; serving a pull costs the source no prefill capacity. **Flow control** (GA in Red Hat AI Inference 3.5) adds a utilization detector that combines per-replica queue depth **and KV-cache pressure** into a single pool-saturation signal, taking the larger of normalized queue vs. KV pressure as each replica's score.
- Novelty: High collectively. P2P pull is a genuinely new option in the scheduler's decision matrix (affinity vs. load vs. pull-then-serve), backed by a measured transfer-vs-prefill crossover. The flow-control post is the first explicit **cache-pressure-aware admission signal** in a mainstream serving control plane — most cache-aware routing deployments have been missing exactly this.
- Impact: High for cache-affinity routing generally. Removes the "hot node stays hot" pathology in cache-affinity routing and lets priority classes stop starving on nodes whose KV pool is actually the bottleneck. The Amazon EKS runbook (Aug 13) makes the pattern deployable in a managed cluster today.
- Runtime evaluation: Partial. The P2P pull post frames decisions around a measured transfer-crossover threshold; the flow-control post is behavioral/qualitative. Cache-hit and TTFT deltas per component still to be published.

### 11. Frontier model release quartet — DeepSeek V4, GLM-5.2, GLM-5.3-Flash, Kimi K3 (June–August 2026)

- References: [DeepSeek-V4 tech report (arXiv:2606.19348)](https://arxiv.org/abs/2606.19348) · [Sebastian Raschka — GLM-5.2 IndexShare deep dive (June 13)](https://sebastianraschka.com/blog/2026/glm-5-2-indexshare.html) · [MindStudio — GLM-5.2 architecture deep dive](https://www.mindstudio.ai/blog/glm-5-2-architecture-index-share-sparse-attention) · [IBL.ai — GLM-5.3-Flash hybrid attention (Aug 26)](https://ibl.ai/blog/glm-53-flash-hybrid-attention-kv-cache-self-hosting) · [vLLM — Kimi K3 day-0 support (July 27)](https://vllm.ai/blog/2026-07-27-k3) · [vLLM — Kimi K3 preview (July 22)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview).
- Summary: Four in-window model releases each shipped a new attention/cache mechanism. **DeepSeek-V4** (V4-Pro 1.6T/49B active, V4-Flash 284B/13B; V4-Pro-0813 GA Aug 13) supports **1M-token context via layerwise interleaving of Compressed Sparse Attention (CSA, ~4× KV compression) and Heavily Compressed Attention (HCA, ~128× compression)**, driven by an **FP4 Lightning Indexer** that scores blocks and selects top-k; global KV shrinks to ~10% of V3.2 baseline at 1M tokens (~9.62 GiB per sequence, ~8.7× smaller). **GLM-5.2** (753B open-weight MoE, June 13) introduces **IndexShare** — a single lightweight sparse-attention indexer **reused across every four transformer layers** — plus multi-token prediction and INT8 KV cache; ~2.9× fewer per-token FLOPs at 1M-token context, ~20× KV memory cut. **GLM-5.3-Flash** (320B/18B active multimodal MoE, Aug 26, formerly "Ox Alpha") uses a **hybrid sparse-plus-linear** attention design and reportedly runs fully on Chinese GPUs at 100T tokens/day, cutting attention compute 3.01× and KV cache size 4.44× vs. GLM-5.3. **Kimi K3** (2.8T/104B active MoE, July 27) stacks 69 **Kimi Delta Attention (KDA)** linear layers with 24 Gated-MLA full-attention layers (3:1 ratio); ships with a **KDA prefix-caching implementation contributed to vLLM** (up to 75% KV cache reduction vs. full attention on long generation).
- Novelty: Very high, and unusually convergent. Layerwise interleaving of different sparse/compressed attention regimes (DeepSeek V4), index reuse across layer groups (GLM-5.2), hybrid sparse+linear (GLM-5.3-Flash), and hybrid linear + full attention (Kimi K3) collectively mark **hybrid/heterogeneous per-layer attention as the dominant frontier pattern**. Serving engines are actively reshaping around per-layer heterogeneous cache management (see also entries #8, #9 upstream landings).
- Impact: Very high. Dictates the shape of KV cache stores (per-layer heterogeneity), the design of state-management APIs (vLLM's KDA prefix cache is the canonical example), and disaggregated serving stacks for 2026-era 1M-token workloads. The FP4 Lightning Indexer is likely the most-copied primitive of the year.
- Runtime evaluation: Yes across the board — KV memory reduction, per-token FLOP reduction, and long-generation reduction ratios are all published; each model card gives concrete baselines.

### 12. OpenAI GPT-5.6 explicit prompt caching + Qwen 3.8-Max cached-input tier (July 9 & August 3, 2026)

- References: [OpenAI — GPT-5.6 launch page (July 9)](https://openai.com/index/gpt-5-6/) · [AWS — Introducing explicit prompt caching for GPT-5.6 on Amazon Bedrock (July 30)](https://aws.amazon.com/blogs/machine-learning/introducing-explicit-prompt-caching-for-openai-gpt-5-6-models-on-amazon-bedrock/) · [Yotta Labs — Qwen 3.8-Max release date, specs, access (2026)](https://www.yottalabs.ai/post/qwen-3-8-max-release-date-specs-how-to-access-2026) · [OpenRouter — Qwen 3.8-Max-0902](https://openrouter.ai/qwen/qwen3.8-max-0902).
- Summary: **GPT-5.6** (Sol, Terra, Luna; previewed June 26, GA July 9; Bedrock GA July 30) adds a **`prompt_cache_breakpoint`** content-block parameter and a `prompt_cache_options.mode` (implicit vs. explicit-only). Cache lookup boundaries: **first 2 + latest 50 explicit breakpoints**; 30-min TTL; new **1.25× cache-write premium**. **Qwen 3.8-Max** (previewed July 19 at WAIC, released Aug 3, 0902 snapshot Sept 3; 2.4T sparse MoE / ~95B active, 1M context) prices an explicit **cached-input tier at $0.25/M vs. $2/M standard input** — an 8× discount that formalizes cache-tier economics as a first-class API commitment.
- Novelty: Medium as mechanisms (Anthropic's `cache_control` is the antecedent for both). High as economic signals — cache boundaries are now a priced, user-controlled surface at OpenAI, and the Qwen tier turns cache-hit ratio into a directly-modeled cost input.
- Impact: High for agent authors who need deterministic prefix reuse across long tool loops. Shifts customer architectures toward cache-first prompt design at both providers' scales.
- Runtime evaluation: Partial. Cache-hit accounting + pricing are documented; TTFT/latency wins under different breakpoint patterns are anecdotal from adopter blogs, not benchmarked in the launch pages.

### 13. NVIDIA NVFP4 KV cache on Blackwell (Summer 2026)

- Reference: [NVIDIA Developer Blog — Optimizing Inference for Long Context and Large Batch Sizes with NVFP4 KV Cache](https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/).
- Summary: Introduces **NVFP4 KV cache quantization on Blackwell**, cutting KV memory ~50% vs. FP8 with <1% accuracy loss. Reports increased cache-hit rates and reduced TTFT on long-context/large-batch workloads.
- Novelty: Medium. New 4-bit KV format tuned to Blackwell tensor cores; complementary to KVarN (prior-week arXiv), and lands the format war on the vendor side.
- Impact: High for TRT-LLM/Dynamo Blackwell deployments — doubles context or batch budgets on B200/GB200 nodes.
- Runtime evaluation: Yes — ~50% KV memory reduction, up to 3× TTFT reduction vs. FP8 KV cache. Baselines and workloads named in the post.

### 14. Tencent FlexKV — Mooncake Store integration + adaptive multi-path transfers (July 24, 2026)

- References: [Tencent AI News announcement thread (July 24)](https://x.com/TencentAI_News/status/2085701688502149568) · [FlexKV in NVIDIA Dynamo integration docs](https://docs.nvidia.com/dynamo/v1.2.1/integrations/kv-cache-integrations/flex-kv).
- Summary: FlexKV (Tencent Cloud TACO team) now uses **Mooncake Store as a key-addressed remote cache tier** with zero-copy RDMA and support for DeepSeek-V4 SWA/state sidecars. Adds adaptive multi-path GPU↔CPU transfers, chunked host-memory registration, vectored SSD I/O, and per-operation transfer tracing. Cross-engine coverage now spans SGLang, TRT-LLM, vLLM, Dynamo.
- Novelty: Medium-high. Cross-engine distributed KV reuse spanning DRAM and RDMA-attached remote store, plus hybrid-attention sidecar support — one of the clearest examples of "internet-for-the-KV-cache" architecture actually shipping.
- Impact: High for multi-engine cloud deployments; complements vLLM Tiered Offloading (entry #8) from the cross-engine side rather than the single-engine side.
- Runtime evaluation: Partial — community reports higher throughput/latency wins; specific numbers vary by workload and are not centrally published.

### 15. Anyscale — Ray + vLLM P/D disaggregation on AMD MI325X (June 15, 2026)

- Reference: [Anyscale — Ray + vLLM Prefill-Decode Disaggregation on AMD MI325X (June 15, 2026)](https://www.anyscale.com/blog/ray-vllm-prefill-decode-disaggregation-amd-mi325x-67-percent-savings).
- Summary: Full P/D disaggregation via Ray Serve LLM + vLLM on AMD MI325X, with KV transfer between prefill and decode workers. Reports **1.3–2.3× more QPS under the same GPU budget/SLA, up to 67% compute cost reduction** vs. non-disaggregated baseline.
- Novelty: Medium. The pattern is well-established on H100/H200; the AMD MI325X datapoint is new and pairs directly with VAST/AMD (entry #4).
- Impact: High for AMD-diversifying accounts. Establishes an AMD-native reference for the pattern that vLLM/SGLang/TRT-LLM/Dynamo have converged on.
- Runtime evaluation: Yes — QPS/SLA/cost with named baselines.

### 16. Anthropic — Memory unification across Claude Chat and Cowork (August 25, 2026)

- References: [Engadget — Claude memory now works across both Chats and Cowork sessions (Aug 25)](https://www.engadget.com/2243753/claude-memory-now-works-across-both-chats-and-cowork-sessions/) · [TechCrunch — Claude Cowork finally remembers what you told the app in chat (Aug 25)](https://techcrunch.com/2026/08/25/claude-cowork-finally-remembers-what-you-told-the-app-in-chat/).
- Summary: Anthropic unified Claude's memory across Chat and Cowork surfaces, exposing a **Topics-grouped memory store** users can inspect, edit, or delete individually. Complements prior 2026 context-management surfaces (context editing, compaction, cache pre-warming, effort parameter).
- Novelty: Medium as a product move; not a KV-cache paper per se, but the memory tier is a logical extension of the effective "cache" of context beyond a single session.
- Impact: Product-level; affects how server-side state layers atop KV/prompt caches, and how much of a "session" is expected to survive vs. be re-prefilled.
- Runtime evaluation: No.

---

## B. Academic and idea-forward work

### 17. OSDI '26 KV-cache triad — Strata, DirectKV/"No Buffer, No Bottleneck", and ECHO (July 13–15, 2026)

- References: [Strata (arXiv:2508.18572)](https://arxiv.org/abs/2508.18572) · [DirectKV / "No Buffer, No Bottleneck" — OSDI '26 presentation page](https://www.usenix.org/conference/osdi26/presentation/luo) · [ECHO — OSDI '26 technical sessions page](https://www.usenix.org/conference/osdi26/technical-sessions) · [OSDI '26 contents PDF](https://www.usenix.org/sites/default/files/osdi26-contents.pdf).
- Summary: OSDI '26 landed three KV-cache systems papers in-window. **Strata** (Xie et al., Stanford / NVIDIA + SJTU + CU Boulder + CMU; arXiv preprint predates window — flagged) is a hierarchical GPU/CPU/SSD KV context cache with a **GPU-assisted I/O path** that decouples GPU and host layouts to enable large transfers, plus a **cache-aware scheduler** that hides cache-loading latency and prevents "delay-hit" stalls. **DirectKV** (Luo et al.) is the **first zero-copy KV offloading for NVLink-C2C-class systems (GH200/GB200)** — eliminates the GPU staging buffer, lets GPU kernels read CPU-resident KV directly, and **fuses KV generation with attention in a single CUDA kernel with warp-level pipelining**; on GH200 up to **50% less CPU–GPU transfer volume, 43% lower GPU memory usage, up to 1.2× end-to-end speedup**. **ECHO** (SJTU + Huawei + Guizhou University) is a **graph-friendly KV cache manager** that keeps eviction/recall inside CUDA graphs and uses **native-sparse-attention indexer predictability** for lossless intra-query and inter-query prefetching.
- Novelty: High collectively. Strata's transfer-layout-plus-scheduler co-design generalizes across GPU/CPU/SSD stacks; DirectKV is the first NVLink-C2C-native KV offloader with a fused-kernel path; ECHO is the first "graph-native" KV cache manager purpose-built for NSA/DSA-family models.
- Impact: High. Strata is directly applicable to any tiered long-context stack; DirectKV lands on GH200/GB200, which have become the standard long-context deployment target; ECHO maps onto DeepSeek-V3.2/V4-style sparse serving.
- Runtime evaluation: Yes for Strata (throughput/TTFT vs. baseline hierarchical caches on production-like traces) and DirectKV (headline GH200 numbers with baselines). Partial for ECHO — throughput/TTFT results reported but specific numbers not confirmed from the OSDI-page snippet.

### 18. Moebius — MoE serving with seamless runtime parallelism switch (SOSP '26 / arXiv:2606.26607; June 26, 2026)

- References: [Moebius — arXiv:2606.26607](https://arxiv.org/abs/2606.26607) · [SOSP '26 accepted papers list](https://sigops.org/s/conferences/sosp/2026/accepted.html) · [SOSP '26 papers & preprints (curated tracker)](https://pchaigno.github.io/academic/2026/08/03/sosp-2026-papers.html).
- Summary: Alibaba + HKUST. **Reshards a single copy of MoE expert weights and KV cache at fixed addresses** using fused GPU-to-GPU transfer kernels, allowing near-free switching between parallelism strategies on the fly. Treats KV/weights as resident state that morphs in place, not a per-redeployment object. On 8×H200 serving Qwen3-235B-A22B: **matches best static parallelism; +1.16–1.25× on RL rollouts; switches complete in 215–434 ms with only 2.4% memory overhead**.
- Novelty: High. Runtime parallelism switch as a first-class primitive rather than a redeployment; complements vLLM DCP (entry #8) on the shape-shift side of the same problem.
- Impact: High for RL-rollout providers and mixed decode/prefill workloads with shifting concurrency.
- Runtime evaluation: Yes — production-shape benchmark with switch-time and memory-overhead numbers.

### 19. Cortex — semantic-aware knowledge cache for LLM agents (NSDI '26)

- References: [Cortex — NSDI '26 presentation page](https://www.usenix.org/conference/nsdi26/presentation/ruan-cortex) · [NSDI '26 Spring Accepted Papers](https://www.usenix.org/conference/nsdi26/spring-accepted-papers).
- Summary: NUS. **Cross-region agent-side knowledge cache** built around a **Semantic Element abstraction** and a two-stage **Seri retrieval index** (vector similarity + LLM judger). Adds semantic hit definition, cost-aware eviction, and proactive prefetching. Reports **up to 3.6× throughput at >85% hit rate, negligible accuracy loss** vs. non-cached baseline on search workloads.
- Novelty: High. Semantic cache hit *semantics* for agent knowledge access, not just prompt/prefix reuse — a distinct axis from all vLLM/SGLang-style prefix caching.
- Impact: High for retrieval-heavy multi-region agent deployments. Aligns with the "internet for the KV cache" vision (entry #24) on the cross-region side, but with a concrete system.
- Runtime evaluation: Yes — throughput and hit-rate on search workloads with baseline named. arXiv preprint (2509.17360) predates the window; the NSDI '26 acceptance is in-window.

### 20. Apple ICML 2026 — Learning to Evict from KV cache + EpiCache (July 6 → September 2026)

- References: [Apple — Learning to Evict from Key-Value Cache (ICML 2026, July 6–11)](https://machinelearning.apple.com/research/evict) · [ICML poster page](https://icml.cc/virtual/2026/poster/66783) · [Apple — EpiCache (arXiv:2509.17396, September)](https://machinelearning.apple.com/research/epicache).
- Summary: Two Apple papers land in-window. **KVP** (ICML 2026) frames KV eviction as an **RL ranking problem**: lightweight per-head agents trained on pre-computed traces predict which tokens will be useful for future decoding, using only K/V vectors, no model modification. Learned, **budget-agnostic** ranking (a single policy serves any budget). **EpiCache** (September) is a training-free KV cache framework for long conversational QA under fixed memory: **block-wise prefill bounds peak memory, episode clustering assigns per-episode KV eviction, per-layer budgets set by measured eviction sensitivity**. Reports **up to 40% accuracy gain over baselines; near-full accuracy at 4–6× compression; 2.4× latency reduction and 3.5× memory reduction**.
- Novelty: High. KVP is the first eviction policy trained with a holistic reward across all cache budgets; EpiCache is the first to **bound peak memory** (not just post-processing size) and preserve multi-episode context — solving the query-dependent-eviction failure mode.
- Impact: High for on-device Apple Silicon inference and for any memory-constrained serving path (agents, long chats).
- Runtime evaluation: Partial for KVP (fixed-budget accuracy on RULER-128K and OASST2-4k; latency deltas not quantified). Yes for EpiCache (latency + memory ratios with baseline named).

### 21. HotInfra '26 — Memory-centric KV cache servers with PIM + CXL (June 28, 2026)

- Reference: [HotInfra '26 — Reimagining LLM Inference Infrastructure with Memory-Centric KV Cache Servers](https://hotinfra.org/2026/papers/hotinfra26-final59.pdf) (Raleigh, NC).
- Summary: Architecture pairing a CPU with CXL switches and **23× 64GB PIM-DIMMs** to build a memory-centric KV cache server as an alternative to a GPU-cluster KV store. For **32K-token generation on DeepSeek-R1-671B**: **2.4× throughput** (1607 vs. 679 tok/s), **20.6× lower capex, 39.7× lower cost per M-tokens** vs. a 19×H100 cluster.
- Novelty: High. PIM + CXL for KV cache serving positioned as directly competing with a small GPU cluster on cost-per-M-tokens — a template for near-memory-compute deployments.
- Impact: Speculative but pointed. If PIM DIMMs land in the density/price band claimed here, this reshapes the "should KV live on GPU or beside it" question entirely.
- Runtime evaluation: Yes — throughput, capex, and cost-per-M-tokens on a realistic 671B model with baseline named.

### 22. SAC — CXL-based disaggregated KV store for sparse-attention LLMs ([arXiv:2606.19746](https://arxiv.org/abs/2606.19746); June 18, 2026)

- Reference: [SAC — arXiv:2606.19746](https://arxiv.org/abs/2606.19746).
- Summary: CXL-based **disaggregated KV store that fetches only top-k KV entries on demand** for sparse-attention models, rather than shipping full prefixes over RDMA. Reports on **DeepSeek-V3.2 on SGLang: 2.1× throughput, 9.7× lower TTFT, 1.8× lower TBT** vs. RDMA baseline.
- Novelty: High. First CXL-native disaggregated KV cache tuned for the sparse-attention access pattern — the counterpart to ECHO (entry #17) on the disaggregated side.
- Impact: High for DeepSeek-V3.2/V4 class deployments where full-prefix transport is the wrong shape entirely.
- Runtime evaluation: Yes — SGLang throughput, TTFT, TBT with RDMA baseline named.

### 23. HiSparse — hierarchical KV cache for sparse-attention decoding ([arXiv:2608.07009](https://arxiv.org/abs/2608.07009); August 7, 2026)

- Reference: [HiSparse — arXiv:2608.07009](https://arxiv.org/abs/2608.07009). Upstream: merged into SGLang.
- Summary: LMSYS/SGLang collaboration. **Exact, indexer-agnostic hierarchical KV cache**: keeps full history in host memory with a fixed small GPU cache; a **fused CUDA kernel** handles hit detection, LRU replacement, and host→device fetch per layer. Reports **up to 4.7× peak generation throughput on long-context workloads** across DSA/NSA/Quest families on H200/B200/GH200; comparable per-token latency; reduced TTFT under load.
- Novelty: Medium-high. Exact (lossless) tiered KV cache for top-k sparse attention, upstreamed into SGLang — resolves the pre-window HiSparse/HiCache accuracy regression noted in the June 07 report.
- Impact: High. Direct SGLang production path.
- Runtime evaluation: Yes — throughput/TTFT with multi-hardware coverage.

### 24. "An Internet for the KV Cache" position paper + Photonic-CXL memory appliance (Aug 2 / July 29, 2026)

- References: [An Internet for the KV Cache — arXiv:2608.01526](https://arxiv.org/abs/2608.01526) · [A Photonic-CXL Memory Appliance for Scalable KV Cache Management — arXiv:2607.27187](https://arxiv.org/abs/2607.27187) (Marvell Photonic Fabric team).
- Summary: The **Internet for the KV Cache** vision paper argues KV cache should be managed as an inter-datacenter content-distribution system, with the network as an active layer whose latency/pricing shapes inference SLOs — the same frame Tensormesh/LMCache (prior-week entry) monetized. The **Photonic-CXL** appliance is a concrete hardware proposal for one tier of that vision: replace electrical CXL switches with a passive fiber shuffle for a **32 TB shared memory across 16 hosts** via a switch-free full-crossbar topology; emulation shows **>50% latency reduction vs. electrical CXL pools**.
- Novelty: Medium as a vision paper (formalizes something the field has been saying); high for the Photonic-CXL substrate — passive optical shuffle at CXL scale is a legitimately new proposal.
- Impact: Agenda-setting for the vision; long-horizon for Photonic Fabric silicon.
- Runtime evaluation: No for the vision paper (position). Partial for Photonic-CXL (emulation numbers, no end-to-end serving results).

### 25. SwiftCache — cross-model KV donation over NVLink ([arXiv:2606.16135](https://arxiv.org/abs/2606.16135); June 16, 2026)

- Reference: [SwiftCache — arXiv:2606.16135](https://arxiv.org/abs/2606.16135).
- Summary: Lets **low-KV-demand models donate idle GPU memory to high-demand models**, sharing KV cache across models over NVLink; further keeps **only the active layer's KV in local GPU memory**. Reports **up to 69% P99 TTFT reduction; up to 3.98× max context length** vs. SOTA baselines.
- Novelty: High. Cross-model KV donation as a co-located multi-model scheduling primitive — a new axis alongside prefix reuse and eviction.
- Impact: High for shared multi-tenant multi-model serving, where multiple models co-exist and KV headroom varies dynamically.
- Runtime evaluation: Yes — P99 TTFT and max-context ratios with baseline named.

### 26. HyMCache — KV cache for CXL-hybrid memory (SK hynix / VT; [arXiv:2607.18141](https://arxiv.org/abs/2607.18141); July 20, 2026)

- Reference: [HyMCache — arXiv:2607.18141](https://arxiv.org/abs/2607.18141). Affiliation: SK hynix America + Virginia Tech.
- Summary: Targets **CXL-HM** (small in-device DRAM + large SSD-backed capacity behind CXL). Uses **request-level prefix prefetching and opportunistic write buffering** to stage latency-critical reads in device DRAM. Reports **3.0× (single-node) and 1.45× (P/D-disaggregated) over local LMCache; ~30% below 1 TB distributed-DRAM Mooncake at 16× less DRAM**.
- Novelty: High. First KV cache stack specifically tuned for CXL-HM's asymmetric DRAM+SSD tier, and the "16× less DRAM within 30% of Mooncake" datapoint is exactly the price/perf lever CXL-HM was designed for.
- Impact: High as CXL-HM SSDs enter production.
- Runtime evaluation: Yes — LMCache and Mooncake baselines named across single-node and P/D configurations.

### 27. PEEK — predictive queue-informed KV cache management ([arXiv:2607.02525](https://arxiv.org/abs/2607.02525); July 2, 2026)

- Reference: [PEEK — arXiv:2607.02525](https://arxiv.org/abs/2607.02525). Code: [github.com/xiexbing/peek](https://github.com/xiexbing/peek).
- Summary: Uses the **pending-request queue as a structured workload signal**. Maintains an incremental radix tree over the queue, matches it against the engine's prefix cache, admits cluster "pioneers" first, and **protects blocks ancestral to queued demand from eviction**. Multi-lane stride scheduler bounds starvation. Reports **up to 3.0× / 2.6× cache-hit, 7.9× / 7.1× TTFT, 6.7× / 5.5× E2E** on 5 workloads / 4×H100 (SGLang / vLLM).
- Novelty: High. Queue as first-class signal for both scheduling *and* eviction — most eviction work is queue-agnostic. Pairs conceptually with llm-d's flow control (entry #10) on the "cache pressure is a first-class scheduling signal" thesis.
- Impact: High — thin monkey-patch integration for SGLang and vLLM v1.
- Runtime evaluation: Yes — hit-rate, TTFT, E2E ratios across five workloads and two engines.

### 28. Unified KV Pooling + OasisKV — SPDK/lookahead-driven KV storage ([arXiv:2606.14779](https://arxiv.org/abs/2606.14779) / [arXiv:2608.08097](https://arxiv.org/abs/2608.08097); June 10 & August 8, 2026)

- References: [Unified KV Pooling — arXiv:2606.14779](https://arxiv.org/abs/2606.14779) (Korea University, KT Corporation) · [OasisKV — arXiv:2608.08097](https://arxiv.org/abs/2608.08097).
- Summary: **Unified KV Pooling** aggregates host-DRAM modules and SSDs into a single logical KV pool striped by bandwidth and introduces **KV-passthrough that bypasses the kernel filesystem via SPDK** for SSD-resident KV; up to **4.1× TTFT improvement**; observed **84% of SSD KV read time in the kernel FS** in the baseline. **OasisKV** uses **speculative-decoding lookahead tokens as a KV prefetch oracle** — predict which entries the next few decode steps need, prefetch them from tiered memory into HBM. Within **0.7pt of full-attention accuracy at 2048-token KV budget; 1.69× throughput vs. dense vLLM at 0.1pt loss; up to 2.1× on multi-GPU long-context serving**.
- Novelty: Unified KV Pooling — high on the systems side (FS-bypass is exactly the right frame for SSD-KV, and 84% of read time in FS is a killer diagnostic); OasisKV — high (speculative decoding as an *orthogonal* signal for prefetch is fresh and directly runnable). Together they cover the SSD-KV design space from two ends: throughput plumbing and prefetch policy.
- Impact: High for SSD-backed KV deployments (which enter production as the storage-vendor products in Section A do). OasisKV converges with Lightbits Inferra (entry #7) on the "prefetch is the right primitive" thesis.
- Runtime evaluation: Yes for both — TTFT ratios (Unified KV Pooling) and throughput-at-accuracy-loss (OasisKV) with named baselines.

### 29. Semantic Cache Distillation + DistillCache — compression and RL eviction ([arXiv:2606.07684](https://arxiv.org/abs/2606.07684) / [arXiv:2608.08878](https://arxiv.org/abs/2608.08878); June 9 & Aug 9, 2026)

- References: [Semantic Cache Distillation — arXiv:2606.07684](https://arxiv.org/abs/2606.07684) · [DistillCache — arXiv:2608.08878](https://arxiv.org/abs/2608.08878).
- Summary: **Semantic Cache Distillation** replaces raw cross-node KV transfer with **compact semantic codes**: "Reuse" reconstructs most layers from low-rank subspaces; "Patch" predicts normalized inputs at sparse transition layers to truncate error propagation; **up to 2.65× TTFT** over oracle consumer prefill on the quality/latency Pareto frontier. **DistillCache** trains a small policy network (attention statistics, value norms, entropy, position) with **REINFORCE using per-step KL-divergence reward against the full-cache output distribution**; on Mistral-7B-Instruct-v0.3 / LongBench, retains **94.2% of full-cache accuracy at 25% cache budget**.
- Novelty: Both medium-high. Semantic Cache Distillation reformulates cross-node KV transfer as compressed semantic-state transport (not just quantization); DistillCache is one of the cleanest explicit KL-reward RL policies for eviction.
- Impact: Semantic Cache Distillation matters for cross-region KV migration (aligns with Cortex and the "Internet for the KV Cache" thesis). DistillCache matters as a drop-in eviction policy for memory-constrained decode.
- Runtime evaluation: Yes for both — TTFT/quality Pareto (Semantic) and accuracy at fixed budget (DistillCache) with baselines named.

### 30. XTRA + KVServe — coherence/DBMS unification and network-aware KV compression (SOSP '26 / SIGCOMM '26)

- References: [XTRA — SOSP '26 accepted papers list](https://sigops.org/s/conferences/sosp/2026/accepted.html) (announced Aug 3, 2026) · [KVServe — SIGCOMM '26 proceedings entry](https://dl.acm.org/doi/proceedings/10.1145/3789240).
- Summary: **XTRA** (HUST) co-designs cache-coherence hardware and DBMS concurrency control on **CXL memory pods**, unifying the two consistency mechanisms — a legitimately new cross-layer merge on emerging CXL-Pod fabrics. **KVServe** (SIGCOMM '26, Sept 8–11) treats KV transfer as an explicit **network+storage workload for disaggregated prefill/decode**, builds an offline Pareto set over a modular compression space, and selects a compression profile online per workload/bandwidth/latency/quality constraint.
- Novelty: XTRA — medium/high (cross-layer merge on new fabric); KVServe — high (service-level compression selection over KV compression Pareto sets rather than a fixed policy).
- Impact: XTRA is future-looking (CXL-pod databases). KVServe is directly applicable to any P/D-disaggregated deployment with heterogeneous links.
- Runtime evaluation: XTRA — not confirmed from public snippets. KVServe — yes per public summary (gains against uncompressed and static-compression baselines under changing bandwidth).

---

## Additional context (noted this period, not selected as top entries)

- **More in-window arXiv KV work:**
  - [Leyline (arXiv:2606.01065)](https://arxiv.org/abs/2606.01065) — cache-edit directive channel letting an agent policy actively remove/replace cached spans without re-prefill; edge of window.
  - [Fail-Closed Lowering of Resident KV Claims (arXiv:2606.01387)](https://arxiv.org/abs/2606.01387) — conformance/contract analysis of KV primitives in TRT-LLM, SGLang/HiCache, and Dynamo; also mentioned in the prior report as borderline.
  - [NetKV (arXiv:2606.03910)](https://arxiv.org/abs/2606.03910) — network-aware decode-instance selection for disaggregated inference; up to 21.2% mean-TTFT reduction on a 64-GPU fat-tree simulator (simulation-only).
  - [Recency/Frequency Adaptive KV Caching (arXiv:2606.21238)](https://arxiv.org/abs/2606.21238) — ARC ported to vLLM; +10.8% hit-rate, −12.6% TTFT on synthetic doc-QA.
  - [Spatial Prefix Caching for Wireless Edge LLM Inference (arXiv:2608.01126)](https://arxiv.org/abs/2608.01126) — stochastic-geometry + queueing analytic framework; no system.
  - [Tutti (arXiv:2605.03375)](https://arxiv.org/abs/2605.03375) — GPU-centric SSD KV object store (arXiv identifier is May 2026 — flagged as slightly before window; noted because a v2 update landed in-window and it directly complements Unified KV Pooling): 78.3% lower TTFT under SLO, 2× achievable request rate, ~27% lower serving cost vs. SOTA GDS SSD baseline.
- **Google Research — Sequential Attention** ([blog, Aug 21, 2026](https://research.google/blog/sequential-attention-making-ai-models-leaner-and-faster-without-sacrificing-accuracy/)) — matrix block sparsification for attention, targeted at Blackwell block-sparse formats; runtime numbers not visible in the blog summary.
- **Amazon Science — ICR + Efficient KV-Caching (EACL 2026 / GRPO fine-tuning)** ([GitHub](https://github.com/amazon-science/icr-kv-caching-long-context-llms); [coverage, Aug 31](https://cryptobriefing.com/amazon-kv-cache-policy-model-training/)) — argues that KV-cache eviction/compression policy choice at inference should feed back into training via GRPO RL fine-tuning. Cache-aware training as a first-class pipeline stage.
- **vLLM v0.28.0 release notes (Aug 26, 2026)** and Kimi K3 preview (July 22) also introduced the **KDA-aware prefix cache** (vLLM decouples the physical KDA state-block size from prefix-match granularity so partial prefix hits become useful without storing recurrent state at every attention block). This is the concrete engine-side landing of the Kimi K3 KDA mechanism in entry #11.
- **Red Hat AI Inference 3.5** ([Red Hat Developer, Aug 27](https://developers.redhat.com/articles/2026/08/27/llm-d-flow-control-priority-queuing-for-shared-gpu-inference)) — GA channel for the llm-d flow control landing above; the "cache pressure as scheduling signal" pattern lands in a supported distribution.
- **Modal — Auto Endpoints (June 23, 2026)** ([blog](https://modal.com/blog/introducing-auto-endpoints)) — one-command endpoints; not primarily a caching feature, but Modal's stack behind it exercises prefix cache reuse and warm-container behavior.
- **RocksDB 11.0 (June 20, 2026)** ([releases](https://github.com/facebook/rocksdb/releases)) — `CompactionOptionsFIFO::max_data_files_size` and `use_kv_ratio_compaction` for FIFO compaction with integrated BlobDB and large values; drops `format_version < 2` (new default 7). Aimed at TTL/size-bounded workloads (log/metrics/telemetry caches).
- **Additional conference venue accepted papers / new in-window items:**
  - [SIGMOD '26 "Analysis and Evaluation of Using Microsecond-Latency Memory for In-Memory Indices and Caches in SSD-Based Key-Value Stores"](https://dl.acm.org/doi/10.1145/3769759) — Kioxia + Fixstars; models prefetch × IO interaction; near-DRAM throughput up to ~5 μs latency. arXiv preprint (2510.12280) predates window; SIGMOD '26 publication in-window.
  - [VLDB '26 program](https://vldb.org/2026/program.html) — checked; nothing net-new on KV cache in the window not already tracked.
  - [FAST '26 Spring accepted papers](https://www.usenix.org/conference/fast26/spring-accepted-papers) — covered by the prior report (SolidAttention, MOST, Seneca).
  - [SIGCOMM '26 broader program summary (curated tracker)](https://www.bohrium.com/en/blog/sigcomm-2026-accepted-papers/).
  - HotStorage '26 accepted-papers list not yet publicly indexed as of Sept 13; HotStorage runs co-located with SOSP '26 in Prague Sept 28–29 (out of window). HotOS did not run this cycle (odd years only); HotInfra '26 covered above.
- **Curated trackers used:** [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/treeai-lab/awesome-kv-cache-management) · [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) · [AmberLJC/LLMSys-PaperList](https://github.com/AmberLJC/LLMSys-PaperList/) · [Modular — Three Trends from MLSys 2026](https://www.modular.com/blog/three-trends-from-mlsys-2026).
- **Explicit negatives this period:**
  - **CacheLib blog (cachelib.org/blog)** — no new posts after the April 2026 relaunch; the GitHub release cadence remains at the pre-window `v2026.05.25.00` tag.
  - **MinIO** — MemKV announcement was 2026-05-12 (pre-window); no substantive new caching post from MinIO in-window.
  - **AWS Storage Blog, Azure Storage Blog, Google Cloud Storage Blog** — no in-window S3/EFS/FSx/Blob/GCS caching-product posts surfaced. (Google's "Cloud Storage Rapid" naming was April 2026 at Next; MSFT/AWS caching posts in-window are third-party tutorials, not vendor announcements.)
  - **Snowflake Engineering, Databricks Engineering** — no new predictive-I/O or disk-cache feature post surfaced in-window; the Databricks OSS prompt-caching post is May 22, 2026 (pre-window).
  - **Ceph** — only Tentacle patch releases in-window (v20.2.2 June, v20.2.3 August; v19.2.4 Squid June 1). Content is BlueFS/WAL fixes; cache tiering remains deprecated since Reef.
  - **LMCache blog** — no confirmed post dated June 8 – Sept 13, 2026 (latest confirmed posts are April 2026 SageMaker HyperPod and MoE-architecture 10×). LMCache remains integrated in this window's Dynamo, CoreWeave, llm-d, and WEKA stories.
  - **TensorRT-LLM developer.nvidia.com** — no in-window KV-cache-specific blog beyond the NVFP4 KV cache post covered in entry #13; TRT-LLM release cadence continued but headline changes were not KV-cache-primary.
  - **NVIDIA Dynamo, Fireworks, Together AI, KServe, CoreWeave, RunPod, Replicate** — no cache-specific in-window blog confirmed. Fireworks closed a $1.5B Series D on July 16 (business); Together closed an IBM partnership Aug 11 (business); neither is a cache post.
  - **Frontier labs with no in-window cache-primary item:** Meta AI/FAIR, xAI, Mistral, Cohere, ByteDance Seed, Baidu Research, 01.AI, Microsoft Research (all confirmed by lab-blog scans; noted here to close the "did you check?" loop).

---

## Cross-cutting observations (this period)

- **Hybrid / heterogeneous per-layer attention is the frontier default.** DeepSeek V4's CSA/HCA interleaving, GLM-5.2's IndexShare, GLM-5.3-Flash's sparse+linear, Kimi K3's KDA + Gated-MLA — four independent frontier labs converged on **per-layer heterogeneous attention with per-layer heterogeneous KV state**. Serving engines are actively reshaping around it: vLLM's KDA prefix cache (Kimi K3 preview), Hybrid HiSparse Offloading for GLM 5.3, DirectKV's kernel fusion for NVLink-C2C, and ECHO's graph-native NSA cache all embed the assumption. The homogeneous PagedAttention era is over.
- **The KV cache tier now has a benchmark.** MLPerf Storage v3.0 (Sept 1) is the single most consequential storage-vendor event of the year: every vendor covered in Section A entries #2–#7 will submit numbers, and buyers will finally have a common yardstick for the WEKA-vs-VAST-vs-Pure-vs-DDN-vs-Lightbits-vs-MinIO question. Track the Q4 submission wave.
- **Cache-pressure-aware scheduling is landing as a first-class primitive.** llm-d's flow control (Aug 27), llm-d's P2P pull (Aug 15), and PEEK (July 2) all encode either cache pressure or queue-ancestral demand as first-class scheduling signals — a pattern that has been implicit in cache-affinity routing but never articulated as a component before. Expect this to be a standard control-plane API by end of year.
- **KV cache as priced product surface, formalized on both sides.** OpenAI's explicit `prompt_cache_breakpoint` with the 1.25× write premium (July 9) and Qwen 3.8-Max's cached-input tier at $0.25/M vs. $2/M standard (Aug 3) both make KV cache economics a first-class API commitment. Combined with Tensormesh's "durable, mobile, model-version-spanning object" framing (prior report entry #7), the mental model of the year has shifted from "ephemeral GPU buffer" to "billed, addressable, cross-request data".
- **Prefetch is the new hit rate.** Lightbits Inferra's "sublinear attention prefetch," OasisKV's speculative-lookahead prefetch, ECHO's indexer-driven prefetch, and PEEK's queue-informed pre-population all point the same direction: **evict-on-hit is being replaced by predict-then-preload**. Once the scheduler knows what the next few decode steps need, HBM residence becomes a scheduling decision, not a demand-driven fault.
- **The vLLM Tiered Offloading spec ends the connector-explosion phase.** Every storage vendor in Section A (Pure, WEKA, VAST, DDN, Lightbits, IBM, MinIO, plus Tencent Mooncake) previously shipped their own connector. `TieringOffloadingSpec` (Sept 10) is the first upstream in-tree contract for the shape; expect Q4 to see every vendor's connector rebased on it, and by MLSys '27 for the spec to be as unremarkable as PagedAttention is today.
- **"Internet for the KV Cache" moves from slogan to substrate.** The vision paper (Aug 2), Cortex (NSDI '26), Photonic-CXL (July 29), Tencent FlexKV × Mooncake Store (July 24), and llm-d P2P pull (Aug 15) collectively fill in the layers — semantics, transport, hardware, control plane. The Tensormesh Series A framing from the prior report is now recognizable as one of many contributors to a converging architecture rather than a lone bet.

## References

### Benchmarks and standards
- [MLCommons — MLPerf Storage v3.0 Results (Sept 1, 2026)](https://mlcommons.org/2026/09/mlperf-storage-v3-0-results/) · [Blocks & Files coverage](https://www.blocksandfiles.com/ai-ml/2026/09/01/mlperf-storage-benchmark-updated-for-modern-ai/5293617)

### Storage-vendor KV-cache products
- [Everpure — Pure KVA 1.0 Solution (July 6, 2026)](https://blog.everpuredata.com/perspectives/pure-kva-1-solution/) · [Pure Storage — 20× Faster Inference: First KV Cache for S3 and NFS](https://blog.purestorage.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/) · [Everpure — Enterprise KV Cache Visibility (July 7)](https://blog.everpuredata.com/perspectives/enterprise-kv-cache-visibility/)
- [HPCwire — WEKA NeuralMesh 6 + WEKApod (July 22)](https://www.hpcwire.com/2026/07/22/weka-launches-neuralmesh-6-and-wekapod-as-ai-inference-pushes-infrastructure-limits/) · [WEKA — Augmented Memory Grid product page](https://www.weka.io/product/augmented-memory-grid/)
- [VAST Data — Beyond HBM Limits: VAST × AMD (July 23)](https://www.vastdata.com/blog/beyond-hbm-limits-accelerating-inference-with-vast-amd) · [HPCwire — VAST Data + AMD collaboration (July 24)](https://www.hpcwire.com/off-the-wire/vast-data-expands-collaboration-with-amd-to-advance-ai-infrastructure-for-the-inference-era/) · [VAST Data × Lablup — KV cache offload benchmark (June 24)](https://www.vastdata.com/blog/vastdata-lablup-kvcache-offload-benchmark)
- [HPCwire — DDN AI400X3M + Distributed KV Cache (June 24)](https://www.hpcwire.com/2026/06/24/ddn-preps-for-ai-wave-with-speedy-new-appliance-kv-cache-solution/) · [StorageReview — DDN at ISC 2026](https://www.storagereview.com/news/ddn-launches-ai400x3m-and-dynamo-integrated-kv-cache-acceleration-at-isc-2026)
- [IBM Redbook — Context Without Limits (June 5)](https://www.redbooks.ibm.com/docs/MD260021/MD260021.html) · [Blocks & Files coverage (June 9)](https://www.blocksandfiles.com/file/2026/06/09/big-blues-redbook-on-storage-scale-kv-cache-management/5252866)
- [Blocks & Files — Lightbits Inferra (Sept 9)](https://www.blocksandfiles.com/ai-ml/2026/09/09/inferra-is-lightbits-inferencing-memory-wall-buster/5295282) · [AIwire — Lightbits Inferra (Sept 9)](https://www.hpcwire.com/aiwire/2026/09/09/lightbits-inferra-targets-kv-cache-bottlenecks-in-long-context-ai/) · [Lightbits Inferra product page](https://www.lightbitslabs.com/inferra-by-lightbits-storage-for-kvcache/)

### Inference engines and control planes
- [vLLM — Decode Context Parallelism (Aug 7)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) · [vLLM v0.28.0 release (Aug 26)](https://github.com/vllm-project/vllm/releases/tag/v0.28.0) · [vLLM — Tiered KV Cache Offloading (Sept 10)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) · [Tiered offload API docs](https://docs.vllm.ai/en/latest/api/vllm/v1/kv_offload/tiering/) · [vLLM — Hybrid HiSparse Offloading for GLM 5.3 (Sept 8)](https://vllm.ai/blog/2026-09-08-glm53-part1-hybrid-sparse-offloading) · [vLLM — Kimi K3 preview (July 22)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview) · [vLLM — Kimi K3 day-0 support (July 27)](https://vllm.ai/blog/2026-07-27-k3)
- [SGLang v0.5.16 release (July 25)](https://github.com/sgl-project/sglang/releases/tag/v0.5.16) · [FlexKV in NVIDIA Dynamo integration docs](https://docs.nvidia.com/dynamo/v1.2.1/integrations/kv-cache-integrations/flex-kv) · [Tencent AI News FlexKV thread (July 24)](https://x.com/TencentAI_News/status/2085701688502149568)
- [llm-d v0.9 — Hardened for Scale (Aug 13)](https://llm-d.ai/blog/llm-d-v0.9-hardened-for-scale) · [llm-d — Pull, Don't Recompute (Aug 15)](https://llm-d.ai/blog/p2p-kv-cache-sharing-llm-d) · [Red Hat Developer — llm-d flow control (Aug 27)](https://developers.redhat.com/articles/2026/08/27/llm-d-flow-control-priority-queuing-for-shared-gpu-inference) · [Red Hat Developer — llm-d on Amazon EKS (Aug 13)](https://developers.redhat.com/articles/2026/08/13/how-llm-d-routes-model-inference-traffic-amazon-eks) · [Red Hat Developer — Trace Kubernetes resources for llm-d (Aug 5)](https://developers.redhat.com/articles/2026/08/05/trace-kubernetes-resources-llm-d-model-serving) · [Red Hat Developer — Intelligent inference scheduling with llm-d (June 11)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai)
- [NVIDIA Developer — Optimizing Inference with NVFP4 KV Cache](https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/)
- [Anyscale — Ray + vLLM P/D disaggregation on AMD MI325X (June 15)](https://www.anyscale.com/blog/ray-vllm-prefill-decode-disaggregation-amd-mi325x-67-percent-savings) · [Modal — Introducing Auto Endpoints (June 23)](https://modal.com/blog/introducing-auto-endpoints)

### Frontier model releases with new KV/attention mechanisms
- [DeepSeek-V4 tech report (arXiv:2606.19348)](https://arxiv.org/abs/2606.19348)
- [Sebastian Raschka — GLM-5.2 IndexShare deep dive (June 13)](https://sebastianraschka.com/blog/2026/glm-5-2-indexshare.html) · [MindStudio — GLM-5.2 architecture deep dive](https://www.mindstudio.ai/blog/glm-5-2-architecture-index-share-sparse-attention)
- [IBL.ai — GLM-5.3-Flash hybrid attention (Aug 26)](https://ibl.ai/blog/glm-53-flash-hybrid-attention-kv-cache-self-hosting)
- [OpenAI — GPT-5.6 launch page (July 9)](https://openai.com/index/gpt-5-6/) · [AWS — Explicit prompt caching for GPT-5.6 on Bedrock (July 30)](https://aws.amazon.com/blogs/machine-learning/introducing-explicit-prompt-caching-for-openai-gpt-5-6-models-on-amazon-bedrock/)
- [Yotta Labs — Qwen 3.8-Max release specs](https://www.yottalabs.ai/post/qwen-3-8-max-release-date-specs-how-to-access-2026) · [OpenRouter — Qwen 3.8-Max-0902](https://openrouter.ai/qwen/qwen3.8-max-0902)
- [Engadget — Anthropic Claude memory unification (Aug 25)](https://www.engadget.com/2243753/claude-memory-now-works-across-both-chats-and-cowork-sessions/) · [TechCrunch coverage](https://techcrunch.com/2026/08/25/claude-cowork-finally-remembers-what-you-told-the-app-in-chat/)
- [Google Research — Sequential Attention (Aug 21)](https://research.google/blog/sequential-attention-making-ai-models-leaner-and-faster-without-sacrificing-accuracy/)
- [Amazon Science ICR-KV-Caching (GitHub)](https://github.com/amazon-science/icr-kv-caching-long-context-llms) · [Cryptobriefing coverage (Aug 31)](https://cryptobriefing.com/amazon-kv-cache-policy-model-training/)

### Frontier-lab research: Apple
- [Apple — Learning to Evict from KV Cache (ICML 2026)](https://machinelearning.apple.com/research/evict) · [ICML poster page](https://icml.cc/virtual/2026/poster/66783)
- [Apple — EpiCache (arXiv:2509.17396)](https://machinelearning.apple.com/research/epicache)

### Conference papers
- [OSDI '26 technical sessions](https://www.usenix.org/conference/osdi26/technical-sessions) · [OSDI '26 contents PDF](https://www.usenix.org/sites/default/files/osdi26-contents.pdf) · [OSDI '26 DirectKV / "No Buffer, No Bottleneck"](https://www.usenix.org/conference/osdi26/presentation/luo) · [Strata (arXiv:2508.18572)](https://arxiv.org/abs/2508.18572) · [ETH Zurich Systems Group OSDI '26 note](https://systems.ethz.ch/news-and-events/news/2026/03/two-papers-accepted-at-osdi26.html)
- [SOSP '26 accepted papers list](https://sigops.org/s/conferences/sosp/2026/accepted.html) · [SOSP '26 papers & preprints (pchaigno tracker)](https://pchaigno.github.io/academic/2026/08/03/sosp-2026-papers.html) · [Moebius (arXiv:2606.26607)](https://arxiv.org/abs/2606.26607)
- [NSDI '26 Spring Accepted Papers](https://www.usenix.org/conference/nsdi26/spring-accepted-papers) · [Cortex NSDI '26 presentation page](https://www.usenix.org/conference/nsdi26/presentation/ruan-cortex)
- [SIGCOMM '26 proceedings](https://dl.acm.org/doi/proceedings/10.1145/3789240) · [SIGCOMM '26 AI-workload summary (Bohrium)](https://www.bohrium.com/en/blog/sigcomm-2026-accepted-papers/)
- [SIGMOD '26 microsecond-latency memory paper](https://dl.acm.org/doi/10.1145/3769759)
- [VLDB '26 program](https://vldb.org/2026/program.html)
- [FAST '26 Spring Accepted Papers](https://www.usenix.org/conference/fast26/spring-accepted-papers)
- [HotInfra '26 — Memory-Centric KV Cache Servers](https://hotinfra.org/2026/papers/hotinfra26-final59.pdf)

### arXiv (in window)
- [SAC (arXiv:2606.19746)](https://arxiv.org/abs/2606.19746) · [HiSparse (arXiv:2608.07009)](https://arxiv.org/abs/2608.07009) · [OasisKV (arXiv:2608.08097)](https://arxiv.org/abs/2608.08097)
- [Unified KV Pooling (arXiv:2606.14779)](https://arxiv.org/abs/2606.14779) · [SwiftCache (arXiv:2606.16135)](https://arxiv.org/abs/2606.16135) · [HyMCache (arXiv:2607.18141)](https://arxiv.org/abs/2607.18141)
- [PEEK (arXiv:2607.02525)](https://arxiv.org/abs/2607.02525)
- [Semantic Cache Distillation (arXiv:2606.07684)](https://arxiv.org/abs/2606.07684) · [DistillCache (arXiv:2608.08878)](https://arxiv.org/abs/2608.08878)
- [Internet for the KV Cache (arXiv:2608.01526)](https://arxiv.org/abs/2608.01526) · [Photonic-CXL memory appliance (arXiv:2607.27187)](https://arxiv.org/abs/2607.27187)
- [Leyline (arXiv:2606.01065)](https://arxiv.org/abs/2606.01065) · [Fail-Closed Lowering of Resident KV Claims (arXiv:2606.01387)](https://arxiv.org/abs/2606.01387) · [NetKV (arXiv:2606.03910)](https://arxiv.org/abs/2606.03910) · [Recency/Frequency Adaptive KV Caching (arXiv:2606.21238)](https://arxiv.org/abs/2606.21238) · [Spatial Prefix Caching for Wireless Edge (arXiv:2608.01126)](https://arxiv.org/abs/2608.01126) · [Tutti (arXiv:2605.03375)](https://arxiv.org/abs/2605.03375)

### Storage-system caching (non-LLM)
- [RocksDB releases](https://github.com/facebook/rocksdb/releases)

### Curated trackers
- [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/treeai-lab/awesome-kv-cache-management) · [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) · [AmberLJC/LLMSys-PaperList](https://github.com/AmberLJC/LLMSys-PaperList/) · [Modular — Three Trends from MLSys 2026](https://www.modular.com/blog/three-trends-from-mlsys-2026)
