## 1. Project Name and Domain

**Project name:** LeafCam — Lightweight Deep Learning for Tomato Leaf Disease Classification

**Domain:** Agriculture / Computer Vision (image classification on mobile devices)

**Summary:** LeafCam lets a farmer take a photo of a tomato leaf with a phone and get a quick first opinion. The system classifies the leaf as healthy or as one of several common tomato diseases. It compares two lightweight deep learning models, MobileNetV2 and EfficientNetB0, to find which one works best on a phone or other low-cost device.

## 2. Problem Statement

Plant diseases reduce tomato harvests, and farmers often do not know what is happening to their plants until the damage has spread. In Malaysia, small tomato farmers in highland areas such as Cameron Highlands usually identify diseases by eye or by searching the internet for similar pictures. This is risky because many problems look alike at an early stage. For example, yellow spots caused by a disease can look like a nutrient shortage, and early blight, late blight and Septoria leaf spot all start as dark spots. A wrong guess can lead to the wrong treatment, wasted pesticide or action that comes too late.

AI is suitable because recognising a disease from a leaf photo is an image pattern-recognition task, and a simple checklist cannot capture how differently the same disease can look in different lighting, leaf ages and stages. However, models trained on clean laboratory photos often perform poorly on real farm photos, so this project will measure the models on both lab and field images, and the app will say when it is unsure. LeafCam only gives a first opinion; it does not replace an agricultural officer or recommend pesticides.


## 3. Evidence of the Problem:

| # | Evidence | Source |
|---|----------|--------|
| E1 | Plant pests and diseases cause the loss of up to 40% of global crop production every year. | FAO & IPPC (2021). *Scientific review of the impact of climate change on plant pests.* https://doi.org/10.4060/cb4769en |
| E2 | A deep learning model trained on 54,306 PlantVillage leaf images reached 99.35% accuracy on lab images, but only 31.4% on images taken under different conditions. | Mohanty, Hughes & Salathé (2016). *Frontiers in Plant Science, 7*, 1419. https://doi.org/10.3389/fpls.2016.01419 |
| E3 | Models trained on lab images reached only 15–40% accuracy on real field photos. | Singh et al. (2020). PlantDoc. https://arxiv.org/abs/1911.10317 |
| E4 | Of 17 plant-disease apps reviewed, none offered all expected functions, 35% needed constant internet, and none reported their accuracy. | Siddiqua et al. (2022). https://arxiv.org/abs/2208.02446 |

## 4. Initial Related Work:

| # | Study / existing solution | What it does | Limitation for this problem |
|---|---------------------------|--------------|------------------------------|
| R1 | Mohanty et al. (2016) | Used large CNNs (AlexNet, GoogLeNet) to classify 38 crop–disease classes from PlantVillage leaf photos. | Large models not designed for phones; accuracy drops sharply on photos from other conditions. |
| R2 | Ahmed et al. (2022), lightweight tomato classifier — https://arxiv.org/abs/2109.02394 | MobileNetV2-based model for 10 tomato classes: 99.30%; baselines MobileNetV2 97.27%, EfficientNet-B0 96.94%. | Tested on lab images only; field performance not measured. |
| R3 | PlantDoc dataset (Singh et al., 2020) | 2,598 real field images across 13 plant species and 27 classes. | Small dataset; field accuracy still low; no comparison of lightweight models. |
| R4 | Mobile apps such as Plantix (reviewed by Siddiqua et al., 2022) | Farmer photographs a plant and gets a diagnosis and advice. | Accuracy not reported; many need internet; users cannot tell how reliable the answer is. |

## 5. Engineering Gap / Limitation

1. **The lab-to-field gap is rarely measured.** Most lightweight-model studies report accuracy only on clean PlantVillage images. LeafCam will test on both lab images and a separate set of real field photos.
2. **No fair comparison with deployment measures.** MobileNetV2 and EfficientNetB0 are usually compared on accuracy only. LeafCam will compare them using the same data and training steps, and also measure model size and speed on a normal CPU.
3. **No signal when the model is unsure.** Many apps give one answer without a confidence level. LeafCam will show confidence and say "uncertain" when the model should not be trusted.

These are practical engineering gaps, not a claim of a new algorithm.

## 6. Project Objectives

1. **Train** two lightweight models (MobileNetV2 and EfficientNetB0) using transfer learning to classify tomato leaf photos into 10 classes (9 diseases + healthy).
2. **Evaluate and compare** both models on lab images and real field images, using accuracy, macro-F1, model size and prediction time.
3. **Build** a simple prototype app that takes a leaf photo, shows the top predictions with confidence, and warns the user when the result is uncertain.

## 7. Target Users

- **Primary:** small tomato farmers who want a quick first opinion in the field.
- **Secondary:** agricultural extension officers (e.g. from the Department of Agriculture or MARDI) who can use it to decide which farms to visit first.
- **Other:** agriculture and AI students or researchers who need a reproducible comparison of lightweight models.

## 8. Data Sources

| # | Source | URL | Use in this project |
|---|--------|-----|---------------------|
| D1 | PlantVillage dataset — lab photos on a plain background; tomato subset has 10 classes | https://github.com/spMohanty/PlantVillage-Dataset | Training, validation and lab test data |
| D2 | PlantDoc dataset — real field photos (CC BY 4.0 licence) | https://github.com/pratikkayal/PlantDoc-Dataset | Separate field test set, never used for training |
| D3 | Mohanty et al. (2016), open-access paper | https://doi.org/10.3389/fpls.2016.01419 | Baseline results and dataset description |
| D4 | Ahmed et al. (2022), open-access preprint | https://arxiv.org/abs/2109.02394 | Lightweight model baselines |

## 9. Comparison with EduAdvisor

| Aspect | EduAdvisor (lab example) | LeafCam |
|--------|--------------------------|---------|
| Core idea | Answers students' questions using university documents | Classifies a leaf photo into a disease class |
| Similarities | Clear users, scope limits, evaluation targets and responsible-AI checks; refuses out-of-scope questions | Same: clear users, rejects non-tomato photos, evaluated against targets, shows confidence |
| Input / output | Text question → text answer | Leaf photo → disease label, top-3 confidence scores, "uncertain" warning |
| AI type | Language model that searches documents | Image classification model (CNN) using transfer learning |
| Role of data | Documents are searched each time a question is asked | Labelled images are used to train and test the model |
| Main risk | Made-up or unsupported answers | Accuracy drop on field photos; confident wrong predictions |

## 10. Responsible AI Risks

| # | Risk | Why it matters | Initial mitigation |
|---|------|----------------|--------------------|
| RAI-1 | Over-trust in a wrong prediction | A confident wrong label could lead to the wrong pesticide or a missed disease | Show confidence and top-3; say "uncertain — ask an agriculture officer" when confidence is low; no pesticide advice |
| RAI-2 | Dataset bias / poor generalisation | Lab photos have plain backgrounds and even lighting; farm photos do not, and some diseases have far fewer images | Separate field test set; report results for each class |
| RAI-3 | Privacy of photo metadata | Phone photos can contain GPS location and device details | Remove photo metadata (EXIF) before storing; do not keep user photos without permission |
| RAI-4 | Out-of-scope photos | Users may upload other plants or random photos and still get a tomato disease label | A check that rejects non-tomato or unusable photos |