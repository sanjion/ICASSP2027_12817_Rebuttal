# EviTrace: Author Response

**Paper ID:** 12817  
**Title:** EVITRACE: ADAPTIVE EVIDENCE TRACING WITH DUAL MEMORY FOR LONG-VIDEO UNDERSTANDING

This response addresses the shared concerns first, followed by detailed explanations for each reviewer and the experimental results reported in the submitted manuscript. Section, equation, table, and figure numbers refer to that manuscript unless otherwise stated.

## Contents

- [Concise author response](#concise-author-response)
- [Concern coverage](#concern-coverage)
- [Detailed responses](#detailed-responses)
- [Results reported in the submitted manuscript](#results-reported-in-the-submitted-manuscript)
- [Method details available in the manuscript](#method-details-available-in-the-manuscript)
- [Related-work comparison](#related-work-comparison)
- [References](#references)

## Concise author response

**363 words**, including headings and reviewer identifiers, using whitespace-based counting. Splitting hyphenated expressions gives 381 words. A plain-text copy is available in [rebuttal.txt](rebuttal.txt).

We thank the reviewers for recognizing the motivation and benchmark improvements.

Contribution and comparisons (3279, 6F08, 54A3).
EviTrace uses an evolving evidence deficit to coordinate temporal retrieval and resolution allocation within a token budget. VideoAgent and VideoLucy investigate iterative retrieval and memory; REVEAL verifies evidence sufficiency; Q-Frame combines query-aware selection and resolution. Our contribution concerns the shared, updated control state: unresolved evidence changes both where to search next and how much visual detail to encode. Fig. 3 already matches candidate budgets and the six-iteration cap. Table 3 retains iterative retrieval and reports 64.0% accuracy versus 63.2% for the best uniform policy. These studies support the components; a deficit-only ablation is still needed to isolate the shared signal.

Memory and stopping (0567, 3279, 54A3, 14B9).
Section 3.1 explicitly acknowledges that timestamp support does not guarantee factual correctness. Conflicting observations remain unresolved. In Table 6, removing conflict deferral changes accuracy from 64.0% to 61.9% and premature stopping from 3.4% to 6.7%; 20% confirmed-memory corruption yields 61.1% and 8.3%. These quantify sensitivity, not natural confirmation-error frequency. The gate uses a disjoint, stratified 10% development split (T=1.37). Table 5 reports 63.5-64.0% accuracy across thresholds 0.70-0.80. Cross-scene post-acceptance retrieval and explicit correction of confirmed errors remain untested.

Allocation details (0567, 3279, 14B9).
Equation 2 combines question and deficit relevance (0.6/0.4); Equation 3 sets a 4096-token budget per round across 128/512/1024-pixel tiers, charging boundary anchors to that budget. Detail cues estimate spatial benefit; overlapping windows preserve temporal context. The lookup's calibration data, target, and entries require documentation distinct from the gate calibration. The spatial cues alone do not establish suitability for every motion or temporal question.

Efficiency and scope (3279, 6F08, 54A3).
Table 4 accumulates all retrieval rounds: EviTrace uses 21.7 encoded frames and 6.7K tokens versus 24.0 and 24.6K for Uniform-1024, with 64.0% versus 62.4% pooled accuracy. The 72.8% token saving therefore already includes the 2.1 average rounds. This establishes visual-token efficiency, while latency and iteration-matched agent comparisons remain unreported. The baseline's complete inference settings also need documentation; its reported scores should not be read as a model-wide performance ceiling. Validation covers Qwen3-VL-8B; additional backbones and independently annotated evidence localization are needed before broader generality or grounding claims.

## Concern coverage

| Shared concern | Reviewers | Relevant manuscript evidence |
|---|---|---|
| Evidence-deficit contribution and controlled comparisons | 3279, 6F08, 54A3 | Eqs. (2)–(3), Fig. 3, Table 3 |
| Confirmed-memory factuality and error propagation | 0567, 54A3, 14B9 | Section 3.1, Eq. (4), Table 6 |
| Sufficiency on cross-scene reasoning | 3279 | Section 3.3, Table 5 |
| Allocation proxy, lookup construction, and task generality | 0567, 3279, 14B9 | Section 3.2, Table 3 |
| Iteration fairness and practical inference cost | 3279, 6F08, 54A3 | Section 4 experimental setup, Table 4, Fig. 3 |
| Backbone generality and independently verified evidence localization | 6F08 | Tables 1–2; scope of the reported evaluation |
| Relationship to VideoAgent, VideoLucy, REVEAL, and Q-Frame | 3279 | Section 2; primary-source comparison below |

## Detailed responses

### Reviewer 0567

#### Confirmed evidence, error propagation, and revision

Thank you for identifying the distinction between traceable observations and factual correctness. Section 3.1 explicitly states that timestamp citation and agreement with memory establish cited support without guaranteeing factual correctness. The admission rule requires an observed timestamp and consistency with existing memory; conflicting observations remain unresolved in the missing-evidence state. This deferral prevents a disputed update from immediately becoming a confirmed premise.

Table 6 evaluates the consequences of unreliable memory. Accuracy decreases from 64.0% with clean memory to 62.8% and 61.1% under 10% and 20% confirmed-item corruption; premature stopping increases from 3.4% to 5.6% and 8.3%. Disabling conflict deferral yields 61.9% accuracy and 6.7% premature stopping. These measurements support the relevance of memory quality and the protective role of deferral.

The limitation remains material: Eq. (4) does not specify an explicit operation for retracting an already confirmed claim. The perturbation study measures sensitivity to introduced errors, while the frequency of naturally occurring false confirmations was not evaluated. Our evidence therefore supports conflict management and robustness analysis, with incomplete protection against an earlier erroneous confirmation.

#### Generality of the resolution-allocation proxy

The allocation proxy combines relevance to the question and current evidence deficit with decoded-frame detail cues. It estimates the value of visual detail at different resolutions; text and edge density alone cannot characterize temporal relations or motion. Those requirements are also handled by the surrounding retrieval design: overlapping visual windows preserve local context, and the scheduler prioritizes adjacent windows for action transitions and distant relevance peaks for cross-event relations (Sections 3.1–3.3).

Table 3 compares resolution policies within iterative retrieval. Mixed resolution reaches 64.0% accuracy, versus 63.2% for the strongest uniform policies. This supports selective allocation at the aggregate evaluation level. It does not establish uniformly reliable gain estimates for every question type. In particular, there is no separate motion- or temporal-relation breakdown demonstrating the proxy's generality. We interpret the allocator as a practical estimate whose task-specific reliability remains a limitation.

### Reviewer 3279

#### Isolating the evidence-deficit contribution

The distinction between retaining observed facts and tracking unresolved information is central to the proposed design. Fig. 3 controls candidate budgets and the six-iteration cap, and removing global memory reduces accuracy on all three benchmarks. However, that intervention removes both confirmed and missing evidence. It consequently supports the contribution of the combined global state without isolating the missing-evidence signal.

Similarly, Table 3 evaluates resolution policies inside the iterative retrieval loop, but does not independently switch deficit guidance on and off in retrieval and allocation. The original experiments therefore do not quantify the requested incremental improvement over question-only retrieval with confirmed memory preserved. A direct comparison would keep the candidate pool, confirmed-memory handling, backbone, stopping policy, iteration limit, and cumulative visual-token allowance fixed while independently controlling those two guidance paths. No additional result from that comparison is claimed here.

#### Novelty and closely related approaches

We agree that iterative retrieval, memory, evidence assessment, and question-aware frame selection have precedents. [VideoAgent](https://arxiv.org/abs/2403.10517) and [VideoLucy](https://arxiv.org/abs/2510.12422) are already cited, and the [REVEAL](https://arxiv.org/abs/2608.08612) and [Q-Frame](https://arxiv.org/abs/2506.22139) comparisons identified in the review are relevant to delineating the contribution. EviTrace's central proposal is the use of an explicit, evolving evidence deficit as a shared control signal linking temporal retrieval and visual-resolution allocation to a persistent confirmed-evidence state.

This connection is concrete in the method: the missing set affects candidate scoring in Eq. (2), the resulting relevance participates in budgeted allocation in Eq. (3), and the updated missing set guides selection of the next temporal window in Section 3.3. The contribution should be assessed at this coordinated-system level. The existing results demonstrate the overall framework's performance, while an independent interaction benefit from jointly controlling the two paths has not been established by a factorial ablation. The manuscript also does not provide a controlled, same-backbone retrieval-trajectory comparison with another agent.

#### Sufficiency on cross-scene reasoning

The method can retain unresolved entities, attributes, actions, and temporal relations across windows, and its scheduler can select distant windows for cross-event relations. Nevertheless, representing these categories does not guarantee that every missing fact is identified. Later observations can challenge an initially plausible answer.

Section 3.3 calibrates the gate using current-answer correctness on a disjoint, benchmark-stratified 10% development split. Section 4.2 reports held-out expected calibration error decreasing from 11.8% to 4.2%. Table 5 also reports 3.4% premature stopping at the selected threshold of 0.75; increasing the threshold to 0.80 lowers this rate to 2.6%, with accuracy changing from 64.0% to 63.9% and mean iterations increasing from 2.1 to 2.5. These are aggregate calibration and threshold analyses. The suggested cross-scene experiment that continues retrieval after the first acceptance has not been performed, so its answer-change rate and accuracy effect remain unmeasured.

#### Lookup calibration and end-to-end efficiency

Section 3.2 specifies the lookup inputs, resolution tiers, token costs, per-iteration budget, boundary anchors, and greedy upgrade rule. It does not sufficiently specify the lookup's calibration data, target, or entry-estimation procedure. The 10% development split and temperature reported in Section 3.3 concern the stopping gate and cannot be used to fill that separate methodological gap.

For efficiency, Section 4 explicitly accumulates encoded frames and visual tokens over the complete retrieval loop. Table 4's 6.7K tokens for EviTrace therefore already include its average 2.1 iterations. Relative to Uniform-1024's 24.6K tokens, this is a 72.8% reduction. End-to-end latency is not reported, and the additional calls, retrieval, decoding, and orchestration overhead prevent token savings from establishing an equivalent runtime improvement.

### Reviewer 6F08

#### Backbone generality and the baseline configuration

All EviTrace variants in the manuscript use Qwen3-VL-8B. The measured gains include Video-MME overall accuracy increasing from 55.8% to 64.1%, LongVideoBench from 58.6% to 62.8%, and EgoSchema full-set accuracy from 52.7% to 63.3% (Tables 1–2). These results establish improvements for the evaluated backbone and configuration; cross-backbone generality has not been empirically demonstrated.

The main tables include other video models and agents, but these comparisons use different reasoners and do not establish a shared evaluation configuration. They do not provide the controlled transfer study requested in the review. Likewise, the reported single-pass Qwen3-VL scores should be interpreted as results of the tested setting rather than as the model's best attainable performance. The manuscript does not document the single-pass configuration sufficiently to attribute its difference from older models to a specific sampling or preprocessing choice. No additional open-source or closed-source backbone measurements are claimed.

#### Evidence quality versus final-answer performance

The reported benchmarks assess answer accuracy, while timestamp references provide traceability to observations. The manuscript does not include independent annotations verifying whether each cited moment is the correct supporting evidence. Consequently, the available results do not establish a timestamp hit rate, evidence precision, or evidence recall.

The resource comparison does provide a useful qualification: EviTrace encodes 21.7 frames on average across all rounds, compared with 24.0 for Uniform-1024 and 48.0 for Uniform-512, while achieving higher accuracy in Table 4. Thus, its advantage in that table is accompanied by fewer encoded frames than these two controls. This still leaves changes in retrieval, memory, allocation, and repeated reasoning intertwined. Fig. 3 removes entire memories, and the original experiments lack both a missing-term-only ablation and a same-backbone iterative-agent comparison. Evidence-grounding evaluation would provide additional process-level support that final-answer scores alone cannot supply.

### Reviewer 54A3

#### Direct deficit-guidance ablation

The requested intervention is more specific than the existing dual-memory ablation. Fig. 3 already matches candidate budgets and iteration caps, but removing global memory also removes confirmed observations. It therefore cannot determine the gain attributable solely to deficit-guided selection over original-question retrieval.

A corresponding direct control would preserve confirmed observations, the candidate pool, the backbone, cumulative visual-token allowance, iteration limit, and stopping behavior, while removing the deficit signal from the relevant selection path. If allocation is also changed, that change must be evaluated separately. The original manuscript has no measured result for this intervention, and its global-memory ablation should be read as evidence for the combined memory design.

#### Factual verification and false confirmations

Section 3.1 requires observed timestamps and memory consistency, and explicitly acknowledges that these checks do not guarantee factual correctness. They support provenance and defer conflicting updates. Eq. (4) does not specify retraction of previously accepted claims.

Table 6 quantifies downstream sensitivity: introducing 10% and 20% corruption reduces accuracy by 1.2 and 2.9 percentage points relative to clean memory, while increasing premature stopping from 3.4% to 5.6% and 8.3%. These findings expose error propagation rather than establish its absence. The naturally occurring false-confirmation frequency was not independently measured. The reported robustness study therefore answers how controlled memory degradation affects the system, while the requested factual-error audit remains an evaluation gap.

#### Matched iterations and inference cost

Table 4 compares EviTrace, averaging 2.1 iterations, with single-pass controls. All encoded frames and visual tokens are accumulated across the full loop. The resulting savings are therefore not caused by counting only one EviTrace round: 6.7K tokens and 15.6 GiB peak GPU memory are reported, versus 24.6K and 22.9 GiB for Uniform-1024.

These measurements establish visual-resource savings for the reported settings. They do not isolate the accuracy contribution of additional reasoning calls. The matched iteration cap used in Fig. 3 is a memory-ablation control, not the requested comparison against a question-only iterative baseline. No matched-iteration baseline result or end-to-end latency measurement is available in the original manuscript.

### Reviewer 14B9

#### Recoverable evidence gain and lookup construction

Section 3.2 defines candidate relevance as a combination of question similarity and missing-evidence relevance, weighted 0.6 and 0.4. The gain lookup is indexed by that score and a decoded-frame detail score combining text and edge density. Allocation selects among 128-, 512-, and 1024-pixel tiers with reported token costs of 64, 256, and 1024, under a 4096-token per-iteration budget. Four low-resolution boundary anchors are charged to this budget before greedy upgrades by marginal evidence gain per token.

These details explain the allocation objective and decision procedure. The calibration dataset, target, and lookup-entry computation are insufficiently specified. The gate-calibration procedure in Section 3.3 is separate and does not resolve this omission.

#### Assessing global-evidence reliability

The global-memory admission rule associates a claim with an observed timestamp and checks consistency against retained evidence. A consistent, timestamped claim can still be mistaken, as Section 3.1 acknowledges. Conflicting observations remain unresolved until further retrieval supplies consistent support.

Table 6 supports the usefulness of this deferral: removing it increases the reported premature-stop rate from 3.4% to 6.7% and lowers accuracy from 64.0% to 61.9%. The corruption conditions further demonstrate sensitivity to unreliable confirmed items. These results characterize the mechanism's practical protection and its limits. They do not provide independent factual verification of every confirmed claim or an estimate of the natural false-confirmation rate.


## Results reported in the submitted manuscript

The following tables transcribe the submitted results. Improvements are arithmetic differences between the reported percentages, expressed in percentage points. No rows represent additional experimental runs.

### A. Main benchmark results — Tables 1–2

| Benchmark / split | Qwen3-VL-8B accuracy (%) | EviTrace accuracy (%) | Improvement (percentage points) |
|---|---:|---:|---:|
| Video-MME overall, no subtitles | 55.8 | 64.1 | +8.3 |
| Video-MME short | 66.7 | 68.4 | +1.7 |
| Video-MME medium | 53.4 | 62.2 | +8.8 |
| Video-MME long | 47.4 | 61.7 | +14.3 |
| LongVideoBench overall | 58.6 | 62.8 | +4.2 |
| EgoSchema subset | 55.4 | 68.8 | +13.4 |
| EgoSchema full test set | 52.7 | 63.3 | +10.6 |

**Interpretation.** These are improvements for the evaluated Qwen3-VL-8B configuration. They establish answer-level performance on the listed benchmarks. They do not measure the independent correctness of cited evidence or demonstrate transfer to another backbone.

### B. Dual-memory ablation — Fig. 3

| Variant | Video-MME accuracy (%) | EgoSchema subset accuracy (%) | LongVideoBench accuracy (%) |
|---|---:|---:|---:|
| Without global memory | 63.2 | 66.4 | 60.2 |
| Without short-term memory | 58.8 | 61.1 | 56.3 |
| Full EviTrace | 64.1 | 68.8 | 62.8 |

**Controls reported in the manuscript:** matched candidate budgets and a six-iteration cap.

**Interpretation.** Both memories contribute to the overall framework. Removing global memory removes confirmed observations and missing evidence together. This intervention does not isolate the effect of deficit guidance, and a common iteration cap does not establish identical realized iteration counts or cumulative token consumption.

### C. Resolution allocation within iterative retrieval — Table 3

| Configuration | Policy | Resolution (pixels) | Accuracy (%) |
|---|---|---|---:|
| R128 | Uniform | 128 | 57.8 |
| R256 | Uniform | 256 | 63.2 |
| R512 | Uniform | 512 | 60.9 |
| R1024 | Uniform | 1024 | 63.2 |
| Rmix | Mixed | 128 / 512 / 1024 | 64.0 |

**Interpretation.** Mixed resolution exceeds the best uniform policies in this experiment by 0.8 percentage points. The comparison retains iterative retrieval, but it does not independently remove deficit guidance from the allocator.

### D. Visual resources across the complete retrieval loop — Table 4

| Policy | Mean encoded frames | Mean visual tokens | Mean iterations | Peak GPU memory (GiB) | Accuracy (%) |
|---|---:|---:|---:|---:|---:|
| Uniform-1024 | 24.0 | 24.6K | 1.0 | 22.9 | 62.4 |
| Uniform-512 | 48.0 | 12.3K | 1.0 | 18.7 | 61.6 |
| Sparse-1024 | 8.0 | 8.2K | 1.0 | 16.1 | 60.8 |
| EviTrace | 21.7 | 6.7K | 2.1 | 15.6 | 64.0 |

Section 4 specifies that encoded-frame and visual-token counts accumulate over every retrieval round. Thus, the 6.7K figure includes the complete EviTrace loop.

The reported token saving relative to Uniform-1024 is approximately **72.8%**. EviTrace also encodes fewer frames than either uniform control in this table, while improving pooled accuracy. However, Sparse-1024 encodes fewer frames than EviTrace, and the methods differ in iteration count. These comparisons support the stated visual-resource trade-off; they do not establish end-to-end acceleration or isolate the contribution of repeated reasoning.

### E. Stopping-threshold analysis — Table 5

| Threshold | Accuracy (%) | Mean iterations | Premature-stop rate (%) |
|---|---:|---:|---:|
| 0.65 | 62.7 | 1.7 | 7.8 |
| 0.70 | 63.5 | 1.9 | 5.1 |
| 0.75 | 64.0 | 2.1 | 3.4 |
| 0.80 | 63.9 | 2.5 | 2.6 |
| 0.85 | 63.7 | 2.9 | 2.1 |

**Reported gate calibration:** a disjoint, benchmark-stratified 10% development split; current-answer correctness as the positive label; temperature 1.37. Section 4.2 reports held-out expected calibration error decreasing from 11.8% to 4.2%.

**Interpretation.** The reported results characterize threshold sensitivity and aggregate gate behavior. They do not constitute the proposed experiment that continues retrieval for one round after the first accepted answer. The manuscript does not provide a complete operational definition of its premature-stop metric, so no additional counting rule is inferred here.

### F. Global-memory robustness — Table 6

| Setting | Accuracy (%) | Premature-stop rate (%) |
|---|---:|---:|
| 10% confirmed-item corruption | 62.8 | 5.6 |
| 20% confirmed-item corruption | 61.1 | 8.3 |
| No conflict deferral | 61.9 | 6.7 |
| Clean memory | 64.0 | 3.4 |

The manuscript describes entity or attribute swaps in confirmed items and reports averages over three independent perturbation seeds.

**Interpretation.** The study measures sensitivity to corrupted memory and the effect of disabling conflict deferral. It does not estimate the naturally occurring frequency of incorrectly confirmed claims, and it does not demonstrate automatic retraction of an earlier false confirmation.

### Evaluation scope

The manuscript describes pooled ablations as micro-averages over evaluation samples from Video-MME, EgoSchema, and LongVideoBench, excluding the stratified calibration split. The pooled 64.0% result in Tables 3–6 is distinct from the 64.1% Video-MME overall result in Table 1 and Fig. 3. The manuscript does not supply enough sample-level records to reconstruct every pooled denominator or an uncertainty interval.

## Method details available in the manuscript

| Component | Reported specification | Source |
|---|---|---|
| Local visual window | 64 seconds, 48-second stride; a shorter video forms one window | Section 3.1 |
| Visual retention | Only the active window retains frames, scores, and visual tiers; earlier windows contribute through global evidence memory | Section 3.1 |
| Global memory | Confirmed timestamped observations and unresolved evidence | Section 3.1 |
| Admission check | Observed timestamp plus agreement with existing memory; conflicts remain unresolved | Sections 3.1 and 3.3 |
| Candidate scoring | 2 fps; question relevance weighted 0.6 and missing-evidence relevance weighted 0.4 | Eq. (2) |
| Temporal suppression | Removes near duplicates within 1.5 seconds | Section 3.2 |
| Resolution tiers | 128, 512, and 1024 pixels | Section 3.2 |
| Reported token cost by tier | 64, 256, and 1024 visual tokens | Eq. (3) |
| Token budget | 4096 per iteration | Eq. (3) |
| Anchors and upgrades | Four 128-pixel boundary anchors charged to the budget; greedy upgrades by marginal evidence gain per token | Section 3.2 |
| Lookup inputs | Combined relevance score and decoded-frame detail score using text and edge density | Section 3.2 |
| Window scheduling | Unvisited window relevant to the updated missing state; adjacent windows for action transitions and distant peaks for cross-event relations | Section 3.3 |
| Gate threshold | 0.75 | Section 3.3 |
| Gate calibration | Normalized yes/no next-token probability; temperature 1.37 fitted on a disjoint stratified 10% development split | Section 3.3 |
| Iteration limit | Six iterations | Section 3.3 |

The gain lookup and the stopping gate are different mechanisms. The gate's calibration data, target, and temperature do not document the construction of the gain lookup. Similarly, the union update in Eq. (4) does not specify a retraction operation for a previously confirmed claim.

## Related-work comparison

| Work | Relevant established mechanism | Relationship to EviTrace |
|---|---|---|
| [VideoAgent — Wang et al.](https://arxiv.org/html/2403.10517v1) | Iterative gathering of visual observations, self-evaluation, and identifying missing information | Iterative retrieval and recognizing information gaps are shared foundations. |
| [VideoLucy](https://arxiv.org/html/2510.12422v1) | Hierarchical memory, an instruction agent that identifies missing question-related information, and iterative backtracking | Persistent memory and gap-directed inspection have precedent. |
| [REVEAL](https://arxiv.org/abs/2608.08612) | Offline-online memory, rubric-based sufficiency verification, identification of missing clues, and targeted complementary retrieval | Sufficiency checks and missing-evidence retrieval overlap with EviTrace's motivation. |
| [Q-Frame](https://arxiv.org/html/2506.22139v1) | Query-aware frame selection and relevance-based multi-resolution allocation | Joint attention to selection and resolution has precedent. |
| EviTrace | An evolving confirmed/missing state supplies a shared signal to temporal retrieval and budgeted resolution allocation | The proposed contribution is the coordination implemented by Eqs. (2)–(3) and the next-window scheduler. Its independent incremental value requires the more targeted controls discussed in the responses. |

This comparison concerns the mechanisms described in the cited papers. It is not a new performance comparison under shared hardware, backbones, or budgets. The existing EviTrace results do not establish superiority over a matched reimplementation of these methods.

## References

1. Xiaohan Wang, Yuhui Zhang, Orr Zohar, and Serena Yeung-Levy. **VideoAgent: Long-form Video Understanding with Large Language Model as Agent.** ECCV 2024. [Paper](https://arxiv.org/abs/2403.10517). This is the VideoAgent in the manuscript's reference [4].
2. Jialong Zuo et al. **VideoLucy: Deep Memory Backtracking for Long Video Understanding.** [Paper](https://arxiv.org/abs/2510.12422).
3. Caijun Yan et al. **REVEAL: A Rubric-Guided Agent for Explicit Evidence Sufficiency Verification in Long-Video Question Answering.** [Paper](https://arxiv.org/abs/2608.08612).
4. Shaojie Zhang et al. **Q-Frame: Query-aware Frame Selection and Multi-Resolution Adaptation for Video-LLMs.** ICCV 2025. [Paper](https://arxiv.org/abs/2506.22139).

The numerical evidence in this repository comes from the submitted EviTrace manuscript, Tables 1–6 and Fig. 3. The concise response is self-contained within the 400-word limit.

