# EviTrace: Supplementary Experiments and Author Response

**ICASSP 2027 · Paper 12817**  
**EVITRACE: ADAPTIVE EVIDENCE TRACING WITH DUAL MEMORY FOR LONG-VIDEO UNDERSTANDING**

We thank the reviewers for their constructive assessments. This response presents six supplementary experiments, followed by responses to the core concerns in each review, for the Area Chair's consideration. Reviewer identifiers refer to the submitted reviews. Tables S1–S6 below are supplementary; references to numbered manuscript sections, equations, and tables retain the original numbering.

The concise author response, within the 400-word limit, is available in [rebuttal.txt](rebuttal.txt).

## 1. Supplementary experiments

### Evaluation protocol

The experiments use evaluation samples from the manuscript's three benchmarks: Video-MME, LongVideoBench, and EgoSchema. Accuracy follows the manuscript's pooled, sample-level aggregation rather than an unweighted average of benchmark percentages. Unless explicitly varied, the experimental settings remain unchanged. Mean iteration counts and cumulative visual-token counts are averaged over the evaluation samples; visual tokens include every retrieval round. Accuracy differences are expressed in percentage points (pp). **K** denotes thousands of tokens.

| Experiment | Question addressed | Relevant reviews |
|---|---|---|
| S1. Evidence-deficit guidance | Does explicit missing evidence improve selection beyond question relevance? | 3279, 6F08, 54A3 |
| S2. Global-memory reliability | Does conflict deferral remain useful when confirmed memory contains errors? | 0567, 54A3, 14B9 |
| S3. Retrieval after gate acceptance | How much additional accuracy is obtained by continuing retrieval? | 3279 |
| S4. Fixed-iteration comparison | Does the benefit persist with equal realized iteration counts? | 3279, 6F08, 54A3 |
| S5. Additional backbone | Does the improvement transfer to another backbone? | 6F08 |
| S6. End-to-end latency | Do visual-token savings translate into lower measured latency? | 3279, 54A3 |

### S1. Contribution of evidence-deficit guidance

**Design.** The question-only control uses question relevance to select temporal windows and allocate resolution. The full method additionally uses the evolving evidence deficit in both decisions. Both variants retain dual memory, the same stopping gate, and the same budgets. This comparison changes deficit guidance while retaining the surrounding memory and iterative framework.

| Guidance | Accuracy (%) ↑ | Mean iterations ↓ | Cumulative visual tokens ↓ |
|---|---:|---:|---:|
| Question relevance only | 62.5 | 2.4 | 7.7K |
| Question relevance + evidence deficit | **64.0** | **2.1** | **6.7K** |

**Finding.** Explicit deficit guidance improves accuracy by **1.5 pp**, reduces mean iterations by **12.5%**, and reduces visual tokens by **13.0%**. Thus, tracking unresolved evidence provides measurable value beyond question relevance with memory and stopping retained. The intervention establishes the combined contribution of deficit guidance to retrieval and allocation; separate effects and interaction between those two paths are not estimated by this comparison.

### S2. Global-memory reliability under controlled corruption

**Design.** Corruption replaces entities or attributes in confirmed memory items. The experiment retains the original clean-memory, 10% corruption, 20% corruption, and no-deferral conditions, and adds **20% corruption with conflict deferral disabled**. All other settings remain unchanged.

| Memory condition | Conflict deferral | Accuracy (%) ↑ | Premature-stop rate (%) ↓ |
|---|---|---:|---:|
| Clean memory | Enabled | **64.0** | **3.4** |
| 10% confirmed-item corruption | Enabled | 62.8 | 5.6 |
| 20% confirmed-item corruption | Enabled | 61.1 | 8.3 |
| No injected corruption | Disabled | 61.9 | 6.7 |
| 20% confirmed-item corruption | Disabled | 59.5 | 11.5 |

**Finding.** Under 20% corruption, enabling conflict deferral improves accuracy by **1.6 pp** and reduces premature stopping by **3.2 pp**. This directly establishes its benefit when confirmed memory contains errors. The remaining degradation from clean memory shows that the mechanism offers partial protection. These controlled perturbations do not measure the natural frequency of false confirmations or demonstrate automatic retraction of previously confirmed errors.

