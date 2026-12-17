# Benchmark — how this course is scored

This course claims to take a practitioner who can already build with AI —
basic Python, software-engineering concepts, familiarity with AI/ML — to
the point where they can engineer responsibility into a system: translate
ethical principles into requirements, implement the controls (fairness,
explainability, guardrails, privacy, permissions, oversight), test them
adversarially, and produce auditable evidence that the system meets its
responsible-AI requirements. Claims are cheap; this file is the measuring
instrument.

The scorecard adapts Quality Matters (certification at ≥85% of points
**and** all Essential standards met), the Achieve OER rubrics, the
worked-example effect, and Mayer's segmenting/signalling principles.

**The bar: ≥85% of total points AND full marks on dimensions 1, 8, and 9
(the Essentials) — scored per module-block by a fresh-eyes reviewer before
that block publishes. Scores are published here, including the misses.**

| # | Dimension | What is measured | Target |
|---|---|---|---|
| 1 | Quality / Accuracy *(Essential)* | Claims checked against primary sources (framework texts, published safety policies and system cards read in full, not summaries); every number in a script recomputed; code and labs run | Full marks |
| 2 | Depth | Every topic taught to practitioner depth — the learner can run the fairness audit, the gateway, the evaluation suite unaided | All 16 topics at "can do it unaided" level |
| 3 | Explanation | Worked system before framework in every topic; each control introduced through the failure it prevents | Every topic has both |
| 4 | Engagement | Retention vs the channel's own course baseline; completion per lesson | Top-quartile vs own baseline (measured relatively, honestly) |
| 5 | First-principles fundamentality | Each topic derived from the course's core ideas (ethics as executable constraints; the Control Plane; documented practice vs claim; a system prompt is not a security boundary), not tool-of-the-month | 100% of topics mapped to the core ideas |
| 6 | Problem complexity | Exercises include contested trade-offs, planted unsafe defaults and at least one trap per module-block (a control that looks complete but is unenforced) | Every phase block has ≥1 planted trap |
| 7 | Ease of learning | Dependency order respected; prerequisites stated per lesson; the Control Plane's cumulative build never requires a component before the topic that builds it | Zero forward references |
| 8 | Practice & Assessment *(Essential)* | Exercise per topic with rubric; projects graded on the published assessment framework; the mandatory testing table enforced on every substantial project | Full marks |
| 9 | Transfer *(Essential)* | Capstone deliverables identical to real practitioner artefacts (a working Control Plane, an automated evaluation suite, a governance registry, an assurance report) | Full marks |
| 10 | Production & packaging | Channel gates: packaging gate, heard-audio verification, certification | Every lesson certified |

## Scores

Scored per module-block before that block's first publish. Dimension 4
(Engagement) is not scorable pre-publish, so pre-scores are out of 90
scorable points.

| Module block | Score | Essentials | Reviewer notes |
|---|---|---|---|
| Module 1 (AEP 1.01–1.04) + Phase I integration checkpoint | **85/90 (94.4%) — PASS** | Accuracy 10/10, Practice & Assessment 10/10, Transfer 10/10 | Second fresh-eyes re-score 2026-12-17, after both re-score cures closed (full record in the goal workspace, BENCHMARK_RESCORE2_module1-block_2026-12-17; two independent reviewers, consensus 85/90, individual 85 and 86). Both reviewers recomputed Lab 1.02 from the filed results: the reworded AEP 1.02 Part 3 S6 now matches the evidence (pooled absorption; harm surfacing first as a group-B false-positive-rate rise), and the AEP 1.03 Part 3 AIF360 cross-check is honestly scoped out with Fairlearn as the single library of record. All five rubrics verified exact against the Planning Document; no invented numbers, plagiarism or safety-scope violation found. Non-blocking tidy-ups recorded in the re-score file (a superseding note for the Part 4 header line; a stale scratch script that must not be used as a production source). Lane promotion is a separate setup task. Earlier scores: re-score 2026-12-17, 83/90 (92.2%), FAIL on the Accuracy Essential only; pre-score 2026-12-16, 79/90 (87.8%), FAIL on Essentials 8/8/8. |
| Module 2 (AEP 2.01–2.04) + midterm integration project | — pending pre-production — | — | |
| Module 3 (AEP 3.01–3.04) + red-team project | — pending pre-production — | — | |
| Module 4 (AEP 4.01–4.04) + capstone module | — pending pre-production — | — | |
