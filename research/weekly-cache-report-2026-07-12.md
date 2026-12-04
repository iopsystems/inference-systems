# Weekly cache research report — 2026-07-12

Window (UTC): [2026-07-05 12:00, 2026-07-12 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### Netpreme measures a dedicated memory tier for SGLang HiCache

2026-07-08 · Netpreme's X-Mem is a rack memory node that GPUs reach peer to peer. In a post on the LMSYS blog, Netpreme connected it to SGLang's hierarchical prefix cache (HiCache) as a KV tier. In Netpreme's single-request test with GPU prefix caching disabled, time to first token was up to about 6.7× lower than with HiCache's host-DRAM tier. Netpreme compared storage tiers using Qwen3-30B-A3B-Instruct-2507-FP8 on one H100-class GPU. The [June 14 report](./weekly-cache-report-2026-06-14.md) covered a separate change to HiCache defaults for hybrid models. [Netpreme post on the LMSYS blog](https://www.lmsys.org/blog/2026-06-27-netpreme-xmem/)

## Academic and idea-forward work

### KVpop learns which reasoning tokens to keep

2026-07-06 · KVpop trains an eviction scorer against the attention tokens receive later in the sequence. One variant waits several decoding steps before deciding what to discard. On AIME and HMMT reasoning tasks with Qwen3-4B, the authors report 98% of full-attention performance at 75% cache compression. The reported comparison measures reasoning quality. [Paper, first version](https://arxiv.org/abs/2607.05061v1)

## Self-check

Netpreme’s byline dates the post July 8 despite the June date in its URL. Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [KVpop -- Key-Value Cache Compression with Predictive Online Pruning](https://arxiv.org/abs/2607.05061v1)
- [Accelerating SGLang HiCache with Netpreme X‑Mem™ MPU](https://www.lmsys.org/blog/2026-06-27-netpreme-xmem/)
