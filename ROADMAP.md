# AI Roadmap 2025–2029

## 2025 — ML Foundations

### Titanic — Classification

- **Status:** Completed
- **Objective:** Build a reproducible classification pipeline from baseline to improved model.
- **Stack:** Pandas, Scikit-Learn
- **Deliverables:** Pipeline, metrics (Precision / Recall / F1), model comparison.

### House Prices — Regression

- **Status:** Completed
- **Objective:** Build a regression project with error analysis and integrated ML industrialization.
- **Stack:** Pandas, Scikit-Learn, MLflow, GitHub Actions, Docker, FastAPI
- **Deliverables:** Metrics (MAE / RMSE), error analysis, experiment tracking, CI, API endpoints (`/predict`, `/health`), and reproducible artifacts.

---

## 2026 — Deep Learning & Industrial Vision

### CNN MNIST — Deep Learning Vision

- **Status:** Completed
- **Objective:** Learn CNN fundamentals and master stable training.
- **Stack:** PyTorch, torchvision
- **Deliverables:** Notebook, training curves, short report on overfitting and augmentation.

### CNN CIFAR-10 — Advanced Vision

- **Status:** Completed
- **Objective:** Increase complexity with real-image classification using transfer learning and fine-tuning strategies.
- **Stack:** PyTorch, torchvision, ResNet18
- **Deliverables:** 3 comparative runs (41% → 95.5% accuracy), fine-tuning strategy analysis, dynamic comparison report, training curves, overfitting detection and analysis.

## 2026: Industrial Vision & Edge AI

### Smart Inspection Edge Platform: Industrial Vision & Edge AI

- **Status:** Phase 1 completed (December 2026), Phase 2 on hold
- **Repository:** [smart-inspection-edge-platform](https://github.com/dhesdin/smart-inspection-edge-platform)
- **Positioning:** First step toward embodied AI, focused on the perception and real-time deployment layer of an industrial intelligent system.

#### Phase 1: Software Platform (completed, December 2026)

- **Objective:** Build an anomaly detection application for industrial components.
- **Dataset:** MVTec AD
- **Stack:** PyTorch, FastAPI, Streamlit, Docker Compose, GitHub Actions
- **Deliverables:** PaDiM and STFPM re-implemented from scratch, pre-registered P95 decision threshold, API endpoints (`/health`, `/models`, `/predict`, `/metrics`), Streamlit dashboard, PDF session report, Docker Compose (2 services), CI pipeline (ruff + pytest, 229 tests).
- **Results on `cable`:** STFPM F1 0.795 (Precision 0.969, Recall 0.674), image AUROC 0.936; PaDiM F1 0.658.
- **Results on `bottle`:** image AUROC 1.000 for STFPM, 0.994 for PaDiM.
- **GPU throughput (RTX 3070 Ti, batch 1):** PaDiM ~582 FPS, STFPM ~456 FPS.

#### Phase 2: Edge AI Deployment (on hold)

- **Objective:** Optimize and deploy the inspection model on embedded hardware for real-time inference.
- **Stack:** ONNX, TensorRT (C++), Jetson

---

## Next: Mobile Robotics

### Autonomous Mobile Robot

- **Status:** In preparation
- **Objective:** Build an autonomous mobile robot, in simulation first, covering mapping and navigation.
- **Stack:** ROS2

---

## 2027 — 3D Vision & Geometric Perception

### 3D Vision — Fundamentals

- **Status:** Planned
- **Objective:** Close the portfolio's 3D perception gap before the robotics capstone — camera geometry, stereo vision, point clouds, first SLAM contact.
- **Stack:** Python, OpenCV, Open3D, NumPy, Matplotlib
- **Deliverables:** Camera calibration pipeline, stereo depth reconstruction, point cloud processing (ICP), visual odometry synthesis project, published on GitHub.

---

## 2028: Engineering Degree & Capstone Preparation

- **Status:** Planned
- **Context:** Engineering degree through an apprenticeship (target: Sept 2027 to Sept 2030), focused on perception and robotics.
- **Objective:** Deepen computer vision, perception, and 3D/spatial perception while preparing the final robotics/perception capstone.
- **Deliverables:** Academic projects, research notes, technical reports, architecture draft, and capstone topic definition.

## 2029 — Robotics Capstone

### Collaborative Robot Perception Platform

- **Status:** Planned
- **Objective:** Build a robotics-oriented assistant combining perception, multimodal AI, and edge inference in real time.
- **Stack:** PyTorch, ONNX, ROS2 (incl. one critical node in C++), Computer Vision, Multimodal AI, FastAPI, Docker Compose, Jetson
