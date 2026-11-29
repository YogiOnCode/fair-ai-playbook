# Part 3: In-Processing Fairness Toolkit

## 1. Introduction
This toolkit embeds fairness **directly into the model training process**, addressing residual bias that persists even after data pre-processing.  
Instead of only fixing inputs (Part 2) or adjusting outputs (Part 4), in-processing integrates fairness **into the optimization itself**—the model learns fair patterns by design.

---

## 2. Learning Objectives
By the end of this component, practitioners should be able to:
- Translate fairness definitions into **optimization constraints and penalties**.  
- Implement **constrained optimization** with fairness-aware objectives.  
- Design and train **adversarial debiasing networks**.  
- Apply **regularization terms** that penalize unfair predictions.  
- Conduct **multi-objective optimization** to balance fairness vs performance.  
- Validate fairness improvements rigorously during and after training.

---

## 3. Methodology
## 3. Methodology

The figure below provides a high-level overview of fairness objectives and constraints in in-processing approaches:

```mermaid
flowchart TD
    ROOT["Fairness Objectives & Constraints"]

    OBJ["Objective Function"]
    CON["Constraint Definition"]
    OPT["Optimization Algorithm"]
    PERF["Performance Evaluation"]
    MODEL["Model Selection"]

    LF["Loss Formulation"]
    REG["Regularization Terms"]

    EQ["Equality Constraints"]
    INEQ["Inequality Constraints"]
    PROXY["Proxy Constraints"]

    LAG["Lagrangian Methods"]
    PROJ["Projection Techniques"]
    RED["Reduction Approaches"]

    FMET["Fairness Metrics"]
    PMET["Performance Metrics"]
    TRADE["Trade-off Analysis"]

    PARETO["Pareto Frontier"]
    OPS["Operating Point Selection"]

    ROOT --> OBJ
    ROOT --> CON
    ROOT --> OPT
    ROOT --> PERF
    ROOT --> MODEL

    OBJ --> LF
    OBJ --> REG

    CON --> EQ
    CON --> INEQ
    CON --> PROXY

    OPT --> LAG
    OPT --> PROJ
    OPT --> RED

    PERF --> FMET
    PERF --> PMET
    PERF --> TRADE

    MODEL --> PARETO
    MODEL --> OPS

    %% Styling
    classDef root fill:#ECEFF1,stroke:#000,stroke-width:1px,color:#000
    classDef branch fill:#E8EAF6,stroke:#000,stroke-width:1px,color:#000
    classDef leaf fill:#FFFFFF,stroke:#000,stroke-width:1px,color:#000

    class ROOT root
    class OBJ,CON,OPT,PERF,MODEL branch
    class LF,REG,EQ,INEQ,PROXY,LAG,PROJ,RED,FMET,PMET,TRADE,PARETO,OPS leaf
```
<p align="center"><small><em>Figure 3: Fairness Objectives & Constraints Methodology</em></small></p>

### 3.1 Constraint-Based Approaches
Standard training minimizes an unconstrained loss:  
$\[
\min_{\theta} L(\theta)
\]$

To incorporate fairness (e.g., demographic parity, equalized odds):  
$\[
\min_{\theta} L(\theta) \quad \text{s.t.} \quad C_i(\theta) \leq \epsilon_i
\]$

Where:  
- $\(C_i(\theta)\)$ = fairness constraint function (e.g., difference in approval rates).  
- $\(\epsilon_i\)$ = allowed tolerance.  

**Lagrangian Relaxation** converts constraints into penalties:  
$\[
\mathcal{L}(\theta, \lambda) = L(\theta) + \sum_i \lambda_i C_i(\theta)
\]$
Here, $\(\lambda_i\)$ balances performance vs fairness.

---

### 3.2 Adversarial Debiasing
Train a predictor $\(h(X)\)$ while an adversary $\(A\)$ tries to predict the protected attribute \(Z\).  

Combined loss:

$L_{\text{combined}}$ = $L_{\text{task}}(Y, h(X))$ - $\lambda\, L_{\text{adv}}(Z, A(h(X)))$


- Predictor aims to minimize task loss.  
- Adversary aims to maximize ability to infer \(Z\).  
- Gradient reversal ensures \(h(X)\) learns representations that hide protected info.  

---

### 3.3 Regularization for Fairness
Add **penalty terms** that discourage correlation between predictions and protected attributes.  

Example (mutual information penalty):  
\$L_{fair}$ = $L_{task}$ + $\eta \cdot$ $I(\hat{Y}$; Z)

Where $\(I(\hat{Y}; Z)\)$ is mutual information between predictions and sensitive attribute.  
$\(\eta\)$ controls fairness–accuracy trade-off.

---

### 3.4 Multi-Objective Optimization
Frame fairness and accuracy as separate objectives:  
$\[
\min_{\theta} \Big[ L_{task}(\theta), \; FairnessLoss(\theta) \Big]
\]$

Solutions lie on the **Pareto frontier**: no objective can be improved without worsening the other.  
Scalarization method:  
$\[
L_{\alpha} = (1-\alpha) L_{task} + \alpha L_{fair}
\]$

