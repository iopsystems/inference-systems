# Weekly Cache Research Report — 2026-09-27

**Run type:** Catch-up run. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Search horizon: 2026-06-08 → 2026-09-27 (~16 weeks). Per the catch-up guidance the horizon was expanded from the usual weekly window and the entry target raised to ~20 primary items; the rest are demoted to an Additional-context section rather than dropped.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** novelty of mechanism or measurement; potential systems / production impact; whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial."

**Organization:** (A) production measurements / empirical studies — real deployments, real traces, real hardware — and (B) academic / idea-forward work — novel mechanisms typically evaluated on benchmarks or simulated traces. Frontier model tech reports that ship a specific attention/KV mechanism are placed under A when the primary reference is a serving/production write-up and under B when the primary reference is the tech-report arXiv.

**Methodology caveat:** arxiv.org, usenix.org, and most vendor blog roots continue to return HTTP 403 or 405 to direct fetches from this environment; details were reconstructed from search-index snippets, MarkTechPost/HPCwire/AIwire/InfoQ coverage, and vendor product pages that did resolve. Numerical claims attributed to arXiv preprints and vendor blogs are "as-claimed" pending a PDF/HTML read. arXiv IDs 2606–2609 are used as month prefixes; a handful of anchor references from the last week of May are included where the in-window citation traffic centers on them and are flagged.

---

## A. Production measurements and empirical studies

### 1. AWS SageMaker HyperPod — Tiered KV cache with Curvine on shared NVMe ([AWS ML Blog, Aug 12, 2026](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/))

