# Fairness Definition Selection

## 1. Purpose

After mapping **historical biases** and intersectional risks, the next step in our Fairness Audit Playbook is to decide **what “fair” actually means for our AI system** in a way that is **measurable, explainable, and implementable**.

This is not just a mathematical step but it is a **value decision** that connects our organization’s ethics, legal obligations, and practical business needs to technical definitions.

## 2. Why This Step Matters

Choosing the wrong fairness definition can:
- Create **misleading fairness scores** (system “looks” fair but isn’t).
- Waste resources on metrics that don’t address real-world harm.
- Fail to satisfy compliance with laws like the EU AI Act or anti-discrimination rules.

Getting it right means:
- We can **quantitatively check fairness** during development and deployment.
- We avoid mismatched expectations between engineering, compliance, and stakeholders.
- We set a **clear baseline for bias mitigation work** in the next stages.

---

## 3. Categories of Fairness Definitions

We work with three main perspectives, each with its own pros, cons, and applicability.

### 3.1 Group Fairness
- **Idea:** Similar treatment for demographic groups (e.g., men/women, age brackets, ethnic categories).
- **Metrics:**
  - **Demographic Parity (Statistical Parity):** Same selection rate across groups.
  - **Equal Opportunity:** Same true positive rate for qualified individuals across groups.
  - **Equalized Odds:** Same TPR and FPR across groups.
  - **Predictive Parity:** Positive predictions mean the same thing for all groups.
- **Example:** In a hiring AI, equal opportunity ensures equally qualified candidates have the same selection probability.
- **When to use:** When **representation and anti-discrimination law compliance** are top priority.
- **Risk:** Might conflict with merit-based or performance-based goals.

```mermaid
flowchart TD
    ROOT["Fairness Definition<br/>Incompatibilities"]

    %% Main branches
    STAT["Statistical Constraints"]
    ETHICS["Ethical Trade-offs"]
    FRAMEWORK["Fairness Definition<br/>Selection Framework"]
    IMPL["Implementation Challenges"]

    %% Statistical Constraints children
    ERR["Error Rate Disparities"]
    BASE["Base Rate Differences"]
    PROC["Procedural vs. Distributive"]

    %% Ethical Trade-offs children
    CALIB["Calibration-Balance Tension"]
    MERIT["Merit vs. Representation"]

    %% Framework children
    OPT["Optimization Complexity"]
    GROUP["Group vs. Individual"]

    %% Implementation Challenges children
    DATAREQ["Data Requirements"]
    PERF["Performance Trade-offs"]

    %% Connections
    ROOT --> STAT
    ROOT --> ETHICS
    ROOT --> FRAMEWORK
    ROOT --> IMPL

    STAT --> ERR
    STAT --> BASE
    STAT --> PROC

    ETHICS --> CALIB
    ETHICS --> MERIT

    FRAMEWORK --> OPT
    FRAMEWORK --> GROUP

    IMPL --> DATAREQ
    IMPL --> PERF

    %% Cross-links (dotted)
    STAT -.-> CALIB
    STAT -.-> MERIT
    ETHICS -.-> OPT
    ETHICS -.-> GROUP
    FRAMEWORK -.-> DATAREQ
    FRAMEWORK -.-> PERF

    %% Styling
    classDef root fill:#ECEFF1,stroke:#000,stroke-width:1px,color:#000
    classDef branch fill:#E8EAF6,stroke:#000,stroke-width:1px,color:#000
    classDef leaf fill:#FFFFFF,stroke:#000,stroke-width:1px,color:#000

    class ROOT root
    class STAT,ETHICS,FRAMEWORK,IMPL branch
    class ERR,BASE,PROC,CALIB,MERIT,OPT,GROUP,DATAREQ,PERF leaf
```

### 3.2 Individual Fairness
- **Idea:** Similar individuals should get similar predictions, regardless of group membership.
- **Key Methods:**
  - **Similarity-Based Fairness (Dwork et al.):** Define a similarity metric in input/output space.
  - **Fairness Through Awareness:** Explicitly design task-specific similarity measures.
- **Example:** Two loan applicants with the same credit profile should receive similar loan terms, even if from different demographic groups.
- **When to use:** When **case-by-case consistency** is more important than aggregate representation.
- **Risk:** Defining “similar” is subjective and context-heavy.

### 3.3 Counterfactual Fairness
- **Idea:** A person should receive the same prediction in a hypothetical world where only their protected attribute changes.
- **Steps:**
  - Build a causal model.
  - Identify legitimate vs. problematic causal paths.
  - Remove or adjust effects from problematic paths.
- **Example:** College admissions = Would the same student be admitted if they were of a different gender, assuming all other qualifications remained the same?
- **When to use:** When **causal reasoning** about fairness is feasible and data-rich.
- **Risk:** Requires strong causal assumptions and domain expertise.

---

