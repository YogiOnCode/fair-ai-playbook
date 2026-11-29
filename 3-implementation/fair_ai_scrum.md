# Part 1: Fair AI Scrum Toolkit
---

## 1. Introduction

In most teams, fairness gets treated like a “nice to have.” We plan features, sprint on velocity, and only later ask, “Is it fair?” By then, fixes are expensive, stressful, and risky.

This **Fair AI Scrum Toolkit** makes fairness part of everyday agile practice. It adds fairness to **user stories**, **acceptance criteria**, **definition of done (DoD)**, and **ceremonies** (planning, standups, reviews, retros). The goal is simple: **catch issues early, document decisions clearly, and make fairness work repeatable** — without derailing delivery.

This Toolkit is the team-level foundation of the **Fairness Implementation Playbook**. It integrates outputs from Fairness Audit Framework  and Fairness Audit Framework into your regular Scrum rhythm so that fairness checks are **built-in, not bolted on**.

### Inputs & Outputs
- **Inputs from earlier work:** Product context, baseline fairness risks, audit findings, intervention options.  
- **Outputs from this part:**  
  - **SAFE user stories** and **FAIR acceptance criteria** with chosen fairness definition(s) and targets.  
  - **DoD add-ons** (what must be tested before shipping).  
  - **Mid-sprint checkpoint notes** (data/model/UX flags).  
  - **Plain-language fairness summary** for sprint review.

**Feeds into:**  
- **Organizational Integration & Governance:** who owns what, sign-offs, gates.  
- **Advanced Architecture Cookbook:** which architecture-specific tests/mitigations to run.

---

## 2. Learning Objectives

By the end of this part, a Scrum team should be able to:

- Redesign **user stories** and **acceptance criteria** to include fairness requirements.
- Extend the **DoD** to include subgroup and intersectional checks.
- Embed fairness into **sprint planning, standups, reviews, and retros**.
- Assign **clear accountabilities** (PO, SM, Dev, DS/ML, QA) for fairness outcomes.
- Allocate **capacity** (time/points) for fairness tasks and monitor progress.
- Report fairness results in **plain language** with simple visuals for stakeholders.

---

## 3. Methodology

### 3.1 Overview Workflow

Minimal disruption, maximum clarity: we **augment** existing artifacts and ceremonies with fairness checkpoints instead of creating separate meetings.

1) Backlog grooming with **fairness-tagged user stories**  
2) **Sprint Planning** with explicit fairness capacity  
3) **Daily Standups** that include fairness blockers/progress  
4) **Mid-Sprint checkpoints** (data/model/UX fairness)  
5) **Sprint Review** with disaggregated metrics & demo  
6) **Retrospective** capturing lessons and next actions  
7) Feed outcomes back into the **backlog**

```mermaid
flowchart TD
    A["Fairness-Enhanced Backlog<br/><small>SAFE user stories with fairness goals</small>"] 
    --> B["Sprint Planning<br/><small>Allocate 15–25% capacity for fairness tasks</small>"]
    --> C["Sprint Execution<br/><small>Daily standups + Mid-sprint fairness checks</small>"]
    --> D["Sprint Review<br/><small>Demo + disaggregated fairness metrics</small>"]
    --> E["Retrospective<br/><small>Fairness lessons, improvements</small>"]
    --> A

    style A fill:#E3F2FD,stroke:#000,stroke-width:1px,color:#000
    style B fill:#E8F5E9,stroke:#000,stroke-width:1px,color:#000
    style C fill:#FFF3E0,stroke:#000,stroke-width:1px,color:#000
    style D fill:#F3E5F5,stroke:#000,stroke-width:1px,color:#000
    style E fill:#FFEBEE,stroke:#000,stroke-width:1px,color:#000
```
<p align="center"><small><em>Figure 1: Fairness-Integrated Scrum Cycle</em></small></p>


---

### 3.2 Artifacts

#### (a) Fairness-Enhanced User Stories — SAFE Template
**S**pecific protected attributes · **A**ctionable fairness goal · **F**eature integration points · **E**xpected outcome measures

