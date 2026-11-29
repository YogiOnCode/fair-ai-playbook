# Part 4: Regulatory Compliance & Risk Alignment

---

## 1. Introduction
Fairness is not only good practice—it’s increasingly **required by law**. Regulations like the **EU AI Act** and **GDPR Article 22**, plus sector policies and audit expectations, ask teams to prove what they built is fair, explainable, and accountable.

This part makes compliance **practical**. It translates legal obligations into day‑to‑day engineering tasks, governance gates, and **clear thresholds** that teams can implement without drowning in paperwork. It plugs directly into:
- **Part 1 (Fair AI Scrum):** stories, FAIR acceptance criteria, DoD.
- **Part 2 (Org Integration):** owners, sign‑offs, escalation, gates.
- **Part 3 (Architecture Cookbook):** stack‑specific tests/mitigations.

### Inputs & Outputs 
- **Inputs (from Parts 1–3):** SAFE/FAIR criteria, DoD checks, governance gates (Data → Design → Pre‑deploy → Monitoring), test results with confidence intervals, model‑card annexes, limitation notes, any waiver memos.
- **Outputs (from this part):** regulatory mapping sheets (requirement → task → acceptance), **risk tier & controls**, audit‑ready **evidence pack** (FDRs/model cards/DPIA‑lite/logs), user‑rights runbooks (explain, contest, override), and **monitoring hooks**.


---

## 2. Learning Objectives
By the end, teams should be able to:
- Map **legal requirements → concrete development tasks** and acceptance criteria.
- Classify systems by **risk tier** and apply proportionate controls.
- Define **Pass/Monitor/Fail thresholds** with statistical justification.
- Produce **audit‑ready evidence** (complete, accurate, traceable).
- Keep compliance **lightweight** via templates and CI/CD automation.

---

## 3. Methodology
1) **Scope jurisdictions & frameworks** → EU AI Act, GDPR Art. 22, local labour/EEO, sector policies.  
2) **Risk tiering (inherent risk)** → Don’t down‑rate for planned controls. Map tier → gates.  
3) **Requirement decomposition** → Turn provisions into verifiable requirements.  
4) **Task mapping** → Add to user stories (Part 1) and gates (Part 2).  
5) **Threshold setting** → Define quantitative fairness targets and decision bands (below).  
6) **Evidence plan** → What to store, where, and for how long.  
7) **Lifecycle hooks** → Re‑assess on model changes, new groups, drift, or law updates.

---

## 4. Implementation Guidance

### 4.1 Thresholds
**Principles**  
- **Risk‑proportionate:** stricter for high‑stakes (employment/credit/health).  
- **Statistically sound:** report **95% CIs**; avoid over‑claiming on tiny groups.  
- **Feasible & staged:** targets that tighten across sprints.  
- **Legally aware:** align with non‑discrimination logic; document rationale.

**Recipe (data‑driven bands)**  
1) **Baseline** subgroup & key **intersection** gaps + CIs.  
2) **Utility bounds** (e.g., NDCG/F1/latency) at candidate operating points.  
3) Choose **target gap** (e.g., ≤ **3 percentage points** for Equal Opportunity, exposure@K, refusal parity, etc.).  
4) Define **Pass / Monitor / Fail** using point estimate **and** CI:  
   - **Pass:** point ≤ target **and** CI upper ≤ target + 1 pp.  
   - **Monitor:** point ≤ target but CI overlaps target+1–2 pp (ship with waiver + deadline).  
   - **Fail:** point > target + 2 pp **or** CI clearly above.  
5) Select ≤ **2 priority intersections** (e.g., gender×age). If data‑limited, mark and plan collection; disclose uncertainty.

> Tip: Record thresholds, trade‑offs, and rationale in an **FDR (Fairness Decision Record)** and the **model card**.

### 4.2 Regulatory → Engineering mapping (starter template)
- **Requirement (ID):** e.g., GDPR Art.22 “meaningful information about logic”.  
- **Design choice:** explanation form (feature attribution + rationale text).  
- **Dev task:** explanation API + accessible UI copy; localisation.  
- **Acceptance:** tests confirm availability/quality for all user types; logs captured.

Repeat for EU AI Act high‑risk set: **risk management, data governance/quality, technical documentation, logging/traceability, transparency, human oversight, accuracy/robustness/security, post‑market monitoring**.

### 4.3 Risk tier → Controls
- **High risk:** all four gates mandatory; DPIA/DPIA‑lite; independent review; rollback plan.  
- **Moderate:** all gates; focused DPIA‑lite; guild sign‑off.  
- **Low:** Data + Pre‑deploy gates; lightweight records; basic transparency.

### 4.4 User rights & redress (runbooks)
- **Transparency notice** (plain language, versioned).  
- **Explanation** (what factors mattered, calibrated to audience).  
- **Contest/appeal** (SLA, outcomes recorded; separation from builders).  
- **Human‑in‑the‑loop** (clear override; reasons logged).  
- **Accessibility & language support.**

