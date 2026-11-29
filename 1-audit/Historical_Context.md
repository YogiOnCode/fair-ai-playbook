# Historical Context Assessment

## 1. Purpose

This is the first step in our Fairness Audit Playbook.  
Here, the aim is to find historical patterns of discrimination that could quietly reappear in an AI system. We’re not just looking for small “bugs” in the code we are looking deeper, at the roots of bias that come from social history, politics, and structural inequalities.

**Why this matters for the company:**

- Historical biases don’t just disappear; they often get embedded into datasets, features, and even model behaviour.  
- If we identify them early, we can avoid costly rework, possible legal trouble, and reputational damage.  
- The findings here will directly guide the [Fairness Definition Selection](fairness_definitions.md)in the next stage, that is, deciding exactly what kind of fairness we should be aiming for.

---

## 2. Key Concepts

### 2.1 Technological Continuity of Discrimination
Technologies have often carried forward existing social hierarchies instead of breaking them.  
**Example:** In the 20th century, mortgage lending used racial redlining; today’s credit scoring may unintentionally replicate this by using ZIP code as a proxy.  
**Audit Tip:** If your domain has a long history of exclusion (like tech hiring or healthcare access), expect similar risks to show up in AI systems.

### 2.2 Encoded Social Categories
Categories like race, gender, or caste are not purely “natural” but they are socially and historically constructed, often embedded in classification systems.  
**Example:** Binary gender datasets erase non-binary identities; ICD medical codes came out of political negotiations, not purely scientific reasoning.  
**Audit Tip:** Check how categories in your data were originally defined. Do they represent actual diversity, or are they an outdated way of looking at things?

### 2.3 Data Representation & Social Context
- **Politics of Classification:** Who decided the categories, and are they still relevant today?  
- **Strategic Ignorance:** Missing data often shows who was ignored historically (e.g., undercounting Black maternal deaths).  
- **Codification:** Complex realities reduced to simplistic encodings (e.g., one-hot vectors for race).  
- **Power Asymmetries:** Who collected the data, and for whose benefit?

### 2.4 Technical Instantiation of Historical Bias
Historical bias can become technical bias when it gets mathematically encoded.  
**Example:** Obermeyer et al. (2019) = a healthcare algorithm underestimated Black patients’ needs because it used healthcare cost as a proxy for health.  
**Audit Tip:** Trace your model’s inputs and see how they might be carrying forward past inequalities.

### 2.5 Proxy Discrimination
Protected attributes can sneak back in through variables that are highly correlated with them.  
**Example:** ZIP codes can act as race proxies (a redlining legacy); certain sports or job titles can serve as gender proxies.  
**Audit Tip:** Measure correlations between your features and sensitive attributes that even “neutral” variables can be biased.

### 2.6 Feedback Loop Amplification
Small initial biases can grow larger over time.  
**Example:** Predictive policing → more police in already over-policed areas → more arrests → reinforces the “high crime” label.  
**Audit Tip:** Check if your system will influence future data collection in a way that worsens bias.

### 2.7 Domain-Specific Manifestations
Bias can look very different depending on the domain:  
- **Healthcare:** Underrepresentation in clinical trials  
- **Hiring:** Gendered language in resumes  
- **Finance:** Loan algorithms inheriting redlining patterns  
- **Vision AI:** Facial recognition underperforming on darker-skinned women  
**Audit Tip:** Always tailor your fairness checks to the specific domain.

### 2.8 Intersectionality
Bias often affects people most severely when multiple identities overlap.  
**Example:** Facial recognition has the worst accuracy for darker-skinned women (Buolamwini & Gebru).  
**Audit Tip:** Don’t just check race or gender separately, but check combinations like race AND gender together.

---

## 3. Step-by-Step Historical Context Audit Process

**Historical Pattern Identification**  
- Research past discrimination in your domain.  
- Look at how older technologies reinforced these patterns.

**Pattern-to-System Mapping**  
- Link historical bias to the stages of the ML lifecycle:  
  - Problem formulation  
  - Data collection  
  - Feature engineering  
  - Model selection  
  - Evaluation metrics  
  - Deployment

**Proxy Variable Analysis**  
- Identify “neutral” features that might actually act as stand-ins for sensitive attributes.

**Feedback Loop Check**  
- Predict whether your system could make existing bias worse over time.

**Intersectional Impact Review**  
- Break down performance not just by single groups, but also by intersections.

---

## 4. Outputs for the Next Stage

