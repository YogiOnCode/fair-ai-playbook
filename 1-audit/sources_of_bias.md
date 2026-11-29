# Bias Source Identification

## 1. Purpose

This section forms the **third stage** in our Fairness Audit Playbook.

By this point, we have:
- **Mapped historical inequities and systemic risks** using the [Historical Context Assessment](Historical_Context.md), and
- **Selected fairness definitions and target metrics** based on our context and stakeholder priorities in the [Fairness Definition Selection](fairness_definitions.md).

The next critical step is to **systematically identify where bias may enter the AI pipeline**.  
This ensures that our fairness assessments are not blind to the specific technical and operational contexts in which our system operates.

In simple terms, this stage is about building a **“bias map”** , a structured record of:
1. The types of bias relevant to the system.
2. The stages in the ML lifecycle where they may occur.
3. The demographic groups most affected.
4. The fairness metrics from the previous step that they could compromise.
5. The potential intervention strategies.

---

## 2. Why This Stage Matters

Even if we have defined **what fairness means for our system**, those goals can be undermined if we do not understand **how** and **where** bias is introduced.

The benefits of bias source identification include:
- **Targeted Mitigation:** Resources can be directed to high-impact risk areas.
- **Metric Relevance:** The fairness metrics we compute in the next stage will be tied to actual bias risks.
- **Transparency & Accountability:** Stakeholders can trace each fairness issue back to a specific lifecycle stage.

---

## 3. Taxonomy of Bias Types

Drawing on our bias literature review and real-world case studies (as covered in Units 1–5 of the Bias module), we classify bias into the following categories.

### 3.1 Data Collection & Representation Bias

Biases embedded in the dataset used for training, validation, or evaluation.

**(a) Historical Bias**
- **Definition:** Arises when training data reflects historical inequities, regardless of the fairness of the current sampling process.
- **Example:** A hiring algorithm trained on historical recruitment data may inherit gender imbalances in technical roles (e.g., women being systematically underrepresented).
- **Indicators:**
  - Persistent outcome disparities aligning with known historical discrimination.
  - Target variables influenced by past prejudices.

**(b) Sampling Bias**
- **Definition:** Occurs when the sample data is not representative of the target deployment population.
- **Example:** Medical image classifiers trained primarily on lighter skin tones perform poorly for darker skin tones.
- **Indicators:**
  - Underrepresentation of specific demographic groups in dataset.
  - Skewed subgroup sizes relative to population benchmarks.

**(c) Measurement Bias**
- **Definition:** Bias introduced through the way attributes are measured or proxied.
- **Example:** Obermeyer et al. (2019)= healthcare algorithm underestimated Black patients’ needs because it used healthcare costs as a proxy for illness severity.
- **Indicators:**
  - Features with differing accuracy or meaning across groups.
  - Label quality variations by demographic.

**(d) Feature Representation & Encoding Bias**
- **Definition:** Bias introduced during data transformation or encoding.
- **Example:** Word embeddings associating “man” with “programmer” and “woman” with “homemaker” (Bolukbasi et al., 2016).
- **Indicators:**
  - Encodings that strip contextual nuances.
  - Over-simplified category codifications.

---

### 3.2 Algorithm Design & Implementation Bias

Bias introduced during model design, training, or optimisation.

**(a) Inductive Bias in Architecture**
- **Definition:** Built-in model assumptions favour certain patterns over others.
- **Example:** Two neural networks with different inductive biases may show different subgroup accuracy even when trained on identical data.

**(b) Loss Function & Objective Choice**
- **Definition:** Optimising solely for accuracy may worsen disparity in false positives or false negatives.
- **Example:** Models optimised for overall accuracy might fail equal opportunity goals.

**(c) Regularisation & Hyperparameter Bias**
- **Definition:** Parameter tuning based on global performance may disproportionately harm minority groups.

**(d) Evaluation Protocol Bias**
- **Definition:** Test data or evaluation methods fail to represent deployment conditions.
- **Example:** A facial recognition system tested only on adult faces may fail for children’s faces in production.

---

### 3.3 Feedback Loops & Amplification Effects

Bias that grows over time due to system outputs influencing future inputs.

**Runaway Feedback**
- **Example:** Ensign et al. (2018) = predictive policing sending more patrols to already over-policed areas, amplifying disparities.
- **Indicators:**
  - Increasing disparities in post-deployment metrics.
  - Model retraining from biased historical outputs.

---

### 3.4 Deployment & System Interaction Bias

Bias introduced during the operational use of the model.

**(a) Access & Interface Bias**
- **Definition:** Disparities caused by unequal access to system features or differences in usability.
- **Example:** Speech-to-text systems underperforming for strong regional accents.

**(b) Operational Context Bias**
- **Definition:** Differences in environment or use cases leading to disparities.
- **Example:** Fraud detection models tuned for urban transaction patterns misclassifying rural spending behaviour.

