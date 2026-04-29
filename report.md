# The State of LLM Inference Systems — April 2026

A research report on the open and closed inference stacks serving today's frontier models, organized by component.

> Status of the field, in one paragraph: the open ecosystem has consolidated around **vLLM** and **SGLang** as the two dominant single-node engines, with **NVIDIA Dynamo** and **llm-d** as the two dominant multi-node control planes. **Prefill/decode disaggregation** has graduated from research to production. **KV cache** is now treated as a tier-aware managed resource (HBM → DRAM → NVMe → networked) with **NIXL** as the lingua franca for transport. **Cache-aware routing** has displaced round-robin as the default. **Wide expert parallelism** is mandatory for trillion-parameter MoEs (DeepSeek V3/V4, Kimi K2). **FlashAttention-4** (April 2026) is the new SOTA on Blackwell. The largest unsettled questions are SLO-aware scheduling, multi-tenant fairness composed with KV-aware routing, and whether non-prefix KV reuse (CacheBlend-style) is correct enough for reasoning workloads.

---

## Top Projects to Follow

If you are picking what to track in 2026, this is the short list. Each entry notes the layer it owns, what's special about it, and why it matters.

| Project | Layer | Why it matters in 2026 |
|---|---|---|
| **vLLM** | Engine (kernel + scheduler + KV mgmt) | The de facto open default. V1 architecture (chunked prefill default, async scheduler, persistent batch) plus NIXL/LMCache connectors for disaggregation. Backed by Red Hat / Neural Magic and the broadest contributor base. v0.20 (April 2026) is current. |
| **SGLang** | Engine + Rust router | Often the fastest open engine for DeepSeek-class MoEs. RadixAttention is still the reference design for prefix caching. Confirmed serving stack at xAI/Grok across 400k+ GPUs. Day-0 support for DeepSeek-V4 (April 2026). |
| **NVIDIA Dynamo** | Multi-node control plane | NVIDIA's "AI factory OS." Engine-agnostic (vLLM/SGLang/TRT-LLM); KV-aware Smart Router; ships NIXL transfer library. Dynamo 1.0 GA at GTC 2026; ~7× on Blackwell vs. without. |
| **llm-d** | Kubernetes-native control plane | vLLM-based, donated to CNCF Sandbox in March 2026. First-class disaggregation, hierarchical KV offload, Gateway API Inference Extension scheduler. The vendor-neutral counterpart to Dynamo. |
| **AIBrix** | Kubernetes control plane | ByteDance's cost-optimized stack — high-density LoRA, heterogeneous-GPU optimizer, KV pooling. Strong on autoscaling and tenant fairness. |
| **LMCache** | KV cache layer | The standard external KV cache. Hierarchical offload (HBM → DRAM → NVMe → remote), NIXL transport, CacheBlend for non-prefix reuse. Plugs into vLLM/SGLang. |
| **Mooncake** | KV pool + transfer engine | Moonshot/Kimi's production stack. FAST '25 Best Paper. The Transfer Engine is widely reused; layer-by-layer streaming is the canonical disaggregation pattern. |
| **FlashInfer** | Kernel library | The lingua franca for attention/GEMM/MoE kernels in the open stack. NVIDIA publishes its inference kernels here; vLLM, SGLang, and MLC-Engine all consume it. MLSys 2025 best paper. |
| **DeepEP / DeepGEMM** | MoE comms / GEMM | DeepSeek's open-source MoE toolchain. DeepEP (NVSHMEM all-to-all) and DeepGEMM (FP8/FP4 grouped GEMM) are the production kernels for wide-EP serving. |
| **Gateway API Inference Extension (GAIE)** | k8s gateway standard | Upstream Kubernetes standard (`InferencePool`, `InferenceModel` CRDs) implemented by Envoy Gateway, kgateway, GKE Gateway, and Kong. Where llm-d, Dynamo, and others plug in. |
| **TensorRT-LLM** | Engine | Highest ceiling on NVIDIA hardware. PyTorch backend is now the default; many of its kernels flow upstream through FlashInfer. Best run under Dynamo for multi-node. |
| **Ray Serve / KServe** | Orchestration | KubeRay+vLLM and KServe+llm-d are the two dominant cloud-native deployment shapes. Ray 2.55 added explicit P/D primitives. |
| **llama.cpp / Ollama** | Edge engine | Owns the local/edge frontier. Ollama reportedly 52M monthly downloads in Q1 2026. |

**Honorable mentions:** MAX (Modular, vendor-neutral kernel stack on Mojo), lmdeploy/TurboMind (strong quantized serving), MLC-LLM (cross-platform/WebGPU), Friendli (closed-source iteration batching), TGI (now in maintenance mode and wrapping vLLM/TRT-LLM under the hood).

---

## Part I — Open-Source Inference Systems (Project-by-Project)

### vLLM

**Owns:** kernel layer (PagedAttention + FlashInfer integration), scheduler, KV cache manager, multi-process engine, OpenAI-compatible server, KV connector abstraction. **Does not own** a multi-node router (delegated to llm-d, Dynamo, AIBrix, Ray Serve, KServe).

**V1 architecture (default since mid-2025).** A near-rewrite. Chunked prefill is on by default and the scheduler unifies prefill, decode, prefix-cache hits, and speculation as a single `{request_id: num_tokens}` decision. Strict multi-process model: one API server, one EngineCore (scheduler + executor), N GPU workers, with zero-copy DMA between them. v0.14.0 turned async scheduling on by default (CPU prepare-inputs overlapping the GPU forward pass), with reported gains of 5% on dense LLMs and ~20% on Qwen2.5-VL-7B. PR #23569 ("Fully Overlap Model Execution") pushes this further.

**Disaggregation.** Connector abstraction (`KVConnectorBase_V1`); production-grade implementations include `NixlConnector`, `LMCacheConnectorV1`, `MooncakeConnector`, and `P2pNcclConnector`. The label is "experimental" but it runs in production at Meta and Hugging Face — the label is API churn, not stability.

**MoE / Wide-EP / hybrid.** Expert parallelism via `--enable-expert-parallel`. Llama 4 Scout/Maverick and Gemma 4 are first-class. Mamba/SSM hybrids (Jamba, Zamba, Granite-4) use a unified KV/state cache. The Feb 3, 2026 vLLM blog reports 26.2K prefill tokens/GPU/s and 10.1K decode tokens/GPU/s on GB200 NVL72 for DeepSeek-style MoE — 3–5× over H200, mostly from FP4 MoE weights and FlashInfer's TRTLLM-Gen GEMM.

**vLLM-Omni** (Nov 2025) decomposes any-to-any (text/audio/image/video) models into a stage graph with stage-wise disaggregation. Reports up to 91.4% job-completion-time reduction on Qwen3-Omni vs. monolithic.

**Releases:** v0.13 (Dec 2025), v0.18 (Mar 2026), v0.19 (Apr 3 2026), v0.20 (Apr 27 2026).

**Limitations.** PD-disagg API surface still churns; multi-node scheduling delegated; SSM kernel coverage lags attention; spec-decoding correctness with async scheduling still being hardened.

### SGLang

**Owns:** RadixAttention KV cache, Python-side scheduler (overlap + cache-aware), Rust router (sgl-router), structured-output stack (XGrammar default), end-to-end DeepSeek MLA + EP. Often fastest open engine on DeepSeek-class models.

**RadixAttention.** Token-level radix tree over KV pages with cache-aware scheduling that prioritizes requests with the longest shared prefix. Cache-hit rates of 50–99% on multi-turn workloads.

**sgl-router** (now SGLang Model Gateway). Rust binary; policies include `cache_aware`, `power_of_two`, `consistent_hashing`, `prefix_hash`, `bucket`. Headline numbers: 1.9× throughput and 3.8× cache hit rate vs. round-robin (v0.4). v0.5.x adds optimized radix tree and LoRA-aware routing.

**Zero-overhead overlap scheduler.** v0.4 delivered 1.1× over previous SGLang and 1.3× over baselines, with another 10–20% via overlap-scheduled speculative decoding.

**DeepSeek MLA.** SGLang has the most mature open MLA path. v0.3 reported 7× MLA speedup. Backends: FlashAttention3, FlashInfer, FlashMLA, CutlassMLA, TRTLLM-MLA, Triton. DP-attention shrinks per-worker KV cost.

**Large-scale EP.** May 2025 reference deployment: DeepSeek-V3 across 96 H100s (3-node prefill / 9-node decode), 52.3K input / 22.3K output tok/s/node — first open implementation to nearly match DeepSeek's own numbers.

**Confirmed at xAI/Grok.** SGLang is "fully adopted by xAI to support all inference needs of Grok during research and serving processes," running on 400k+ GPUs across the ecosystem. This is the most concrete public attribution of any frontier lab's serving engine.

**SGLang-Jax** (Oct 2025): TPU-native variant.

**Limitations.** Python scheduler bottlenecks on very small models; no first-party Kubernetes operator (compared to llm-d); multi-node deployment requires sgl-router as a separate process.

### TensorRT-LLM

**Owns:** AOT graph compiler (TRT engines), kernels (FlashInfer-based sampling, FlashMLA, custom attention), `trtllm-serve` server, plus a PyTorch backend that's now the default. Multi-instance hosting moves to Dynamo.

**PyTorch backend** since 0.17, now default. FP8 and NVFP4 quantization, FlashInfer sampling, request priority, FlexKV (disaggregated KV management), AutoDeploy beta. 2026 line built on `pytorch:25.12-py3` (PT 2.9.1, transformers 4.57.3, Triton 3.5.1).

