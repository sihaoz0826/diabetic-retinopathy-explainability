# Target Audience Design: End Users, Not Developers

Both global and local explanations are explicitly designed for their intended end-user audiences, not developers. The design choices reflect the explanation needs identified through personas, chatbot conversations, and hazard analysis.

## Global Explanations: Nurses/Volunteers (Not Developers)

**Target audience needs** (from explanation needs analysis): Accuracy metrics for decision-making, system limitations for safe use, severity-to-action mapping for protocols, fairness transparency for equitable care, patient communication scripts for interactions.

**Design choices for healthcare workers** (not developers):
- **Action-oriented metrics**: Provides sensitivity (99.72%), specificity (98.90%), per-severity performance - metrics healthcare workers need for clinical decision-making, not model debugging
- **Practical limitations**: Lists six conditions affecting reliability (image quality, patient movement, lighting) - operational guidance, not technical error analysis
- **Severity-to-action mapping**: Clear protocols (e.g., "Severe: schedule within 2-4 weeks") - workflow guidance, not model architecture details
- **Fairness transparency**: Performance across demographics with practical implications - addresses equity concerns, not algorithmic bias debugging
- **Patient communication support**: Ready-to-use scripts and Q&A - tools for patient interaction, not technical documentation

**What's excluded** (developer-focused content): Model architecture, training hyperparameters, gradient calculations, feature engineering details, loss functions, optimization algorithms.

**Evidence of end-user focus**: Handbook format with quick reference sections, emphasis on clinical judgment and when to override system, troubleshooting for operational issues (blurry images, low confidence), ready-to-use patient scripts.

## Local Explanations: Patients (Not Developers)

**Target audience needs** (from explanation needs analysis): Plain language results, visual understanding, trust building, clear next steps, uncertainty handling - all for patients with limited health literacy and education.

**Design choices for patients** (not developers):
- **8th grade reading level**: Short sentences, simple words, immediate explanations of medical terms - appropriate for patients like Persona Rosa (68, limited education), not technical readers
- **Visual explanations**: References to patient's own retinal image ("tiny red dots in middle-right section") - concrete, personalized understanding, not abstract feature importance
- **Empathetic tone**: "Hello! Let's talk about the results" - human-centered communication, not clinical documentation
- **Action-oriented guidance**: Numbered steps (contact doctor, schedule appointment) - practical next steps, not system architecture
- **Simple analogies**: Blood vessels as "small roads that carry blood" - accessible metaphors, not technical descriptions

**What's excluded** (developer-focused content): Model confidence scores, feature importance matrices, SHAP values, gradient explanations, attention visualizations, technical accuracy metrics.

**Evidence of end-user focus**: Based on Canvas hint about 8th grade reading level (critical for patients, not needed for developers), personalized explanations referencing patient's own image, cost/accessibility considerations (patient concerns, not technical issues), emphasis on screening vs. diagnosis distinction (patient understanding, not model validation).

## How Explanations Address Identified Needs

**Global explanations** directly map to five nurse/volunteer needs: (1) Accuracy/Reliability → performance metrics with clinical context, (2) System Limitations → operational guidance, (3) Severity-to-Action → protocol mapping, (4) Fairness → demographic performance, (5) Patient Communication → scripts and Q&A.

**Local explanations** directly map to five patient needs: (1) Clear Results → plain language with visual references, (2) Understanding "Why" → simple feature descriptions with image pointers, (3) Trust → validation statements and screening distinction, (4) Urgency/Next Steps → severity-specific timelines and actionable guidance, (5) Uncertainty → acknowledgment and guidance for inconsistent results.

Both explanation types prioritize end-user needs identified through personas and hazard analysis over developer debugging needs.

