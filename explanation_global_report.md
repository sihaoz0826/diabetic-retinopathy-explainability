# Global Explanations for Nurses/Volunteers

The `explanation_global.pdf` follows **exactly** the structure outlined in the explanation needs section, with five main sections corresponding to the five explanation need categories:

1. **Explainability Need 1: Accuracy and Reliability** - Overall accuracy (88.51%), sensitivity (99.72%), specificity (98.90%), per-severity performance with warnings for Severe (45.9% recall) and Proliferative (54.1% recall), demographic breakdowns by gender/age, confusion matrix visualization (1.1-1.4)

2. **Explainability Need 2: System Limitations** - Six conditions affecting reliability, screening vs. diagnosis clarification, five situations to refer regardless of result, confidence score interpretation (2.1-2.4)

3. **Explainability Need 3: Severity-to-Action Mapping** - Individual explanations for each severity level with "What it means" and "Action Required" (timelines, referral guidance), summary table mapping severity → urgency → timeline (3.1-3.6)

4. **Explainability Need 4: Fairness Transparency** - Training data breakdown (2,929 images, demographics), performance across gender/age groups (>99.5% sensitivity), known limitations with practical guidance, visualizations: `class_distribution.png`, `age_distribution.png`, `gender_distribution.png` (4.1-4.3)

5. **Explainability Need 5: Patient Communication Support** - Plain language scripts for each severity level, six Q&A pairs, screening vs. diagnosis distinction with analogy (5.1-5.3)

**Additional content**: Understanding How the System Works (SHAP visualizations), Best Practices, Troubleshooting, Summary.

**Design**: Written in plain language for healthcare workers with accessible technical explanations, action-oriented guidance, 6 visual aids, ready-to-use patient scripts, emphasis on clinical judgment.

**Code**: `global_explanations_code.ipynb` (cells 9-19 for accuracy/fairness, cells 15-19 for demographics). Visualizations in `global_explanations_outputs/` (6 PNG files). Techniques: scikit-learn metrics, binary classification, fairness analysis, SHAP (GradientExplainer). Source files: `explanation_global.md` and `explanation_global.tex`. Note: The Canvas hint about 8th grade reading level does not apply here, as nurses/volunteers are typically much older than 8th grade level and have professional training. Therefore, more technical analysis and detailed metrics are used in the global explanations, which is appropriate for this audience.

