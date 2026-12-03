# Weekly cache research report — 2026-11-08

Window (UTC): [2026-11-01 12:00, 2026-11-08 12:00).

## Production measurements and empirical studies

### Supermicro publishes a persistent KV storage design

2026-11-05 · Supermicro, IBM, and NVIDIA paired IBM Storage Scale with Dynamo so inference workers can recover reusable context from shared storage. The design extends the [Dynamo partner deployments covered in April](./weekly-cache-report-2026-04-21.md) with a Supermicro storage configuration. The vendors describe the benefits of keeping context available beyond GPU memory. [Publisher’s report](https://ir.supermicro.com/news/news-details/2026/Supermicro-Launches-KV-Cache-Solution-with-IBM-and-NVIDIA-Demonstrating-Significant-Inference-Performance-Benefits/default.aspx)

### MORTIS uses program variables to predict prefix reuse

2026-11-05 · A compiler can see which prompt components different calls share and when a component goes out of scope. MORTIS uses that information to reorder prompts and guide eviction and prefetch. Against SGLang, the authors measured geometric-mean speedups of 1.45× in job completion and 1.49× in throughput. [Paper, first version](https://arxiv.org/abs/2611.08638v1)

### Session completion distinguishes dead state from an idle prefix

2026-11-06 · A long pause can mean that a session will return or that its private state will never be used again. The authors compared retention policies on traces and found that workload-specific recurrence estimates reduced dead state by up to 40%. They propose exposing workload, session, and completion signals to the storage layer. [Paper, first version](https://arxiv.org/abs/2611.10178v1)

## Self-check

Both preprints appeared in the first week of November. Supermicro published its storage announcement November 5. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [Supermicro publishes a persistent KV storage design](https://ir.supermicro.com/news/news-details/2026/Supermicro-Launches-KV-Cache-Solution-with-IBM-and-NVIDIA-Demonstrating-Significant-Inference-Performance-Benefits/default.aspx)
- [MORTIS: Compiler-Guided KV-Cache Management for LLM Agent Programs](https://arxiv.org/abs/2611.08638v1)
- [The Storage View Of KV Cache: Characterizing Cache Behavior Across LLM Workloads](https://arxiv.org/abs/2611.10178v1)