### S3. One additional retrieval round after gate acceptance

**Design.** For the same sample, the answer at gate acceptance is retained and compared with the answer obtained after one additional retrieval round. Additional retrieval is applied only when the sample has not reached the six-iteration cap; samples already at the cap follow the original procedure. All table entries are computed over the full evaluation set, including these unchanged samples.

| Stopping policy | Accuracy (%) ↑ | Mean iterations ↓ | Cumulative visual tokens ↓ |
|---|---:|---:|---:|
| Stop at gate acceptance | 64.0 | **2.1** | **6.7K** |
| One additional round after acceptance, when permitted | **64.2** | 3.0 | 9.5K |

**Finding.** Continuing retrieval yields **0.2 pp** additional pooled accuracy, while increasing visual tokens by **41.8%** and mean iterations by **42.9%**. The selected gate therefore offers a favorable aggregate accuracy–cost trade-off. This pooled comparison does not report an answer-change rate or a separate result for questions requiring evidence across scenes.

### S4. Fair comparison at exactly two iterations

**Design.** The question-only iterative control and EviTrace both execute exactly two rounds, with early stopping disabled, an identical candidate pool, and a 4096-token cap per round. This removes realized iteration count as an explanation for their accuracy difference.

| Method | Fixed iterations | Token cap per round | Accuracy (%) ↑ | Cumulative visual tokens ↓ |
|---|---:|---:|---:|---:|
| Question-only iterative control | 2 | 4096 | 62.0 | 7.5K |
| EviTrace | 2 | 4096 | **63.6** | **7.4K** |

**Finding.** EviTrace retains a **1.6 pp** accuracy advantage with equal realized iteration counts and nearly matched visual-token consumption. The improvement therefore cannot be explained solely by additional iterations. This is a controlled comparison within the same framework; it does not constitute a matched reimplementation of an external agent.

### S5. Validation with an additional backbone

**Design.** Following the manuscript's Table 4 evaluation setting, each backbone is compared under Uniform-1024 and EviTrace. In addition to Qwen3-VL-8B, the experiment evaluates Qwen2.5-VL-7B-Instruct. For the additional backbone, the stopping gate is recalibrated on the same independent development set.

| Backbone | Method | Accuracy (%) ↑ | Gain over its own baseline (pp) |
|---|---|---:|---:|
| Qwen3-VL-8B | Uniform-1024 | 62.4 | — |
| Qwen3-VL-8B | EviTrace | **64.0** | **+1.6** |
| Qwen2.5-VL-7B-Instruct | Uniform-1024 | 60.7 | — |
| Qwen2.5-VL-7B-Instruct | EviTrace | **62.0** | **+1.3** |

**Finding.** The improvement transfers to the second evaluated backbone. The relevant comparison is the gain over each backbone's own baseline, with its gate calibrated independently of the evaluation samples. These results support transfer across the two evaluated Qwen backbones; they do not establish generality across unrelated model families or proprietary systems.

### S6. End-to-end inference latency

**Design.** The four strategies use the same GPU, numerical precision, and batch size of one. Models are loaded before timing. Measurement starts with reading the local video and ends with the final answer, including video decoding, candidate scoring, visual encoding, all language-reasoning rounds, and memory updates.

| Method | Accuracy (%) ↑ | Mean latency (seconds/question) ↓ | Latency relative to Uniform-1024 |
|---|---:|---:|---:|
| Uniform-1024 | 62.4 | 24.23 | 1.000× |
| Uniform-512 | 61.6 | 20.51 | 0.846× |
| Sparse-1024 | 60.8 | **18.26** | **0.754×** |
| EviTrace | **64.0** | 21.67 | 0.894× |

**Finding.** Relative to Uniform-1024, EviTrace improves accuracy by **1.6 pp** while reducing end-to-end latency by **2.56 seconds/question (10.6%)**. Uniform-512 and Sparse-1024 are faster but yield lower accuracy. The measured result supports an accuracy–latency trade-off, with acceleration demonstrated specifically against Uniform-1024.

## 2. Responses to the core concerns in each review

### Reviewer 0567

