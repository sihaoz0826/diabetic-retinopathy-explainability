# Local Explanations for Patients

The `explanation_local.pdf` follows **exactly** the structure outlined in the explanation needs section, with five main sections corresponding to the five explanation need categories:

1. **Explanation Need 1: Clear, Actionable Results** - Plain language diagnosis statement, translation of medical terminology (e.g., "Mild DR" → "earliest signs of changes in tiny blood vessels"), practical meaning for daily life/vision, visual representation with patient's retinal image, references to observable features (e.g., "small red dots," "fluffy white patches") (1.1-1.3)

2. **Explanation Need 2: Understanding the "Why"** - Simple descriptions of detected features (microaneurysms as "tiny balloon-like swellings," cotton wool spots, hard exudates), visual explanation pointing to specific image regions (e.g., "middle-right section," "extending from the main nerve"), basic non-technical explanation of how AI system works using analogy ("highly trained expert who has studied countless eye images") (2.1-2.3)

3. **Explanation Need 3: Trust and Confidence** - Validation statements (system "developed and tested by medical experts," "trained on vast number of real patient images, validated against diagnoses made by experienced ophthalmologists"), explicit screening vs. diagnosis distinction ("automated screening result, not a definitive medical diagnosis"), emphasis on need for professional evaluation (3.1-3.3)

4. **Explanation Need 4: Urgency and Next Steps** - Severity-specific urgency indicators (Mild: "not an emergency, but prompt attention needed, schedule within weeks to months"; Moderate: "schedule within few weeks to a month"), numbered actionable steps (contact primary care, schedule appointment, bring results, discuss diabetes management), cost and accessibility guidance (insurance coverage, resources from doctor/clinic) (4.1-4.3)

5. **Explanation Need 5: Uncertainty Communication** - Acknowledgment of potential uncertainty (image quality, anatomical variations, rare conditions), guidance for inconsistent results ("if result seems inconsistent with previous doctor's assessment or you experience vision changes, see eye care professional right away, always trust your symptoms") (5.1-5.2)

**Design**: Written at an 8th grade reading level for patients without medical training, using short sentences, simple words, and immediate explanations of any medical terms. Empathetic tone, visual references to patient's own image, simple analogies (e.g., blood vessels as "small roads that carry blood"), action-oriented focus, structured format matching explanation needs.

**Code**: `local_explanations_code.ipynb` (cells 3-10). Process: load image → model prediction → LLM-generated explanation using structured prompt addressing all five needs with explicit 8th grade reading level requirement → HTML/PDF generation. Technique: Google Gemini 2.5 Flash LLM with image input and structured prompt emphasizing simple language. Based on the Canvas hint about ensuring explanations are at an 8th grade reading level, this requirement was explicitly incorporated into the LLM prompt, as reading level is particularly critical for patient-facing local explanations (unlike global explanations for trained healthcare workers). Output: `local_explanations_outputs/[PATIENT_NAME]/local_explanation_report.html` and `.pdf`.

**Examples in explanation_local.pdf**: Two patient reports - **James** (Male, Mild DR) and **Maria** (Female, No DR) - demonstrating how the framework adapts to different severity levels while consistently addressing all five explanation needs in accessible language.

