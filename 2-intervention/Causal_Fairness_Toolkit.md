# Part 1: Causal Fairness Toolkit

## 1. Introduction
This toolkit represents the first intervention stage in the Fairness Intervention Playbook.  
Where the **Fairness Audit Playbook** focused on **diagnosing bias**, this stage moves to **causal analysis and treatment planning**.  

The Causal Fairness Toolkit helps teams identify *why* disparities exist—distinguishing between legitimate predictive relationships and discriminatory patterns. It ensures interventions target the **root causes** of unfairness rather than surface-level correlations.

---

## 2. Learning Objectives
By the end of this component, practitioners should be able to:
- Identify and classify discrimination mechanisms (direct, indirect, proxy).  
- Build preliminary **causal graphs (DAGs)** linking protected attributes, features, and outcomes.  
- Formulate and test **counterfactual fairness queries**.  
- Perform causal inference under uncertainty using sensitivity analysis.  
- Translate causal insights into **pipeline intervention points** (data, model, or output).

---

## 3. Methodology

### Step 1: Discrimination Mechanism Identification
- **Direct discrimination**: Protected attribute → outcome.  
- **Indirect discrimination**: Protected attribute → mediator → outcome.  
- **Proxy discrimination**: Non-protected variable correlates with protected attribute and influences outcome.  

### Step 2: Causal Graph Development
- Construct DAGs with domain experts.  
- Explicitly label protected attributes, mediators, proxies, and outcomes.  
- Annotate assumptions and uncertainties.  

### Step 3: Counterfactual Fairness Testing
- Pose “what if” questions (e.g., *Would this applicant still be approved if gender were changed, holding all else constant?*).  
- Record differences as **counterfactual unfairness**.  

### Step 4: Causal Inference Under Limited Data
- Use sensitivity analysis (e.g., E-values).  
- Consider multiple plausible causal models.  
- Document assumptions transparently.  

### Step 5: Mapping to Intervention Points
- If unfairness is caused by data bias → Pre-processing fixes.  
- If unfairness is caused by model reliance on proxies → In-processing constraints.  
- If unfairness is only visible in outcomes → Post-processing thresholds.
```mermaid
flowchart TD
    %% Root nodes
    CONSTRUCT["Causal Model Construction"]
    METHOD["Causal Analysis<br/>Methodology"]

    %% Main branches
    VARID["Variable Identification"]
    REL["Relationship Specification"]
    FORM["Model Formalization"]
    VALID["Model Validation"]

    %% Variable Identification children
    PA["Protected Attributes"]
    OUT["Outcomes"]
    MED["Mediators"]
    CONF["Confounders"]

    %% Relationship Specification children
    DE["Direct Effects"]
    IE["Indirect Effects"]
    PE["Proxy Effects"]

    %% Model Formalization children
    CG["Causal Graphs"]
    SE["Structural Equations"]

    %% Model Validation children
    CIT["Conditional Independence Tests"]
    DEV["Domain Expert Validation"]
    SA["Sensitivity Analysis"]

    %% Connections
    CONSTRUCT --> VARID
    CONSTRUCT --> REL
    CONSTRUCT --> FORM
    CONSTRUCT --> VALID

    VARID --> PA
    VARID --> OUT
    VARID --> MED
    VARID --> CONF

    REL --> DE
    REL --> IE
    REL --> PE

    FORM --> CG
    FORM --> SE

    VALID --> CIT
    VALID --> DEV
    VALID --> SA

    %% Cross-links (dotted edges)
    METHOD -.-> VARID
    METHOD -.-> REL
    METHOD -.-> FORM
    METHOD -.-> VALID

    %% Styling
    classDef root fill:#ECEFF1,stroke:#000,stroke-width:1px,color:#000
    classDef branch fill:#E8EAF6,stroke:#000,stroke-width:1px,color:#000
    classDef leaf fill:#FFFFFF,stroke:#000,stroke-width:1px,color:#000

    class CONSTRUCT,METHOD root
    class VARID,REL,FORM,VALID branch
    class PA,OUT,MED,CONF,DE,IE,PE,CG,SE,CIT,DEV,SA leaf

```
<p align="center"><small><em>Figure 1: Causal Analysis Methodology</em></small></p>

---

## 4. Implementation Guidance
**Decision Points**
- Where does unfairness enter? (data, model, output).  
- Which causal pathways are legitimate vs unfair?  
- Should fairness be enforced at group level (parity) or individual level (counterfactual)?  