Once you finish this step, you should have:  
- A **List of Relevant Historical Patterns** (e.g., gender disparity in tech hiring)  
- A **List of High-Risk Features or Variables** (e.g., university names, ZIP codes)  
- **Domain-Specific Risk Notes** (e.g., diagnostic bias in healthcare)  
- An **Intersectional Risk List** (e.g., women of color underrepresented in past hiring data)  

These outputs will feed directly into **Fairness Definition Selection**, where we decide which fairness metrics make sense for our use case.

---

## 5. Example: AI in Hiring

**Scenario:** Resume screening AI trained on past hiring data.  
**Findings from Historical Context:**  
- Tech industry has long underrepresentation of women and minorities (historical pattern).  
- Degree and university prestige correlate with socio-economic status and race (proxy variable).  
- Certain technical terms and extracurriculars are more common in male candidates (proxy variable).  
- **Feedback loop risk:** If the AI keeps hiring from the same profile, diversity will shrink over time.  
- **Intersectional risk:** Women of color have very few positive examples in historical hiring data.

---

## 6. Practical Challenges

- **Limited Historical Knowledge:** Work with historians, social scientists, or domain experts.  
- **Resistance from Technical Teams:** Present findings as performance and risk issues, not just “ethics talk.”  
- **Data Gaps:** Sometimes you will need to build or source new datasets to detect certain biases.

---

## 7. Evaluation Checklist

- Have we identified relevant historical discrimination patterns?  
- Have we mapped these patterns to our AI system’s lifecycle stages?  
- Have we detected potential proxy variables?  
- Have we checked for possible feedback loops?  
- Have we included intersectional analysis?  
- Are outputs documented for Fairness Definition Selection?
---

## 8. Validation Framework

To make this assessment actionable, each output should be validated against clear thresholds.  
This ensures we can say whether the system **passes**, **requires caution**, or **fails** at this stage.

| Checkpoint | Validation Criteria | Pass | Needs Attention | Fail |
|------------|---------------------|------|-----------------|------|
| Historical Patterns Identified | Key past discrimination patterns documented and linked to domain | ≥3 well-documented patterns | 1–2 vague patterns | None identified |
| Mapping to ML Lifecycle | Each stage (formulation, data, features, model, metrics, deployment) mapped to possible risks | All stages covered | Some stages missing | No mapping |
| Proxy Variables | Correlation analysis done for suspected proxies (e.g., ZIP, education prestige) | High-risk proxies flagged | Only anecdotal/partial | No proxy check performed |
| Feedback Loops | Scenario analysis of whether AI influences future data collection | Documented with risks noted | Mentioned but no analysis | Ignored |
| Intersectionality | At least one analysis of combined protected attributes (e.g., race × gender) | Done with data evidence | Mentioned only qualitatively | Not considered |

**Decision Rule:**  
- Pass → Move forward to Fairness Definition Selection  
- Needs Attention → Document limitations, revisit before deployment  
- Fail → Stop audit, collect more data or redesign problem formulation

---

## 9. Effort Estimate (FTE)

For a typical medium-complexity system:  
- **Time:** 1–2 weeks  
- **FTE:** ~0.5 FTE (data analyst + domain expert + compliance input)

---
## 10. Continue to Next Step

Now that you’ve identified **historical patterns**, **proxy variables**, and **domain-specific risks**, you’re ready to move to the next stage of the Fairness Audit Playbook: **Fairness Definition Selection**.

- **[← Back to Home](README.md)** — Overview & Playbook Introduction
- **[→ Next Step: Fairness Definition Selection](fairness_definitions.md)** — Choosing the right fairness criteria based on your historical risk findings

---
## 11. References

- Bowker, G. C., & Star, S. L. (1999). *Sorting things out: Classification and its consequences*. MIT Press.  
- Buolamwini, J., & Gebru, T. (2018). *Gender shades: Intersectional accuracy disparities in commercial gender classification*. FAT* Conference, pp. 77–91.  
  [Link](https://proceedings.mlr.press/v81/buolamwini18a.html)  
- Crenshaw, K. (1989). *Demarginalizing the intersection of race and sex: A black feminist critique of antidiscrimination doctrine, feminist theory, and antiracist politics*. University of Chicago Legal Forum, 1989(1), 139–167.  
  [Link](https://chicagounbound.uchicago.edu/uclf/vol1989/iss1/8/)  
- Ensign, D., Friedler, S. A., Neville, S., Scheidegger, C., & Venkatasubramanian, S. (2018). *Runaway feedback loops in predictive policing*. FAT* Conference, pp. 160–171.

---



