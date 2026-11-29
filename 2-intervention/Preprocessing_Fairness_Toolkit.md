# Part 2: Data-Level Interventions (Pre-processing)

## 1. Introduction
The Pre-processing Fairness Toolkit focuses on **data-level interventions** to mitigate unfairness before model training begins.  
Since data is the foundation of every AI system, biased or imbalanced data will almost always produce biased outcomes.  

This toolkit provides methods to **rebalance, transform, and enrich datasets** so that protected groups are represented fairly. It ensures that downstream models learn patterns that reflect merit, not historical discrimination.

---

## 2. Learning Objectives
By the end of this component, practitioners should be able to:
- Detect and measure representation imbalances in datasets.  
- Apply **reweighting** and **resampling** to correct skewed distributions.  
- Implement **feature transformations** to reduce proxy discrimination.  
- Use **generative techniques** (e.g., GANs) to augment underrepresented groups.  
- Document and validate data-level fairness improvements before training.

---

## 3. Methodology

Below is a high-level overview of the Comprehensive Data Auditing process:

```mermaid
flowchart TD
    ROOT["Comprehensive Data Auditing"]

    REP["Representation Analysis"]
    CORR["Correlation Detection"]
    LABEL["Label Quality Assessment"]
    FAIR["Fairness Metrics"]

    DEMO["Demographic Composition"]
    INTER["Intersectional Coverage"]
    TEMP["Temporal Representation"]

    DCORR["Direct Correlations"]
    PROXY["Proxy Variables"]
    COND["Conditional Dependencies"]

    HB["Historical Bias"]
    ANNO["Annotator Effects"]
    ME["Measurement Error"]

    SP["Statistical Parity"]
    EO["Equal Opportunity"]
    EOD["Equalized Odds"]

    ROOT --> REP
    ROOT --> CORR
    ROOT --> LABEL
    ROOT --> FAIR

    REP --> DEMO
    REP --> INTER
    REP --> TEMP

    CORR --> DCORR
    CORR --> PROXY
    CORR --> COND

    LABEL --> HB
    LABEL --> ANNO
    LABEL --> ME

    FAIR --> SP
    FAIR --> EO
    FAIR --> EOD

    %% Styling
    classDef root fill:#ECEFF1,stroke:#000,stroke-width:1px,color:#000
    classDef branch fill:#E8EAF6,stroke:#000,stroke-width:1px,color:#000
    classDef leaf fill:#FFFFFF,stroke:#000,stroke-width:1px,color:#000

    class ROOT root
    class REP,CORR,LABEL,FAIR branch
    class DEMO,INTER,TEMP,DCORR,PROXY,COND,HB,ANNO,ME,SP,EO,EOD leaf
```
<p align="center"><small><em>Figure 2: Comprehensive Data Auditing Methodology</em></small></p>

### Step 1: Representation Analysis
- Compare dataset demographics against population benchmarks.  
- Identify underrepresented subgroups (e.g., women over 40 in hiring, minority neighborhoods in loan data).  
- Quantify imbalances as **percentage point (pp) gaps**.

### Step 2: Reweighting and Resampling
- **Reweighting**: Assign higher weights to samples from underrepresented groups so they contribute equally to learning.  
- **Resampling**: Over-sample minority groups or under-sample majority groups to balance distributions.  

### Step 3: Feature Transformation
- Detect features that act as **proxies** for sensitive attributes (e.g., ZIP code for race).  
- Apply transformations such as binning, normalization, or suppression to break proxy correlations.  

### Step 4: Generative Data Augmentation
- Use methods like **FairGAN** to synthesize new samples for underrepresented groups.  
- Ensure synthetic data preserves statistical validity while improving fairness coverage.  

### Step 5: Pre-processing Validation
- After interventions, recompute fairness metrics (e.g., demographic parity gap).  
- Compare **before vs after** distributions to ensure subgroup representation is within defined thresholds.  

---

## 4. Implementation Guidance
**Decision Points**
- Which subgroups are underrepresented and by how much?  
- Should the intervention prioritize reweighting (lighter, less disruptive) or resampling (heavier, structural)?  
- Is generative augmentation feasible given data privacy and quality constraints?  

**Risks**
- Over-sampling may lead to overfitting on minority groups.  
- Feature suppression may reduce predictive power.  
- Synthetic data may introduce artifacts if not validated.  

