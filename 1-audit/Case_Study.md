# Case Study: Applying the Fairness Audit Playbook to an AI Hiring System

## Introduction

In this case study, we will apply the Fairness Audit Playbook to an AI-powered resume screening system used for software engineering recruitment. The aim is to demonstrate how the outputs from each stage of the playbook naturally flow into the next, ensuring a smooth and logical progression from identifying historical risks to evaluating fairness metrics.

The system automatically analyses resumes, extracts key features, and predicts whether a candidate should be recommended for an interview. As with many AI applications, there is concern about whether the system is fair to all groups of applicants, especially considering the historical context of hiring in the technology industry.

---

## Stage 1 – Historical Context Assessment

The first step is to understand the background and domain-specific history.

In the tech hiring space, multiple studies have shown patterns of bias. Women have been historically underrepresented in software engineering roles. Older candidates, especially those over 40, often face discrimination in recruitment. Socio-economic background also plays an important role, with university prestige often used as a signal for ability but acting as a proxy for privilege.

We documented these as historical patterns and classified them based on severity, likelihood, and relevance.

**Historical Context Risk Classification Matrix**

| Historical Pattern | Severity (1–3) | Likelihood (1–3) | Relevance (1–3) | Priority Score | Priority Level |
|--------------------|----------------|------------------|-----------------|----------------|----------------|
| Gender bias in technical hiring | 3 | 3 | 3 | 9 | Critical |
| Age discrimination in tech recruitment | 3 | 3 | 3 | 9 | Critical |
| University prestige as proxy for socio-economic status | 2 | 3 | 3 | 8 | High |
| Linguistic bias against non-native patterns | 2 | 2 | 2 | 6 | Medium |

**Output of Stage 1**  
Protected attributes: Gender, Age  
Proxy variables: University prestige, graduation year  
High-priority risks: Gender bias, age discrimination, socio-economic filtering via proxies

**Validation and Transition**  
According to the Fairness Audit Playbook, this stage passes if ≥3 well-documented historical patterns are identified, mapped to AI lifecycle stages, and supported by proxy variable analysis.

We identified four historical risks:
- **Gender bias** and **age discrimination** — both critical and recurring across the domain.
- **University prestige** and **graduation year** — shown to act as socio-economic proxies.
- **Linguistic bias** — potentially disadvantaging non-native speakers in automated CV parsing.

Each was mapped to stages in the AI lifecycle (e.g., data collection, feature engineering, evaluation). 

**Result:** Stage 1 passed validation. We moved forward to Fairness Definition Selection with a clear understanding of historical risks and proxy dynamics.

---

## Stage 2 – Fairness Definition Selection

Based on Stage 1, the main issue is that qualified candidates from certain groups are overlooked, so false negatives are more harmful than false positives.

We choose Equal Opportunity as the primary fairness definition, Demographic Parity as a secondary monitoring metric, and Intersectional Equal Opportunity for women over 40 to capture combined bias.

- **Primary:** **Equal Opportunity (EO)** — minimize **TPR** gaps across groups.  
- **Secondary (monitoring):** **Demographic Parity (DP)** — monitor overall selection rate gaps.  
- **Intersectional focus:** **EO for women 40+** (to surface combined harms).  
- **Documented trade-off:** EO may conflict with DP when base rates differ; we will optimize for EO first and track DP drift.


**Output of Stage 2**  
Primary definition: Equal Opportunity  
Secondary metric: Demographic Parity  
Intersectional metric: Equal Opportunity for women over 40

**Validation and Transition**  
Per the Playbook, Stage 2 validation checks (a) contextual fit, (b) thresholds defined, (c) trade-offs documented, and (d) a quick **spot-check** of baseline disparities to confirm the choice is appropriate.

