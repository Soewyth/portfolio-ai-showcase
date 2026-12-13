# AI Portfolio Showcase

Trained as an Automation Engineer (BTS in Electrical Engineering, 2020), with more than 5 years of experience in the industrial field, especially in robotics and supervision. I worked on projects with international teams, and decided to transition into AI, with the **following goal:** become a Perception Engineer specialized in embedded, real-time perception for robotic systems (Edge AI, CV, ROS2).
A structured portfolio of projects in machine learning, deep learning, computer vision, MLOps, industrial vision, edge AI, and applied perception systems.

## Purpose

This portfolio documents a structured progression from ML foundations to production-ready AI systems, with a focus on computer vision, industrial inspection, embedded perception, and real-time inference.

The long-term goal is to build a coherent technical path toward a career as a Perception Engineer in industrial, robotic, or autonomous systems.

## Roadmap Overview

- **2025 — ML Foundations**
- **2026 — Deep Learning & Computer Vision**
- **2026: Industrial Vision** (Smart Inspection, Phase 1 completed)
- **Next: Autonomous Mobile Robot** (in preparation)
- **2027 — 3D Vision & Geometric Perception**
- **2028: Engineering Degree & Capstone Preparation**
- **2029 — Robotics Capstone**

## Projects

| Year      | Project                                                      | Status    | Stack                                                                       | Main Goal                                                                                                                | Repository                                                           |
| --------- | ------------------------------------------------------------ | --------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| 2025      | Titanic — Classification                                     | Completed | Pandas, Scikit-Learn                                                        | Build a reproducible classification pipeline from baseline to improved model                                             | [Repository](https://github.com/dhesdin/titanic-ml-foundations)      |
| 2025      | House Prices — Regression                                    | Completed | Pandas, Scikit-Learn, MLflow, GitHub Actions, Docker, FastAPI               | Build a regression pipeline with error analysis, MLOps tracking (MLflow), CI/CD, and API deployment (FastAPI, Docker)    | [Repository](https://github.com/dhesdin/house-prices-ml-foundations) |
| 2026      | CNN MNIST — Deep Learning Vision                             | Completed | PyTorch, Computer Vision                                                    | Learn CNN fundamentals and stable training practices                                                                     | [Repository](https://github.com/dhesdin/cnn_mnist)                   |
| 2026      | CNN CIFAR-10 — Advanced Vision                               | Completed | PyTorch, Transfer Learning, ResNet18                                        | Work on real-image classification, transfer learning, and performance improvement                                        | [Repository](https://github.com/dhesdin/cnn-cifar-10)                |
| 2026      | Smart Inspection Edge Platform: Industrial Vision & Edge AI  | Phase 1 completed (Dec 2026), Phase 2 on hold | PyTorch, FastAPI, Streamlit, Docker Compose, GitHub Actions                 | Re-implement PaDiM and STFPM from scratch on MVTec AD and serve them through an API and a dashboard                      | [Repository](https://github.com/dhesdin/smart-inspection-edge-platform) |
| Next      | Autonomous Mobile Robot                                      | In preparation | ROS2                                                                        | Build an autonomous mobile robot, simulation first, covering mapping and navigation                                      | Coming soon                                                          |
| 2027      | 3D Vision — Fundamentals                                     | Planned   | Python, OpenCV, Open3D, ORB-SLAM                                            | Close the portfolio's 3D perception gap before the robotics capstone: camera geometry, stereo vision, point clouds, first SLAM contact | Coming soon                                                          |
| 2028      | Engineering Degree & Capstone Preparation                    | Planned   | Computer Vision, Perception, 3D Vision, Research                            | Deepen perception skills through engineering coursework and prepare the final robotics/perception capstone                  | To be defined                                                        |
| 2029      | Collaborative Robot Perception Platform                      | Planned   | Computer Vision, Multimodal AI, Edge AI, Docker Compose, ROS2 (incl. one critical node in C++) | Build a robotics-oriented perception platform combining vision, multimodal AI, edge inference, and real-time interaction | Coming soon                                                          |

## Current Focus

Phase 1 of [Smart Inspection Edge Platform](https://github.com/dhesdin/smart-inspection-edge-platform) was completed in December 2026. Phase 2 is on hold. The next project, an autonomous mobile robot, is in preparation.

### Smart Inspection, Phase 1: Software Platform (completed, December 2026)

Industrial anomaly detection on MVTec AD, from model implementation to a containerized application:

- PaDiM and STFPM re-implemented from scratch in PyTorch
- pre-registered P95 decision threshold
- FastAPI service: `/health`, `/models`, `/predict`, `/metrics`
- Streamlit dashboard with a PDF session report
- Docker Compose (2 services)
- GitHub Actions CI (ruff + pytest, 229 tests)

Results:

- `cable`: STFPM F1 0.795 (Precision 0.969, Recall 0.674), image AUROC 0.936; PaDiM F1 0.658
- `bottle`: image AUROC 1.000 for STFPM, 0.994 for PaDiM
- GPU throughput (RTX 3070 Ti, batch 1): PaDiM ~582 FPS, STFPM ~456 FPS

### Smart Inspection, Phase 2: Edge AI Deployment (on hold)

Planned scope: ONNX export, TensorRT inference in C++, deployment on Jetson.

### Next Project: Autonomous Mobile Robot (in preparation)

An autonomous mobile robot built with ROS2, in simulation first, covering mapping and navigation.

## Repository Strategy

This repository is a showcase repository.

Its role is to centralize:

- the roadmap
- the list of projects
- links to dedicated repositories
- the overall technical direction of the portfolio

Each major project is maintained in its own dedicated GitHub repository.

## Long-Term Direction

This portfolio is built around a concrete technical and career target:

- **2026**: Industrial computer vision (Smart Inspection, Phase 1)
- **Next**: Autonomous mobile robot (ROS2, simulation first), in preparation
- **Sept 2027 to Sept 2030 (target)**: Engineering degree through an apprenticeship, focused on perception and robotics (vision, mobile robots, ROS2, SLAM)
- **2028**: Advanced perception projects and capstone preparation
- **2029** — Robotics/perception capstone focused on real-time perception, multimodal AI, and embodied AI foundations
- **2030+** — Perception Engineer working on industrial, robotic, or autonomous systems

## Status

This portfolio is under active development.
