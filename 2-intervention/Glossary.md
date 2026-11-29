# Glossary of Abbreviations

This glossary lists the key abbreviations and technical shorthand used across the **Fairness Intervention Playbook** documents.

---

## General Fairness Metrics

- **EO** — *Equal Opportunity*  
  Ensures that true positive rates (TPR) are similar across groups.  

- **DP** — *Demographic Parity*  
  Requires that the proportion of positive predictions is equal across groups.  

- **EOdds** — *Equalized Odds*  
  Extends EO to require both equal true positive rates (TPR) and equal false positive rates (FPR).  

- **PPV** — *Positive Predictive Value*  
  Also called *precision*. Measures how many positively predicted cases are truly positive.  

- **TPR** — *True Positive Rate*  
  Also known as *recall*. Proportion of actual positives correctly predicted.  

- **FPR** — *False Positive Rate*  
  Proportion of actual negatives incorrectly predicted as positive.  

- **ECE** — *Expected Calibration Error*  
  A measure of how well predicted probabilities align with actual outcomes.

---

## Model Training and Optimization

- **DAG** — *Directed Acyclic Graph*  
  A visual representation of causal pathways linking attributes, features, and outcomes.  

- **θ (theta)** — Model parameters. In the playbook, **θ′** refers to the fairness-aware version of the model after intervention.  

- **λ (lambda)** — Trade-off weight between accuracy and fairness in constrained optimization.  

- **η (eta)** — Regularization weight controlling the penalty for unfairness.  

- **α (alpha)** — Scalarization parameter for multi-objective optimization, balancing accuracy vs. fairness.  

---

## Statistical Notation

- **pp** — *Percentage Points*  
  Absolute difference between two percentages. Example: 30% vs 25% = 5 pp.  

- **CI** — *Confidence Interval*  
  A range of values (usually 95%) within which the true metric is expected to fall.  

- **AUC** — *Area Under the ROC Curve*  
  Measures how well a model separates positive from negative cases.  

---

## Process and Resources

- **FTE** — *Full-Time Equivalent*  
  Standard measure of work effort, where 1.0 FTE = one person working full-time for a given duration.  

- **D′ (D prime)** — Debiased dataset produced after pre-processing interventions (e.g., reweighting, resampling).  

---

