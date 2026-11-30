# Requirements Specification — LeafCam

**Version:** 1.0 (Week 2)
**Student:** Muhammad Amir Redzuan bin Supri (A24AI0112, Section 3)
**Builds on:** [week1_project_scope.md](week1_project_scope.md)

---

## Section 0 — Project Framing & Application Scope

**Refinement from Week 1:** V1 is fixed to **tomato** with the **10 PlantVillage tomato classes** (9 diseases + healthy). Other crops are deferred until reliable labelled data is available.

| Framing element | Content |
|---|---|
| **Problem Evidence** | (1) Up to 40% of global crop production is lost to plant pests and diseases each year (FAO & IPPC, 2021). (2) A CNN reached 99.35% on lab images but only 31.4% on images from other conditions (Mohanty et al., 2016). (3) Lab-trained models scored only 15–40% on real field photos (Singh et al., 2020). |
| **Related Work / Approaches** | (1) Mohanty et al. (2016): large CNNs on PlantVillage, very high lab accuracy. (2) Ahmed et al. (2022): lightweight MobileNetV2-based tomato classifier, 99.30% on lab images; MobileNetV2 97.27% and EfficientNet-B0 96.94% baselines. (3) PlantDoc (Singh et al., 2020): field-photo dataset showing lab-trained models generalise poorly. (4) Mobile apps such as Plantix: fast photo diagnosis, but accuracy not reported and many need internet (Siddiqua et al., 2022). |
| **Limitation (Gap)** | Lightweight models are usually compared on lab accuracy only. There is no fair MobileNetV2 vs EfficientNetB0 comparison that also reports **field accuracy, model size and speed**, inside an app that **shows confidence and says "uncertain"** instead of giving a confident wrong answer. |
| **Objective O1** | **To design** a leaf-photo app that shows the top-3 predictions with confidence and flags uncertain or out-of-scope photos. |
| **Objective O2** | **To develop** MobileNetV2 and EfficientNetB0 models using transfer learning for 10-class tomato leaf disease classification. |
| **Objective O3** | **To evaluate and compare** both models on lab and field photos (accuracy, macro-F1, model size, speed) and choose one for the app. |
| **Users** | **Primary:** small tomato farmers. **Secondary:** agricultural extension officers. **Other:** students and researchers. |
| **Supported Tasks** | (T1) Accept a photo of one tomato leaf. (T2) Classify it into one of 10 classes. (T3) Show the top-3 classes with confidence and model version. (T4) Say "uncertain" when confidence is low and suggest retaking the photo or asking an officer. (T5) Reject photos that are not tomato leaves or are unusable. |
| **Information / Knowledge Domain** | Tomato leaf images labelled with 9 diseases (bacterial spot, early blight, late blight, leaf mould, Septoria leaf spot, spider mites, target spot, yellow leaf curl virus, mosaic virus) and healthy, from PlantVillage (lab) and PlantDoc (field). |
| **Operating Context** | A farmer or officer photographs one leaf in the field with a phone, or uploads a photo on a laptop. The model runs on a normal CPU or phone. Lighting, background and camera quality vary. |
| **Constraints** | **Data:** public datasets only; PlantVillage is lab-only; field data is small. **Compute:** training on free Google Colab; prediction must run on CPU/phone. **Time:** one semester. **Privacy:** phone photos may contain GPS location. **Licence:** PlantDoc is CC BY 4.0; PlantVillage licence not confirmed. |
| **Out-of-Scope Tasks** | The system shall not recommend pesticides, doses or treatment plans; diagnose crops other than tomato; detect several diseases on one leaf; estimate how severe a disease is; or replace an expert or lab diagnosis. |
| **Evaluation Focus** | Which lightweight model gives the best balance of **lab accuracy, field accuracy, size and speed**, and does the app avoid confident wrong answers by flagging uncertain and out-of-scope photos? |

---

## Section 1 — Functional Requirements

