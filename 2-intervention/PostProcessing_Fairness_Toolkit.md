# Part 4: Prediction-Level Interventions (Post-processing)

## 1. Introduction
The Post-processing Fairness Toolkit provides interventions applied **after model training**.  
It is designed for scenarios where retraining is infeasible due to cost, regulation, or operational constraints.  

Post-processing works directly with **model outputs (scores, probabilities, predictions)** to improve fairness without altering the underlying model.  
It enables rapid fairness adjustments in production pipelines, especially for third-party or legacy systems.

---

## 2. Learning Objectives
By the end of this component, practitioners should be able to:
- Implement **threshold optimization** to satisfy fairness definitions.  
- Apply **calibration techniques** for consistent probability interpretation across groups.  
- Design **score transformations** that enforce fairness while preserving predictive order.  
- Use **rejection classification** to defer uncertain or high-risk cases to human judgment.  
- Balance fairness improvements against performance and business metrics.  
- Integrate post-processing steps into live production systems.

---

## 3. Methodology

### 3.1 Threshold Optimization
Adjust group-specific decision boundaries to align with fairness criteria.

- **Demographic Parity**: Equal selection rates  
$\[
P(\hat{Y}=1 | A=a) = P(\hat{Y}=1 | A=b)
\]$

- **Equal Opportunity**: Equal true positive rates  
$\[
P(\hat{Y}=1 | Y=1, A=a) = P(\hat{Y}=1 | Y=1, A=b)
\]$

- **Equalized Odds**: Equal TPR and FPR across groups  
$\[
P(\hat{Y}=1 | Y=y, A=a) = P(\hat{Y}=1 | Y=y, A=b) \quad \forall y \in \{0,1\}
\]$

**Algorithm**:
1. Split validation data by protected group.  
2. Compute ROC curves for each group.  
3. Search thresholds \(t_g\) that satisfy fairness constraints.  
4. Select thresholds maximizing utility under constraints.

---

### 3.2 Calibration Across Groups
Ensures predicted probabilities mean the same across demographic groups.

- **Platt Scaling**: Logistic regression on scores  
$\[
P(Y=1|s) = \frac{1}{1 + \exp(-(As + B))}
\]$

- **Isotonic Regression**: Non-parametric monotonic mapping.  
- **Temperature Scaling**: Scaling logits by parameter \(T\):  
$\[
P(Y=1|s) = \frac{1}{1 + \exp(-s/T)}
\]$

**Steps**:
1. Plot reliability diagrams per group.  
2. Compute Expected Calibration Error (ECE).  
3. Apply calibration separately per group.  
4. Validate improvements in calibration gap.

---

### 3.3 Score Transformation
Transform scores to satisfy fairness definitions while preserving ranking.

- **Linear Scaling**:  
$\[
s'_g = \alpha_g \cdot s + \beta_g
\]$

- **Quantile Mapping**: Align score distributions across groups.  
- **Optimal Transport**: Find minimal transformation aligning distributions.

---

### 3.4 Rejection Option Classification
Strategically defer uncertain predictions to human review.

- **Confidence Thresholds**: Only automate when confidence ≥ τ.  
- **Selective Classification**: Balance coverage vs fairness.  
- **Cost-sensitive Rejection**: Prioritize human review for errors with high fairness impact.

---

## 4. Implementation Guidance
**Decision Points**
- Which fairness definition matters most (parity, equal opportunity, equalized odds, calibration)?  
- Can protected attributes be used at inference time (legally/ethically)?  
- Is speed or interpretability more critical?  

**Risks**
- Group-specific thresholds may be legally challenged.  
- Calibration may conflict with other fairness metrics (impossibility results).  
- Rejection may introduce human bias.  

**Evidence Required**
- Pre- vs post-intervention fairness metrics.  
- Documentation of thresholds and calibration functions.  
- Coverage-fairness curves (for rejection).  
- Subgroup analysis including intersections.