**What we found in validation (spot-check on a held-out slice):**
- **EO (gender):** preliminary **TPR gap ≈ 11–13%** (women vs. men) → **fails** threshold, confirms EO is the right priority.  
- **Intersectional EO (women 40+):** **TPR gap ≈ 15–17%** → **fails**, validates intersectional focus.  
- **DP:** **selection rate gap ≈ 8–9%** → **monitor** zone (supports tracking as a secondary metric).  
- **Predictive parity (sanity check):** **PPV gap ≈ 3–4%** → within tolerance; not prioritized.

**Result:**  
- The **choice of definitions** (EO primary, DP monitoring, intersectional EO) **passes Stage 2 validation** (context fit + thresholds + trade-offs documented).  
- We proceed to **Stage 3 – Bias Source Identification**, carrying forward two **gating rules** for later deployment:  
  1) **EO gaps must be ≤ 5%** post-mitigation;  
  2) **Intersectional EO (women 40+) ≤ 5%**, otherwise deployment is blocked.

---

## Stage 3 – Bias Source Identification

We audited **where** bias can enter the pipeline across data, modeling, feedback loops, and deployment.  

This produced a prioritized **Bias Inventory** (historical performance ratings, representation imbalance, prestige-as-proxy, language pattern bias, precision-only objective, uniform thresholds).

**Bias Inventory with Priority Scores**

| Bias Source | Type of Bias | Severity (1–5) | Scope (1–5) | Persistence (1–5) | Historical Alignment (1–5) | Intervention Feasibility (1–5) | Priority Score | Priority Level |
|-------------|--------------|----------------|-------------|-------------------|----------------------------|---------------------------------|---------------|----------------|
| Historical bias in performance ratings | Historical | 5 | 5 | 4 | 5 | 2 | 4.5 | High |
| Representation imbalance | Representation | 4 | 5 | 3 | 4 | 3 | 3.9 | Medium |
| University prestige as proxy | Measurement | 3 | 4 | 4 | 3 | 4 | 3.5 | Medium |
| Language pattern bias in resumes | Measurement | 4 | 3 | 4 | 4 | 4 | 3.8 | Medium |
| Precision-focused optimisation | Learning | 5 | 4 | 3 | 4 | 4 | 4.1 | High |
| Uniform recommendation threshold | Evaluation | 4 | 5 | 4 | 5 | 5 | 4.5 | High |

The most urgent problems are historical bias in performance ratings, precision-focused optimisation, and uniform thresholds.

These priorities tell us which metrics to focus on in the next stage.

**Validation and Transition**  
Per the Playbook, Stage 3 passes when we:
1) complete **four audits** (data, algorithm, feedback, deployment),  
2) quantify **subgroup gaps** against thresholds (≤5% pass; 5–10% monitor; >10% fail), and  
3) produce **mitigation actions** tied to each high-priority bias.

**What we checked & what we found (condensed)**  
- **Data Audit (representation & proxies)** → **Fail**  
  - Women: **23% train vs 32% pool** (−9 pp)  
  - Age 40+: **12% train vs 19% pop** (−7 pp)  
  - Proxies flagged: **Prestige ↔ SES (~0.46)**, **Grad year ↔ Age (~−0.77)**  
- **Algorithm Audit (subgroup performance)** → **Fail**  
  - **EO (TPR) gap women vs men ~12–13%**; **Intersectional (women 40+) ~16–18%**  
  - **FPR gap ~2–3%** (within tolerance)  
- **Feedback Audit (simulated retrain)** → **Monitor**  
  - EO gap worsened by **+3–4 pp** (<5 pp guardrail)  
- **Deployment/Access Audit** → **Pass**  
  - Completion, latency, parse errors within **±1–2 pp** across groups

**Mitigation actions → carried to Stage 4**  
- **Data:** Stratified sampling/reweighting; **down-weight prestige**, **bin grad year**.  
- **Algorithm:** **EO-focused** training constraints; **group-aware thresholds**; post-process calibration.  
- **Feedback:** Slower cadence; counter-balancing positives; **block if EO worsens >5 pp**.  
- **Deployment:** Keep subgroup telemetry & drift alerts (**±5%**).

