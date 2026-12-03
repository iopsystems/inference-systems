# Weekly cache research report — 2026-08-16

Window (UTC): [2026-08-09 12:00, 2026-08-16 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### Curvine shares cached prefixes between SageMaker pods

2026-08-12 · The authors used Curvine, a distributed cache filesystem, to pool node-local NVMe storage for vLLM replicas on Amazon SageMaker HyperPod. A request can recover a prefix written by another pod, even after routing sends it to a cold replica. One replica loaded all 1,925 cached tokens from another node in 56 ms. In a separate Qwen2-7B-Instruct benchmark on two A10G GPUs, a 2,500-token prompt took 774 ms to reach the first token with cold prefill and 287 ms with cross-node reuse. At 500 tokens the two paths took about the same time. [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/)

## Academic and idea-forward work

### vToken returns partially empty KV blocks to the allocator

2026-08-13 · Dropping tokens may leave live tokens scattered across blocks that a serving engine still counts as allocated. vToken repacks those tokens asynchronously in vLLM. The authors tested H2O, Scissorhands, and random eviction on ShareGPT and LongBench with Mistral-7B and Llama-3.1-8B on one H100. They report 27.2–72.3% fewer retained blocks per request than with the same policies without repacking (Naive-Evict). On ShareGPT with Llama-3.1-8B and random eviction, throughput rose 37% under a 95th-percentile latency limit set 5% above Naive-Evict’s at eight concurrent requests. [Paper, first version](https://arxiv.org/abs/2608.13263v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Tiered KV cache for large LLMs on Amazon SageMaker HyperPod with Curvine](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/)
- [vToken: Token-Level Virtualization for Reclaimable KV Caches](https://arxiv.org/abs/2608.13263v1)
