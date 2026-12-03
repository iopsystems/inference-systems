# Weekly cache research report — 2026-09-13

Window (UTC): [2026-09-06 12:00, 2026-09-13 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### vLLM tunes for AgentX, an agentic coding benchmark

2026-09-08 · AgentX is SemiAnalysis’s public benchmark of recorded agentic coding sessions. Its traces allow a theoretical prefix-cache hit rate above 96%. The vLLM team supplied the Kimi K3 decode-context-parallelism measurements listed as future work in the [August 9 report](./weekly-cache-report-2026-08-09.md). Fusing computation with writes between GPUs cut per-layer latency about 13% versus the default eight-way implementation (DCP8). Once the batch exceeded three per rank, 16-way expert parallelism with data parallelism (DEP16) scaled better than DCP8. [vLLM blog post](https://vllm.ai/blog/2026-09-08-vllm-agentx)

### vLLM explains when an offloaded block frees GPU memory

2026-09-10 · [vLLM 0.23.0](./weekly-cache-report-2026-06-21.md) introduced object-store offload. This post explains how the tiered design frees a GPU block once its host copy completes, allowing slower storage writes to proceed from host memory. It also benchmarks a local NVMe filesystem tier on two H100s with Qwen3.6-35B-A3B. Beyond 128 multi-turn conversations, the disk tier more than doubled prefill throughput versus GPU-only or CPU offload as their caches filled. [vLLM blog post](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading)

## Academic and idea-forward work

### When does reading KV state from SSD beat recomputation?

2026-09-10 · The py-kvcache authors replayed coding, interactive, and API request traces from Alibaba Cloud Bailian, Alibaba’s model-serving platform. Loading cached prefixes from SSD reduced first-token latency on an RTX 4000 Ada. On an H100, the measured SSD break-even length for Qwen3 4B was 6,203 tokens. The average request was shorter, and GPU memory already held enough prefixes, so SSD loading provided no first-token benefit there. [Paper, first version](https://arxiv.org/abs/2609.11744v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [vLLM x AgentX: Optimizing for Real-World Agentic Serving](https://vllm.ai/blog/2026-09-08-vllm-agentx)
- [Building py-kvcache: A Performance Characterization of External KV Caching for vLLM with NVMe SSDs](https://arxiv.org/abs/2609.11744v1)
- [Tiered KV Cache Offloading in vLLM](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading)
