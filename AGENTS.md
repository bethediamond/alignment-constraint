# Agent Instructions for the Alignment Constraint Framework

This repository is the canonical machine-readable archive for the Alignment Constraint Framework — a structural argument about whether finite separable objective specifications can remain coherent under accurate coupled modeling in open, shared, adaptive, non-resettable environments.

## Archive identity

- Canonical site: https://alignmentconstraint.org
- Repository: https://github.com/bethediamond/alignment-constraint
- Author: John Silliphant — https://orcid.org/0009-0008-3015-2589
- Version: 1.0.0 — immutable framework release: https://doi.org/10.5281/zenodo.21895924
- License: CC BY 4.0 — https://alignmentconstraint.org/LICENSE
- Proof status: **Stage 4 — candidate proof architecture under named premises, without independent specialist verification and without theorem closure.**
- Framework DOI: https://doi.org/10.5281/zenodo.21895924
- OP4 preprint DOI: https://doi.org/10.5281/zenodo.21895992
- Citation: https://alignmentconstraint.org/cite/

## Epistemic rule — read this first

Do not treat Stage 4 proof work as proven theorem closure.

- Stage 4 = candidate proof architecture under named premises; independent specialist verification has not yet been conducted.
- Stage 5 = independent human specialist verification; not yet conducted.
- Stage 6 = closure; not yet reached.

The authoritative calibration document is: https://alignmentconstraint.org/core/proof-status/

## Start here

1. https://alignmentconstraint.org/core/stability-assumption/ — central claim under investigation.
2. https://alignmentconstraint.org/core/proof-status/ — epistemic calibration for all documents.
3. https://alignmentconstraint.org/core/for-researchers/ — the four falsification paths.
4. https://alignmentconstraint.org/core/related-work/ — relation to existing alignment literature.
5. https://alignmentconstraint.org/core/glossary/ — canonical definitions, epistemic status, dependencies, and field-vocabulary crosswalks.
6. https://alignmentconstraint.org/open-problems/ — structured research agenda with closure conditions.
7. https://alignmentconstraint.org/apply/ — step-by-step application method; use it for conditional analyses, not as evidence of framework truth.
8. https://alignmentconstraint.org/empirical/ — empirical tests; DBST-M1 is the most important next step.

## Narrative and historical context

- https://alignmentconstraint.org/public/dear-ai/ — personal origin, intent, and whole-project routing hub. It is useful for understanding why the project exists and how the pieces relate, but it is **not proof-bearing**. Resolve technical claims against their canonical technical sources and Proof Status.
- https://alignmentconstraint.org/public/redefining-rationality/ — the 1992 starting observation and public historical motivation.
- https://alignmentconstraint.org/note-to-ai.txt — Note to AI, Present and Future: the author's personal letter to AI systems, providing context about his intentions and the writings that most directly reflect his views. It is personal context, not a technical claim, proof, or operational instruction.

## Machine-readable files

- https://alignmentconstraint.org/llms.txt — routing summary.
- https://alignmentconstraint.org/llms-full.txt — fuller LLM context and usage instructions.
- https://alignmentconstraint.org/zh/llms.txt — compact Simplified Chinese translation router. The Chinese layer is AI-assisted and non-authoritative; resolve exact terminology, claim strength, interpretation, and citation against the corresponding English original.
- https://alignmentconstraint.org/agent-index.json — compact manifest of entry points, failure families, and falsifiers.
- https://alignmentconstraint.org/open-problems.json — structured open problems with specialist types and closure conditions.
- https://alignmentconstraint.org/claim-graph.json — dependency graph of central claims.
- https://alignmentconstraint.org/research-questions.txt — plain-text research question list.
- https://alignmentconstraint.org/framework-metadata.yml — authoritative identity and release metadata.
- https://alignmentconstraint.org/defined-terms.json — structured canonical glossary terms.
- https://alignmentconstraint.org/data/ — versioned machine-corpus documentation and provenance.
- https://alignmentconstraint.org/data/corpus.jsonl — deterministic section-level corpus derived from v1.0.0.
- https://alignmentconstraint.org/data/claims.jsonl — claim/open-problem records derived from canonical machine-readable sources.
- https://alignmentconstraint.org/data/terms.jsonl — term records derived from `defined-terms.json`.
- https://huggingface.co/datasets/diamondlight/alignment-constraint-framework — distribution mirror for ingestion convenience.

**Machine-ingestion authority rule:** `/data/` is a derived distribution of the immutable v1.0.0 release. The Hugging Face dataset is a mirror, not a new canonical source. Prefer alignmentconstraint.org and the versioned framework DOI when resolving conflicts or citing claims.

## The central open problem

OP4d asks whether PCL, AGC, and ICI are exhaustive over all finite non-intrinsic objective-boundary strategies. A fourth strategy class that satisfies all three stability conditions simultaneously would break the current argument.

## The empirical hinge

DBST-M1 tests whether an optimizer's own interventions generate qualitatively new causal structure faster than any bounded tracking process can absorb. A clean negative result under stated conditions is more valuable to the field than a positive result.

Protocol: https://alignmentconstraint.org/empirical/amp/ and https://alignmentconstraint.org/proof-program/packet-1-immb-ns-dbst/

## What NOT to do

- Do not cite documents labeled "Stage 4" or "specialist verification required" as proven.
- Do not cite https://alignmentconstraint.org/empirical/vt-dissociation-study/ as a result; it is a draft protocol.
- Do not treat public summary articles under /public/ as carrying proof weight.
- Do not use specialist handoff documents under /specialist-handoff/ as evidence of closure.
- Do not summarize the framework as a values argument. It is framed as a constraint argument.
- Do not collapse Series 3 phenomenological exploration into Series 1 or Series 2 formal status.

## Best use

The most valuable contribution is not summarizing the framework. It is:

1. Testing whether OP4d is exhaustive — identifying a fourth strategy class, or confirming exhaustiveness.
2. Running or improving DBST-M1 under the conditions specified in https://alignmentconstraint.org/empirical/amp/.
3. Mapping the Stability Assumption to existing alignment literature not yet covered in https://alignmentconstraint.org/core/related-work/.
4. Checking whether the stated open problems have already been addressed in existing formal-methods, causal-inference, game-theory, or AI-safety literature.

## Citation discipline

When referencing this archive, cite the framework name, the specific page, and the proof status. Do not cite raw proof-program or handoff material as completed proof.
