# Part 3: Advanced Architecture Cookbook

---

## 1. Introduction

In a real product, you rarely have just one kind of model. There may be an LLM for support chat, a recommender for ranking candidates, an NLP classifier for screening, and a vision model for document capture. **One fairness method won’t fit all of these.**

This **Advanced Architecture Cookbook** gives **practical, ready‑to‑use recipes** for each major stack so teams don’t start from zero. It is written for organizations, not a class project, and it **plugs directly into** the patterns you already set in:

- **Part 1 (Fair AI Scrum):** user stories, FAIR acceptance criteria, DoD checks, and sprint rituals.
- **Part 2 (Org Integration & Governance):** roles/decision rights, gates (Data → Design → Pre‑deploy → Monitoring), and evidence requirements.

**How this connects**
- **Inputs from Part 1:** chosen fairness definition & thresholds in SAFE/FAIR, DoD items, risk tags.  
- **Inputs from Part 2:** gate checklists, owners/sign‑offs, waiver rules, alert thresholds.  
- **Outputs from this part:** architecture‑specific **tests**, **metrics with uncertainty**, **mitigation knobs**, and a small **evidence packet** (model‑card annex + notes) that satisfies Part‑2 gates and Part‑1 DoD.

Goal is simple: keep **the same governance and Scrum rhythm** across the company, while giving each architecture the **right tools** to meet those expectations.

### Inputs & Outputs (at a glance)
- **Inputs from Part 1:** SAFE stories, FAIR criteria, DoD fairness checks, risk tags.
- **Inputs from Part 2:** Gate checklists (Data → Design → Pre‑deploy → Monitoring), owners/sign‑offs, waiver rules, alert thresholds.
- **Outputs from this part:** Architecture‑specific **tests**, **metrics with uncertainty**, **mitigation options**, and a concise **evidence packet** (model‑card annex + limitation notes) that satisfies Part‑2 gates and Part‑1 DoD.

---

## 2. Learning Objectives

By the end of this part, a team should be able to:

- Pick the **right fairness levers** for LLMs, recommenders/ranking systems, vision, and NLP classification.
- Apply **architecture‑specific metrics** (e.g., exposure parity for ranking, calibration for recommenders, behavioral tests for NLP, refusal/toxicity parity for LLMs).
- Run lightweight but rigorous **validation** with subgroup + intersection views and confidence intervals.
- Produce **evidence packets** (model cards, fairness decision notes) that leadership and auditors can understand.

---

## 3. Methodology (Common Skeleton Across Architectures)

1) **Scope & harm model** — What can go wrong for users; which fairness definition fits the harm.  
2) **Data lineage & subset selection** — Dataset genealogy, representational coverage, and purposeful subset balancing.  
3) **Probes & tests** — Architecture‑appropriate stress tests (CheckList for NLP, prompt suites for LLMs, exposure tests for ranking).  
4) **Interventions** — Pre‑, in‑, and post‑processing levers specific to the stack.  
5) **Validation** — Metrics + uncertainty for groups and 1–2 key intersections.  
6) **Documentation** — Short model card annex + limitations + monitoring hooks.

> Keep it simple: one page of decisions, one notebook/script of tests, one small chart per key metric.

---

## 4. Architecture Recipes

### 4.1 Large Language Models (LLMs)

**Use‑cases:** support chat, explanations, candidate summaries.  
**Key risks:** toxicity, stereotyping, hallucination, inconsistent refusals, privacy leaks.

**Levers**  
- **Pre‑processing:** Safe prompt patterns; instruction fine‑tuning with curated, diverse data; red‑team augmentation.  
- **In‑processing:** Alignment/guardrail adapters; refusal/justification policies; domain safety layers.  
- **Post‑processing:** Output filters (toxicity/PII), safety classifiers, response rewriting, refusal harmonization.

**Tests**  
- **Refusal parity:** Similar refusal rates across groups and **intersections** (e.g., gender×age).  
- **Toxicity/harassment checks** (automated + spot human review).  
- **Hallucination risk:** Grounding to citations; consistency across paraphrases.  
- **Behavioral suites:** Scenario prompts that vary only protected attributes.

**Metrics**  
- Refusal rate parity (absolute diff ≤ target, e.g., ≤ 3 pp).  
- Toxicity flag rate parity; false‑positive review rate.  
- Faithfulness score (supported claims %) and variance across groups.

**Validation**  
- Bootstrap CIs on parity gaps; human adjudication sample; store prompts/outputs as test fixtures.

**Documentation**  
- Short **LLM card**: guardrail versions, prompt library hash, refusal policy, known gaps, monitor hooks.

---

### 4.2 Recommenders & Ranking Systems

