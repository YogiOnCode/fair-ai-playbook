# Fair AI Playbook

Three connected playbooks for finding, fixing and preventing unfair outcomes in AI systems. They are
written for teams that build or run models: engineers, data scientists, product managers and compliance staff.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" alt="Audit finds where a system is unfair and hands over the metrics to track it. Intervention fixes it in the data, the training or the output. Implementation makes fairness routine in teams, governance and compliance." width="840">
</picture>

| Step | Playbook | Question it answers |
|---|---|---|
| 1 | [Audit](1-audit/README.md) | Is the system unfair, to whom, and how do we measure it? |
| 2 | [Intervention](2-intervention/README.md) | Where in the pipeline do we fix it: data, training or output? |
| 3 | [Implementation](3-implementation/README.md) | How does fairness become routine in teams, governance and compliance? |

Each playbook has a workflow overview, one guide per stage, a worked case study and a glossary.

## What is in each

**1. Audit**
[Historical context](1-audit/Historical_Context.md) ·
[Fairness definitions](1-audit/fairness_definitions.md) ·
[Sources of bias](1-audit/sources_of_bias.md) ·
[Fairness metrics](1-audit/fairness_metrics.md) ·
[Case study](1-audit/Case_Study.md)

**2. Intervention**
[Causal analysis](2-intervention/Causal_Fairness_Toolkit.md) ·
[Pre-processing](2-intervention/Preprocessing_Fairness_Toolkit.md) ·
[In-processing](2-intervention/InProcessing_Fairness_Toolkit.md) ·
[Post-processing](2-intervention/PostProcessing_Fairness_Toolkit.md) ·
[Case study](2-intervention/Case_Study.md)

**3. Implementation**
[Fair AI Scrum](3-implementation/fair_ai_scrum.md) ·
[Governance](3-implementation/organizational_integration_governance_toolkit.md) ·
[Architecture cookbook](3-implementation/advanced_architecture_cookbook.md) ·
[Regulatory alignment](3-implementation/regulatory_compliance_risk_alignment.md) ·
[Case study](3-implementation/case_study.md)

## How to use it

Start with the audit playbook, even if you already suspect where the problem is. Its outputs are the
inputs of the intervention playbook, and the implementation playbook assumes both exist.

The thresholds and effort estimates are starting points. Set your own for your domain, your risk level
and the rules that apply to you. The case studies are worked examples with made-up numbers.

## Background

I wrote these playbooks in 2025 as the three graded projects of a course on fairness in AI. They are a
method to follow and adapt. They are not legal advice, and the regulatory guide reflects the rules as I
understood them in 2025.