- Reference: [AWS ML Blog — Tiered KV cache for large LLMs on Amazon SageMaker HyperPod with Curvine (Aug 12, 2026)](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/). Companion: [AWS Storage Blog — Accelerate inference with KV cache tiering on AWS (late Sept 2026)](https://aws.amazon.com/blogs/storage/accelerate-inference-with-kv-cache-tiering-on-aws/); [SageMaker Inference 2026 year-to-date launches in review (Sept 2026)](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-inference-2026-year-to-date-launches-in-review/).
- Summary: HyperPod's managed tiered KV cache is extended with **Curvine (Rust distributed cache FS)** as an L2 NVMe tier atop object storage, exposed to vLLM/SGLang workers over POSIX-on-object. Reports **up to 100% cross-Pod cache hit rate**, **up to 2.7× TTFT improvement**, and **~56 ms cross-node L2 read latency** for a ~1,900-token prompt. The year-to-date review then aggregates the managed L1 (CPU) + L2 (Redis) + prefix/KV-aware routing story into a **~40% latency reduction / ~25% throughput and cost improvement** headline.
- Novelty: Medium-high. AWS naming **Curvine** as the L2 backend is the new piece — it is the first AWS-authored disclosure of a shared-FS KV tier layered on object storage. The consolidation into the Storage Blog is the first time KV tiering appears as a first-class AWS *storage* narrative rather than an ML-team write-up.
- Impact: High. Alongside the Google Cloud + Managed Lustre write-up (entry #2), this closes the hyperscaler-storage-team story: KV cache is a shared-FS-tier workload, sized in NVMe and priced against S3/GCS, not a per-GPU scratch buffer.
- Runtime evaluation: Yes — TTFT, per-hop latency, hit rate, and aggregate throughput/cost numbers on real HyperPod hardware.

### 2. Google Cloud GKE + Managed Lustre — Multi-node KV offloading ([Google Cloud Blog, July 1, 2026](https://cloud.google.com/blog/topics/developers-practitioners/scaling-llm-inference-multi-node-kv-cache-offloading-with-gke-managed-lustre))

- Reference: [Google Cloud Blog — Scaling LLM Inference: Multi-Node KV Cache Offloading with GKE & Managed Lustre (July 1, 2026)](https://cloud.google.com/blog/topics/developers-practitioners/scaling-llm-inference-multi-node-kv-cache-offloading-with-gke-managed-lustre).
- Summary: Uses **Managed Lustre as a shared cross-node KV cache** for vLLM on GKE. On a 6-node A3 Mega cluster serving Llama-3.3-70B, reports **>40% mean-TTFT reduction vs. host-memory-only KV**, **~75% throughput lift**, and **~50%+ TCO savings**. Extends the Google Next '26 Rapid Storage narrative into GKE how-to territory with a concrete reference architecture.
- Novelty: Medium. Shared-FS-as-KV-tier is a familiar pattern (WEKA/VAST/MinIO in prior weeks), but the Google-authored, hyperscaler-priced, GKE-native numbers are the new piece.
- Impact: High. Sets the "hyperscaler-managed KV tier" baseline that GKE customers will now be compared against, and is the closest counterpart to the AWS Curvine post (entry #1).
- Runtime evaluation: Yes — TTFT, throughput, TCO on a real cluster.

### 3. WEKA NeuralMesh 6 + WEKApod + Nebius B300 benchmark ([HPCwire, June 9 / July 22, 2026](https://www.hpcwire.com/aiwire/2026/06/09/weka-reports-10x-higher-ai-inference-throughput-with-neuralmesh-on-oci/))

- References: [WEKA reports 10× higher inference throughput with NeuralMesh on OCI (June 9, 2026)](https://www.hpcwire.com/aiwire/2026/06/09/weka-reports-10x-higher-ai-inference-throughput-with-neuralmesh-on-oci/) · [WEKA launches NeuralMesh 6 and WEKApod (July 22, 2026)](https://www.hpcwire.com/2026/07/22/weka-launches-neuralmesh-6-and-wekapod-as-ai-inference-pushes-infrastructure-limits/) · [Nebius × WEKA — Shared KV Cache Benchmark on NVIDIA HGX B300 (Q3 2026)](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300).
- Summary: WEKA lifted the **Augmented Memory Grid** into a full **NeuralMesh 6** release with a packaged **WEKApod** appliance, then Nebius published an 8-hour soak of DeepSeek-V4-Pro on HGX B300 comparing HBM-only vs. HBM + WEKA over GPUDirect RDMA/InfiniBand: **93% cache hit rate vs. 40% HBM-only**, **2.4× more requests served on the same node**, **3.1× fewer recomputed tokens**, with **median TTFT held near-flat**. The June OCI headline of **10× token throughput, 10× concurrent users, 7× tokens/GPU on H100** anchors the platform-level claim.
- Novelty: Medium. Numbers are incremental over the prior WEKA/Oracle disclosures (see prior report entry #11), but a **third-party benchmark on B300 with a real DeepSeek-V4-Pro workload** is the missing piece — the first apples-to-apples "with vs. without shared KV" test on a next-gen node.
- Impact: High. The Nebius result is what an operator can point to when justifying a KV-tier procurement decision on B300-class hardware.
- Runtime evaluation: Yes — hit rate, request throughput, recomputation reduction, TTFT drift, all on a controlled workload.

### 4. Pure Storage — Pure KVA 1.0 GA + GPU-native GDS data path ([Pure Storage Blog, July / August 2026](https://blog.everpuredata.com/perspectives/pure-kva-1-solution/))

- References: [Pure KVA 1.0 GA (July 2026)](https://blog.everpuredata.com/perspectives/pure-kva-1-solution/) · [Building a GPU-Native Data Path for Pure KVA (August 2026)](https://blog.everpuredata.com/purely-technical/building-a-gpu-native-data-path-for-pure-kva/) · [20× Faster Inference: First KV Cache for S3 and NFS (April 2026)](https://blog.purestorage.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/) (pre-window anchor).
- Summary: Pure's **KV Accelerator (Pure KVA)** went GA in July with a **GPUDirect Storage** path pushing KV blocks straight from Pure appliances into GPU HBM. Adds precomputed-KV injection across nodes/models, a visibility panel for hit-rate/latency/health, and integrates with NVIDIA Dynamo. Cites **up to 20× faster inference with NFS** and **6× with S3** over standard Ethernet from the anchor post.
- Novelty: Medium-high. Pure is the fourth storage vendor after MinIO/WEKA/VAST to ship a first-class KV tier, but the **GDS-native data path shipped in an enterprise storage array** is genuinely new — most GDS deployments to date have been HPC-file-system.
- Impact: High for enterprise buyers evaluating shared-KV as an alternative to expanding HBM/DPU footprint.
- Runtime evaluation: Yes — vendor-attributed inference-speedup and cost-per-token numbers, plus operational KPIs (hit rate, latency, health) surfaced in the panel.

### 5. VAST Data — DPU-Native Inference on BlueField-4 with NVIDIA ICMS ([VAST Data, Summer 2026](https://www.vastdata.com/press-releases/vast-data-brings-context-memory-to-agentic-ai-bluefield-4))

- References: [VAST brings context memory to agentic AI on BlueField-4](https://www.vastdata.com/press-releases/vast-data-brings-context-memory-to-agentic-ai-bluefield-4) · [NVIDIA Dynamo × VAST: Scalable, optimized inference](https://www.vastdata.com/blog/nvidia-dynamo-vast-scalable-optimized-inference).
- Summary: VAST is one of the first launch partners for **NVIDIA's Inference Context Memory Storage (ICMS) Platform** on **BlueField-4 DPUs** + Spectrum-X Ethernet, positioned as the DPU-native tier for cross-node KV. VAST + Dynamo cites **+90% inference efficiency** and **20× lower TTFT via KV cache offload**. Companion Ray Summit talk covers the long-context specifics.
- Novelty: Medium-high. DPU-native architecture (VAST AI OS running on BF4) is the differentiating move; the ICMS integration turns the "G3.5" tier into an NVIDIA-blessed reference architecture.
- Impact: High as an industry-position piece — ICMS is now a category name that MinIO, WEKA, Pure, and VAST all cite. See cross-cutting observations for what this convergence means.
- Runtime evaluation: Yes — vendor-attributed 90%/20× headline numbers; independent replication pending.

### 6. MinIO — AIStor Memory launch ([MinIO Press, July 29, 2026](https://www.min.io/press/minio-launches-aistor-memory-the-enterprise-memory-foundation-for-agentic-ai))

- Reference: [MinIO Launches AIStor Memory — the Enterprise Memory Foundation for Agentic AI (July 29, 2026)](https://www.min.io/press/minio-launches-aistor-memory-the-enterprise-memory-foundation-for-agentic-ai). Anchor: [Introducing MinIO MemKV (May 12, 2026)](https://www.min.io/blog/introducing-minio-memkv).
- Summary: **AIStor Memory** sits on top of MemKV and turns "shared context memory" into a full product category, adding **agent long-term memory, workspaces, and secrets as native data types**. MemKV itself lifted GPU utilization from **50% → 90%+** on a 128-GPU / 128K-token deployment, with MinIO citing **~$2M/yr compute savings**. The July launch reframes the offering from "KV-cache appliance" to "enterprise memory foundation for agentic AI."
- Novelty: Medium-high. The mechanism is incremental over May's MemKV, but the productization of long-term memory + workspaces + secrets as a first-class storage tier is a new category positioning that competes head-on with Redis Iris (entry #7) and Pure KVA (entry #4).
- Impact: Medium-high for enterprise adopters standardizing agentic-inference infrastructure; the "workspace + secrets" surface is what most in-house agent stacks currently build in-house.
- Runtime evaluation: Partial — GPU-utilization and cost numbers are carried over from MemKV; no fresh AIStor-Memory-specific numbers in the July press release.

### 7. Redis — LangCache GA + Iris context engine ([Redis LangCache](https://redis.io/langcache/); [MarkTechPost coverage, Sept 10, 2026](https://www.marktechpost.com/2026/09/10/meet-redis-langcache/))

- References: [Redis LangCache product page](https://redis.io/langcache/) · [Redis Iris context engine docs](https://redis.io/docs/latest/develop/ai/context-engine/) · [MarkTechPost — Meet Redis LangCache (Sept 10, 2026)](https://www.marktechpost.com/2026/09/10/meet-redis-langcache/).
- Summary: **LangCache** — managed semantic cache for LLM responses, exposed as a REST API — hit GA-track availability in the window, cited by MarkTechPost with **up to 90% LLM API cost reduction** and **cache-hit responses up to 15× faster than re-querying**. The **Iris** context engine bundles LangCache with Context Retriever, Agent Memory, RDI, and Search; **Redis Flex** SSD tier (from prior report) rounds out the stack.
- Novelty: Low as a mechanism (semantic caching for LLMs is well-explored), medium as productization — a managed multi-tenant semantic cache with an official SLA is new for Redis.
- Impact: High for agent-serving cost floors: 90% cost reduction on repeat queries is the number every product team will benchmark against.
- Runtime evaluation: Partial — cost and latency numbers are vendor-attributed, no independent measurement.

### 8. vLLM — Decode Context Parallelism + Kimi K3 tuning + v0.23.0 tiered HMA ([vLLM Blog, Aug 7 / Sept 13, 2026](https://vllm.ai/blog/2026-08-07-decode-context-parallelism))

- References: [Efficient Decode Context Parallelism (Aug 7, 2026)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) · [Kimi K3 Performance Optimizations in vLLM (Sept 13, 2026)](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization) · [vLLM × AgentX (Sept 8, 2026)](https://vllm.ai/blog/2026-09-08-vllm-agentx) · [vLLM v0.23.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.23.0).
- Summary: Three connected pieces. **Decode Context Parallelism (DCP)** shards each request's KV cache along the *sequence* dimension so each GPU holds only 1/N of every request's KV — a new axis of parallelism dedicated to decode — reporting **3× higher throughput on long-context agentic workloads** and **6,091 tok/s/GPU at c512** at 82% KV utilization. The **Kimi K3 optimizations** post lands **56–60% lower latency, 2.2–2.8× throughput, 72–85% lower TTFT** across v0.27.1 → main, using KDA prefix checkpoints, zero-copy mixed KDA batches, PD-disagg + cache offload, and DCP together. **v0.23.0** ships multi-tier KV offloading with object-store secondary tier as HMA default, plus a `on_new_request` per-request offload-policy hook and selective prefix-cache retention for sliding-window KV.
- Novelty: DCP is the standout — Novel. The Kimi-K3 tuning post is incremental engineering on top of it. The v0.23 tiered HMA + per-request policy hook is Novel at the interface level: KV placement is now programmable per request.
- Impact: High for long-context and agentic serving; DCP is the piece operators will reach for first when KV is the HBM bottleneck.
- Runtime evaluation: Yes for DCP and Kimi K3 (throughput, TTFT, latency curves); qualitative for v0.23 (hard numbers deferred to follow-up blogs).

### 9. NVIDIA Dynamo v1.2.0 + Snapshot ([NVIDIA Developer Blog, June 11, 2026](https://developer.nvidia.com/blog/nvidia-dynamo-snapshot-fast-startup-for-inference-workloads-on-kubernetes/))

- References: [NVIDIA Developer Blog — Dynamo Snapshot (June 11, 2026)](https://developer.nvidia.com/blog/nvidia-dynamo-snapshot-fast-startup-for-inference-workloads-on-kubernetes/) · [Dynamo v1.2.0 release (June 2, 2026)](https://docs.nvidia.com/dynamo/reference/releases/v1-2-0) · [Spheron — NVIDIA ICMS + KV NVMe inference guide](https://www.spheron.network/blog/nvidia-icmsp-kv-cache-nvme-inference-guide/).
- Summary: Two disclosures that together standardize NVIDIA's KV-as-tiered-storage story. **Dynamo Snapshot** is a CRIU + `cuda-checkpoint` DaemonSet writing artifacts to shared storage with explicit **KV cache unmap** to shrink checkpoints; reports **gpt-oss-120b 21× faster startup on 8-striped NVMe**, artifact size **190 GiB → 6 GiB** on Qwen3-0.6B/B200, and **up to 7.9× faster CRIU restore**. **v1.2.0** adds a **Branch-Sharded KV Indexer** (parallel prefix matching across shards) as the default approximate-routing backend, plus a **shared-KV integration interface for third-party caches** — the plug-in surface that MinIO, WEKA, VAST, and Pure now target. Underneath it all sits the **NIXL** transport (NVLink intra-node, InfiniBand RDMA inter-node, PCIe local, TCP fallback) covered in the ICMS guide.
- Novelty: Novel across all three pieces. The BSI + third-party shared-cache API is the architectural move — Dynamo has become the reference orchestrator for the "G3.5" tier.
- Impact: High. Every storage vendor's KV-tier announcement in the window (WEKA/VAST/Pure/MinIO) uses Dynamo + NIXL as its serving path; that is the platform lock-in playing out in real time.
- Runtime evaluation: Yes for Snapshot (startup time, artifact size, restore speed); qualitative for v1.2.0 (hard numbers land in vendor integration blogs).

### 10. Modal — Quail hits ~1B tokens/min/GPU by co-optimizing a query planner with the inference engine ([Modal Blog, Q3 2026](https://modal.com/blog/quail-billion-tpm))

- Reference: [Modal — Hitting a billion tokens per minute on one GPU by combining a query planner and an inference engine (Q3 2026)](https://modal.com/blog/quail-billion-tpm).
- Summary: **Quail** reorders AI-SQL operators so that KV context needed by successive ops stays resident in HBM, wraps a modified Hydragen/cascade-attention kernel to reuse the shared prefix across rows, and drives join-order search from a KV-reuse cost model. Reports **>1B input tokens/min per H100**, **1.84× vs. vLLM on AI-SQL benchmark**, **~10× vs. vLLM on multi-join queries**, at **<$0.06 per billion tokens on Modal**.
- Novelty: High. The general lesson — the *query planner* is the right layer to decide KV residency for structured/batch workloads — is fresh and different from every other entry this period. Cascade attention is known; making the planner cache-aware is not.
- Impact: Medium-high for batch inference over tabular / structured data (analytics, ETL-augmented AI, log analysis). Whether the query-planner integration generalizes beyond Modal's substrate is the open question.
- Runtime evaluation: Yes — tokens/min/GPU on real workloads with published $/token.

### 11. OpenAI GPT-5.6 automatic prompt cache routing + 24-hour extended cache ([OpenAI, July 9, 2026](https://openai.com/index/better-prompt-caching-for-gpt-6/))

- References: [OpenAI — Better Prompt Caching for GPT-6 (July 9, 2026)](https://openai.com/index/better-prompt-caching-for-gpt-6/) · [OpenAI Prompt Caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) · [Digital Applied — Prompt caching changes at OpenAI & Anthropic, Sept 22–24 2026](https://www.digitalapplied.com/blog/prompt-caching-changes-openai-anthropic-september-2026).
- Summary: **Automatic cache routing** (no `cache_key` needed), **1024-token minimum prefix**, **30-min default TTL**, plus an **extended-cache tier that offloads KV tensors to GPU-local storage with 24-hour retention**. Explicit breakpoints replace free implicit writes; a dashboard and miss-diagnostics surface actual cache-hit behavior. September follow-up: mid-conversation reasoning-effort change without cache loss.
- Novelty: Medium. Automatic routing is API polish; **24-hour KV offload to GPU-local storage** is the substantive mechanism disclosure — it is the OpenAI-side analog of the storage-vendor KV tiers, done as an implicit API-level feature rather than a customer-visible tier.
- Impact: High and immediate for OpenAI API economics: the cache-read tier stays at **0.1× base input**, which resets the cost floor for prompt-heavy agentic workloads.
- Runtime evaluation: Partial — pricing and TTL are disclosed; hit-rate/latency curves are shown per-customer via the diagnostics dashboard, not in an aggregate publication.

### 12. Anthropic — Claude Sonnet 5 GA + Context Editing & Memory Tool ([Anthropic, June 30 / Sept 29, 2026](https://www.anthropic.com/news/claude-sonnet-5))

- References: [Anthropic — Claude Sonnet 5 (June 30, 2026)](https://www.anthropic.com/news/claude-sonnet-5) · [Anthropic — Context Management (Sept 29, 2026)](https://claude.com/blog/context-management) · [Digital Applied — Prompt caching changes at OpenAI & Anthropic, Sept 22–24 2026](https://www.digitalapplied.com/blog/prompt-caching-changes-openai-anthropic-september-2026).
- Summary: **Sonnet 5** launched with 1M context, standard 5-min/1-hour cache TTLs, cached input at **$0.20/M**, cached-read at **0.1× base**. The **Context Editing API** auto-clears stale `tool_use`/`thinking` blocks **before** token counting and **after** prompt-cache lookup — the prefix stays warm across edits. The **Memory Tool** persists files across sessions. Anthropic reports **+29% task performance with context editing alone** and **+39% with context editing + memory tool**. The **inline-tools-2026-09-15** beta allows mid-conversation tool addition without invalidating the cache.
- Novelty: Medium. Cache-preserving context management as a first-class API abstraction is genuinely new — every previous provider forced the developer to choose between edits (cache-invalidating) and cache hits.
- Impact: High for long-horizon agents and multi-tool workflows where the KV cache would otherwise churn on every edit.
- Runtime evaluation: Task-quality deltas measured (+29%, +39%); wall-clock TTFT/cost curves not published separately.

### 13. Google — TurboQuant 3-bit KV cache quantization ([Google Research Blog](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/))

- Reference: [Google Research — TurboQuant: Redefining AI Efficiency with Extreme Compression](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/). ICLR 2026 paper.
- Summary: Two-stage calibration-free KV quantizer: **PolarQuant** (random orthogonal rotation + optimal scalar quantization) followed by a **1-bit QJL error corrector**. Data-oblivious, no calibration, no retraining, applies to any GGUF transformer. Reports **~3 bits/value (5–6× reduction from FP16)**, **up to 8× attention speedup**, and **near-zero accuracy loss**. Community re-implementations (e.g., turboquant-cpp) shipped inside the window.
- Novelty: High. The calibration-free property, combined with drop-in applicability at 3 bits, is the strongest "just ship it" 2–3-bit KV result in the window — pairs cleanly with the DeepSeek FP4 KV story (entry #16) on the other side of the frontier.
- Impact: High. If community throughput measurements confirm the 8× attention speedup on production stacks, TurboQuant is the default KV quantizer for the next round of open-model deployments.
- Runtime evaluation: Yes — attention-speedup and accuracy numbers in the blog; community reimplementations under active benchmarking.

### 14. Red Hat AI / llm-d / KServe — the "KV-aware K8s scheduler" story lands in production ([Red Hat Developer, June 24, 2026](https://developers.redhat.com/articles/2026/06/24/optimizing-distributed-ai-inference-advanced-deployment-patterns))

- References: [Red Hat Developer — Optimizing distributed AI inference: Advanced deployment patterns (June 24, 2026)](https://developers.redhat.com/articles/2026/06/24/optimizing-distributed-ai-inference-advanced-deployment-patterns) · [Intelligent inference scheduling with llm-d on Red Hat AI (June 11, 2026)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai) · [llm-d v0.9 release (Aug 28, 2026)](https://llm-d.ai/blog) · [KServe — Cloud-native AI inference: KServe + llm-d](https://kserve.github.io/website/blog/cloud-native-ai-inference-kserve-llm-d) (v0.20.0 Aug 6 / v0.21.0-rc0 Sept 10).
- Summary: A tight cluster of Red Hat + llm-d + KServe releases turn **KV-aware scheduling** into a K8s primitive. The Sept 23 sibling article reports **71% TTFT cut (995 ms → 287 ms)** on H200 via prefix-cache-aware routing; the June 11 post cites **3× output tok/s and 2× TTFT reduction** in adjacent llm-d/KServe measurements. **llm-d v0.9** adds router HA, KEDA autoscaling, e2e observability, and bounded flow control; **KServe v0.20/v0.21** carries prefix-aware routing and distributed/persistent KV across replicas.
- Novelty: Incremental at the mechanism level, novel at the K8s-operator level: `LLMInferenceService` with prefix routing is a scheduling primitive customers can now declare, not a bespoke deployment.
- Impact: High for K8s-native inference. This is the substrate every hyperscaler-adjacent operator will run against.
- Runtime evaluation: Yes — TTFT and throughput deltas across the article series.

### 15. Meta CacheLib — resumed release cadence + FDP direction ([Phoronix, May 25](https://www.phoronix.com/news/CacheLib-2026.05.25); [CacheLib releases](https://github.com/facebook/CacheLib/releases))

- Reference: [Phoronix — CacheLib 2026.05.25 (anchor)](https://www.phoronix.com/news/CacheLib-2026.05.25) · [CacheLib releases](https://github.com/facebook/CacheLib/releases) · [CacheLib blog](https://cachelib.org/blog/).
- Summary: After a ~2-year public-release hiatus (first re-release 2026-05-25, at the window boundary), **v2026.07.20** and **v2026.09.14.00** landed cleanly in-window — a resumed cadence rather than a one-off. Roadmap centers on **Flexible Data Placement (FDP)** support to cut SSD write-amplification via Reclaim Units. Trade press frames this against the **2026 DRAM price spike** (contract prices +89% in one quarter per cited industry reporting), which pushes NVMe/flash caching back into the design conversation.
- Novelty: Medium. The FDP integration is architecturally new for CacheLib; the resumed maintenance is itself the news for downstream users (Meta had effectively pinned to an internal fork).
- Impact: Medium-high across the storage-caching field. CacheLib is the substrate for a large fraction of production CDN and object-caching deployments; a 3–4× WAF reduction (typical FDP number) directly changes SSD-lifetime economics under AI-era DRAM pricing.
- Runtime evaluation: No new perf write-up in the two releases; FDP-specific numbers deferred to Cachelib-FDP work.

### 16. DeepSeek V4-Pro and V4.1-Flash — CSA/DSA + FP4 KV push global KV to 890 B/token ([DeepSeek V4.1-Flash tech report, arXiv:2609.19969](https://arxiv.org/abs/2609.19969))

- References: [DeepSeek V4.1-Flash tech report (arXiv:2609.19969)](https://arxiv.org/abs/2609.19969) · [DeepSeek V4 arXiv (2606.19348, June 24)](https://arxiv.org/abs/2606.19348) · [vLLM Blog — Serving DeepSeek V4 (April 24, 2026 anchor)](https://vllm.ai/blog/2026-04-24-deepseek-v4) · [Together AI — Serving DeepSeek V4 on HGX B200 (May 11 anchor)](https://www.together.ai/blog/serving-deepseek-v4-why-million-token-context-is-an-inference-systems-problem).
- Summary: **V4-Pro** combines **Compressed Sparse Attention** (compresses KV of every m tokens into a single learned entry; queries route to top-k compressed entries) with **DeepSeek Sparse Attention** and **Heavily Compressed Attention**; at 1M-token context V4-Pro uses **27% of single-token inference FLOPs** and **10% of the KV cache vs. V3.2**. **V4.1-Flash** (Sept 2026, arXiv:2609.19969) pushes further with **Causal Encoder-Decoder + cross-layer KV reuse in CSA2 + FP4 global KV + SWA Bounded Replay** kernel: global KV footprint drops to **~890 bytes per token** — about a quarter of V4-Flash — and persistent KV is ~1/8. 552B MoE, 16B activated during decode.
- Novelty: High. Frontier-scale deployment of CSA+DSA at 1.6T (V4-Pro) and the FP4 global-KV format at 552B (V4.1-Flash) are the strongest architectural KV compression moves in the window.
- Impact: High and immediate. Together AI and vLLM ship V4-Pro serving paths; the FP4 KV format is the number every open-model KV plan will be compared against for the next cycle.
- Runtime evaluation: Yes — tech-report throughput and memory numbers, Together AI production ranking on Artificial Analysis, vLLM blog TTFT curves.

### 17. Moonshot Kimi K3 — Kimi Delta Attention hybrid at frontier scale ([Kimi Linear paper, arXiv:2510.26692](https://arxiv.org/abs/2510.26692))

- References: [Kimi Linear paper (arXiv:2510.26692)](https://arxiv.org/abs/2510.26692) · [MoonshotAI/Kimi-Linear](https://github.com/MoonshotAI/Kimi-Linear) · [vLLM Blog — Kimi K3 optimizations (Sept 13, 2026)](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization).
- Summary: **K3** is 2.8T-param, 104B active MoE, 1M context; 93 layers stack **69 Kimi-Delta-Attention (KDA)** linear-attention layers to **24 Gated MLA** full-attention layers (~3:1 interleave). **KDA replaces per-token KV with a fixed-size matrix state + a short conv state**. MLA layers use **NoPE** because KDA layers carry position via recurrent decay. Reports **up to 75% KV cache reduction** and **6.3× decoding throughput at 1M tokens** (1.84 ms vs. 11.48 ms per token vs. full attention).
- Novelty: High. First **frontier-scale deployment of a linear-attention hybrid**; the 3:1 KDA:MLA ratio and NoPE-on-MLA are the two headline design decisions.
- Impact: High. Combined with Qwen3.8-Flash-Next (entry #18), the 3:1 linear:full pattern is the strongest architectural convergence signal in the window.
- Runtime evaluation: Yes — throughput and TTFT curves in the paper and in the vLLM optimization post (entry #8).

### 18. Alibaba Qwen3.8-Flash-Next — Gated DeltaNet + Qwen Sparse Attention (Qwen4 preview) ([MarkTechPost, Aug 26, 2026](https://www.marktechpost.com/2026/08/26/alibabas-qwen-team-releases-qwen3-8-flash-next-a-125b-multimodal-moe-with-6b-active-parameters-previewing-the-qwen4-architecture/))

- References: [MarkTechPost — Qwen3.8-Flash-Next release (Aug 26, 2026)](https://www.marktechpost.com/2026/08/26/alibabas-qwen-team-releases-qwen3-8-flash-next-a-125b-multimodal-moe-with-6b-active-parameters-previewing-the-qwen4-architecture/) · [LMSys — Qwen Flash Next blog (Aug 26, 2026)](https://www.lmsys.org/blog/2026-08-26-qwen-flash-next/).
- Summary: 125–176B MoE with **6B active parameters**, arranged as **12×(3 GDN → 1 QSA)** across 48 layers. **Qwen Sparse Attention** selects at **micro-block granularity (2048 tokens / 512 blocks)** via a lightweight indexer — a departure from DeepSeek DSA's per-token routing. Reports **QSA average benchmark 76.8 vs. 75.9 full attention** (no accuracy loss). Explicit Qwen4-architecture preview.
- Novelty: High. Block-level sparse indexing is architecturally distinct from DeepSeek DSA, and the 3:1 linear:sparse pattern converges with Kimi K3.
- Impact: High — the Alibaba side of the "hybrid attention is the frontier default" thesis.
- Runtime evaluation: Partial — benchmark accuracy in-place; end-to-end throughput/TTFT on realistic serving stacks pending.

### 19. Zhipu GLM-5.2 / 5.3 — DSA + IndexShare ([Labellerr coverage, June 17](https://www.labellerr.com/blog/glm-5-2-open-weight-ai-model/))

- References: [Labellerr — GLM-5.2 open-weight AI model (June 17, 2026)](https://www.labellerr.com/blog/glm-5-2-open-weight-ai-model/) · [Dev.to — GLM-5.3 open-weight (Aug 14, 2026)](https://dev.to/jamilxt/glm-53-zhipus-open-weight-model-excels-at-coding-and-cyber-1m86).
- Summary: 744B model built on **DeepSeek Sparse Attention** + a "**IndexShare**" optimization that runs the sparse-attention indexer **once every four transformer layers** rather than every layer. Reports **2.9× per-token FLOPs reduction at 1M tokens via IndexShare** and **5× longer input than GLM-5.1**.
- Novelty: Medium — clever engineering optimization on top of DSA rather than a new mechanism; still, "run the router less often" is the cleanest sparse-attention amortization published in the window.
- Impact: Medium-high for anyone considering a DSA-derived attention path at long context; IndexShare is the reference for how far layer-level index-sharing can be pushed.
- Runtime evaluation: Partial — FLOPs and context-length numbers cited; throughput/TTFT curves pending independent measurement.

### 20. Prefill-as-a-Service — Cross-datacenter KV transfer over commodity Ethernet ([arXiv:2604.15039](https://arxiv.org/abs/2604.15039))

- Reference: [Prefill-as-a-Service (arXiv:2604.15039)](https://arxiv.org/abs/2604.15039). Kimi/Moonshot authorship; MLSys traction in the window.
- Summary: Offloads long-context prefill to **compute-dense remote clusters**, ships compressed KV over commodity Ethernet to decode clusters, and drives placement with bandwidth-aware scheduling + cache-aware request routing. Feasible only because hybrid attention shrinks KV enough that inter-cluster transfer beats re-prefill. On a 1T-param internal hybrid model reports **+54% throughput, −64% P90 TTFT vs. homogeneous baseline** and **~15% throughput gain at equal cost**.
- Novelty: High. First serious cross-datacenter KV serving architecture — the natural successor to intra-cluster P/D disaggregation.
- Impact: Potentially very high if the numbers hold at more than one deployment. If cross-DC KV becomes tractable, GPU capacity planning stops being cluster-local.
- Runtime evaluation: Yes — throughput, P90 TTFT, cost.

---

## B. Academic / idea-forward work

### 21. CacheScout — Agent-execution-aware KV cache management ([arXiv:2608.14624](https://arxiv.org/abs/2608.14624))

- Reference: [CacheScout — Learning Agent Execution for KV-Cache Management in Agentic Serving (arXiv:2608.14624)](https://arxiv.org/abs/2608.14624).
- Summary: KV-cache runtime whose eviction/reuse decisions are driven by **agent-execution semantics (tool-call graph, control flow)** rather than recency. Reports **+10–18 percentage-point cache-hit rate improvement** and **18–45% mean-TTFT reduction** on multi-agent workloads.
- Novelty: High. Reframes KV reuse around **agent DAGs**, not tokens or prefixes — the right primitive for agentic serving now that agent traces are the dominant workload.
- Impact: High if the tool-graph abstraction can be extracted from real agent frameworks (LangGraph, OpenAI Assistants, Anthropic MCP). CacheScout is the research-side counterpart to vLLM's Session-Aware Agentic Routing (prior report).
- Runtime evaluation: Yes — hit rate and TTFT on real multi-agent workloads.

### 22. SmartGen — Selective KV cache transfer for disaggregated inference ([arXiv:2607.28150](https://arxiv.org/abs/2607.28150))

- Reference: [SmartGen — Seamless Disaggregated LLM Inference with Selective KV Cache Transfer (arXiv:2607.28150)](https://arxiv.org/abs/2607.28150).
- Summary: Three-path KV transfer engine — **profile-based proactive, on-demand parallel, and speculative** — ships only "essential" KV entries between prefill and decode nodes, exploiting dynamic KV sparsity and DMA scatter on the RDMA NIC. Reports **up to 4.3× lower time-to-second-token vs. full KV transfer**.
- Novelty: Medium-high. First disaggregation-path scheme to explicitly co-design with the NIC's scatter capability rather than treating the network as a bulk transfer.
- Impact: High for PD-disaggregated serving; the NIC-scatter angle is directly implementable in NIXL.
- Runtime evaluation: Yes — TTST speedup and sparsity utilization.

### 23. FlashMemory-DeepSeek-V4 — Lookahead sparse attention with a trainable retriever ([arXiv:2606.09079](https://arxiv.org/abs/2606.09079))

- Reference: [FlashMemory-DeepSeek-V4 (arXiv:2606.09079)](https://arxiv.org/abs/2606.09079). Tencent.
- Summary: Adds a **Neural Memory Indexer** on top of V4 that predicts future query-critical KV chunks; only those are kept resident on GPU. **Decoupled dual-encoder training** of the indexer avoids loading the backbone. Reports physical KV footprint down to **13.5% of full-context baseline**, **+0.6% average accuracy on LongBench-v2 / LongMemEval / RULER**, and **>90% KV-overhead reduction at 500K context**.
- Novelty: High. Trainable *lookahead* KV retriever grafted onto a frontier model — the retriever is a first-class training artifact, not a heuristic scoring function.
- Impact: Medium-high if the indexer generalizes across similar MLA/CSA architectures. Directly complementary to Random Attention / OasisKV.
- Runtime evaluation: Yes — memory footprint and accuracy on long-context suites.

### 24. HBF Sucks? — Full-stack characterization of high-bandwidth flash for KV-centric serving ([arXiv:2608.11668](https://arxiv.org/pdf/2608.11668))

- Reference: [HBF Sucks? A Full-Stack Characterization of High-Bandwidth Flash for KV-Centric LLM Serving (arXiv:2608.11668)](https://arxiv.org/pdf/2608.11668).
- Summary: Full-stack characterization of **high-bandwidth flash (HBF)** as a KV tier: where the bandwidth headline is real, where it collapses under realistic access patterns, and when HBF actually helps vs. when it is misleading marketing. The rare "no vs. yes" per-workload map for a new storage class.
- Novelty: High for the storage-systems community — this is the reference paper anyone considering an HBF-backed KV tier will cite.
- Impact: High as a triangulation on the vendor claims (WEKA/VAST/MinIO/Pure) elsewhere in this report — the paper is what an operator uses to check whether the vendor's spec-sheet bandwidth survives the workload.
- Runtime evaluation: Yes (characterization). No single hero number by design; the map is the contribution.

### 25. Cross-datacenter and topology-aware KV cluster ([PDD, arXiv:2609.13161](https://arxiv.org/html/2609.13161); [Topology-Aware DM, arXiv:2607.28633](https://arxiv.org/html/2607.28633v1); [NetKV, arXiv:2606.03910](https://arxiv.org/pdf/2606.03910))

- References: [PDD — Cross-Datacenter Prefill-Decode Disaggregation (arXiv:2609.13161)](https://arxiv.org/html/2609.13161) · [Topology-Aware Data Movement for Disaggregated GPU Inference (arXiv:2607.28633)](https://arxiv.org/html/2607.28633v1) · [NetKV — Network-Aware Decode Instance Selection (arXiv:2606.03910)](https://arxiv.org/pdf/2606.03910).
- Summary: A three-paper cluster on the "KV is a distributed object" thesis. **PDD** introduces a three-tier P/RLD/MD architecture with a **Relay-Decode instance** masking wide-area KV-transfer latency between geographically separated clusters. **Topology-Aware DM** routes KV over multi-GPU/NIC topologies, citing 2.6 GB/req and hundreds of GB/s aggregate for 70B models. **NetKV** picks decode instances based on **network cost of shipping their KV**. All three published within a 3-month arc on the same theme.
- Novelty: PDD is High (first serious wide-area PD-disaggregation); Topology-Aware DM and NetKV are Medium-high. Together they define the design space for cross-node KV movement.
- Impact: High as an architectural direction. Pair with entry #20 (PrfaaS) as the production-side complement; the two together map the cross-DC KV problem end-to-end.
- Runtime evaluation: Yes across all three — TTFT and throughput on realistic multi-node/cross-DC configurations.

### 26. LaCache — Provably-defended semantic cache for LLM serving ([arXiv:2608.01718](https://arxiv.org/abs/2608.01718))

- Reference: [LaCache — Robust Semantic Caching for LLM Serving (arXiv:2608.01718)](https://arxiv.org/abs/2608.01718).
- Summary: Semantic cache that **additionally verifies the first-k speculatively decoded tokens on a hit**, with a **formal resilience proof against cache-collision (poisoning) attacks**. Runtime measured on throughput + attack-workload comparisons.
- Novelty: High. First provable semantic-cache defense — pairs directly with the security cluster below.
- Impact: Medium-high for public/multi-tenant semantic caches (Redis LangCache, Fastly AI Accelerator), where poisoning is the deployment blocker.
- Runtime evaluation: Yes — throughput and attack-workload numbers.

### 27. Position: "An Internet for the KV Cache" ([arXiv:2608.01526](https://arxiv.org/pdf/2608.01526))

- Reference: [An Internet for the KV Cache — Rethinking Classical Infrastructure Boundaries in the LLM Inference Age (arXiv:2608.01526)](https://arxiv.org/pdf/2608.01526).
- Summary: Position paper proposing that KV cache should be treated as **first-class internet-routable state**; sketches naming, routing, and consistency primitives (KV addresses, KV routers, KV DNS analogs).
- Novelty: High (agenda-setting). The formalization of ideas that vendors (LMCache/Tensormesh, MinIO, WEKA) have been building toward without a common abstraction.
- Impact: Potentially high as a research direction if adopted by NIXL/Dynamo. The nearest historical analog would be CDN edge-caching becoming a first-class network primitive.
- Runtime evaluation: No — position paper.

### 28. Security cluster — KV cache side channels and multi-tenant leakage ([arXiv:2608.09225](https://arxiv.org/abs/2608.09225))

- References: [Governing the KV Cache — Preventing Timing Side-Channel Leakage in Multi-Tenant LLM Inference (arXiv:2608.09225)](https://arxiv.org/abs/2608.09225) · [Characterizing Contention-Induced Reliability Collapse in KV-Cache Timing Side Channels (arXiv:2609.06853)](https://arxiv.org/abs/2609.06853) · [KeyPooling — Measuring Where LLM API Relay Paths Collapse Prompt Cache Isolation (arXiv:2608.17485)](https://arxiv.org/abs/2608.17485) · [Agent-Assisted Side-Channel Attacks on Non-Prefix KV Cache in RAG (arXiv:2606.21842)](https://arxiv.org/abs/2606.21842).
- Summary: Four in-window papers open **KV cache side channels as a systems-security sub-topic**: timing side-channel leakage across tenants, contention-induced reliability collapse, prompt-cache isolation breakdown at API relay layers, and agent-assisted side-channel attacks on non-prefix KV in RAG.
- Novelty: High as a category — the field had not treated multi-tenant prompt caches as a leakage surface until this window.
- Impact: High for anyone running a multi-tenant KV tier (all the storage-vendor entries above); the KeyPooling result is particularly concerning for API-relay deployments (routers, gateways, aggregators).
- Runtime evaluation: Yes — leakage measurement and throughput on adversarial workloads. Pair with LaCache (entry #26) as the defensive side.

### 29. HyMCache and SAC — CXL-based KV tiers ([HyMCache, arXiv:2607.18141](https://arxiv.org/html/2607.18141v1); [SAC, arXiv:2606.19746](https://arxiv.org/abs/2606.19746))

- References: [HyMCache — KV Cache Framework for Multi-Turn LLM Serving with CXL-Hybrid Memory (arXiv:2607.18141)](https://arxiv.org/html/2607.18141v1) · [SAC — Disaggregated KV Cache System for Sparse Attention LLMs with CXL (arXiv:2606.19746)](https://arxiv.org/abs/2606.19746).
- Summary: **HyMCache** combines request-level prefix prefetching with opportunistic write buffering to keep latency-critical reads in device DRAM while backing bulk KV to CXL/SSD — DRAM-scale efficiency at SSD-level cost. **SAC** designs a CXL-native disaggregated pool tuned for **sparse-attention LLMs**, avoiding RDMA-pool synchronization overhead.
- Novelty: Medium-high. Both are among the first CXL-native KV tier designs to reach arXiv; SAC's sparse-attention tuning is the more architecturally specific contribution.
- Impact: Medium if CXL adoption in inference nodes accelerates (BlueField-4 + Grace/CX9 pathways make this more plausible). These are the research counterparts to the vendor "G3.5" tier stories.
- Runtime evaluation: Yes for both — HBM/DRAM/CXL/SSD placement effects on TTFT and cost.

### 30. NSDI/SIGCOMM/MLSys/EuroSys/SOSP 2026 in-window cache items — DroidSpeak, Moebius, Lyapunov-Guided KV control, and the SIGCOMM LLM-Serving session

- References: [USENIX NSDI '26 Spring accepted papers (DroidSpeak)](https://www.usenix.org/conference/nsdi26/spring-accepted-papers) · [SIGCOMM 2026 accepted papers — LLM Inference & Serving session](https://conferences.sigcomm.org/sigcomm/2026/accepted/) · [EuroSys 2026 program (Lyapunov-Guided KV Cache Control)](https://2026.eurosys.org/papers.html) · [SOSP 2026 accepted list (Moebius)](https://sigops.org/s/conferences/sosp/2026/accepted.html) · [Modular — Three Trends from MLSys 2026](https://www.modular.com/blog/three-trends-from-mlsys-2026).
- Summary: Four venues landed in the window with dedicated KV/cache content. **NSDI '26 Spring**: **DroidSpeak** (KV reuse across nodes running different but architecturally identical LLMs; ~4× throughput, ~3.1× faster prefill with negligible quality loss) is the flagship cache-relevant accept. **SIGCOMM 2026**: 110 papers, a dedicated **LLM Inference & Serving** session, KV-transfer/collectives dominate the AI track. **EuroSys 2026**: **Lyapunov-Guided KV Cache Control for Multi-Tenant Edge LLM Servicing** is the in-scope accept, plus an EuroMLSys entry on video-frame sampling for multimodal LLM inference ("Dealing with the Elephant in the KV Cache"). **SOSP 2026** (October, accepted list posted in-window): **Moebius** (EP/TP as byte-identical layouts of one KV-cache-and-weights copy, reshared with fused GPU-to-GPU kernels) is the flagship KV-adjacent accept.
- Novelty: High collectively. DroidSpeak is the clearest single new mechanism (cross-model KV reuse); Moebius' byte-identical EP/TP layout is a fresh systems angle on parallelism.
- Impact: High. The SIGCOMM dedicated session in particular signals that the networking community now treats KV transfer as a mainline topic.
- Runtime evaluation: Yes — DroidSpeak throughput/prefill numbers, Moebius layout-reshare kernels, Lyapunov-Guided control experiments.

---

## Additional context (noted this period, not selected as top entries)

- **More in-window arXiv KV-cache work:**
  - [QEvict (arXiv:2608.05326)](https://arxiv.org/abs/2608.05326) — three-tier recoverable KV quantization/eviction (full precision / recoverable INT2 / evicted) for attention-drift-robust long-context decoding.
  - [OasisKV (arXiv:2608.08097)](https://arxiv.org/abs/2608.08097) — lookahead sparse prefetching for in-decode KV beyond HBM; **1.69× vLLM throughput on reasoning, 2.1× on multi-GPU long-context, accuracy within 0.7 pts at 2,048-token KV budget**.
  - [Random Attention (arXiv:2609.03430)](https://arxiv.org/abs/2609.03430) — matches strongest priors while giving **32–43% higher vLLM throughput** for eviction on reasoning.
  - [Minima-KV (arXiv:2608.23834)](https://arxiv.org/abs/2608.23834) — retention-preserving KV compression with mixed-format PagedAttention.
  - [Grouped Value Attention (arXiv:2609.13285)](https://arxiv.org/abs/2609.13285) — stores grouped values, reconstructs keys via learned linear map.
  - [KVShareArena (arXiv:2609.10266)](https://arxiv.org/abs/2609.10266) — cross-context / cross-checkpoint KV-reuse benchmark.
  - [Placement policies GPU/CPU/SSD for long-lived sessions (arXiv:2609.16215)](https://arxiv.org/abs/2609.16215v1) — empirical placement study across HBM/DRAM/NVMe.
  - [The KV Cache Working Set (arXiv:2609.27746)](https://arxiv.org/abs/2609.27746) — sizing/planning framework treating KV as OS working set.
  - [Fine-Tuning a KV-Cache Concatenation-Aware Model or Recomputing? Why Not Both? (arXiv:2609.09768)](https://arxiv.org/abs/2609.09768) — hybrid reuse+recompute for imperfect prefix matches.
  - [Physically Partitioned KVCache Format for CPU-GPU Load Balancing in MoE (arXiv:2609.14507)](https://arxiv.org/abs/2609.14507) — dual layouts so spilled MoE KV can transfer to GPU or attend in place on CPU.
  - [UNISON (arXiv:2609.09643)](https://arxiv.org/abs/2609.09643) — near-memory scheduler for session KV residency for LLM agents.
  - [GroupKV — Hierarchical KV Management for Long-Context Diffusion LLM Inference (arXiv:2609.17573)](https://arxiv.org/abs/2609.17573).
  - [Leyline — KV Cache Directives for Agentic Inference (arXiv:2606.01065)](https://arxiv.org/pdf/2606.01065) — programmer-facing directive language (pin/share/expire/scope) for agent-authored KV lifetimes.
  - [PEEK — Predictive Queue-Informed KV Cache Management (arXiv:2607.02525)](https://arxiv.org/pdf/2607.02525).
  - [KVCache Cache in the Wild (arXiv:2506.02634, v5 in-window update)](https://arxiv.org/html/2506.02634v5) — production characterization at a large cloud provider (USENIX ATC '25, updated in window).
  - [A Year in LLM Serving (arXiv:2608.13573)](https://arxiv.org/pdf/2608.13573) — longitudinal production study.
  - [Benchmarking KV-Cache Optimizations across Task Quality and System Performance (arXiv:2607.05399)](https://arxiv.org/html/2607.05399v1).
  - [From Tensor Buffer to Distributed Memory Hierarchy — Survey (arXiv:2607.02574)](https://arxiv.org/html/2607.02574v1) — five archetypes (local-paged, disaggregated-pipeline, shared-store, memory-pool, hybrid-tier).
  - [HERALD — CPU-GPU Cooperative KV Retrieval for Block-Diffusion LLM Serving (arXiv:2606.21633)](https://arxiv.org/pdf/2606.21633).
  - [Move the Query, Not the Cache (arXiv:2606.01502)](https://arxiv.org/abs/2606.01502).
  - [Tutti — SSD-backed KV cache practical for long-context (arXiv:2605.03375 v2 in-window)](https://arxiv.org/html/2605.03375).
  - [Adaptive Context Parallelism for Production LLM Serving (arXiv:2609.04774)](https://arxiv.org/abs/2609.04774) — Meta-adjacent.
  - [Cachewise (arXiv:2606.16824)](https://arxiv.org/abs/2606.16824), [SwiftCache (arXiv:2606.16135)](https://arxiv.org/abs/2606.16135), [QCFuse (arXiv:2606.05875)](https://arxiv.org/abs/2606.05875), [FinCacheServe (arXiv:2607.26076)](https://arxiv.org/abs/2607.26076), [Fractal KV-Cache Archives (arXiv:2607.07144)](https://arxiv.org/abs/2607.07144), [PatchKV (arXiv:2609.26219)](https://arxiv.org/abs/2609.26219), [KVDiagnosis (arXiv:2608.09412)](https://arxiv.org/abs/2608.09412) — cluster of RAG/agent-specific reuse and diagnostic work.
  - [RedKnot-MLA (arXiv:2609.07008)](https://arxiv.org/abs/2609.07008) — Rednote/Xiaohongshu; head-aware KV reuse for MLA on DeepSeek-V4.
- **Frontier-lab / model-release context:** Apple 3rd-gen foundation models (interleaved local/global attention, 3 SWA-4096 + 1 global NoPE, KV-cache sharing, 8-bit KV, PT-MoE server model); xAI Grok 5 in training as of Sept 2026, Grok 4.7 shipped mid-window with no cache-specific disclosures; Meta Llama 5 ("Avocado") unreleased in window; Microsoft TurboAttention referenced widely (paper predates window).
- **More inference-stack vendor activity:** [Tensormesh Series A + Inference GA (May 27 anchor)](https://www.tensormesh.ai/blog-posts/tensormesh-raises-20m-launches-inference-platform); [LMCache "A New Chapter" (June 2 anchor)](https://blog.lmcache.ai/en/2026/06/02/a-new-chapter-for-lmcache-and-the-kv-cache-community/); [Anyscale — Token-Load-Aware Routing (Aug 2026)](https://www.anyscale.com/blog/llm-kv-token-aware-routing); [CoreWeave AI inference platform Sept 17 rollout](https://www.coreweave.com); [Databricks prompt caching for OSS models](https://www.databricks.com/blog/accelerating-llm-inference-prompt-caching-open-source-models-databricks) (May anchor, in-window follow-through); [Fastly AI Runtime Control / AI Firewall (Sept 2026)](https://www.fastly.com); [vLLM AgentX (Sept 8)](https://vllm.ai/blog/2026-09-08-vllm-agentx); [SGLang HiCache production PRs Sept 15–18](https://github.com/sgl-project/sglang/pulls) (page-unified load-back JIT kernel, MHA staging preallocation).
- **Storage-system caching, non-LLM adjacent:** [ElastiCache for Valkey durability tier (InfoQ, June 2026)](https://www.infoq.com/news/2026/06/elasticache-valkey-durability/); Valkey 9.0.6 (Sept 1), 9.1.2, 9.2 RC (Sept 16) — point releases; Memcached 1.6.45 (July 10) — no inference-specific behavior; Ceph vLLM+LMCache post remains the 2025 reference; Microsoft Garnet VLDB '26 acceptance but no in-window inference release.
- **Hacker News threads worth logging:** [(KV) Cache Rules Everything Around Me (HN 49632252, Sept 9)](https://news.ycombinator.com/item?id=49632252) linking [completeskeptic.com — cache-tax framing on Nvidia Open-SWE-Traces](https://completeskeptic.com); [Speculative KV coding (HN 48400151, June 10)](https://news.ycombinator.com/item?id=48400151) — predictor-plus-delta lossless ~4× KV compression; [Can I Buy Your KV Cache? (HN 48508949, June 13)](https://news.ycombinator.com/item?id=48508949); [Inside vLLM: Anatomy of a High-Throughput LLM Inference System — August re-surface](https://news.ycombinator.com/); the "(KV) Cache Rules Everything Around Me" post is the clearest new signal.
- **Curated trackers:** [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) added a Systems Tools/Simulators/Benchmarking section (Vidur, BurstGPT, agent-serving-sim, Fathom); [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression) added RestoreKV and pending SPECTRA; [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management) added AVP (Agent Vector Protocol) for cross-model KV serialization.
- **Explicit negatives this period:** Together AI, Fireworks — no in-window headline KV/prefix-cache blog post confirmed; existing product docs still cover prompt caching but no new mechanism disclosure. Ceph, RocksDB — quiet on inference-facing caching. OpenAI GPT-6 caching disclosures are entry-level (30-min TTL, breakpoints, reasoning-effort-change-without-cache-loss) rather than architectural. USENIX ATC '26 program not comprehensively surfaced in-window for KV-specific accepts.

---

## Cross-cutting observations (this period)

- **Hybrid attention is the frontier default.** DeepSeek V4-Pro (CSA+DSA+HCA), DeepSeek V4.1-Flash (CSA2+FP4 KV), Kimi K3 (KDA + Gated MLA at 3:1), Qwen3.8-Flash-Next (GDN + QSA at 3:1), and Zhipu GLM-5.2/5.3 (DSA + IndexShare) all shipped in window. The **3:1 linear/sparse : full pattern** in Kimi K3 and Qwen3.8-Flash-Next is the strongest architectural convergence signal of the year. MLA is being *retrofitted* rather than replaced — RedKnot-MLA, IndexShare, and Kimi's Gated MLA all show the layer is now specialized rather than uniform.
- **KV cache is a first-class disaggregated resource.** Cross-datacenter (PrfaaS, PDD), cross-node (NetKV, Topology-Aware DM, SmartGen, DroidSpeak), tiered-storage (WEKA, VAST, Pure KVA, MinIO AIStor Memory, AWS Curvine, GCP Managed Lustre), and DPU-native (BlueField-4 ICMS). The **"G3.5" / CMX tier** the prior report identified is now a fully populated NVIDIA-orchestrated product category: **NIXL is the transport, Dynamo is the router, and four storage vendors (WEKA/VAST/Pure/MinIO) are the substrate**, with two hyperscaler storage teams (AWS/GCP) shipping their own equivalents. This is the fastest infrastructure category buildout of the year.
- **Sub-4-bit KV quantization is production-viable.** TurboQuant (3-bit, calibration-free, ~8× attention speedup) and DeepSeek V4.1-Flash (FP4 global KV, 890 B/token) both landed in window. Combined with the VeriCache-style "lossless verification wrapper" pattern from the prior report, aggressive KV compression is no longer gated on accuracy debates.
- **Cache-preserving context management became an API abstraction.** Anthropic Context Editing + Memory Tool (+29%/+39% task quality) and OpenAI GPT-5.6 automatic prompt-cache routing + 24-hour extended cache both shipped in the same quarter. Every previous provider forced the developer to choose between edits (cache-invalidating) and hits. That is now a solved problem at both major frontier APIs — a large silent win for agentic serving economics.
- **KV cache side channels arrived as a security sub-topic.** Four in-window arXiv papers (Governing the KV Cache, KeyPooling, Agent-Assisted RAG side channels, contention-induced reliability collapse) mark the emergence of multi-tenant KV leakage as a mainline systems-security concern. LaCache is the first provably-defended semantic cache. This will get worse before it gets better as the vendor KV tiers above scale into multi-tenant production.
- **Agentic serving has its own KV sub-discipline now.** CacheScout (agent-DAG-driven eviction), Leyline (agent-facing KV directives), Cachewise (coding-agent characterization), PatchKV (context-edit reconstruction), UNISON (near-memory session residency), Modal Quail (query-planner-driven KV residency), and vLLM AgentX + Session-Aware Agentic Routing collectively move agent-shaped workloads out of "prefix caching" and into a distinct design space where reuse is driven by tool-call graphs and control flow. The "(KV) Cache Rules Everything Around Me" HN post is the operator-side framing of the same shift: on agent traces, cache reads dominate the bill, and treating them as noise below the output-token line is now the wrong mental model.
- **DRAM economics are reshaping the caching stack.** The 2026 DRAM contract-price spike drives the CacheLib revival + FDP direction, MinIO/WEKA/VAST's NVMe-tiered KV push, and the AWS Curvine/GCP Lustre write-ups. Storage-system caching (the non-LLM half of this report's scope) is being pulled directly into the LLM caching story: they are now the same architectural problem, phrased two ways.

## References

- [AWS ML Blog — Tiered KV cache for large LLMs on Amazon SageMaker HyperPod with Curvine (Aug 12, 2026)](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/) · [AWS Storage Blog — Accelerate inference with KV cache tiering on AWS](https://aws.amazon.com/blogs/storage/accelerate-inference-with-kv-cache-tiering-on-aws/) · [Amazon SageMaker Inference 2026 YTD launches in review](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-inference-2026-year-to-date-launches-in-review/)
- [Google Cloud Blog — Scaling LLM Inference: Multi-Node KV Cache Offloading with GKE & Managed Lustre (July 1, 2026)](https://cloud.google.com/blog/topics/developers-practitioners/scaling-llm-inference-multi-node-kv-cache-offloading-with-gke-managed-lustre)
- [WEKA — 10× higher inference throughput with NeuralMesh on OCI (June 9)](https://www.hpcwire.com/aiwire/2026/06/09/weka-reports-10x-higher-ai-inference-throughput-with-neuralmesh-on-oci/) · [WEKA NeuralMesh 6 + WEKApod (July 22)](https://www.hpcwire.com/2026/07/22/weka-launches-neuralmesh-6-and-wekapod-as-ai-inference-pushes-infrastructure-limits/) · [Nebius × WEKA Shared KV Cache Benchmark on HGX B300](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300)
- [Pure KVA 1.0 GA (July 2026)](https://blog.everpuredata.com/perspectives/pure-kva-1-solution/) · [Building a GPU-Native Data Path for Pure KVA](https://blog.everpuredata.com/purely-technical/building-a-gpu-native-data-path-for-pure-kva/) · [20× Faster Inference: First KV Cache for S3 and NFS](https://blog.purestorage.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/)
- [VAST Data — Context Memory for Agentic AI on BlueField-4](https://www.vastdata.com/press-releases/vast-data-brings-context-memory-to-agentic-ai-bluefield-4) · [NVIDIA Dynamo × VAST](https://www.vastdata.com/blog/nvidia-dynamo-vast-scalable-optimized-inference)
- [MinIO AIStor Memory launch (July 29, 2026)](https://www.min.io/press/minio-launches-aistor-memory-the-enterprise-memory-foundation-for-agentic-ai) · [MinIO MemKV anchor (May 12)](https://www.min.io/blog/introducing-minio-memkv)
- [Redis LangCache](https://redis.io/langcache/) · [Redis Iris context engine docs](https://redis.io/docs/latest/develop/ai/context-engine/) · [MarkTechPost — Meet Redis LangCache (Sept 10)](https://www.marktechpost.com/2026/09/10/meet-redis-langcache/)
- [vLLM — Decode Context Parallelism (Aug 7)](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) · [Kimi K3 Optimizations (Sept 13)](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization) · [vLLM × AgentX (Sept 8)](https://vllm.ai/blog/2026-09-08-vllm-agentx) · [vLLM v0.23.0](https://github.com/vllm-project/vllm/releases/tag/v0.23.0)
- [NVIDIA Dynamo Snapshot (June 11)](https://developer.nvidia.com/blog/nvidia-dynamo-snapshot-fast-startup-for-inference-workloads-on-kubernetes/) · [Dynamo v1.2.0](https://docs.nvidia.com/dynamo/reference/releases/v1-2-0) · [Spheron NVIDIA ICMS guide](https://www.spheron.network/blog/nvidia-icmsp-kv-cache-nvme-inference-guide/)
- [Modal — Quail (billion tokens per minute on one GPU)](https://modal.com/blog/quail-billion-tpm)
- [OpenAI — Better Prompt Caching for GPT-6 (July 9)](https://openai.com/index/better-prompt-caching-for-gpt-6/) · [OpenAI Prompt Caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) · [Digital Applied — OpenAI + Anthropic caching changes Sept 22–24 2026](https://www.digitalapplied.com/blog/prompt-caching-changes-openai-anthropic-september-2026)
- [Anthropic — Claude Sonnet 5 (June 30)](https://www.anthropic.com/news/claude-sonnet-5) · [Anthropic — Context Management (Sept 29)](https://claude.com/blog/context-management)
- [Google Research — TurboQuant](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/)
- [Red Hat Developer — Optimizing distributed AI inference (June 24)](https://developers.redhat.com/articles/2026/06/24/optimizing-distributed-ai-inference-advanced-deployment-patterns) · [Intelligent inference scheduling with llm-d (June 11)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai) · [llm-d v0.9 blog](https://llm-d.ai/blog) · [KServe × llm-d](https://kserve.github.io/website/blog/cloud-native-ai-inference-kserve-llm-d)
- [Phoronix — CacheLib 2026.05.25 (anchor)](https://www.phoronix.com/news/CacheLib-2026.05.25) · [CacheLib releases](https://github.com/facebook/CacheLib/releases) · [CacheLib blog](https://cachelib.org/blog/)
- [DeepSeek V4.1-Flash tech report (arXiv:2609.19969)](https://arxiv.org/abs/2609.19969) · [DeepSeek V4 (arXiv:2606.19348)](https://arxiv.org/abs/2606.19348) · [vLLM Serving DeepSeek V4 (April 24 anchor)](https://vllm.ai/blog/2026-04-24-deepseek-v4) · [Together AI — Serving DeepSeek V4 on B200](https://www.together.ai/blog/serving-deepseek-v4-why-million-token-context-is-an-inference-systems-problem)
- [Kimi Linear paper (arXiv:2510.26692)](https://arxiv.org/abs/2510.26692) · [MoonshotAI/Kimi-Linear](https://github.com/MoonshotAI/Kimi-Linear)
- [MarkTechPost — Qwen3.8-Flash-Next (Aug 26)](https://www.marktechpost.com/2026/08/26/alibabas-qwen-team-releases-qwen3-8-flash-next-a-125b-multimodal-moe-with-6b-active-parameters-previewing-the-qwen4-architecture/) · [LMSys — Qwen Flash Next blog](https://www.lmsys.org/blog/2026-08-26-qwen-flash-next/)
- [Labellerr — GLM-5.2 (June 17)](https://www.labellerr.com/blog/glm-5-2-open-weight-ai-model/) · [Dev.to — GLM-5.3 (Aug 14)](https://dev.to/jamilxt/glm-53-zhipus-open-weight-model-excels-at-coding-and-cyber-1m86)
- [Prefill-as-a-Service (arXiv:2604.15039)](https://arxiv.org/abs/2604.15039)
- [CacheScout (arXiv:2608.14624)](https://arxiv.org/abs/2608.14624) · [SmartGen (arXiv:2607.28150)](https://arxiv.org/abs/2607.28150) · [FlashMemory-DeepSeek-V4 (arXiv:2606.09079)](https://arxiv.org/abs/2606.09079) · [HBF Sucks? (arXiv:2608.11668)](https://arxiv.org/pdf/2608.11668) · [PDD (arXiv:2609.13161)](https://arxiv.org/html/2609.13161) · [Topology-Aware DM (arXiv:2607.28633)](https://arxiv.org/html/2607.28633v1) · [NetKV (arXiv:2606.03910)](https://arxiv.org/pdf/2606.03910) · [LaCache (arXiv:2608.01718)](https://arxiv.org/abs/2608.01718) · [An Internet for the KV Cache (arXiv:2608.01526)](https://arxiv.org/pdf/2608.01526) · [HyMCache (arXiv:2607.18141)](https://arxiv.org/html/2607.18141v1) · [SAC (arXiv:2606.19746)](https://arxiv.org/abs/2606.19746)
- Security cluster: [Governing the KV Cache (arXiv:2608.09225)](https://arxiv.org/abs/2608.09225) · [Contention-Induced Reliability Collapse (arXiv:2609.06853)](https://arxiv.org/abs/2609.06853) · [KeyPooling (arXiv:2608.17485)](https://arxiv.org/abs/2608.17485) · [Agent-Assisted Side-Channel on RAG (arXiv:2606.21842)](https://arxiv.org/abs/2606.21842)
- Venues in window: [NSDI '26 Spring accepted papers (DroidSpeak)](https://www.usenix.org/conference/nsdi26/spring-accepted-papers) · [SIGCOMM 2026 accepted papers](https://conferences.sigcomm.org/sigcomm/2026/accepted/) · [EuroSys 2026 program](https://2026.eurosys.org/papers.html) · [SOSP 2026 accepted (Moebius)](https://sigops.org/s/conferences/sosp/2026/accepted.html) · [Modular — Three Trends from MLSys 2026](https://www.modular.com/blog/three-trends-from-mlsys-2026) · [HotStorage 2026 accepted list](https://www.hotstorage.org/2026/accepted.html)
- Additional arXiv: [QEvict (2608.05326)](https://arxiv.org/abs/2608.05326) · [OasisKV (2608.08097)](https://arxiv.org/abs/2608.08097) · [Random Attention (2609.03430)](https://arxiv.org/abs/2609.03430) · [Minima-KV (2608.23834)](https://arxiv.org/abs/2608.23834) · [Grouped Value Attention (2609.13285)](https://arxiv.org/abs/2609.13285) · [KVShareArena (2609.10266)](https://arxiv.org/abs/2609.10266) · [Placement policies (2609.16215)](https://arxiv.org/abs/2609.16215v1) · [KV Working Set (2609.27746)](https://arxiv.org/abs/2609.27746) · [Hybrid reuse/recompute (2609.09768)](https://arxiv.org/abs/2609.09768) · [Physically Partitioned MoE KV (2609.14507)](https://arxiv.org/abs/2609.14507) · [UNISON (2609.09643)](https://arxiv.org/abs/2609.09643) · [GroupKV (2609.17573)](https://arxiv.org/abs/2609.17573) · [Leyline (2606.01065)](https://arxiv.org/pdf/2606.01065) · [PEEK (2607.02525)](https://arxiv.org/pdf/2607.02525) · [KVCache Cache in the Wild v5 (2506.02634)](https://arxiv.org/html/2506.02634v5) · [A Year in LLM Serving (2608.13573)](https://arxiv.org/pdf/2608.13573) · [KV-Cache Optimizations Benchmark (2607.05399)](https://arxiv.org/html/2607.05399v1) · [Tensor Buffer to Distributed Memory Hierarchy Survey (2607.02574)](https://arxiv.org/html/2607.02574v1) · [HERALD (2606.21633)](https://arxiv.org/pdf/2606.21633) · [Move the Query (2606.01502)](https://arxiv.org/abs/2606.01502) · [Tutti (2605.03375)](https://arxiv.org/html/2605.03375) · [Adaptive Context Parallelism (2609.04774)](https://arxiv.org/abs/2609.04774) · [Cachewise (2606.16824)](https://arxiv.org/abs/2606.16824) · [SwiftCache (2606.16135)](https://arxiv.org/abs/2606.16135) · [QCFuse (2606.05875)](https://arxiv.org/abs/2606.05875) · [FinCacheServe (2607.26076)](https://arxiv.org/abs/2607.26076) · [Fractal KV Archives (2607.07144)](https://arxiv.org/abs/2607.07144) · [PatchKV (2609.26219)](https://arxiv.org/abs/2609.26219) · [KVDiagnosis (2608.09412)](https://arxiv.org/abs/2608.09412) · [RedKnot-MLA (2609.07008)](https://arxiv.org/abs/2609.07008)
- [Tensormesh Series A (May 27 anchor)](https://www.tensormesh.ai/blog-posts/tensormesh-raises-20m-launches-inference-platform) · [LMCache "A New Chapter" (June 2 anchor)](https://blog.lmcache.ai/en/2026/06/02/a-new-chapter-for-lmcache-and-the-kv-cache-community/) · [Anyscale — Token-Load-Aware Routing](https://www.anyscale.com/blog/llm-kv-token-aware-routing) · [Databricks — Prompt caching for OSS](https://www.databricks.com/blog/accelerating-llm-inference-prompt-caching-open-source-models-databricks)
- HN and trackers: [HN 49632252 — (KV) Cache Rules Everything Around Me](https://news.ycombinator.com/item?id=49632252) · [HN 48400151 — Speculative KV coding](https://news.ycombinator.com/item?id=48400151) · [HN 48508949 — Can I Buy Your KV Cache?](https://news.ycombinator.com/item?id=48508949) · [TreeAI-Lab/Awesome-KV-Cache-Management](https://github.com/TreeAI-Lab/Awesome-KV-Cache-Management) · [October2001/Awesome-KV-Cache-Compression](https://github.com/October2001/Awesome-KV-Cache-Compression) · [jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization)
- [InfoQ — ElastiCache for Valkey durability (June 2026)](https://www.infoq.com/news/2026/06/elasticache-valkey-durability/)
