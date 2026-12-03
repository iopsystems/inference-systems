# Weekly cache research report — 2026-11-08

Window (UTC): [2026-11-01 12:00, 2026-11-08 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### Supermicro publishes a persistent KV storage design

2026-11-05 · Supermicro, IBM, and NVIDIA combined Supermicro storage servers, IBM Storage Scale, and NVIDIA Dynamo so KV cache is shared across GPU nodes and clusters. The [April 21 report](./weekly-cache-report-2026-04-21.md) covered other Dynamo partners, including VAST Data with CoreWeave and LMCache. The November announcement introduces the Supermicro and IBM design. In joint Supermicro–NVIDIA tests on an unnamed 120-billion-parameter model, the vendors report up to 56× faster time to first token at 130,000-token prompts than without a KV cache. The press release gives no absolute latencies and defers details to an IBM Redbook. [Supermicro press release](https://ir.supermicro.com/news/news-details/2026/Supermicro-Launches-KV-Cache-Solution-with-IBM-and-NVIDIA-Demonstrating-Significant-Inference-Performance-Benefits/default.aspx)

### Session completion distinguishes dead state from an idle prefix

2026-11-06 · A long pause can mean that a session will return or that its private state will never be used again. The authors characterized 11 production and public traces covering 15 workloads. Across seven workloads, the 90th percentile of gaps within sessions gave a pooled idle timeout of 253 seconds. Setting that percentile separately for each workload retained 22% more within-session hits on Qwen To-C and 21% more on Qwen Code. It reduced dead state by 40% on τ²-Airline and 32% on τ²-Retail. The two measures did not improve together on every workload. They propose exposing workload, session, and completion signals to the storage layer. [Paper, first version](https://arxiv.org/abs/2611.10178v1)

## Academic and idea-forward work

### SeKV measures transfers as well as GPU residency

2026-11-04 · The [July 5 report](./weekly-cache-report-2026-07-05.md) covered SeKV’s first memory measurements. The revision compares its selective reconstruction with ShadowKV and reports one third as much data transferred per decoding step. At 128K context the authors report half the peak GPU memory and one third less total memory than full KV caching. [Revised paper, version 2](https://arxiv.org/abs/2606.31145v2)

### MORTIS uses program variables to predict prefix reuse

2026-11-05 · A compiler can see which prompt components different calls share and when a component goes out of scope. MORTIS uses that information to reorder prompts and guide eviction and prefetch. The authors ran four agents with Qwen3-32B-AWQ on one A40 for fact checking (HoVer), coding (HumanEval), tool use (BFCL), and financial analysis (FinanceBench). Across workloads and concurrency levels, jobs finished 1.45× faster and throughput rose 1.49× over SGLang (geometric means). The largest speedups were 1.99× and 1.97×, respectively. [Paper, first version](https://arxiv.org/abs/2611.08638v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Supermicro Launches KV Cache Solution with IBM and NVIDIA Demonstrating Significant Inference Performance Benefits](https://ir.supermicro.com/news/news-details/2026/Supermicro-Launches-KV-Cache-Solution-with-IBM-and-NVIDIA-Demonstrating-Significant-Inference-Performance-Benefits/default.aspx)
- [MORTIS: Compiler-Guided KV-Cache Management for LLM Agent Programs](https://arxiv.org/abs/2611.08638v1)
- [The Storage View Of KV Cache: Characterizing Cache Behavior Across LLM Workloads](https://arxiv.org/abs/2611.10178v1)
- [SeKV: Resolution-Adaptive KV Cache with Hierarchical Semantic Memory for Long-Context LLM Inference (v2)](https://arxiv.org/abs/2606.31145v2)
