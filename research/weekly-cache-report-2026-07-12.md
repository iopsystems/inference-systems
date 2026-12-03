# Weekly cache research report — 2026-07-12

Window (UTC): [2026-07-05 12:00, 2026-07-12 12:00).

## Production measurements and empirical studies

### Netpreme measures a dedicated memory tier for SGLang HiCache

2026-07-08 · Netpreme connected X-Mem to SGLang’s hierarchical prefix cache. On prompts with heavily reused prefixes, its test reports a 6.7× first-token latency improvement over host DRAM. This is new hardware evidence for the [HiCache capability covered June 14](./weekly-cache-report-2026-06-14.md). [Publisher’s report](https://www.lmsys.org/blog/2026-06-27-netpreme-xmem/)

## Academic and idea-forward work

### KVpop learns which reasoning tokens to keep

2026-07-06 · KVpop trains an eviction scorer against the attention tokens receive later in the sequence. One variant waits several decoding steps before deciding what to discard. On AIME and HMMT reasoning tasks with Qwen3-4B, the authors report 98% of full-attention performance at 75% cache compression. The reported comparison measures reasoning quality. [Paper, first version](https://arxiv.org/abs/2607.05061v1)

## Self-check

Netpreme dates its post July 8. The June date in its URL would place the measurement two reports too early. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [KVpop -- Key-Value Cache Compression with Predictive Online Pruning](https://arxiv.org/abs/2607.05061v1)
- [Netpreme measures a dedicated memory tier for SGLang HiCache](https://www.lmsys.org/blog/2026-06-27-netpreme-xmem/)
