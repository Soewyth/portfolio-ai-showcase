# AI Roadmap 2025–2029

## 2025 — ML Foundations

### Titanic — Classification

**Status:** Completed  
**Objective:** Build a reproducible classification pipeline from baseline to improved model.  
**Stack:** Pandas, Scikit-Learn  
**Deliverables:** Pipeline, metrics (Precision / Recall / F1), model comparison.

### House Prices — Regression

**Status:** Completed  
**Objective:** Build a regression project with error analysis and integrated ML industrialization.  
**Stack:** Pandas, Scikit-Learn, MLflow, GitHub Actions, Docker, FastAPI  
**Deliverables:** Metrics (MAE / RMSE), error analysis, experiment tracking, CI, API endpoints (`/predict`, `/health`), and reproducible artifacts.

---

## 2026 — Deep Learning & Industrial Vision

### CNN MNIST — Deep Learning Vision

**Status:** Completed  
**Objective:** Learn CNN fundamentals and master stable training.  
**Stack:** PyTorch, torchvision
**Deliverables:** Notebook, training curves, short report on overfitting and augmentation.

### CNN CIFAR-10 — Advanced Vision

**Status:** Completed
**Objective:** Increase complexity with real-image classification using transfer learning and fine-tuning strategies.
**Stack:** PyTorch, torchvision, ResNet18
**Deliverables:** 3 comparative runs (41% → 95.5% accuracy), fine-tuning strategy analysis, dynamic comparison report, training curves, overfitting detection and analysis.

## 2026-2027 — Industrial Vision & Edge AI

### Smart Inspection Edge Platform — Industrial Vision & Edge AI

**Status:** Planned
**Positioning** : First step toward embodied AI, focused on the perception and real-time deployment layer of an industrial intelligent system.

#### Phase 1 — Software Platform (Sept 2026 → Feb 2027)

**Objective:** Build a production-ready anomaly detection application for industrial components.  
**Dataset:** MVTec AD or equivalent industrial anomaly detection dataset.  
**Stack:** PyTorch, FastAPI, Streamlit, Docker, GitHub Actions  
**Deliverables:** Demo-ready application, API endpoints (`/predict`, `/health`, `/metrics`), Streamlit dashboard, KPI monitoring (Precision / Recall / F1 / FPS), automatic PDF report generation, results export, CI pipeline.

#### Phase 2 — Edge AI Deployment (Feb 2027 → May 2027)

**Objective:** Optimize and deploy the inspection model on embedded hardware for real-time inference.  
**Stack:** ONNX, ONNX Runtime / TensorRT, Jetson Orin Nano or equivalent edge device  
**Deliverables:** ONNX export, FP16 / INT8 quantization, FPS and latency benchmark, CPU vs GPU vs optimized inference comparison table, real-time webcam demo.

---

## 2027 — Vision-Language & Generative AI

### Semantic Search Engine — CLIP (Image ↔ Text)

**Status:** Planned
**Objective:** Build a semantic image-text retrieval system.
**Stack:** Transformers, Embeddings, Chroma / Qdrant
**Deliverables:** Interactive demo, Recall@K evaluation, cosine similarity benchmark, VLM scene analysis.

---

## 2028 — Master Year 1 & Capstone Preparation

**Status:** Planned  
**Objective:** Deepen computer vision, perception, and vision-language while preparing the final robotics/perception capstone.  
**Deliverables:** Academic projects, research notes, technical reports, architecture draft, and capstone topic definition.

## 2029 — Robotics Capstone

### Collaborative Robot

**Status:** Planned  
**Objective:** Build a robotics-oriented assistant combining perception, multimodal AI, and edge inference in real time.  
**Stack:** PyTorch, ONNX, ROS 2 (or equivalent), CLIP / VLM, FastAPI, Docker Compose, Jetson