**Risks**
- Mis-specified causal graphs may misdirect interventions.  
- Over-correction may harm predictive utility.  
- Conflicts may arise between business goals and fairness targets.  

**Evidence Requirements**
- Documented causal graph(s) with domain justification.  
- List of protected attributes and intersectional categories.  
- Counterfactual queries and results.  
- Sensitivity analysis logs.

---

## 5. Intersectionality Framework
Causal analysis must consider overlapping identities, not just single attributes.  
- **Explicit modeling**: Represent combinations (e.g., gender × age, race × income) in causal graphs.  
- **Intersectional counterfactuals**: Test fairness across demographic intersections, not only single attributes.  
- **Small subgroup handling**: Use Bayesian/hierarchical modeling where subgroup data is sparse.  

---

## 6. Outputs & Handoff
This stage produces:
- **Causal DAGs** showing pathways of influence.  
- **Counterfactual queries** and fairness assessment results.  
- **Intervention Map** specifying whether the next focus is on data (Part 2), model (Part 3), or outputs (Part 4).  

These outputs directly feed into **Part 2: Pre-processing Toolkit**.

---

## 7. Validation

| Checkpoint | Validation Criteria | Pass | Monitor | Fail |
|------------|---------------------|------|---------|------|
| Causal Graph Completeness | Protected attributes, proxies, mediators, outcomes mapped | ≥90% coverage with evidence | 70–89% with gaps noted | <70% or undocumented |
| Counterfactual Testing | At least 3 scenarios tested across groups | 3+ scenarios with results | 1–2 partial scenarios | None tested |
| Pathway Classification | Legitimate vs unfair pathways distinguished | Clear classification with rationale | Some unclear or missing rationale | No classification provided |
| Meta-Validation | Playbook’s own predictions checked against outcomes | Predicted intervention points match post-intervention results | Partial alignment | No alignment |

---

## 8. Organizational Considerations
- **Estimated Effort**: 1–1.5 FTE over 3–4 weeks for a mid-sized system.  
- **Roles Required**:  
  - Data Scientist (causal graphing, modeling).  
  - Domain Expert (validating pathways).  
  - Fairness Lead (deciding fair vs unfair paths).  
- **Time Requirements**:  
  - DAG construction: 5–7 days.  
  - Counterfactual testing: 1 week.  
  - Documentation & review: 1 week.

---

## 9. Limitations & Future Improvements
- **Limitations**:  
  - Relies heavily on domain knowledge (causal mis-specification risk).  
  - Difficult to validate counterfactuals directly with observational data.  
  - Small intersectional groups may lack statistical power.  

- **Future Improvements**:  
  - Automated causal discovery algorithms to reduce manual dependency.  
  - Integration with fairness dashboards for live monitoring.  
  - Expansion of templates for regression, recommender, and NLP systems.  

- **Less Effective Scenarios**:  
  - Extremely sparse or proprietary datasets.  
  - Black-box third-party APIs where causal structure cannot be observed.  

---
## 10. Continue To Next Step

Now that you’ve mapped causal pathways and identified unfair mechanisms, you’re ready to move to the next stage of the Fairness Intervention Playbook: **Data-Level Interventions (Pre-processing).**

← Back to [Home — Playbook Overview](README.md)  
→ Next Step: [Part 2 — Pre-Processing Fairness Toolkit](Preprocessing_Fairness_Toolkit.md)  

---
## 11. References
- Kusner, M. J., Loftus, J., Russell, C., & Silva, R. (2017). Counterfactual fairness. *Advances in Neural Information Processing Systems*, 30, 4066–4076.  
- Pearl, J. (2009). *Causality: Models, reasoning, and inference* (2nd ed.). Cambridge University Press.  
- Plečko, D., & Bareinboim, E. (2022). Causal fairness analysis. *Proceedings of the AAAI Conference on Artificial Intelligence*, 36(9), 10093–10101.  
- Yang, K., Loftus, J. R., & Stoyanovich, J. (2020). Causal intersectionality for fair ranking. *arXiv preprint* arXiv:2006.08688. https://arxiv.org/abs/2006.08688  
- Zhang, K., Schölkopf, B., Spirtes, P., & Glymour, C. (2017). Learning causality and causality-related learning: some recent progress. *National Science Review*, 5(1), 26–29. https://doi.org/10.1093/nsr/nwx137  