### 4.5 Evidence system (audit‑ready, light on effort)
- **What:** FDRs, model cards with subgroup+intersection metrics & CIs, gate checklists/sign‑offs, DPIA‑lite, monitoring logs, override/appeal records.  
- **Where:** one repo/workspace with stable IDs & metadata (requirement tags).  
- **How:** auto‑generate via CI where possible; change‑logs; retention schedule.

### 4.6 Common risks & mitigations
- **Fragmented obligations** → Build **common‑core** controls then add local add‑ons.  
- **Over‑documentation** → Tie every artefact to a requirement ID; delete extras.  
- **Intersectional blind spots** → Require at least one intersection lens at gates; plan data collection; report uncertainty.  
- **Alert fatigue** → Tier alerts; review precision monthly.

---

## 5. Validation Framework
**Process health**  
- Gate compliance ≥ **95%** for high‑risk changes.  
- Evidence completeness ≥ **95%** of required artefacts.  
- Decision SLAs: Tier‑2 within **10 business days**; waivers closed on time ≥ **85%**.

**Outcome checks**  
- Pre‑deploy parity gaps within thresholds with **95% CIs**.  
- Post‑deploy **drift** tracked; alerts triaged; resolution SLAs met.  
- **Intersectional** pairs monitored; gaps trend down.

**Review cadence**  
- Monthly Guild review (hotspots, waivers, alerts).  
- Quarterly Steering report (trends, ROI, regulator watch).  
- Annual external‑style walkthrough (evidence, decisions, incidents).

---

## 6. Organizational Considerations

**Effort**  
- Initial setup: ~2–4 weeks of program time to establish compliance mapping, evidence templates, and regulatory hooks.  
- Ongoing: ~10–20% capacity across accountable owners for high-risk products.  

**Roles (People)**  
- **Executive / Steering:** Set risk appetite; approve high-risk thresholds; provide ultimate sign-off and incident accountability.  
- **Product Owner (PO):** Own requirement → task mapping; prioritizes compliance work; co-signs gates; owns waivers and deadlines.  
- **Legal / Policy:** Interpret provisions; ensure lawful handling of protected data; co-sign high-risk releases; interface with regulators.  
- **Data Science / ML (DS/ML):** Design compliance tests; compute subgroup + intersectional metrics with confidence intervals; author model-card annexes; log limitations.  
- **Engineering (Eng):** Implement logging, oversight UIs, re-ranking/guardrails; wire CI/CD evidence capture.  
- **Quality Assurance (QA):** Automate compliance tests; verify thresholds and documentation; track gate compliance.  
- **UX / User Research (UX/UR):** Design explanation and appeal flows; test comprehension across user groups and languages.  
- **Fairness Core:** Maintain templates and training; resolve disputes; track regulatory updates.  

**Time (per cycle)**  
- **Week 1:** Define thresholds and decision bands (Pass/Monitor/Fail); map regulatory requirements to tasks.  
- **Week 2:** Build evidence packs (FDRs, model cards, DPIA-lite, logs).  
- **Week 3:** Conduct review and sign-off (PO, Legal, Steering); finalize waiver logs.  
- **Week 4+:** Continuous monitoring, drift triage, and quarterly compliance reports.  


---

## 7. Adaptability
- **By domain:** Hiring/Credit (equal opportunity + calibration + Art.22 rights); Healthcare (recall parity + uncertainty + clinician oversight); Recommenders (exposure parity + re‑ranking + disclosure).  
- **By architecture:** Use Part‑3 recipes (LLM refusal/toxicity parity; exposure@K; CheckList; vision subgroup heatmaps) and attach evidence here.  
- **By geography:** Start with **common‑core** then add jurisdiction add‑ons (notice wording, appeal paths, recordkeeping).

---

## 8. Limitations & Future Improvements
**Limitations:** fast‑moving laws; vendor black‑boxes limit observability; small intersectional groups create statistical fragility; consent/legal bases may restrict attribute handling.  
**Future:** region‑specific common‑core maps; more automation of traceability; shared intersectional benchmarking panels; periodic external reviews.

---

## 9. Outputs & Handoff — to Global Case Study
We pass forward: **risk tier & control plan**, signed gate records, model cards, FDRs, DPIA‑lite, test fixtures, monitoring hooks, waiver log, and the **Inputs→Outputs links** from Parts 1–3.  
These become the source evidence for the **Global Case Study** that demonstrates end‑to‑end implementation and trade‑offs.

---

## 10. References
- Richardson, S., Bennett, M., & Denton, E. (2021). *Documentation for fairness: A framework to support enterprise‑wide fair ML practice*. AIES.  
- Raji, I. D., Smart, A., White, R. N., Mitchell, M., Gebru, T., Hutchinson, B., et al. (2020). *Closing the AI accountability gap*. FAccT.  
- Mitchell, M., Baker, D., Denton, E., Hutchinson, B., Hanna, A., & Smart, A. (2021). *Algorithmic accountability in practice*. FAccT.  
- Crenshaw, K. (1989). *Demarginalizing the intersection of race and sex*. U. Chicago Legal Forum.

---

## 11. Navigation
- Back to **[Playbook Overview](README.md)**  
- Back to **[Part 3: Advanced Architecture Cookbook](advanced_architecture_cookbook.md)**  
- Next: **[Global Case Study — Applying the Playbook](case_study.md)**

