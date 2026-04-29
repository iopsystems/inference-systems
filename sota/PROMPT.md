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

## Monthly refresh playbook

The report is intended to be refreshed **monthly**. The cadence is short enough that most months produce small deltas; the goal is steady upkeep, not a yearly rewrite.

### Inputs to scan every month

Treat these as the standing watchlist. Spend ~15–30 minutes per source:

- **Engine release notes (last month):** vLLM, SGLang, TensorRT-LLM, lmdeploy, MAX, llama.cpp. Extract any new feature flag, kernel, or scheduler change.
- **Control-plane release notes:** Dynamo, llm-d, AIBrix, KServe, Ray Serve. Extract version bumps, new CRDs, new routing policies.
- **KV / transport:** LMCache, Mooncake, NIXL release notes; vLLM connector PRs; new storage backends.
- **Engineering blogs (last month):** vLLM blog, LMSYS/SGLang blog, NVIDIA Developer blog, Red Hat Developer, Google Cloud blog, AWS ML blog, Anyscale, Together, Fireworks, BentoML, Character.AI, Modular.
- **Conferences with proceedings dropping recently:** MLSys, OSDI, NSDI, SOSP, ASPLOS, EuroSys, ATC, FAST. Check the most recent proceedings and any pre-prints from accepted papers.
- **Closed-source provider signals:** Anthropic / OpenAI / Google / xAI / Meta blogs and changelogs. Skim job postings on their boards (filter to "inference", "serving", "kernels", "platform"). Check status pages for outage post-mortems.
- **arXiv (cs.DC, cs.LG):** filter for "LLM serving", "KV cache", "disaggregation", "speculative decoding", "MoE inference". The signal-to-noise is poor; rely on subagents to do the first pass.

### Monthly checklist

1. **Diff the engine + control-plane release notes** against the report's project sections (Part I). If a project has a new major version with material changes, update its bullets. If a new project has appeared and looks like it might cross the "Top Projects" bar, note it but don't promote yet — wait one more cycle to see if it sticks.
2. **Promote/demote in the Settled vs. Unsettled table (Part II).** If something previously "Unsettled" has converged across at least two of the major engines, move it to "Settled." If a new contention has emerged (e.g., a new format war, a new kernel debate), add it to "Unsettled."
3. **Re-check closed-source speculation (Part III).** Look for confirmations that flip a claim from `[Speculation]` → `[Credible]` or `[Credible]` → `[Confirmed]`. Don't downgrade unless something is actively contradicted; just date-stamp.
4. **Sweep Part IV "Research Ahead of Implementation."** Anything that was research-stage and has now landed in vLLM/SGLang/TRT-LLM/Dynamo gets moved into Part II. Keep the section short — drop items that have been there for >6 months without uptake.
5. **Top Projects table:** edit only if a project has crossed (or fallen off) the "what to track" bar. Aim for ≤1 change per month. Resist churn.
6. **Sources section:** add new citations next to existing ones in the right topic group; do not reshuffle. If a source is dead, replace with the canonical alternative.
7. **Date-stamp the report.** Update the "April 2026" header in `sota/report.md` to the current month. This is the single most important signal that a refresh actually happened.

### How to run the refresh

The report was synthesized from four parallel research subagents (see "Research methodology"). For monthly refresh:

- Re-use the same four briefs, but **constrain each agent to "what's changed since [last refresh date]"** — pass the prior report as context and ask for a delta.
- Each agent should return a concise change list (added, modified, deprecated), not a full rewrite.
- Apply changes to `sota/report.md` as small, targeted edits — preserve section structure and ordering.

### What not to do

- Don't rewrite settled sections; only patch them.
- Don't add a new project to the Top Projects table the same month it ships v0.1 — give it one cycle to prove it's not vaporware.
- Don't expand Part III speculation without new evidence; closed-source claims drift fast and unsupported additions erode trust in the whole section.
- Don't let the Sources list grow without bound — if a citation is superseded by a newer canonical source, replace rather than append.

### Refresh log

Append one line per refresh below — month, summary of changes, who/what ran it.

| Month | Summary | Refreshed by |
|---|---|---|
| 2026-04 | Initial report. | Claude (initial synthesis from 4 research subagents). |

## Known limitations

- Closed-source speculation is fragile by construction; treat Part III as a snapshot, not a stable reference.
- Benchmarks cited from vendor blogs are workload- and config-specific; the headline numbers are directional, not reproducible.
- The KV-event-distribution scaling discussion in the report and Q&A intentionally avoids quantitative thresholds — the right approach is to measure with your specific pub/sub or gossip choice rather than rely on rules of thumb.
