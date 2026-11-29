# Case Study: Applying the Fairness Implementation Playbook to a Multi-Team AI Hiring Platform
---

## Introduction

This case study demonstrates how the **Fairness Implementation Playbook** can be applied to a **multi-team AI recruitment platform**.  
Where **Fairness Audit Playbook** identified risks and **Fairness Intervention Playbook** tested technical fixes, Fairness Implementation Playbook shows how to **embed fairness across teams, governance structures, architectures, and compliance gates**.

The platform consists of **three teams**:  
- **NLP Team** — Resume parsing & skill extraction.  
- **Recommender Team** — Candidate ranking & shortlisting.  
- **LLM Assistant Team** — Candidate–recruiter Q&A.  

We show how the four parts of the playbook align their work:  

1. **Fair AI Scrum** (team-level rhythm).  
2. **Organizational Integration & Governance** (decision rights, gates, evidence).  
3. **Advanced Architecture Cookbook** (stack-specific recipes).  
4. **Regulatory Compliance & Risk Alignment** (legal thresholds, audit evidence).  

The case demonstrates **Inputs → Outputs → Handoffs**, and validates outcomes with **clear metrics and thresholds**.

---

## Part 1 — Fair AI Scrum in Action

**Input: From Sprint 1 & 2 Case Studies**

In the audit phase (Sprint 1), we discovered:
- Large TPR gaps for gender (11–13pp) and for women 40+ (15–17pp)
- Systemic risks from proxies (e.g., university prestige, grad year)

In Sprint 2 (intervention), we:
- Applied reweighting, proxy binning, and EO-focused classifiers  
- Reduced EO gaps to ~4–5pp, but still needed continuous governance  

 **Action: Implementing Playbook’s Fair AI Scrum (Part 1)**

To embed fairness into team operations:
- All teams reformatted backlog items into **SAFE stories** with equity criteria  
  > Ex: “As a recruiter, I want ≤5pp TPR gap across gender × age groups”  
- FAIR acceptance criteria (e.g., disaggregated metrics, proxy scans) added to **Definition of Done**
- Reserved **20% sprint capacity** for fairness fixes (e.g., augmentation, threshold tuning)
- Created **shared waiver log** and tracked fairness debt  
- Demoed subgroup metrics in sprint reviews to ensure visibility and accountability

 **Output: Measurable Practice Integration**

Each team embedded fairness into its Scrum rhythm.

- **SAFE stories:** 95% of backlog stories included fairness acceptance fields.  
- **FAIR criteria:** Defined subgroup TPR/FPR thresholds (≤ 5pp gaps) and proxy scans.  
- **Definition of Done:** Required metrics logged + waiver memos if thresholds missed.  
- **Capacity:** ~20% sprint points reserved for fairness tasks.  
- **Sprint reviews:** Demoed disaggregated metrics alongside feature demos.  


**Process Metrics (per sprint, avg across 3 teams)**  

| Checkpoint | Target | Result | Status |
|------------|--------|--------|--------|
| Stories with SAFE fields | ≥ 90% | 95% | Pass |
| FAIR criteria completeness | ≥ 85% | 88% | Pass |
| Reserved fairness capacity used | ≥ 90% | 92% | Pass |
| Subgroup/intersection metrics computed | 100% | 100% | Pass |
| Waivers issued | ≤ 10% | 8% | Monitor |

**Handoff → Part 2**: Sprint artifacts (SAFE stories, FAIR checks, waiver memos) became **inputs to organizational gates**.

---

## Part 2 — Organizational Integration & Governance

**Input: From Fair AI Scrum and Intervention Playbooks**

In  audit, we identified high-risk gaps:  
- 13pp TPR gap for gender  
- 17pp gap for women 40+  
- Proxy leakage from prestige and grad year

In intervention, teams piloted technical fixes — reweighting, proxy mitigation, and fairness-aware models — which brought TPR gaps closer to 4–5pp. But each team handled risks differently, and decisions like waivers or trade-offs were informal.

Each team submitted FAIR stories and metrics, but we needed governance to decide:  
- Are these gaps still acceptable?  
- Who signs off on intersectional cases?  
- Which ones need a waiver or escalation?
  
 **Action: Applying the Implementation Playbook (Part 2)**

To systematize fairness governance across the AI hiring platform:
- We created a **Steering Committee** to define platform-wide fairness thresholds (e.g., EO ≤ 5pp, intersectional EO ≤ 5pp)
- A **Fairness Guild** reviewed trade-offs like re-ranking vs. UX impacts (e.g., exposure vs. candidate quality)
- **Fairness Circles** within each team ensured consistency on metrics, audits, and story validation during sprints


