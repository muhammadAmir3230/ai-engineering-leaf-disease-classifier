# Week 1 — Observation Sheet (Part A, redone individually)

**Original group members:** _(add names and matric numbers)_
**Redone by:** Muhammad Amir Redzuan bin Supri (A24AI0112)
**Date:** Week 1
**AI system observed:** A smartphone plant-disease diagnosis app (Plantix-style): the farmer photographs a sick plant and the app returns a disease name and advice.
**Sources:** app store listing and public description; Siddiqua et al. (2022) review of 17 plant-disease apps (https://arxiv.org/abs/2208.02446); GSMA case study on Plantix (https://www.gsma.com/solutions-and-impact/connectivity-for-good/mobile-for-development/programme/agritech/detecting-and-managing-crop-pests-and-diseases-with-ai-insights-from-plantix/)

> **Note:** The original group sheet from the Week 1 class activity was not kept, and the group could not recall the system observed in class. I therefore redid the observation activity individually in December 2026, using the same Part A template, on a plant-disease diagnosis app related to my project. Sources: the app's public description and the review by Siddiqua et al. (2022).
---

## 1. System Overview

| Item | Observation |
|------|-------------|
| Purpose | Help farmers identify crop pests, diseases and nutrient problems from a photo. |
| Setting | Smartphone in the field. |
| Users | Farmers, gardeners, extension workers. |
| Interaction | Select crop → take or upload a photo → receive a diagnosis and suggested treatment. |
| Connectivity | Many apps of this type need internet to send the photo to a server (35% of reviewed apps required an uninterrupted connection). |

## 2. Inputs, Processing and Outputs

| Stage | What I observed |
|-------|------------------|
| **Input** | Photo of a leaf, fruit or whole plant; selected crop type. |
| **Pre-processing** | Photo is uploaded and resized (not shown to the user). |
| **AI core** | Image classification model returns the most likely problem. |
| **Knowledge** | A library of disease descriptions and treatments linked to each class. |
| **Output** | Disease name, example images, description and treatment advice. |
| **Feedback** | Community forum where users can ask experts. |

## 3. AI Components Identified

- Image classification model (deep learning).
- Possibly a crop/plant detector to check the photo shows a plant.
- Recommendation content linked to the predicted class (rule-based, not AI).

## 4. Non-AI Components Identified

- Mobile app interface, camera, user accounts, cloud server, disease library, community forum, weather and market-price features.

## 5. Human Role / Human-in-the-Loop

- User chooses the crop and takes the photo (photo quality depends on the user).
- No clear confidence score in the main result in the version I observed.
- Experts in the community forum can correct a diagnosis, but this is optional and slow.

## 6. Strengths Observed

- Fast, easy, and free for the user.
- Covers many crops and problems.
- Links diagnosis to practical next steps.

## 7. Limitations and Failure Points Observed

| # | Limitation | Possible impact |
|---|-----------|-----------------|
| L1 | Accuracy is not reported to the user or publicly. | Users cannot judge how much to trust the result. |
| L2 | No visible confidence or "unsure" message. | A wrong but confident answer may lead to the wrong treatment. |
| L3 | Field photos (busy backgrounds, shadows, several leaves) differ from training images. | Accuracy likely drops in real use (research shows large lab-to-field drops). |
| L4 | Needs internet in many apps. | Not usable in areas with weak coverage. |
| L5 | Photos may include location metadata and are uploaded to a server. | Privacy concern for farm location data. |
| L6 | Treatment advice may suggest chemicals. | Risk of misuse if the diagnosis is wrong. |

## 8. Responsible AI Observations

- **Transparency:** users are not told the model's accuracy or confidence.
- **Safety:** treatment advice depends entirely on a diagnosis that may be wrong.
- **Fairness:** performance may differ by crop variety, region and phone camera quality.
- **Privacy:** uploaded photos and GPS data are stored by the provider.

## 9. Reflection

The observed app shows that image-based disease diagnosis is useful and popular, but it hides how reliable each answer is. The most important engineering improvements I identified are: measuring accuracy on realistic field photos, showing confidence and an "uncertain" result, keeping the model small enough to run offline, and protecting photo metadata. These observations guided my project scope in Part C.