**Template**  
As a `<role>`, I want `<feature>` so that `<benefit>`,  
ensuring `<fairness goal/definition>` across `<protected attributes and key intersections>`,  
measured by `<expected subgroup/intersection metrics>`.

**Example**  
As a recruiter, I want candidate filtering by experience so that screening is faster,  
ensuring **equal opportunity (TPR gaps ≤ 0.03)** across **gender × age**, measured on **hold-out validation**.

#### (b) Acceptance Criteria — FAIR Framework
**F**airness metric thresholds · **A**uditing requirements · **I**ntersectional analysis · **R**eporting

| Component | Example Acceptance Criteria (customize by risk level) |
|---|---|
| **Data** | Representation gap across specified groups ≤ 10%; missingness parity checks completed; sampling rationale documented. |
| **Model** | Max TPR gap ≤ 0.03; calibration gap ≤ 0.05; no single feature acts as a protected-attribute proxy (as per proxy audit). |
| **UX** | Explanations tested for clarity across diverse users; override paths are equally usable; accessibility checks passed. |
| **Audit** | Metrics reported disaggregated by **groups** and key **intersections**; results included in **model card** + **sprint notes**. |

#### (c) Definition of Done (DoD) — Fairness Add-Ons

- [ ] **Subgroup and intersectional** metrics computed and reviewed.  
- [ ] **Thresholds met** (or explicit waiver with risk memo + time-boxed follow-up ticket).  
- [ ] **Proxy/feature audit** performed; rationale documented.  
- [ ] **Model card / change log** updated with fairness notes and limitations.  
- [ ] **Stakeholder-ready summary** (plain language + 1–2 charts).

---

### 3.3 Ceremonies

**Sprint Planning**  
- Identify **fairness risk** per story (high/med/low).  
- **Reserve capacity**: start with **15–25%** of sprint points/time for fairness tasks (analysis, testing, docs).  
- Create **explicit fairness tasks** (not “implicit in dev time”).

**Daily Standups**  
- Add one line: **“Any fairness blockers or new findings?”**  
- Keep a small **visible board** for fairness tasks/metrics alongside functional ones.

**Mid-Sprint Checkpoints (15–30 min)**  
- **Data checkpoint:** schema, representation, leakage.  
- **Model checkpoint:** current subgroup metrics vs. thresholds.  
- **UX checkpoint:** explanation clarity, error messaging impacts.

**Sprint Review**  
- Demo **feature + fairness** together. Show:  
  - One chart with **disaggregated metrics** (groups + 1–2 key intersections).  
  - One slide on **what improved / what remains**.  
- Stakeholder Q&A in **plain language**.

**Retrospective**  
- Prompts:  
  - **Where did we detect bias earliest, and how?**  
  - **Which fairness task slipped, and why?**  
  - **What one change will make fairness work easier next sprint?**

---

### 3.4 Roles & Responsibilities (slim)

- **Product Owner (PO)** — Owns SAFE stories & FAIR criteria; prioritizes fairness tasks; approves any waiver with a time-boxed follow-up.  
- **Scrum Master (SM)** — Ensures fairness checkpoints happen (planning, mid-sprint, review, retro); unblocks fairness work.  
- **DS/ML** — Runs subgroup/intersection metrics, proxy scans, and drafts the plain-language fairness summary.  
- **Developers (Dev)** — Instrument metrics, implement mitigations, wire CI/CD fairness checks.  
- **QA** — Adds fairness tests to the suite; verifies thresholds & reports with uncertainty bands.  
- **Legal/Policy (Consulted for high-risk releases)** — Reviews high-risk deltas and waivers aligned with compliance.  
  _For org-level accountability, escalations, and sign-off gates, see Part 2 (Organizational Integration & Governance)._

---

### 3.5 Capacity & Estimation (starter guide)

| Task Type | Typical Size (adapt) |
|---|---|
| Define SAFE story + FAIR criteria | 0.5–1 pt |
| Data representation & leakage check | 2–3 pts |
| Proxy feature scan + rationale | 2–4 pts |
| Subgroup metrics + confidence intervals | 3–5 pts |
| Intersectional spot-checks (priority pairs) | 2–4 pts |
| Model card & sprint notes update | 1–2 pts |

