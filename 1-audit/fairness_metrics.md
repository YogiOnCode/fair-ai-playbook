# Fairness Metrics & Evaluation

## 1. Purpose

This section represents the **fourth stage** of the Fairness Audit Playbook.

By this point, we have:
- Mapped **historical inequities** ([Historical Context Assessment](Historical_Context.md)),
- Selected **appropriate fairness definitions** ([Fairness Definition Selection](fairness_definitions.md)), and
- Identified **specific bias risks** across the ML lifecycle ([Bias Source Identification](sources_of_bias.md)).

Now, we translate those conceptual and diagnostic steps into **quantitative fairness measurements**.  
The goal here is to **turn fairness into something we can measure, monitor, and improve**.

---

## 2. Why Metrics Matter

Without precise metrics, fairness remains **aspirational**.  
Metrics:
- Make bias visible.
- Allow systematic monitoring over time.
- Enable trade-off analysis between fairness and other objectives like accuracy.
- Create accountability in decision-making.

The **Fairness Metrics Tool** we define here will:
1. Select metrics based on bias risks identified earlier.
2. Implement them with statistical rigor.
3. Integrate them into ongoing model evaluation.

---

## 3. Metric Selection Framework

Metric choice depends on:
- **Bias type** (from Bias Source Identification).
- **Fairness definition** (from Fairness Definition Selection).
- **Application domain** and its regulatory/ethical requirements.

We will structure metrics in **three categories**:

1. **Group Fairness Metrics** – compare outcomes between demographic groups.
2. **Individual Fairness Metrics** – ensure similar individuals are treated similarly.
3. **Intersectional Fairness Metrics** – evaluate fairness across overlapping demographic identities.

---

## 4. Group Fairness Metrics

Group fairness metrics quantify **differences in outcomes across protected groups**.

| Metric | What It Measures |
|--------|-----------------|
| **Statistical Parity (Demographic Parity)** | Equal positive prediction rates across groups. |
| **Equal Opportunity** | Equal true positive rates across groups. |
| **Equalized Odds** | Equal TPR and FPR across groups. |
| **Predictive Parity** | Equal precision of positive predictions. |

 *Note:* Some metrics are **mutually incompatible** when base rates differ. This will require explicit trade-off decisions.

---

## 5. Individual Fairness Metrics

Individual fairness complements group fairness by checking **consistency of treatment**.

### 5.1 Similarity-Based Fairness
- **Principle:** "Similar individuals should receive similar outcomes."
- **Mathematical form (Dwork et al., 2012):**
This definition establishes that the difference in outcomes between two individuals (measured by $d_Y$) should be proportional to their actual similarity (measured by $d_X$). In other words, similar individuals should receive similar outcomes, with differences in outcomes justified only by relevant differences in their characteristics.

$$d_Y(M(x_i), M(x_j)) \le L \cdot d_X(x_i, x_j) \quad \text{for all individuals } i, j$$

Here $M$ is the model, $d_X$ measures how similar two individuals are, $d_Y$ measures how different their
outcomes are, and $L$ is a fixed constant (the Lipschitz condition).

### 5.2 Fairness Through Awareness (FTA)
- Requires **being aware** of protected attributes to design meaningful similarity measures.
- Example: Adjusting for educational barriers faced by minority candidates when defining similarity.

### 5.3 Counterfactual Fairness
- **Principle:** An individual’s prediction should not change if their protected attribute changes in a counterfactual world, while causally unrelated features remain the same.
- Useful in domains where causal pathways from protected attributes to outcomes are known.

---

## 6. Intersectional Fairness Metrics

- **Why:** Single-attribute analysis can hide harms at intersections.
- **Example:** A system may show equal accuracy by gender and by race, but still perform poorly for darker-skinned women (Buolamwini & Gebru, 2018).
- **Approach:**
  - Compute fairness metrics for combined attributes (e.g., race × gender).
  - Use **bootstrapping** to ensure statistical robustness with small subgroup sizes.
  - Visualize disparities at intersectional levels.

---

## 7. Statistical Validation & Robustness

Fairness metrics should not be interpreted without statistical rigor.

- **Confidence Intervals:** Quantify uncertainty, especially for small groups.
- **Significance Testing:** Distinguish real disparities from noise.
- **Resampling Techniques:** Bootstrap or jackknife for better stability estimation.
- **Distribution Shift Monitoring:** Ensure fairness holds over time.

---

## 8. Workflow Integration

From **Bias Source Identification** to Metrics:

| Bias Type | Stage | Linked Metric(s) |
|-----------|-------|------------------|
| Sampling Bias | Data | Statistical Parity |
| Measurement Bias | Data | Equal Opportunity |
| Loss Function Bias | Algorithm | Equalized Odds |
| Feedback Loop Bias | Feedback | Temporal Disparity Tracking |
| Access Bias | Deployment | Predictive Parity, Equal Opportunity |

---

## 9. Implementation Steps

1. **Map Bias Risks to Metrics** – Use outputs from [Bias Source Identification](sources_of_bias.md).
2. **Select Group + Individual + Intersectional Metrics** – Ensure multi-dimensional coverage.
3. **Implement Metric Calculations** – Use appropriate libraries (e.g., `fairlearn`, `AIF360`).
4. **Apply Statistical Validation** – Add confidence intervals and hypothesis testing.
5. **Visualize Results** – Include dashboards that combine fairness with accuracy/performance.
6. **Document Trade-Offs** – Explicitly note when improving one metric worsens another.

---

## 10. Outputs for Next Stage

From this stage, we produce a **Fairness Evaluation Report** containing:
- Raw metric values for each group, individual, and intersectional analysis.
- Confidence intervals and significance test results.
- Identified trade-offs and recommendations.
- Priority areas for intervention.

This feeds into:
- **Mitigation Strategy Design**
- **Ongoing Fairness Monitoring Plans**

---
## 11. Validation Framework

To make fairness evaluation actionable instead of descriptive, we define clear **pass/fail thresholds**:

| Metric | Validation Threshold | Pass Condition | Action if Fail |
|--------|----------------------|----------------|----------------|
| Statistical Parity | Difference ≤ 5% across groups | Balanced selection rates | Re-sample, re-weight, or adjust recruitment pipelines |
| Equal Opportunity | TPR difference ≤ 5% | Qualified individuals equally likely to be selected | Adjust decision thresholds or retrain with fairness-aware algorithms |
| Equalized Odds | TPR & FPR both ≤ ±5% difference | Equal error rates across groups | Recalibrate model, introduce fairness constraints |
| Predictive Parity | Precision gap ≤ 5% | Positive predictions equally reliable | Post-processing adjustment, reject-option classification |
| Individual Fairness | Variance in similarity-based outcomes ≤ tolerance | Similar candidates treated alike | Redefine similarity metric, apply counterfactual testing |
| Counterfactual Fairness | Prediction stability ≥ 95% | Protected attribute change does not alter outcome | Redesign causal pathways, remove proxy features |

**Uncertainty handling:**  
- If disparity = 5–10% → flag for monitoring.  
- If disparity >10% → bias mitigation required before deployment.  

---

## 12. Effort Estimate (FTE)

For a **medium-complexity AI system**:

- **Time:** ~2 weeks  
- **Team:** ML engineer, statistician, product manager  
- **FTE:** ~1.0 FTE  

**Breakdown:**  
- Metric implementation (0.4 FTE)  
- Validation/statistical analysis (0.4 FTE)  
- Documentation & reporting (0.2 FTE)  


## 13. Continue the Workflow

- **[← Back to Bias Source Identification](sources_of_bias.md)**
- **[← Home:Overview](README.md)**
---

## 14. References

- Chouldechova, A., & G'Sell, M. (2017). *Fairer and more accurate, but for whom?* arXiv preprint arXiv:1707.00046. https://arxiv.org/abs/1707.00046  
- Feldman, M., Friedler, S. A., Moeller, J., Scheidegger, C., & Venkatasubramanian, S. (2015). *Certifying and removing disparate impact.* KDD. https://doi.org/10.1145/2783258.2783311  
- Hardt, M., Price, E., & Srebro, N. (2016). *Equality of opportunity in supervised learning.* NeurIPS.  
- Dwork, C., Hardt, M., Pitassi, T., Reingold, O., & Zemel, R. (2012). *Fairness through awareness.* ITCS. https://doi.org/10.1145/2090236.2090255  
- Kearns, M., Neel, S., Roth, A., & Wu, Z. S. (2018). *Preventing fairness gerrymandering: Auditing and learning for subgroup fairness.* ICML. https://proceedings.mlr.press/v80/kearns18a.html  
- Veale, M., & Binns, R. (2017). *Fairer machine learning in the real world: Mitigating discrimination without collecting sensitive data.* Big Data & Society. https://doi.org/10.1177/2053951717743530  