**Disaggregation** built-in via TRT-LLM's own server, but recommended multi-node deployment goes through Dynamo.

**Limitations.** NVIDIA-only; engine build cycle still a friction point even with the PyTorch path; less idiomatic for rapid model iteration than vLLM/SGLang.

### NVIDIA Dynamo

**Owns:** multi-node orchestration. Components: GPU Resource Planner, Smart Router (KV-aware), Memory Manager (KV offload tiering), NIXL (KV transfer library). Sits on top of vLLM/SGLang/TensorRT-LLM. Replaces Triton Inference Server for generative models.

**KV-aware Smart Router.** Workers broadcast KV events (block insert/evict) over a gossip channel; router maintains a global radix tree. Per-incoming-request overlap score combines (a) decode load via active blocks and (b) prefill cost via newly-needed blocks. Cited gains: 20× faster TTFT and 4× lower E2E latency under congestion vs. uniform routing.

**NIXL.** Common API over NVLink/InfiniBand/RoCE/Ethernet/GPUDirect Storage/S3/UCX. Now used by vLLM's NixlConnector, LMCache, llm-d, and TRT-LLM. AWS announced NIXL-over-EFA support in March 2026.

**Numbers.** Up to 30× tok/s/GPU on DeepSeek-R1 671B on GB200 NVL72 vs. baseline. Dynamo 1.0 GA at GTC 2026 (Mar 16); advertised ~7× on Blackwell vs. without. GA adopters: AWS, GCP, Azure, AstraZeneca, Baseten, ByteDance, CoreWeave, Crusoe.

**Limitations.** Best on NVIDIA; runs above Kubernetes rather than as a CRD-native citizen (a niche llm-d explicitly fills); has its own controller that overlaps with cluster-native autoscalers.

### llm-d

**Owns:** Kubernetes-native operator + CRDs that turn vLLM into a disaggregated, multi-node, cache-aware service. Donated to the CNCF Sandbox on March 24, 2026 (backers: IBM, Red Hat, Google, CoreWeave, NVIDIA).

**What it builds on.** vLLM as the engine; Gateway API Inference Extension for L7 routing; KServe (LLMInferenceService) and standard k8s primitives.

**v0.5 (Feb 2026).** Hierarchical KV offload (GPU → CPU → filesystem) via the llm-d FS backend and vLLM's native offload interface; cache-aware routing that handles LoRA adapters; active-active HA; UCCL-based transport resilience; scale-to-zero autoscaling. Reported: ~3.1k tok/s/B200 decode (wide-EP) and up to 50k output tok/s on a 16×16 B200 prefill/decode topology, with order-of-magnitude TTFT reduction vs. round-robin.

**Production trace results** (KV-aware routing): +151% req/s, –99.66% mean TTFT, –35.6% mean E2E latency.

**vs. Dynamo.** Dynamo is engine-pluggable and runs *above* k8s; llm-d is k8s-native with vLLM as its engine. Many shops run both: Dynamo as orchestration in NVIDIA-only fleets, llm-d in heterogeneous or vendor-neutral clusters. KServe + llm-d is becoming a common shape.

### AIBrix

**Owns:** cost-efficient, vLLM-centric Kubernetes control plane. Request Router (TPM/RPM rate-limiting + fairness + workload isolation), SLO-driven GPU Optimizer for heterogeneous fleets, LLM-aware autoscalers, high-density LoRA management, prefix-aware load-aware routing, distributed KV cache. ByteDance project; arXiv 2504.03648; tutorialed at ASPLOS '25.

**Numbers.** Up to 79% P99 tail-latency improvement and up to 4.7× cost reduction in low-traffic windows (driven by dynamic LoRA loading + GPU optimizer). Distributed KV cache: +50% throughput, –70% latency. v0.6.0 (Mar 2026) is current.

**Niche vs. llm-d.** AIBrix focuses on cost optimization (LoRA density, heterogeneous GPU planning); llm-d focuses on disaggregated KV throughput. Not strictly competitive — both are k8s-native vLLM control planes.

### LMCache

**Owns:** KV cache layer external to the engine. Stores/extracts KV across GPU/CPU/disk/Redis, transfers across NVLink/RDMA/Ethernet, exposes a connector that plugs into vLLM and SGLang.

**Numbers.** Up to 15× throughput vs. vLLM alone on multi-round QA, document analysis, RAG (arXiv 2510.09665, Oct 2025).

