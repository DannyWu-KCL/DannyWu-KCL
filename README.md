# Chun-I Wu

**Computational pathology · Interpretable AI · Precision oncology**  
Wellcome-funded PhD researcher at King’s College London

**[Nature Communications](https://www.nature.com/articles/s41467-026-78430-y)** · First author &nbsp; | &nbsp; **[IEEE ISBI 2026](https://doi.org/10.1109/ISBI61048.2026.11515631)** · Oral presentation &nbsp; | &nbsp; **Patent application filed**

I build models that predict treatment response from cancer tissue slides. My research asks which tissue patterns drive a prediction, whether they recur across hospitals, and what they can tell us about a patient’s prognosis.

## Selected research

### [HRDPath](https://www.nature.com/articles/s41467-026-78430-y) · Combining evidence across tumor sites

A single section captures only part of a tumor. I combined slides from primary and metastatic sites to predict homologous recombination deficiency (HRD) in ovarian cancer. On a held-out set of 29 patients, HRDPath improved the area under the ROC curve **from 0.808 to 0.846** compared with its strongest individual component.

Working with pathologists, I linked model attention to nuclear morphology so that we could examine what the model was using to make its predictions.

### [Adaptive Multi-Scale Graph Transformer](https://doi.org/10.1109/ISBI61048.2026.11515631) · Learning from tissue at two scales

I designed AMGT to connect cellular detail with the architecture of the surrounding tissue. It groups image patches into **16 learned prototypes** that act as intermediate decision units. This makes it possible to trace the evidence back to tissue while keeping aggregation cost linear in the number of patches.

## Current research

I’m investigating how combinations of tissue prototypes relate to survival, how to test explanations by masking tissue regions, and how to fine-tune pathology foundation models under limited GPU memory.

**Tools** · Python, PyTorch, Hugging Face, MLflow, Docker, FastAPI, pytest
