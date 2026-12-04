# Weekly cache research report — 2026-10-18

Window (UTC): [2026-10-11 12:00, 2026-10-18 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### vLLM pushes KV blocks directly to the decode worker

2026-10-14 · The decode worker reserves memory while the prompt is still being processed. The prefill worker then writes KV blocks directly there, removing a router round trip from the handoff. In pull mode the decode worker initiates the transfer after prefill. In a two-node Qwen3-32B test on AWS with decode-side prefix caching disabled, 16K-token inputs at eight queries per second took about 540 ms to first token in push mode versus 1,744 ms in pull mode. [vLLM blog post](https://vllm.ai/blog/2026-10-14-nixl-push-connector)

## Academic and idea-forward work

### Range keeps small reuse units from becoming small storage reads

2026-10-15 · Range groups storage work so an engine can restore fine-grained KV objects directly to GPU memory. In a fixed 6 GiB restore, median time to first token stayed between 1.79 and 1.80 seconds as object count varied 32-fold. The tuned in-process LMCache baseline rose from 2.12 to 3.01 seconds. [Paper, first version](https://arxiv.org/abs/2610.21241v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Push-Based KV Transfer to Improve TTFT and TPOT for Disaggregated Inference in vLLM](https://vllm.ai/blog/2026-10-14-nixl-push-connector)
- [Range: Decoupling KV-Cache Reuse Granularity from Storage Work](https://arxiv.org/abs/2610.21241v1)