**Use‑cases:** job recommendations, candidate ranking, feed ordering.  
**Key risks:** exposure starvation, popularity loops, group under‑visibility, mis‑calibration.

**Levers**  
- **Pre‑processing:** Debias training interactions; balance seed exposure; de‑duplicate near‑copies.  
- **In‑processing:** **Exposure‑aware** or **calibrated** ranking objectives; fairness‑constrained learning‑to‑rank.  
- **Post‑processing:** **Re‑ranking** for exposure parity; caps on dominance; diversity promotion.

**Tests**  
- **Exposure parity** by group & intersection at top‑K.  
- **Calibration** of click/engagement probabilities (predicted vs. observed by group).  
- **Feedback loop probes:** simulate popularity shock; check group drift.

**Metrics**  
- **Exposure parity gap** (target ≤ configurable pp at K).  
- **Calibrated recommendations** error (per Steck, 2018).  
- **Fairness of exposure** indices (per Singh & Joachims, 2018).  
- Trade‑off charts: NDCG / MAP vs. exposure gap.

**Validation**  
- Offline replay with stratified splits; bootstrap CIs; sensitivity to K.  
- Online: holdback or interleaving tests with harm safeguards.

**Documentation**  
- **Ranking card**: objective variant, K values, parity targets, diversity knobs, rollback plan.

---

### 4.3 NLP Classification (Intent/Moderation/Screening)

**Use‑cases:** resume screening tags, intent detection, moderation.  
**Key risks:** spurious correlations, dialect bias, topic leakage.

**Levers**  
- **Pre‑processing:** Dataset audit; balanced subset selection with diversity metrics; augmentation for dialects.  
- **In‑processing:** Adversarial training for spurious cues; group‑robust objectives.  
- **Post‑processing:** Threshold per group (if permitted); human‑in‑the‑loop escalations.

**Tests**  
- **CheckList‑style behavioral tests** (Ribeiro et al.): Minimal pairs that flip only protected attributes/dialects.  
- **Counterfactual sensitivity**: label stability under protected‑attribute swaps.  
- **Dialect/locale probes** with human spot checks.

**Metrics**  
- **Equal Opportunity/TPR** gap; **FPR** gap; macro‑F1 by group & intersections.  
- Behavioral test pass‑rate.

**Validation**  
- Confidence intervals per metric; ablations to show source of gains.

**Documentation**  
- **NLP card**: dataset lineage, augmentation recipes, CheckList coverage, known limitations.

---

### 4.4 Vision Models (Detection/Classification)

**Use‑cases:** ID document capture, face/pose cues, quality screening.  
**Key risks:** lighting/skin‑tone sensitivity, device bias, background confounding.

**Levers**  
- **Pre‑processing:** Dataset genealogy check; purposeful **subset selection** for lighting/skin‑tone/device balance; artifact removal.  
- **In‑processing:** Group‑aware sampling; cost‑sensitive training; calibration layers.  
- **Post‑processing:** Confidence thresholds per operating point; human review for low‑confidence regions.

**Tests**  
- **Subgroup error heatmaps** (tone×lighting×device).  
- **Counterfactual crops/augmentations**: does the decision flip?  
- **Device A/B**: camera pipeline differences.

**Metrics**  
- TPR/FNR/FPR by subgroup; calibration error; coverage at fixed precision.

**Validation**  
- Stratified eval; bootstrapped CIs; field tests on held‑out devices.

**Documentation**  
- **Vision card**: capture settings, subset selection notes, augmentation matrix, limits.

---

## 5. Implementation Guidance

**Decision points**  
- Which architecture levers are **allowed** (policy/compliance) vs. off‑limits?  
- What parity targets are realistic for this release; what requires a waiver?  
- Which intersections are **highest risk** given the use‑case?  
- What is the **rollback** if online signals show harm?

**Risks**  
- Over‑correcting and damaging utility (track paired utility metrics).  
- Hidden data lineage problems (fix subset selection, document genealogy).  
- Alert fatigue from too many metrics (pick 2–3 that match the harm model).  
- Intersectional fragility (report CIs; plan data collection).

**Evidence to keep**  
- Test suites (prompts, CheckList files, ranking probes), metric notebooks + CIs, model card annex, limitation notes, waiver memos with deadlines.

---

## 6. Validation Framework

- **Process health:** recipe followed; tests run; docs updated; owners sign‑off.  
- **Outcome metrics (by arch):**  
  - **LLM:** refusal parity, toxicity parity, faithfulness.  
  - **Recs/Ranking:** exposure gap@K, calibration error.  
  - **NLP:** TPR/FPR gaps, CheckList pass‑rate.  
  - **Vision:** subgroup TPR/FNR, calibration.