**Tip:** For small teams, start at **~20% capacity** for fairness and adjust using retro data.

---

### 3.6 Intersectionality (practical, lightweight)

- Always report **groups + ≤ 2 key intersections** relevant to risk/harm.  
- If sample sizes are small, use **pooled/Bayesian estimates** and report **uncertainty (CIs)**.  
- Document **what you didn’t test** (and **why**), with a ticket to address later.

---

## 4. Implementation Guidance

### 4.1 Key Decision Points
- **Fairness definition fit:** Which definition maps to expected harm? (e.g., Equal Opportunity for missed-opportunity harms; Calibration for scoring fairness.)
- **Thresholds & waivers:** What is the **ship/hold** line this sprint? If we ship with a gap, record a **waiver memo** with a time-boxed follow-up ticket.
- **Intersections to prioritize:** Pick ≤ 2 high-risk intersections (e.g., gender × age, race × income) based on context and impact.
- **Where to intervene:** Data (representation/leakage) vs. Model (proxy/regularization/constraints) vs. Output (thresholds/re-ranking/explanations).

### 4.2 Common Risks & Practical Mitigations
- **Fairness theater (box-ticking):** Tie FAIR criteria to **DoD** and **merge gates**; require a **plain-language summary** in sprint notes.
- **Overhead concerns:** Start with **one** fairness-tagged story; reuse lightweight checklists; attach a single “fairness notes” page to the sprint.
- **Small subgroup instability:** Use confidence intervals; mark **monitor** if intervals cross thresholds; plan targeted data collection.
- **Proxy leakage:** Run a quick proxy scan; document rationale to keep/remove correlated features.
- **Stakeholder misalignment:** Show a **1-slide trade-off view** (accuracy vs. gap), and agree on the ship/hold rule before coding.

### 4.3 Evidence to Keep (audit-ready)
- SAFE stories, FAIR acceptance criteria, updated **DoD** checklist  
- Subgroup & intersection **metrics + uncertainty bands**  
- Proxy/feature audit notes and decision rationale  
- **Model card** update + sprint “fairness notes” (plain language + 1–2 charts)  
- Any **waiver memo** with owner and deadline

---

## 5. Validation Framework

### 5.1 Process Health (leading indicators)
- **Stories with fairness fields (SAFE):** ≥ 90% (for high-risk features)
- **FAIR criteria completeness:** ≥ 85%
- **Reserved fairness capacity used:** ≥ 90% of what was planned
- **Fairness blockers resolved within:** ≤ 2 working days

### 5.2 Technical Outcomes (with uncertainty)
Track by **groups and chosen intersections**:
- **TPR/FPR gaps**, **calibration error**, **MAE/MAPE parity** (for regression)
- **Exposure/visibility parity** (for recommenders/ranking)
- Report **95% CIs** or bootstrap intervals; mark **monitor** if intervals overlap thresholds.

### 5.3 Review Gates (Pass / Monitor / Fail)
- **Pass:** All FAIR thresholds met; no high-risk waivers; CIs within limits  
- **Monitor:** Minor deviation + clear mitigation ticket scheduled next sprint  
- **Fail:** High-severity gap or proxy risk; must not ship without mitigation or formal approval

---

## 6. Organizational Considerations

**Effort**  
- Expect ~15–25% of sprint capacity for fairness work in early sprints.  
- Stabilizes after 2–3 sprints as tooling, dashboards, and habits form.  

**Roles (People)**  
- **Product Owner (PO):** Owns prioritization, waivers, and stakeholder messaging.  
- **Scrum Master (SM):** Safeguards cadence, ensures checkpoints happen, removes blockers.  
- **Data Science / ML (DS/ML):** Leads subgroup/intersectional metrics, proxy scans, fairness summaries.  
- **Developers (Dev):** Wire metrics, implement mitigations, integrate CI/CD fairness checks.  
- **Quality Assurance (QA):** Add fairness tests to suites, verify thresholds, track evidence.  
- **Legal/Policy (Consulted for high-risk releases):** Review waivers and compliance for high-risk features.  