---

## 5. Intersectionality Framework
- Thresholds, calibration, and transformations must be validated on **intersectional subgroups** (e.g., young Black women).  
- Use **multi-dimensional ROC and calibration curves** for intersections.  
- Apply hierarchical smoothing for small subgroups.  
- Monitor intersectional fairness drift in production.

---

## 6. Outputs & Handoff
This stage produces:
- **Threshold configuration files** (per group or proxy).  
- **Calibration functions** (Platt, isotonic, scaling parameters).  
- **Transformed prediction datasets**.  
- **Rejection logs and human-AI workflow documentation**.  

These outputs feed into **Part 5: Fairness Intervention Playbook**, where all interventions are integrated.

---

## 7. Validation

| Checkpoint | Validation Criteria | Pass | Monitor | Fail |
|------------|---------------------|------|---------|------|
| Threshold Optimization | Fairness gaps ≤ tolerance (e.g., 3pp) | Achieved | Within 3–6pp | >6pp gap |
| Calibration | Group ECE ≤ 0.05 | Met | 0.05–0.1 | >0.1 |
| Score Transformation | Rank order preserved; fairness improved ≥20% | Both met | One met | None met |
| Rejection Strategy | Fairness improved per coverage curve | Documented | Partial | None |
| Meta-Validation | Intervention matches predicted impact | Yes | Partial | No |

---

## 8. Organizational Considerations
- **Effort**: 1–2 FTEs over 2–3 weeks.  
- **Roles**:  
  - ML Engineer (thresholds, calibration).  
  - Fairness Analyst (metric design).  
  - Compliance Expert (legal/operational compliance).  
- **Time**:  
  - Threshold optimization: 3–5 days.  
  - Calibration: 1 week.  
  - Transformations/rejection: 1 week.  

---

## 9. Limitations & Roadmap
- **Current Scope**: Thresholds, calibration, transformations, rejection integrated into pipelines.  
- **Next Scope**: Adaptive threshold recalibration under drift; multiaccuracy-based calibration.  
- **Long-term Scope**: Automated fairness-performance dashboards; intersectional monitoring at scale.  

Less effective when:  
- No access to group attributes at inference.  
- Very small subgroups with unstable estimates.  
- High-stakes real-time decisions with no human review capacity.

---
## 10. Continue To Next Step

Now that you’ve optimized thresholds, calibrated outputs, and adjusted predictions, you’re ready to review the **end-to-end Case Study** demonstrating how the toolkits work together.

← Back to [In Fairness Toolkit](InProcessing_Fairness_Toolkit.md)  
→ Next Step: [Case Study — Loan Approval System](Case_Study.md)  

---

## 11. References
- Buolamwini, J., & Gebru, T. (2018). Gender shades: Intersectional accuracy disparities in commercial gender classification. *Proceedings of FAT*, 77–91.  
- Corbett-Davies, S., Pierson, E., Feller, A., Goel, S., & Huq, A. (2017). Algorithmic decision making and the cost of fairness. *Proceedings of SIGKDD*, 797–806.  
- Kleinberg, J., Mullainathan, S., & Raghavan, M. (2016). Inherent trade-offs in the fair determination of risk scores. *arXiv preprint* arXiv:1609.05807.  
- Foulds, J. R., Islam, R., Keya, K. N., & Pan, S. (2020). An intersectional definition of fairness. *IEEE ICDE*, 1918–1921. https://doi.org/10.1109/ICDE48307.2020.00203  
- Wei, K., Lipton, Z. C., & Giles, C. L. (2020). FairSight: Visual analytics for fairness in decision making. *IEEE TVCG, 27*(2), 1327–1337. https://doi.org/10.1109/TVCG.2020.3030347  
- Lai, V., & Tan, C. (2019). On human predictions with explanations and predictions of ML models: A case study on deception detection. *Proceedings of FAT*, 29–38.  