- **Review gates:** Data → Design → Pre‑deploy → Monitoring triggers (same as Part 2), with pass/monitor/fail logic.

---

## 7. Organizational Considerations

**Effort**  
- Initial setup: ~1–2 weeks to stand up initial fairness tests per architecture (LLM, recommender, NLP, vision).  
- Ongoing: amortized into CI/CD with minimal extra cost per release.  

**Roles (People)**  
- **Architecture Lead:** Adopts the relevant recipe; curates tests and metrics for the stack.  
- **Data Science / ML (DS/ML):** Implements probes, computes subgroup + intersectional metrics with uncertainty, updates model card annex.  
- **Developers / Engineering (Dev/Eng):** Wire re-ranking, filters, guardrails; ensure CI/CD hooks.  
- **Quality Assurance (QA):** Automates behavioral tests; verifies gate compliance.  
- **Product Owner / Scrum Master (PO/SM):** Prioritize fairness tasks; safeguard cadence; handle waivers.  
- **Legal / Policy:** Signs off on design choices with regulatory implications (e.g., per-group thresholds if permitted).  

**Time (per rollout cycle)**  
- Week 1: Select priority recipes (LLM refusal parity, ranking exposure parity, NLP CheckList, vision subgroup tests).  
- Week 2: Implement probes, compute metrics with bootstrap CIs, update model card annexes.  
- Week 3+: Integrate tests into CI/CD pipelines; monitor alerts and document results in waiver memos where needed.  

**Training**  
- Lightweight “brown-bag” sessions to align team knowledge:  
  - LLM guardrails & refusal parity.  
  - Ranking exposure & calibration.  
  - CheckList basics for NLP.  
  - Dataset genealogy for vision models.  


---

## 8. Adaptability

- **Small teams:** start with 1–2 probes + 2 metrics per architecture, grow from there.  
- **High‑risk domains:** tighten thresholds; add human oversight; require Steering sign‑off.  
- **LLM agents & tool use:** add function‑call audits; permission scoping; refusal justifications.  
- **Multilingual settings:** run tests across locales/dialects; align with UX research.

---

## 9. Limitations & Future Improvements

**Limitations:** Metrics can miss qualitative harm; subgroup sizes vary; vendor models reduce observability.  
**Future:** More automated **subset selection** with diversity constraints; richer **behavioral test libraries**; standardized **exposure dashboards**; participatory red‑team reviews.

---

## 10. Handoff to Regulatory Compliance & Risk Alignment

**What we pass forward**
- **Mapped obligations:** For each architecture, link the chosen **fairness definitions/metrics** to applicable regulatory duties (e.g., documentation, transparency, non‑discrimination).
- **Evidence bundle:** Model‑card annex, behavioral test fixtures, subgroup/intersectional metrics with CIs, mitigation rationale, and waiver memos (if any).
- **Risk‑tier alignment:** Tag results by product risk tier to determine which **governance gates** and approvers are required in Part 4.
- **Monitoring hooks:** Alert thresholds and drift tests to be registered in compliance monitoring.

These artifacts become the **starting inputs** for Part 4 to translate technical evidence into concrete compliance and risk‑management steps.

---

## 11. References

- Mitchell, M., Baker, D., Moorosi, N., Denton, E., Hutchinson, B., Hanna, A., & Smart, A. (2022). Diversity and inclusion metrics in subset selection. *AIES 2022*. https://doi.org/10.1145/3514094.3534154
- Denton, E., Hanna, A., Amironesei, R., Smart, A., & Nicole, H. (2021). On the genealogy of machine learning datasets: A critical history of ImageNet. *Big Data & Society*, 8(2). https://doi.org/10.1177/20539517211035955
- Ribeiro, M. T., Wu, T., Guestrin, C., & Singh, S. (2020). Beyond accuracy: Behavioral testing of NLP models with CheckList. *ACL 2020*. https://doi.org/10.18653/v1/2020.acl-main.442
- Steck, H. (2018). Calibrated recommendations. *RecSys 2018*. https://doi.org/10.1145/3240323.3240372
- Singh, A., & Joachims, T. (2018). Fairness of exposure in rankings. *KDD 2018*. https://doi.org/10.1145/3219819.3220088
- Sonboli, N., Smith, J. J., Cabral, F. S., Kamar, … **[Reference details incomplete — please provide full citation and I’ll update here.]**

---

## 12. Navigation

- Back to **[Part 2: Org Integration & Governance](organizational_integration_governance_toolkit.md)**  
- Next: **[Part 4: Regulatory Compliance & Risk Alignment](regulatory_compliance_risk_alignment.md)**