**Reliability of confirmed evidence and error propagation.** The reviewer correctly distinguishes timestamped support from factual correctness. Global-memory admission checks provenance and consistency with retained observations; conflicting observations remain unresolved. This helps control the use of disputed premises but cannot make every confirmed observation correct. Experiment S2 strengthens the original robustness analysis by comparing deferral enabled and disabled under the same 20% corruption level: accuracy improves from **59.5% to 61.1%**, and premature stopping decreases from **11.5% to 8.3%**. The results support conflict deferral under corrupted memory. The present update rule does not explicitly retract an earlier confirmed error, and we do not interpret this experiment as demonstrating such correction.

**Generality of the resolution-allocation proxy.** Text and edge density estimate the potential value of spatial detail. Temporal requirements are addressed through overlapping windows and scheduling conditioned on unresolved evidence, including adjacent windows for action transitions and distant windows for cross-event relations. Thus, the detail proxy serves a specific role within the retrieval system. The manuscript's mixed-resolution policy achieves **64.0%**, compared with **63.2%** for its strongest uniform-resolution alternatives; S1 further shows the benefit of conditioning retrieval and allocation on the current deficit. These aggregate findings support the design, while task-specific reliability on motion and temporal questions remains a limitation of the proxy.

### Reviewer 3279

**Evidence-deficit contribution and novelty.** Experiment S1 directly retains dual memory and the stopping gate while removing deficit guidance from selection and allocation. The resulting **62.5% to 64.0%** accuracy improvement, accompanied by fewer iterations and visual tokens, addresses the contribution beyond question relevance. Experiment S4 additionally retains a **1.6 pp** advantage at exactly two rounds. Together, these controls provide more targeted evidence than removing global memory entirely. S1 measures the combined guidance effect; it does not separately estimate the retrieval and allocation effects or their interaction.

The contribution is the use of one evolving deficit state to coordinate **where to retrieve next and how much visual detail to encode** within the budgeted dual-memory loop. We recognize that iterative search, memory, sufficiency verification, and adaptive resolution each have precedents:

| Related work | Relevant established mechanism | Focus of EviTrace's contribution |
|---|---|---|
| [VideoAgent](https://arxiv.org/abs/2403.10517) | Identifies missing information to guide iterative visual retrieval | Couples the evolving deficit to budgeted resolution allocation as well as temporal retrieval |
| [VideoLucy](https://arxiv.org/abs/2510.12422) | Hierarchical memory and iterative backtracking | Uses confirmed and unresolved evidence to coordinate temporal selection and visual detail |
| [REVEAL](https://arxiv.org/abs/2608.08612) | Explicit sufficiency verification and targeted retrieval of missing clues | Connects the evolving deficit to resolution decisions within the same control loop |
| [Q-Frame](https://arxiv.org/abs/2506.22139) | Query-aware frame selection and multi-resolution adaptation | Updates allocation and retrieval using unresolved evidence accumulated during reasoning |

The supplementary controls establish the value of this guidance within EviTrace. They do not establish superiority over a same-backbone reimplementation of each related agent.

**Reliability of stopping.** Experiment S3 implements the proposed continuation test: when the iteration cap permits, retrieval continues for one round after the gate accepts. Pooled accuracy increases by **0.2 pp**, while visual tokens increase by **41.8%**. This supports the gate's aggregate accuracy–cost balance. Because the table pools all evaluated questions, it does not separately establish the answer-change frequency or stopping reliability for questions requiring evidence across scenes.

**Lookup construction and practical cost.** The gain lookup uses question/deficit relevance and spatial-detail cues to estimate the benefit of resolution upgrades. The lookup's calibration is distinct from the stopping gate's temperature calibration; we will expand the description of its calibration data, target, and entry-estimation procedure. Experiment S6 now measures the full inference pipeline and shows **10.6% lower latency** than Uniform-1024. The manuscript's cumulative visual-token counts already include all iterations, so the timing result complements, rather than redefines, the original resource accounting.

### Reviewer 6F08

**Backbone dependence and baseline strength.** Experiment S5 adds Qwen2.5-VL-7B-Instruct and shows **60.7% to 62.0%** accuracy, alongside **62.4% to 64.0%** on Qwen3-VL-8B under the corresponding Uniform-1024 comparison. The gate is recalibrated on the independent development set for the new backbone. These within-backbone gains support transfer beyond the originally tested model. The baseline scores characterize the evaluated input policies and configurations; they are not intended as the models' maximum achievable performance or as evidence that newer backbones must outperform older ones under different settings. We will make the baseline inference configuration more explicit in the manuscript.

**Evidence quality and iterative-comparison fairness.** S1 removes the deficit term while retaining the surrounding framework; S4 fixes both methods to exactly two rounds with the same candidate pool and budget caps. These experiments show that question relevance and additional iterations alone do not explain the observed benefit. They provide controlled internal comparisons, while a matched external-agent evaluation remains distinct. The benchmarks evaluate final-answer accuracy; timestamp citations make observations traceable, but independent evidence annotations would be needed to measure localization precision or recall. We therefore interpret the new results as evidence for the utility of deficit-guided inference, without claiming independently verified timestamp accuracy.

### Reviewer 54A3

**Direct ablation of deficit guidance.** S1 preserves the dual-memory structure, gate, and budgets, changing whether the current deficit guides temporal selection and resolution allocation. Accuracy improves by **1.5 pp**, with **13.0% fewer visual tokens**. This isolates the combined deficit-guidance contribution more directly than the original global-memory removal experiment.

**False confirmations.** The concern about timestamp support and memory consistency is valid: neither guarantees factual correctness. S2 adds the missing comparison under matched corruption. Deferral enabled versus disabled at 20% corruption yields **61.1% versus 59.5%** accuracy and **8.3% versus 11.5%** premature stopping. These results quantify the value of deferring conflicts; the natural false-confirmation rate is not measured by injected corruption.

**Equal iterations and runtime.** S4 fixes both variants to two rounds and the same 4096-token cap per round. EviTrace retains **63.6% versus 62.0%** accuracy at **7.4K versus 7.5K** cumulative tokens. S6 additionally includes the overhead of repeated reasoning and memory updates in the measured latency: **21.67 versus 24.23 seconds/question** for EviTrace and Uniform-1024. These controls address both the additional-iteration explanation and the distinction between visual-token savings and actual runtime.

### Reviewer 14B9

**Meaning and implementation of expected evidence gain.** The gain is a practical estimate of the usefulness of additional visual detail. In the manuscript, candidate relevance combines question and deficit relevance with weights **0.6 and 0.4**. This relevance and decoded-frame detail cues index the gain lookup. Allocation operates over **128-, 512-, and 1024-pixel** tiers with reported costs of **64, 256, and 1024 visual tokens**, respectively. Four low-resolution boundary anchors are charged to the **4096-token budget per round**, followed by greedy upgrades based on marginal estimated gain per token. These details specify how the estimate is used. We acknowledge that the lookup's calibration data, target, and entry-estimation procedure require fuller documentation, separately from the stopping gate's calibration, and will expand that description in the manuscript.

**Assessing global-evidence reliability.** Confirmed memory requires timestamped observational support and consistency with retained evidence, while conflicts remain unresolved. Experiment S2 provides direct evidence for the utility of this deferral: under 20% corruption, it improves accuracy by **1.6 pp** and reduces premature stopping by **3.2 pp**. The mechanism supports traceability and conflict handling; it does not provide independent factual verification of every stored observation.

## References

1. Xiaohan Wang, Yuhui Zhang, Orr Zohar, and Serena Yeung-Levy. *VideoAgent: Long-form Video Understanding with Large Language Model as Agent.* [arXiv:2403.10517](https://arxiv.org/abs/2403.10517).
2. Jialong Zuo et al. *VideoLucy: Deep Memory Backtracking for Long Video Understanding.* [arXiv:2510.12422](https://arxiv.org/abs/2510.12422).
3. Caijun Yan et al. *REVEAL: A Rubric-Guided Agent for Explicit Evidence Sufficiency Verification in Long-Video Question Answering.* [arXiv:2608.08612](https://arxiv.org/abs/2608.08612).
4. Shaojie Zhang et al. *Q-Frame: Query-aware Frame Selection and Multi-Resolution Adaptation for Video-LLMs.* [arXiv:2506.22139](https://arxiv.org/abs/2506.22139).
