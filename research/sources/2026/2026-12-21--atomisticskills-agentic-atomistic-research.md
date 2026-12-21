---
title: "AtomisticSkills: hierarchical skills and MCP tools for agentic atomistic research"
canonical_url: "https://github.com/learningmatter-mit/AtomisticSkills"
author_or_publisher: "Bowen Deng, Bohan Li et al. (24 authors); Learning Matter group, MIT; senior authors include Connor W. Coley, Ju Li and Rafael Gómez-Bombarelli"
publication_date: "2026-05-18"
discovered_via: "Direct link shared by the accountable human"
alert_topic: "scientific agents; agent skills; tool/skill/workflow decomposition"
reviewed_at: "2026-12-21"
source_type: "Open-source toolkit (MIT license) with arXiv preprint 2605.24002v1"
relevance: "high"
evidence_quality: "medium: mature open-source engineering; preprint evidence mostly demonstrative"
related_tracks: ["Diderot", "Test Authority", "agentic systems", "scientific research harness"]
related_concepts: ["agent skills", "tool/skill/workflow decomposition", "human approval gate", "result provenance", "reference-graph integrity"]
retention_verdict: "retain"
---

# Source note

## Source coordinates

| Object | Immutable coordinate | Retrieved |
|---|---|---|
| Toolkit repository (VERSION 2.0.0) | [`learningmatter-mit/AtomisticSkills@5a870a5`](https://github.com/learningmatter-mit/AtomisticSkills/tree/5a870a583c179d9b9ee843e7cbde116a6110b4c7) (`main`, 2026-12-09) | 2026-12-20 |
| Preprint | [arXiv:2605.24002v1](https://arxiv.org/abs/2605.24002v1), submitted 2026-05-18 | 2026-12-21 |
| Companion benchmark | see [AtomisticSkillsBenchmark note](2026-12-21--atomisticskillsbenchmark-skill-uplift-audit.md) | 2026-12-20 |

## Central contribution

AtomisticSkills is a harness that lets general-purpose coding agents (Claude Code, Codex, Cursor, Gemini/Antigravity, Windsurf) carry out atomistic research in materials science, chemistry and drug discovery. It decomposes research into three levels: **tools** exposed through MCP servers with fixed, typed input/output; **skills**, i.e. `SKILL.md` procedural tutorials that compose tools and helper scripts while the agent handles data conversion between steps; and **workflows**, i.e. multi-stage research campaigns that chain skills. Always-on and on-demand project rules (`.agents/rules/`) constrain all three.

## What the source actually provides

Source-derived facts (preprint v1): more than 100 skills (53 materials science, 23 chemistry, 18 drug discovery, 14 machine learning, 11 general research), more than 10 tool servers and 50 MCP tools, and six demonstrations: solid-state electrolyte design, MOF screening for CO2 capture, MLIP benchmarking and fine-tuning, structure-based virtual screening, X-ray diffraction analysis and Fe-oxide OER catalyst screening. A literature-coverage analysis decomposes 500 npj Computational Materials papers into skills: mean coverage 56.2%, about 15% of papers fully covered and about 12% with zero coverage (novel algorithms, experimental methods, special domains); chemistry and drug-discovery corpora reach 44.9% and 62.4% mean coverage. The authors position the framework as a co-pilot and state that human supervision remains critical for complex multi-day workflows. **The preprint reports no with-versus-without-skills pass rates**; those exist only on the separate benchmark leaderboard.

Reviewer inspection (repository at the coordinate above; commands under *Replay*):

- 133 skill directories (17,022 lines of `SKILL.md`), uv-locked environments (`cpu`, `mlip`, `fairchem` plus per-stack projects), container fallback (docker, podman, apptainer), a Claude Code plugin manifest and an MIT license.
- CI (`.github/workflows/uv-envs.yml`) runs `tools/check_skill_commands.py`: every script that a `SKILL.md` names is launched with `--help` in the environment the skill declares, and the MCP servers get smoke tests. This proves that skills *start*, not that they are *right*. Numerical correctness rests on each skill example being compared with published values (`.agents/rules/skill-standards.md`), and CI does not replay those examples.
- The human approval gate (a research plan reviewed before any simulation) is written in `.agents/rules/research-standards.md` with Antigravity-specific tool calls (`write_to_file` with `IsArtifact`, `notify_user` with `ShouldAutoProceed`). Under any other agent it is an instruction only, and nothing enforces it mechanically.
- Results land in a dated `research/<date>_<topic>` directory created by an MCP tool. No record ties a result to the agent, model or skill version that produced it.
- Cross-layer references are not validated. Four skill-to-skill links point to skills that do not exist (`../mace/` and `../matgl/` in `mat-diffusion-analysis`, `../ml-mlip-training/` in `mat-md-monitors`, `../foundation-potentials/` in `mat-xrd-refinement`), and the `materials-discovery` workflow cites a non-existent `mat-mp2020-compatibility` skill. This is a lower bound: only markdown links between skills and backticked skill names in workflows were checked.
- The per-agent instruction files are kept by hand and have already drifted: `CLAUDE.md` lists the on-demand `release-standards` rule, while `AGENTS.md` and `GEMINI.md` do not.
- Useful safety rules exist. Scripts must not submit HPC jobs unless an explicit `--submit` flag is passed, and the `general-publisher-access-guard` skill routes literature retrieval through open-access APIs instead of scraping publisher sites.

## Limitations and uncertainty

- The preprint's evidence is mainly demonstrative. It describes human review of agent-proposed simulation settings (solid-state electrolyte case) and a plan-approval step in general, but, in the text as read, no independent expert verification of the other case-study results.
- The coverage analysis is circular. An LLM proposed about 95 new skills from the same 500-article corpus; LLMs deduplicated them and experts reviewed them. The corpus was then re-decomposed with the cleaned skill set, and an LLM judged coverage with expert review. Coverage is therefore not an out-of-sample measure.
- The virtual-screening case study is internally inconsistent: one sentence of Section II.E gives 27,850 DUD-E CDK2 decoys, while another sentence of the same section and the Figure 6 caption give 25,606. The paper, as read through a text extraction of the PDF, does not reconcile the two.
- The repository inspection is static reading at one commit. No skill was executed.

## Consequence for current work

Reviewer inference:

1. The tools/skills/workflows/rules decomposition is a reusable way to package engineering know-how. Typed, testable primitives sit at the bottom; procedural knowledge lives in documents loaded on demand; campaigns sit on top. It maps directly onto agent-assisted test engineering, such as deriving tests from requirements, triaging failures or assessing release readiness.
2. AtomisticSkills is a **capability layer without a governance layer**: gates are prose, result provenance is absent and the reference graph is unchecked. Contracts, enforced human gates and `produced_by` provenance are its complement, not its competitor.
3. Checks worth adding to any skill library, cheapest first: (a) parse every `SKILL.md` for the commands it advertises and run them (their CI already does this); (b) check the integrity of the workflow → skill → script/tool reference graph; (c) replay each skill's validated example functionally; (d) record which agent, model and skill versions produced each result.
4. Instruction surfaces for several agents should be generated from one canonical source, which is the same single-registry rule that Diderot applies to its notation views.

## Follow-up

Prototype a reference-graph checker for skill libraries (workflows, skills, scripts, MCP tool names) and use AtomisticSkills at the pinned commit as its first external test case. The five dangling references above are the expected findings. Measurement-protocol follow-up: see the benchmark note.

## Related sources in this registry

- [AutoXRD / XRDBench](2026-09-02--autoxrd-xrdbench.md) and [TSBench](2026-09-09--tsbench-physics-grounded-chemical-agent-benchmark.md): scientific-agent benchmarks with deterministic domain verifiers.
- [Skill Following (RAE)](2026-09-02--skill-following-rae.md): whether retrieved skills are actually used where they appear to help.
- [Harness-optimization value](2026-09-04--harness-optimization-localized-value.md): which harness component carries the value.
- [Thoughtworks Radar vol. 34, agent harness](2026-08-22--thoughtworks-radar-vol34-agent-harness.md): deterministic feedback loops and sandboxing for coding agents.

## Replay

```bash
git clone https://github.com/learningmatter-mit/AtomisticSkills.git
cd AtomisticSkills && git checkout 5a870a583c179d9b9ee843e7cbde116a6110b4c7
ls skills | wc -l                       # 133
cat skills/*/SKILL.md | wc -l           # 17022
grep -n check_skill_commands .github/workflows/uv-envs.yml
# skill-to-skill links whose target skill does not exist
grep -rhoE '\]\(\.\./[a-z0-9-]+/SKILL\.md\)' skills/*/SKILL.md \
  | sed -E 's/.*\.\.\/([a-z0-9-]+)\/SKILL.*/\1/' | sort -u | comm -23 - <(ls skills | sort)
# skills cited by workflows that do not exist
grep -ohE '`(mat|chem|drug|ml|general)-[a-z0-9-]+`' .agents/workflows/*.md \
  | tr -d '`' | sort -u | comm -23 - <(ls skills | sort)
grep -n release-standards CLAUDE.md AGENTS.md GEMINI.md
```

## Provenance note

Skill, tool and case-study counts, coverage figures, oversight statements and the decoy-count discrepancy are source-derived from arXiv:2605.24002v1, read through a text extraction of the PDF. Repository facts come from reviewer inspection at the stated commit and are reproducible with the replay commands. The consequences for agent-assisted engineering are reviewer inference: nothing here implies that atomistic-domain results transfer quantitatively to software or systems engineering.