**Evidence Requirements**
- Demographic analysis reports (before and after intervention).  
- Documentation of reweighting or resampling procedure.  
- Proxy correlation tests and applied transformations.  
- Validation metrics showing subgroup gaps reduced.

---

## 5. Intersectionality Framework
Representation checks must extend to **intersectional groups**, not only single attributes.  
- Compare representation for combined categories (e.g., women × age × income).  
- Ensure interventions do not inadvertently fix one gap while worsening another.  
- Use subgroup bootstrap sampling for stability in small intersections.  

---

## 6. Outputs & Handoff
This stage produces:
- **Debiased dataset (D′)** with reweighting/resampling/transformations applied.  
- **Representation report** comparing subgroup shares before and after intervention.  
- **Proxy feature analysis log** (variables adjusted, suppressed, or transformed).  
- **Sample weighting file (wᵢ)** for training pipelines.  

These outputs directly feed into **Part 3: In-processing Toolkit**.

---

## 7. Validation

| Checkpoint | Validation Criteria | Pass | Monitor | Fail |
|------------|---------------------|------|---------|------|
| Representation Balance | Subgroup shares align with target benchmarks | ≤ ±3 pp gap | ±3–6 pp gap | > ±6 pp gap |
| Proxy Variable Mitigation | Correlation with protected attributes reduced | ≥80% reduction | 50–79% reduction | <50% reduction |
| Augmentation Quality | Synthetic samples validated statistically and ethically | Diversity + realism confirmed | Partial confirmation | Invalid/unusable data |
| Meta-Validation | Intervention effectiveness reviewed in next pipeline stage | Improvements align with downstream fairness | Mixed improvements | No measurable impact |

---

## 8. Organizational Considerations
- **Estimated Effort**: 1 FTE over 2–3 weeks for a mid-sized dataset.  
- **Roles Required**:  
  - Data Engineer (implementation of transformations).  
  - Fairness Analyst (identifying imbalances, proxies).  
  - Domain Expert (validating subgroup relevance).  
- **Time Requirements**:  
  - Representation audit: 3–5 days.  
  - Reweighting/resampling setup: 1 week.  
  - Generative augmentation (optional): 1 week.  

---

## 9. Limitations & Future Improvements
- **Limitations**:  
  - Risk of losing predictive accuracy if aggressive reweighting/resampling is applied.  
  - Synthetic augmentation depends on availability of robust generative models.  
  - Sensitive to population benchmark choice—different baselines may shift fairness results.  

- **Future Improvements**:  
  - Integration of adaptive reweighting during live model retraining.  
  - Improved GAN-based data augmentation with fairness guarantees.  
  - Automated tools to detect and suppress proxies without manual feature engineering.  

- **Less Effective Scenarios**:  
  - Streaming/real-time data where pre-processing is not feasible.  
  - Opaque third-party datasets where raw access is unavailable.

---
## 11. Continue To Next Step


Now that you’ve corrected representation imbalances and proxy features, you’re ready to move to the next stage of the Fairness Intervention Playbook: **Model-Level Interventions (In-Processing).**

← Back to [Causal Fairness Toolkit](Causal_Fairness_Toolkit.md)  
→ Next Step: [Part 3 — In-Processing Fairness Toolkit](InProcessing_Fairness_Toolkit.md)  

---
## 10. References
- Feldman, M., Friedler, S. A., Moeller, J., Scheidegger, C., & Venkatasubramanian, S. (2015). Certifying and removing disparate impact. *Proceedings of the 21th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*.  
- Kamiran, F., & Calders, T. (2012). Data preprocessing techniques for classification without discrimination. *Knowledge and Information Systems, 33*(1), 1–33.  
- Sattigeri, P., Hoffman, S. C., Chenthamarakshan, V., & Varshney, K. R. (2019). Fairness GAN: Generating datasets with fairness properties using a generative adversarial network. *IBM Journal of Research and Development, 63*(4/5), 3:1–3:9.  
- Madras, D., Creager, E., Pitassi, T., & Zemel, R. (2018). Learning adversarially fair and transferable representations. *International Conference on Machine Learning*, 3384–3393. http://proceedings.mlr.press/v80/madras18a.html  
- Angwin, J., Larson, J., Mattu, S., & Kirchner, L. (2016). Machine bias. *ProPublica*. Retrieved from https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing  

---
