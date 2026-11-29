# Glossary

This glossary provides quick definitions of key terms and abbreviations used across the Fairness Playbooks and case studies.

---

## Core Fairness Concepts

- **Fairness**  
  In AI/ML, fairness means that system outcomes are not unjustly biased against individuals or groups, especially those defined by protected attributes.

- **Bias**  
  Systematic and unfair difference in model outcomes that disadvantages certain groups or individuals.

- **Intersectionality**  
  The overlapping or combined effects of belonging to multiple protected groups (e.g., gender × age, race × income).

- **Protected Attributes**  
  Characteristics such as gender, age, race, disability, or socio-economic status that require legal or ethical safeguards.

---

## Playbook Frameworks

- **SAFE Stories**  
  User story format that explicitly includes fairness elements: **Specific attributes**, **Actionable goal**, **Feature integration**, **Expected measures**.

- **FAIR Criteria**  
  Acceptance criteria for fairness: **Fairness metric thresholds**, **Auditing requirements**, **Intersectional analysis**, **Reporting**.

- **Definition of Done (DoD)**  
  Checklist of tasks that must be completed before a story is marked finished, expanded to include fairness tests and documentation.

- **Fairness Decision Record (FDR)**  
  Structured document that records fairness-related choices, metrics, rationale, and limitations.

- **Model Card**  
  Documentation artifact that summarises intended use, subgroup performance, limitations, and monitoring plan for a model.

- **Waiver Memo**  
  A documented exception allowing deployment despite not meeting a fairness threshold, usually with a deadline for remediation.

---

## Governance & Compliance

- **Governance Gate**  
  A checkpoint (Data, Design, Pre-Deployment, Monitoring) with pass/fail criteria for fairness before progressing to the next stage.

- **Escalation Path**  
  A defined process for raising fairness issues from team level to guild/committee level for resolution.

- **Risk Tier**  
  Classification of a system as high, moderate, or low risk, which determines the strictness of fairness and compliance requirements.

- **EU AI Act**  
  European Union regulation setting risk-based requirements for AI systems, including transparency, documentation, and fairness.

- **GDPR Article 22**  
  A clause of the EU’s GDPR that grants individuals rights regarding automated decision-making, including explanation and contestation.

---

## Metrics & Validation

- **Equal Opportunity (EO)**  
  A fairness metric requiring equal true positive rates (TPR) across groups.

- **Demographic Parity (DP)**  
  A fairness metric requiring equal selection rates across groups.

- **Equalized Odds (EOdds)**  
  A fairness metric requiring both equal true positive rates and false positive rates across groups.

- **Confidence Interval (CI)**  
  A statistical range (e.g., 95%) around a metric estimate to account for uncertainty, especially in small subgroups.

- **Monitor Zone**  
  A middle band where disparities are within tolerance but close to thresholds, requiring tracking and possibly a waiver.

---

## Agile & Roles

- **Scrum Master (SM)**  
  Facilitates Scrum ceremonies and ensures fairness checkpoints are observed.

- **Product Owner (PO)**  
  Owns prioritisation of fairness backlog, waivers, and stakeholder messaging.

- **Fairness Core / Center of Excellence**  
  Central team that maintains standards, tools, and dispute resolution for fairness practices.

- **Fairness Guild**  
  Cross-functional group that translates policies into standards and resolves trade-offs across teams.

---
