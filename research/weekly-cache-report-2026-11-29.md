# Weekly Cache Research Report — 2026-11-29

**Run type:** Catch-up run. Prior report: [`weekly-cache-report-2026-06-07.md`](./weekly-cache-report-2026-06-07.md). Search horizon: **2026-06-08 → 2026-11-29** (~5.75 months, 174 days). Target entry count raised to ~20 primary entries because of the gap; a demoted *Additional context* block captures the rest.

**Scope:** distributed caching, KV cache, caching for inference, storage-system caching.

**Selection criteria:** (1) novelty of mechanism or measurement, (2) potential systems / production impact, (3) whether the work measured runtime efficiency on a realistic workload — flagged explicitly even when the answer is "no" or "partial". Theory-only and trace-only entries are kept but flagged.

**Organization:** (A) production measurements / empirical studies; (B) framework and vendor releases with first-order cache impact; (C) model-release cache mechanisms; (D) academic / idea-forward work. Then *Additional context* and *References*.

**Methodology caveat:** Many primary vendor and venue roots (arxiv.org, usenix.org, mlsys.org, cachelib.org, rocksdb.org, cloudflare.com, blog.lmcache.ai) returned 403 to direct fetches again this window; items below were reconstructed from search-index snippets, aggregator pages (Papers.cool, dblp, Semantic Scholar, Hugging Face Papers), and secondary coverage (HPCwire, AIwire, Blocks & Files, The Register, Phoronix, DeepLearning.AI, TechNode). Arxiv IDs in the 26xx band are retained as-reported; several in the 2610.3xxx / 2611.xxxx range were inferred from aggregator snippets and should be spot-checked before heavy citation. Numbers are author/vendor-reported unless marked "independent."

---

## A. Production measurements and empirical studies

### 1. Meta — vLLM prefill/decode disaggregation at production scale, sticky routing (PyTorch blog, mid-window)

