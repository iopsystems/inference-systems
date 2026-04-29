# PROMPT — How `report.md` was generated

This document captures the originating prompt and the structural decisions that shaped `sota/report.md`. Use it as the starting point if you want to refresh the report, extend a section, or fork it for a different focus.

## Originating prompt

> Create a research report on the latest inference systems available, focusing on:
>
> - SOTA OSS inference projects (e.g. vllm-d, sglang-router, etc) and their capabilities;
> - speculated capabilities of closed source projects such as Anthropic and OpenAI's systems behind their public APIs;
> - separate findings by component, e.g. kernel, scheduler, router, cache management, disaggregation, load balancing, ... focusing on commonly agreed upon boundaries and unsettled areas.
> - emphasize usable systems first, supplemented with notes from research that have yet to be implemented second

## Refinements made during the session

- Output in **Markdown**.
- Lead with a **"Top Projects to Follow"** section (a short, scannable table) before any prose.
- File the document under the **`sota/`** directory.
- Write the report incrementally (section by section) to avoid stream timeouts.

## Structure that emerged

1. **Top Projects to Follow** — short table, by layer, with one-line "why it matters in 2026."
2. **Part I — OSS Inference Systems** — project-by-project capability briefs. Order: engines (vLLM, SGLang, TensorRT-LLM) → control planes (Dynamo, llm-d, AIBrix) → KV/transport (LMCache, Mooncake) → orchestration (Ray Serve, KServe) → edge (llama.cpp/Ollama) → alternates (MAX, Friendli, MLC-LLM, lmdeploy, DeepSpeed-MII).
3. **Part II — By Component** — kernel, scheduler, routing/load balancing, KV cache management, disaggregation, cross-cutting (wide EP, pipeline parallelism, DP attention). Each split into **Settled** vs. **Unsettled**.
4. **Part III — Closed-Source Systems** — Anthropic, OpenAI, Google DeepMind, xAI, Meta. Confidence labels on every claim: **[Confirmed]**, **[Credible]**, **[Speculation]**, **[Rumor]**.
5. **Part IV — Research Ahead of Implementation** — papers and prototypes worth tracking but not yet productized.
6. **Settled vs. Unsettled summary table.**
7. **Sources** — grouped by topic.

## Research methodology

The report was synthesized from four parallel research subagents, each given a self-contained brief:

1. **OSS inference projects** — capability briefs, version numbers, benchmark figures.
2. **Kernels and schedulers** — settled vs. unsettled boundaries with primary-source citations.
3. **Routing, KV cache, disaggregation** — production patterns and recent papers.
4. **Closed-source speculation** — public statements, job postings, post-mortems, partner announcements, with explicit confidence labels.

Web search was used aggressively, with the current year (2026) included in queries to bias toward recent results. The four briefs were then merged into a single report with consistent voice and cross-references.

## Operating notes

- **Confidence-labeling closed-source claims** is non-negotiable. The Part III material includes guesses; readers must be able to tell what's documented from what's inferred.
- **Settled vs. unsettled framing** is more useful than chronological "what's new." The reader's question is usually "should I worry about this in my design?" not "what shipped last month?"
- **Top Projects table goes first** so a reader who only has 60 seconds gets the names and one-line value props.
- **Sources section** is grouped by topic, not by document order. ~150 citations.

## How to refresh

To bring the report up to date in N months:

1. Re-run the four research briefs with the same structure, updating the year in queries.
2. Diff the new findings against the existing **Settled vs. Unsettled summary table**; promote items that have settled, surface new unsettled ones.
3. Update the **Top Projects** table only if a new project has crossed the bar of "if you're picking what to track, this is on the short list" — resist churn.
4. For closed-source providers, re-check job postings, engineering blogs, and recent post-mortems. Update confidence labels if anything has been confirmed.
5. Keep the Part IV "Research Ahead of Implementation" section honest — move items into Part II once they're productized.

## Known limitations

- Closed-source speculation is fragile by construction; treat Part III as a snapshot, not a stable reference.
- Benchmarks cited from vendor blogs are workload- and config-specific; the headline numbers are directional, not reproducible.
- The KV-event-distribution scaling discussion in the report and Q&A intentionally avoids quantitative thresholds — the right approach is to measure with your specific pub/sub or gossip choice rather than rely on rules of thumb.
