# Weekly cache research report — 2026-09-13

Window (UTC): [2026-09-06 12:00, 2026-09-13 12:00).

## Production measurements and empirical studies

### AgentX stresses prefix reuse under concurrent agent traffic

2026-09-08 · The [August 9 report](./weekly-cache-report-2026-08-09.md) covered partitioning KV state across GPUs. The vLLM team now measures that trade-off on AgentX, where it reports a prefix-cache hit rate above 96%. At larger multi-node configurations the communication cost of sharding attention can outweigh the saved compute. [Publisher’s report](https://vllm.ai/blog/2026-09-08-vllm-agentx)

### When does reading KV state from SSD beat recomputation?

2026-09-10 · The py-kvcache authors compared vLLM cache paths under repeated prefixes and replayed a Bailian trace. Offloading helped first-token latency on the weaker GPU. On an H100, the average request was below the break-even length and GPU memory already retained enough prefixes. The same trace therefore supported different admission decisions on different hardware. [Paper, first version](https://arxiv.org/abs/2609.11744v1)

### vLLM explains when an offloaded block frees GPU memory

2026-09-10 · The [June 21 release](./weekly-cache-report-2026-06-21.md) introduced object-store offload. The new design post explains the transfer order. A completed copy to host memory frees the GPU block while slower writes proceed from the host copy. On restore, vLLM waits for the data in host memory before allocating a GPU destination. [Publisher’s report](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading)

## Self-check

The September 10 sources test different parts of offloading. One documents block ownership and the other measures the SSD break-even point. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [AgentX stresses prefix reuse under concurrent agent traffic](https://vllm.ai/blog/2026-09-08-vllm-agentx)
- [Building py-kvcache: A Performance Characterization of External KV Caching for vLLM with NVMe SSDs](https://arxiv.org/abs/2609.11744v1)
- [vLLM explains when an offloaded block frees GPU memory](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading)
