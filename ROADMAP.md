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

## 2026 — Deep Learning & Industrial Vision

### CNN MNIST — Deep Learning Vision
**Status:** In Progress  
**Objective:** Learn CNN fundamentals and master stable training.  
**Key Skills:** Overfitting control, data augmentation, loss / accuracy analysis.  
**Deliverables:** Notebook, training curves, short report on overfitting and augmentation.

### CNN CIFAR-10 — Advanced Vision
**Status:** Planned  
**Objective:** Increase complexity with real-image classification and improve performance.  
**Approach:** Transfer learning (ResNet / VGG), hyperparameter tuning.  
**Deliverables:** Architecture comparison, performance dashboard, results and limitations.

### Smart Inspection System — Industrial Vision
**Status:** Planned  
**Scope:** Anomaly detection on industrial components using MVTec.  
**Architecture:** FastAPI API + Streamlit UI + Docker.  
**Additional Feature:** Automatic PDF report generation with scores, timestamps, and history.  
**Deliverables:** Demo-ready application, KPI monitoring (Precision / Recall / FPS), results export.

---

## 2027 — Vision-Language & Generative AI

### Semantic Search Engine — CLIP (Image ↔ Text)
**Status:** Planned  
**Scope:** Retrieve an image from a text query, and retrieve text-related matches from an image.  
**Tech:** Transformers, embeddings, vector database (Chroma / Qdrant).  
**Additional Feature:** VLM analysis — *"Describe why this part is rejected."*  
**Deliverables:** Interactive demo, Recall@K evaluation, cosine similarity benchmark.

---

## 2028 — Edge AI & Optimization

### Edge AI Benchmark — ONNX & Quantization
**Status:** Planned  
**Objective:** Optimize a model for embedded or real-time inference.  
**Tech:** ONNX export, INT8 / FP16 quantization, latency / FPS profiling.  
**Deliverables:** Latency vs Accuracy table, reproducible scripts, webcam demo.

---

## 2029 — Robotics Capstone

### Collaborative Robot
**Status:** Planned  
**Scope:** Assistant robot for follow, pick-and-place, or simple navigation tasks.  
**Core Direction:** Fusion of perception, multimodal AI, and edge AI in real time.  
**Deliverables:** Demo video, architecture documentation, Docker Compose setup, stability / latency benchmark.
