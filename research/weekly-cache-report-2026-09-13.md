# Weekly cache research report — 2026-09-13

Window (UTC): [2026-09-06 12:00, 2026-09-13 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### vLLM tunes for AgentX, an agentic coding benchmark

2026-09-08 · AgentX is SemiAnalysis's public benchmark built from recorded agentic coding sessions. Its traces allow a theoretical prefix-cache hit rate above 96%. The vLLM team reports its optimizations for this benchmark, including Kimi K3 runs with decode context parallelism, which the [August 9 report](./weekly-cache-report-2026-08-09.md) covered as a way to stop duplicating KV across GPUs. At larger multi-node sizes, the post finds that the communication cost of sharded attention outweighs the compute it saves. [vLLM blog post](https://vllm.ai/blog/2026-09-08-vllm-agentx)

### vLLM explains when an offloaded block frees GPU memory

2026-09-10 · [vLLM 0.23.0](./weekly-cache-report-2026-06-21.md) introduced object-store offload. The new design post explains the transfer order. A completed copy to host memory frees the GPU block while slower writes proceed from the host copy. On restore, vLLM waits for the data in host memory before allocating a GPU destination. [vLLM blog post](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading)

## Academic and idea-forward work

### When does reading KV state from SSD beat recomputation?

2026-09-10 · The authors replayed coding, interactive, and API request traces from Alibaba Cloud Bailian. Loading cached prefixes from SSD reduced first-token latency on an RTX 4000 Ada. On an H100, more prefixes fit in GPU memory and the average request was shorter than the measured SSD break-even length of 6,203 tokens for Qwen3 4B. The same trace therefore supported different admission decisions on different hardware. [Paper, first version](https://arxiv.org/abs/2609.11744v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [vLLM x AgentX: Optimizing for Real-World Agentic Serving](https://vllm.ai/blog/2026-09-08-vllm-agentx)
- [Building py-kvcache: A Performance Characterization of External KV Caching for vLLM with NVMe SSDs](https://arxiv.org/abs/2609.11744v1)
- [Tiered KV Cache Offloading in vLLM](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading)
