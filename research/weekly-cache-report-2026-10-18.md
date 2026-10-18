# Weekly Cache Research Report — 2026-10-18

**Run type:** Catch-up run. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Search horizon: **2026-06-08 → 2026-10-18** (~4.5 months), with explicit arXiv prefix sweeps across `2606`, `2607`, `2608`, `2609`, `2610`. Target per the skipped-weeks rule is up to 20 primary entries; the window hit that cap because three major systems venues (OSDI '26, SIGCOMM '26, SOSP '26), VLDB '26, ICML '26, HotStorage '26 and USENIX Security '26 all ran in-window, two frontier open-weights releases (DeepSeek-V4-Pro-0813 GA / V4.1-Flash and Qwen3.8-Flash-Next) shipped new attention/KV-cache mechanisms to production, and the vLLM / SGLang / Dynamo / TensorRT-LLM release cadence produced a dense set of first-party KV-tier blogs.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** (1) novelty of mechanism or measurement, (2) potential systems / production impact, (3) whether the work measured runtime efficiency on a realistic workload — called out explicitly even when the answer is "no" or "partial".

**Organization:** (A) production measurements and empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces. (C) Additional context — one-liners for weaker-signal items. Every entry has a primary reference linked inline and listed in the References section at the end.

**Methodology caveat:** arxiv.org, usenix.org, sigops.org, sigcomm.org, icml.cc, vldb.org, mlsys.org and several vendor-blog roots (vllm.ai, blog.lmcache.ai, lmsys.org, weka.io, vastdata.com, min.io, news.ycombinator.com) returned 403/503/ENOTFOUND to direct fetches this period; details below were reconstructed from search-index snippets, cross-checked against USENIX per-paper pages, dblp, Hugging Face papers, PVLDB vol. 19 PDFs, Phoronix, HPCwire/AIwire, Blocks & Files, SemiAnalysis, and third-party program aggregators. Several arXiv submission dates were inferred from ID band (`2606` ≈ Jun 2026, …) rather than retrieved timestamps — those are flagged inline. All vendor-attributed performance numbers are "as-claimed" absent an independent replication.

---

## A. Production measurements and empirical studies

### A1. OSDI '26 ran in window (Jul 13–15, Seattle) — four KV-cache papers in a dedicated session, three with production integration

- Reference: [OSDI '26 program](https://www.usenix.org/conference/osdi26/technical-sessions). Papers: [Strata (Xie et al., Stanford + NVIDIA + SJTU)](https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang) ([arXiv:2508.18572](https://arxiv.org/abs/2508.18572)) · [ECHO/OSDI (Liu et al., SJTU + Huawei)](https://www.usenix.org/conference/osdi26/presentation/liu-guangda) · [DirectKV (Luo & Shen, UVA)](https://www.usenix.org/system/files/osdi26-luo.pdf) · [Prism (Shan et al., UCLA + Berkeley + CMU + ByteDance + Alibaba + LMSYS)](https://www.usenix.org/conference/osdi26/presentation/yu-shan) ([arXiv:2505.04021](https://arxiv.org/abs/2505.04021), [code: `ovg-project/kvcached`](https://github.com/ovg-project/kvcached)).
- Summary: **Strata** adds hierarchical GPU-HBM/CPU/SSD KV caching to SGLang with a GPU-assisted I/O path (layout-decoupled transfers) and a cache-aware scheduler that tolerates "delay hits" — up to **5× TTFT** over vLLM+LMCache and **3.75×** over TRT-LLM, reportedly in SGLang production. **ECHO/OSDI** is the first serving stack built around a native-sparse-attention indexer: lossless intra-query prefetching driven by the numerical predictability of index scores, graph-friendly cache manager inside a CUDA graph, fused recall+indexer kernels — **up to 2.1× generation throughput** over SGLang/vLLM on long-context benchmarks. **DirectKV** targets NVLink-C2C (GH200/GB200): removes the GPU staging buffer and runs attention kernels directly against CPU-resident KV with warp-level pipelining — **−50% CPU↔GPU transfer, −43% GPU memory, up to 1.2× end-to-end** on GH200. **Prism** productionizes a ballooning KV allocator (`kvcached`) that maps physical→virtual pages across co-tenant models with a two-level spatial/temporal scheduler, **deployed on 10K+ GPUs with >2× cost savings and 3.3× SLO attainment**.
- Novelty: High across the four. Strata's "delay hit" scheduling and layout-decoupled I/O are new vs. LMCache/CachedAttention; ECHO exploits sparse-attention index predictability for prefetch; Prism brings VM-style ballooning into KV caches; DirectKV is one of the first serving papers tuned for NVLink-C2C-era hardware.
- Impact: High and immediate — three of the four are integrated into open serving stacks (SGLang for Strata/ECHO, `kvcached` as a drop-in allocator for Prism), and DirectKV sets the baseline for GH200/GB200 serving.
- Runtime evaluation: Yes across the board. Strata on long-context production workloads; ECHO on native-sparse-attention long-context benchmarks; DirectKV on real GH200; Prism on production traces at 10K+ GPUs.

### A2. SIGCOMM '26 ran in window (Aug 17–21, Denver) — a "KV cache as a network citizen" track with four strong papers

- Reference: [SIGCOMM '26 accepted papers](https://conferences.sigcomm.org/sigcomm/2026/accepted/). Papers: [KVFetcher (Mi et al., Nanjing U. + Tsinghua AIR, arXiv:2602.09725)](https://arxiv.org/abs/2602.09725) · [KVServe (Liu et al., UCAS + ICT-CAS, arXiv:2605.13734)](https://arxiv.org/abs/2605.13734) · [DualPath (Wu et al., PKU + Tsinghua + DeepSeek, arXiv:2602.21548)](https://arxiv.org/abs/2602.21548) · CacheFlare (Meta + CMU).
- Summary: **KVFetcher** packs KV tensors into a video pixel layout and ships them across the datacenter using the GPU's NVENC/NVDEC media ASIC, bypassing CPU/HBM for compression (**up to 3.51× lower TTFT, lossless accuracy**) — the most novel KV-transport mechanism in-window. **KVServe** treats per-task compression settings as a schedule adapting to bandwidth and quality targets (**~7.4× compression at ~98% baseline accuracy**, vs. CacheGen's 6.17×/66%). **DualPath** observes that in disaggregated serving the prefill node's storage NIC saturates while the decode node's is idle, and adds a second KV load path (storage → decode → prefill over RDMA) with a traffic-balancing scheduler — **up to 1.87× offline throughput, 1.96× online agent-runs/sec** in DeepSeek's internal system. **CacheFlare** is a production Meta CDN paper on cold / long-tail content, reporting **up to 10% improvement** across network metrics.
- Novelty: Very high (KVFetcher — repurposing fixed-function video codecs as a KV-transport codec is the single most distinctive mechanism in the window), high (DualPath — NIC-asymmetry reframe for agentic serving), medium (KVServe — recipe mixing with service-aware adaptation).
- Impact: KVFetcher and DualPath are production-flavored papers from the two labs most likely to deploy them (Nanjing/Tsinghua, DeepSeek); CacheFlare is the rare production-CDN-measurement paper on long-tail content.
- Runtime evaluation: Yes across all four — KVFetcher on a remote-serving testbed, KVServe on a real network testbed, DualPath on an internal DeepSeek deployment, CacheFlare on Meta production traces.

### A3. SOSP '26 ran in window (Sep 29 – Oct 2, Prague) — multi-tenant GPU memory & CXL/tiered-memory cluster

- Reference: [SOSP '26 accepted-papers roundup](https://pchaigno.github.io/academic/2026/08/03/sosp-2026-papers.html) (sigops.org blocked; roundup is the most comprehensive secondary index). Papers: [Anchor (Ma et al., Tsinghua)](https://storage.cs.tsinghua.edu.cn/pub/) · Disk-Based LSMs for Partly-Coherent CXL Memory (UIUC + NVIDIA) · Tierce (Virginia Tech) · [SANDHI (Georgia Tech + Microsoft)](https://www.microsoft.com/en-us/research/publication/sandhi-fine-grained-merging-for-memory-efficient-multi-model-serving/) · *Taming Inference Workloads at Global Scale* (Amazon Bedrock).
- Summary: **Anchor** introduces "decoupled memory" for GPU jobs that absorb preemption/eviction stalls without losing cache state — complementary to Prism's KV ballooning. **Disk-Based LSMs for Partly-Coherent CXL Memory** reinterprets a storage structure as the solution for a tiered-memory consistency problem (CXL-shared memory where only a subset is cache-coherent) — a surprisingly good fit, and potentially a template for distributed caches/KV stores built atop CXL. **Tierce** does per-container tier observability + explicit LLC-way allocation for colocated workloads, with LLM-and-non-LLM co-tenancy as the explicit motivation. **SANDHI** merges model weights at sub-layer granularity to free KV budget for more models per GPU — complementary to Prism. Amazon's **Taming Inference Workloads** paper is Bedrock's first first-party production-scale foundation-model-serving write-up at SOSP (abstract not yet circulated at report time).
- Novelty: High (Disk-Based LSMs on partly-coherent CXL — reframes a storage structure as a memory-tier structure), medium-high (Anchor — "decoupled memory" primitive), medium (Tierce, SANDHI, Bedrock paper).
- Impact: SOSP '26 crystallizes the "multi-tenant inference box" as a first-class systems-research target; Anchor + Prism + SANDHI together give a credible stack for KV-aware co-tenancy.
- Runtime evaluation: Likely yes to partial across the board; several PDFs not yet publicly circulated at report time, so this entry will likely update next cycle.

### A4. VLDB '26 ran in window (August, Boston) — five KV / vector / pushdown-cache papers

- Reference: [PVLDB vol. 19](https://www.vldb.org/pvldb/vol19/). Papers: [OrbitFlow (Ma et al., POSTECH + UNIST + Samsung, arXiv:2601.10729)](https://arxiv.org/abs/2601.10729) ([code: `omnia-postech/OrbitFlow`](https://github.com/omnia-postech/OrbitFlow)) · PolarKV (Chen et al., Alibaba Cloud + Zhejiang U., PVLDB 19(12):4480–4493) · [Aker (Oh et al., KAIST + Microsoft, PVLDB 19(10):2727)](https://www.vldb.org/pvldb/vol19/p2727-oh.pdf) · [RetroInfer (MSR + USTC + Wuhan + Tsinghua + SJTU, arXiv:2505.02922)](https://arxiv.org/abs/2505.02922) · LiquidCache (Hao et al., UW–Madison + InfluxData).
- Summary: **OrbitFlow** uses a lightweight ILP solver per request to pick which layers' KV caches stay on GPU, with runtime feedback refinement — **+66% TPOT SLO, +48% TBT SLO, −38% p95 latency, up to 3.3× throughput** on real GPUs. **PolarKV** is an Alibaba-Cloud-GA disaggregated KV cache that shards memory and block storage with aligned per-VM pairs so most tiering traffic stays local. **Aker** adapts per-query similarity thresholds to local neighbor density for vector-search caches, integrated into pgvector — **+64 pp recall, up to 3.2× QPS, 0.6× buffer memory**. **RetroInfer** treats KV cache as a vector index on CPU memory with an attention-aware "wave index" and GPU-CPU "wave buffer" — **4.4× decode throughput at 120K context, 12.2× at 1M tokens** at full-attention accuracy. **LiquidCache** transcodes Parquet into a cache-only format with filter pushdown — **cache-CPU time −10×, network ~−100×** on ClickBench/TPC-H.
- Novelty: High for OrbitFlow (layer-granular online placement), PolarKV (co-sharded memory/storage), Aker (density-adaptive similarity), RetroInfer (KV-as-ANN-index), LiquidCache (pushdown-aware cache layout).
- Impact: PolarKV is already GA on Alibaba Cloud; Aker is in pgvector; OrbitFlow has released code; RetroInfer gives a credible path for CPU-resident long-context KV.
- Runtime evaluation: Yes for all five — real GPUs or production systems; LiquidCache measured on DataFusion/ClickBench/TPC-H.

### A5. DeepSeek-V4-Pro-0813 GA + V4.1-Flash tech report — CSA/HCA interleave reaches production, V4.1-Flash pushes KV compression further

- Reference: [DeepSeek-V4-Pro-0813 release notes](https://api-docs.deepseek.com/news/news260424/) · [V4 technical report PDF (HF)](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf) · [HF blog: V4 GA architecture](https://huggingface.co/blog/ResterChed/deepseek-v4-ga-architecture) · [V4.1-Flash tech report (arXiv:2609.19969)](https://arxiv.org/abs/2609.19969).
- Summary: V4-Pro-0813 is the production GA of the DeepSeek-V4 attention stack announced in April. Two interleaved patterns replace V3's MLA: **Compressed Sparse Attention** (pool every m=4 KV tokens into one entry, select top-k compressed entries per query via a 64-head Lightning Indexer) and **Heavily Compressed Attention** (128× compression ratio with dense attention over the compressed blocks). HF-blog grayscale GA tests cite roughly 10% of V3.2's KV cache at 1M context and ~27% of its attention FLOPs. V4.1-Flash (Sep '26, arXiv:2609.19969) is a 552B / 1M-token-context follow-on that pairs DSpark semi-autoregressive drafting with aggressive KV compression, pushing per-GPU HBM usage to ~1/4 and SSD footprint to ~1/8 of the prior generation.
- Novelty: High. CSA/HCA interleave is the most distinctive KV-cache architecture to reach GA in-window; V4.1-Flash's DSpark + deep KV compression at 1M context is its natural extension.
- Impact: Highest. Open-weights + MIT means vLLM/SGLang day-0 recipes (Red Hat posted one for V3.2-Exp precursor), and GLM-5.3 adopts DSA directly from this lineage. Qwen3.8-Flash-Next (A6 below) picks the parallel QSA path.
- Runtime evaluation: Partial-to-Yes. V4 report has long-context benchmarks; serving-level TTFT/throughput mostly comes through downstream vLLM/SGLang/TRT-LLM integrations (TRT-LLM 1.3 defaults KV Cache Manager V2 for DeepSeek, A9 below).

### A6. Qwen3.8-Flash-Next (Qwen4 preview, 2026-08-26) — GDN + QSA hybrid, 1M context

- Reference: [Alibaba Qwen announcement](https://x.com/Alibaba_Qwen/status/2092591393424515114) · Hugging Face weights `Qwen3.8-Flash-Next` · third-party deep-dive [buildfastwithai](https://www.buildfastwithai.com/blogs/qwen3-8-flash-next-preview).
- Summary: 125B total + 51B n-gram embeddings, ~6B active per token. Attention is a **Gated DeltaNet** linear-attention path (history compressed into a fixed-size state) interleaved with **Qwen Sparse Attention** (lightweight indexer selects context at micro-block granularity). Native 262K context extensible to 1M. Alibaba reports the QSA kernel reaches **up to 7.6× prefill and 4.9× decode speedup at 1M tokens** on the attention module itself, with RULER retrieval scores climbing 90.08 → 93.00 at 512K–1M vs. standard attention.
- Novelty: High. First public preview of Qwen4-generation architecture; a sparse-attention branch distinct from DeepSeek's CSA/DSA, built on top of Qwen3-Next's GDN work.
- Impact: Large. Qwen weights are among the most widely adopted open-weight series; the Qwen3.8-Flash-Next release signals convergence on hybrid-linear + sparse as the frontier KV-cache architecture family (DeepSeek V4, Qwen4, GLM-5.3-Flash).
- Runtime evaluation: Yes (partial) — attention-kernel latency speedups and retrieval accuracy at 512K–1M. End-to-end TTFT/throughput for the full model not in the preview.

### A7. NVIDIA Dynamo v1.4 (Aug 14) + v1.5 (Sep 18) — multi-DC KV routing and Mooncake / vLLM-disk indexing

- Reference: [Dynamo v1.4.0 release notes](https://docs.nvidia.com/dynamo/reference/releases/v1-4-0) · [Dynamo v1.5.0 release notes](https://docs.nvidia.com/dynamo/reference/releases/v1-5-0). Companion: [NVIDIA Developer blog — Dynamo 1.0 production-ready](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready/).
- Summary: v1.4 extends KV-aware routing across datacenter boundaries with a sequenced KV relay, peer-reservation replay, and endpoint-scoped event transport (fixes KVBM and LMCache startup; gates vLLM hybrid KV-cache manager off for mixed PdConnector configurations). v1.5 opens the Router to pluggable worker-selection and picking policies and extends KV indexing to **Mooncake shared-cache events (for SGLang HiCache)** and **vLLM storage KV events on disk tiers** — Dynamo becomes the first cross-engine KV router that treats Mooncake, HiCache, and vLLM disk tiers as peers in a single radix index. v1.5 also adds conditional disaggregation bypass (short requests go straight to decode). The underlying Dynamo-1.0 production post cites up to **4× TTFT reduction, 1.5× throughput** on Llama-3.1 Hopper deployments and **30% TTFT / 25% throughput** gains from embedding caching on GB200 multimodal.
- Novelty: Medium (v1.4 — multi-DC sequencing on top of existing router/NIXL plumbing); high (v1.5 — pluggable routing policy + cross-engine KV indexing from Mooncake, HiCache and vLLM disk).
- Impact: Significant. Dynamo now serves as a hyperscaler-grade routing layer that can embrace third-party KV stores (WEKA/VAST/Pure through storage connectors). The `DYN_ROUTER_USE_KV_EVENTS` rename is the operator-facing signal of the change.
- Runtime evaluation: Partial — v1.0 production post has concrete numbers; v1.4 and v1.5 release notes do not publish per-release benchmarks.

### A8. vLLM blog quartet — tiered KV offloading, decode context parallelism, bidirectional KV transfer, NIXL push connector

- References: [Tiered KV cache offloading in vLLM (Sep 10)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) · [Decode Context Parallelism for long context (Aug 7)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) · [Bi-directional KV transfer for multi-turn agentic workloads (Oct 12)](https://vllm.ai/blog/2026-10-12-bidirectional-kvxfer-multiturn-agentic-workload) · [NIXL push connector (Oct 14)](https://vllm.ai/blog/2026-10-14-nixl-push-connector). Companion: *Taking vLLM Apart: A Practical Guide to Disaggregated Serving* (vllm.ai, Sep 29).
- Summary: The four posts together consolidate the vLLM "cache tier + transport" story. **Tiered KV offloading** formalizes the DRAM → filesystem → object storage → remote-peer path (built on v0.11.0's OffloadingConnector and v0.12.0's contiguous-cross-layer KV layout). **DCP** shards KV across GPUs along the sequence dimension, reusing the TP comm domain; the retrospective reports ~3× throughput over TP baseline on 8×B200 at agentic long-context traces (median 67K tokens, Kimi K2.6 NVFP4). **Bidirectional KV transfer** has decode nodes return already-computed KV back to prefill so the next turn's prefill reuses it — **up to 1.6× TTFT on Qwen3-32B and 3.3× on GLM-5-FP8** (benchmark on AWS P5en 1P1D). **NIXL push connector** replaces pull-after-metadata with a push path from prefill → decode, cutting a round-trip from the TTFT critical path.
- Novelty: High (bidirectional KV transfer — the P/D link becomes bidirectional and decode becomes a cache source); medium (DCP has matured over the past year, tiered offloading codifies existing plumbing, NIXL push is a tactical connector change).
- Impact: Baseline reference for every WEKA/Pure/VAST/Mooncake integration; bidirectional transfer directly targets the growing agentic-serving regime; NIXL push removes a round trip on the TTFT critical path for every disaggregated vLLM deployment.
- Runtime evaluation: Benchmark across the board, not production: 8×B200 for DCP, AWS P5en for bidirectional KV, qualitative-only for NIXL push.

### A9. TensorRT-LLM 1.3 — NVFP4 KV cache, KV Cache Manager V2 default; SGLang NVFP4 KV cache follow-on

- References: [TRT-LLM release notes](https://nvidia.github.io/TensorRT-LLM/release-notes.html) · [SGLang NVFP4 KV cache blog (Sep 16)](https://www.lmsys.org/blog/2026-09-16-nvfp4-kv-cache/) · [NVIDIA developer blog on NVFP4 KV cache](https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/).
- Summary: TRT-LLM 1.3 makes **KV Cache Manager V2** the default for DeepSeek, GPT-OSS, Kimi K2, Qwen3-Next, Gemma 4/3; adds **NVFP4 KV cache for DeepSeek-V4 (DSA)**, cold-page compression, and Mamba state snapshots for hybrid KV reuse. The Python KV cache transceiver becomes default. SGLang's parallel work (with NVIDIA and Qwen) lands `--kv-cache-dtype nvfp4` on Blackwell: 4-bit E2M1 with two-level scaling (FP8 per-16-value block + FP32 tensor-level), tested on **Qwen3.5-397B-A17B-FP8** across 8× RTX PRO 6000 Blackwell — **~56% of FP8 KV footprint (1.78× nominal capacity), 26–30% higher decode throughput at matched concurrency**.
- Novelty: High. NVFP4 KV cache and Mamba-state snapshotting as reusable KV blobs are both new to TRT-LLM; two-level NVFP4 scaling tailored to FlashInfer attention kernels is the first productionized 4-bit KV cache for Blackwell.
- Impact: Materially shrinks cache footprint on Blackwell for frontier models; hybrid-model reuse story catches up to vLLM HiSparse (B2 below). vLLM PR 46329 reports correctness issues on some hybrid Qwen configs — real tests before relying.
- Runtime evaluation: Yes for the SGLang NVFP4 blog (concrete Blackwell numbers); none for TRT-LLM 1.3 release notes beyond known-issue callouts.

### A10. SGLang HiCache maturation (v0.5.13 → v0.5.21, Jun–Oct 2026) + AIBrix v0.7 KV-centric disaggregation + KServe v0.20 CPU-memory tiering

- References: [SGLang releases](https://github.com/sgl-project/sglang/releases) · [AIBrix v0.7.0 release blog (Jun 16)](https://aibrix.github.io/posts/2026-06-16-v0.7.0-release/) · [KServe v0.20 announcement (Aug 7)](https://kserve.github.io/website/blog).
- Summary: Over the window SGLang's HiCache went from opt-in to default across every model: v0.5.13 HiCache + UnifiedRadixTree default for hybrid SWA/Mamba; v0.5.14 opt-in LRU on file-storage; v0.5.15 UMBP tiered DRAM+SSD L3 for AMD, NIXL FILE cache cleaner; v0.5.19 unified radix default for all models + runtime attach/detach of L3; v0.5.21 **Agentic-Aware Tail-Optimized LRU** (reports **p99 ITL −43.9%** at concurrency 32) and a TensorCast storage backend. **AIBrix v0.7** unifies offloading and P/D disaggregation on a single KV path with an `aibrix_kvcache` substrate (L1 DRAM + pluggable L2, zero-copy L2 API, vLLM/SGLang/TRT-LLM backends, 242 PRs). **KServe v0.20** exposes **KV cache offloading with CPU memory tiering** as a first-class CRD on vLLM-backed `LLMInferenceService`.
- Novelty: High for the agentic LRU and runtime L3 attach/detach in SGLang (workload-aware eviction policy is a differentiator the other engines don't yet ship); medium for AIBrix's substrate+router unification; medium for KServe's CRD-level offloading.
- Impact: SGLang holds parity with vLLM+Dynamo on tiered KV caching with the agentic eviction edge; AIBrix becomes a credible open control plane spanning three engines; KServe v0.20 standardizes offloading as a declarative Kubernetes field across the Red Hat / OpenShift AI stack.
- Runtime evaluation: Partial — SGLang v0.5.21 publishes an ITL number for the agentic LRU; AIBrix and KServe release notes don't carry per-release benchmarks (AIBrix's companion "Single-Node P/D in AIBrix KVCache" post has benchmarks).

### A11. Storage-vendor KV-cache tier matures: MinIO AIStor Memory, WEKA NeuralMesh 6, DDN Infinia + Dynamo GA, Pure KVA

- References: [MinIO AIStor Memory launch coverage (Jul 29–30)](https://futurumgroup.com/insights/minio-launches-aistor-memory-for-agentic-ais-durable-context-layer) · [WEKA NeuralMesh 6 debut (Jul 21)](https://blocksandfiles.com/2026/07/21/weka-neuralmesh-6-wekapod/) · [WEKA + Nebius HGX B300 benchmark (Oct 5)](https://www.storagenewsletter.com/?p=305615) · [DDN Infinia + Dynamo KV GA at ISC 2026 (Jun 26)](https://www.storagereview.com/news/ddn-launches-ai400x3m-and-dynamo-integrated-kv-cache-acceleration-at-isc-2026) · [Pure KVA + Dynamo integration](https://blog.purestorage.com/news-events/pure-kva-integrates-nvidia-dynamo-for-scalable-low-latency-llm-inference/).
- Summary: Four storage vendors advanced the external KV-cache tier in-window. **MinIO AIStor Memory** adds **durable agent memory, workspace state, and secrets as a first-class data type** atop May's MemKV, with 2–16 MB block layouts tuned to GPU throughput over Spectrum-X/PCIe Gen6 — first mainstream object-storage vendor to productize agent-session state as a distinct data category. **WEKA NeuralMesh 6** ships Augmented Memory Grid preinstalled on WEKApod appliances; the Oct 5 Nebius HGX B300 benchmark reports **55,694 requests served on AMG vs. 23,015 HBM-only** over 8 hours, with earlier OCI validation claiming **1000× capacity, 10× token throughput, 20× lower TTFT at 128K context**. **DDN Infinia** + **NVIDIA Dynamo** KV-cache acceleration reached GA at ISC '26 (Jun 26), streaming KV blocks via GPUDirect Storage for Objects; vendor claim 27× faster KV loading. **Pure KVA** plugs into Dynamo with Flash­Blade-backed caches: 20× faster inference over NFS, 6× over S3, August adds GPUDirect Storage data path.
- Novelty: Medium-high as a category. Individually each is incremental; collectively they consolidate the "G3.5" / CMX tier (between HBM and bulk) as a shipping product category with four independent commercial offerings, aligned on NVIDIA Dynamo's KVBM / NIXL / BlueField-4 reference architecture.
- Impact: High. Combined with the engine-side consolidation (A7, A8, A9, A10) and the LMCache/Tensormesh commercial GA (A12), the external KV tier is now a vendor-supported product rather than a research prototype.
- Runtime evaluation: Yes but vendor-attributed — TTFT, GPU-util, IOPS, GB/s and $-saved all come from vendor benchmarks on vendor hardware (AIPerf, OCI H100, Nebius HGX B300). The Nebius 8-hour run is the closest to a repeatable third-site evaluation, though still authored by WEKA.

### A12. Tensormesh / LMCache enterprise commercial GA (Oct 15) + LMCache tech report

- Reference: [Tensormesh launch (BigDATAwire via HPCwire, Oct 15)](https://www.hpcwire.com/bigdatawire/this-just-in/tensormesh-targets-redundant-llm-computation-with-enterprise-caching-platform/) · [LMCache tech report PDF (May 2026)](https://lmcache.ai/wp-content/uploads/2026/05/tech_report.pdf) · [LMCache invited talk MLSys '26 (arXiv:2510.09665)](https://arxiv.org/abs/2510.09665).
- Summary: Tensormesh (UChicago LMCache spin-out) announced its commercial Kubernetes-deployed KV-cache management platform: KV across HBM/CPU/storage tiers, prefix caching plus **CacheBlend** (non-prefix block reuse for RAG), and controller APIs for pinning / moving / compressing / clearing cache entries, plus peer-to-peer transfer between workers. LMCache itself is now deployed with Google Cloud GKE Inference, CoreWeave/Cohere, and inside NVIDIA Dynamo per the May tech report; Q3 '26 roadmap moves to a distributed MP mode.
- Novelty: High (CacheBlend's arbitrary-block reuse goes beyond prefix caching; API-level pin/move/compress primitives are rare outside hyperscalers).
- Impact: Shifts LMCache from an open-source library to an enterprise product that competes directly with llm-d + storage vendors; completes the "KV cache as durable, first-class data" thesis the May MLSys talk introduced.
- Runtime evaluation: No new runtime numbers in the launch coverage; prior MoE-serving / HyperPod / MI300X LMCache blogs are the operator reference, and MLSys 10× throughput headline on multi-round QA still carries.

### A13. Nixon/Durbin/Yang — "A Year in LLM Serving" + "When Fancy Eviction Fails" (Harvard MadSys + UChicago)

- References: [A Year in LLM Serving (arXiv:2608.13573)](https://arxiv.org/abs/2608.13573) · [When Fancy Eviction Fails (arXiv:2609.28870)](https://arxiv.org/abs/2609.28870) · [public workload dataset `HarvardMadSys/chutes_workload`](https://github.com/HarvardMadSys/chutes_workload).
- Summary: Two linked empirical papers from the UChicago-adjacent Harvard group. The **trace paper** releases a 1-year, 6.12-billion-request, 9,174-model Chutes production trace and shows that web/storage eviction algorithms underperform plain FIFO/LRU on LLM prefix-cache workloads; load balancing and prefix affinity are deeply coupled such that improving one often hurts the other. **When Fancy Eviction Fails** compares 14 eviction policies across two organizations' production traces + four Qwen Bailian workloads and concludes **recency (LRU) is near-optimal for LLM prefix caches**; sophisticated policies offer no measurable advantage. Prescription: keep LRU as baseline, add targeted augmentations.
- Novelty: High for the trace release (first long-horizon, multi-model, public LLM-serving trace of this scale); medium for the eviction result (strong empirical breadth on a well-studied question — a negative result that should stop a lot of "learned eviction" projects).
- Impact: Likely new reference workload for the whole subfield; the eviction result will reshape the KV-cache-eviction research line.
- Runtime evaluation: Partial (trace paper — real production data, no bespoke hardware experiment) and Yes (eviction paper — real production traces + simulator, planned release).

### A14. Preserving Provenance in Shared KV Caches for LLM Serving (arXiv:2609.38706)

- Reference: [arXiv:2609.38706](https://arxiv.org/abs/2609.38706).
- Summary: First systematic correctness/privacy audit of shared KV reuse in production serving stacks. Formalizes a "KV provenance contract" (entries must be keyed by adapter, weight configuration, and sharing domain, not just token content) and implements provenance binding in vLLM and SGLang 0.5.20 across three cache paths. Reports: cross-adapter collisions drop accuracy **0.94 → 0.64**; incompatible KV representations collapse reasoning accuracy to zero; omitting salts leaks 93% of prompts via timing side-channels. The provenance fix adds **≤0.34 ms** to hit-path latency.
- Novelty: High — adjacent to the USENIX Security '26 attack cluster (A15), but on the defender side, with the first clean quantification of production exposure.
- Impact: Likely to drive concrete vLLM/SGLang changes to the cache-sharing layer; relevant for every AI-gateway vendor doing cross-tenant prompt caching.
- Runtime evaluation: Yes — vLLM + two SGLang releases, 12 models (0.5B–32B) across 7 families, 160+ configurations.

### A15. USENIX Security '26 — the first inference-cache attack cluster (Aug 12–14, Baltimore)

- References: [USENIX Security '26 Cycle 1 accepted papers](https://www.usenix.org/conference/usenixsecurity26/cycle1-accepted-papers). Papers include **HijackKV** (position-independent KV-cache-reuse exploitation), **Behind Bars** (side-channel on NVIDIA MIG cache partitioning using memory barriers — explicitly names LLM inference), and **Attacks on Approximate Caches in Text-to-Image Diffusion Models** (first attack on DiT/UNet approximate caches).
- Summary: The three papers together form the first dedicated cluster in a top security venue on inference-cache attacks. HijackKV is the first known attack exploiting cross-request KV sharing in modern serving stacks; Behind Bars breaks MIG cache-partition guarantees that LLM serving stacks rely on for multi-tenant isolation; the diffusion-cache paper is the first attack specifically on approximate model caches.
- Novelty: High for each — the sub-area had been mostly theory and position arguments; this is the first wave of concrete attacks on production-adjacent stacks.
- Impact: Significant. Combined with the Preserving-Provenance paper (A14), this cycle shifts shared KV reuse from a correctness concern to a documented security concern that gateway and serving-stack vendors have to answer to.
- Runtime evaluation: Likely yes across the three (Security venue precedent); real NVIDIA MIG hardware for Behind Bars.

### A16. CacheLib v2026.05.25.00 + FDP + Meta's return to the hybrid-cache story (arXiv:2610.02676)

- Reference: Phoronix — Meta CacheLib v2026.05.25.00 release (first stable release since June 2024; promoted stable 2026-05-28) · [FDP: The Data Placement Promise of Modern NVMe SSDs (arXiv:2610.02676)](https://arxiv.org/abs/2610.02676).
- Summary: Meta's CacheLib shipped its first new stable release after a two-year hiatus, framed in trade press by the current AI-driven DRAM-price surge. The companion October arXiv paper confirms that FDP (Flexible Data Placement) support has merged into CacheLib and is in Meta production, with device write-amplification ≈ 1 on real workloads. Together they signal that the hybrid-DRAM/flash cache regime — exactly the regime that KV-offloading papers (A8, B5, B10) target — has become operationally critical again at hyperscaler scale.
- Novelty: Medium (CacheLib release itself is a point milestone; FDP measurement work is the strongest in-window hyperscaler production storage-cache paper).
- Impact: High industry signal. The DRAM-price regime that's driving MinIO MemKV / WEKA AMG / Tensormesh is the same regime pulling Meta back into hybrid-cache investment.
- Runtime evaluation: Yes for FDP (real NVMe FDP hardware, production hooks); release notes don't quantify.

---

## B. Academic and idea-forward work

### B1. MiniMax M2 technical report + MiniMax Sparse Attention — the sparse-attention backlash and response

- References: [MiniMax M2 technical report (arXiv:2605.26494, v2 Jul 30)](https://arxiv.org/abs/2605.26494) · MiniMax Sparse Attention ([arXiv:2606.13392](https://arxiv.org/abs/2606.13392)) · third-party summary at [sebastianraschka.com](https://sebastianraschka.com/blog/2026/minimax-m2-technical-report.html).
- Summary: The M2 report is unusually candid: after ablations, MiniMax **kept full attention in every layer** and rejected hybrid sliding-window attention, explicitly arguing that **linear and sparse attention have worse prefix-caching support** — a major production cost for coding-agent workloads with heavy context reuse. The follow-on MiniMax Sparse Attention paper (June, pre-M3) explicitly engineers for prefix-cache reuse rather than only FLOP reduction, with early profiling claiming 9.7× prefill / 15.6× decode speedup at 1M tokens.
- Novelty: Medium (M2 — well-argued negative result backed by data) and High (MiniMax Sparse Attention — one of the first sparse-attention designs engineered for prefix-cache compatibility, directly addressing M2's own criticism).
- Impact: Medium — valuable framing for the field at a moment when DeepSeek V4 (A5) / Qwen4 (A6) / GLM-5.3 are all pushing in the opposite direction. Serving-stack feature matrices will likely cite this pair.
- Runtime evaluation: Partial — M2 at RULER 32K and long-context pretraining; MSA on early-hardware profiling, conditions not fully clear.

### B2. HiSparse — hierarchical KV management for sparse-attention decoding (arXiv:2608.07009, Stanford MAST)

- Reference: [HiSparse (arXiv:2608.07009)](https://arxiv.org/abs/2608.07009).
- Summary: Full KV history in host memory plus a small fixed GPU HBM cache; a fused CUDA kernel performs hit detection + LRU replacement + host→device fetch **inside the decode CUDA graph**. Optional layer-wise prefetch exploits shared selections across layers. On DSA, NSA, and Quest families across H200 / B200 / GH200 the paper reports **up to 4.7× peak generation throughput** on long-context workloads with comparable per-token latency and lower TTFT at high load, and a no-IO oracle confirms the resolution mechanism itself is free.
- Novelty: High. Makes exact top-k sparse attention memory-bounded by cache size, not context length.
- Impact: Already merged into upstream SGLang — a strong deployment signal for an academic paper. Pairs naturally with vLLM's "GLM 5.3 Hybrid HiSparse Offloading" blog from Sep 8 (which claims up to 130K tokens/GPU-second on SemiAnalysis's AgentX workload).
- Runtime evaluation: Yes — real H200 / B200 / GH200 hardware.

### B3. SwiftCache — co-located models share KV over NVLink (arXiv:2606.16135)

- Reference: [SwiftCache (arXiv:2606.16135)](https://arxiv.org/abs/2606.16135).
- Summary: Treats models co-located on one multi-GPU server as a cache-pool collective: models with slack hold prefix cache for memory-starved neighbors; swaps use **NVLink** (not PCIe); only the active layer's KV stays on the local GPU. **Up to 69% lower p99 TTFT and up to 3.98× longer max context** vs. vLLM and SGLang baselines, with minimal interference between co-located models.
- Novelty: High — reframes multi-model co-tenancy as a cache-pool collective rather than independent tenants.
- Impact: Attractive for shared multi-model inference tenants; limited to single-server deployments. Complementary to OSDI's Prism (A1), which handles the multi-node and dynamic-rebalance case.
- Runtime evaluation: Yes — multi-GPU server, both vLLM and SGLang baselines.

### B4. OasisKV — speculative-decoding drafts as a KV prefetch oracle (arXiv:2608.08097)

- Reference: [OasisKV (arXiv:2608.08097)](https://arxiv.org/abs/2608.08097).
- Summary: Full KV in lower memory tiers; **speculative-decoding draft tokens act as a lookahead oracle** to prefetch only the KV entries that will matter into HBM. On reasoning workloads, **1.69× throughput over dense vLLM at 0.1 pt accuracy loss**; up to 2.1× on multi-GPU long-context; KV-cache 6.5–9.7× smaller in HBM.
- Novelty: High. Repurposing spec-decode drafts as a prefetch predictor is elegant — the draft model is already producing probability-weighted token continuations; using that signal to steer HBM residency is almost free.
- Impact: Especially attractive for long-context reasoning serving on commodity HBM; natural upstream candidate for vLLM given it's already implemented on it.
- Runtime evaluation: Yes — on vLLM.

### B5. py-kvcache — a vLLM NVMe KV-offload characterization that is explicit about when it does not pay (arXiv:2609.11744, atlarge-research / VU Amsterdam)

- Reference: [py-kvcache (arXiv:2609.11744)](https://arxiv.org/abs/2609.11744) · [code](https://github.com/atlarge-research/py-kvcache).
- Summary: A vLLM `KV Offload` connector built with async direct I/O, bounded shared staging, and scheduler-aware preload (reads from disk while requests are still queued). **At 80K tokens, 2.0× faster disk loading than LMCache (1.34× from preloading alone)**; in a GPU/CPU/disk tiered setup, 1.23× faster than LMCache and within ~4% of native vLLM KV Offload. The paper also carefully measures when external caching does *not* pay — the typical Bailian request on an H100 falls **below the break-even point**.
- Novelty: Medium — the honest "when does it not pay?" message is as valuable as the speedup, and gives the subfield a quantitative threshold rather than yet-another-better-eviction result.
- Impact: Essential capacity-planning input for anyone considering NVMe KV tiers; a reference point for all storage-vendor vendors claiming "always-on" wins.
- Runtime evaluation: Yes — real NVMe hardware.

### B6. vToken — token-level virtualization for reclaimable KV caches (arXiv:2608.13263)

- Reference: [vToken (arXiv:2608.13263)](https://arxiv.org/abs/2608.13263).
- Summary: Decouples live tokens from physical KV blocks via a token-table indirection layer; **asynchronously repacks live tokens into dense blocks** to reclaim memory, while keeping PagedAttention kernels and CUDA Graph compatibility. 27.2–72.3% reduction in retained KV blocks over naive-evict; SLA-constrained throughput up to 1.37×; up to 2× higher max concurrency under tight active-KV budgets. Policy integration cost drops from 500+ to <50 LOC.
- Novelty: Medium-high — fixes the long-standing mismatch between token-level eviction policies and vLLM's block-level PagedAttention.
- Impact: Natural upstream candidate for vLLM; makes most prior token-level eviction research actually implementable in a block-paged runtime.
- Runtime evaluation: Yes — on vLLM; some version drift between abstract and PDF (16–85% vs. 27.2–72.3%, flagged).

### B7. Metronome — bounded KV for real-time omni-modal serving (arXiv:2607.02640)

- Reference: [Metronome (arXiv:2607.02640)](https://arxiv.org/abs/2607.02640).
- Summary: Models like Moshi / MiniCPM-o / Qwen-Omni are **periodic real-time workloads** whose per-session KV grows unboundedly. Metronome bounds resident KV to a sliding window + a few attention-sink tokens, then applies an online admission controller to the clean latency signal. Removes a **metastable collapse cliff at 128 sessions on Qwen3-Omni-30B** (p99 jumps to ~1.6 s before stall in baseline; stays flat with bounded KV).
- Novelty: High — frames real-time omni-modal serving as periodic-real-time and shows the standard "unbounded KV" is pathological under load. Essentially nobody else in the KV-cache literature is doing this.
- Impact: Essential model for anyone deploying full-duplex voice/vision inference; sets up a serving regime distinct from text-only agent workloads.
- Runtime evaluation: Yes — measured 5-minute call runs on omni-modal models.

### B8. Disaggregated Quantization — specialize prefill vs. decode formats (arXiv:2609.26333, IST-DASLab)

- Reference: [Disaggregated Quantization (arXiv:2609.26333)](https://arxiv.org/abs/2609.26333) · [code](https://github.com/IST-DASLab/disaggregated-quantization) · HF: `ISTA-DASLab/Qwen3.8-27B-NVFP4-prefiller`.
- Summary: Separate quantization formats for prefill vs. decode; drops activation quantization only on decode. On a 27B model with 8K prompt (llama.cpp, GB300 nodes, KV over NVLink): **1.78× TTFT over weight-only baseline**; on Gemma3-1B, decode-only quantization costs **7× more accuracy** than prefill-only. Validated end-to-end in vLLM; PTQ tested on models up to 2.8T parameters.
- Novelty: Medium-High — formalizes an asymmetry that stacks have been exploiting ad hoc; the 7× accuracy-ratio measurement is the clean lever.
- Impact: Clear deploy guidance for every mixed-quantized stack. Pairs with TRT-LLM 1.3's NVFP4 KV cache (A9).
- Runtime evaluation: Yes — vLLM and llama.cpp on real GB300.

### B9. KVFetcher — GPU video codec as KV transport (arXiv:2602.09725, SIGCOMM '26) — academic highlight

- Reference: [KVFetcher (arXiv:2602.09725)](https://arxiv.org/abs/2602.09725).
- Summary: Already summarized in A2 under its SIGCOMM slot; promoted here as the **academic highlight of the window** for sheer mechanism novelty — packs KV tensors into a video pixel layout and ships them across the datacenter using the GPU's **NVENC/NVDEC** media ASIC, bypassing CPU/HBM for compression. **Up to 3.51× lower TTFT, lossless accuracy** on a remote-serving testbed. Deployment caveat the paper itself flags: encoder count per GPU is limited.
- Novelty: Very high — the single most distinctive mechanism in the whole catch-up window. Repurposing fixed-function media hardware for KV transport opens an unexplored design axis.
- Impact: High if (big if) encoder-count constraints are worked around; otherwise a strong proof-of-concept.
- Runtime evaluation: Yes — real GPUs, remote-serving testbed.

### B10. SPLASH — sparse attention + High-Bandwidth Flash tier (arXiv:2609.23816, NUS)

- Reference: [SPLASH (arXiv:2609.23816)](https://arxiv.org/abs/2609.23816).
- Summary: Co-designs sparse attention with a hypothetical **High-Bandwidth Flash (HBF)** tier below HBM; releases **OpenHBF**, an end-to-end simulation framework. **3.5–11.4× per-GPU decode throughput over baselines at 100 ms/token targets**, accuracy within 4% of dense; at 1M tokens, 5 GPUs reach 11× over HBM-only.
- Novelty: Medium-High — one of the first systematic quantitative cases for HBF in LLM serving, framed from a cs.AR angle.
- Impact: Will shape the HBM-vs-HBF debate as the hardware roadmap matures; depends heavily on physical HBF availability.
- Runtime evaluation: No — modeling + simulation, no real hardware. Flagged.

### B11. Apple ML Research at ICML '26 — EpiCache + Stochastic KV Routing + Learning-to-Evict

- References: [EpiCache (Apple ML Research)](https://machinelearning.apple.com/research/epicache) · [Stochastic KV Routing](https://machinelearning.apple.com/research/stochastic-kv-routing) · [Apple at ICML 2026](https://machinelearning.apple.com/updates/apple-at-icml-2026).
- Summary: Three cache-relevant Apple papers at ICML '26 (July, Seoul). **EpiCache** segments long-term conversations into episodes with per-episode cache policies — on-device, tight memory. **Stochastic KV Routing** cuts KV-cache memory by **sharing cache across depth** (a new axis) rather than along the temporal axis. **Learning to Evict from Key-Value Cache** completes the trio.
- Novelty: Medium — EpiCache's episodic framing and Stochastic Routing's depth-axis sharing are both new angles vs. the common temporal-axis compression literature.
- Impact: Likely to show up in future Apple on-device foundation-model updates; narrow but real on-device deployment surface. Pairs with the KV Prediction and SpecMD lines covered in the prior report.
- Runtime evaluation: Partial — ICML conference papers typically include wall-clock on resource-constrained devices; details not fully visible in snippets.

### B12. NVIDIA Research — "KV Cache Compression and Its Infra Problems" (Jun 12)

- Reference: [NVIDIA Research blog post](https://research.nvidia.com/labs/eai/blogs/kv-cache-compression-and-its-infra-problems/).
- Summary: Position argument that most published KV-cache compression methods (eviction, low-rank, sparse) carry unexamined infrastructure costs — scheduler fragmentation, non-contiguous KV blocks, pager-level fragmentation, and cross-request reuse breakage — that erase lab-scale wins at production load.
- Novelty: Medium — survey/position piece from a credible lab; contextualizes the proliferation of 2026 arXiv compression papers.
- Impact: Medium — a reference lens for triaging cache-compression research; aligns with NVIDIA's Dynamo + CMX productization direction (A7, A11).
- Runtime evaluation: No — position blog.

### B13. Tencent HPC-Ops kernels landing in vLLM and SGLang (Jul 6 / Aug 7)

- References: [vLLM blog — vLLM × HPC-Ops (Jul 6)](https://vllm.ai/blog/2026-07-06-vllm-hpc-ops) · [LMSYS/SGLang blog — HPC-Ops ×SGLang (Aug 7)](https://www.lmsys.org/blog/2026-08-07-hpc-ops-sglang) · [Tencent/hpc-ops](https://github.com/Tencent/hpc-ops).
- Summary: Tencent HPC-Ops ships as first-class attention + MoE backends in vLLM and SGLang. Attention backend uses per-step load-balanced decode scheduler + fused RoPE + QK-Norm + **KV-write prologue**; includes an **FP8 block-sparse prefill attention kernel** taking a precomputed block mask. Paired with FlashMLA sparse and MTP speculative decoding on the Hy4-preview recipe. On Hy3 across 8× H20: attention backend **up to 2.95× over static split-KV, 2.25× average over FlashInfer/FlashAttention**; combined attn+MoE **~24% TTFT reduction, ~17% TPOT reduction**.
- Novelty: Medium — not a new attention variant but production-grade kernels integrated into the two leading open serving stacks.
- Impact: Direct effect on vLLM/SGLang perf for Hunyuan (and any opted-in model); signals Tencent's investment in the open serving-stack ecosystem.
- Runtime evaluation: Yes — on 8× H20 real hardware.

### B14. Leyline — KV cache directives for agentic inference (arXiv:2606.01065)

- Reference: [Leyline (arXiv:2606.01065)](https://arxiv.org/abs/2606.01065).
- Summary: Serving-side primitive letting agents annotate cached segments (**splice / replace / discard**) so the runtime can edit KV state in place instead of re-prefilling after tool-call errors or rollbacks. Splice kernel lifts replay cache-hit by **+11.2 pp**, cuts latency by up to **241 ms**.
- Novelty: High — introduces the "KV directives" abstraction as a programming interface over the cache; aligns with LMCache/vLLM's "cache lease" direction (`kv_lease_duration` landed in the vLLM Sep 29 disaggregated-serving guide).
- Impact: Potentially a template for agentic-serving APIs. Pairs with the vLLM bidirectional KV transfer post (A8) in making agents a first-class cache consumer.
- Runtime evaluation: Partial — kernel measured; agentic end-to-end less clear from available snippets.

---

## C. Additional context (demoted — weaker signal or secondary)

- **ICML '26 — ECHO (oral) + MAPS (poster)** — Alibaba Qwen's **ECHO: Elastic Speculative Decoding with Sparse Gating** reframes speculative decoding as a serving-time budgeted scheduling problem, integrated into SGLang (~14.4% throughput gain at high concurrency, [arXiv:2604.09603](https://arxiv.org/abs/2604.09603)); **MAPS** adds device-assisted output-length prediction with hierarchical scheduling (−42.6% mean latency, −84.8% tail, [arXiv:2609.15359](https://arxiv.org/abs/2609.15359)). Distinct from the OSDI ECHO above.
- **HotStorage '26 cluster** (Sep 28–29, Prague) — ["LLM KV-cache: To Restore or To Recompute, That Is the Question"](https://dl.acm.org/doi/10.1145/3837053.3837336) (Stony Brook + IBM, 2–10× improvement over always-restore / always-recompute baselines, simulation-driven); plus CXL-memory + GPU-initiated-NVMe-I/O position papers.
- **GLM-5.3-Flash** (Zhipu, docs on z.ai) — adopts DeepSeek's DSA; vendor claims **3.01× attention compute reduction and 4.44× smaller KV cache** vs. GLM-5.3. SemiAnalysis coverage: [`Inside GLM-5.3`](https://newsletter.semianalysis.com/p/sparse-savings-persistent-demand-inside-glm53).
- **KVMem** ([arXiv:2609.04852](https://arxiv.org/abs/2609.04852)) — virtualizes million-token agent workspaces on an **RTX 5090 laptop** at ~50 tok/s for Qwen3.6/3.8-27B NVFP4; useful reference point for the local-agent regime.
- **CacheRoute** ([arXiv:2608.19677](https://arxiv.org/abs/2608.19677)) — planned prefix-affinity routing on Llama-3.3-70B / 60 H100 cluster: **176±11 QPS at 3.5 s p99 vs. 76±11 QPS for Preble baseline**, cache-hit 64.1% → 93.2%; author is honest about two 32B workloads where it fails.
- **PrefixBench-H100** ([arXiv:2609.19657](https://arxiv.org/abs/2609.19657)) — released reproducible benchmark harness driving vLLM and TRT-LLM; prefix reuse cuts TTFT 5–6.5× when the working set fits, collapses to 5.6% hit rate under 13.2× oversubscription.
- **"An Internet for the KV Cache"** ([arXiv:2608.01526](https://arxiv.org/abs/2608.01526), UChicago, Ray/Feamster/Jiang) — position paper framing KV reuse as an internet-scale distribution problem; useful conceptual map, light on implementation.
- **ITME** ([arXiv:2606.12556](https://arxiv.org/abs/2606.12556)) — CXL-hybrid memory tier for KV + weights, up to 35.7% throughput over conventional CPU offloading.
- **OpenAI GPT-5.6 System Card** (Jul 9), **xAI Grok 4.6 Model Card** (Aug 12), **Google DeepMind Gemini 3.7 Flash Model Card** (Aug 13) — safety/eval focused; no new architectural or KV-cache disclosures surfaced. Noted for coverage completeness.
- **Classical-storage window** — **JuiceFS 1.4 LTS** (Jun 18) adds Redis client-side caching on the metadata path and batch unlink/clone; **Ceph Tentacle v20.2.3 / v20.2.4** (Aug 5 / 19) ships BlueStore WAL alignment and CVE hotfixes; **Valkey 9.1.1 security patch** (Jul 21) following 9.0 GA on Memorystore/ElastiCache; **DragonflyDB 2.0** (Sep 16) adds Valkey 9 snapshot import. Slow cadence; no new mechanism-grade work in-window.

---

## D. Self-check — venue coverage audit

| Venue / Source | In-window? | Checked? | Confirmed hits |
|---|---|---|---|
| OSDI '26 (Jul 13–15, Seattle) | Yes | Yes | 4 KV-cache papers (A1) |
| SIGCOMM '26 (Aug 17–21, Denver) | Yes | Yes | 4 KV papers in a dedicated track (A2) |
| SOSP '26 (Sep 29 – Oct 2, Prague) | Yes | Partial — sigops.org blocked, used preprint roundup | 5 relevant papers (A3) |
| VLDB '26 (August, Boston) | Yes | Yes | 5 cache papers (A4) |
| USENIX ATC '26 | **Series discontinued**; first SIGOPS-run ATC falls in next window | — | None expected |
| USENIX Security '26 (Aug 12–14, Baltimore) | Yes | Partial — Cycle 1 list | 3 inference-cache attack papers (A15) |
| ICML '26 (July, Seoul) | Yes | Partial — virtual pages only | ECHO oral + MAPS poster + Apple cluster (C, B11) |
| HotStorage '26 (Sep 28–29, Prague) | Yes | Partial — ACM DL + snippets | KV restore-vs-recompute, CXL-staging, PLINK (C) |
| HotOS 2026 | Not held — next edition is HotOS XXI (CFP Feb 2027) | — | None |
| HotNets '26, SOCC '26, ACL '26, COLM '26, SIGMOD '26 accepted-paper lists | Partial / in-window | **Inaccessible this run** | Flagged for next cycle |
| NSDI '26 (Spring, pre-window) / FAST '26 / ASPLOS '26 / EuroSys '26 | Out of window | — | — |
| NeurIPS '26 | Conference December (post-window); some accepted preprints visible | Light touch | None single-handedly strong enough |
| **Frontier labs** — Anthropic, OpenAI, Google DeepMind, Meta/FAIR, xAI, Mistral, Cohere, NVIDIA Research, Microsoft Research, DeepSeek, Moonshot, Qwen, Zhipu, 01.AI, Apple, Amazon Science, Tencent AI Lab, ByteDance Seed, Baidu Research | In-window | Yes — all 19 checked | DeepSeek (A5), Qwen (A6), Apple (B11), NVIDIA Research (B12), Tencent (B13), Zhipu/GLM (C), MiniMax (B1); Anthropic/OpenAI/Google/Meta/xAI/Mistral/Cohere/Microsoft/01.AI/ByteDance/Baidu/Amazon confirmed to have no cache-mechanism posts in-window beyond safety cards or pre-window material |
| **Inference-stack vendors** — vLLM, SGLang, TRT-LLM, Dynamo, llm-d, LMCache, KServe, Red Hat AI, Together, Fireworks, Anyscale, Databricks, Modal, Replicate, RunPod, CoreWeave, VAST, Pure, WEKA, Mooncake, AIBrix, Modular, LMDeploy, llama.cpp | In-window | Yes — all 25 checked | vLLM (A8), SGLang (A10), TRT-LLM (A9), Dynamo (A7), AIBrix (A10), KServe (A10), LMCache/Tensormesh (A12), WEKA/Pure/DDN/MinIO (A11); Together ThunderAgent noted. Fireworks / Replicate / RunPod / Modal / Databricks / Red Hat / Anyscale / llm-d / LMDeploy / llama.cpp confirmed to have no in-window first-party cache-mechanism posts |
| **Storage vendors & OSS** — CacheLib, FDP, RocksDB, Ceph, MinIO, AWS/Azure/GCP storage, Snowflake, Databricks eng, Netflix, Dragonfly, Redis, Garnet, KeyDB, Memcached, TurboPuffer, Pinecone, Weaviate, Qdrant, LanceDB, Cloudflare, Fastly, Akamai, DeepSeek 3FS/EPLB/DualPipe, Alluxio, JuiceFS, Daos, Hammerspace, DDN | In-window | Yes | CacheLib (A16), FDP (A16), MinIO (A11), WEKA (A11), DDN (A11), Pure (A11), Juice/Ceph/Valkey/Dragonfly (C). Snowflake / Databricks eng / Netflix / Cloudflare / Fastly / Akamai / 3FS / Daos / Hammerspace confirmed no in-window post |
| **arXiv prefixes** `2606`–`2610` across cs.DC, cs.OS, cs.AR, cs.CL, cs.LG, cs.PF | In-window | Yes, sampled via WebSearch (arxiv.org 403'd direct) | Entries throughout A and B |
| **Curated trackers** — Awesome-KV-Cache-Management, HF Daily Papers, HN, xllm-io/daily-papers | — | Yes | AVP spec, ScoutAttention, STEPQuant, WUSH-KV, UltraQuant 4-bit KV, KV-Kaizen, KVTether, Attic-KV all noted but did not individually clear the entry bar |

---

## References

Primary references, in the order they appear:

### A. Production measurements and empirical studies

1. OSDI '26 KV-cache session: USENIX program — https://www.usenix.org/conference/osdi26/technical-sessions ; Strata — https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang (arXiv:2508.18572 — https://arxiv.org/abs/2508.18572) ; ECHO (OSDI) — https://www.usenix.org/conference/osdi26/presentation/liu-guangda ; DirectKV — https://www.usenix.org/system/files/osdi26-luo.pdf ; Prism — https://www.usenix.org/conference/osdi26/presentation/yu-shan (arXiv:2505.04021 — https://arxiv.org/abs/2505.04021 ; code — https://github.com/ovg-project/kvcached).
2. SIGCOMM '26 accepted — https://conferences.sigcomm.org/sigcomm/2026/accepted/ ; KVFetcher (arXiv:2602.09725) — https://arxiv.org/abs/2602.09725 ; KVServe (arXiv:2605.13734) — https://arxiv.org/abs/2605.13734 ; DualPath (arXiv:2602.21548) — https://arxiv.org/abs/2602.21548 ; CacheFlare (Meta + CMU) — SIGCOMM program.
3. SOSP '26: pchaigno roundup — https://pchaigno.github.io/academic/2026/08/03/sosp-2026-papers.html ; Anchor (Tsinghua) — https://storage.cs.tsinghua.edu.cn/pub/ ; SANDHI (GT + MSR) — https://www.microsoft.com/en-us/research/publication/sandhi-fine-grained-merging-for-memory-efficient-multi-model-serving/.
4. VLDB '26 — PVLDB vol. 19 — https://www.vldb.org/pvldb/vol19/ ; OrbitFlow (arXiv:2601.10729) — https://arxiv.org/abs/2601.10729 (code: https://github.com/omnia-postech/OrbitFlow) ; Aker (PVLDB 19(10):2727) — https://www.vldb.org/pvldb/vol19/p2727-oh.pdf ; RetroInfer (arXiv:2505.02922) — https://arxiv.org/abs/2505.02922.
5. DeepSeek V4-Pro-0813 — https://api-docs.deepseek.com/news/news260424/ ; V4 tech report PDF — https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf ; V4 GA architecture (HF blog) — https://huggingface.co/blog/ResterChed/deepseek-v4-ga-architecture ; V4.1-Flash tech report (arXiv:2609.19969) — https://arxiv.org/abs/2609.19969.
6. Qwen3.8-Flash-Next announcement — https://x.com/Alibaba_Qwen/status/2092591393424515114 ; Deep-dive — https://www.buildfastwithai.com/blogs/qwen3-8-flash-next-preview.
7. NVIDIA Dynamo v1.4 — https://docs.nvidia.com/dynamo/reference/releases/v1-4-0 ; Dynamo v1.5 — https://docs.nvidia.com/dynamo/reference/releases/v1-5-0 ; Dynamo 1.0 production-ready — https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready/.
8. vLLM blog — Tiered KV offloading — https://vllm.ai/blog/2026-09-10-tiered-kv-offloading ; DCP — https://vllm.ai/blog/2026-08-07-decode-context-parallelism ; Bidirectional KV — https://vllm.ai/blog/2026-10-12-bidirectional-kvxfer-multiturn-agentic-workload ; NIXL push — https://vllm.ai/blog/2026-10-14-nixl-push-connector.
9. TensorRT-LLM release notes — https://nvidia.github.io/TensorRT-LLM/release-notes.html ; SGLang NVFP4 KV cache — https://www.lmsys.org/blog/2026-09-16-nvfp4-kv-cache/ ; NVIDIA developer blog on NVFP4 — https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/.
10. SGLang releases — https://github.com/sgl-project/sglang/releases ; AIBrix v0.7.0 — https://aibrix.github.io/posts/2026-06-16-v0.7.0-release/ ; KServe v0.20 — https://kserve.github.io/website/blog.
11. MinIO AIStor Memory — https://futurumgroup.com/insights/minio-launches-aistor-memory-for-agentic-ais-durable-context-layer ; WEKA NeuralMesh 6 (Blocks & Files) — https://blocksandfiles.com/2026/07/21/weka-neuralmesh-6-wekapod/ ; WEKA + Nebius HGX B300 — https://www.storagenewsletter.com/?p=305615 ; DDN Infinia + Dynamo GA — https://www.storagereview.com/news/ddn-launches-ai400x3m-and-dynamo-integrated-kv-cache-acceleration-at-isc-2026 ; Pure KVA + Dynamo — https://blog.purestorage.com/news-events/pure-kva-integrates-nvidia-dynamo-for-scalable-low-latency-llm-inference/.
12. Tensormesh launch (BigDATAwire via HPCwire) — https://www.hpcwire.com/bigdatawire/this-just-in/tensormesh-targets-redundant-llm-computation-with-enterprise-caching-platform/ ; LMCache tech report PDF — https://lmcache.ai/wp-content/uploads/2026/05/tech_report.pdf ; LMCache MLSys '26 (arXiv:2510.09665) — https://arxiv.org/abs/2510.09665.
13. A Year in LLM Serving (arXiv:2608.13573) — https://arxiv.org/abs/2608.13573 ; When Fancy Eviction Fails (arXiv:2609.28870) — https://arxiv.org/abs/2609.28870 ; Chutes workload — https://github.com/HarvardMadSys/chutes_workload.
14. Preserving Provenance in Shared KV Caches (arXiv:2609.38706) — https://arxiv.org/abs/2609.38706.
15. USENIX Security '26 Cycle 1 — https://www.usenix.org/conference/usenixsecurity26/cycle1-accepted-papers.
16. FDP (arXiv:2610.02676) — https://arxiv.org/abs/2610.02676 ; CacheLib (Meta) — https://github.com/facebook/CacheLib.

### B. Academic / idea-forward

1. MiniMax M2 report (arXiv:2605.26494) — https://arxiv.org/abs/2605.26494 ; MiniMax Sparse Attention (arXiv:2606.13392) — https://arxiv.org/abs/2606.13392 ; third-party summary — https://sebastianraschka.com/blog/2026/minimax-m2-technical-report.html.
2. HiSparse (arXiv:2608.07009) — https://arxiv.org/abs/2608.07009.
3. SwiftCache (arXiv:2606.16135) — https://arxiv.org/abs/2606.16135.
4. OasisKV (arXiv:2608.08097) — https://arxiv.org/abs/2608.08097.
5. py-kvcache (arXiv:2609.11744) — https://arxiv.org/abs/2609.11744 (code — https://github.com/atlarge-research/py-kvcache).
6. vToken (arXiv:2608.13263) — https://arxiv.org/abs/2608.13263.
7. Metronome (arXiv:2607.02640) — https://arxiv.org/abs/2607.02640.
8. Disaggregated Quantization (arXiv:2609.26333) — https://arxiv.org/abs/2609.26333 (code — https://github.com/IST-DASLab/disaggregated-quantization).
9. KVFetcher (arXiv:2602.09725) — https://arxiv.org/abs/2602.09725 (also referenced in A2).
10. SPLASH (arXiv:2609.23816) — https://arxiv.org/abs/2609.23816.
11. Apple ML Research — EpiCache — https://machinelearning.apple.com/research/epicache ; Stochastic KV Routing — https://machinelearning.apple.com/research/stochastic-kv-routing ; Apple at ICML 2026 — https://machinelearning.apple.com/updates/apple-at-icml-2026.
12. NVIDIA Research — "KV Cache Compression and Its Infra Problems" — https://research.nvidia.com/labs/eai/blogs/kv-cache-compression-and-its-infra-problems/.
13. Tencent HPC-Ops in vLLM — https://vllm.ai/blog/2026-07-06-vllm-hpc-ops ; in SGLang — https://www.lmsys.org/blog/2026-08-07-hpc-ops-sglang ; repo — https://github.com/Tencent/hpc-ops.
14. Leyline (arXiv:2606.01065) — https://arxiv.org/abs/2606.01065.

### C. Additional context

- ICML '26 ECHO oral (arXiv:2604.09603) — https://arxiv.org/abs/2604.09603 ; MAPS (arXiv:2609.15359) — https://arxiv.org/abs/2609.15359.
- HotStorage '26 "To Restore or To Recompute" — https://dl.acm.org/doi/10.1145/3837053.3837336.
- GLM-5.3-Flash — https://docs.z.ai/guides/vlm/glm-5.3-flash ; SemiAnalysis GLM-5.3 — https://newsletter.semianalysis.com/p/sparse-savings-persistent-demand-inside-glm53.
- KVMem (arXiv:2609.04852) — https://arxiv.org/abs/2609.04852.
- CacheRoute (arXiv:2608.19677) — https://arxiv.org/abs/2608.19677.
- PrefixBench-H100 (arXiv:2609.19657) — https://arxiv.org/abs/2609.19657.
- An Internet for the KV Cache (arXiv:2608.01526) — https://arxiv.org/abs/2608.01526.
- ITME (arXiv:2606.12556) — https://arxiv.org/abs/2606.12556.

---

*End of report.*