SAFE stories and FAIR metrics from the teams now flowed into formal **governance gates**:  
- **Data Gate** → Checked representation & proxies  
- **Design Gate** → Confirmed fairness definition fit  
- **Pre-Deployment Gate** → Enforced EO thresholds with waiver review  
- **Monitoring Gate** → Configured drift alerts and responsibilities

Using the Implementation Playbook’s Part 2, we installed 4 decision gates:

- At **Data Gate**, NLP’s gender gap (−4pp) and Recs’ age gap (−3pp) both passed  
- At **Pre-Deployment Gate**, we flagged:
  - NLP EO gap = **4.8pp** → **Pass**
  - Recommender Exposure@10 gap = **5.2pp** → **Monitor**  
    → We filed **Waiver-031**, tagged Product + DS, and added a 2-sprint fix plan  
- At **Monitoring Gate**, 100% of teams configured drift alerts and mapped on-call roles
  
**Gate Compliance (Q3 pilot)**  

| Gate | Pass Criteria | Result | Status |
|------|--------------|--------|--------|
| **Data Gate** | Representation gaps ≤ ±5pp; proxy scan done | NLP: −4pp (gender), Recs: −3pp (age) | Pass |
| **Design Gate** | Fairness definition fit; threshold plan documented | All teams documented EO + DP | Pass |
| **Pre-Deployment Gate** | Subgroup EO ≤ 5pp, intersections reported | NLP: 4.8pp, Recs: 5.2pp, LLM: 4.1pp | Monitor (Recs) |
| **Monitoring Gate** | Drift alerts configured; on-call mapped | 100% | Pass |

**Process Health Signals**

- Role coverage ≥ 90% (all critical roles filled).  
- Gate compliance ≥ 95% (only one Monitor at pre-deploy).  
- Average decision time for Tier-2 issues: 8 business days (≤ 10 target).  

**Handoff → Part 3**: Gate outputs, FDRs, and ownership tags guided **architecture-specific tests and recipes**.

---

## Part 3 — Advanced Architecture Cookbook
**Input: Results + Governance Decisions**

The gates from Part 2 surfaced actionable fairness gaps:  
- NLP Parser’s TPR gap: **4.8pp** (just under gate)  
- Recommender’s Exposure gap: **5.2pp** (monitor status → Waiver-031)  
- LLM Assistant flagged for **refusal disparity** and **toxicity**


Each team applied stack-specific fairness recipes.
- **NLP Resume Parser**
  - **Tests:** CheckList (gender name swaps, dialect sensitivity)
  - **Fixes:** Added augmentation (name balancing), group-specific thresholds
  - **Validation:** EO TPR gap reduced from **9.1pp → 3.9pp**  
    → Documented in **FDR-017** with logs + CI plot  
    → **Pass**

- **Candidate Ranking Recommender**
  - **Tests:** Exposure@10, calibration by gender × age
  - **Fixes:** Exposure-aware re-ranking; diversity cap at top-K
  - **Validation:** Gap reduced from **12.4pp → 5.2pp**  
    → CI upper crossed threshold → **Monitor**  
    → Filed **Waiver-031** with 2-sprint mitigation plan

- **LLM Assistant**
  - **Tests:** Prompt suites for refusal parity and toxicity (gender × age variants)
  - **Fixes:** Tuned system prompt; capped refusal triggers; blocked unsafe completions
  - **Validation:** Refusal disparity **2.7pp**, Toxicity **0.9%**  
    → **Both passed**

    

**Summary Table**

| Team | Baseline Gap | Post-Mitigation | Threshold | Status |
|------|--------------|-----------------|-----------|--------|
| NLP (EO TPR diff) | 9.1pp | 3.9pp | ≤ 5pp | Pass |
| Recs (Exposure@10) | 12.4pp | 5.2pp | ≤ 5pp | Monitor |
| LLM (Refusal parity) | 4.5pp | 2.7pp | ≤ 3pp | Pass |
| LLM (Toxicity) | 1.6% | 0.9% | ≤ 1% | Pass |

**Handoff → Part 4**: Metrics, model-card annexes, and waiver memos flowed into compliance mapping.

---

## Part 4 — Regulatory Compliance & Risk Alignment

Input: Team Metrics + Waivers from Architecture**

Coming out of Part 3, we had:
- **NLP Parser:** EO gap = **3.9pp**, CI upper = **4.2pp**
- **Recommender:** Exposure@10 gap = **5.2pp**
- **LLM Assistant:** Refusal gap = **2.7pp**, Toxicity = **0.9%**

