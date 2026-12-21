---
title: "AtomisticSkillsBenchmark v0.2: with/without-skills uplift and the audit of its own historical results"
canonical_url: "https://github.com/learningmatter-mit/AtomisticSkillsBenchmark"
author_or_publisher: "Learning Matter group, MIT (AtomisticSkills maintainers)"
publication_date: "2026-11-27"
discovered_via: "Linked from the AtomisticSkills repository"
alert_topic: "AI testing; agent benchmarks; evaluation integrity"
reviewed_at: "2026-12-21"
source_type: "Benchmark repository (Apache-2.0), public leaderboard and audit notes"
relevance: "high"
evidence_quality: "low-medium for the size of the uplift; high as a documented case of benchmark-integrity failures and their disposition"
related_tracks: ["Test Authority", "agentic systems", "scientific research harness", "Diderot"]
related_concepts: ["paired ablation", "hidden verifier", "oracle run", "answer leakage", "reference error", "tolerance sensitivity", "task-version drift", "preregistered trial manifest"]
retention_verdict: "retain"
---

# Source note

## Source coordinates

| Object | Immutable coordinate | Retrieved |
|---|---|---|
| Benchmark repository (VERSION 0.2) | [`learningmatter-mit/AtomisticSkillsBenchmark@23e5f0a`](https://github.com/learningmatter-mit/AtomisticSkillsBenchmark/tree/23e5f0a8c5da26ba0f7a550b0ad19827678937b6) (`main`, 2026-12-06) | 2026-12-20 |
| Leaderboard, v0.2 historical regrade | [`gh-pages@2a5219a`](https://github.com/learningmatter-mit/AtomisticSkillsBenchmark/blob/2a5219a7825721f3aeba703078b323ff0e86c597/index.html) (2026-11-27), `index.html` | 2026-12-20 |
| Audit notes (Issue 1) | [`docs/issue-1/README.md@23e5f0a`](https://github.com/learningmatter-mit/AtomisticSkillsBenchmark/blob/23e5f0a8c5da26ba0f7a550b0ad19827678937b6/docs/issue-1/README.md) | 2026-12-20 |
| Toolkit commit used in task images and with-skill runs | `AtomisticSkills@10048cca1b5e34da182e02fded5cd622151001bc` (`mof-dac-screening`: `9e990c0`) | — |

## Central contribution

The benchmark measures how much a skill library helps terminal agents. It has 31 [Harbor](https://harborframework.com) tasks (7 chemistry, 7 drug discovery, 2 machine learning, 15 materials science). Each task has a natural-language instruction, a Docker environment, a reference solution and a verifier that runs in a separate container without network access. Every task runs in two modes on the same environment: without skills, and with the AtomisticSkills skill documents mounted. An `oracle` run of the reference solution must score 1.0. Its most transferable contribution is the published audit of its own historical results.

## What the source actually provides

Source-derived facts (leaderboard at the `gh-pages` coordinate): 7 models and 558 runs. The mean per-model pass rate rises from 74.0% without skills to 92.0% with skills, and every model improves, by +9.7 to +25.8 points. Six models were sampled at k=1 (31 trials per condition) and one at k=3. The largest gain is for the open-weight Qwen3.8-27B (51.6% → 77.4%). Skills reduce mean output tokens for every model, by 2.9% to 57.0%. The table is labelled a v0.2 historical regrade of the original cohort, not a measurement on the revised tasks.

| Model (runner) | k | No skills | With skills | Δ points | Output tokens, with / no |
|---|---|---|---|---|---|
| GPT-5.6 Sol (codex) | 1 | 83.9% (26/31) | 96.8% (30/31) | +12.9 | 11.0k / 11.4k |
| Gemini 3.7 Flash (terminus-2) | 1 | 80.6% (25/31) | 100.0% (31/31) | +19.4 | 17.4k / 22.9k |
| Claude Opus 5 (terminus-2) | 1 | 80.6% (25/31) | 100.0% (31/31) | +19.4 | 10.1k / 23.5k |
| GLM-5.3 Flash (terminus-2) | 1 | 77.4% (24/31) | 87.1% (27/31) | +9.7 | 40.8k / 63.2k |
| GPT-5.6 Luna (codex) | 3 | 73.1% (68/93) | 95.7% (89/93) | +22.6 | 11.2k / 13.0k |
| DeepSeek V4 Flash (terminus-2) | 1 | 71.0% (22/31) | 87.1% (27/31) | +16.1 | 60.5k / 78.0k |
| Qwen3.8-27B (codex) | 1 | 51.6% (16/31) | 77.4% (24/31) | +25.8 | 110.6k / 155.1k |

Source-derived facts (audit notes, Issue 1). The maintainers matched 54 displayed records (18 per task, three tasks) to saved trials *post hoc*, not against a preregistered trial manifest. They found:

- **Answer leakage (NIST JANAF).** All 18 original prompts disclosed the two graded values. The scores are kept but marked as disclosed in the prompt and are not counted as evidence of independent retrieval.
- **Wrong reference (electrochemical window).** The original reference evaluated the lowest-energy entry with the target's formula rather than the supplied structure. The corrected reference now targets the supplied structure itself and is computed against 95 frozen competing structures with a pinned model checkpoint and two independent calculations of the voltage bounds.
- **Tolerance sensitivity (same task).** Regrading the saved fields gives 15/18 passes at the original 20/20/30 mV tolerances, but 9/18 at 10/10/20 mV.
- **Rubric scope (synthesis precursors).** A follow-up source review supports 17 of the 18 original answers under the original rule. The revised forward rubric would credit 13/18 as a diagnostic.
- **Task-version drift.** 27 of the 54 matched runs carry task checksums outside the original release or verified set.

As disposition, the v0.1 scores are preserved at a snapshot, no model was rerun and raw traces are not published. The notes explicitly refuse to treat either the regrade or an unremarkable retained trace as evidence of how a model obtained its answer.

Source-derived facts (README at the `main` coordinate): the tasks are derived from the workflows that AtomisticSkills covers. Task images install the AtomisticSkills `src/` library in both modes, and only the skill documents differ. Every task file carries a canary GUID for contamination detection. The maintainers state that network restrictions limit in-trial lookup but do not address memorization or contamination, because references and solutions are public.

Reviewer inspection: the leaderboard's column definition describes the with-skill condition as AtomisticSkills skills *and MCP tools*, whereas the README says the library is installed in both modes. The exact treatment contrast should be confirmed before the uplift is reused as the value of the skill documents alone.

## Limitations and uncertainty

- **Construct validity.** The tasks come from the skill library's own workflows, so the uplift is in-distribution by construction. It estimates the value of skills on tasks they cover, not research autonomy or generalization to questions they do not cover.
- **Actual use.** The aggregate uplift does not show that skills were invoked on the tasks that flipped (see [Skill Following (RAE)](2026-09-02--skill-following-rae.md)).
- **Statistical power.** With 31 paired tasks at k=1, one task is worth 3.2 points. Per-task outcomes are not published, so per-model paired tests cannot be computed from the marginals. The exception is the two models that reach 31/31 with skills: there, all 6 discordant tasks favour skills, giving an exact two-sided McNemar p ≈ 0.031. The strongest evidence is the consistent direction across seven models, but on the same tasks, so these are not independent replications.
- **Ceiling.** Two models reach 31/31 with skills, so their measured uplift is censored.
- **Historical status.** The published table is a historical regrade. Current-revision results are reported separately, and there a missing trial is not counted as a failure.
- **Comparability.** Wall time and cost depend on runner, provider pricing and prompt-cache discounts (which the cost figures do not reflect), so they are not comparable across runners.

## Consequence for current work

Reviewer inference:

1. The measurement design is the transferable asset. It runs the same tasks with and without the capability under test, uses a hidden verifier in an isolated container, requires an oracle run at 1.0, and pins the tool and skill commits. It still needs k > 1 where budget allows, frozen task checksums, a preregistered trial manifest, and published per-task outcomes so that paired statistics can be computed.
2. Issue 1 is a ready-made checklist of evaluation-integrity failures to rule out before an agent-evaluation result supports a decision: answer leakage in the prompt, a reference computed on the wrong object, undeclared tolerance sensitivity, task versions drifting during a campaign, and post hoc matching instead of a preregistered manifest. Each maps onto a harness obligation (frozen inputs, preregistered gates, immutable coordinates, append-only history).
3. The disposition is a model to follow: keep the original scores with labels, regrade without rerunning, and do not treat a regrade as evidence of how an answer was obtained. This matches Diderot's [triage lesson](../../../docs/research-triage-before-qualification.md): a corrected but unchanged conclusion does not show that the original method was sound.
4. A hypothesis worth testing in engineering settings, not a transferable result: skills may raise the floor of smaller open-weight models more than that of frontier models (the largest gain here is Qwen3.8-27B's). If this holds on in-house tasks, skills become a lever wherever confidential data must stay on an on-premises model. The token reduction with skills is a candidate indicator of how many resources an agent consumes.

## Follow-up

Design a paired with/without-skills **screening** benchmark (Stage A, `EXPLORATORY`) for one engineering task family, for example deriving test cases from a requirement. Use 10 to 20 tasks, each with a hidden verifier and an oracle run, frozen task checksums, a preregistered trial manifest and k ≥ 3. Run one frontier model and one on-premises open-weight model, and record per-task outcomes for paired (McNemar-type) analysis.

## Related sources in this registry

- [AtomisticSkills toolkit note](2026-12-21--atomisticskills-agentic-atomistic-research.md): the library whose uplift is measured here.
- [Spatiotemporal benchmark audit](2026-08-24--spatiotemporal-benchmark-audit.md): another benchmark whose comparisons lose discriminative value after an audit.
- [LLM test oracles, source-of-authority taxonomy](2026-09-04--llm-test-oracles-source-authority-taxonomy.md): a verifier is only as authoritative as its reference, and Issue 1 shows a reference that was itself wrong.
- [BTS-AgentBench](2026-08-29--bts-agentbench-telemetry-benchmark.md): deterministic, replayable benchmark construction.

## Replay

```bash
git clone https://github.com/learningmatter-mit/AtomisticSkillsBenchmark.git
cd AtomisticSkillsBenchmark && git checkout 23e5f0a8c5da26ba0f7a550b0ad19827678937b6
cat VERSION docs/issue-1/README.md
grep -n "derived from the workflows" README.md
git fetch --depth 1 origin gh-pages
git show 2a5219a7825721f3aeba703078b323ff0e86c597:index.html > leaderboard-v0.2.html
# recompute the per-model means: 74.03% (no skills) and 92.01% (with skills)
python3 -c "n=[83.9,80.6,80.6,77.4,73.1,71.0,51.6]; w=[96.8,100,100,87.1,95.7,87.1,77.4]; print(sum(n)/7, sum(w)/7)"
```

## Provenance note

Leaderboard figures are source-derived from the `gh-pages` coordinate; the reviewer recomputed the means. Audit facts are source-derived from `docs/issue-1/README.md`, and task-derivation, library-installation, canary and contamination statements from the README, both at the `main` coordinate. The treatment-contrast ambiguity comes from reviewer inspection. The McNemar bound, the construct-validity reading and the engineering consequences are reviewer inference.
