# Weekly cache research report — 2026-08-16

Window (UTC): [2026-08-09 12:00, 2026-08-16 12:00). Entry dates give the source’s publication date (arXiv submission for preprints, publisher’s date for posts and announcements).

## Production measurements and empirical studies

### Curvine shares cached prefixes between SageMaker pods

2026-08-12 · The authors used Curvine, a distributed cache filesystem, to pool node-local NVMe storage for vLLM replicas on Amazon SageMaker HyperPod. A request can recover a prefix written by another pod, even after routing sends it to a cold replica. In their test deployment a cross-node read took about 56 ms for a roughly 1,900-token prompt. [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/)

## Academic and idea-forward work

### vToken returns partially empty KV blocks to the allocator

2026-08-13 · Dropping tokens may leave live tokens scattered across blocks that a serving engine still counts as allocated. vToken repacks those tokens asynchronously in vLLM. Against the same eviction policies without repacking, the authors measured 27.2–72.3% fewer retained blocks per request and up to 1.37× throughput under a latency target. [Paper, first version](https://arxiv.org/abs/2608.13263v1)

## Self-check

Indexed searches covered arXiv, venue programs, project and vendor posts, lab announcements, and curated lists. Individual sites may have unindexed material. Checked primary links and earlier coverage for repeats.

## References

- [Tiered KV cache for large LLMs on Amazon SageMaker HyperPod with Curvine](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/)
- [vToken: Token-Level Virtualization for Reclaimable KV Caches](https://arxiv.org/abs/2608.13263v1)