| # | The system SHALL | The system SHALL NOT |
|---|---|---|
| **FR1** | Classify a photo of one tomato leaf into one of the 10 supported classes. | Give a disease label for other crops or classes not in the list. |
| **FR2** | Show the top-3 predicted classes with confidence scores, plus the model name and version. | Present a prediction as a confirmed diagnosis. |
| **FR3** | Say "uncertain" and suggest retaking the photo or asking an officer when the top confidence is below the set threshold. | Show a single label with no warning when confidence is below the threshold. |
| **FR4** | Reject photos that are not tomato leaves or are unusable (too small, blank, damaged) and explain why. | Classify a photo that failed the scope or quality check. |
| **FR5** | Give general next-step advice with every result (e.g. "confirm with your local agriculture officer"). | Recommend specific pesticides, doses or treatment schedules. |
| **FR6** | Let an evaluator run one photo through both models and see each model's prediction, confidence and time. | Show the comparison mode to normal users as the default screen. |

---

## Section 2 — Non-Functional Requirements

| # | Attribute | Requirement | Measurement Method | Metric | Threshold |
|---|---|---|---|---|---|
| **NFR1** | Performance | Predictions shall be returned quickly on a normal CPU or phone. | Time 100 test photos from start to finish (preparing the image + prediction) on a laptop CPU or Colab CPU, after one warm-up run. | p90 time per photo | **< 500 ms** |
| **NFR2** | Correctness (lab) | The chosen model shall classify lab photos accurately for every class. | Test on a PlantVillage tomato test set that was never used in training, with each class represented fairly. | Macro-F1; accuracy | **≥ 0.95**; **≥ 95%** |
| **NFR3** | Robustness (field) | The chosen model shall still be useful on real farm photos. | Test on PlantDoc tomato field photos for the classes that match, never used in training. | Field accuracy | **≥ 50%** (published results: 15–40%) |
| **NFR4** | Deployability | The chosen model shall be small enough for a phone. | Export each model to a mobile format (e.g. TFLite) and record the file size. | File size | **≤ 20 MB** |
| **NFR5** | Reproducibility | Rerunning the data and training steps shall give the same data and similar results. | Rerun the data pipeline and compare file checksums; train each model twice with a fixed random seed. | Checksum match; accuracy difference | **100%** match; **≤ 1** percentage point |

---

## Section 3 — Responsible AI Requirements

| # | Attribute (Risk) | Requirement | Measurement Method | Metric | Threshold |
|---|---|---|---|---|---|
| **RAI1** | Safety — over-trust in wrong answers | Answers shown as "confident" shall be reliable; low-confidence answers shall be marked "uncertain". | Apply the confidence threshold on the field test set; check how often confident answers are right. | Accuracy of confident answers; confident-but-wrong rate | **≥ 85%**; **≤ 10%** of field photos |
| **RAI2** | Fairness — uneven performance across classes | No disease class shall perform badly without it being reported. | Measure recall for each class on the lab test set; report the lab vs field gap for each class. | Lowest class recall; classes reported | **≥ 0.85**; **100%** of classes |
| **RAI3** | Privacy — photo metadata | Prepared photos shall not keep EXIF data (GPS location, device details); user photos are not kept without permission. | Check EXIF of every prepared image; check storage after test sessions. | Prepared images with EXIF; photos kept without permission | **0**; **0** |
| **RAI4** | Safety — out-of-scope photos | Non-tomato and non-leaf photos shall be rejected instead of being given a tomato disease label. | Test with at least 50 out-of-scope photos (other crops, non-plant objects) mixed with real tomato leaves. | Rejection rate; wrongly rejected tomato leaves | **≥ 90%**; **≤ 10%** |
| **RAI5** | Transparency | Every result shall show confidence, model version and a note that it is not a confirmed diagnosis. | Check every result screen during the 100-photo speed test. | Results showing all three | **100%** |

---

## Reflection

**Which Responsible AI requirement will be the most difficult to measure or enforce? Why?**

**RAI4 (rejecting out-of-scope photos)** will be the hardest. A normal classifier always chooses one of its 10 classes, so if a farmer uploads a photo of another plant, such as a chilli or durian leaf, it will still give it a tomato disease label, sometimes with high confidence. Enforcing RAI4 needs an extra check, but that check might also reject real farm photos that have messy backgrounds, shadows or several leaves. It is also hard to measure, because there are endless kinds of wrong photos, so passing a 50-photo test does not prove that the system will reject every wrong photo a farmer might upload.