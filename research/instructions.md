# Weekly cache research digest

Write for engineers who want to know what changed in distributed caching, key-value (KV) caching for LLM inference, other inference caches, and storage-system caches. A submission, release, or engineering post qualifies when it introduces a mechanism, a measurement, or a deployment result that changes what an engineer can build or evaluate.

## Determine which reports are due

1. Find the latest Sunday at 12:00 UTC that has already passed (include the cutoff if running exactly at noon). Use an earlier cutoff if the request specifies one.
2. Read the merged reports in `research/`. Start after the requested baseline cutoff, or after the last merged cutoff in the uninterrupted weekly sequence. For this series the historical baseline is 2026-06-07. List each subsequent Sunday through the requested endpoint. Skip cutoffs with a merged report. If a later report exists beyond a gap, fill the gap and check that later report for duplicate items. If no cutoff is due, stop.
3. Process the missing cutoffs oldest first. For cutoff S, write `research/weekly-cache-report-YYYY-MM-DD.md` dated S. Its window is **[S − 7 days at 12:00 UTC, S at 12:00 UTC)**. For example, a release published at 12:00 UTC on June 14 belongs in the June 21 report.
4. Before creating a draft, check existing draft work for the same cutoff and reuse its verified findings. For each new week, check the reports already written in the batch as well as the merged reports. Propose all missing files together in one draft PR. An unmerged draft supplies leads but cannot advance the merged baseline.

## Search and select

Search the whole week, including both Sundays. Check adjacent months at month boundaries. Use these sources:

- **Research and model labs.** Anthropic, OpenAI, Google DeepMind and Google Research, Meta AI/FAIR, xAI, Mistral, Cohere, NVIDIA Research, Microsoft Research, DeepSeek, Moonshot/Kimi, Alibaba/Qwen/DAMO, Zhipu/GLM, 01.AI, Apple, Amazon Science, Tencent AI Lab, ByteDance Seed, and Baidu Research. Look for a disclosed change to attention, cache representation, or reuse in model releases.
- **Inference systems.** Check releases and engineering posts from vLLM, SGLang/LMSYS, TensorRT-LLM, Dynamo, FlashInfer, llm-d, LMCache, KServe, Red Hat AI, Together AI, Fireworks, Anyscale, Databricks Mosaic, Modal, Replicate, RunPod, and CoreWeave.
- **Storage and distributed systems.** Check CacheLib, RocksDB, Ceph, MinIO, VAST Data, Pure Storage/Everpure, WEKA, Cloudflare, the AWS, Azure, and Google Cloud storage blogs, and Snowflake and Databricks engineering.
- **Papers and proceedings.** Search arXiv cs.DC, cs.OS, cs.AR, cs.CL, and cs.LG. Check programs and proceedings for FAST, OSDI, ATC, USENIX Security, SOSP, EuroSys, ASPLOS, SIGCOMM, SIGMOD, VLDB, HotOS, HotNets, HotStorage, SoCC, MLSys, NeurIPS, ICLR, and ICML.
- **Discovery.** Check Hugging Face Papers, Hacker News, and curated lists such as Awesome-KV-Cache-Optimization, llm-serving-papers, and LLMSys-PaperList. Follow leads to the authors, release publisher, venue, or operator.

Verify the date and claim on the primary source. Use the first public version for a paper (arXiv v1 if it appeared there first), the published release timestamp for a release, and the publisher's byline date for a post. If a date falls on Sunday, resolve the time and timezone before assigning it. If the evidence cannot distinguish the two weeks, record the gap in the self-check and leave the item out.

Search all earlier reports for the title, project, arXiv ID or DOI, release tag, and alternate names. A conference appearance of an existing preprint counts only if it adds a result. Cite the version that supplied the result. If a later version materially changes a headline result or adds a relevant evaluation, cover the change in the week of that revision and link the earlier report. Keep the earlier figures attributed to their original version. Wording changes alone do not qualify.

Rank eligible items by novelty of the mechanism or measurement, then likely systems impact, then evidence of runtime efficiency on a realistic workload. Aim for about five main entries. Use fewer when the evidence warrants it. Give priority to production measurements and empirical studies. Distinguish trace replay, hardware benchmarks, simulation, and analysis from live deployment.

## Write and check each week

Open with the cutoff and both UTC window endpoints. Label entry dates as source publication dates. Use **Production measurements and empirical studies** for deployments, releases, and studies whose main contribution is measuring how an existing system behaves. Use **Academic and idea-forward work** when the main contribution is a proposed method or prototype, including evaluations that use real hardware or production traces. Use only sections with entries. Put lower-priority dated findings under **Additional context** if needed. A quiet week still gets a dated file stating “No qualifying items.”

For each entry, give its publication date, link the primary source in the text, explain what changed and why it matters, and describe the runtime evidence. Attribute results and name the workload, baseline, and limits needed to interpret them. Say when the source measures only accuracy or offers no performance benchmark.

End with **Self-check** and **References**. In the self-check, record the source families searched, name inaccessible sources or unresolved dates, and verify the cutoff, prior coverage, and follow-up links. Repeat each entry's primary link in References. Before submitting a batch, compare the filenames with the enumerated cutoffs and check that each week's end equals the next week's start.