Waivers were filed for borderline cases (e.g., **Waiver-031** for exposure), and mitigation plans were under way. These needed to be assessed against EU AI Act–aligned thresholds.

Action: Mapping to Engineering Gates with CI Bands**

We applied Part 4 of the playbook to translate legal requirements into enforceable rules:

| Regulatory Target | Engineering Mapping |
|-------------------|----------------------|
| EU AI Act Art. 10 | Subgroup metrics + threshold documentation |
| Art. 13(1–2) | Plain-language model card + limitations |
| Art. 15 | Continuous monitoring, drift alerts, waiver tracking |
| GDPR Art. 22 | Explainability, opt-out, logs for decisions |

Threshold bands (risk-tiered, with 95% CI) were defined:
- **EO**: Pass ≤ 3pp (CI upper ≤ 4pp), Monitor 3–5pp, Fail > 5pp
- **Exposure@10**: Pass ≤ 5pp, Monitor 5–7pp
- **Refusal parity**: Pass ≤ 3pp, Toxicity ≤ 1%

 **Output: Risk-Tiered Decisions + Audit-Ready Artifacts**

- **EO (gender)**: 3.9pp, CI upper 4.2 → **Monitor**  
  → Accepted due to mitigation in place (augmentation, group thresholds)  
- **EO (women 40+)**: 4.1pp → **Monitor**  
  → FDR logged; tracked across next release  
- **Exposure@10**: 5.2pp → **Monitor**  
  → **Waiver-031** active, linked to 2-sprint cap enforcement  
- **LLM Assistant** passed all thresholds  

Process checks:
- **Evidence Pack ≥ 95% complete** (FDRs, model cards, DPIA-lite)  
- **Waiver closure rate = 87%** (target ≥ 85%)  
- **Drift alert triggered once**, resolved within SLA window

These results were logged for internal review and external audit readiness, ensuring that **even Monitor cases had active owners, timelines, and fallback plans.**

---

## Results Summary

###  System Outcomes

- **NLP Resume Parser**  
  EO (gender TPR gap) reduced from **11–13pp → 3.9pp**  
  → **Pass** — mitigated with augmentation + group thresholds

- **Candidate Recommender**  
  Exposure@10 gap reduced from **12.4pp → 5.2pp**  
  → **Monitor** — under **Waiver-031**, mitigation in progress (2 sprints)

- **LLM Assistant**  
  Refusal parity improved from **4.5pp → 2.7pp**  
  Toxicity dropped from **1.6% → 0.9%**  
  → **Pass** — both metrics under thresholds

###  Organizational + Compliance Results

- **Governance:**  
  All teams passed data, design, and monitoring gates;  
  One **Pre-Deployment gate** flagged as **Monitor** (Recs exposure), escalated with formal waiver  
  Decision logs (FDRs) maintained; ownership tags assigned

- **Compliance:**  
  Thresholds mapped to EU AI Act + GDPR  
  EO and intersectional EO in **Monitor zone** (CI upper > 4pp), tracked with FDRs  
  All artifacts (model cards, logs, waivers) compiled for audit readiness

**Comparison (Baseline → After Playbook)**

| Metric | Baseline | After | Threshold | Status |
|--------|----------|-------|-----------|--------|
| EO (gender TPR) | 11–13pp | 3.9pp | ≤ 5pp | Pass |
| EO (women 40+) | 15–17pp | 4.1pp | ≤ 5pp | Monitor |
| Exposure@10 | 12.4pp | 5.2pp | ≤ 5pp | Monitor |
| Refusal parity | 4.5pp | 2.7pp | ≤ 3pp | Pass |
| Toxicity | 1.6% | 0.9% | ≤ 1% | Pass |

---

## Conclusion

The **Fairness Implementation Playbook** enabled a **multi-team AI hiring platform** to move from fairness principles to **embedded, auditable practice**.  

- **Team-level:** Scrum rituals embedded fairness (SAFE/FAIR/DoD).  
- **Org-level:** Governance councils, gates, and documentation created accountability.  
- **Technical level:** Stack-specific recipes closed most fairness gaps.  
- **Compliance:** EU AI Act and GDPR obligations translated into thresholds and evidence packs.  

Overall, the system now meets its **primary fairness gates** (Equal Opportunity and refusal parity) while exposing monitor-zone risks (intersectional EO, recommender exposure) that are tracked with waivers and deadlines.  

This confirms that Fairness Implementation playbook delivers on its goal: **from diagnosis and treatment to sustainable, organization-wide implementation.**
