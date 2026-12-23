# Weekly cache research report — 2026-12-13

Window (UTC): [2026-12-06 12:00, 2026-12-13 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### Anyscale fits its Claude Code sessions in a self-hosted KV cache

2026-12-10 · Anyscale moved much of its internal Claude Code traffic to GLM-5.3 on 8×B200 nodes. Under tensor parallelism, every GPU held a copy of the same KV cache, so about a dozen sessions filled it. Decode context parallelism splits the cache across GPUs by token position and raised capacity from 2.02 million to 15.4 million tokens per node on the same software image. In a 90-minute test with 40 sessions, the share of prompt tokens served from cache rose from 31–73% to 91–96%, and 2.2× as many requests completed. The new configuration also allowed twice as many concurrent requests, and each result is a single run. A block-size mismatch had silently disabled cache-aware routing while the router still reported that mode. Fixing it raised processed requests by 26% in a 120-session test. [Anyscale blog post](https://www.anyscale.com/blog/migrating-claude-code-traffic)

### Where coding agents lose prefix reuse

2026-12-07 · The authors analyzed 393 production Claude Code sessions from the [AgentX traces](./weekly-cache-report-2026-09-13.md) and public agent traces. With an unlimited per-session cache, the Claude Code traces would miss only 1.2% of main-agent and 3.9% of sub-agent prompt tokens. Capacity matters more: a simulated shared cache of 4 million tokens cut the hit rate from 98% to 59%. Agents that replace old tool output on every turn lose reuse even without evictions. On 5,997 SWE-agent sessions, this trimming lowered the hit rate from 95% to 70%. A router plugin for llm-d batches these edits without changing the agent. On live SWE-bench tasks, it cut prefill per call by 40%, with task success equivalent within ±4.6 points. The authors expect almost no gain on Claude Code traffic, which rarely rewrites its history. [Paper, first version](https://arxiv.org/abs/2612.11419v1)

### Cached context still costs energy on every reply

2026-12-13 · The study measured GPU energy for Qwen3-30B-A3B in vLLM on two H100s, with 16K–240K cached tokens and 256-token replies. Reading the cached history took 0–3% of the energy of prefilling it again. Each 1,000 cached tokens still added about 6 J per call, mostly because decoding attends to them. The total cost of carrying the history was 44% of a fresh read at 16K tokens, 10% at 128K, and 6% at 240K. A flat 10% estimate therefore fits only near 128K. Storing the cache in FP8 saved 17–20% at 64K–240K tokens. The results cover one model and one hardware type. [Paper, first version](https://arxiv.org/abs/2612.20495v1)

## Academic and idea-forward work

### SALT admits whole sessions to prevent cache collapse

2026-12-07 · When too many sessions share a prefix cache, returning turns miss, prefill work grows, and the engine can stay slow after the overload ends. SALT limits active sessions by the KV memory each is expected to hold over its lifetime, and rejects new sessions at their first request. In 23 paired overload runs on one and four GPUs, vLLM’s default scheduler collapsed in 22 and SALT in none. After the overload, SALT completed 6.7× as many turns within latency targets as the default and 33% more than a policy that rejects individual requests by predicted latency. A 56 GiB host-memory tier did not prevent collapse. Workloads were synthetic sessions and replayed GitHub Copilot traces with input lengths scaled to one quarter. [Paper, first version](https://arxiv.org/abs/2612.11196v1)

### Premix evicts KV and recurrent state together

2026-12-10 · A hybrid model can reuse a prefix only when both its KV and a matching recurrent state remain cached. Premix tracks these dependencies in one graph and uses it for eviction, tiering, and scheduling. The authors tested three hybrid models on B200 GPUs, replaying two public agent traces and one from their own computer-use agent with synthesized tokens. With p99 time to first token held to 10 seconds, average throughput was 7.1× that of SGLang, 2.8× that of vLLM, and 3.3× that of Marconi. Premix also closed 59–99% of the gap between vLLM and an offline optimum, measured as time spent recomputing and reloading. The authors found SGLang’s unified memory unstable across workloads and reported its best configuration for each. [Paper, first version](https://arxiv.org/abs/2612.17776v1)

### TileKV cuts repeated cache reads on CPUs

2026-12-07 · CPUs read cached KV far more slowly than GPUs, and existing attention kernels read the same prefix many times per request. TileKV shares each read across a request’s attention work, stores KV in the INT8 format that Intel AMX multiplies directly, and limits each step by its predicted read time. The authors measured goodput as the load at which 90% of requests met their latency targets on a 28-core Xeon Gold 5512U. TileKV reached 48.3× vLLM’s goodput on LooGLE, where vLLM kept evicting documents. When both systems could hold every document, the gain was 1.85–4.12×. Against vLLM with FP8 KV, it was 1.34–2.23× on document and trace workloads. [Paper, first version](https://arxiv.org/abs/2612.12029v1)

## Self-check

Searches covered the arXiv API, GitHub releases, lab, inference, and storage blogs, venue pages, Hugging Face Papers, Hacker News, and curated lists. Checked each entry’s primary source, and searched earlier reports for repeats. The energy study’s submission time (Sunday, 07:05 UTC) falls before the cutoff.

- Unsettled date: [A Large-Scale Characterization of Human-Driven Agentic Workloads](https://arxiv.org/abs/2612.11778v1) reports KV-cache retention from 3.7 months of production traffic. arXiv lists its submission as 2026-11-20, in the [November 22 report’s](./weekly-cache-report-2026-11-22.md) window, but its December identifier suggests it became public later. No earlier report covers it, and it is left out here.
- Direct requests failed for the Red Hat developer, Snowflake, Pure Storage/Everpure, Microsoft Research, Azure storage, xAI, and Uber sites. Domain-restricted searches found nothing dated in this window for the sites they covered. The FAST ’27 and NSDI ’27 accepted-paper pages were not available.
- Listing pages for Qwen, ByteDance Seed, CoreWeave, Fireworks, Together AI, and MinIO gave few or no readable dates, and the AWS machine learning feed did not reach back to this week.

## References

- [Migrating our Claude Code traffic from Opus to self-hosted GLM](https://www.anyscale.com/blog/migrating-claude-code-traffic)
- [Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover](https://arxiv.org/abs/2612.11419v1)
- [What It Costs to Remember: The Energy of Cached Context in LLM Agents](https://arxiv.org/abs/2612.20495v1)
- [SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload](https://arxiv.org/abs/2612.11196v1)
- [Premix: Towards Optimal Caching for Hybrid LLM Serving](https://arxiv.org/abs/2612.17776v1)
- [Rearchitecting the KV Cache for On-CPU LLM Serving](https://arxiv.org/abs/2612.12029v1)
