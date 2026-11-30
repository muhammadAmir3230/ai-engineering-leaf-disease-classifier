# LeafCam — Lightweight Deep Learning for Tomato Leaf Disease Classification

**AI Engineering semester project (SAIA 3113)** · Muhammad Amir Redzuan bin Supri (A24AI0112, Section 3) · Faculty of Artificial Intelligence, UTM

LeafCam lets a farmer photograph a tomato leaf and get a quick first opinion: healthy, or one of 9 common diseases. It compares two lightweight models, **MobileNetV2** and **EfficientNetB0**, on lab accuracy, **real field accuracy**, model size and speed, and it says "uncertain" instead of giving a confident wrong answer.

> Status: **Week 1 — project scoping.** Full scope: [`docs/week1_project_scope.md`](docs/week1_project_scope.md)

## Problem Statement

Small tomato farmers often identify diseases by eye or by searching the internet, and many diseases look alike at an early stage, so wrong guesses lead to wrong treatment or late action. Deep learning can recognise leaf diseases very accurately on clean lab photos, but accuracy drops sharply on real farm photos, and existing apps do not tell farmers how reliable their answers are.

## Evidence of the Problem

- Up to **40%** of global crop production is lost to plant pests and diseases each year ([FAO & IPPC, 2021](https://doi.org/10.4060/cb4769en)).
- A CNN reached **99.35%** on lab images but only **31.4%** on images from other conditions ([Mohanty et al., 2016](https://doi.org/10.3389/fpls.2016.01419)).
- Lab-trained models scored only **15–40%** on real field photos ([Singh et al., 2020](https://arxiv.org/abs/1911.10317)).
- Of 17 plant-disease apps reviewed, none reported accuracy and 35% needed constant internet ([Siddiqua et al., 2022](https://arxiv.org/abs/2208.02446)).

## Related Work

| Approach | Limitation |
|---|---|
| [Mohanty et al. (2016)](https://doi.org/10.3389/fpls.2016.01419) — large CNNs on PlantVillage | Not built for phones; accuracy drops on other photos |
| [Ahmed et al. (2022)](https://arxiv.org/abs/2109.02394) — lightweight tomato classifier | Lab images only |
| [PlantDoc (Singh et al., 2020)](https://arxiv.org/abs/1911.10317) — field image dataset | Small; no lightweight-model comparison |
| Mobile apps, e.g. Plantix | Accuracy not reported; often need internet |

## Engineering Gap

1. Field accuracy of lightweight models is rarely measured.
2. MobileNetV2 and EfficientNetB0 are rarely compared fairly with size and speed included.
3. Apps rarely show confidence or say when they are unsure.

## Objectives

1. Train MobileNetV2 and EfficientNetB0 with transfer learning for 10 tomato classes.
2. Evaluate and compare them on lab and field images (accuracy, macro-F1, size, speed).
3. Build a prototype app that shows top predictions with confidence and an "uncertain" warning.

## Target Users

- **Primary:** small tomato farmers
- **Secondary:** agricultural extension officers
- **Other:** students and researchers

## Proposed Data Sources

| Source | Use |
|---|---|
| [PlantVillage](https://github.com/spMohanty/PlantVillage-Dataset) — lab photos, 10 tomato classes | Training, validation, lab test |
| [PlantDoc](https://github.com/pratikkayal/PlantDoc-Dataset) — real field photos, CC BY 4.0 | Field test only |

## Repository Structure

```
├── README.md
├── docs/          # weekly documents (scope, requirements, diagrams)
├── data/          # dataset records and prepared samples
├── src/           # source code
├── notebooks/     # Colab / Jupyter notebooks
├── evaluation/    # test results and metrics
└── prompts/       # reserved for later use
```

## Weekly Progress

| Week | Topic | Progress | Deliverables |
|---|---|---|---|
| 1 | Introduction to AI Engineering | Defined project scope, set up repository and folder structure, added group observation sheet and system map | `docs/week1_project_scope.md`, `docs/week1_observation_sheet.md`, `docs/week1_system_map.png`, README |
| 2 | — | — | — |
| 3 | — | — | — |
| 4 | — | — | — |