- Reference: [PyTorch Blog — Disaggregated Inference at Scale](https://pytorch.org/blog/disaggregated-inference-at-scale/). Companion: [vLLM — Taking vLLM Apart: A Practical Guide to Disaggregated Serving (Sept 29, 2026)](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide).
- Summary: Meta-side production write-up of running vLLM with prefix caching plus prefill-decode disaggregation at fleet scale. The MooncakeConnector is the production transfer path; **sticky session routing lifts prefix-cache hit rate to 40–50% and keeps HBM utilization around 90%**. A deliberate choice called out: the **decode side disables prefix cache**, because decode nodes load KV from the connector and leaving the local prefix cache enabled destabilizes TTIT. The vLLM "Taking vLLM Apart" guide is the matching operator-facing reference, enumerating MooncakeConnector / NixlConnector / LMCacheConnectorV1 / MultiConnector and clarifying that decode never reads the pool directly — prefill loads prefix blocks and forwards through the PD connector.
- Novelty: Medium as mechanism (sticky routing is folklore), high as production disclosure — "decode-side prefix cache off" is the kind of finding that quietly resets defaults in vLLM configs across the fleet.
- Impact: High. Fleet-scale confirmation that the Mooncake/NIXL connector path is the production shape, not a lab curiosity.
- Runtime evaluation: Yes — hit-rate and HBM-utilization numbers attributed to Meta production.

### 2. Fireworks AI — Trilogy / OpenSymphony case, 93.6% prompt cache hit

- Reference: [Fireworks AI Blog — Trilogy (c. Aug 2026)](https://fireworks.ai/blog/Trilogy). Companion: [Fireworks AI — GLM 5.2 Fast](https://fireworks.ai/blog/glm-5p2-fast).
- Summary: Customer case study on Trilogy's OpenSymphony agents on Fireworks' multi-tier prefix cache (hot KV near GPU, cold KV in cheaper tiers). Headline: **93.6% prompt cache hit rate with >12K cached prompt tokens/sec sustained in production**. Separately, the platform-wide Alluxio case reports 200K QPS and 10T+ tokens/day at 90–100% hit at burst, though that figure folds in model-weights / cold-start hits rather than prompt prefix alone.
- Novelty: Low as mechanism, high as data — a customer-attributed prompt-cache hit rate in the 90s is one of the few real points on this axis published this year.
- Impact: High for operators pricing OSS vs frontier serving economics. Sets a marker for what a tuned multi-tier prefix cache can do in a real agentic workload.
- Runtime evaluation: Yes — customer-attributed production numbers for hit rate and token/s.

### 3. iFLYTEK Astron on SGLang HiCache — hit rate 30% → 95% in production

- References: [SGLang HiCache blog](https://www.sglang.io/blog/hicache) · [SGLang HiCache coverage (AlphaSignal)](https://alphasignal.ai/news/sglang-s-hicache-slashes-ai-response-times-by-60-across-distributed-clusters). Companion: SGLang v0.5.13 release (June 13, 2026), [github.com/sgl-project/sglang/releases/tag/v0.5.13](https://github.com/sgl-project/sglang/releases/tag/v0.5.13). Contrary data: [FlatCake (arXiv 2610.38355)](https://arxiv.org/abs/2610.38355), independent 64.3% hit measurement at ≥0.5 QPS.
- Summary: SGLang extended HiCache to prefill/decode disaggregation, context and pipeline parallelism, and speculative decoding; v0.5.13 flipped HiCache to the default path for hybrid-model (SWA/Mamba) UnifiedTree. The production anchor is iFLYTEK Astron running GLM-5.1/5.2: **cache hit rate 30% → 95% and median TTFT < 3 s**, with hybrid benchmarks reporting up to 15.5× input throughput versus GPU-only. Independent academic work (FlatCake) measured degradation under capacity pressure — HiCache+Mooncake drops from 87.4% at round 8 to 64.0% at round 10 at ≥0.5 QPS — a useful counter-measurement operators should budget for.
- Novelty: Medium — hierarchical KV is well-established; the 30%→95% delta in a named production stack is the new signal.
- Impact: High for SGLang operators serving long-context Chinese-lab models (GLM, Qwen, Kimi, DeepSeek); the FlatCake pushback is important for anyone running at sustained QPS.
- Runtime evaluation: Yes — paired production (iFLYTEK) and independent benchmark (FlatCake) numbers.

### 4. vLLM × AgentX — Agentic serving >96% prefix-cache hit on real agent traces (Sept 8, 2026)

- Reference: [vLLM Blog — Agentic Serving with AgentX (Sept 8, 2026)](https://vllm.ai/blog/2026-09-08-vllm-agentx).
- Summary: Operator write-up of agentic serving optimizations in vLLM: sticky routing, hybrid-attention cache preservation at reuse boundaries (linear and sliding-window state must be preserved alongside KV when a prefix is re-attached), and real-trace workload. **Reports prefix-cache hit rate above 96% on agentic traces.** This is the counterpart to Meta's 40–50% sticky-routing number for chat-shaped traffic — agent workloads with long inherited prefixes sit in a very different regime.
- Novelty: Medium as mechanism; the >96% number is the useful bit for anyone sizing an agent-serving cluster.
- Impact: High — confirms that prefix-cache math changes qualitatively between chat and agent shapes, and that operators sizing for the former will mis-budget the latter.
- Runtime evaluation: Yes — hit-rate number on an agent trace; throughput/TTFT not broken out in the same post.

### 5. Supermicro + IBM Storage Scale + NVIDIA Dynamo "Context Without Limits" — SC26 reference architecture (Nov 4–5, 2026)

- References: [Supermicro IR — KV Cache Solution with IBM and NVIDIA](https://ir.supermicro.com/news/news-details/2026/Supermicro-Launches-KV-Cache-Solution-with-IBM-and-NVIDIA-...) · [StorageReview — 56x TTFT](https://www.storagereview.com/news/supermicro-ibm-storage-scale-nvidia-dynamo-kv-cache-platform-56x-ttft) · [IBM Redbook — MD260021 (preview June 9, 2026)](https://www.redbooks.ibm.com/docs/MD260021/MD260021.html).
- Summary: Joint reference architecture externalizing the KV cache for a 120B-param model behind an 8-node Supermicro Petascale all-flash cluster running IBM Storage Scale ECE, Dynamo, and Spectrum-X Ethernet. Benchmark is single-request TTFT at 130K input tokens, swept 30K → 130K. Reported: **up to 56× TTFT reduction** (0.377 s with KV cache vs 29.55 s without at 130K), and **22× throughput at 200 concurrent requests** (0.19 → 4.26 RPS). Full methodology published in the IBM Redbook.
- Novelty: Low mechanically (Dynamo + external KV is the known pattern); high as a published reference architecture with numbers.
- Impact: High for enterprise buyers building the KV-cache storage tier — this is the reference stack Supermicro/IBM/NVIDIA field reps will cite for the next year.
- Runtime evaluation: Yes — vendor benchmark, single-request focused; multi-tenant / sustained-load follow-on would tighten this.

### 6. WEKA Augmented Memory Grid × Nebius HGX B300 — 93% KV hit under sustained load (Sept 24, 2026)

- References: [Nebius Blog — WEKA Shared KV Cache Benchmark on HGX B300](https://nebius.com/blog/posts/nebius-weka-shared-kv-cache-benchmark-hgx-b300) · [WEKA — Benchmarking WEKA on Nebius AI Cloud](https://www.weka.io/article/benchmarking-weka-on-nebius-ai-cloud) · [WEKA Inference Economics Scorecard (Nov 18, 2026)](https://www.weka.io/blog/ai-ml/weka-inference-economics-scorecard/).
- Summary: 8-hour agentic-inference load on HGX B300 with WEKA pooling node-local NVMe over RDMA/IB as a third KV-cache tier behind HBM and DRAM. Reported: **93% KV cache hit vs 40% HBM-only, 2.4× more served requests, 3.7× output tokens per GPU-hour, 3.1× fewer recomputed tokens**. An earlier CoreWeave run reported 4.2× tokens/GPU and 6× faster TTFT (1–2 s vs 3–10 s) once DRAM saturates.
- Novelty: Medium — the third-tier NVMe-over-fabric KV cache is now a filled product category (WEKA, VAST, MinIO MemKV, Pure Everpure, DDN, Hammerspace); the 93% hit sustained over 8 hours is the more informative number than peak TTFT.
- Impact: High for anyone sizing cloud-native inference clusters; the token-per-GPU-hour framing is where buyers now live.
- Runtime evaluation: Yes — vendor benchmark on real cloud hardware, full methodology; independent replication still open.

### 7. Red Hat OpenShift AI 3.5 — tiered KV cache offloading on Nemotron-Ultra-253B (autumn 2026)

- References: [daily.dev summary — Benchmarking Tiered KV Cache Offloading on H100 in OpenShift AI 3.5](https://daily.dev/posts/benchmarking-tiered-kv-cache-offloading-on-h100-gpus-in-openshift-ai-3-5-s9msamyvl) · [Red Hat Developers — Intelligent Inference Scheduling with llm-d (June 11, 2026)](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai) · [Batch Inference on OpenShift AI with llm-d (July 2, 2026)](https://developers.redhat.com/articles/2026/07/02/batch-inference-openshift-ai-llm-d).
- Summary: OpenShift AI 3.5 ships llm-d-based scheduling that scores replicas by KV-cache hit (default weight 3) and favors cache reuse over load distribution, with `kvCacheUtilThreshold` and `kvSpareTrigger` as tuning knobs. Reported benchmark on Nemotron-Ultra-253B across H100s: **5.8× throughput, mean TTFT 60 s → 10 s**. Monitoring guidance treats <90% KV utilization as healthy; 100% means eviction starts and TTFT rises.
- Novelty: Medium — cache-aware routing is now standard; the explicit policy weights and the 253B measurement are the useful pieces.
- Impact: Medium-high for OpenShift AI operators and anyone sizing llm-d deployments; the 60 s → 10 s TTFT delta on a 253B model is the number that moves procurement.
- Runtime evaluation: Yes — Red Hat benchmark, third-party summary.

### 8. CacheLib 2026.05.25 release + FDP in production WAF=1.0 (May–autumn 2026)

- References: [Phoronix — CacheLib 2026.05.25 (May 26, 2026)](https://www.phoronix.com/news/CacheLib-2026.05.25) · [CacheLib — TTA Support (Apr 3, 2026)](https://cachelib.org/blog/tta-support/) · Base research: [EuroSys '25 CacheLib-FDP (arXiv 2503.11665)](https://arxiv.org/abs/2503.11665); in-window follow-up: [arXiv 2610.02676](https://arxiv.org/abs/2610.02676); [FAST '26 WARP paper (fast26-song.pdf)](https://www.usenix.org/conference/fast26).
- Summary: Meta cut the first new CacheLib release in roughly two years. The upstream story has three threads worth naming: (i) FDP (Flexible Data Placement) NVMe-SSD support, merged earlier and now in production, segregates BigHash random writes from BlockCache sequential writes into separate SSD write streams — reported **device Write-Amplification = 1.0** (vs ~1.3 baseline) while preserving CacheLib throughput, hit rate, and app-WAF, and freeing the ~50% over-provisioning previously required; (ii) a new **Time-To-Access** API (`getTTASecs()`) exposes cross-tier recency across DRAM and BlockCache without adding any NVM writes (timestamp is stamped into BlockCache on eviction from DRAM); (iii) S4-FIFO (Section D below) is prototyped and evaluated inside CacheLib.
- Novelty: High — FDP-driven WAF=1.0 is a genuine production-grade breakthrough for flash caching; the TTA API is a small-but-clean cross-tier recency primitive with zero write-amp cost.
- Impact: High for anyone running CacheLib or building flash-tier caches on NVMe. The DRAM supply squeeze noted around the release reframes flash-tier caching as a cost necessity, not an optimization.
- Runtime evaluation: Yes — production numbers on Meta's fleet.

### 9. Cloudflare — Origin Range Requests GA, Workers Cache, and cdnjs dogfood (July–Oct 2026)

- References: [Cloudflare — Origin Range Requests (Oct 23, 2026)](https://blog.cloudflare.com/origin-range-requests/) · [Workers Cache (July 6, 2026)](https://blog.cloudflare.com/workers-cache/) · [cdnjs on Developer Platform (July 30, 2026)](https://blog.cloudflare.com/cdnjs-dev-platform-migration/) · Earlier, pre-window but foundational: [Rethinking Cache for the AI Era (Apr 2, 2026)](https://blog.cloudflare.com/rethinking-cache-ai-humans/).
- Summary: Three in-window Cloudflare posts that collectively reshape CDN caching behavior. **Origin Range Requests** replaces the per-zone range-size knob with fixed-size cache chunks as the natural range unit, aligning origin fetches to chunk boundaries and eliminating the 64 MiB-range blow-up that used to charge a 128 MiB inter-DC transfer for a small cross-boundary read — on R2, **p99 TTFB roughly halved** on both hits and misses, with tiered-cache traffic for R2-shaped workloads down ~6% after a follow-up. **Workers Cache** places a tiered cache directly in front of a Worker, enabled with one Wrangler line; hits skip Worker execution entirely (no CPU charge). **cdnjs** now runs on Workers + Workers Cache + R2 + KV at **~108k req/s, ~9B req/day across 330+ DCs, 98.6% cache hit rate**. The earlier "AI Era" post is cited because its measurement framing — AI-crawler long-tail traffic evicts hot human content; recommend traffic-class segregation and SIEVE/S3-FIFO — has visibly shaped the in-window product moves.
- Novelty: Medium (chunk-aligned origin fetches are a clean reformulation of an old problem; Workers Cache is a packaging story).
- Impact: High for anyone running large-file or AI-crawler-heavy workloads behind Cloudflare.
- Runtime evaluation: Yes — production numbers (R2, cdnjs) and a measurement paper backing the AI-era argument.

### 10. Google Cloud Rapid Cache (formerly Anywhere Cache) + Turso on S3 Express — object-store cache tiers in production (May–July 2026)

- References: [Google Cloud — Rapid Cache / Anywhere Cache at Next '26 (May 8, 2026)](https://cloud.google.com/blog/products/storage-data-transfer/cloud-storage-rapid-turbocharges-object-storage-for-ai-analytics) · [AWS Storage Blog — Turso on S3 Express One Zone (July 23, 2026)](https://aws.amazon.com/blogs/storage/how-turso-built-a-transactional-database-using-amazon-s3-express-one-zone/).
- Summary: Two hyperscaler data points on "the cache tier *is* the object store." **Google Cloud Rapid Cache** is a transparent SSD-backed zonal read cache in front of GCS buckets: no API changes, 2.5 TB/s aggregate read throughput, strongly consistent. Customer Thinking Machines Lab reports sustaining **>1.8 TB/s reads at 89% hit ratio**, with up to 2.2× faster checkpoint restores when ingest-on-write is used. **Turso** uses S3 Express One Zone as a durable write-through plus local NVMe as a read cache; failed pods recover by reading Express while re-warming local — single-digit-ms Express latency makes the pattern viable. Rapid Cache's Next '26 announcement is just outside window but in-window customer numbers and rollout coverage are what's new.
- Novelty: Low-medium — Rapid Cache is a packaging and rebrand; Turso is a cleanly engineered production pattern.
- Impact: High for storage/data infra teams; it's the first time an object-store-level cache tier is published at >1 TB/s with a named customer.
- Runtime evaluation: Yes — named customer, named numbers.

---

## B. Framework and vendor releases with first-order cache impact

### 11. llm-d 1.0 GA + Red Hat intelligent inference scheduling (Oct 20, 2026)

- References: [MarkTechPost — llm-d 1.0 open-source distributed inference stack (Oct 20, 2026)](https://www.marktechpost.com/2026/10/20/llm-d-1-0-open-source-distributed-inference-stack/) · Red Hat engineering posts (June 11 / July 2, 2026). Tag page: [github.com/llm-d](https://github.com/llm-d).
- Summary: First stable release of the Red Hat/IBM/Google/CoreWeave/NVIDIA stack. Adds priority/fairness, HA router, stable v1 config API, and **session-aware routing** that keeps multi-turn conversations near their cached state. Published KV-cache tier model: HBM → CPU → SSD → Managed Lustre. Earlier llm-d-kv-cache v0.7.0 reported 50–60% memory reduction; Red Hat internal tests cite 90% cache hit rate on specific workloads; precise prefix-cache mode is scheduled to become default.
- Novelty: Medium — the pieces are all known; the operator-grade packaging is what's new.
- Impact: High for the Red Hat / OpenShift AI base and anyone considering llm-d as a Kubernetes-native alternative to vLLM-standalone.
- Runtime evaluation: Partial — vendor numbers aggregated across sub-components; a published end-to-end v1.0 benchmark would help.

### 12. NVIDIA Dynamo v1.2.0 — Branch-Sharded KV Indexer + Mooncake multi-tier (June 2–13, 2026)

- References: [github.com/ai-dynamo/dynamo/releases/tag/v1.2.0](https://github.com/ai-dynamo/dynamo/releases/tag/v1.2.0) · [Dynamo docs — v1.2.0 release notes](https://docs.dynamo.nvidia.com/dynamo/dev/reference/releases/v1-2-0).
- Summary: Replaces the standalone KV indexer end-to-end. Adds the **Branch-Sharded KV Indexer** parallelizing prefix matching across shards, Mooncake multi-tier routing across device/host/disk (#8380), and a `shared_cache_multiplier` to weight shared-cache matches vs device-local. Fixes a ~148 ms TTFT regression where the publisher ran on the request loop, and (in v1.1.1) a TRT-LLM scheduler deadlock when KV reuse + chunked prefill were both enabled. v1.2.1 patch landed June 13.
- Novelty: Medium — branch-sharded indexing is the natural next step as cache sizes outgrow a single indexer; cleanly engineered.
- Impact: High for anyone running Dynamo in multi-tenant / large-prefix workloads; these are exactly the patches that eliminate corner-case TTFT drift in production.
- Runtime evaluation: Partial — specific regression numbers (148 ms) but no end-to-end measurement in the release notes.

### 13. TensorRT-LLM v1.3.0 (Nov 20, 2026) — TriAttention, NVFP4 KV, disaggregated serving on Qwen3.8

- References: [github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.3.0](https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.3.0). Cache-reuse base: [NVIDIA Developer Blog — New KV Cache Reuse Optimizations in TensorRT-LLM](https://developer.nvidia.com/blog/introducing-new-kv-cache-reuse-optimizations-in-nvidia-tensorrt-llm/). KVBM tier offload: [docs.nvidia.com — KVBM in TRT-LLM](https://docs.nvidia.com/dynamo/v-0-8-0/components/kvbm/kvbm-in-trtllm).
- Summary: Final after 30 release candidates; TensorRT backend removed, PyTorch-only. Headline cache pieces: **TriAttention + NVFP4 cold-page KV compression; NVFP4 KV cache + disk cache; disaggregated serving for Qwen3.8-Flash-Next; Python cache transceiver made default (#18134); pipelined KV transfer (#15727); sparse KV cache + tier-aware locking**. Thirteen breaking changes to audit. Known issues: Python cache transceiver may fail generation on A100 after stream cancel; 8-rank asymmetric NIXL transfers may fail intermittently.
- Novelty: High in aggregate — TriAttention + NVFP4 KV is the cleanest instance yet of "cold pages in low precision, hot pages in high precision" shipped in a production serving engine.
- Impact: High for NVIDIA-stack operators. The 13 breaking changes are the gotcha.
- Runtime evaluation: Partial — individual-feature numbers absent from release notes; the SemiAnalysis InferenceX "up to 7× more requests on Blackwell" number predates this release.

### 14. SGLang v0.5.13 + LMCache v0.5.6 — hybrid HiCache default, NIXL native connector, CVE fix (June–Oct 2026)

- References: [github.com/sgl-project/sglang/releases/tag/v0.5.13 (June 13, 2026)](https://github.com/sgl-project/sglang/releases/tag/v0.5.13) · [LMCache v0.5.6 (Oct 2026)](https://blog.lmcache.ai/en/2026/10/20/lmcache-v0-5-6-release/). Tag page: [github.com/LMCache/LMCache/releases](https://github.com/LMCache/LMCache/releases).
- Summary: SGLang v0.5.13 flips **HybridModel (SWA/Mamba) HiCache through UnifiedTree to the default path** (PR #27759), ships Spec V2 as default, Breakable CUDA Graph, and Intel EPD disaggregation; v0.5.22 (Oct 13) and v0.5.23 (Nov 2) are the subsequent minor lines. LMCache v0.5.6 ships a **critical security fix (CVE-2026-105192, MP mode only)** and engine-driven SGLang transfer integration (requires SGLang PR #38652); v0.5.4 (Aug 20) added a native NIXL connector with a post-transfer L2-load success fix. Production footprint claimed at Google Cloud GKE Inference, CoreWeave (serving Cohere), IBM, inside NVIDIA Dynamo, and the official vLLM production-stack.
- Novelty: Medium — hybrid-model HiCache default is the structural change; the NIXL native connector closes the connector-protocol story for the SGLang path.
- Impact: High for SGLang operators and anyone running LMCache in multiprocess mode (upgrade past CVE-2026-105192).
- Runtime evaluation: Partial — HiCache numbers flow through Finding #3 (iFLYTEK Astron) and the FlatCake pushback; no fresh benchmarks tied to the exact release.

### 15. vLLM — tiered KV cache offloading design + TurboQuant decode kernel (Aug–Sept 2026)

- References: [vLLM Blog — Tiered KV Cache Offloading (Sept 10, 2026)](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading). TurboQuant coverage: [Tom's Hardware — Google TurboQuant](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-turboquant-compresses-llm-kv-caches-to-3-bits-with-no-accuracy-loss). Earlier reference: [vLLM — KV Offloading Connector (Jan 8, 2026)](https://vllm.ai/blog/2026-01-08-kv-connector).
- Summary: The tiered-offloading post is the host-centric generalization: accelerator → CPU host (LRU/ARC primary) → filesystem / object store / remote peer as `secondary_tiers`, with lower-tier hits promoted back to GPU. Supersedes the January async-offload post. Separately, vLLM v0.28.0 (2026-08-26, in-window) landed the **4-bit TurboQuant decode-attention kernel** — Hadamard rotation + PolarQuant + 1-bit residual (QJL) — originating from Google Research; the original Google claim is 6× memory reduction at ~3-bit and up to 8× faster inference on H100 for 4-bit vs 32-bit baseline, training-free. The tiered-offload post also flags an honest caveat: Tutti ([arXiv 2605.03375](https://arxiv.org/abs/2605.03375)) shows SSD recall can be slower than recomputation on some workloads — not every tier is a win.
- Novelty: Medium (tiered offload is the engineering generalization); the TurboQuant landing itself is a pointer to Google's upstream work.
- Impact: High — this is the vLLM-side of the architecture story that llm-d / Dynamo / Mooncake all converge on.
- Runtime evaluation: Partial — the tier-design post is positioning; TurboQuant numbers are from Google's upstream material.

### 16. Anyscale token-load-aware KV routing + CoreWeave agentic prefix-aware routing (June–Aug 2026)

- References: [Anyscale Blog — LLM KV Token-Aware Routing (Aug 25, 2026)](https://www.anyscale.com/blog/llm-kv-token-aware-routing) · [CoreWeave — Why Agentic Inference Needs Prefix-Aware Routing (Aug 21, 2026)](https://coreweave.com/blog/why-agentic-inference-needs-prefix-aware-routing-infrastructure) · [CoreWeave — Why Inference Latency and Availability Drift in Production](https://wf.coreweave.com/blog/why-inference-latency-and-availability-drift-in-production).
- Summary: Anyscale's router ingests KV cache events from engines to build a global radix tree of KV blocks and argues that **balancing cache reuse with token load beats maximizing cache reuse alone**; claim: prefix-aware routing keeps hit rate constant as replicas scale, where power-of-two choice degrades it. The companion CoreWeave post frames the production failure mode: under KV-cache pressure, eviction + preemption bloats p99, and routing that over-concentrates on cache reuse exacerbates it.
- Novelty: Medium — the token-load vs. reuse tradeoff formalizes an informal operator insight.
- Impact: Medium-high. Operators building a multi-replica inference layer will cite the Anyscale post for its single-sentence policy claim.
- Runtime evaluation: Partial — qualitative hit-rate curves; the matching coding-agent post contains FP8 KV + CPU offload deltas.

---

## C. Model-release cache mechanisms

### 17. DeepSeek-V4 and V4.1-Flash — Compressed Sparse Attention, Heavily Compressed Attention, and YOCO-style cross-layer sharing (June + September 2026)

- References: [DeepSeek-V4 (arXiv 2606.19348)](https://arxiv.org/abs/2606.19348) · [DeepSeek-V4.1-Flash (arXiv 2609.19969)](https://arxiv.org/abs/2609.19969) · [vLLM — DeepSeek-V4 analysis](https://vllm.ai/blog/deepseek-v4) · [Hugging Face DeepSeek-V4 release post](https://huggingface.co/blog/deepseekv4) · [DeepLearning.AI — Flash leapfrogs Pro again](https://www.deeplearning.ai/the-batch/deepseeks-flash-leapfrogs-pro-again).
- Summary: The headline cache story of the window. **DeepSeek-V4**'s only architectural change vs V3.2 is two new attention types interleaved per-layer. **Compressed Sparse Attention (CSA)** compresses KV entries 4× along the sequence axis via a softmax-gated pooling with a learned positional bias, then runs DeepSeek Sparse Attention over the compressed entries using a lightning indexer + top-k (MQA). **Heavily Compressed Attention (HCA)** merges KV entries across token groups into a single compressed entry. vLLM's analysis: **at 1M context, V4-Pro uses ~27% of per-token inference FLOPs and ~10% of the KV cache vs V3.2; V4-Flash uses ~10% FLOPs and ~7% KV**. BF16 KV footprint drops from ~83.9 GiB/seq (V3.2-style 61-layer stack) to ~9.62 GiB/seq for V4 at 1M; FP4 indexer + FP8 attention cache cuts another ~2×. **V4.1-Flash** (CSA2 variant) borrows another layer's KV cache in most layers (YOCO-style cross-layer sharing) and stores the full-input cache in 4-bit with a shared 8-bit scaling multiplier per group of 16 — **reaching ~890 bytes/token (~437× smaller than V1, ~4× smaller than V4-Flash)**. Keeps the 1M context window.
- Novelty: Very high. The CSA/HCA split is the most distinctive attention-architecture change of the year, and V4.1-Flash is the clean "compression + sharing + sparsity three-pillar" synthesis.
- Impact: Highest in-window. Every subsequent Chinese-lab release (GLM-5.2, Tencent Hy3/Hy4, Baidu ERNIE 5.5 Flash) ports some flavor of this.
- Runtime evaluation: Partial — the math is clean (FLOPs, KV bytes); public end-to-end TTFT/throughput on a reference stack at 1M is still thin. MRCR 1M: V4-Pro 83.5% vs Opus 4.6 92.9%, an honest accuracy datapoint.

### 18. Kimi K3 — KDA + MLA hybrid at 2.8T params, with Attention Residuals (July 27, 2026)

- References: [github.com/MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3) · [huggingface.co/moonshotai/Kimi-k3](https://huggingface.co/moonshotai/Kimi-k3) · [vLLM — Kimi K3 day-0 (July 27, 2026)](https://vllm.ai/blog/2026-07-27-k3) · [vLLM K3 preview (July 22)](https://vllm.ai/blog/2026-07-22-kimi-k3-preview). Base: [Kimi Linear (arXiv 2510.26692)](https://arxiv.org/abs/2510.26692).
- Summary: 2.8T total / 104B active MoE, natively multimodal, 1M context. Attention stack: **69 Kimi Delta Attention (KDA) linear layers + 24 Gated MLA full-attention layers**, 93 layers total. Adds **Attention Residuals (AttnRes)** — learned softmax attention over the outputs of earlier layers, replacing unit-weight PreNorm residuals to address "PreNorm dilution." vLLM runs K3 with a hybrid cache manager: paged KV for full-attention layers, fixed recurrent state blocks for KDA layers. Moonshot claims ~2.5× better MoE scaling vs K2; secondary analysis cites up to ~6.3× faster decoding at 1M context (unconfirmed against the paper).
- Novelty: High — first trillion-scale stack to combine KDA + AttnRes.
- Impact: High for anyone serving long-context linear/hybrid models; the hybrid cache manager is exactly the serving shape FlatCake, HotState, and the other "hybrid-cache" arXiv papers are chasing.
- Runtime evaluation: Partial — vLLM / Moonshot claims; fewer independent long-context runs than for DeepSeek-V4.

### 19. Nemotron 3 Ultra tech report + sparse-attn mainstreaming (Baidu ERNIE 5.5 Flash, Tencent Hy3/Hy4, Zhipu GLM-5.2)

- References: [NVIDIA — Nemotron 3 Ultra Technical Report (June 4, 2026)](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3-Ultra-Technical-Report.pdf) · [huggingface.co/papers/2606.15007](https://huggingface.co/papers/2606.15007.md) · [Baidu — ERNIE 5.5 Flash Base (Nov 5, 2026) coverage](https://letsdatascience.com/news/baidu-releases-ernie-55-flash-base-as-open-280b-moe-2ca582b4) · [Tencent Hy3 release (July 6, 2026)](https://www.tencent.com/en-us/articles/2202386.html) · [Hy4 preview coverage](https://rits.shanghai.nyu.edu/ai/tencent-releases-hy3-295b-open-moe-model-under-apache-2-0/) · [Zhipu GLM-5.2 (June 2026)](https://docs.z.ai/release-notes).
- Summary: Two parallel structural moves. **Nemotron 3 Ultra** is a 550B total / 55B active **hybrid Mamba-2 + GQA + LatentMoE** — most sequence-mixing is constant-state Mamba-2, with a sparse layer of GQA attention; NVFP4 pretraining recipe, 20T tokens, extended to 1M context, with NVIDIA explicitly citing reduced attention cost and KV cache footprint as the design goal. In parallel, **sparse attention has gone mainstream**: DeepSeek's DSA now appears in DeepSeek-V4 (CSA/HCA), **Baidu ERNIE 5.5 Flash Base** (280B total / 14B active, **37 HCA + 6 MLA/DSA layers**, 1-in-7 layers keeps token-level access to full context), **Zhipu GLM-5** (DSA + lightning indexer; GLM-5.2 extends to 1M), and **Tencent Hy3/Hy4** (Gated DSA + IndexCache). ERNIE 5.5 Flash is trained via an internal ERNIE Evolve automated kernel-optimization loop, citing 14.9% single-request GPU decoding speedup and 623.6% on Kunlunxin P800 after four research rounds.
- Novelty: High in aggregate — this is the window where "hybrid + sparse" moves from one lab's choice to a cross-lab default.
- Impact: Very high. Serving-stack vendors (vLLM HiCache hybrid default, SGLang v0.5.13 hybrid HiCache, Dynamo Mooncake multi-tier) are now explicitly chasing this shape.
- Runtime evaluation: Partial — model-card FLOPs / KV-footprint math is published; serving numbers on reference stacks lag.

---

## D. Academic and idea-forward work

### 20. OSDI '26 — the KV-cache serving track (Strata, DirectKV, ECHO, S4-FIFO) (July 13–15, 2026, Seattle)

- References: [Strata — Hierarchical Context Caching for Long-Context LLM Serving](https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang) (also [arXiv 2508.18572](https://arxiv.org/abs/2508.18572)) · DirectKV — No Buffer, No Bottleneck ([Luo & Shen, OSDI '26](https://www.usenix.org/conference/osdi26/presentation/luo-haoyang)) · ECHO — Efficient KV Cache Offloading with Lossless Prefetching for Native Sparse Attention LLMs (OSDI '26) · S4-FIFO — Learning-Augmented Heuristics for Cache Replacement ([arXiv 2608.27975](https://arxiv.org/abs/2608.27975)).
- Summary: OSDI '26's serving track reads like a four-way complement to the vendor stack. **Strata** is three-tier hierarchical caching (HBM / DRAM / SSD) with GPU-assisted I/O that decouples GPU and host layouts, plus a cache-aware scheduler to overlap cache loading with compute; implemented in SGLang (extends RadixTree → HiRadixTree) and deployed in production — **up to 5× throughput vs vLLM+LMCache, 3.75× vs TensorRT-LLM** at no accuracy loss. **DirectKV** reads CPU-resident KV directly over NVLink-C2C on GH200/GB200, removing the staging buffer — **50% less transfer, 43% less GPU memory, 1.2× end-to-end**; on OPT-13B at 30 req/s, 0.75 s vs 1.55–3.95 s baselines. **ECHO** serves native-sparse-attention models with a hot GPU KV buffer, LRU-like eviction, CPU host for the rest, and lossless prefetching fused with indexer compute — described as the first open-source offloading system for native sparse attention; XM-Sparse cites up to **4.98×** throughput vs baselines. **S4-FIFO** (learning-augmented variant of S3-FIFO) learns cache-level parameters of static heuristics instead of per-request decisions; a single model is pre-trained on 4,140 production traces and prototyped inside Meta CacheLib. This is the paper cluster that validates, academically, the vendor architecture being shipped at the same time.
- Novelty: Very high in aggregate — Strata and ECHO are the reference systems for hierarchical / sparse-attention offloading; DirectKV's zero-copy NVLink-C2C path is a clean micro-architecture win; S4-FIFO reframes learning-augmentation as parameter-selection rather than per-request classification.
- Impact: Very high — all four are already operating in or against real serving stacks.
- Runtime evaluation: Yes across the board.

### 21. Systems venue sweep — SIGCOMM/SIGMOD/VLDB/SOSP/FAST/HotStorage '26 (June–November 2026)

- References (one per cluster; full list in References section):
  - SIGCOMM '26: [KVServe — Service-Aware KV Compression (arXiv 2605.13734)](https://arxiv.org/abs/2605.13734); [DualPath — Harvesting Disaggregated KV-Cache Storage I/O (arXiv 2602.21548)](https://arxiv.org/abs/2602.21548); [Turbo — In-Network Aggregation for Long-Context Serving](https://www.comp.nus.edu.sg/~lijl/papers/turbo_sigcomm26.pdf).
  - SIGMOD '26: [KVDrive — Multi-Tier KV Cache Management (PACMMOD 4(3), DOI 10.1145/3802077)](https://doi.org/10.1145/3802077); HotPrefix — Hotness-Aware KV Scheduling for Prefix Sharing; [Predictive Translation — Buffer-Pool Management without the Tradeoffs](https://db.in.tum.de/people/sites/zinsmeister/papers/predictive-translation.pdf).
  - VLDB '26: SR-Gadgets — Making Arbitrary Cache Algorithms Scan-Resistant ([arXiv 2609.30468](https://arxiv.org/abs/2609.30468), Best Paper HM); ORBITFLOW; PolarKV; RetroInfer.
  - SOSP '26: ACDC — Batched in Back (Alibaba + SJTU, offline LLM inference); VoliStorM — Crash-Consistent I/O Cache.
  - FAST '26 (in-window follow-ups): [SolidAttention — SSD-Based Sparse-Attention LLM Serving](https://www.usenix.org/conference/fast26); Bidaw — Two-Tier KV Caching with Bidirectional Awareness; [Cylon — Full-System Emulation of CXL-SSDs](https://www.usenix.org/system/files/fast26-yoon.pdf).
  - HotStorage '26: [LLM KV-cache — To Restore or To Recompute](https://www.fsl.cs.sunysb.edu/docs/llm/hotstorage26amir.pdf) (with simulator [KVC-TierSim](https://github.com/sbu-fsl/KVC-TierSim)); [Disaggregated KV-Cache Storage needs Coordination-Free Consistency (Pullela & Acharya, ACM DL)](https://dl.acm.org/doi/10.1145/3837053.3837339).
  - SoCC '26: [MosaicKV — SLO-Aware KV-Cache Virtualization for Multi-Tenant LLM Serving](https://acmsocc.org/2026/socc26-program-papers.html); Cadence — Taming Coupled Contention in Disaggregated Agent Clouds.
- Summary: Across six systems venues, the window produced a dense cluster of KV-cache work — service-aware compression over the disaggregation link (KVServe), agentic I/O harvesting (DualPath, 1.87× throughput / 1.96× agent-runs/s), in-network aggregation (Turbo, 37% lower e2e latency), multi-tier managers (KVDrive), hotness-aware prefix scheduling (HotPrefix, up to 2× vs SGLang / 2.25× vs vLLM on benchmarks), SLO-aware KV virtualization (ORBITFLOW, MosaicKV), cloud-native distributed KV (PolarKV at Alibaba Cloud), vector-indexed KV (RetroInfer), SSD-based sparse-attention (SolidAttention — up to 3.1× faster and up to 98% lower KV memory at 128K), and the HotStorage pair that re-frames the restore-vs-recompute question and coordination-free consistency for disaggregated KV stores. VLDB '26's SR-Gadgets is the standout non-LLM paper: drop-in add-ons that make S3-FIFO, SIEVE, ARC, 2Q, and TinyLFU scan-resistant without changing their eviction logic, up to **23.1% miss-ratio reduction on 5,538 production traces**. SOSP '26's ACDC is one of the few papers quantifying offline LLM inference at hyperscaler scale — "**offline LLM workloads can consume up to 30% of GPUs**."
- Novelty: Very high in aggregate; the HotStorage pair and SR-Gadgets are individually high-novelty.
- Impact: Very high — this is the first full window where a KV-cache-serving paper appears in nearly every systems venue.
- Runtime evaluation: Yes — nearly all papers report numbers on real workloads or realistic benchmarks. ACDC and PolarKV are production-attributed.

### 22. arXiv characterization and position cluster — "An Internet for the KV Cache" + the measurement wave (June–November 2026)

- References: ["An Internet for the KV Cache" (arXiv 2608.01526)](https://arxiv.org/abs/2608.01526) · ["A Year in LLM Serving: Workload Evolution, Caching and Load-Balancing" (arXiv 2608.13573)](https://arxiv.org/abs/2608.13573) · ["Understanding KV Residency in Production-Scale Agentic LLM Workloads" (arXiv 2610.22863)](https://arxiv.org/abs/2610.22863) · ["The Storage View of KV Cache" (arXiv 2611.10178)](https://arxiv.org/abs/2611.10178) · ["The KV Cache Is the New Memory Wall" (arXiv 2609.30854)](https://arxiv.org/abs/2609.30854) · [FlatCake (arXiv 2610.38355)](https://arxiv.org/abs/2610.38355) · [Nebula — Distributed PIC (arXiv 2611.09474)](https://arxiv.org/abs/2611.09474) · [Mooncake journal version (ACM TOS 22(4), Aug 2026, DOI 10.1145/3773772)](https://doi.org/10.1145/3773772) · [ByteDance Seed — Periodic Weak Spots](https://seed.bytedance.com/en/public_papers/periodic-weak-spots-phase-sensitivity-from-chunked-kv-cache-compression). Coverage: [TechNode on ByteDance Seed finding](https://technode.com/2026/10/09/bytedance-researchers-identify-cause-of-inconsistent-long-context-retrieval-in-deepseek-models/).
- Summary: A measurement-and-position wave that pushes the field from "better compression" to "what gets lost, what traces show, what the interface should be." **"An Internet for the KV Cache"** is the position paper — decouple compute from KV storage across clouds, treat the network as an active CDN-like distribution channel where bandwidth/latency/congestion/price pick fetch vs. partial recompute vs. full recompute, and standardize transfer/security at IETF level. **"A Year in LLM Serving"** releases a **one-year CompanyX production trace** and finds that cache-first routing pays only 5–7% load imbalance; **"Understanding KV Residency"** finds research-agent session depths of median 13 model calls vs 3 for chat, agent KV reuse 0.50–0.80 vs 0.27 for chat, and that one idle-hour reclaim drops the "hold-all-live" ceiling from 501.8 TB to 140.8 TB on a Research trace; **"The Storage View of KV Cache"** studies 11 production + public traces across 15 workloads and argues the storage layer only needs workload ID, session ID, and session completion to capture most structure. **"The New Memory Wall"** (survey) proposes a three-regime structure for KV compression vs bandwidth. **FlatCake** treats host DRAM and NVMe as peer tiers instead of a hierarchy — 91.6% hit vs 71.1% baseline, up to 2.16× throughput on an agentic Claude Code trace. **Nebula** is the first distributed serving framework to treat position-independent cache (PIC) segments as first-class, with event-driven optimistic accounting and ghost-hit feedback. The **Mooncake journal version in ACM TOS** (Aug 2026) is the canonical citation for the Kimi production architecture. And **ByteDance Seed's "Periodic Weak Spots"** is the first wave of pushback — chunked KV-cache compression produces inconsistent long-context retrieval because attention heads specialize by chunk phase, so chunk-aligned patterns are preserved while phase-sensitive ones degrade.
- Novelty: High as a cluster — the field now has a shared vocabulary (PIC, residency, workload-aware interfaces) and a public one-year trace.
- Impact: High for architecture conversations; already shaping the vendor roadmap language (LMCache's "KV cache as durable data," Hammerspace's "context storage beneath the cache manager").
- Runtime evaluation: Varies: position papers (no), trace characterizations (yes), FlatCake/Nebula (yes, on realistic workloads), Seed paper (qualitative diagnostic).

### 23. Security on KV cache — HijackKV (USENIX Security '26) + Mirage (arXiv timing side-channel defense)

- References: [HijackKV — New Threat in Position-Independent KV Cache Reuse (USENIX Security '26)](https://www.usenix.org/system/files/usenixsecurity26-zhang-yichi.pdf) · [Mirage — Provable Defense Against LLM KV Cache Timing Side Channels with Topology-Aware Isolation (arXiv 2611.10756)](https://arxiv.org/abs/2611.10756).
- Summary: Two first-of-kind results. **HijackKV** formalizes an attack where an unprivileged tenant alters another tenant's inference result via position-independent cache (PIC) reuse in multi-tenant deployments — the first security paper on PIC-reuse specifically. **Mirage** is the API-gateway-side defense against timing side channels: it stamps each streamed chunk with a GPU-side timestamp and applies stream-level time-shifting at the gateway during "lockdown," with **provable timing-leak bounds**; implemented in SGLang, reduces leak to near random-guessing floor on a 500-sample 3-model corpus with lower TTFT than defense baselines.
- Novelty: High — the field has mostly ignored tenant-tenant security of shared KV; both papers are first-in-class.
- Impact: Medium-high. Anyone running shared/PIC KV caches in multi-tenant serving (Fireworks, Together, Databricks FM API, LMCache, SGLang) needs to work through these.
- Runtime evaluation: Yes — attacks and defenses are both measured.

---

## Additional context

Items that would have been primary in a normal weekly run but are compressed here, in rough priority order:

- **ATC '26 KV papers** (July 2026): Octopus (SSD-parallel sparse KV retrieval), CacheSched (cache-aware scheduler), TwinCache (RAG-serving cache), PrefixFlow (prefix reuse for RL training). [atc.sigops.org/2026/accepted.html](https://atc.sigops.org/2026/accepted.html)
- **FAST '27 Spring accepted**: TreePass — CLOCK with per-pivot counters in a B+-tree (up to **101% higher throughput, 70% fewer page writes, 15% lower P99**); Nexus — streaming data mesh with inline caching (up to **3.9× data reduction**, <5% interception overhead; Dell industrial research). [usenix.org/conference/fast27/spring-accepted-papers](https://www.usenix.org/conference/fast27/spring-accepted-papers)
- **FlashAttention-4 FP8 + arbitrary-KV-page-size (Modal, June 11, 2026)**: up to **2.40× throughput at small KV page sizes**; base FA4 was 1.3× cuDNN 9.13 / 2.7× Triton on B200. [modal.com/blog/flash-attention-4-faster](https://modal.com/blog/flash-attention-4-faster)
- **Together AI OSCAR + Polymorphic Inference + Qwen4 Max serverless (June–Nov 2026)**: OSCAR cites ~8× KV memory reduction, ~3× faster decoding at 100K context; single Qwen4 Max anecdote 54 s → 8 s TTFT at ~630K tokens. [techstrong.ai coverage](https://techstrong.ai/articles/together-ai-trims-kv-cache-for-open-weight-models/), [together.ai/blog/provisioned-throughput](https://www.together.ai/blog/provisioned-throughput).
- **MinIO MemKV + VAST Data DPU-native shared KV + Pure Everpure KVA + DDN KV**: all shipped or re-launched in window. Representative numbers: DDN up to 55× faster KV-cache loading (vendor); VAST ~20× TTFT reduction and 10× inference/server (field CTO); Pure Everpure rebrand Sept 30, 2026. [blocksandfiles.com/.../minio-memkv](https://www.blocksandfiles.com/ai-ml/2026/05/12/minio-adds-petabyte-scale-memkv-cache-for-nvidia-gpu-inference/5238593), [hpcwire.com DDN coverage](https://www.hpcwire.com/aiwire/2026/07/01/ddn-preps-for-ai-wave-with-speedy-new-appliance-kv-cache-solution/), [vastdata.com/blog/how-nvidia-dynamo-vast-unlock-context-reuse-at-scale](https://www.vastdata.com/blog/how-nvidia-dynamo-vast-unlock-context-reuse-at-scale), [blog.purestorage.com/.../pure-kva-dynamo](https://blog.purestorage.com/news-events/pure-kva-integrates-nvidia-dynamo-for-scalable-low-latency-llm-inference/).
- **Hammerspace Unified Data System (Nov 17, 2026)**: launches own hardware and positions a KV cache offering as context storage beneath the operator's chosen cache manager. [hpcwire.com coverage](https://www.hpcwire.com/2026/11/17/hammerspace-debuts-unified-data-system-launches-storage-hardware/)
- **Novita PegaFlow (May 18, 2026 — just outside window, cited through window)**: standalone Rust sidecar implementing vLLM's external KV connector; vLLM startup 71.4 s → 33.2 s with a 500 GiB host KV pool; H800 Llama-3.1-8B TTFT cold 572.5 ms → warm 61.5 ms. [vllm.ai/blog/2026-05-18-pegaflow](https://vllm.ai/blog/2026-05-18-pegaflow).
- **PKAS — Predictive KVCache-Aware Scheduling (HPDC 2026)**: up to **7.34× throughput and 8× lower latency** vs SOTA schedulers. [grc.iit.edu listing](https://grc.iit.edu/gnosis/publications/ye-2026-pkas-predictive-kvcache-aware-scheduling-for-81cf/)
- **ICML '26 / NeurIPS '26 KV papers (self-reported on arXiv)**: STAR-KV spotlight (low-rank KV compression), OBCache (layer-wise structured eviction), "The risk of KV cache compression" ([arXiv 2607.01520](https://arxiv.org/abs/2607.01520), minimax risk theory), MoEZip ([arXiv 2610.30206](https://arxiv.org/abs/2610.30206), routing-aware KV compression for MoE), AMS KV ([arXiv 2605.23200](https://arxiv.org/abs/2605.23200)).
- **Characterization and speculative-decoding extras**: SpecStream ([arXiv 2609.33184](https://arxiv.org/abs/2609.33184)), H-Spec ([arXiv 2609.24197](https://arxiv.org/abs/2609.24197), +5.0–13.3% accept length with no drafter KV), RadixFlow ([arXiv 2610.18143](https://arxiv.org/abs/2610.18143)), KVCompass ([arXiv 2610.24179](https://arxiv.org/abs/2610.24179), internet-scale prefix-cache discovery plane), HiState ([arXiv 2610.41508](https://arxiv.org/abs/2610.41508), hierarchical prefix cache for hybrid+recurrent models). Survey: ["From Tensor Buffer to Distributed Memory Hierarchy" (arXiv 2607.02574)](https://arxiv.org/abs/2607.02574) — classifies 30+ KV systems and names 7 missing KV-specific evaluation metrics.
- **SR gadgets and S4-FIFO follow-ups**: >60 OSS libraries now implement SIEVE/S3-FIFO across 18 languages (Harvard Systems Group maintainer tracker).
- **Valkey 8.1.12 / 9.0.8 security releases (Nov 18, 2026)**: use-after-free in client eviction, ACL bypasses — relevant to production cache operators. [valkey.io](https://valkey.io).
- **Memcached 1.6.46 (Nov 28, 2026)** and the 1.6.42 SASL timing side-channel fix in the summer (SUSE CVE-2026-47783 / 47784 patches June 8, 2026). [memcached.org](https://memcached.org/).
- **SPDK v26.09 (Sept 24, 2026)**: NVMe-oF Key-Value namespace support upstream; new `kvmalloc` bdev for in-memory KV backend testing; NVMe per-namespace memory footprint reduced ~50%. Relevant to disaggregated KV-cache target designs. [spdk.io/release/2026/09/24/v26.09_release/](https://spdk.io/release/2026/09/24/v26.09_release/)
- **CXL-shared-memory KV for LLM serving**: TraCT (VT thesis / preprint) 2.6× TTFT reduction, 1.9× peak goodput vs RDMA on multi-turn conversational workload; SAC ([arXiv 2606.19746](https://arxiv.org/abs/2606.19746)) CXL remote DRAM within 1.04–1.64× local DRAM latency.
- **Anthropic Claude Opus 5 / Sonnet 5** (Sonnet 5 June 30, 2026; Opus 5 July 24, 2026): no attention-internals disclosed; Opus 5 uses ~1/7 reasoning tokens of Opus 4.8; Fast mode ~2.5× standard speed. [venturebeat coverage](https://venturebeat.com/orchestration/anthropic-launches-claude-opus-5-a-cheaper-ai-model-for-coding-agents-and-enterprise-workflows).
- **Grok 4.6 (xAI, Aug 14, 2026)**: continued training of Grok 4.5, no attention/KV changes disclosed. [datacamp coverage](https://www.datacamp.com/blog/grok-4-6).

---

## Self-check

Explicit pass against the source list in the task prompt:

- **Frontier AI labs**: Anthropic (Opus 5 / Sonnet 5 — covered, no mechanism disclosed), OpenAI (nothing cache-relevant surfaced in window — confirmed via searches), Google DeepMind / Google Research (TurboQuant via vLLM integration; no new cache paper in window), Meta AI / FAIR (vLLM disaggregation at scale — primary), xAI (Grok 4.6 — covered, no mechanism), Mistral (Large 4 FP8/NVFP4 latent KV via vLLM day-0 — covered), Cohere (no cache-mechanism release in window — confirmed), NVIDIA Research (Nemotron 3 Ultra — primary), Microsoft Research (no distinct in-window cache post found; MAI-Thinking covered pre-window), DeepSeek (V4 + V4.1-Flash — primary), Moonshot / Kimi (K3 — primary), Qwen / Alibaba DAMO (no distinct cache paper in window above model releases), Zhipu / GLM (GLM-5.2 — covered), 01.AI (no in-window cache work surfaced), Apple (no in-window cache work above the May KV-Prediction / SpecMD pair covered in prior report), Amazon Science (no distinct cache post surfaced), Tencent AI Lab (Hy3 / Hy4 — covered), ByteDance Seed (Periodic Weak Spots — primary; MoDA flagged in additional context), Baidu Research (ERNIE 5.5 Flash Base — covered).
- **Inference-stack vendors**: vLLM, SGLang, TensorRT-LLM, Dynamo, llm-d, LMCache, KServe (no in-window release), Red Hat AI, Together AI, Fireworks (Trilogy — primary), Anyscale, Databricks Mosaic (prompt caching entry was pre-window and in prior report), Modal (FA4 FP8 — covered), Replicate / RunPod (no in-window cache post surfaced), CoreWeave (prefix-aware routing — covered), VAST Data, Pure Storage, WEKA — all covered.
- **Storage-system vendor / open-source**: CacheLib (primary), RocksDB (no distinct in-window cache post surfaced), Ceph (no in-window cache post surfaced), MinIO (MemKV follow-ups — additional context), AWS / Azure / Google Cloud storage blogs — covered (Rapid Cache primary, Turso/S3 Express primary), Snowflake / Databricks engineering (no distinct in-window cache blog surfaced).
- **Systems and ML venues**: USENIX FAST '26 (follow-ups + FAST '27 spring — covered), OSDI '26 (primary), ATC '26 (additional context), USENIX Security '26 (HijackKV — primary), SOSP '26 (covered), EuroSys / ASPLOS '26 (follow-ups only, pre-window), SIGCOMM '26, SIGMOD '26, VLDB '26, HotOS '26 (no accepted-list surfaced — gap), HotNets '26 (CFP only surfaced — gap), HotStorage '26, SoCC '26, MLSys '26 (covered in prior report), NeurIPS '26 (self-reported arXiv — additional context), ICLR '26 (follow-ups only), ICML '26 (additional context).
- **arXiv sweep**: cs.DC / cs.OS / cs.AR / cs.CL / cs.LG covered across month prefixes 2606 → 2611; boundary months 2605 and 2612 checked for cross-boundary papers. Several arXiv IDs in the 2610.3xxxx / 2611.xxxx range were flagged inline as needing spot-check.
- **Curated trackers**: Awesome-KV-Cache-Management (github.com/mtuann/llm-serving-papers, github.com/AmberLJC/LLMSys-PaperList, github.com/jjiantong/Awesome-KV-Cache-Optimization) and Hacker News (via hn.algolia) swept; most high-signal items had been surfaced through the venue / vendor passes already.

Known gaps:
- Did not confirm an authoritative HotOS '26 accepted list.
- Did not confirm an authoritative HotNets '26 program.
- Several NeurIPS acceptances are self-reported via arXiv comments and not cross-checked against neurips.cc.
- Numbers for Strata, DirectKV, ECHO, Turbo, Mirage and the FAST '26 papers were drawn from abstracts/aggregator snippets; the full PDFs were not re-read.
- arXiv IDs in search snippets occasionally looked unusual (2611.32295, 2610.41508, 2610.38355) — spot-check before heavy citation.

---

## References

Primary references listed above are kept in-text. Catalog of non-primary and venue-list references:

- OSDI '26 program — [usenix.org/conference/osdi26](https://www.usenix.org/conference/osdi26/)
- SOSP '26 accepted — [sigops.org/s/conferences/sosp/2026/accepted.html](https://sigops.org/s/conferences/sosp/2026/accepted.html)
- ATC '26 accepted — [atc.sigops.org/2026/accepted.html](https://atc.sigops.org/2026/accepted.html)
- SIGCOMM '26 accepted — [conferences.sigcomm.org/sigcomm/2026/accepted/](https://conferences.sigcomm.org/sigcomm/2026/accepted/)
- SoCC '26 program — [acmsocc.org/2026/socc26-program-papers.html](https://acmsocc.org/2026/socc26-program-papers.html)
- SIGMOD '26 papers — [2026.sigmod.org/sigmod_papers.shtml](https://2026.sigmod.org/sigmod_papers.shtml)
- VLDB '26 program — [vldb.org/2026/program.html](https://vldb.org/2026/program.html)
- FAST '26 technical sessions — [usenix.org/conference/fast26/technical-sessions](https://www.usenix.org/conference/fast26/technical-sessions)
- FAST '27 spring accepted — [usenix.org/conference/fast27/spring-accepted-papers](https://www.usenix.org/conference/fast27/spring-accepted-papers)
- Papers.cool OSDI 26 aggregator — [papers.cool/venue/OSDI.2026](https://papers.cool/venue/OSDI.2026)
- Community KV-cache lists — [github.com/mtuann/llm-serving-papers](https://github.com/mtuann/llm-serving-papers), [github.com/AmberLJC/LLMSys-PaperList](https://github.com/AmberLJC/LLMSys-PaperList), [github.com/jjiantong/Awesome-KV-Cache-Optimization](https://github.com/jjiantong/Awesome-KV-Cache-Optimization)
- Prior report — [weekly-cache-report-2026-06-07.md](./weekly-cache-report-2026-06-07.md)
