# Case Study: Applying the Fairness Intervention Playbook to an AI Hiring System

## Introduction
This case study builds directly on the findings of the **Fairness Audit Playbook**, where an AI-powered resume screening system for software engineering recruitment was examined. The audit revealed several fairness concerns, including:  

- **Protected attributes**: Gender and Age  
- **Proxy variables**: University prestige and Graduation year  
- **Critical risks**: Gender bias, Age discrimination, and socio-economic filtering via proxies  
- **Fairness definitions**: Equal Opportunity (primary), Demographic Parity (secondary, for monitoring), and Intersectional Equal Opportunity (for women over 40)  
- **Validation gates**: Equal Opportunity (EO) and Intersectional EO gaps required to be ≤ 5 percentage points  

The purpose of this case study is to demonstrate how the **Fairness Intervention Playbook** systematically addresses these risks through four integrated stages: causal analysis, pre-processing, in-processing, and post-processing interventions.  

---

## Part 1 – Causal Fairness Toolkit

### Intervention
- Constructed a causal Directed Acyclic Graph (DAG) to map pathways:  
  - Gender → Employment history → Outcome  
  - Prestige → Socio-economic status proxy → Outcome  
  - Graduation year → Age proxy → Outcome  
- Classified prestige and graduation year as **unfair pathways**.  
- Retained income and technical skills as **legitimate predictors**.  

### Validation and Transition
- At least 90% of relevant pathways mapped → Pass  
- Three counterfactual queries tested (gender flip, age flip, prestige removal) → Pass  
- Fair vs. unfair pathways explicitly documented → Pass  

**Result**: Stage validated.  
**Transition**: Proceed to **Part 2 – Pre-processing Toolkit**.  

---

## Part 2 – Pre-Processing Fairness Toolkit

### Intervention
- **Reweighting**: Increased weights assigned to women and candidates aged 40 and above.  
- **Resampling**: Stratified sampling applied to balance representation within ±3 percentage points of the population.  
- **Proxy Mitigation**: Prestige down-weighted and graduation year binned into ranges.  

### Validation and Transition
- Representation gaps reduced to within ±3 percentage points → Pass  
- Proxy-feature correlation reduced by 83% → Pass  
- Synthetic augmentation tested but deferred → Monitor  

**Result**: Dataset D′ prepared, subgroup representation corrected.  
**Transition**: Proceed to **Part 3 – In-processing Toolkit**.  

---

## Part 3 – In-Processing Fairness Toolkit

### Intervention
- Trained fairness-aware classifier using a constrained objective:  
  $\[
  \mathcal{L} = L_{task} + \lambda \cdot EO_{gap}
  \]$  
- Added regularization penalty to minimize disparities by gender and age.  
- Performed hyperparameter tuning using Pareto trade-off curves to balance fairness and accuracy.  

### Validation and Transition
- Equal Opportunity gap reduced by more than 20% with less than 5% accuracy loss → Pass  
- Adversary AUC ≤ 0.55, confirming minimal leakage of protected attributes → Pass  
- Trade-off curve documented and reviewed → Pass  

**Result**: Fairness-aware model θ′ trained.  
**Transition**: Proceed to **Part 4 – Post-processing Toolkit**.  

---

## Part 4 – Post-Processing Fairness Toolkit

### Intervention
- **Threshold Optimization**: Applied group-specific thresholds to equalize true positive rates.  
- **Calibration**: Implemented Platt scaling for gender × age subgroups.  
- **Score Transformation**: Adjusted risk scores with fairness factors (e.g., women = 0.97, men = 1.02).  

### Validation and Transition
- Equal Opportunity gap ≤ 5 percentage points → Pass  
- Intersectional EO (women 40+) ≤ 5 percentage points → Pass  
- Demographic Parity reduced but remained 7.1 percentage points → Monitor  
- Calibration Expected Calibration Error (ECE) ≤ 0.05 → Pass  

**Result**: Predictions corrected for fairness across Equal Opportunity and intersectional fairness. Demographic Parity improved but is flagged for monitoring.  
**Transition**: Intervention cycle completed successfully.  

---

## Results Summary

### Comparison of Metrics: Before vs. After Intervention

| Metric (Gap) | Baseline (Before) | Post-Intervention | Target | Status |
| :--- | :---: | :---: | :---: | :---: |
| **Equal Opportunity (TPR Diff)** | 12.7 pp | **3.8 pp** | ≤ 5 pp | Pass |
| **Intersectional EO (Women 40+ TPR)** | 16.9 pp | **4.5 pp** | ≤ 5 pp | Pass |
| **Demographic Parity (Selection Rate)** | 9.2 pp | **7.1 pp** | ≤ 5 pp | Monitor |
| **Overall Accuracy** | 88.1% | **86.3%** | N/A | Acceptable Trade-off |

---

## Conclusion
The AI Hiring System case study illustrates how the **Fairness Audit Playbook** and the **Fairness Intervention Playbook** form a coherent, end-to-end framework for fairness governance.  

- **Causal analysis** identified sources of unfairness.  
- **Pre-processing** corrected imbalances and reduced proxy effects.  
- **In-processing** embedded fairness constraints within training.  
- **Post-processing** adjusted thresholds and calibrated outputs for residual disparities.  

The final evaluation showed that Equal Opportunity and Intersectional EO both passed the fairness gates, Demographic Parity improved but remained in the monitor zone, and overall accuracy was reduced slightly (−1.8%) but within an acceptable range.  

This confirms that the Playbook provides a repeatable methodology: **audit bias, intervene systematically, validate with thresholds, and ensure accountability for fairness outcomes.**
