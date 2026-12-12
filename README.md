### DongSeok Shin

Robotics Perception, Edge Computer Vision & Applied AI researcher at Sejong University ([@agtechresearch](https://github.com/agtechresearch)).  
I build onboard perception pipelines for agricultural quadruped robots, edge TensorRT deployment harnesses, custom RL navigation benchmarks, and multi-source RAG backends.

---

### Focus Areas

- **Edge Computer Vision & Sensor Fusion** — Semantic segmentation, monocular pseudo-depth fusion, and end-to-end TensorRT FP16 profiling on Jetson AGX Orin.
- **Robot Control & Reinforcement Learning** — Custom Gymnasium POMDP environments spanning flat, hierarchical, and continuous velocity control.
- **Applied LLM & RAG Systems** — Multi-source retrieval (Google Drive, Slack, Web), intent routing, FastAPI + Qdrant backends, and automated incremental indexing.

---

### Selected Projects

| Project | Domain | Highlights |
|---|---|---|
| [**PDSG**](https://github.com/elasmobranches/PDSG) | Edge CV · Sensor Fusion | Monocular pseudo-depth fusion for greenhouse segmentation (**+1.06 to +5.88 pp** Pillar IoU across 12 models; **+3.96 to +12.99 pp** cross-camera on ZED 2i) & TensorRT 10.7 FP16 profiling on Jetson AGX Orin (*Information Processing in Agriculture*, 2026) |
| [**LabRAG**](https://github.com/elasmobranches/LabRAG) | LLM · RAG Backend | Multi-source RAG backend (Google Drive, Slack, Web) with 5-way intent routing, hybrid live Drive file location, OpenAI-compatible FastAPI, and 232 offline unit tests |
| [**greenhouse-rl-nav**](https://github.com/elasmobranches/greenhouse-rl-nav) | RL · Robotics | Custom Gymnasium POMDP environments progressing from `MaskablePPO` (96%) → Hierarchical `DQN` (**100%**) → Continuous 2D `SAC` (96.7%) |
| [**pest-zeroshot-clip**](https://github.com/elasmobranches/pest-zeroshot-clip) | VLM · Classification | Life-stage prompt CLIP `ViT-B/32` zero-shot (56.95%; 90–96% on distinct pests) vs. 4 fine-tuned CNN/ViT baselines (`EfficientViT-B0` 74.05%) across 15 pest classes |

---

### Tech Stack

**Core**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Vision & Edge Deployment**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![MMSegmentation](https://img.shields.io/badge/MMSegmentation-007ACC?style=flat-square)
![timm](https://img.shields.io/badge/timm-4B5563?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT%20FP16-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Jetson AGX Orin](https://img.shields.io/badge/Jetson%20AGX%20Orin-76B900?style=flat-square&logo=nvidia&logoColor=white)

**RL & Robotics**  
![Gymnasium](https://img.shields.io/badge/Gymnasium-008080?style=flat-square)
![Stable-Baselines3](https://img.shields.io/badge/Stable--Baselines3-EA580C?style=flat-square)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)

**LLM & Backend**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![vLLM](https://img.shields.io/badge/vLLM-1F2937?style=flat-square)

---

### Contact

[![Email](https://img.shields.io/badge/Email-shinds%40sju.ac.kr-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:shinds@sju.ac.kr)
[![Lab](https://img.shields.io/badge/Lab-@agtechresearch-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/agtechresearch)
[![Kaggle](https://img.shields.io/badge/Kaggle-elasmobranch-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/elasmobranch)
