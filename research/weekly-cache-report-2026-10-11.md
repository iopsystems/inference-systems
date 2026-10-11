# Weekly Cache Research Report — 2026-10-11

**Run type:** Catch-up run after a 4-month gap. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Nominal search horizon: 2026-06-08 → 2026-10-11 (~18 weeks), with explicit arXiv prefix sweeps across `2606.`–`2610.`, plus boundary coverage of papers posted just outside those months but relevant in window (OSDI '26 proceedings dated July, NeurIPS 2025 KV-cache work circulating this period). Catch-up targets up to 20 entries; this run selects 20 top entries (Section A: 10 production/empirical; Section B: 10 academic / idea-forward), with a broad **Additional context** section for everything that nearly made the cut.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** novelty of mechanism, potential systems / production impact, and whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial."

**Organization:** (A) production measurements and empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces.

**Methodology caveat:** Most primary HTML pages (arxiv.org abstracts, usenix.org program pages, vendor blog roots, lmcache.ai, vllm.ai, blog.lmcache.ai) returned HTTP 403 to direct fetches this period; details below were reconstructed from search-index snippets of the HTML/abstract pages, cross-checked against secondary write-ups (Phoronix, HPCwire, Blocks & Files, AIwire, VentureBeat, aiweekly.co, and the OSDI '26 contents PDF) and against vendor documentation where possible. Treat vendor-attributed performance numbers as "as-claimed" pending independent reproduction, and treat arXiv-attributed numbers as "as-claimed by the preprint" pending a full PDF read. Several arXiv submission dates were inferred from ID prefix bands rather than retrieved timestamps — those are flagged inline as borderline.

---

## A. Production measurements and empirical studies

### 1. OSDI '26 "KV Cache and Long Context" session — Strata, ECHO, DirectKV (July 13–15, 2026, Seattle)

- Reference: [OSDI '26 Technical Sessions](https://www.usenix.org/node/318377) and [OSDI '26 contents PDF](https://www.usenix.org/sites/default/files/osdi26-contents.pdf). Primary papers: **Strata** — [arXiv:2508.18572](https://arxiv.org/abs/2508.18572) · [USENIX page](https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang) · [PDF](https://www.usenix.org/system/files/osdi26-xie-zhiqiang.pdf); **ECHO** — [USENIX page](https://www.usenix.org/conference/osdi26/presentation/liu-guangda) · [PDF](https://www.usenix.org/system/files/osdi26-liu-guangda.pdf); **DirectKV / "No Buffer, No Bottleneck"** — [USENIX page](https://www.usenix.org/conference/osdi26/presentation/luo) · [PDF](https://www.usenix.org/system/files/osdi26-luo.pdf).
- Summary: The 20th OSDI (July 13–15, Seattle) ran a dedicated **KV Cache and Long Context** session on Day 1 with three systems papers worth tracking. **Strata** (Stanford/NVIDIA/Michigan — Xie, Xu, Zhao, An, Mailthody, Mahlke, Garland, Kozyrakis) is a hierarchical GPU-HBM/CPU/SSD context cache integrated into SGLang; it adds a GPU-assisted I/O path that decouples GPU and host-memory layouts for larger transfers, a HiRadixTree extension of SGLang's RadixTree, and a cache-aware scheduler that handles "delay hits" by overlapping cache loading with other work. Reported **up to 5× throughput over vLLM-LMCache and 3.75× over TensorRT-LLM** on long-context benchmarks, with no regression on short-context workloads; the paper also notes production deployment at several AI companies. **ECHO** (SJTU + Huawei — Liu et al.) targets *native* sparse-attention models, where the cache grows linearly with context even under sparsity: a graph-friendly manager performs dynamic eviction/recall entirely within CUDA graphs, lossless prefetching, and a fused kernel overlapping indexer compute with recall. **Up to 2.1× generation throughput over SGLang and vLLM** on long-context workloads with latency parity under light load. **DirectKV** (UVA — Luo, Shen) is the GH200/GB200 play: on NVLink-C2C hardware the staging buffer for CPU-resident KV becomes unnecessary; GPU kernels read CPU-resident KV directly, cutting **CPU–GPU transfer volume up to 50%, GPU memory use 43%, end-to-end performance up to 1.2×** vs. buffer-staged offload baselines.
- Novelty: High across all three. Strata is the first full OSDI-level validation of a hierarchical KV cache *integrated into a shipped engine* with production deployments; ECHO is the first offload design co-designed for *native* (as opposed to post-hoc) sparse attention, which is becoming the long-context default (DeepSeek V4, Kimi K3); DirectKV formalizes the zero-copy pattern GH200 enables and quantifies it.
- Impact: High. Strata will become the canonical hierarchical-cache reference; ECHO addresses exactly the Pareto frontier the DeepSeek V4 / Kimi K3 generation sits on; DirectKV sets the default architecture for GH200/GB200 inference clusters.
- Runtime evaluation: Yes across the board — throughput vs. vLLM/vLLM-LMCache/TRT-LLM/SGLang on long-context benchmarks (Strata, ECHO); transfer volume, GPU memory, end-to-end performance on real GH200 (DirectKV). Baseline selection is strong; multi-tenant and workload-mix numbers are the natural follow-up.

### 2. LMCache tech paper — arXiv:2510.09665 (October 2025, revised December 2025; the canonical paper of the KV-cache-as-platform thesis)

- Reference: [arXiv:2510.09665](https://arxiv.org/abs/2510.09665). Authors: Tensormesh + UChicago.
- Summary: The paper framework-level write-up of the enterprise KV-cache layer whose MLSys '26 invited talk closed the previous reporting window. The paper documents: eight storage backends (NFS, WEKA, GPU-Direct Storage, Mooncake Store, NIXL, S3, InfiniStore, Valkey), four processor families (NVIDIA, AMD, Ascend, TPU), and two engines (vLLM, SGLang); batched data movement; compute/I-O pipelining; a modular connector that decouples LMCache from fast-changing engine internals; a control API for pin/lookup/move/compress across GPU, CPU, storage, and network layers. Reports **up to 15× throughput and ≥2× lower latency** vs. built-in caching in OSS engines and commercial inference APIs. Production lessons documented: fetching KV from remote storage adds prefill delay, and context truncation can roughly halve the prefix-cache hit ratio. In its SGLang comparison, LMCache claims higher throughput + lower mean TTFT + lower mean end-to-end latency vs. SGLang-without-CPU-offload, and parity vs. SGLang native CPU offload; the paper argues SGLang native lacks a distributed storage backend for hierarchical offloading.
- Novelty: Medium as mechanism (prefix-cache + hierarchical offload are known), high as a positioning document — this is the paper every operator will cite in 2026-2027 when drawing the KV-cache-platform architecture line.
- Impact: High and architectural. Combined with the vLLM 0.26 "KV tiering as infrastructure contract" (Entry #3), the LMCache paper formalizes the division of labor between engines and KV platforms, and sets the vocabulary for the next generation of serving stacks.
- Runtime evaluation: Yes — multi-workload throughput, TTFT, latency, context-truncation effect on hit rate, hit rate under remote-storage access. All vendor-attributed.

### 3. vLLM 0.26 → 0.27 → 0.28 → 0.29 — KV tiering becomes a first-class infrastructure contract (July–September 2026)

- References: [vLLM 0.26.0 release notes (via newreleases.io)](https://newreleases.io/project/pypi/vllm/release/0.26.0) · [rohitai.com — vLLM 0.26.0 Makes KV Tiering an Infrastructure Contract](https://rohitai.com/blog/vllm-0-26-open-source-serving-stack-ai-inference) · [vLLM 0.27.0 release notes](https://newreleases.io/project/pypi/vllm/release/0.27.0) · [rohitai.com — vLLM 0.27.0 Expands the Runtime](https://rohitai.com/blog/vllm-0-27-open-source-serving-runtime-kimi-k3-rust-control-plane) · [vLLM Kimi K3 Day-0 blog (July 27, 2026)](https://vllm.ai/blog/2026-07-27-k3) · [Kimi K3 preview on vLLM (July 22, 2026)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview) · [vLLM 0.28.0 release notes](https://newreleases.io/project/pypi/vllm/release/0.28.0) · [Tiered KV Cache Offloading in vLLM (Sep 10, 2026)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading). Context: [MinIO's vLLM-offloading integration docs](https://docs.min.io/memkv/integrate/vllm-offloading/).
- Summary: Four major vLLM lines shipped in window, each pushing the engine further toward "the KV cache is a persistent, tiered object, not a per-engine buffer." **v0.26.0** (July 25, 2026; 411 commits, 212 contributors) matured KV offloading and tiered secondary storage: tier-owned event handling, object-store secondary tier with workload identity, DP-replica-aware tiering, encoder-cache connectors with CPU offloading. **v0.27.0** (around August 10, 2026) is the Kimi K3 landing — core model files + AttnRes kernels + DeepGEMM support + compressed-tensors checkpoints — alongside an experimental **Rust frontend** with health, abort, model discovery, and KV-event discovery over gRPC. Hardware recommendation: 8× GB300 or 8× MI350X/MI355X. PyTorch 2.13.0 required. **v0.28.0** (August 27–30, 2026; 584 commits, 270 contributors) adds **end-to-end sparse MLA for DeepSeek V4 decode/MTP/DSpark**, DFlash2 speculative decoding with confidence-scheduled verification, **adaptive speculative token budget giving ~60% better DSpark TTFT for Kimi K3**, Decode Context Parallel for Kimi K3, disk-tier KV offload, Model Runner V2 improvements, default max_num_batched_tokens doubles to 16384, Blackwell CUDA-graph capture rises to 1024. **v0.29.0** (September 9, 2026; 594 commits, 277 contributors) makes **Model Runner V2 the default for every model**, adds Tencent Hy4-preview and Qwen3.8-Flash-Next support, removes 10 deprecated architectures. The September 10 **Tiered KV Cache Offloading** blog is the operator-facing companion documenting the full HBM→DRAM→SSD→object-store story.
- Novelty: Medium per release, high in aggregate. The 0.26 "KV tiering as infrastructure contract" framing (now effectively confirmed by MinIO plugin dependencies on vLLM ≥ 0.26) is the key architectural shift of the window: the engine commits to a stable offloading surface so external KV platforms (MemKV, LMCache, WEKA, VAST) can plug in without engine-internal patches.
- Impact: High. v0.26-0.29 is the production line operators will run through Q4 2026. Pair this entry with Entry #2 (LMCache) and Entry #8 (MinIO MemKV) to see the full engine-side ↔ platform-side ↔ storage-tier triangle.
- Runtime evaluation: Partial — a handful of per-feature numbers (60% TTFT on Kimi K3 adaptive speculation, 2× batch size), but the engine does not publish end-to-end tiered-offload numbers in the release notes; the Sept 10 tiered-offload blog gives the clearest operator-facing numbers.

### 4. NVIDIA Dynamo 1.1 → 1.2 — Flash Indexer and `kvTransferPolicy` (June–September 2026)

- References: [NVIDIA Dynamo v1.1.1 architecture flow](https://docs.nvidia.com/dynamo/v1.1.1/design-docs/architecture-flow) · [NVIDIA Dynamo v1.2.1 glossary](https://docs.nvidia.com/dynamo/v1.2.1/resources/glossary.md) · [NVIDIA Dynamo disaggregated serving (latest)](https://docs.nvidia.com/dynamo/latest/design-docs/disaggregated-serving) · [RFC: Prefix-Aware Delta KV Cache Transfer for Disaggregated Prefill/Decode (ai-dynamo discussion #7861)](https://github.com/ai-dynamo/dynamo/discussions/7861). Companion: [Rafay — Turning Disaggregated Inference Into a Production System](https://rafay.co/ai-and-cloud-native-blog/nvidia-dynamo-turning-disaggregated-inference-into-a-production-system).
- Summary: Dynamo's post-v1.0 line commits to KV cache as a transportable, routable object. v1.1.1 documents a prefill-router → decode-worker flow where the decode worker **pulls KV directly GPU-to-GPU via NIXL**; the router scores prefill workers on cache overlap + load with a plain load-balancing fallback and covers both aggregated and disaggregated KV routing. v1.2.1 introduces an explicit **`kvTransferPolicy`** config knob that selects the topology domain used for prefill-to-decode KV transfer (per-GPU, per-node, per-rack, cross-rack). The current docs index lists **"Flash Indexer: Inter-Galactic KV Routing"** as a recent addition — a global KV index with cross-cluster scope. An October 2026 RFC discussion proposes **prefix-aware delta KV transfer** (send only missing prefix KV blocks between prefill and decode workers, no-op when the base is already carried), which is the natural next optimization for shared-prefix workloads.
- Novelty: Medium. NIXL and KV-aware routing were in v1.0; v1.1/v1.2 commercialize them with configurable topology awareness and global indexing, and the delta-KV RFC is the first signal that the industry is moving toward differential KV transport.
- Impact: High for every GPU-fleet operator running disaggregated prefill/decode (now the baseline topology): the `kvTransferPolicy` knob is the first time the KV-transfer plane is user-tunable rather than hard-coded, which materially changes how multi-tenant topologies are planned.
- Runtime evaluation: Partial. Dynamo docs describe the mechanisms but don't publish version-over-version benchmark deltas; cross-tenant and cross-rack numbers would be the natural ask.

### 5. Kimi K3 — Kimi Delta Attention (KDA) + AttnRes production serving (July 22–27, 2026)

- References: [Kimi K3: Open Frontier Intelligence (Moonshot blog)](https://www.kimi.com/blog/kimi-k3) · [vLLM — Kimi K3 Preview (July 22, 2026)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview) · [vLLM — Kimi K3 Day-0 (July 27, 2026)](https://vllm.ai/blog/2026-07-27-k3). Secondary: [How Kimi K3 Engineered Its Way to the Frontier (codepointer.substack.com)](https://codepointer.substack.com/p/how-kimi-k3-engineered-its-way-to), [Medium — Kimi K3 technical report explained](https://medium.com/data-science-in-your-pocket/kimi-k3-technical-report-explained-adc8697fe202).
- Summary: Moonshot released Kimi K3 (2.8T params, native vision, 1M-token context, 16-of-896 experts under a Stable LatentMoE framework) with a **hybrid attention stack: 3 layers of Kimi Delta Attention (KDA) for every 1 layer of gated MLA full-softmax attention**. KDA carries a *fixed-size recurrent state* rather than a conventional per-token KV cache, so most layers avoid the O(context) memory tax; periodic full-attention layers (gated MLA) retain exact long-range access. **AttnRes** are per-layer residual carry-overs across the KDA/MLA split. Prefix caching required engine-level core changes to handle the hybrid recurrent + attention state; vLLM shipped Day-0 production support on July 27 with core-model files, AttnRes kernels, Rust frontend, DeepGEMM support, and compressed-tensors checkpoints. Vendor-reported: 88.3% on Terminal-Bench 2.1 (vs. GPT-5.6 Sol's 88.8%); Artificial Analysis Intelligence Index v4.1 score 57.1.
- Novelty: High. KDA + full-softmax interleaving at this scale is the first mainstream production model to make most layers *stateful-recurrent* rather than cache-attended — a genuinely different KV geometry from DeepSeek V3/V4 (MLA) or Llama-family (GQA). It's the long-prophesied linear-attention-at-the-frontier model.
- Impact: High. The KV footprint and prefix-cache implications of linear-attention-dominant models are now a shipped production problem, not a research toy; engines, cache platforms, and storage tiers all have to adapt. The vLLM Day-0 support shows the engineering surface is non-trivial but tractable.
- Runtime evaluation: Partial — Moonshot and third parties report accuracy and leaderboard numbers; vLLM reports core-kernel and context-parallel work; a published memory-footprint-vs-context curve and prefix-cache hit-rate study are the natural next thing to publish.

### 6. DeepSeek V4 technical report — Compressed Sparse Attention + Heavily Compressed Attention + FP4 Lightning Indexer (summer 2026)

- References: [DeepSeek V4 preview coverage index (bestblogs.dev)](https://www.bestblogs.dev/explore/topics/deepseek-v4-preview-release) · [latent.space — AI News: DeepSeek V4 Pro 1.6T A49B](https://www.latent.space/p/ainews-deepseek-v4-pro-16t-a49b-and) · [DeepSeek V4 architecture deep dive (boringbot.substack.com)](https://boringbot.substack.com/p/deepseek-v4-architecture-deep-dive) · [smol.ai — 26-04-24 DeepSeek V4](https://news.smol.ai/issues/26-04-24-deepseek-v4) · [DeepSeek V4 Pro DSpark: the architecture is ready](https://blog.pr-602.umans.ai/blog/deepseek-v4-pro-dspark-the-architecture-is-ready/).
- Summary: DeepSeek V4 Pro (1.6T params, ~49B active) and V4 Flash (284B / ~13B active) ship a new attention architecture that interleaves **Compressed Sparse Attention (CSA)** — collapse every *m* tokens into a single KV entry, then attend to only the top-*k* most relevant collapsed entries via an **FP4 Lightning Indexer**, with a local sliding window alongside for fine detail — with **Heavily Compressed Attention (HCA)**, which compresses more aggressively and attends densely over the compressed result. Secondary summaries report V4 Pro at **27% of V3.2's single-token FLOPs and 10% of V3.2's KV cache**, and V4 Flash at **10% / 7%**; one summary cites 9.62 GiB/sequence (bf16) KV cache at 1M context, vs. 83.9 GiB for V3.2. (These numbers are from social-media summaries, not from a retrieved copy of the primary tech report — treat as "as reported.")
- Novelty: High. CSA's token-collapse + top-k attend-over-compressed design with an FP4 top-k indexer is the single most distinctive attention/cache mechanism to ship in a frontier open-weights model in window; combined with HCA interleaving, V4 Pro is explicitly engineered for 1M-context economics.
- Impact: High. Along with Kimi K3, DeepSeek V4 pulls the KV footprint of 1M-context inference down by nearly an order of magnitude, which rewrites the memory-tier calculus for every KV-cache platform (LMCache, MinIO MemKV, WEKA, VAST). The engines are already following: vLLM v0.28 ships end-to-end sparse MLA for V4 decode/MTP/DSpark, SGLang updates in parallel.
- Runtime evaluation: Partial for V4 directly (per-model KV cache size, per-token FLOPs, 1M-context context length and $/token are vendor-reported); strong for the serving-engine integration (vLLM v0.28 ships kernels and performance work).

### 7. OpenAI "Better prompt caching for GPT-6" (September 22, 2026)

- Reference: [OpenAI — Better prompt caching for GPT-6 (Sept 22, 2026)](https://www.openai.com/blog/better-prompt-caching-for-gpt-6). Secondary: [ToolNavs — GPT-6 up to 90% off cached tokens](https://toolnavs.com/de/article/2044-openai-upgrades-prompt-caching-for-gpt-6-up-to-90-off-cached-input-tokens).
- Summary: OpenAI's first API-side prompt-caching redesign for the GPT-6 family. Default cache hit rates increase substantially; discounts on eligible shared prefixes apply inside a **30-minute window** (up from the earlier 5-minute idle window on previous generations) with **cached input tokens up to 90% off**. The post ships a **Prompt Caching Dashboard** for per-API-key hit-rate tracking and miss diagnosis. OpenAI cites a GitHub Copilot engineer that the share of prompt tokens needing fresh processing dropped by **>50%** relative to the previous baseline on their workload.
- Novelty: Low as a mechanism (prompt caching is standard), high as *API economics*: a 30-minute window + 90% discount + a hit-rate dashboard is the strongest API-side cache incentive from any frontier lab yet, and the dashboard surface pulls hit-rate monitoring up to the API level rather than operator-internal metrics.
- Impact: High. Combined with Anthropic's May cache-minimum move (prior window) and the DeepSeek/Qwen aggressive cached-input discounts, pricing is now the primary dial frontier labs use to shape operator behavior toward prefix reuse. GPT-6's dashboard is the piece that makes hit-rate a user-visible SLO.
- Runtime evaluation: Partial. The 50% "fresh-processing" delta from Copilot is a real production number; a hit-rate distribution over the full API would be the natural next publication.

### 8. MinIO MemKV — launch (May 12), first release (July 15), update (August 14), vLLM 0.26-compatible plugin (July 15, 2026)

- References: [MinIO — MemKV launch announcement (May 12, 2026)](https://www.min.io/press/minio-announces-memkv-purpose-built-context-memory-store-for-ai-inference) · [MinIO MemKV product page](https://www.min.io/product/memkv) · [MemKV Release RELEASE.2026-07-15T20-45-38Z notes](https://mirror.dl.min.io/aistor/memkv/release/notes/release-notes-RELEASE.2026-07-15T20-45-38Z.md?raw=true) · [RELEASE.2026-08-14T18-23-15Z notes](https://mirror.dl.min.io/aistor/memkv/release/notes/release-notes-RELEASE.2026-08-14T18-23-15Z.md?raw=true) · [MinIO docs — vLLM native offloading + MemKV](https://docs.min.io/memkv/integrate/vllm-offloading/) · [HPCwire/AIwire May 12 coverage](https://www.hpcwire.com/aiwire/2026/05/12/minio-announces-memkv-purpose-built-context-memory-store-for-ai-inference/). Companion: [MinIO blog — The Complete GPU Storage Stack: AIStor + MemKV Architecture Guide](https://www.min.io/blog/the-complete-gpu-storage-stack-aistor-memkv-architecture-guide).
- Summary: MemKV launches (May 12, 2026 press announcement — technically just inside the prior window but with releases cascading in this one) as the second product pillar alongside AIStor, framed as a petabyte-scale context memory store for agentic inference. It **captures evicted KV blocks on NVMe in a shared cluster namespace** and streams them back to any GPU over RDMA when any pod touches the same context. Runs on **NVIDIA BlueField-4 STX as a single ARM64-native binary**, with 2 MB–16 MB GPU-native block sizes, and integrates with NVIDIA Dynamo and NIXL. The **July 15 release** (RELEASE.2026-07-15T20-45-38Z) ships the first in-tree vLLM native-offloading plug-in — **requires vLLM ≥ 0.26**, which is the moment the "KV tiering infrastructure contract" (Entry #3) actually gets exercised externally. The August 14 release carries vLLM API chase, upstream API field renames, and spec reworks. Vendor claims: **75× faster TTFT at production concurrency; ~$2M/year compute savings on a 128-GPU deployment** (benchmark estimate; not an independently reproduced number).
- Novelty: Medium-high. Mechanism is BlueField-DPU + RDMA KV capture, which is the maturing CMX-tier recipe; the novelty is the first commercial KV-cache platform whose plug-in explicitly pins to the vLLM 0.26 tiering API — i.e., the first product shipping *against* that contract.
- Impact: High for anyone running vLLM 0.26+ with NVMe-backed secondary tiers; it establishes the pattern of external KV platforms pinning to specific vLLM minor versions and tracking the field-rename churn in each release.
- Runtime evaluation: Yes — vendor-published TTFT, GPU-util, and cost numbers on multi-GPU deployments. Independent cross-vendor benchmarks (vs. WEKA / VAST / LMCache-on-local-NVMe) would be the obvious next ask.

### 9. "A Year in LLM Serving" — longitudinal production trace study from Chutes (arXiv:2608.13573, August 2026)

- Reference: [arXiv:2608.13573](https://arxiv.org/abs/2608.13573). Authors: William Nixon, Jon Durbin, Florian Standhartinger, Haryadi S. Gunawi, Juncheng Yang (Harvard, UChicago, Chutes). Companion: [William Nixon seminar @ Harvard SEAS Systems (June 29, 2026)](https://systems.seas.harvard.edu/seminar/2026-06-29-william-nixon/).
- Summary: A **one-year production trace** from Chutes combining a global workload characterization with longitudinal analysis of how LLM serving demand evolved. Findings as reported: **prefix-cache reuse is common but uneven**; **FIFO and LRU can be surprisingly competitive for LLM prefix caching** against ostensibly smarter policies; there is an inherent tension between **cache locality (co-locate related requests) and load balancing (spread for utilization/latency)**; model popularity, token lengths, and user–model interaction patterns all shift over time. The trace is slated for release — the first long-run multi-model production trace to see daylight since the Microsoft Azure LLM trace work.
- Novelty: Medium as mechanism (no new policy proposed), high as measurement — the first longitudinal large-scale production trace analysis of the KV-cache/load-balancing frontier, and the "simple policies are competitive" finding is a direct challenge to the eviction-paper flood of the past year.
- Impact: High for the research community (trace availability resets the empirical baseline); high for operators (the FIFO/LRU-is-competitive finding is a direct cost signal against overengineering cache replacement).
- Runtime evaluation: Yes — the whole paper is a production trace study. Baseline comparisons across policies, hit-rate distributions, and load-balancing tradeoffs are quantified from real traffic.

### 10. WEKA NeuralMesh 6, VAST, and Pure "Everpure" — the KV-cache storage-vendor race normalizes (GTC 2026 / summer 2026)

- References: [NAND Research — WEKA NeuralMesh 6 & WEKApod 3: Density, KV Cache, and AI Economics](https://nand-research.com/weka-neuralmesh-6-and-wekapod-3-density-kv-cache-and-ai-economics/3/) · [storagereview.com — vendor comparison (zh-CN edition with MLPerf Storage v3.0 update, Sept 1, 2026)](https://www.storagereview.com/zh-CN/best/storage-arrays) · [storagereview.com — fastest storage array (Everpure context)](https://www.storagereview.com/nl/fastest_storage_array). Prior-window carryover: [WEKA — Augmented Memory Grid + NIXL (June 2026)](https://www.weka.io/blog/ai-ml/weka-accelerates-ai-inference-with-nvidia-dynamo-and-nvidia-nixl/) · [VAST — A New Memory Tier for AI at Scale](https://www.vastdata.com/blog/a-new-memory-tier-for-ai-at-scale).
- Summary: The three storage vendors that staked KV-tier positions in the prior window all shipped updates: **WEKA NeuralMesh 6 + WEKApod 3** — now positioned as a shared persistent KV-cache tier for NVIDIA Dynamo and LMCache with GTC-2026 announcement of **NeuralMesh AI Data Platform (AIDP) general availability** as an appliance built on the NVIDIA AI Data Platform reference design. **VAST + AMD**: **9× faster TTFT via KV cache offload** on vendor-tested AMD platforms (July 2026 vendor claim). **Pure Storage renamed Everpure**; its KV-cache offering is the **Pure Key-Value Accelerator on FlashBlade**, a distributed storage-backed KV cache with RDMA injection. MLPerf Storage v3.0 landed September 1, 2026 with 19 submitters covering training, checkpointing, *and inference* for the first time.
- Novelty: Medium. Mechanism continuity (prior window had already crystallized the CMX / "G3.5" tier); novelty is the maturity transition — appliance SKUs, MLPerf inference storage submissions, and a notable corporate rebrand (Pure → Everpure) that frames the vendor identity around AI inference specifically.
- Impact: High. MLPerf Storage inference means cross-vendor KV-tier numbers become comparable for the first time; the Everpure rebrand telegraphs that the general storage market now sees KV-cache tiering as central enough to realign brand identity around.
- Runtime evaluation: Yes but vendor-attributed throughout; the MLPerf Storage v3.0 results are the first independent cross-vendor numbers but had not yet been digested at the time of this report. Worth a dedicated read next week.

---

## B. Academic / idea-forward work

### 11. ShadowServe — SmartNIC-accelerated interference-free KV cache fetching ([arXiv:2509.16857](https://arxiv.org/abs/2509.16857); September 2025, in circulation summer 2026)

- Reference: [arXiv:2509.16857](https://arxiv.org/abs/2509.16857). Authors: Harvard, UChicago, UW, UC Davis.
- Summary: Distributed prefix-caching system where KV fetches run on **SmartNIC compute** with a host-side control plane and a NIC-side data plane; chunked pipelining parallelizes operations across SmartNIC compute resources, a minimal-copy memory management scheme copes with on-NIC resource limits, and FIFO queues manage serial fetch jobs. Addresses the problem that bandwidth-constrained environments see KV decompression on the GPU/host CPU competing with model compute. Reports **up to 2.2× lower loaded TPOT, 1.38× TTFT reduction at ≤20 Gbps**, and **up to 1.35× higher throughput**.
- Novelty: High. First serving-level system to push KV fetching + decompression off the host entirely, into SmartNIC compute — the right architectural play for the BlueField-4-DPU-centric fleets everyone is building (see MinIO MemKV, Entry #8, which runs its own binary on BF4).
- Impact: Medium-high. Composes naturally with Dynamo's NIXL plus kvTransferPolicy; the DPU-side chunked pipeline is reusable beyond KV fetching.
- Runtime evaluation: Yes — TPOT and TTFT at specific bandwidth regimes (≤20 Gbps), throughput at various concurrency levels. Multi-tenant performance isolation under contention is the natural follow-up.

### 12. OasisKV — in-decode KV cache beyond HBM via lookahead sparse prefetching ([arXiv:2608.08097](https://arxiv.org/abs/2608.08097); August 8, 2026)

- Reference: [arXiv:2608.08097](https://arxiv.org/abs/2608.08097) · [HuggingFace papers](https://huggingface.co/papers/2608.08097). Microsoft co-authored.
- Summary: Stores the full KV cache in a lower memory tier, then uses **speculative-decoding lookahead predictions** to prefetch only KV entries likely to be attended into HBM. Implemented on vLLM. Reports **1.69× over dense vLLM on reasoning workloads at 0.1-point accuracy loss**, **up to 2.1× on multi-GPU long-context serving**, and under prefill-decode disaggregation **~2× dense throughput while admitting each request with 6.5–9.7× less KV**.
- Novelty: High. First serving system to use *speculative-decoding predictions themselves* as the prefetch oracle for a sparse KV cache — a clean fusion of two previously separate decoder-side optimizations.
- Impact: High if the numbers hold and the lookahead-mispredict fallback behavior is well-behaved; the 6.5–9.7× KV-admission compression is the headline, especially for multi-tenant admission control.
- Runtime evaluation: Yes — throughput vs. dense vLLM, decoding accuracy on reasoning, PD-disaggregated throughput. Adversarial-input behavior and non-reasoning workload coverage are the next asks.

### 13. Tail-Optimized Caching for LLM Inference ([arXiv:2510.15152](https://arxiv.org/abs/2510.15152); NeurIPS 2025, in-window circulation)

- Reference: [arXiv:2510.15152](https://arxiv.org/abs/2510.15152) · [NeurIPS 2025 poster](https://neurips.cc/virtual/2025/poster/119644). Authors: Zhang, Li, Moallemi, Peng.
- Summary: **Tail-Optimized LRU** — a two-line modification to standard LRU that shifts cache capacity toward high-latency conversations by preferentially evicting entries less likely to matter for *future* turns. The paper proves optimality under a stochastic conversation-dynamics model (first theoretical justification for LRU in this setting; links the measurement direction opened by Entry #9's "FIFO/LRU are competitive" finding to a formal basis). On WildChat conversation traces: **up to 27.5% lower P90 TTFT, 23.9% lower P95 tail latency, up to 38.9% fewer SLO violations at a 200ms threshold** vs. LRU.
- Novelty: Medium-high. Mechanism simplicity is itself a contribution — a two-line LRU patch with a formal optimality proof and ~27% P90 improvement is the "simple-wins" counterpoint to the eviction-policy complexity arms race. Pair with Entry #9's trace finding.
- Impact: Medium-high. If reproduced on production traces, a drop-in LRU variant with those numbers would land in every engine's prefix cache this quarter; the "stochastic conversation model" also opens a cleaner formal basis for eviction work.
- Runtime evaluation: Yes — benchmark on WildChat (large-scale real conversation data), P90/P95 TTFT and SLO-violation deltas. Not yet a live production deployment, but WildChat is a strong proxy.

### 14. BanaServe — unified KV cache + dynamic module migration for disaggregated serving ([arXiv:2510.13223](https://arxiv.org/abs/2510.13223); October 15, 2025)

- Reference: [arXiv:2510.13223](https://arxiv.org/abs/2510.13223). Authors: SUSTech, SIAT, UM, Alibaba AIOS (10 co-authors).
- Summary: Dynamic orchestration framework that **continuously rebalances compute and memory across prefill and decode instances**, eliminating KV-cache-induced hotspots in disaggregated serving via three mechanisms: **layer-level weight migration, attention-level KV-cache migration, and a Global KV Cache Store with layer-wise overlapped transmission**. The combination lets routers do pure load-aware scheduling (no cache-placement constraints). Built on vLLM + DistServe. Reports **1.2–3.9× throughput and 3.9–78.4% lower end-to-end latency vs. vLLM**, and **1.1–2.8× / 1.4–70.1% vs. DistServe** across long-context, bursty, and mixed workloads.
- Novelty: High. First serving system to make KV cache migration itself a first-class load-balancing primitive — most prior work moves requests to caches rather than caches to compute.
- Impact: High for disaggregated prefill/decode operators; the "pure load-aware routing" simplification would materially simplify scheduler design if the migration-overhead model holds in practice.
- Runtime evaluation: Yes — throughput and latency vs. vLLM and DistServe on multiple workload shapes. Migration-overhead-vs.-benefit breakdown is the obvious follow-up.

### 15. SmartGen — selective KV cache transfer for seamless disaggregated inference ([arXiv:2607.28150](https://arxiv.org/abs/2607.28150); July 2026)

- Reference: [arXiv:2607.28150](https://arxiv.org/abs/2607.28150).
- Summary: Framed as the first system to **exploit KV sparsity in the prefill→decode transfer path**, moving only the "important" KV entries rather than the full cache between prefill and decode workers. Treats quantization work (HACK and similar) as complementary. Addresses the stall-between-stages observed in self-hosted cloud inference.
- Novelty: High. Delta-KV-transfer is in the air (see Dynamo RFC #7861, Entry #4), but SmartGen is the research-side formalization of the mechanism using attention sparsity rather than a blanket block-level diff.
- Impact: Medium-high. If the "selective" criterion is reproducibly cheaper than the baseline transfer *and* accuracy-neutral, this becomes the default disaggregation transport.
- Runtime evaluation: Partial from search snippets alone — abstract-level performance numbers were not retrieved; the paper claims first-of-kind seamless disaggregation. Full PDF read is required to score the empirical contribution.

### 16. py-kvcache — a performance characterization of external KV caching for vLLM with NVMe SSDs ([arXiv:2609.11744](https://arxiv.org/abs/2609.11744); September 10, 2026)

- Reference: [arXiv:2609.11744](https://arxiv.org/abs/2609.11744). Companion: [SNIA talk on vendor-neutral block-layer characterization of SSD-backed KV offload](https://www.snia.org/node/19721).
- Summary: Characterization paper + reference connector. Measures the **break-even point between recomputing a prefix and loading it from NVMe**: for short prefixes or fast GPUs, recomputation can beat loading from external cache; the break-even moves with transfer granularity, intermediate memory use, and transfer scheduling (not just device bandwidth). The **py-kvcache** connector uses **io_uring with a single thread and bounded I/O depth** (versus LMCache's POSIX I/O with a 4-thread pool), asynchronous direct I/O, and scheduler-aware preloading (reads start while requests are still waiting). At 80k tokens: **2.0× faster disk loading than LMCache**, with preloading contributing 1.34×; GPU+CPU+disk 3-tier: **1.23× vs. LMCache and within ~4% of native vLLM KV Offload**. On H100, the authors conclude the *average* request falls below the break-even point and GPU-resident caching alone is enough — treating external KV caching as a per-deployment admission decision rather than a universal win.
- Novelty: Medium-high as a characterization — the break-even analysis is clean and operationally meaningful, and the "treat external KV caching as a setup-specific admission decision" framing is a direct challenge to the "always offload" default.
- Impact: High. Every operator weighing LMCache / MemKV / local-SSD now has a quantitative framework for whether to deploy at all; the io_uring + single-thread + bounded-depth design also lands as a cleaner reference for future connectors.
- Runtime evaluation: Yes — vLLM-level benchmarks against LMCache v0.4.7, llm-d, and native vLLM Offload across tier combinations and prefix lengths.

### 17. Cache-Resident LLM Inference in GB-Scale Last-Level Caches ([arXiv:2606.25353](https://arxiv.org/abs/2606.25353); June 24, 2026)

- Reference: [arXiv:2606.25353](https://arxiv.org/abs/2606.25353). Authors: Zhang, Gu, Canini, Xu, Weng (KAUST, HKUST).
- Summary: Proposes a cache-resident execution model for hierarchical-memory clustered CPU systems, premised on 3D-stacked cache technology enabling **GB-scale last-level caches on server CPUs** that could hold reusable model weights entirely on-chip. Design separates weight-centric operators from attention + KV-cache management into different resource domains, and replaces operator-boundary synchronization with finer sub-operator dependencies to avoid cache thrash. Prototype on a multi-socket CPU cluster with weight-attention decoupling, locality-aware placement, and a static runtime. Secondary summary (emergentmind.com) reports **up to 11.51× speedup over baselines** — unverified against the paper's own text.
- Novelty: High. Rare and relevant piece of CPU-side architecture-aware LLM-inference work; the weight-attention-decoupled resource-domain split is a cleaner model than most CPU-inference papers.
- Impact: Medium-high conditionally. If 3D-stacked GB-scale LLCs reach server CPUs on the timeline the paper assumes (Intel + AMD roadmaps have hinted at this), the architectural design matters a lot; if they don't, the design remains interesting but speculative.
- Runtime evaluation: Yes — multi-socket CPU prototype with claimed order-of-magnitude speedups. The 11.51× figure needs direct verification from the paper text.

### 18. KV Cache Transform Coding (KVTC) — ICLR 2026 ([arXiv:2511.01815](https://arxiv.org/abs/2511.01815))

- Reference: [arXiv:2511.01815](https://arxiv.org/abs/2511.01815) · [ICLR 2026 poster](https://iclr.cc/virtual/2026/poster/10008708) · [proceedings page](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3fb6f10bd2784f6cfb6a6ed6280df40c-Abstract-Conference.html). Secondary coverage: [VentureBeat — NVIDIA shrinks LLM memory 20× without changing model weights](https://venturebeat.com/ai/nvidia-shrinks-llm-memory-20x-without-changing-model-weights).
- Summary: Classical-media-compression recipe applied to KV cache: **PCA-based feature decorrelation, adaptive quantization, entropy coding** — brief one-time calibration, no model-weight changes. Reports **up to 20× compression at preserved reasoning and long-context accuracy**. (There is a separately numbered arXiv item [`2608.14191`](https://arxiv.org/abs/2608.14191) titled "KV Cache Compression Through the Lens of Transform Coding" that appears to be a companion / earlier version; one secondary tracker links the ICLR paper back to 2511.01815 — treat the version lineage as "both are real; same lineage.")
- Novelty: Medium-high. The transform-coding framing is a clean integration of signal-compression theory into the KV-cache quantization literature, and the "brief calibration, no retraining" property makes it operationally attractive.
- Impact: High if 20× holds under integration with sparse-attention and reasoning workloads; competitive against the quantization-vs-rank-reduction baselines (see also [arXiv:2604.11501 — Quantization Dominates Rank Reduction](https://arxiv.org/abs/2604.11501)).
- Runtime evaluation: Partial. Benchmark accuracy is clean; wall-clock throughput on a serving stack is the natural ask.

### 19. Leyline — KV cache directives for agentic inference ([arXiv:2606.01065](https://arxiv.org/abs/2606.01065); June 2026)

- Reference: [arXiv:2606.01065](https://arxiv.org/abs/2606.01065).
- Summary: Introduces **KV cache directives** — annotations on prompt chunks that tell the serving system how to treat them (pin, share, evict, hint for prefetch) — targeted at multi-step agentic workflows where cache lifetimes don't match turn boundaries. Spiritual cousin of Dynamo's `kvTransferPolicy` knob (Entry #4) but exposed at the *prompt-content level* rather than at the deployment-topology level.
- Novelty: High for the agentic-inference niche. First prompt-level language for *programmer-authored* KV-cache lifetime hints; most prior work treats cache lifetimes as fully implicit.
- Impact: Medium. Requires buy-in from both engines and agent-framework authors; if LangGraph / CrewAI / etc. adopt a shared directive vocabulary, this becomes the standard. Otherwise it stays a research proposal.
- Runtime evaluation: Partial from search snippets — the paper's abstract-level numbers were not retrieved; agentic-workflow traces are the natural eval target.

### 20. HijackKV — security threat in position-independent KV cache reuse ([arXiv:2607.19957](https://arxiv.org/abs/2607.19957); July 2026)

- Reference: [arXiv:2607.19957](https://arxiv.org/abs/2607.19957).
- Summary: First documented **adversarial** paper against position-independent KV cache reuse (the class of mechanisms that let KV blocks be reused across requests with different prefix contexts): shows that a malicious prefix fragment can poison the reused cache in a way that persists into another user's request, with implications for cross-request leakage and injection. Doesn't propose a complete defense; frames the threat model.
- Novelty: High for the KV-cache-security literature, which has been thin (the previous entry in that line was CachePrune in the May/June window).
- Impact: Potentially high for operators doing cross-request cache sharing (vLLM prefix cache, LMCache cross-request mode, MinIO MemKV cluster-wide cache); forces an explicit threat-model statement for the position-independent-reuse feature set.
- Runtime evaluation: Partial — demonstrates the attack; doesn't publish defender-side latency/throughput for proposed mitigations. Pair with [CachePrune (arXiv:2605.23640)](https://arxiv.org/abs/2605.23640) as the growing KV-cache-security sub-area.

---

## Additional context (noted this period, not selected as top entries)

- **More arXiv KV-cache mechanism work in window (abstracts not fully retrieved; filed for completeness):**
  - [SwiftCache: Efficient LLM Serving for Multi-turn Conversations with Heterogeneous KV Cache Sharing (arXiv:2606.16135)](https://arxiv.org/abs/2606.16135).
  - [PEEK: Predictive Queue-Informed KV Cache Management for LLM Serving (arXiv:2607.02525)](https://arxiv.org/abs/2607.02525).
  - [Towards Efficient Large Language Model Serving: A Survey on System-Aware KV Cache Optimization (arXiv:2607.08057)](https://arxiv.org/abs/2607.08057).
  - [Unified KV Pooling to Accelerate Long-Context LLM Serving (arXiv:2606.14779)](https://arxiv.org/abs/2606.14779).
  - [Recency/Frequency Adaptive KV Caching (arXiv:2606.21238)](https://arxiv.org/abs/2606.21238) — up to 10.8% hit-rate gain, 12.6% TTFT reduction vs. naive vLLM on synthetic doc QA.
  - [Coverage-Driven KV Cache Eviction (arXiv:2606.29563)](https://arxiv.org/abs/2606.29563).
  - [From Tensor Buffer to Distributed Memory Hierarchy: A Survey of KV Cache Management for LLM Serving (arXiv:2607.02574)](https://arxiv.org/abs/2607.02574).
  - [LaCache: Robust Semantic Caching for LLM Serving (arXiv:2608.01718)](https://arxiv.org/abs/2608.01718).
  - [PTStore: Distributed Prefix Caching and Replication for High Throughput Inference Serving (arXiv:2607.22648)](https://arxiv.org/abs/2607.22648).
  - [Bridging LLM Serving and CXL-SSDs with Chunk-Aware KV Cache Management (arXiv:2609.26828)](https://arxiv.org/abs/2609.26828).
  - [TraCT: Disaggregated LLM Serving with CXL Shared Memory KV Cache at Rack-Scale (arXiv:2512.18194)](https://arxiv.org/abs/2512.18194) — late Dec 2025 reposted and in circulation this period.
  - [SAC: Disaggregated KV Cache System for Sparse Attention LLMs with CXL (arXiv:2606.19746)](https://arxiv.org/abs/2606.19746).
  - [Autonomy-of-Heads: Data-Free Sparse Attention from Frozen Query-Key Geometry (arXiv:2608.06849)](https://arxiv.org/abs/2608.06849).
  - [Open-TQ-Metal: Fused Compressed-Domain Attention for Long-Context LLM Inference on Apple Silicon (arXiv:2604.16957)](https://arxiv.org/abs/2604.16957) — 48× attention speedup at 128K, 3.2× KV cache compression; makes Llama 3.1 70B at 128K feasible on a 64 GB Mac.
  - [NOSA: Native and Offloadable Sparse Attention (arXiv:2510.13602, ICML 2026 workshop)](https://arxiv.org/abs/2510.13602) — up to 5.04× / 1.92× / 1.83× over FullAttn / InfLLMv2 / ShadowKV respectively.
  - [EVICPRESS: Joint KV-Cache Compression and Eviction (arXiv:2512.14946)](https://arxiv.org/abs/2512.14946) — 1.43–3.77× TTFT reduction, built on vLLM + LMCache.
  - [KV-CAR: KV Cache Compression using Autoencoders and KV Reuse (arXiv:2512.06727)](https://arxiv.org/abs/2512.06727).
  - [KV Cache Compression for Inference Efficiency in LLMs: A Review (arXiv:2508.06297)](https://arxiv.org/abs/2508.06297).
  - [KV Cache Optimization Strategies for Scalable and Efficient LLM Inference (arXiv:2603.20397)](https://arxiv.org/abs/2603.20397).
  - [AttnCache: Accelerating LLM Prefill via Attention Map Reuse (arXiv:2510.25979)](https://arxiv.org/abs/2510.25979) — 1.6× end-to-end / 3× attention speedup on GPU with negligible accuracy loss.
  - [Non-Monotonic Latency in Apple MPS Decoding: KV Cache Interactions and Execution Regimes (arXiv:2605.08913)](https://arxiv.org/abs/2605.08913).
  - [Efficient KV Cache Migration for Geo-Distributed LLM Inference in Collaborative Edge Computing (ICDCS 2026)](https://researchr.org/publication/ZhangCWCW26/bibtex).
  - [IETF Internet-Draft draft-li-cats-kv-cache-distribution-00 (July 2026)](https://datatracker.ietf.org/doc/draft-li-cats-kv-cache-distribution/) — early signal that KV-cache routing is being considered as a standardizable network concern.
- **Systems venues — in-window / adjacent accepted-paper leads (full lists not fully retrieved):**
  - [OSDI '26 full contents (July 13–15, 2026, Seattle)](https://www.usenix.org/sites/default/files/osdi26-contents.pdf) — "KV Cache and Long Context" session covered in Entry #1; broader LLM-serving sessions worth independently reading. [papers.cool indexes 136 OSDI '26 papers](https://papers.cool/venue/OSDI.2026).
  - [SIGMOD 2026 — DepCache: KV cache management for GraphRAG with dependency attention (DOI 10.1145/3769778)](https://api.crossref.org/works/10.1145%2F3769778) — 1.5–5× throughput, up to 3.2× TTFT reduction, no accuracy loss.
  - [VLDB 2026 — Garnet: A Next-Generation Cache-Store (Microsoft; reportedly best paper)](https://www.microsoft.com/en-us/research/group/datasystems/publications/) — verify the best-paper claim.
  - **HotStorage '26** (Prague, September 28–29, 2026): CFP + reviewer-assignment emails cite submissions **"LLM KV-cache: To Restore or To Recompute, That Is the Question"** and **"CKAC: A Checkpoint-Aware Persistent Caching System"** — acceptance status not yet publicly confirmed. [HotStorage/SOSP 2026 CFP](https://www.sigarch.org/call-contributions/hotstorage-sosp-2026/).
  - **SOSP '26** (Prague, September 29, 2026): acceptance notifications were due July 3, 2026, but no full list surfaced in this search cycle. TU Dresden announced 4 accepted posters, none on caching ([TU Dresden news](https://tu-dresden.de/ing/informatik/sya/netd/about/news/four-posters-accepted-at-acm-sosp-2026)); SmartGen (Entry #15) is a plausible but unconfirmed SOSP '26 candidate.
  - [ICLR 2026 — KVTC poster](https://iclr.cc/virtual/2026/poster/10008708) covered in Entry #18.
  - **NeurIPS 2025** → NeurIPS 2026 cycle: Tail-Optimized Caching (Entry #13) was NeurIPS 2025. NeurIPS 2026 accepted lists not yet available in window.
- **Inference-stack vendor activity this period:**
  - [vLLM Kimi K3 Day-0 blog (July 27)](https://vllm.ai/blog/2026-07-27-k3) · [Preview blog (July 22)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview) · [Tiered KV Cache Offloading in vLLM (Sep 10)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) — all covered in Entry #3.
  - [vLLM × Novita AI PegaFlow for production-grade external KV cache (May 18, 2026)](https://vllm.ai/blog/2026-05-18-pegaflow) — carried from the prior window; the production-grade companion to py-kvcache (Entry #16).
  - [vLLM-Ascend v0.23.0 release notes (Aug 16, 2026)](https://docs.vllm.ai/projects/ascend/en/v0.23.0/user_guide/release_notes.html) and [v0.23.0rc1 (Jul 20)](https://docs.vllm.ai/projects/ascend/en/v0.22.1rc/user_guide/release_notes.html) — hybrid/Mamba prefix caching, CPU/SSD offload in AscendStore, C8 INT8 KV cache extended to sparse-attention paths, recompute KV offload for P/D decoder nodes, layerwise KV Pooling with Memcache backend.
  - [NVIDIA Dynamo TensorRT-LLM runtime 1.1.0 → 1.2.1 containers on NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/ai-dynamo/containers/tensorrtllm-runtime), nightly builds dated 2026-06-25 and 2026-07-20 — version churn in Entry #4.
  - [AMD / Moonshot — Rebuilding Agentic AI from First Principles for AMD GPU (together with Moonshot AI)](https://www.amd.com/en/developer/resources/technical-articles/2026/rebuilding-agentic-ai-for-amd-gpu.html) — cache-aware scheduling + prefetch + TTL/context-level eviction + HBM/DRAM/SSD tiered pool, relevant background for Kimi K3 serving on MI-series.
- **Storage-system caching, non-LLM:**
  - [CacheLib 2026.05.25.00 (May 25/26, 2026)](https://www.phoronix.com/news/CacheLib-2026.05.25) — first new tag after a ~2-year hiatus, framed by trade press around AI-era DRAM economics making NVMe/flash caching attractive again; still no public changelog as of coverage. Carries over from prior window.
  - [CacheLink: Efficient Multi-Device Secondary Caching for RocksDB (2026)](https://www.citedrive.com/en/discovery/cachelink-efficient-multi-device-secondary-caching-for-rocksdb/) — academic work using CacheLib as a secondary cache for RocksDB across HDDs/SSDs/NVMe.
  - FAST 2026 (Feb 24–26) — best-paper list not surfaced in this cycle; prior window noted MOST (Mirror-Optimized Storage Tiering, [arXiv:2512.03279](https://arxiv.org/abs/2512.03279)) and SolidAttention as accepted papers for the Spring cycle. Confirmed-cite re-check pending.
  - No in-window RocksDB release-notes activity surfaced; no new Memcached release surfaced beyond the May 1.6.42 security release noted in prior window.
- **Frontier-lab notable items this period:**
  - [OpenAI — Better prompt caching for GPT-6 (Sep 22, 2026)](https://www.openai.com/blog/better-prompt-caching-for-gpt-6) covered in Entry #7.
  - [Moonshot — Kimi K3 blog](https://www.kimi.com/blog/kimi-k3) covered in Entry #5.
  - Apple: closest in-window Apple-side piece is third-party ([Open-TQ-Metal, arXiv:2604.16957](https://arxiv.org/abs/2604.16957)); no new Apple ML Research blog on KV cache in window. The 2025 Apple Intelligence tech report ([arXiv:2507.13575](https://arxiv.org/abs/2507.13575)) remains the primary KV-sharing reference for on-device models.
  - DeepSeek V4 reports described in Entry #6.
  - Google: no in-window DeepMind/Google Research cache-specific blog surfaced beyond the May 19 I/O recap carried from the prior window.
  - Microsoft: OasisKV co-authored by Microsoft (Entry #12). No independent Microsoft inference-serving cache blog surfaced.
  - Meta FAIR: no in-window FAIR inference/caching blog surfaced; AttnCache (arXiv:2510.25979) is in-window but Meta attribution not confirmed.
- **Curated trackers and HN:**
  - [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management) · [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression) · [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) — tracker activity continues but no window-defining additions beyond papers linked above.
  - HN threads: no high-signal in-window thread surfaced in this search cycle; worth a dedicated Algolia HN search next week on terms "KV cache" / "prefix caching" with date filter.
- **Explicit negatives this period:**
  - No new in-window Hugging Face / xAI / Mistral / Cohere / Zhipu / 01.AI / ByteDance Seed / Baidu / Tencent cache-primary blog surfaced beyond the Moonshot K3 release.
  - No MLSys 2027 CFP yet (post-dates window).
  - No new Cloudflare / Fastly / Akamai in-window post on CDN cache mechanics relevant to LLM inference.
  - No in-window ATC '26 accepted-paper list retrieved; placeholder for next sweep.
  - MLPerf Storage v3.0 results (Sept 1, 2026) are first cross-vendor inference numbers but not yet digested in this report; worth a focused next-week pass.

---

## References

- [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md) — prior report.
- [OSDI '26 Technical Sessions](https://www.usenix.org/node/318377).
- [OSDI '26 contents PDF](https://www.usenix.org/sites/default/files/osdi26-contents.pdf).
- [Strata (OSDI '26) — USENIX page](https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang) · [PDF](https://www.usenix.org/system/files/osdi26-xie-zhiqiang.pdf) · [arXiv:2508.18572](https://arxiv.org/abs/2508.18572).
- [ECHO (OSDI '26) — USENIX page](https://www.usenix.org/conference/osdi26/presentation/liu-guangda) · [PDF](https://www.usenix.org/system/files/osdi26-liu-guangda.pdf).
- [DirectKV "No Buffer, No Bottleneck" (OSDI '26) — USENIX page](https://www.usenix.org/conference/osdi26/presentation/luo) · [PDF](https://www.usenix.org/system/files/osdi26-luo.pdf).
- [LMCache paper — arXiv:2510.09665](https://arxiv.org/abs/2510.09665).
- [vLLM 0.26.0 release notes](https://newreleases.io/project/pypi/vllm/release/0.26.0) · [vLLM 0.27.0 release notes](https://newreleases.io/project/pypi/vllm/release/0.27.0) · [vLLM 0.28.0 release notes](https://newreleases.io/project/pypi/vllm/release/0.28.0).
- [rohitai.com — vLLM 0.26.0 Makes KV Tiering an Infrastructure Contract](https://rohitai.com/blog/vllm-0-26-open-source-serving-stack-ai-inference).
- [rohitai.com — vLLM 0.27.0 Expands the Runtime](https://rohitai.com/blog/vllm-0-27-open-source-serving-runtime-kimi-k3-rust-control-plane).
- [vLLM — Kimi K3 Preview (July 22, 2026)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview).
- [vLLM — Kimi K3 Day-0 (July 27, 2026)](https://vllm.ai/blog/2026-07-27-k3).
- [vLLM — Tiered KV Cache Offloading (Sep 10, 2026)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading).
- [vLLM × Novita AI PegaFlow (May 18, 2026)](https://vllm.ai/blog/2026-05-18-pegaflow).
- [vLLM-Ascend v0.23.0 release notes](https://docs.vllm.ai/projects/ascend/en/v0.23.0/user_guide/release_notes.html).
- [NVIDIA Dynamo v1.1.1 architecture flow](https://docs.nvidia.com/dynamo/v1.1.1/design-docs/architecture-flow).
- [NVIDIA Dynamo v1.2.1 glossary](https://docs.nvidia.com/dynamo/v1.2.1/resources/glossary.md).
- [NVIDIA Dynamo disaggregated serving (latest)](https://docs.nvidia.com/dynamo/latest/design-docs/disaggregated-serving).
- [ai-dynamo RFC #7861: Prefix-Aware Delta KV Cache Transfer](https://github.com/ai-dynamo/dynamo/discussions/7861).
- [Rafay — NVIDIA Dynamo: Turning Disaggregated Inference Into a Production System](https://rafay.co/ai-and-cloud-native-blog/nvidia-dynamo-turning-disaggregated-inference-into-a-production-system).
- [Kimi K3 Moonshot blog](https://www.kimi.com/blog/kimi-k3).
- [Codepointer — How Kimi K3 Engineered Its Way to the Frontier](https://codepointer.substack.com/p/how-kimi-k3-engineered-its-way-to).
- [Medium — Kimi K3 technical report explained](https://medium.com/data-science-in-your-pocket/kimi-k3-technical-report-explained-adc8697fe202).
- [DeepSeek V4 preview coverage index](https://www.bestblogs.dev/explore/topics/deepseek-v4-preview-release).
- [Latent.space — AI News: DeepSeek V4 Pro 1.6T A49B](https://www.latent.space/p/ainews-deepseek-v4-pro-16t-a49b-and).
- [DeepSeek V4 architecture deep dive (boringbot.substack.com)](https://boringbot.substack.com/p/deepseek-v4-architecture-deep-dive).
- [smol.ai — DeepSeek V4 (26-04-24)](https://news.smol.ai/issues/26-04-24-deepseek-v4).
- [DeepSeek V4 Pro DSpark — the architecture is ready](https://blog.pr-602.umans.ai/blog/deepseek-v4-pro-dspark-the-architecture-is-ready/).
- [OpenAI — Better prompt caching for GPT-6](https://www.openai.com/blog/better-prompt-caching-for-gpt-6).
- [ToolNavs — GPT-6 up to 90% off cached tokens](https://toolnavs.com/de/article/2044-openai-upgrades-prompt-caching-for-gpt-6-up-to-90-off-cached-input-tokens).
- [MinIO MemKV launch announcement (May 12, 2026)](https://www.min.io/press/minio-announces-memkv-purpose-built-context-memory-store-for-ai-inference).
- [MinIO MemKV product page](https://www.min.io/product/memkv).
- [MinIO MemKV RELEASE.2026-07-15T20-45-38Z notes](https://mirror.dl.min.io/aistor/memkv/release/notes/release-notes-RELEASE.2026-07-15T20-45-38Z.md?raw=true).
- [MinIO MemKV RELEASE.2026-08-14T18-23-15Z notes](https://mirror.dl.min.io/aistor/memkv/release/notes/release-notes-RELEASE.2026-08-14T18-23-15Z.md?raw=true).
- [MinIO docs — vLLM native offloading + MemKV](https://docs.min.io/memkv/integrate/vllm-offloading/).
- [HPCwire/AIwire — MinIO Announces MemKV (May 12, 2026)](https://www.hpcwire.com/aiwire/2026/05/12/minio-announces-memkv-purpose-built-context-memory-store-for-ai-inference/).
- [MinIO blog — The Complete GPU Storage Stack: AIStor + MemKV Architecture Guide](https://www.min.io/blog/the-complete-gpu-storage-stack-aistor-memkv-architecture-guide).
- [WEKA — Augmented Memory Grid + NIXL](https://www.weka.io/blog/ai-ml/weka-accelerates-ai-inference-with-nvidia-dynamo-and-nvidia-nixl/).
- [NAND Research — WEKA NeuralMesh 6 & WEKApod 3](https://nand-research.com/weka-neuralmesh-6-and-wekapod-3-density-kv-cache-and-ai-economics/3/).
- [storagereview.com — storage array roundup (zh-CN with MLPerf Storage v3.0 update)](https://www.storagereview.com/zh-CN/best/storage-arrays).
- [VAST — A New Memory Tier for AI at Scale](https://www.vastdata.com/blog/a-new-memory-tier-for-ai-at-scale).
- [A Year in LLM Serving — arXiv:2608.13573](https://arxiv.org/abs/2608.13573).
- [William Nixon seminar @ Harvard SEAS Systems (June 29, 2026)](https://systems.seas.harvard.edu/seminar/2026-06-29-william-nixon/).
- [ShadowServe — arXiv:2509.16857](https://arxiv.org/abs/2509.16857).
- [OasisKV — arXiv:2608.08097](https://arxiv.org/abs/2608.08097) · [HuggingFace papers](https://huggingface.co/papers/2608.08097).
- [Tail-Optimized Caching for LLM Inference — arXiv:2510.15152](https://arxiv.org/abs/2510.15152) · [NeurIPS 2025 poster](https://neurips.cc/virtual/2025/poster/119644).
- [BanaServe — arXiv:2510.13223](https://arxiv.org/abs/2510.13223).
- [SmartGen — arXiv:2607.28150](https://arxiv.org/abs/2607.28150).
- [py-kvcache — arXiv:2609.11744](https://arxiv.org/abs/2609.11744) · [SNIA talk — vendor-neutral block-layer characterization](https://www.snia.org/node/19721).
- [Cache-Resident LLM Inference — arXiv:2606.25353](https://arxiv.org/abs/2606.25353).
- [KV Cache Transform Coding (KVTC) — arXiv:2511.01815](https://arxiv.org/abs/2511.01815) · [ICLR 2026 poster](https://iclr.cc/virtual/2026/poster/10008708) · [ICLR proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3fb6f10bd2784f6cfb6a6ed6280df40c-Abstract-Conference.html).
- [KV Cache Compression Through the Lens of Transform Coding — arXiv:2608.14191](https://arxiv.org/abs/2608.14191).
- [VentureBeat — NVIDIA shrinks LLM memory 20× without changing model weights](https://venturebeat.com/ai/nvidia-shrinks-llm-memory-20x-without-changing-model-weights).
- [Leyline — arXiv:2606.01065](https://arxiv.org/abs/2606.01065).
- [HijackKV — arXiv:2607.19957](https://arxiv.org/abs/2607.19957).
- [CachePrune — arXiv:2605.23640](https://arxiv.org/abs/2605.23640).
- [HotStorage/SOSP 2026 CFP](https://www.sigarch.org/call-contributions/hotstorage-sosp-2026/).
- [TU Dresden — four posters accepted at ACM SOSP 2026](https://tu-dresden.de/ing/informatik/sya/netd/about/news/four-posters-accepted-at-acm-sosp-2026).
- [DepCache — SIGMOD 2026 (DOI 10.1145/3769778)](https://api.crossref.org/works/10.1145%2F3769778).
- [Garnet — Microsoft Research publication listing](https://www.microsoft.com/en-us/research/group/datasystems/publications/).
- [papers.cool OSDI 2026 index](https://papers.cool/venue/OSDI.2026).
- [AMD / Moonshot — Rebuilding Agentic AI for AMD GPU](https://www.amd.com/en/developer/resources/technical-articles/2026/rebuilding-agentic-ai-for-amd-gpu.html).
- [CacheLib 2026.05.25 — Phoronix coverage](https://www.phoronix.com/news/CacheLib-2026.05.25).
- [CacheLink: Efficient Multi-Device Secondary Caching for RocksDB](https://www.citedrive.com/en/discovery/cachelink-efficient-multi-device-secondary-caching-for-rocksdb/).
- [MOST (Mirror-Optimized Storage Tiering) — arXiv:2512.03279](https://arxiv.org/abs/2512.03279).
- [AttnCache — arXiv:2510.25979](https://arxiv.org/abs/2510.25979).
- [Open-TQ-Metal — arXiv:2604.16957](https://arxiv.org/abs/2604.16957).
- [NOSA — arXiv:2510.13602](https://arxiv.org/abs/2510.13602).
- [EVICPRESS / CacheServe — arXiv:2512.14946](https://arxiv.org/abs/2512.14946).
- [TraCT — arXiv:2512.18194](https://arxiv.org/abs/2512.18194).
- [SAC — arXiv:2606.19746](https://arxiv.org/abs/2606.19746).
- [KV Cache Compression for Inference Efficiency in LLMs: A Review — arXiv:2508.06297](https://arxiv.org/abs/2508.06297).
- [KV Cache Optimization Strategies — arXiv:2603.20397](https://arxiv.org/abs/2603.20397).
- [Towards Efficient LLM Serving: Survey on System-Aware KV Cache Optimization — arXiv:2607.08057](https://arxiv.org/abs/2607.08057).
- [From Tensor Buffer to Distributed Memory Hierarchy — arXiv:2607.02574](https://arxiv.org/abs/2607.02574).
- [LaCache — arXiv:2608.01718](https://arxiv.org/abs/2608.01718).
- [PTStore — arXiv:2607.22648](https://arxiv.org/abs/2607.22648).
- [Bridging LLM Serving and CXL-SSDs — arXiv:2609.26828](https://arxiv.org/abs/2609.26828).
- [SwiftCache — arXiv:2606.16135](https://arxiv.org/abs/2606.16135).
- [PEEK — arXiv:2607.02525](https://arxiv.org/abs/2607.02525).
- [Unified KV Pooling — arXiv:2606.14779](https://arxiv.org/abs/2606.14779).
- [Recency/Frequency Adaptive KV Caching — arXiv:2606.21238](https://arxiv.org/abs/2606.21238).
- [Coverage-Driven KV Cache Eviction — arXiv:2606.29563](https://arxiv.org/abs/2606.29563).
- [Autonomy-of-Heads — arXiv:2608.06849](https://arxiv.org/abs/2608.06849).
- [KV-CAR — arXiv:2512.06727](https://arxiv.org/abs/2512.06727).
- [Non-Monotonic Latency in Apple MPS Decoding — arXiv:2605.08913](https://arxiv.org/abs/2605.08913).
- [Efficient KV Cache Migration for Geo-Distributed LLM Inference (ICDCS 2026)](https://researchr.org/publication/ZhangCWCW26/bibtex).
- [IETF draft-li-cats-kv-cache-distribution-00](https://datatracker.ietf.org/doc/draft-li-cats-kv-cache-distribution/).
- [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management).
- [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression).
- [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization).
- [NVIDIA Dynamo TensorRT-LLM runtime containers on NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/ai-dynamo/containers/tensorrtllm-runtime).
- [Quantization Dominates Rank Reduction for KV-Cache Compression — arXiv:2604.11501](https://arxiv.org/abs/2604.11501).
- [Apple Intelligence Foundation Language Models: Tech Report 2025 — arXiv:2507.13575](https://arxiv.org/abs/2507.13575).
