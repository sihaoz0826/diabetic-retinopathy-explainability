# Explainable AI for Diabetic Retinopathy

Explainability analysis for a deep-learning **diabetic retinopathy** classifier — turning an opaque
image model into something a clinician (and a patient) can actually understand. The project produces
both **global** explanations (how the model behaves overall) and **local** explanations (why it made a
specific prediction for a specific patient), and packages them into human-readable reports.

## What's inside

### Global explanations — "how does the model behave overall?"
- SHAP-based feature attributions across all classes
- Model performance & error analysis (confusion matrix)
- Dataset/distribution audits (class, age, and gender distributions) to surface potential bias

### Local explanations — "why this prediction for this patient?"
- Per-patient SHAP explanations over the input retina image
- Patient-friendly HTML report generation (example patients included)

## Layout

| Path | Contents |
|---|---|
| `global_explanations_code.ipynb` | Global explainability analysis (SHAP, performance, distributions) |
| `local_explanations_code.ipynb` | Per-image local explanations + report generation |
| `training_scripts/` | Model training notebook |
| `global_explanations_outputs/` | Generated plots (SHAP, confusion matrix, distributions) |
| `local_explanations_outputs/` | Example per-patient explanation reports (HTML + images) |
| `*_report.md`, `target_audience_design.md` | Written reports + audience/communication design |

## Tech Stack

Python · PyTorch · SHAP · scikit-learn · matplotlib · Jupyter

## Notes

Notebook outputs are cleared for size/cleanliness; the generated figures are preserved under the
`*_outputs/` folders. The raw medical dataset is not included.