## 4. Impossibility Theorems:  Why Trade-offs Are Inevitable
- **Kleinberg et al. (2016):** Can’t have calibration, equal opportunity, and equalized odds all at once.
- **Chouldechova (2017):** If base rates differ, can’t have equal FPR, equal FNR, and equal PPV simultaneously.
- **Takeaway:** We must **pick what to prioritize** based on context, not try to satisfy everything.



---

## 5. Intersectionality Considerations
- Check metrics across **combined attributes** (e.g., women + minority ethnicity), not just single categories.
- Example: Gender Shades study = facial recognition worked well for lighter-skinned men but poorly for darker-skinned women, even though gender-only and race-only metrics looked fine.
- In our audits:
  - Extend group metrics to multiple attributes.
  - Adjust similarity metrics for intersectional effects.
  - Build counterfactual models with multi-attribute changes.

---

## 6. Practical Selection Framework

**Step 1 – Context Analysis**
- Domain-specific constraints (healthcare, finance, hiring).
- Historical biases from previous step.
- Regulatory obligations.

**Step 2 – Stakeholder Mapping**
- Identify what each group cares about: representation, accuracy, fairness perception.
- Document conflicting fairness goals.

**Step 3 – Definition Matching**
- Map stakeholder values to fairness definitions:
  - Egalitarian → Demographic Parity
  - Meritocratic → Equal Opportunity
  - Procedural fairness → Individual Fairness
  - Structural harm prevention → Counterfactual Fairness

**Step 4 – Trade-off Documentation**
- Clearly note which metrics were **not** chosen and why.
- Prepare justification for compliance and internal governance.

---

## 7. Output to Next Step (Bias Source Identification)

From this stage, you should have:
- **Chosen fairness definition(s)** to measure.
- **Formal metric formula(s)** to implement.
- **Contextual justification** for why these metrics fit your use case.
- **Intersectional extensions** defined.

These will feed into Bias Source Identification, where we check **where in the pipeline** these fairness gaps appear.

---

## 8. Validation Framework

To avoid purely descriptive audits, we introduce **validation criteria** for fairness definitions.  
These criteria help teams decide whether a system **passes, needs monitoring, or requires redesign**.

| Fairness Definition | Validation Threshold | Pass Condition | Action if Fail |
|---------------------|----------------------|----------------|----------------|
| **Statistical Parity** | Difference in selection rates ≤ 5% across groups | Model outputs balanced across groups | Review data balance, consider re-weighting or resampling |
| **Equal Opportunity** | TPR difference ≤ 5% across groups | Qualified individuals equally likely to be selected | Adjust thresholds, retrain with fairness-aware algorithms |
| **Equalized Odds** | Both TPR and FPR within ±5% across groups | Equal error rates across groups | Recalibrate decision boundary, explore fairness constraints |
| **Predictive Parity** | Precision gap ≤ 5% across groups | Positive predictions equally reliable | Post-processing adjustment or reject-option classification |
| **Individual Fairness** | Similarity score variance ≤ set tolerance | Similar profiles treated consistently | Redefine similarity metric, perform counterfactual testing |
| **Counterfactual Fairness** | Counterfactual prediction stability ≥ 95% | Prediction unchanged when only protected attribute changes | Redesign causal model, remove problematic causal paths |

**Handling Uncertainty:**  
- If metrics fall in a “gray zone” (e.g., 5–10% disparity), flag for **ongoing monitoring**.  
- If above 10%, system requires **bias mitigation intervention** before deployment.  
---
## 9. Effort Estimate (FTE)

For a typical medium-complexity system:

- **Time:** ~1 week  
- **FTE:** ~0.3 FTE (ML engineer + product manager + compliance officer)

---
## 10. Continue to Next Step
- **[← Back to Historical Context](Historical_Context.md)**
- **[→ Next Step: Bias Source Identification](sources_of_bias.md)**
---
## 11. References

- Barocas, S., Hardt, M., & Narayanan, A. (2020). *Fairness and machine learning: Limitations and opportunities.* Retrieved from [https://fairmlbook.org](https://fairmlbook.org)  
- Chouldechova, A. (2017). Fair prediction with disparate impact: A study of bias in recidivism prediction instruments. *Big Data, 5(2), 153–163.*  
- Ilvento, C. (2019). Metric learning for individual fairness. *arXiv preprint arXiv:1906.00250.* Retrieved from [https://arxiv.org/abs/1906.00250](https://arxiv.org/abs/1906.00250)  
- Goodman, B., & Flaxman, S. (2017). European Union regulations on algorithmic decision-making and a "right to explanation". *AI Magazine, 38(3), 50–57.* [https://doi.org/10.1609/aimag.v38i3.2741](https://doi.org/10.1609/aimag.v38i3.2741)  
- Kearns, M., Neel, S., Roth, A., & Wu, Z. S. (2018). Preventing fairness gerrymandering: Auditing and learning for subgroup fairness. *Proceedings of the 35th International Conference on Machine Learning*, 2564–2572.  






