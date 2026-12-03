# Weekly cache research report — 2026-08-16

Window (UTC): [2026-08-09 12:00, 2026-08-16 12:00).

## Production measurements and empirical studies

### Curvine shares cached prefixes between SageMaker pods

2026-08-12 · AWS and its coauthors pooled node-local NVMe storage for vLLM replicas. A request can recover a prefix written by another pod, even after routing sends it to a cold replica. In their test deployment a cross-node read took about 56 ms for a roughly 1,900-token prompt. [Publisher’s report](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/)

### vToken returns partially empty KV blocks to the allocator

2026-08-13 · Dropping tokens may leave live tokens scattered across blocks that a serving engine still counts as allocated. vToken repacks those tokens asynchronously in vLLM. Against the same eviction policies without repacking, the authors measured 27.2–72.3% fewer retained blocks per request and up to 1.37× throughput under a latency target. [Paper, first version](https://arxiv.org/abs/2608.13263v1)

## Self-check

The AWS entry uses the August 12 test publication. Its cross-pod measurement is distinct from earlier LMCache offload work. Searched paper and venue listings, project and storage posts, lab announcements, and curated trackers. Checked selected items against earlier reports.

## References

- [Curvine shares cached prefixes between SageMaker pods](https://aws.amazon.com/blogs/machine-learning/tiered-kv-cache-for-large-llms-on-amazon-sagemaker-hyperpod-with-curvine/)
- [vToken: Token-Level Virtualization for Reclaimable KV Caches](https://arxiv.org/abs/2608.13263v1)
