# VisionLab AI Ecosystem — Product Requirements Document (PRD)

## Project Overview

VisionLab adalah ecosystem computer vision dan deep learning yang dibangun menggunakan:

- C# (.NET)
- OpenCV
- Python AI Stack
- YOLO Deep Learning
- ONNX Deployment
- Realtime Webcam Processing

Tujuan utama project ini:

> Membangun ecosystem AI vision sendiri dari nol hingga deployment realtime.

---

# Vision Utama Project

Membangun aplikasi computer vision realtime yang mampu:

- membaca webcam realtime
- melakukan object detection
- melakukan custom AI training
- menjalankan model AI sendiri
- mengintegrasikan AI Python ke aplikasi desktop C#

Target akhirnya:

```txt
kamera → AI → realtime intelligence
```

---

# Arsitektur Ecosystem

## 1. VisionLab (C# Desktop App)

Frontend dan realtime desktop application.

### Teknologi

- C#
- WinForms
- .NET 8
- OpenCvSharp

### Fungsi

- webcam display
- realtime AI visualization
- UI desktop
- deployment model AI
- inference realtime

---

## 2. AI-LAB (Deep Learning Environment)

Environment training AI.

### Teknologi

- Python
- Jupyter Notebook
- PyTorch
- YOLOv8
- OpenCV Python

### Fungsi

- dataset processing
- model training
- experimentation
- export model
- testing AI

---

# Current Project Structure

## VisionLab (C#)

```txt
VisionLab/
├── AI/
├── Assets/
├── Camera/
├── Models/
├── Services/
├── UI/
├── Utils/
├── Form1.cs
├── Program.cs
└── VisionLab.sln
```

---

## AI-LAB

```txt
AI-LAB/
├── datasets/
│   ├── augmented/
│   ├── custom/
│   ├── faces/
│   ├── objects/
│   ├── processed/
│   └── raw/
│
├── exports/
├── models/
├── notebooks/
├── tests/
└── training/
```

---

# Development Phases

# PHASE 1 — FOUNDATION & ENVIRONMENT SETUP

## Status

✅ COMPLETED

---

## Objective

Membangun pondasi ecosystem AI vision.

---

## Yang Sudah Berhasil

### Environment

- Install Visual Studio Community
- Install .NET Desktop Development
- Setup WinForms project
- Setup Python environment
- Setup Jupyter Notebook
- Setup NVIDIA GPU environment

---

### C# VisionLab

Berhasil:

- membuat aplikasi WinForms
- menjalankan aplikasi desktop
- menampilkan webcam realtime
- memperbaiki webcam mirror
- mempercepat webcam startup
- realtime PictureBox streaming

---

### OpenCV Integration

Berhasil:

- install OpenCvSharp
- setup OpenCV di C#
- realtime camera stream
- image frame rendering

---

### Haarcascade Face Detection

Berhasil:

- download Haarcascade model
- load XML classifier
- realtime face detection
- bounding box wajah

---

### Face Dataset Capture

Berhasil:

- capture wajah
- save image otomatis
- storage dataset wajah

---

### AI-LAB Setup

Berhasil:

- install Python
- install OpenCV Python
- install NumPy
- install Matplotlib
- install Ultralytics YOLO
- test Jupyter notebook

---

### YOLO Pretrained Detection

Berhasil:

- load YOLOv8 model
- realtime webcam detection
- detect object bawaan:
  - person
  - cell phone
  - cup
  - bottle
  - dll

---

## Hasil Akhir Phase 1

VisionLab berhasil menjadi:

```txt
Realtime AI Vision System
```

Dengan kemampuan:

- webcam realtime
- face detection
- YOLO object detection
- AI inference realtime

---

# PHASE 2 — CUSTOM AI TRAINING

## Status

🟡 IN PROGRESS

---

## Objective

Membangun model AI custom sendiri.

---

## Target Utama Phase 2

Membuat:

```txt
Custom Hand Gesture Detection Model
```

Menggunakan:

- YOLOv8
- custom dataset
- custom training
- realtime inference

---

## Gesture Classes

Target class:

```txt
thumbs_up
peace
stop_hand
```

---

# Yang Sudah Berhasil di Phase 2

## Research & Architecture

Sudah ditentukan:

- ecosystem AI dipisah menjadi 2 dunia
  - VisionLab (deployment)
  - AI-LAB (training)

---

## Training Strategy

Sudah diputuskan:

- menggunakan YOLOv8
- menggunakan transfer learning
- menggunakan custom object detection

---

## Dataset Strategy

Sudah diputuskan:

