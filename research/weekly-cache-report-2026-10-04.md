# Weekly cache research report — 2026-10-04

Window (UTC): [2026-09-27 12:00, 2026-10-04 12:00). Entry dates are the cited arXiv versions’ submission dates.

## Academic and idea-forward work

### EpiKV explains why reasoning runs exhaust their token budget

2026-09-27 · The [June 28 report](./weekly-cache-report-2026-06-28.md) gave EpiKV’s original MATH-500 result. Version 2, also posted June 28, kept the result and received no separate entry. The version 3 abstract drops the MATH-500 score. Version 3 traces much of the accuracy loss under eviction to generations that loop until the length limit. Version 3 retains the hidden-state signal. At eviction time it also compares recent queries with cached keys, obtaining the second signal without constructing the full attention matrix. The v3 abstract reports matching or beating the strongest attention-based eviction baselines in vLLM without giving a numerical margin. [Revised paper, version 3](https://arxiv.org/abs/2606.26472v3)

### Reusing KV state on a mobile inference processor

2026-09-28 · A static execution graph makes variable-length cached spans awkward to reuse. The authors group spans to limit padding and overlap loading keys and reapplying their positional rotation with execution on the mobile neural processor. They tested Qwen3-1.7B and Qwen3-4B and two Llama 3.2 models across phones including the Xiaomi 15 Pro. On HotpotQA, time to first token fell 32–56% across the tested model–device pairs relative to ExecuTorch without cache reuse. [Paper, first version](https://arxiv.org/abs/2609.34727v1)

### SparseEngine resumes decoding after KV eviction

2026-09-30 · SparseEngine’s Chain Cache keeps compacted KV state so the next turn of an agent conversation can resume after eviction. Gasai replays recorded agent outputs and simulates tool waits. On Qwen3-30B-A3B FP8, SnapKV with an 8K-token budget and Chain Cache finished 2.24× faster than the full-attention baseline. The memory savings let the authors run 72 requests concurrently versus 32 in the baseline. Gasai measures runtime only and does not isolate Chain Cache’s share of the speedup. In separate SWE-bench Lite quality tests, SnapKV with Chain Cache resolved 8.3% of tasks on Qwen3 versus 5.3% with full attention. [Paper, first version](https://arxiv.org/abs/2609.39068v1)

## Self-check

EpiKV v3 was submitted September 27 at 16:54 UTC, after that day’s noon cutoff. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [EpiKV: Epiphany-Aware KV Cache Eviction Without the Attention Matrix (v3)](https://arxiv.org/abs/2606.26472v3)
- [Dynamic Flow, Static Graph: KV Cache Reuse for Efficient LLM Serving on Mobile NPUs](https://arxiv.org/abs/2609.34727v1)
- [SparseEngine: Sparse-First Inference Engine](https://arxiv.org/abs/2609.39068v1)
