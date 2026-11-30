# Architecture Decisions & Traceability — LeafCam V1

**Version:** 1.0 (Week 2)
**Diagram:** [`week2_architecture_v1.png`](week2_architecture_v1.png)
**Builds on:** [`week2_requirements.md`](week2_requirements.md) · [`week2_evaluation_criteria.md`](week2_evaluation_criteria.md)

Engineering flow followed: Requirements → Evaluation Criteria → Architecture Needs → V1 Architecture → Architecture Decisions & Trade-offs → Traceability.

V1 is a **conceptual** architecture. Components are labelled by **function or capability**. Specific frameworks, export formats and UI tools are chosen in later topics. The two candidate model families (MobileNetV2 and EfficientNetB0) are named because comparing them is the project's stated objective (O3), not an early technology commitment.

---

## Step C1 — Simplest Architecture

**Grower takes photo → Application Interface → Image Classification Model Service → Single label**

| Requirement | Can the simple architecture support it? |
|---|---|
| FR1 (classify 10 classes) | **Partly** — only after a model is trained; the simple flow has no training or test data. |
| FR2, FR3, RAI1 (top-3, confidence, uncertain) | **No** — it returns one label with no threshold logic. |
| FR4, RAI4 (reject out-of-scope images) | **No** — a classifier always picks one of its classes, even for a non-leaf photo. |
| RAI3 (strip EXIF) | **No** — raw photos keep metadata. |
| RAI5 (model version, disclaimer) | **No** — no version information is tracked. |
| FR6, O3 (compare two models) | **No** — only one model can be served. |
| NFR2, NFR3 (lab and field accuracy) | **Cannot be measured** — no separate lab and field test data. |
| NFR1 (latency) | **Yes** — a single lightweight model is fast. |

Conclusion: the simple flow is a valid starting point but fails most requirements, so components are added in Step C2.

---

## Step C2 — Architecture Needs from Requirements

| Requirement ID | What does the requirement need? | Architecture Response |
|---|---|---|
| **FR1, NFR2, O2** | A model trained on labelled tomato leaf images. | **Lab images** source (PlantVillage), **Data Pipeline**, and **Model Training** (transfer learning) in a separate development path. |
| **NFR3, RAI2** | Accuracy must be measured on real field photos that the model never saw. | **Field images** source (PlantDoc), used **only** by the **Evaluation Point**, never by training. |
| **FR2, FR3, RAI1** | Show top-3 and confidence; flag uncertain results. | **Confidence Control** after the model, with two outputs: confident result and "uncertain". |
| **FR4, RAI4** | Reject non-tomato or unusable images. | **Image Quality & Scope Check** *before* preprocessing, with its own rejection output. |
| **RAI3** | No EXIF/GPS metadata kept. | **Image Preprocessing** strips metadata while converting to RGB and resizing. |
| **FR6, O3, RAI5** | Run either candidate model and report its version. | **Model Registry** holding both candidates with versions; the evaluator's comparison mode reads both. |
| **NFR5** | Prepared data must be reproducible and traceable. | **Data Pipeline** with ingest, inspect, prepare, validate and lineage stages (built in Week 3). |
| **NFR1, NFR4** | Fast CPU inference; small model file. | No new component. This constrains design: lightweight models only, a short prediction path, and no server round trip. |
| **O3 (all thresholds)** | Evidence for every metric. | **Evaluation Point** computing macro-F1, field accuracy, selective accuracy, size and latency. |

---

## Step C3 — V1 Conceptual Architecture (summary of diagram)

| Component | Type | Justified by |
|---|---|---|
| Grower / extension officer; Evaluator | User | Section 0 intended users; FR6 |
| Application Interface | Application / Interface | FR2, FR5, RAI5 |
| Image Quality & Scope Check | Control | FR4, RAI4 |
| Image Preprocessing | Control | RAI3; consistent model input |
| Image Classification Model Service | AI capability | FR1, NFR1 |
| Model Registry (candidate A, candidate B, version) | Data | FR6, O3, RAI5 |
| Confidence Control | Control | FR3, RAI1 |
| Lab images (PlantVillage tomato) | Data | FR1, NFR2 |
| Field images (PlantDoc tomato, test only) | Data | NFR3, RAI2 |
| Data Pipeline | Control | NFR5 |
| Model Training (two candidates) | AI capability | O2 |
| Evaluation Point | Evaluation | O3, NFR1–NFR4, RAI1, RAI2 |
| Outputs: confident result; uncertain; rejected; comparison | Data / Output | FR2–FR6 |

**Main information flows**

1. *Prediction:* photo → Application Interface → Quality & Scope Check → Preprocessing → Model Service (selected model from Registry) → Confidence Control → confident top-3 result **or** "uncertain".
2. *Rejection:* Quality & Scope Check → "not a tomato leaf / image unusable".
3. *Development:* Lab and field images → Data Pipeline → Training (lab data only) → Evaluation (lab test + field test) → Registry.

---

## Step C4 — Architecture Decision Record (ADR)