- menggunakan dataset publik Roboflow
- format YOLOv8
- hand gesture dataset

---

# Yang Belum Selesai di Phase 2

## 1. Download Dataset

Status:

🟡 BELUM FINAL

Task:

- fork dataset Roboflow
- download YOLOv8 dataset
- extract dataset

---

## 2. Dataset Placement

Status:

🟡 BELUM FINAL

### Target Structure

```txt
AI-LAB/
└── datasets/
     └── gestures/
          ├── train/
          ├── valid/
          ├── test/
          └── data.yaml
```

---

## 3. YOLO Training

Status:

🔴 NOT STARTED

### Target

- train custom gesture model
- generate best.pt

---

## 4. Realtime Custom Detection

Status:

🔴 NOT STARTED

### Target

- webcam realtime
- detect custom gesture
- confidence score

---

## 5. Model Export

Status:

🔴 NOT STARTED

### Target

- export ONNX
- deployment-ready model

---

# Phase 2 Deliverables

Target output:

```txt
AI-LAB/models/
└── best.pt
```

Dan:

```txt
best.onnx
```

---

# PHASE 3 — VISIONLAB AI INTEGRATION

## Status

⚪ NOT STARTED

---

## Objective

Mengintegrasikan custom AI model ke aplikasi C#.

---

## Goals

### Realtime AI Detection di C#

VisionLab mampu:

- load ONNX model
- realtime webcam inference
- detect custom gesture
- render bounding box
- tampilkan confidence score

---

## Teknologi

- ONNX Runtime
- OpenCvSharp
- C# AI inference

---

## Deliverables

```txt
VisionLab AI Runtime
```

Dengan:

- custom gesture detection
- realtime AI
- desktop deployment

---

# PHASE 4 — ADVANCED AI SYSTEM

## Status

⚪ FUTURE

---

## Future Features

### Face Recognition

Target:

- identifikasi wajah
- save identity
- realtime recognition

---

### Multi Object Tracking

Target:

- tracking object realtime
- object persistence

---

### Smart Surveillance

Target:

- suspicious activity detection
- phone usage detection
- gesture monitoring

---

### AI Automation

Target:

Gesture menjadi control system:

```txt
👍 = volume up
✌️ = next
✋ = stop
```

---

### AI Dashboard

Target:

- analytics
- logs
- camera monitoring
- AI status panel

---

# Technical Stack

## Desktop

- C#
- WinForms
- .NET 8
- OpenCvSharp

---

## AI Stack

- Python
- PyTorch
- YOLOv8
- OpenCV
- Jupyter Notebook

---

## Deployment

- ONNX
- ONNX Runtime

---

# Current Progress Summary

## Project State

```txt
Foundation AI Vision System = COMPLETE
```

```txt
Custom AI Training = IN PROGRESS
```

---

# Current Capability

VisionLab saat ini sudah mampu:

✅ webcam realtime

✅ OpenCV integration

✅ realtime face detection

✅ YOLO pretrained detection

✅ realtime AI inference

✅ Python AI environment

✅ GPU-ready AI training environment

---

# Current Missing Features

Belum tersedia:

❌ custom trained AI model

❌ ONNX deployment

❌ custom gesture detection

❌ C# AI inference runtime

❌ realtime custom AI integration

---

# Final Target Vision

Target akhir ecosystem:

```txt
Custom AI ecosystem built from scratch
```

Dengan flow:

```txt
Dataset
↓
Training
↓
Model
↓
ONNX Export
↓
VisionLab Deployment
↓
Realtime AI System
```

---

# Final Goal

VisionLab menjadi:

```txt
Realtime Desktop AI Vision Platform
```

Yang mampu:

- melihat webcam realtime
- menjalankan AI sendiri
- detect object custom
- realtime inference
- scalable untuk future AI system

---

# Immediate Next Action

## PRIORITY

Selesaikan:

```txt
PHASE 2 — CUSTOM AI TRAINING
```

Dengan langkah:

1. Download dataset
2. Extract dataset
3. Training YOLO
4. Test realtime
5. Export ONNX

---

# Estimated Milestone

## Milestone 1

```txt
YOLO realtime pretrained detection
```

✅ COMPLETE

---

## Milestone 2

```txt
Custom gesture AI model
```

🟡 IN PROGRESS

---

## Milestone 3

```txt
Realtime custom AI in C#
```

⚪ FUTURE

---

# Project Identity

Nama ecosystem:

```txt
VisionLab AI Ecosystem
```

Core philosophy:

```txt
Build the brain.
Not only use the brain.
```