$\(\alpha \in [0,1]\)$ tunes trade-off.

---

## 4. Implementation Guidance
**Decision Points**
- Which fairness definition? (demographic parity, equal opportunity, equalized odds).  
- Which model family? (linear → constraints; neural nets → adversarial; tree-based → fair splits).  
- Is interpretability required (e.g., for compliance)?  

**Risks**
- Optimization instability (especially in adversarial methods).  
- Excessive fairness penalties can reduce predictive performance.  
- Overfitting on small subgroups if constraints too strict.  

**Evidence Required**
- Mathematical formulation of constraints/penalties.  
- Training logs showing fairness metric convergence.  
- Pareto trade-off curves.  
- Subgroup performance breakdowns.

---

## 5. Intersectionality Framework
- Apply constraints to **intersectional groups** (e.g., gender × race × age).  
- Use **hierarchical constraints**: main groups + key subgroups.  
- For adversarial debiasing: design adversary to predict **combined attributes**, not just single ones.  
- Use group-specific regularization terms:  
$\[
\mathcal{L} = L_{task} + \sum_g \lambda_g \cdot Disparity(g)
\]$

---

## 6. Outputs & Handoff
This stage produces:
- **Fairness-aware model $\(\theta'\)$** with training logs.  
- **Constraint/penalty configuration file** $(\(\lambda\)$, $\(\alpha\)$, $\(\eta\)$ values).  
- **Pareto trade-off curves** for fairness vs accuracy.  
- **Intersectional subgroup performance report**.  

Feeds into **Part 4: Post-Processing Toolkit**.

---

## 7. Validation

| Checkpoint | Validation Criteria | Pass | Monitor | Fail |
|------------|---------------------|------|---------|------|
| Constraint Satisfaction | All fairness constraints met within tolerance | ≤ defined ε | ε exceeded by ≤ 50% | Constraint violations persist |
| Adversarial Leakage | Protected attribute not predictable from representations | AUC ≤ 0.55 | AUC 0.55–0.65 | AUC > 0.65 |
| Regularization Impact | Fairness metric improved without >5% accuracy loss | ≥20% fairness improvement, <5% perf loss | Smaller improvement or >5% loss | No improvement, large perf drop |
| Pareto Analysis | Trade-offs visualized and documented | Curves presented + decision logged | Incomplete curves | No trade-off analysis |
| Meta-Validation | Compare predictions of toolkit vs actual outcomes | Consistent alignment | Partial alignment | Misalignment |

---

## 8. Organizational Considerations
- **Effort**: 2–2.5 FTEs, ~4–6 weeks.  
- **Roles**:  
  - ML Engineer (optimization & training).  
  - Fairness Analyst (metric formulation, subgroup monitoring).  
  - Domain Expert (interpretability, regulatory compliance).  
- **Time Estimates**:  
  - Constraint setup: 1 week.  
  - Training & tuning: 2–3 weeks.  
  - Trade-off analysis & reporting: 1–2 weeks.

---

## 9. Limitations & Future Improvements
- **Limitations**:  
  - Requires technical expertise in optimization & adversarial training.  
  - Higher computational cost than pre-processing/post-processing.  
  - Intersectional constraints can grow exponentially in number.  

- **Future Improvements**:  
  - Automated hyperparameter search for fairness weights.  
  - Pre-packaged adversarial modules for standard ML frameworks.  
  - Research into low-resource fairness optimization for SMEs.  

- **Less Effective Scenarios**:  
  - Very small datasets (constraints may be infeasible).  
  - Strict real-time latency systems (adversarial methods too heavy).

---

## 10. Continue To Next Step 

Now that you’ve embedded fairness constraints directly into training, you’re ready to move to the next stage of the Fairness Intervention Playbook: **Prediction-Level Interventions (Post-Processing).**

← Back to [Preprocessing Fairness Toolkit](Preprocessing_Fairness_Toolkit.md)  
→ Next Step: [Part 4 — Post-Processing Fairness Toolkit](PostProcessing_Fairness_Toolkit.md)  

---

## 11. References
- Zafar, M. B., Valera, I., Gomez-Rodriguez, M., & Gummadi, K. P. (2017). Fairness constraints: Mechanisms for fair classification. *Proceedings of the 20th International Conference on Artificial Intelligence and Statistics (AISTATS)*.  
- Agarwal, A., Beygelzimer, A., Dudík, M., Langford, J., & Wallach, H. (2018). A reductions approach to fair classification. *Proceedings of ICML*.  
- Zhang, B. H., Lemoine, B., & Mitchell, M. (2018). Mitigating unwanted biases with adversarial learning. *Proceedings of AIES*.  
- Kamishima, T., Akaho, S., Asoh, H., & Sakuma, J. (2012). Fairness-aware classifier with prejudice remover regularizer. *Machine Learning, 88*(1-2), 1–33.  
- Menon, A. K., & Williamson, R. C. (2018). The cost of fairness in binary classification. *Conference on Fairness, Accountability and Transparency (FAT\*)*.  