**CacheBlend** (EuroSys '25 Best Paper). KV reuse for *non-prefix* tokens — naïve splicing is incorrect because attention scores depend on neighbors, but CacheBlend selectively recomputes attention layers most sensitive to context, accepting a small quality hit for substantial savings. Reports 2.2–3.3× TTFT reduction and 2.8–5× throughput at ~no quality loss. Ships in LMCache.

### Mooncake

**Owns:** KVCache-centric disaggregated runtime — Conductor (global scheduler), prefill cluster, decode cluster, KVCache pool spanning DRAM/SSD across the GPU cluster, Transfer Engine (the most reused piece). The serving platform behind Moonshot/Kimi.

**Paper.** FAST '25 Best Paper. 59–498% effective request-capacity gain vs. baselines under SLO; >100B tokens/day in production.

**Transfer Engine numbers.** Up to 87 GB/s on 4×200 Gbps RoCE; 190 GB/s on 8×400 Gbps RoCE — roughly 2.4× and 4.6× faster than TCP on the same hardware. Integrates with vLLM (`MooncakeConnector`), SGLang, and TensorRT-LLM.

**Significance.** Popularized "KV cache as a first-class disaggregated tier"; influenced Dynamo's Memory Manager and llm-d's hierarchical offload.

### Ray Serve / KServe

**Ray Serve.** Python-native model-serving in Ray; owns request routing, dynamic batching, autoscaling (queue-depth based), replica placement, multi-app orchestration. KubeRay (RayCluster + RayJob CRDs) plus Ray Serve LLM is a common LLM path. Anyscale published custom-routing recipes that cut TTFT ~60%. Ray 2.55 added explicit P/D disaggregation primitives.

**KServe.** k8s-native, CNCF incubating. v0.16 introduced `LLMInferenceService` with OpenAI-compatible streaming and multi-turn. KServe + llm-d is the mainstream cloud-native pairing. Roughly 66% of orgs reportedly run inference on Kubernetes.

### TGI (Text Generation Inference)

**Maintenance mode** as of 2025. HuggingFace has moved to a multi-backend approach where TGI wraps vLLM, TensorRT-LLM, and AWS Neuron. Still in production for HuggingChat, the HF Inference API, and Inference Endpoints. Frame TGI as a transitional system — its 2024 niche has been split between vLLM and HF's `transformers`.

### llama.cpp / Ollama

**llama.cpp.** Reference C/C++ inference; Apple Silicon, CUDA, ROCm, Vulkan, CPU; GGUF quantizations across virtually every consumer device. 73k+ stars. 2026 wins: KV-cache memory-efficiency improvements (notable for Gemma 4 long-context locally), draft-model speculation at 1.5–2×.

**Ollama.** UX layer over llama.cpp/GGML. Reportedly 52M monthly downloads in Q1 2026 (520× since Q1 2023). HuggingFace hosts ~135k GGUF models for this stack.

**Niche.** Local/edge serving. Not competitors to vLLM/SGLang for datacenter throughput; they own the edge.

### MAX (Modular)

End-to-end alternate stack: MAX Engine (compiler + runtime, Mojo GPU kernels) and MAX Serve. Vendor-neutral — targets NVIDIA, AMD, Apple silicon. 26.1 (early 2026) graduated the Python API to GA; 26.2 added FLUX.2 image-gen, B300 / Jetson Thor / DGX Spark / AMD RDNA support. Smaller community than vLLM/SGLang; most relevant for AMD or Apple targets.

### Friendli, MLC-LLM, lmdeploy

- **Friendli** — closed-source. Iteration batching (continuous batching at token granularity across mixed-SLO requests). Architecturally influential.
- **MLC-LLM** — Apache TVM compiler; cross-platform (iOS, Android, WebGPU, desktop CUDA/ROCm/Metal). The default for "ship LLM in an app or browser."
- **lmdeploy / TurboMind** (Shanghai AI Lab). Persistent batch scheduling (low latency variance), excellent quantized serving (W4A16, W8A8), 128K context stability. Recent 2026 comparisons put SGLang and lmdeploy roughly tied at ~16.2k tok/s on H100 vs. vLLM ~12.5k tok/s — workload-dependent.

### DeepSpeed-MII / FastGen

Mostly dormant relative to the field. Architectural ideas (Dynamic SplitFuse, blocked KV, continuous batching) were absorbed elsewhere — vLLM's chunked prefill is essentially a generalization. Worth mentioning as historical context, not as a 2026 production stack.

---

## Part II — By Component: Settled vs. Unsettled

### 1. Kernel layer

**Settled.**
- **FlashAttention 2** is the cross-vendor portable baseline (Ampere, consumer Blackwell SM120, AMD via Triton ports).
- **FlashAttention 3** (Hopper WGMMA + TMA + FP8) is the H100/H200 production default; FP8 path ~1.3 PFLOPS/s on H100. Well-integrated into vLLM, SGLang, and TensorRT-LLM.
- **FlashAttention 4** (April 22, 2026) is the new SOTA on Blackwell B200/GB200 — ~1,605 TFLOPS/s in BF16 (~71% utilization), 1.3× faster than cuDNN 9.13, 2.7× over the Triton equivalent, 2–3× over FA3. Tricks: software-emulated `exp()` via polynomial approximation on FMA units (Blackwell has more FMA than SFU throughput), and conditional softmax rescaling that skips when shift is too small to threaten stability. CuTeDSL-based — Triton couldn't express what FA4 needed. PyTorch's FlexAttention picked up an FA4 backend in the same window.
- **PagedAttention** (vLLM, SOSP 2023) won. Block-paged KV with on-demand allocation is the universal default in vLLM, SGLang, TGI, TensorRT-LLM, MLC.
- **FlashInfer** is the de facto kernel library. NVIDIA now publishes its TRT-LLM-derived inference kernels through FlashInfer; vLLM, SGLang, and MLC-Engine consume it. MLSys 2025 best paper.
- **MLA + FlashMLA** for DeepSeek-class models on Hopper — ~3,000 GB/s memory bandwidth and 580–660 TFLOPS on H800.
- **EAGLE-3, MTP, Medusa-2** for speculative decoding. EAGLE-3 abandons feature prediction for direct token prediction with multi-layer fused features, ~1.4× over EAGLE-2 at batch size 1.
- **DeepEP + DeepGEMM** for MoE. DeepEP saturates NVLink+RDMA with ~20 SMs in low-latency mode. DeepGEMM's grouped-GEMM (M-axis only, N/K fixed) matches MoE expert shapes. April 2026 release added Mega MoE (fused MoE with overlapped communication on Blackwell), FP4 indexer, FP8×FP4 GEMM.
- **FP8 quantization** (per-tensor, per-token, per-block — DeepSeek-V3 scheme). vLLM dispatches block-FP8 to DeepGEMM with batch-size-dependent kernel selection.
- **INT4 kernels.** Marlin (Ampere workhorse) and Machete (Hopper successor — Llama-3.1-70B at 5 req/s on a single H100 in vLLM 0.6.2+).
- **Hybrid SSM + attention** as a first-class citizen. Gemma 3 uses 5:1 sliding-window-to-global; Nemotron-H replaces 92% of attention layers with Mamba2 and reports up to 3× throughput vs. similarly-sized Transformers.

**Unsettled.**
- **SM120 (consumer Blackwell — 5090, RTX 6000 Pro)** lacks first-class FA3/FA4 builds as of March 2026; vLLM falls back to FA2 or FlashInfer FA2/CUTLASS for FlashMLA-style backends.
- **MLA outside Hopper.** FlashInfer/vLLM tracker (Mar 8, 2026) shows the FA-based BF16 MLA kernel exists but is SM120-specific; vLLM hasn't wired it through.
- **NVFP4 vs. MXFP4.** Two FP4 formats compete: NVFP4 (block size 16, two-level scaling, ~3.5× memory reduction vs. FP16 with <1% accuracy degradation, ~4× BF16 FLOPS on Blackwell) vs. MXFP4 (block size 32, simpler, OCP standard). NVFP4 wins by default; MXFP4 competitive with adaptive block scaling. The **E8M0** scale format has an outstanding accuracy issue (vLLM #37804) where it loses ~0.4–0.5 bits/layer of precision.
- **MoE FP4 GEMM kernel quality** still has a material gap between TRT-LLM-Gen, DeepGEMM, and CUTLASS-derived kernels (HuggingFace "TFLOPS Gap" post).
- **P-EAGLE** (vLLM 0.16.0) introduced parallel-draft speculation — up to 1.69× over vanilla EAGLE-3 on B200 — but tradeoffs vs. MTP per-model are still being characterized.
- **Triton-vs-CuTeDSL** at the upper bound on Blackwell. FA4 is the canary; the question is how much of the rest of the kernel set will follow.

### 2. Scheduler layer

**Settled.**
- **Continuous (iteration-level) batching** (Orca, OSDI 2022). Universal foundation. Modern implementations push GPU utilization from 30–60% (static batching) to 80–95%.
- **Chunked prefill** (Sarathi-Serve lineage). Default-on in vLLM V1; equivalent in SGLang and TensorRT-LLM. Decodes prioritized first, remaining `max_num_batched_tokens` budget filled with auto-chunked prefill.
- **Async scheduling / CPU-GPU overlap.** vLLM V1 (alpha Jan 2025, default mid-2025) — isolated `EngineCore` loop, persistent batch (diff-only updates), tokenization/multimodal/detokenization/HTTP streaming overlapped with the engine loop. SGLang's zero-overhead CPU scheduler (v0.4, Dec 2024) is the parallel innovation. Reported wins of 5% on dense LLMs to 20% on Qwen2.5-VL-7B.
- **Speculative decoding × scheduling.** vLLM V1's scheduler treats EAGLE/MTP/Medusa/draft as a normal step extension with variable accepted-token counts. SGLang keeps speculation entirely inside CUDA Graphs (in-graph MTP metadata for DSv4 day-0).
- **Prefix caching.** Universal. SGLang's RadixAttention (token-level radix tree, LRU at sub-block granularity) for tighter sharing on partial overlaps; vLLM V1's hash-based block reuse (default 16-token blocks, SHA-256 in 0.11+) for simpler O(1) lookup. Both deliver large TTFT reductions on 60%+ prefix-overlap workloads.
- **Memory management.** vLLM V1's default preemption is **RECOMPUTE**, not SWAP — recomputation has lower overhead in the V1 architecture because persistent batch / CUDA-graph machinery makes prefill cheaper, and swap-back across PCIe is expensive.
- **Constrained decoding.** XGrammar (CMU/MLC, MLSys 2025) is the default in vLLM, SGLang, TRT-LLM. Sub-40 µs/token via adaptive token-mask cache (PDA parsing + cached partial masks). vLLM V1 is scheduler-aware so masking happens off the kernel critical path. Outlines is the fallback for FSM-only / custom-regex cases.

**Unsettled.**
- **Priority and SLO-aware scheduling** is the most active research front. The 2025–2026 cohort: **SOLA** (MLSys 2025, state-aware), **JITServe** (Apr 2025, imprecise-info-aware), **AdaServe** (CMU, EuroSys 2026, multi-SLO with SLO-aware speculative decoding), **PROSERVE** (Dec 2025, joint priority + SLO), **FairBatching** (Oct 2025, abandons decode-first; up to 2.29× TTFT-tail improvement), **SLICE** (Oct 2025, edge utility maximization), **QLLM** (EuroMLSys 2025, priority-aware preemption). None has been broadly adopted upstream — the default in vLLM/SGLang is still "decode-priority + FCFS for prefill"; production teams build priority on top via routing layers.
- **The "swapping cliff."** A request that has generated thousands of tokens, when evicted, pays a re-prefill penalty potentially 15–20× its decode latency. Operators mitigate via high `gpu_memory_utilization` (0.92–0.95), prefix caching to recover most recompute work, preemption budgets that reserve headroom, and admission control at the router. SGLang's HiSparse CPU-extended KV (DSv4) — overflow KV to pinned host memory rather than discard — is one of the more interesting recent ideas.
- **Aggressiveness of speculation under backpressure.** AdaServe's contribution is precisely making speculation depth SLO-aware. No agreed recipe.
- **CFG / recursive grammar corner cases** in constrained decoding — XGrammar still falls back to Outlines.

### 3. Routing and load balancing

**Settled.**
- **State-aware gateways have replaced dumb HTTP load balancers.** KubeAI on MI300X reports 57× faster response and ~2× throughput on identical hardware once cache pressure is the bottleneck. vLLM Router cites ~25% over llm-d's scheduler and ~2× over a vanilla k8s Service LB on agentic traces.
- **KV-aware with a load-balance fallback** is the convergent best practice. SGLang (`cache-threshold` + `balance-abs/rel-threshold`), Dynamo (overlap score + load band), and llm-d (EPP) all reach the same shape independently. Pick the highest-overlap worker if its load is within an absolute and relative threshold of the cluster mean; otherwise pick least-loaded.
- **Approximate prefix trees on the router** are good enough. SGLang maintains an approximate radix tree per worker (built from past requests) on the router to avoid synchronous RPCs on the request path. Dynamo gets exact state via worker-broadcast KV events on a gossip channel; both work in production.
- **The Gateway API Inference Extension (GAIE)** is the upstream Kubernetes standard. Adds `InferencePool` and `InferenceModel` CRDs and uses Envoy `ext_proc` for the EPP. Implementations: Envoy Gateway, kgateway (Solo.io), GKE Gateway, Kong (since late 2025). The 2026 default is "Envoy/kgateway as data plane + your scheduler of choice (llm-d EPP / Dynamo Router / sglang-router) as the EPP."
- **The strategy-by-workload table.** Round-robin only wins for symmetric loads with no prefix sharing. Least-loaded wins for heterogeneous lengths with no prefix structure. Prefix-aware wins on chat/RAG/agents. KV-aware wins on long-context multi-turn and disaggregated fleets. RR is now considered a misconfiguration for chat workloads.

**Unsettled.**
- **Tenant fairness composed with KV-aware routing.** KV-awareness pulls requests toward whichever worker has the prefix; tenant fair-share pulls toward whichever has token budget. Production resolves this hierarchically (admission control by tenant first, KV-aware within the admitted pool). "Token Management in Multi-Tenant AI Inference Platforms" (arXiv 2603.00356) and "Dual-Pool Token-Budget Routing" (arXiv 2604.08075) propose debt-based fair-share and short/long-context pool splitting, but no scheme is standard.
- **SLO-aware routing.** QLM (SoCC 2025) and SLICE use continuous-batching statistics to estimate Request Waiting Time tightly enough to honor split SLOs (interactive ≤500 ms TTFT, batch ≤30 s) on a shared fleet — up to 35× SLO-attainment improvement. Not yet a default in any open router.
- **Gossip-broadcast vs. router-side approximate state** as the right state-sync model at large fleet sizes. Open question above ~512 workers.
- **LoRA-aware routing.** llm-d's EPP and SGLang's router both handle LoRA, but the right cost model for "load LoRA on cold worker" vs. "route to warm-but-busy worker" is not standardized.

### 4. KV cache management

**Settled.**
- **The 4-tier hierarchy** is the industry standard frame, formalized by NVIDIA's CMX / ICMSP at CES 2026: G1 GPU HBM (ns), G2 system DRAM (µs, ~10× larger), G3 local/rack NVMe (~100 µs, 100× larger; CMX puts BlueField-4 in front for RDMA-accelerated NVMe), G4 networked object/file (ms, petabyte-scale).
- **Block-level hashing (vLLM)** vs. **token-level radix tree (SGLang)** are equivalent in spirit — vLLM's hash table is a radix tree at block granularity; SGLang's tree is often hash-sharded for distributed lookup. Both work.
- **LMCache** is the standard external KV layer. Hierarchical offload, NIXL transport, integration into vLLM Production Stack. Up to 15× throughput vs. built-in caching on multi-round QA, document analysis, RAG.
- **CacheBlend** (EuroSys '25 Best Paper) ships in LMCache. Selective recomputation of attention layers most sensitive to context recovers correctness for non-prefix KV reuse with small quality hit. 2.2–3.3× TTFT, 2.8–5× throughput.
- **Mooncake Store + Transfer Engine** as the reference for global KV pool + unified data-movement library. Joined PyTorch ecosystem Feb 2026; FlexKV (Tencent + NVIDIA) integrated against it.
- **AIBrix's L1 (DRAM, in-engine) + L2 (remote, cross-engine) KVCache framework** with PrisDB and EIC backends — cross-engine reuse claim of +50% throughput, –70% latency.
- **llm-d native KV offload to any filesystem** via vLLM's offload interface.
- **Application-tagged priority** (TensorRT-LLM exposes priority/duration attributes per block; system prompts get pinned).

**Unsettled.**
- **Eviction policy.** Pure LRU is now considered insufficient. Frequency-aware (GDFS-style: `clock × freq × cost`), FLOP-aware (weight blocks by prefill FLOPs they save — vLLM RFC #23641 reports up to 219.7% P95 wins on SWEBench), priority-tagged, and cache-aware-with-LRU-fallback hybrids all compete. USENIX ATC '25 "KVCache Cache in the Wild" confirms workload-aware policies dominate LRU on multi-tenant traces, but no single algorithm has won.
- **KV compression for reasoning models.** kvpress (NVIDIA) productized H2O, StreamingLLM, SnapKV, MiniKV (2-bit pyramid KV), DynamicKV (layer-aware adaptive retention), DuoAttentionPress (retrieval vs. streaming heads), ChunkKV, KV Cache Transform Coding (ICLR 2026, inverse-projection layer-by-layer decompression). But "Hold Onto That Thought: Assessing KV Cache Compression on Reasoning" (OpenReview) shows degradation on long-CoT — there is no agreed Pareto-optimal scheme for reasoning workloads.
- **Generalized non-prefix reuse** in production. CacheBlend works; the active vLLM RFC #25672 proposes per-chunk or per-token reuse beyond prefix-complete tokens. Quality safety is open.
- **Cross-model KV reuse.** DroidSpeak (KV cache sharing across LLMs with different weights) and KVComm (online cross-context KV-cache communication for multi-agent systems, arXiv 2510.12872) are research-stage. No productization.
- **Cache hit rate stability under bursty multi-tenant traffic.** Public benchmarks rarely capture cache-thrashing regimes that break in production.

### 5. Disaggregation (prefill / decode split)

**Settled.**
- **The canon: DistServe → Splitwise → Mooncake.** DistServe (OSDI '24) formalized "goodput" as throughput subject to per-phase SLOs (TTFT for prefill, TPOT for decode); 7.4× more requests / 12.6× tighter SLOs by separating phases. Splitwise (ISCA '24) added the heterogeneous-hardware angle (prefill on H100, decode on A100) for 2.35× throughput per cost budget. Mooncake (FAST '25 Best Paper) is the production-scale instance.
- **NIXL is the de facto transfer plane.** Vendor-agnostic, abstracts UCX, libfabric, EFA, RDMA, GPUDirect storage, NVMe-of behind a non-blocking API with dynamic metadata exchange. Used by Dynamo, TensorRT-LLM, vLLM, LMCache. AWS announced NIXL-over-EFA in March 2026.
- **RDMA is non-negotiable.** ~98 s TTFT with TCP vs. ~200–500 ms with RDMA — a 200–500× gap. Within node: NVLink. Across nodes: IB or RoCEv2. GDRCopy used by host proxies to poll GPU progress before triggering transfers.
- **Layer-by-layer streaming** (Mooncake's pattern): as each transformer layer's KV is produced during prefill, push to the decoder, overlapping compute with transfer. Used by Dynamo (pull) and vLLM NixlConnector (both push and pull).
- **Production state.** vLLM disaggregated prefilling labeled "experimental" but runs at Meta and HuggingFace (the label is API churn, not stability). SGLang's `--disaggregation-mode` is first-class — 96-H100 DeepSeek-R1 deployment (3 prefill / 9 decode nodes) is the canonical reference. llm-d has PD as a first-class deployment mode. Dynamo's disaggregated router decides per-request whether to run prefill locally or push it to a remote prefill worker via a global prefill queue.
- **The dispatch heuristic.** Disaggregation pays off above ~16–32 GPUs and for long-context / document workloads. Below 8 GPUs, co-location with chunked prefill wins. Append-prefill (small new tokens in multi-turn) should stay local, not be disaggregated.

**Unsettled.**
- **Disaggregation vs. chunked prefill** as the right architecture per workload. Chunked prefill (interleave 8K-token chunks of prefill with decode steps on a single node) controls TBT without paying KV-transfer cost, but adds a quadratic KV-load cost as prefill grows (bad for very long contexts). **NanoFlow** (OSDI '25) argues *against* disaggregation: exploit intra-device parallelism with nano-batches, 1.91× throughput vs. SOTA, 50–72% optimal compute utilization. **DuetServe** (Nov 2025) and **TaiChi** (arXiv 2508.01989) propose unified architectures that look like aggregation under tight TTFT and disaggregation under tight TPOT. **FlexInfer** (MLSys '25) extends to dynamic per-request policy. No single design has won.
- **KV transfer format standardization.** vLLM, Dynamo, SGLang each have their own; NIXL standardizes the wire but not the in-memory layout.
- **Pull vs. push semantics.** Push minimizes decoder wait; pull throttles to decoder readiness but adds half a round-trip. Production systems support both; no consensus on which to default to.
- **Disaggregated multimodal.** vLLM has a disaggregated encoder (ViT separate from LLM) and is exploring "speculative prefill," but the multimodal stage graph (vLLM-Omni) is still maturing.
- **Kubernetes-RDMA integration** is brittle. The RoCE netdev must be exposed inside the pod's network namespace (just exposing `/dev/infiniband` is insufficient); NVLink can't be used between pods because of process-isolation/MIG boundaries.

### 6. Cross-cutting: large-MoE expert parallelism, pipeline parallelism, DP attention

**Settled.**
- **Wide EP** (32+ GPUs per inference instance) is mandatory for trillion-parameter MoEs (DeepSeek V3/V4, Kimi K2). Economic reason: wide EP unlocks larger per-expert batch sizes, the dominant lever on cost per token. DeepEP is the underlying transport (NVSHMEM all-to-all); NIXL-EP is the emerging NVIDIA alternative.
- **DP attention** (data-parallelize attention while keeping FFN tensor-parallel). For MLA architectures, KV cache lives only on one DP shard rather than being replicated across TP ranks — much larger batch sizes. SGLang and Dynamo both support it; SGLang's Q2 2026 roadmap includes a DP-attention refactor and "Distributed Weight Data Parallelism (DWDP)" for sparse MoEs.

**Unsettled.**
- **Reliability of wide EP.** Blast radius scales with EP-group size. **Elastic EP** (LMSYS, March 2026) maintains redundant experts and reroutes tokens around failed experts on the fly. Becoming mandatory for production reliability but no agreed-upon redundancy ratio.
- **Pipeline parallelism in serving.** Uncommon — bubbles waste GPUs and bubble size scales with batch heterogeneity. Used when (a) model + KV doesn't fit even on a single TP group, (b) inter-node bandwidth is too low for all-reduce-heavy TP, or (c) million-token contexts where the prefill pipeline is genuinely beneficial. SGLang's chunked-pipeline (Jan 2026) reports 67.9% TTFT reduction with 82.8% strong-scaling efficiency on trillion-parameter ultra-long-context workloads. **DynaPipe** and **PipeLive** handle live PP reconfiguration without halting inference but the right granularity is unsettled.
- **EP topology limits.** Per-GPU EP (one expert per GPU at the limit) maximally parallelizes but forces all-to-all bandwidth dependency. The right balance vs. expert grouping is workload- and hardware-dependent.

---

## Part III — Closed-Source Systems: What's Public, What's Speculated

Confidence labels: **[Confirmed]** = on-record statements, docs, or papers; **[Credible]** = strong indirect evidence (job posts, post-mortems, partner announcements); **[Speculation]** = informed guess; **[Rumor]** = unverified.

### Anthropic (Claude)

**Hardware fleet [Confirmed].** Heterogeneous fleet of AWS Trainium2 (and Trainium3 ramping in 2026), Google TPUs (v5e/v6e/v7), and NVIDIA GPUs. Anthropic's job postings explicitly mention Claude is served "across GPUs, TPUs, and Trainium" with a deployment orchestrator across "thousands of GPU, TPU, and Trainium chips." Public capacity figures: 5 GW of AWS capacity (1 GW Trainium2/3 by end-2026), up to 1M TPUs / >1 GW of Google capacity, 3.5 GW Broadcom-Google TPU deal in 2027.

**Kernel stack [Credible/Speculation].** Anthropic hires TPU Kernel Engineers explicitly for "designing and optimizing kernels for the TPU." The September 2025 post-mortem confirmed Claude's softmax/sampling path runs through XLA:TPU and exposed that `xla_allow_excess_precision` was silently promoting bf16 ops to fp32, breaking top-k consistency — direct confirmation that production Claude is compiled through XLA on TPUs. On Trainium, almost certainly AWS Neuron compiler with custom NKI kernels. On GPU, opaque; Sholto Douglas (Anthropic) has publicly described his work as "designing a good model for inference, and making the model and the surrounding system faster" — strongly implying an in-house serving stack rather than vanilla vLLM.

**Prompt caching and KV hierarchy [Confirmed pricing, Speculated mechanism].** Two cache TTLs: 5-minute (1.25× write multiplier) and 1-hour (2× write), reads at 0.10×. Pricing structure is a strong hint at a tiered hierarchy: 5-min likely HBM-resident on the assigned shard (cheap to write, expires when KV pages get evicted under pressure); 1-hour likely spills to host DRAM or NVMe-backed remote KV store (justifying the 2× write penalty for materialization). Hierarchical cache invalidation (`tools → system → messages`) matches a prefix-tree (radix) design conceptually similar to RadixAttention, though no public statement that Anthropic uses SGLang.

**Disaggregation and 1M context [Speculation].** With 1M context now GA on Sonnet 4.6 and Opus 4.6, and reported cold-start latencies of 60–90 s at 1M tokens, P/D disaggregation is almost certainly in play: prefill on high-FLOP shards, decode on memory-bandwidth-optimized shards. The Trainium2 high-HBM-per-dollar profile makes it well-suited for the decode-heavy phase.

**Batch API [Confirmed behavior, Speculated mechanism].** 50% discount, 24-hour SLA, 29-day result retention. Almost certainly a separate scheduling lane that fills off-peak gaps and packs much larger batch sizes. No public statement that Batch runs on a physically separate cluster.

**Reliability signal [Confirmed].** April 2026 ten-hour outage and ongoing elevated-error incidents suggest the multi-cloud orchestrator (across AWS, GCP, Azure) has cross-region failover gaps — consistent with "Engineering Manager, Cloud Inference Azure/AWS" job postings still being open.

### OpenAI

**Hardware [Credible].** Primary fleet is Microsoft Azure NVIDIA GPUs (H100/H200, ramping to GB200 NVL72 racks). Stargate program with Oracle adds 4.5 GW of additional capacity. NVIDIA published 1.5M tokens/sec on a single GB200 NVL72 rack for `gpt-oss-120b` — strong evidence GB200 is the target deployment for production reasoning models. The NVL72 72-GPU NVLink domain is uniquely suited to large-MoE inference (Blackwell's all-to-all bandwidth handles MoE expert routing).

**Serving stack [Speculation/Rumor].** Closed-source and fully custom. **Not** vanilla vLLM. OpenAI authored Triton (the kernel language); their stack credibly uses Triton kernels, custom CUDA, and likely a fork or in-house equivalent of paged attention, possibly with disaggregated prefill/decode similar in concept to Dynamo (which OpenAI does not publicly acknowledge using). The 7,500-node Kubernetes paper is dated, but the coscheduling-plugin pattern they described is still the public architecture for batch-style scheduling.

**Reasoning model serving (o3/o4) [Credible/Speculation].** The `reasoning.effort` parameter varies generated-token count by 5–10×. This breaks classical continuous-batching SLOs: a high-effort request may decode for several minutes while neighbors finish in seconds. Credible speculation: o-series traffic is routed to a separate scheduling pool with reasoning-aware admission control (longer per-request KV budgets, looser TTFT SLOs, tighter decode-throughput SLOs). Private chain-of-thought tokens are billed but not surfaced — they live in the same KV cache as visible output.

**Prompt caching [Confirmed].** Auto-enabled for prompts ≥1024 tokens, with `cached_tokens` in `usage.prompt_tokens_details`. Reads at 0.25–0.50× depending on model. **No write fee** (unlike Anthropic), suggesting OpenAI's cache is purely opportunistic and HBM/DRAM-resident on the assigned shard rather than a persisted multi-tier store.

**Realtime API [Confirmed].** Single multimodal model handling speech-to-speech without STT→LLM→TTS chaining; WebRTC/WebSocket/SIP transport; server-side VAD; preserves audio prosody through inference. Requires extremely low-latency token-by-token decode plus an audio decoder pipeline pinned to the same GPU as the LLM — operationally distinct from text inference.

**Batch API [Confirmed mechanism, Speculated routing].** 50% discount, 24h window. Most credible read: same physical fleet, separate priority queue, much larger batch sizes possible because TTFT SLO is relaxed.

### Google DeepMind (Gemini)

**Hardware and stack [Confirmed].** TPU-native. Google Cloud explicitly states JetStream is "based on the same inference stack used to serve Gemini models." Eighth-generation TPU split into TPU 8t (training) and TPU 8i (inference) at Google Cloud Next 2026, with TPU 8i claiming up to 80% perf-per-dollar improvement over Ironwood (TPU v7) for low-latency MoE inference. Pathways + JAX scale across pod boundaries via the new Virgo network; near-linear scaling to 1M chips in a single logical cluster.

**Serving software [Confirmed].** Pathways (asynchronous distributed dataflow, arXiv 2203.12533) is the orchestrator; JetStream (continuous batching, KV optimizations, quantization) is the engine; MaxText is the JAX model implementation; XLA is the compiler. Internal Gemini serving is closed-source, but its public siblings (JetStream + MaxText + Pathways on GKE) are widely believed to be the same architecture, repackaged for customers.

**Long context (1M–2M) and caching [Confirmed].** Context caching gets 90% read discount on Gemini 2.5+. Cache TTL is user-configurable (default 1h), and Google bills storage hourly per million cached tokens — explicit evidence that Gemini's cache is materialized on persistent storage, not just HBM. More transparent than Anthropic's caching cost model.

**Reasoning serving [Speculation].** Gemini 3 Deep Think uses long thinking traces; Google has not published serving details. Pathways' fault-tolerant design and TPU pod elasticity likely make deep-thinking requests easier to migrate/preempt across slices than on GPU clusters.

### xAI (Grok)

**Hardware [Confirmed].** Colossus in Memphis: 555,000 GPUs (mix of H100, H200, B200) at 2 GW after January 2026 Phase 3 expansion; 1M-GPU roadmap; third site ("MACROHARDRR") in Mississippi.

**Serving stack [Confirmed].** **xAI uses SGLang** as its primary inference engine. SGLang's own materials and multiple independent sources state it is "fully adopted by xAI to support all inference needs of Grok during research and serving processes," with SGLang now running on 400,000+ GPUs across the ecosystem and xAI/Grok cited as the flagship. The most concrete public attribution of any frontier lab's serving engine. RadixAttention is well-suited to Grok's heavy use of long system prompts and X-platform context injection.

**Reliability [Confirmed].** Repeated 2026 outages and "high demand" errors throughout the year — capacity is the bottleneck more than software, consistent with xAI building hardware faster than serving infrastructure can be tuned.

### Meta

**Hardware [Confirmed].** Hybrid GPU + MTIA fleet. MTIA v3 "Iris" (3nm TSMC, 8× HBM3E, >3.5 TB/s bandwidth, 8×8 matrix array) entered broad deployment in early 2026 across Grand Teton (Artemis) and Santa Barbara (Iris 1U) servers. Four further MTIA generations (300/400/450/500) announced; MTIA 450 doubles HBM bandwidth specifically for GenAI inference. Analysts estimate 35%+ of Meta's inference fleet on MTIA by end of 2026.

**Software [Confirmed/Credible].** Meta uses FBGEMM for FP8/INT4 quantized inference of Llama on internal serving paths. Meta is a top production user of vLLM with disaggregated prefill — vLLM's docs explicitly cite Meta as running disaggregated prefill in production despite the "experimental" label. Internal Llama traffic on MTIA: custom PyTorch + Triton + FBGEMM serving path. On GPU, vLLM derivatives are likely.

### Cross-cutting

- **Are closed providers using vLLM/SGLang under the hood?** xAI: SGLang [Confirmed]. Meta: vLLM, partially [Confirmed]. Google: No (different lineage entirely). Anthropic: almost certainly custom [Speculation] — TPU/Trainium/GPU heterogeneity makes vLLM untenable as a single stack. OpenAI: custom [Credible] — depth of reasoning-model SLO requirements makes vanilla vLLM improbable, though Triton kernels likely inform their kernels.
- **Hardware distribution.** GPU-dominant: OpenAI, xAI, Meta (training). TPU-dominant: Google (entirely); Anthropic (significant fraction, growing). Trainium-dominant: Anthropic (only frontier lab using Trainium in production). Custom ASIC: Meta (MTIA).
- **Reasoning serving** is the regime that breaks classical inference SLOs. A single request may consume 10× more output tokens than non-reasoning, with high variance. Likely industry pattern: separate scheduling pool, longer KV budgets, decode-throughput-optimized hardware (memory-bandwidth-bound). Dynamo and GB200 NVL72 are explicitly marketed for this case; OpenAI o-series almost certainly runs on NVL72 racks.
- **Prompt caching → memory hierarchy.** Anthropic 5-min (1.25× write): HBM-resident, evicted under pressure. Anthropic 1-hour (2× write): host DRAM or NVMe-backed KV store. OpenAI (no write fee): opportunistic HBM caching. Gemini (90% read discount, hourly storage billing): persisted at the cache-control boundary, likely TPU HBM and/or host-side fast storage with explicit lifetime.
- **Batch API mechanics.** Most credible reading across providers: same physical fleet, separate priority queue, much larger batch sizes possible because TTFT SLO is relaxed to 24h. The 50% discount roughly matches the difference between online-batch and offline-batch GPU economics. No public evidence of physically separated batch clusters.

---

## Part IV — Research Ahead of Implementation

Notes on directions that have papers or prototypes but are not yet productized in mainstream open-source stacks. Worth tracking but not deployable today.

**Scheduling.**
- **AdaServe** (CMU, EuroSys 2026) — multi-SLO serving with SLO-aware speculative-decoding depth.
- **PROSERVE** (Dec 2025) — unified multi-priority scheduling jointly handling SLO diversity and client priority.
- **FairBatching** (Oct 2025) — abandons decode-first orthodoxy; reclaims compute from decode bursts to serve prefill surges. Up to 2.29× TTFT-tail improvement.
- **QLM** (SoCC 2025) and **SLICE** (Oct 2025) — gateway-level Request Waiting Time estimators using continuous-batching statistics. Honor split SLOs (interactive ≤500 ms, batch ≤30 s) on a shared fleet — up to 35× SLO-attainment improvement.
- **QLLM** (EuroMLSys 2025) — priority-aware preemptive scheduling with per-expert FIFO queues for MoE.
- **NanoFlow** (OSDI '25) — argues *against* disaggregation; intra-device parallelism via nano-batches gives 1.91× over SOTA at 50–72% optimal compute utilization.
- **DuetServe** (Nov 2025) and **TaiChi** (arXiv 2508.01989) — unified prefill+decode architectures that smoothly interpolate between aggregation (tight TTFT) and disaggregation (tight TPOT).
- **FlexInfer** (MLSys '25) — dynamic per-request P/D policy.

**KV cache.**
- **Generalized non-prefix KV reuse** (vLLM RFC #25672) — per-chunk or per-token reuse beyond prefix-complete tokens, building on CacheBlend's selective recomputation.
- **MiniKV** (ACL 2025 Findings) — pyramid KV with 2-bit sub-channel key + per-token value quantization.
- **DynamicKV** (EMNLP 2025 Findings) — layer-aware adaptive retention vs. layer-uniform budgets of H2O/SnapKV.
- **DuoAttentionPress** — separates retrieval heads (no compression) from streaming heads.
- **KV Cache Transform Coding** (ICLR 2026) — inverse-projection layer-by-layer decompression that begins generation early.
- **KVComm** (arXiv 2510.12872) — online cross-context KV-cache communication for multi-agent systems.
- **DroidSpeak** (arXiv 2411.02820) — KV cache sharing across LLMs with different weights.
- **FLOP-aware eviction** (vLLM RFC #23641) — score blocks by prefill FLOPs they save; up to 219.7% P95 wins on SWEBench.
- **"Hold Onto That Thought"** (OpenReview) — assesses KV compression on reasoning quality; documents long-CoT degradation. No agreed Pareto-optimal scheme for reasoning models.

**Routing / multi-tenant.**
- **Token-pool fair-share** (arXiv 2603.00356) — token pools as schedulable resources, decomposing capacity into throughput, KV cache, and concurrency, with debt-based fair-share to converge tenants over time.
- **Dual-Pool Token-Budget Routing** (arXiv 2604.08075) — split fleet into short-context and long-context pools, route by EMA-learned bytes-to-token estimate; 31–42% GPU-hour savings.
- **Predicted-latency ML balancers** in llm-d (experimental) — gateway-side latency prediction.

**Pipeline / topology.**
- **DynaPipe** and **PipeLive** (arXiv 2604.12171) — live pipeline-parallel reconfiguration without halting inference. Open question: right granularity.
- **Helix** (ASPLOS '25) — serving LLMs over heterogeneous GPUs and network via max-flow.
- **TAPAS** (ASPLOS '25) — topology-aware placement.
- **MoE-Lightning** (ASPLOS '25) — MoE serving optimizations.

**Speculative decoding.**
- **Self-speculation via early-exit** — research-stage; not productized.
- **P-EAGLE** (vLLM 0.16.0) — parallel-draft generation in a single forward pass; 1.69× over EAGLE-3 on B200. Productized but tradeoffs vs. MTP per model still being characterized.

**Hardware-software co-design.**
- **NVIDIA CMX / ICMSP** (CES 2026) — BlueField-4-fronted RDMA-accelerated NVMe as G3 KV tier. Hardware available; software integration patchy.
- **TPU 8t / 8i** split (Google Cloud Next 2026) — inference-optimized TPU 8i; ecosystem (JetStream, MaxText, Pathways) catching up.
- **MTIA v3 Iris** — Meta's third-gen accelerator. Tightly integrated with internal serving; FBGEMM is the kernel surface.

---

## Settled vs. Unsettled — Summary Table

| Area | Settled | Still Moving |
|---|---|---|
| Attention kernel | FA2 fallback; FA3 on Hopper; PagedAttention paged KV | FA4 production rollout; SM120 support; FlashInfer vs. bespoke |
| MLA | DeepSeek's MLA + FlashMLA on Hopper | MLA outside Hopper; sparse-attention (DSA) variants |
| Hybrid SSM | Hybrid as first-class in vLLM | Best mixing ratio; SSM-specific scheduling |
| Speculation | EAGLE-3, MTP, Medusa-2 in production | P-EAGLE parallel drafting; SLO-aware speculation |
| MoE | DeepEP + DeepGEMM + Wide-EP | FP4 MoE GEMM quality gap; EP topology limits |
| Quantization | FP8 (per-tensor/per-token/per-block); INT4 (Marlin/Machete) | NVFP4 vs. MXFP4; E8M0 accuracy; QAD adoption |
| Kernel DSL | Triton everywhere; CUTLASS for production GEMM | CuTeDSL closing the gap on Blackwell |
| Continuous batching | Iteration-level scheduling | — |
| Chunked prefill | Default in vLLM V1, SGLang | — |
| Async scheduling | vLLM V1, SGLang zero-overhead | Model Runner V2 evolution |
| Priority / SLO | — | SOLA, AdaServe, PROSERVE, FairBatching all competing |
| Prefix caching | Universal | RadixAttention vs. hash-based scheduling integration |
| Memory mgmt | RECOMPUTE preemption in V1 | Swapping cliff; CPU-extended KV (HiSparse) |
| Constrained decoding | XGrammar default; scheduler-aware in V1 | Recursive/CFG corner cases; fallback to Outlines |
| Routing | KV-aware with load-balance fallback; GAIE upstream | Tenant fairness × KV-aware routing; SLO-aware routing; LoRA cost models |
| KV hierarchy | 4-tier (HBM/DRAM/NVMe/networked); LMCache + Mooncake patterns | Eviction policy (LRU vs. FLOP-aware vs. priority); compression for reasoning; cross-model reuse |
| Disaggregation | NIXL transport; layer-by-layer streaming; first-class in SGLang/llm-d/Dynamo | Disagg vs. chunked-prefill dispatch; pull vs. push defaults; KV layout standardization |
| Wide EP | DeepEP transport; mandatory for trillion-param MoE | Elastic EP redundancy ratios; per-GPU EP topology limits |
| Pipeline parallelism | Static config baseline | Dynamic reconfiguration granularity |

---

## Sources

### Engines and orchestration

- [vLLM V1: A Major Upgrade to vLLM's Core Architecture (Red Hat)](https://developers.redhat.com/articles/2025/01/28/vllm-v1-a-major-upgrade-vllms-core-architecture)
- [Inside vLLM (vLLM Blog)](https://blog.vllm.ai/2025/09/05/anatomy-of-vllm.html)
- [Disaggregated Prefilling (vLLM docs)](https://docs.vllm.ai/en/latest/features/disagg_prefill/)
- [Hybrid Models in vLLM (PyTorch blog)](https://pytorch.org/blog/hybrid-models-as-first-class-citizens-in-vllm/)
- [vLLM-Omni blog](https://vllm-project.github.io/2025/11/30/vllm-omni.html)
- [Driving vLLM WideEP and Large-Scale Serving Toward Maturity on Blackwell (vLLM)](https://blog.vllm.ai/2026/02/03/dsr1-gb200-part1.html)
- [vLLM Router release blog](https://blog.vllm.ai/2025/12/13/vllm-router-release.html)
- [SGLang RadixAttention (LMSYS blog)](https://www.lmsys.org/blog/2024-01-17-sglang/)
- [SGLang v0.4 zero-overhead scheduler](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4/)
- [SGLang large-scale EP on 96 H100s](https://www.lmsys.org/blog/2025-05-05-large-scale-ep/)
- [SGLang Model Gateway docs](https://docs.sglang.io/advanced_features/router.html)
- [SGLang Elastic EP (LMSYS, March 2026)](https://www.lmsys.org/blog/2026-03-25-eep-partial-failure-tolerance/)
- [SGLang DeepSeek-V4 Day 0 (LMSYS)](https://www.lmsys.org/blog/2026-04-25-deepseek-v4/)
- [TensorRT-LLM PyTorch backend](https://nvidia.github.io/TensorRT-LLM/torch.html)
- [TensorRT-LLM disaggregated serving](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog5_Disaggregated_Serving_in_TensorRT-LLM.html)
- [NVIDIA Dynamo announcement](https://developer.nvidia.com/blog/introducing-nvidia-dynamo-a-low-latency-distributed-inference-framework-for-scaling-reasoning-ai-models/)
- [Dynamo 1.0 production blog](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready/)
- [Dynamo Router docs](https://docs.nvidia.com/dynamo/latest/router/README.html)
- [Dynamo disaggregation design docs](https://docs.nvidia.com/dynamo/v-0-7-1/design-docs/disaggregated-serving)
- [llm-d homepage](https://llm-d.ai/)
- [llm-d announce](https://llm-d.ai/blog/llm-d-announce)
- [llm-d v0.5 blog](https://llm-d.ai/blog/llm-d-v0.5-sustaining-performance-at-scale)
- [llm-d native KV offload to filesystem](https://llm-d.ai/blog/native-kv-cache-offloading-to-any-file-system-with-llm-d)
- [llm-d Inference Scheduling guide](https://llm-d.ai/docs/guide/Installation/inference-scheduling)
- [llm-d joins CNCF (March 2026)](https://lucaberton.com/blog/llm-d-cncf-kubernetes-distributed-inference-2026/)
- [Red Hat: KV cache aware routing with llm-d](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference)
- [Red Hat: Scaling DeepSeek MoEs with vLLM + llm-d Wide EP](https://developers.redhat.com/articles/2025/09/08/scaling-deepseek-style-moes-vllm-and-llm-d-using-wide-ep)
- [AIBrix paper (arXiv 2504.03648)](https://arxiv.org/html/2504.03648v1)
- [AIBrix architecture](https://aibrix.readthedocs.io/latest/designs/architecture.html)
- [AIBrix v0.4.0 release](https://aibrix.github.io/posts/2025-08-04-v0.4.0-release/)
- [HuggingFace TGI multi-backend](https://huggingface.co/blog/tgi-multi-backend)
- [Modular MAX](https://www.modular.com/max)
- [Friendli](https://friendli.ai/why-friendliai)
- [MLC-LLM](https://github.com/mlc-ai/mlc-llm)
- [llama.cpp repo](https://github.com/ggml-org/llama.cpp/)
- [Local LLM 2026 benchmarks](https://dev.to/pooyagolchian/local-ai-in-2026-ollama-benchmarks-0-inference-and-the-end-of-per-token-pricing-32e7)
- [vLLM/SGLang/lmdeploy 2026 comparison](https://blog.premai.io/vllm-vs-sglang-vs-lmdeploy-fastest-llm-inference-engine-in-2026/)
- [Ray Serve docs](https://docs.ray.io/en/latest/serve/index.html)
- [Ray PD disaggregation docs](https://docs.ray.io/en/latest/serve/llm/user-guides/prefill-decode.html)
- [KServe + llm-d](https://github.com/kserve/website/blob/main/blog/2026-03-05-cloud-native-ai-inference-kserve-llm-d.md)

### Kernels

- [FlashAttention-4 Officially Released](https://eu.36kr.com/en/p/3711195049046148)
- [We reverse-engineered Flash Attention 4 (Modal)](https://modal.com/blog/reverse-engineer-flash-attention-4)
- [FlashAttention-4 Hits 1,605 TFLOPS on Blackwell](https://blockchain.news/news/flashattention-4-nvidia-blackwell-gpu-performance)
- [FlexAttention + FlashAttention-4 (PyTorch)](https://pytorch.org/blog/flexattention-flashattention-4-fast-and-flexible/)
- [FlashAttention-3 (PyTorch)](https://pytorch.org/blog/flashattention-3/)
- [The Evolution of FlashAttention (ICLR 2026 Blogposts)](https://iclr-blogposts.github.io/2026/blog/2026/the-evolution-of-flashattention/)
- [FlashInfer (GitHub)](https://github.com/flashinfer-ai/flashinfer)
- [Run High-Performance LLM Inference Kernels Using FlashInfer (NVIDIA)](https://developer.nvidia.com/blog/run-high-performance-llm-inference-kernels-from-nvidia-using-flashinfer/)
- [FlashInfer paper (MLSys 2025)](https://proceedings.mlsys.org/paper_files/paper/2025/file/dbf02b21d77409a2db30e56866a8ab3a-Paper-Conference.pdf)
- [vLLM Paged Attention design](https://docs.vllm.ai/en/latest/design/paged_attention/)
- [FlashMLA (DeepSeek GitHub)](https://github.com/deepseek-ai/FlashMLA)
- [DeepSeek-V3.2 paper](https://arxiv.org/pdf/2512.02556)
- [DeepEP](https://github.com/deepseek-ai/DeepEP)
- [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)
- [DeepGEMM Guide: FP8 Kernels, Mega MoE, Hopper/Blackwell](https://antigravity.codes/blog/deepgemm-guide)
- [Introducing NVFP4 (NVIDIA)](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)
- [NVFP4 QAD Report (NVIDIA Research, March 2026)](https://research.nvidia.com/labs/nemotron/files/NVFP4-QAD-Report.pdf)
- [TFLOPS Gap: FP4 MoE Kernel Engineering on Blackwell](https://huggingface.co/blog/apsys/blackwell-nvfp4-comparison)
- [Bridging the Gap for Microscaling FP4 (ICLR 2026)](https://arxiv.org/pdf/2509.23202)
- [Marlin (IST-DASLab)](https://github.com/IST-DASLab/marlin)
- [Machete: mixed-input GEMM kernel for Hopper (Red Hat)](https://developers.redhat.com/articles/2024/10/14/introducing-machete-mixed-input-gemm-kernel)
- [P-EAGLE (AWS / vLLM)](https://aws.amazon.com/blogs/machine-learning/p-eagle-faster-llm-inference-with-parallel-speculative-decoding-in-vllm/)
- [EAGLE-3 paper](https://arxiv.org/html/2503.01840v1)
- [The Anatomy of a Triton Attention Kernel](https://arxiv.org/html/2511.11581v1)

### Scheduler / structured outputs

- [Orca paper (USENIX OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/yu)
- [Anyscale: Continuous batching achievement (23× throughput)](https://www.anyscale.com/blog/continuous-batching-llm-inference)
- [Structured Decoding in vLLM: a gentle introduction](https://blog.vllm.ai/2025/01/14/struct-decode-intro.html)
- [XGrammar (GitHub, MLC)](https://github.com/mlc-ai/xgrammar)
- [XGrammar paper](https://arxiv.org/pdf/2411.15100)
- [The Swapping Cliff (vLLM operations)](https://azguards.com/ai-infrastructure/the-swapping-cliff-mitigating-latency-spikes-in-vllm-high-concurrency-workloads/)
- [vLLM scheduling: token budgets, chunked prefill, policies](https://audreywongkg.medium.com/understanding-vllm-scheduling-token-budgets-chunked-prefill-and-policies-2c879e3980e3)
- [AdaServe (CMU, EuroSys 2026)](https://www.cs.cmu.edu/~zhihaoj2/papers/AdaServe_EuroSys26.pdf)
- [DuetServe](https://arxiv.org/pdf/2511.04791)
- [PROSERVE](https://arxiv.org/pdf/2512.12928)
- [FairBatching](https://arxiv.org/pdf/2510.14392)
- [QLM: Queue Management for SLO-oriented LLM serving](https://dl.acm.org/doi/pdf/10.1145/3698038.3698523)
- [SLICE: SLO-driven scheduling](https://arxiv.org/html/2510.18544)
- [QLLM: Priority-aware preemptive scheduling](https://marchiesa.bitbucket.io/docs/chiesa/papers/2025-qllm-euromlsys.pdf)
- [NanoFlow (USENIX OSDI 2025)](https://www.usenix.org/conference/osdi25/presentation/zhu-kan)
- [TaiChi: Prefill-Decode Aggregation or Disaggregation?](https://arxiv.org/html/2508.01989v1)
- [LLM Scheduling Survey (TechRxiv, Oct 2025)](https://www.techrxiv.org/users/994660/articles/1355915/master/file/data/LLM_Scheduling_Survey_Arxiv_06Oct2025/LLM_Scheduling_Survey_Arxiv_06Oct2025.pdf?inline=true)

### Routing / gateway

- [Kubernetes blog: Gateway API Inference Extension](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)
- [Gateway API Inference Extension docs](https://gateway-api-inference-extension.sigs.k8s.io/)
- [Solo.io kgateway inference extensions](https://www.solo.io/resources/lab/kgateway-lab-gateway-api-inference-extensions-with-kgateway)
- [Kubernetes Gateway API in 2026](https://dev.to/mechcloud_academy/kubernetes-gateway-api-in-2026-the-definitive-guide-to-envoy-gateway-istio-cilium-and-kong-2bkl)
- [BentoML: Prefix-aware routing](https://bentoml.com/llm/inference-optimization/prefix-aware-routing)
- [Don Moon: SGLang vs vLLM prefix caching](https://medium.com/byte-sized-ai/prefix-caching-sglang-vs-vllm-token-level-radix-tree-vs-block-level-hashing-b99ece9977a1)
- [Token Management in Multi-Tenant AI Inference Platforms](https://arxiv.org/pdf/2603.00356)
- [Dual-Pool Token-Budget Routing](https://arxiv.org/html/2604.08075)

### KV cache

- [vLLM Automatic Prefix Caching](https://docs.vllm.ai/en/stable/design/prefix_caching/)
- [vLLM Generalized KV Cache Reuse RFC #25672](https://github.com/vllm-project/vllm/issues/25672)
- [vLLM Frequency-Cost Eviction RFC #23641](https://github.com/vllm-project/vllm/issues/23641)
- [LMCache docs](https://docs.lmcache.ai/)
- [LMCache tech report (arXiv 2510.09665)](https://lmcache.ai/tech_report.pdf)
- [LMCache + NIXL backend docs](https://docs.lmcache.ai/kv_cache/storage_backends/nixl.html)
- [CacheBlend EuroSys '25 Best Paper](https://blog.lmcache.ai/en/2025/03/31/cacheblend-best-paper-acm-eurosys25-enabling-100-kv-cache-hit-rate-in-rag/)
- [CacheBlend paper (arXiv 2405.16444)](https://arxiv.org/abs/2405.16444)
- [Mooncake GitHub](https://github.com/kvcache-ai/Mooncake)
- [Mooncake FAST '25 paper](https://www.usenix.org/system/files/fast25-qin.pdf)
- [Mooncake arXiv](https://arxiv.org/pdf/2407.00079)
- [AIBrix KVCache Offloading framework docs](https://aibrix.readthedocs.io/latest/designs/aibrix-kvcache-offloading-framework.html)
- [NVIDIA kvpress](https://github.com/NVIDIA/kvpress)
- [USENIX ATC '25: KVCache Cache in the Wild](https://www.usenix.org/system/files/atc25-wang-jiahao.pdf)
- [Hold Onto That Thought (KV compression vs reasoning)](https://openreview.net/pdf?id=OtZtLYAdQY)
- [KV Cache Transform Coding (ICLR 2026)](https://openreview.net/pdf/1cef9774f0f0cf7bb9e4b167882e3ad3ef8cde16.pdf)
- [KVComm](https://arxiv.org/html/2510.12872v1)
- [DroidSpeak](https://arxiv.org/html/2411.02820v4)
- [NVIDIA BlueField-4 ICMS / CMX](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/)
- [Blocks & Files: NVIDIA context memory infrastructure](https://www.blocksandfiles.com/2026/01/12/nvidias-basic-context-memory-extension-infrastructure/4090541)
- [Character.AI: Optimizing AI Inference](https://blog.character.ai/optimizing-ai-inference-at-character-ai/)
- [Character.AI: Optimizing AI Inference Part Deux](https://research.character.ai/optimizing-ai-inference-at-character-ai-part-deux/)
- [Databricks: MixAttention](https://www.databricks.com/blog/mixattention)

### Disaggregation / transfer

- [DistServe OSDI '24 paper](https://www.usenix.org/system/files/osdi24-zhong-yinmin.pdf)
- [Hao AI Lab: Disaggregated Inference 18 Months Later](https://haoailab.com/blogs/distserve-retro/)
- [Splitwise: Phase splitting](https://www.computer.org/csdl/magazine/mi/2025/04/11024200/27kcMUnFh2o)
- [PyTorch: Disaggregated inference at scale with PyTorch & vLLM](https://pytorch.org/blog/disaggregated-inference-at-scale-with-pytorch-vllm/)
- [BentoML: PD disaggregation handbook](https://bentoml.com/llm/inference-optimization/prefill-decode-disaggregation)
- [Spheron: PD-Disaggregation 2026 guide](https://www.spheron.network/blog/prefill-decode-disaggregation-gpu-cloud/)
- [NIXL GitHub](https://github.com/ai-dynamo/nixl)
- [NVIDIA NIXL blog](https://developer.nvidia.com/blog/enhancing-distributed-inference-performance-with-the-nvidia-inference-transfer-library/)
- [AWS NIXL+EFA announcement](https://aws.amazon.com/about-aws/whats-new/2026/03/aws-support-nixl-with-efa/)
- [Why RDMA KV Cache Transfer Broke in Kubernetes](https://medium.com/@owumifestus/why-rdma-kv-cache-transfer-broke-in-kubernetes-dd31fd66fe9a)
- [NVIDIA: Deploying Disaggregated LLM Inference on Kubernetes](https://developer.nvidia.com/blog/deploying-disaggregated-llm-inference-workloads-on-kubernetes/)
- [LMSYS: Chunked pipeline parallelism](https://www.lmsys.org/blog/2026-01-15-chunked-pipeline/)
- [SGLang DP/DPA & Model Gateway guide](https://docs.sglang.io/docs/advanced_features/dp_dpa_smg_guide)
- [ASPLOS 2025: Helix](https://www.cs.cmu.edu/~rvinayak/papers/Helix_ASPLOS_2025_Serving_LLMs_over_Heterogeneous_GPUs_and_Network_via_Max_Flow.pdf)
- [ASPLOS 2025: TAPAS](https://haoran-qiu.com/publication/asplos-2025/)
- [ASPLOS 2025: MoE-Lightning](https://pschafhalter.com/papers/2025-asplos-moe-lightning.pdf)

### Closed-source providers

- [Anthropic — Multi-Cloud AI Factory (Data Center Frontier)](https://www.datacenterfrontier.com/machine-learning/article/55335703/inside-anthropics-multi-cloud-ai-factory-how-aws-trainium-and-google-tpus-shape-its-next-phase)
- [Anthropic and Amazon expand collaboration to 5 GW](https://www.anthropic.com/news/anthropic-amazon-compute)
- [Anthropic to Expand Use of Google Cloud TPUs](https://www.googlecloudpresscorner.com/2025-10-23-Anthropic-to-Expand-Use-of-Google-Cloud-TPUs-and-Services)
- [Anthropic prompt caching docs](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)
- [Anthropic — Postmortem of three recent issues (XLA:TPU bug)](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)
- [Sholto Douglas & Trenton Bricken on Dwarkesh](https://www.dwarkesh.com/p/sholto-trenton-2)
- [SemiAnalysis — AWS & Anthropic's Trainium Expansion](https://newsletter.semianalysis.com/p/amazons-ai-resurgence-aws-anthropics-multi-gigawatt-trainium-expansion)
- [OpenAI — Scaling Kubernetes to 7500 nodes](https://openai.com/index/scaling-kubernetes-to-7500-nodes/)
- [OpenAI — Triton announcement](https://openai.com/index/triton/)
- [OpenAI — Reasoning models guide](https://platform.openai.com/docs/guides/reasoning)
- [OpenAI — Prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Latent Space — OpenAI Realtime API: The Missing Manual](https://www.latent.space/p/realtime-api)
- [NVIDIA — 1.5M TPS on GB200 NVL72 with gpt-oss](https://developer.nvidia.com/blog/delivering-1-5-m-tps-inference-on-nvidia-gb200-nvl72-nvidia-accelerates-openai-gpt-oss-models-from-cloud-to-edge/)
- [DCF — OpenAI/Oracle Stargate $300B](https://www.datacenterfrontier.com/machine-learning/article/55316610/openai-and-oracles-300b-stargate-deal-building-ais-national-scale-infrastructure)
- [Pathways paper (arXiv 2203.12533)](https://arxiv.org/pdf/2203.12533)
- [Google Cloud — JetStream MaxText TPU inference](https://cloud.google.com/tpu/docs/tutorials/LLM/jetstream)
- [Google blog — eighth-generation TPU 8t / 8i](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/eighth-generation-tpu-agentic-era/)
- [Vertex AI context caching overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/context-cache/context-cache-overview)
- [Particula — SGLang vs vLLM 2026 (xAI/Grok confirmation)](https://particula.tech/blog/sglang-vs-vllm-inference-engine-comparison)
- [Introl — Colossus 2 GW expansion](https://introl.com/blog/xai-colossus-2-gigawatt-expansion-555k-gpus-january-2026)
- [Meta — Expanding Custom Silicon (about.fb.com)](https://about.fb.com/news/2026/03/expanding-metas-custom-silicon-to-power-our-ai-workloads/)
- [Tom's Hardware — Meta MTIA lineup](https://www.tomshardware.com/tech-industry/semiconductors/metas-mtia-chip-lineup-joins-hyperscaler-push-to-replace-nvidia-at-inference)
- [Llama 4 announcement](https://ai.meta.com/blog/llama-4-multimodal-intelligence/)

### Conferences and indexes

- [MLSys 2025 papers](https://mlsys.org/virtual/2025/papers.html)
- [SOSP 2025 accepted papers](https://sigops.org/s/conferences/sosp/2025/accepted.html)
- [LLMSys-PaperList curated repo](https://github.com/AmberLJC/LLMSys-PaperList)