---

## 4. Bias Mapping Across the ML Lifecycle

Biases are not isolated events because they can emerge and compound at different lifecycle stages.

 **Data → Algorithm → Feedback → Deployment** 

---

## 5. Practical Bias Identification Framework

**Step 1 – Data Audit**
- Compare dataset demographics against target population benchmarks (from Historical Context Assessment).
- Analyse feature correlations with sensitive attributes.
- Identify proxy variables.

**Step 2 – Algorithm Audit**
- Evaluate subgroup performance for multiple architectures.
- Test against selected fairness metrics from the previous step.

**Step 3 – Feedback Audit**
- Simulate feedback loops before deployment.
- Track disparity trends in pilot deployments.

**Step 4 – Deployment Audit**
- Monitor access and usage statistics by demographic.
- Assess system performance across operational contexts.

---

## 6. Intersectional Bias Considerations

- **Why important:** A model can appear fair for single attributes but unfair for their combinations.
- **Approach:**
  - Compute fairness metrics for intersections (e.g., gender + ethnicity).
  - Test for fairness gerrymandering (system meeting group fairness on each attribute but failing at intersections).
- **Example:** Buolamwini & Gebru (2018) = largest facial recognition error rates for darker-skinned women.

---

## 7. Outputs for Next Step: Fairness Metrics & Evaluation

From this stage, we produce a **Bias Inventory Table** :

| Bias Type         | Stage       | Impacted Group(s)      | Linked Fairness Metric(s)         | Potential Intervention |
|-------------------|-------------|------------------------|------------------------------------|------------------------|
| Sampling Bias     | Data        | Rural applicants       | Demographic Parity                 | Stratified sampling, reweighting |
| Measurement Bias  | Data        | Black patients         | Equal Opportunity                  | Replace cost proxy with clinical needs |
| Loss Function Bias| Algorithm   | Minority candidates    | Equalized Odds                      | Add fairness constraints |
| Feedback Bias     | Feedback    | Over-policed areas     | Temporal disparity tracking         | Change patrol allocation logic |

This inventory feeds directly into **[Fairness Metrics & Evaluation](fairness_metrics.md)**, ensuring the metrics we compute are targeted and meaningful.


---
## 8. Validation Framework

Bias source identification should not stop at description.  
We introduce validation criteria so teams know when bias detection passes, requires monitoring, or needs intervention.

| Stage      | Validation Criteria                           | Pass Condition                                     | Action if Fail |
|------------|-----------------------------------------------|---------------------------------------------------|----------------|
| Data Audit | Dataset distribution within ±5% of population benchmarks | Demographics roughly representative               | Collect additional data, apply reweighting |
| Algorithm Audit | Subgroup performance gap ≤ 5% across fairness metric(s) | Fairness metric gaps under control                | Add fairness constraints, retrain models |
| Feedback Audit | No significant increase (>5%) in disparity after simulated loop | Feedback loop stable                              | Redesign retraining policy, adjust deployment |
| Deployment Audit | Usage and access rates similar across groups | No access or usability disparity                   | Improve accessibility, redesign interfaces |

**Handling Uncertainty:**  
- 5–10% disparity → flag for monitoring.  
- \>10% disparity → mitigation required before deployment.

This ensures bias source identification is actionable and links directly into **Fairness Metrics & Evaluation**.

---

## 9. Effort Estimate (FTE)

For a typical medium-complexity system:

- **Time:** 1–2 weeks  
- **FTE:** ~0.7 FTE (data scientist + domain expert + ML engineer)  

---
## 10. Continue to Next Step

- **[← Back to Fairness Definition Selection](fairness_definitions.md)**
- **[→ Next Step: Fairness Metrics & Evaluation](fairness_metrics.md)**
---
## 11. References

- Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). *Dissecting racial bias in an algorithm used to manage the health of populations.* Science, 366(6464), 447–453. https://doi.org/10.1126/science.aax2342  
- Buolamwini, J., & Gebru, T. (2018). *Gender shades: Intersectional accuracy disparities in commercial gender classification.* In FAT* (pp. 77–91). https://proceedings.mlr.press/v81/buolamwini18a.html  
- Kleinberg, J., Ludwig, J., Mullainathan, S., & Rambachan, A. (2018). *Algorithmic fairness.* AEA Papers and Proceedings, 108, 22–27. https://doi.org/10.1257/pandp.20181018  
- Suresh, H., & Guttag, J. V. (2021). *A framework for understanding sources of harm throughout the machine learning life cycle.* EAAMO ’21. https://dl.acm.org/doi/10.1145/3465416.3483305  
- Selbst, A. D., Boyd, D., Friedler, S. A., Venkatasubramanian, S., & Vertesi, J. (2019). *Fairness and abstraction in sociotechnical systems.* FAT* (pp. 59–68). https://doi.org/10.1145/3287560.3287598  