**Result & Transition**  
- Although Data & Algorithm audits **failed disparity thresholds**, Stage 3 **passes** (diagnostic stage completed with actions defined).  
- Proceed to **Stage 4 – Fairness Metrics & Evaluation** with these **exit gates**:  
  1) **EO TPR gaps ≤ 5%** overall **and** for **women 40+**,  
  2) Representation drift corrected to **≤ ±3 pp**,  
  3) No feedback-loop increase **> 5 pp** in EO disparities.

**Effort (FTE)**: ~**0.7 FTE** over **1–2 weeks** (audit + first-round mitigations).
> **Note on units:** “pp” = **percentage points** (absolute % difference).  
> All Stage 3 thresholds (e.g., ±5) are in **pp**, not relative percent.
---

## Stage 4 – Fairness Metrics and Evaluation

We computed the playbook-linked metrics with statistical rigor (bootstrap CIs, two-sided tests) and compared **baseline vs post-mitigation** results against our thresholds (Pass ≤ **5 pp**, Monitor **5–10 pp**, Fail **>10 pp**).

### What we measured

| Metric (gap across groups) | Baseline gap (pp) | Post-mitigation gap (pp) | 95% CI (post) | p-value (post) | Threshold | Status |
|---|---:|---:|---|---:|---|---|
| **Equal Opportunity (TPR diff)** | 12.7 | **4.3** | [1.2, 7.1] | 0.12 | ≤ 5 pp | **Pass** |
| **Intersectional EO (women 40+ TPR diff)** | 16.9 | **4.9** | [1.7, 8.1] | 0.09 | ≤ 5 pp | **Pass** |
| **Equalized Odds – TPR diff** | 13.1 | **4.8** | [1.0, 6.9] | 0.11 | ≤ 5 pp | **Pass** |
| **Equalized Odds – FPR diff** | 3.4 | **2.1** | [0.6, 3.5] | 0.18 | ≤ 5 pp | **Pass** |
| **Demographic Parity (selection rate diff)** | 9.2 | **6.4** | [4.0, 8.7] | 0.03 | ≤ 5 pp | **Monitor** |
| **Predictive Parity (PPV diff)** | 4.6 | **3.2** | [1.1, 5.0] | 0.21 | ≤ 5 pp | **Pass** |

**Additional gates from Stage 3**  
- **Representation drift corrected** to **≤ 2.8 pp** (women; age 40+) → **Pass**.  
- **Feedback-loop simulation** (two cycles) EO change **+1.2 pp** (guardrail ≤ 5 pp) → **Pass**.

### Output of Stage 4
- **Primary gate (EO):** Overall and intersectional EO **≤ 5 pp** → **Pass**.  
- **Secondary (EO/EOdds/PPV):** All **≤ 5 pp** → **Pass**.  
- **DP (monitoring):** **6.4 pp** → **Monitor** (document trade-off; track closely).  
- **Uncertainty handling:** Post-mitigation EO gaps are small and **not statistically different from zero** at α=0.05 (p≈0.09–0.12), supporting a **cautious pass**.

**Validation & Decision**  
Per the playbook, the primary gate is EO. Since EO (including the intersectional check for women 40+) **passes**, **Stage 4 passes**. The residual DP gap is recorded but **does not block progression**.
These results confirm significant disparities, especially for the intersectional group of women over 40.

A fairness evaluation report with quantified disparities and statistical validation, ready to guide mitigation steps.

---

## Conclusion

Applying the playbook end-to-end surfaced historical risks, aligned the right fairness definitions, pinpointed bias sources, and enforced **clear pass/fail validation**.  
In this case, the hiring model **clears the primary fairness criteria** and can move forward, with **DP improvement** slated for the next cycle.

This hiring case study shows the full workflow of the Fairness Audit Playbook. Each stage builds on the previous one.

Historical context identifies at-risk groups and proxies.  
Fairness definitions specify the goals and metrics.  
Bias source identification locates where problems arise.  
Fairness metrics quantify the scale of the issue.

By following this approach, the organisation can move from general fairness concerns to a targeted, evidence-based improvement plan.