**Time (per sprint, typical breakdown)**  
- SAFE story + FAIR criteria setup: 0.5–1 point (~0.5 day).  
- Representation and leakage check: 2–3 points (~2–3 days).  
- Proxy feature scan + rationale: 2–4 points (~2–4 days).  
- Subgroup metrics + confidence intervals: 3–5 points (~3–5 days).  
- Intersectional spot-checks: 2–4 points (~2–3 days).  
- Model card & sprint notes update: 1–2 points (~1 day).  

**Tooling (keep it simple)**  
- A notebook or script for subgroup metrics with CIs.  
- A small dashboard panel in your usual analytics tool.  
- CI/CD step that fails on **hard fairness thresholds**.  
- A shared “fairness notes” page per sprint (plain language + 1–2 charts).


---

## 7. Adaptability (domain & problem type)

| Context | What to adjust |
|---|---|
| **Hiring / Credit** | Emphasize **Equal Opportunity** & **Calibration**; adverse-impact logic; GDPR Art. 22 explainability notes. |
| **Healthcare** | Prioritize **missed-diagnosis harms** (TPR parity); clinician review in sprint reviews; show uncertainty. |
| **Recommenders / Ranking** | Add **exposure parity** and **re-ranking** checks; monitor feedback-loop bias; track group visibility. |
| **Vision / NLP** | Dataset coverage maps; subgroup error heatmaps; dialect/locale checks for NLP. |
| **Regression** | Use **MAE/MAPE parity** + calibration by group; define acceptable **relative-error bands**. |

How to adapt quickly: swap in domain-specific metrics, redefine risk tiers, and set the 1–2 **priority intersections** for that context.

---

## 8. Limitations & Future Improvements

### 8.1 Limitations
- **Data sparsity** for some intersections → unstable estimates  
- **Competing fairness definitions** → explicit trade-offs needed  
- **Metric focus vs. lived experience** → may miss qualitative harms  
- **Third-party black boxes** → limited hooks for measurement/mitigation

### 8.2 Future Improvements
- Template library of **domain-specific FAIR criteria**  
- Semi-automated **proxy scans** and intersection pickers in CI  
- Org-level dashboard aggregating **team fairness KPIs**  
- Earlier **participatory design** and co-review with impacted users

### 8.3 Less-Effective Scenarios
- Very low-data settings without ability to test intersections  
- Vendor models with no access to features or thresholds

---

## 9. Outputs & Handoff — to Org Governance & Architecture Recipes
- **To Organizational Integration & Governance:** SAFE/FAIR items, DoD fairness checks, and checkpoint notes become inputs to assign **accountability**, set **governance gates** (Data → Design → Pre-deploy → Monitoring), and record **waivers** if any.  
- **To Advanced Architecture Cookbook:** The fairness definition(s) and thresholds in SAFE/FAIR tell teams which **architecture-specific probes/metrics** to run (e.g., exposure@K, refusal parity, CheckList), and what counts as **Pass/Monitor/Fail**.

---

## 10. References

- Holstein, K., Wortman Vaughan, J., Daumé III, H., Dudik, M., & Wallach, H. (2019). *Improving fairness in machine learning systems: What do industry practitioners need?* CHI 2019. https://doi.org/10.1145/3290605.3300830  
- Madaio, M. A., Stark, L., Wortman Vaughan, J., & Wallach, H. (2020). *Co-designing checklists to understand organizational challenges and opportunities around fairness in AI.* CHI 2020. https://doi.org/10.1145/3313831.3376445  
- Raji, I. D., Smart, A., White, R. N., Mitchell, M., Gebru, T., Hutchinson, B., Smith-Loud, J., Theron, D., & Barnes, P. (2020). *Closing the AI accountability gap: Defining an end-to-end framework for internal algorithmic auditing.* FAccT 2020. https://doi.org/10.1145/3351095.3372873  
- Vethman, S., Smit, Q. T. S., van Liebergen, N. M., & Veenman, C. J. (2025). *Fairness beyond the algorithmic frame: Actionable recommendations for an intersectional approach.* FAccT ’25.

---

## 11. Navigation

- Back to **[Playbook Overview](README.md)**
- Next: **[Part 2: Org Integration & Governance](organizational_integration_governance_toolkit.md)**