| # | Decision | Requirement / Constraint | Alternatives Considered | Selected Option | Trade-off Accepted |
|---|---|---|---|---|---|
| **ADR-1** | Model size class | NFR1 (latency < 500 ms on CPU), NFR4 (≤ 20 MB) | Large CNNs (e.g., ResNet-50, VGG16); vision transformers; **lightweight CNNs** | **Lightweight CNNs** (MobileNetV2, EfficientNetB0) | Possibly a few points lower accuracy than large models, accepted to run offline on phones. |
| **ADR-2** | How to train | NFR2, time and compute constraints (free Colab GPU) | Train from scratch; **transfer learning** from ImageNet weights | **Transfer learning** with fine-tuning | Inherits ImageNet biases and needs 224×224 input, but trains in hours instead of days with far less data. |
| **ADR-3** | Compare two candidates instead of choosing one now | O3, FR6, gap statement | Commit to one model; compare many models; **compare two models in a registry** | **Two candidates in a Model Registry**, selected by the rule in the evaluation criteria | Doubles training and evaluation work, but provides evidence for the final choice. |
| **ADR-4** | Keep field data for testing only | NFR3, RAI2 | Mix PlantDoc into training; **hold PlantDoc out as an independent field test** | **Field data held out** | The model learns nothing from field images, so field accuracy may be lower, but the measurement stays honest. |
| **ADR-5** | Explicit confidence threshold | FR3, RAI1 | Always show top-1; show top-3 only; **threshold with "uncertain" output** | **Confidence Control with threshold** | Some correct predictions are hidden as "uncertain" (lower coverage), accepted to reduce confident wrong answers. |
| **ADR-6** | Separate scope check before classification | FR4, RAI4 | Rely on classifier confidence only; **separate quality & scope check** | **Separate check component** | Extra processing and possible false rejections of messy field photos. |
| **ADR-7** | V1 crop scope | Section 0 constraints (data availability, one semester) | Multi-crop (all 38 PlantVillage classes); rock melon; **tomato only** | **Tomato, 10 classes** | Narrower usefulness in V1; other crops deferred until labelled data is available. |

---

| Objective ID | Requirement Type | Evaluation Criterion | Architecture Element | Later Evidence |
|---|---|---|---|---|
| **O2** | Functional (FR1) + Non-functional (NFR2) | Lab classification quality — macro-F1 ≥ 0.95, accuracy ≥ 95% | Lab images → Data Pipeline → Model Training → Model Service | Lab test report (classification report, confusion matrix) for each model |
| **O3** | Non-functional (NFR3) + Responsible AI (RAI2) | Field robustness — field accuracy ≥ 50%; per-class gaps reported | Field images → Data Pipeline → Evaluation Point | Field test report for each model; lab-vs-field table |
| **O1** | Functional (FR3) + Responsible AI (RAI1) | Confidence safety — confident accuracy ≥ 85%; confident-wrong ≤ 10% | Confidence Control | Selective-accuracy curve and chosen threshold |
| **O1** | Functional (FR4) + Responsible AI (RAI4) | Out-of-scope rejection — ≥ 90% rejected; ≤ 10% wrongly rejected | Image Quality & Scope Check | Out-of-scope test results (≥ 50 photos) |
| **O3** | Non-functional (NFR1, NFR4) | Speed p90 < 500 ms; model size ≤ 20 MB | Model Service; Model Registry | Speed log on CPU; exported model file sizes |
| **O2** | Non-functional (NFR5) + Responsible AI (RAI3) | Reproducible data; 0 prepared images with EXIF | Data Pipeline; Image Preprocessing | Week 3 lineage manifest, checksum rerun, EXIF check |

---

## Final Review Checklist

| Question | Answer |
|---|---|
| Does each major component support a requirement or evaluation need? | **Yes** — every component in the C3 table lists its justifying requirement. |
| Is any important data source, safety control or evaluation point missing? | Lab data, field data, scope check, confidence control and evaluation point are present. A possible gap is an **out-of-scope image set** for RAI4, which will be assembled in a later topic. |
| Have I added any technology or component that is not yet justified? | **No** — no cloud server, user accounts, database or treatment-advice library, because no requirement needs them in V1. |
| Is there a simpler architecture that could still satisfy the requirements? | Removing the scope check or confidence control would fail FR3, FR4, RAI1 and RAI4; removing the registry would fail FR6 and O3. The current V1 is the simplest design found that meets all requirements. |

---

## Reflection

**Which architecture decision involved the most important trade-off? Which requirement drove it, and what trade-off did I accept?**

**ADR-4, keeping PlantDoc field photos out of training**, involved the most important trade-off. It was driven by **NFR3 (field robustness)** because if field photos were used in training, the field test score would no longer show how the model behaves on photos it has never seen, and I could not compare it fairly with the 15–40% in published work. The trade-off I accepted is that the model only learns from clean lab photos, so its field accuracy may be lower than it could be. If field accuracy fails the 50% threshold, my next step will be data augmentation that makes lab photos look like farm photos (backgrounds, lighting, blur) instead of mixing field photos into training.