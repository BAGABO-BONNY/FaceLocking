#  FaceLocking: Advanced Face Recognition & Tracking System

> **A reproduction project based on Gabriel Baziramwabo's work**  
> Implements ArcFace ONNX embeddings with 5-point facial alignment for robust identity recognition and real-time action detection.

---

## 📋 Table of Contents
- [Initial Setup](#-initial-setup)
- [Core Face Recognition Pipeline](#-core-face-recognition-pipeline)
- [Face Locking Extension](#-face-locking-extension)
- [Technical Specifications](#-technical-specifications)

---

## 🚀 Initial Setup

**Step 1:** Install dependencies
```bash
pip install -r requirements.txt
```

**Step 2:** Obtain the ArcFace model  
Download `w600k_r50.onnx` from InsightFace buffalo_l collection and place it at:  
`models/embedder_arcface.onnx`

**Step 3:** Initialize project structure
```bash
python src/init_project.py
```

---

## 🔍 Core Face Recognition Pipeline

### Validation Workflow

Execute these scripts sequentially to validate each component:

| Order | Script | Purpose |
|-------|--------|---------|
| 1 | `python src/camera.py` | Camera feed validation |
| 2 | `python src/detect.py` | Face detection testing |
| 3 | `python src/landmarks.py` | Landmark detection check |
| 4 | `python src/haar_5pt.py` | Haar cascade + 5-point alignment |
| 5 | `python src/align.py` | Face alignment verification |
| 6 | `python src/embed.py` | Embedding generation test |

### 📸 Identity Enrollment

```bash
python src/enroll.py
```

**Requirements:** Enroll at least 10 identities  
**Output:**
- Aligned face crops → `data/enroll/<name>/`
- Embeddings database → `data/db/face_db.pkl`

### 📊 Threshold Calibration

```bash
python src/evaluate.py
```

Generates a distribution plot to help you determine the optimal recognition threshold. Update the `THRESHOLD` variable in `recognize.py` based on results.

### 🎯 Live Recognition Mode

```bash
python src/recognize.py
```

Performs real-time face recognition with proper rejection of unknown individuals.

---

## 🔒 Face Locking Extension

### Overview

This advanced module extends basic recognition with **persistent face tracking** and **behavioral action detection**.

### Execution Steps

1. Complete identity enrollment (see above)
2. Launch the face locking system:
   ```bash
   python src/face_locking.py
   ```
3. Provide the target identity name when prompted
4. System behavior:
   - Continuously scans for the target person
   - Upon high-confidence match → **locks onto face** (green bounding box)
   - Maintains stable tracking while detecting actions
   - Logs all events to `data/<name>_history_*.txt`

### 🎯 Locking Mechanism

| State | Behavior |
|-------|----------|
| **Searching** | Standard recognition mode across all detected faces |
| **Locked** | Focuses exclusively on target face region |
| **Tolerance** | Maintains lock through brief occlusions (up to 20 frames) |
| **Release** | Returns to search mode if target lost beyond tolerance |

### 🎬 Detected Actions

The system monitors three behavioral patterns:

| Action | Detection Method | Threshold |
|--------|------------------|-----------|
| **Lateral Movement** | Nose x-coordinate displacement | >30 pixels |
| **Blink** | Eye Aspect Ratio (EAR) from eye landmarks | <0.25 |
| **Smile/Laugh** | Mouth width ÷ inter-eye distance ratio | >1.8 |

### 📝 Activity Logs

All detected actions are timestamped and saved to:  
`data/<name>_history_YYYYMMDDHHMMSS.txt`

---

## ⚙️ Technical Specifications

### Alignment Strategy
- **Method:** 5-point similarity transform
- **Advantage:** Superior geometric preservation compared to affine transforms

### Embedding Processing
- **Normalization:** L2-normalized feature vectors
- **Identity representation:** Mean embedding across all enrolled samples

### Recognition Parameters
- **Threshold:** 0.62 (calibrated from evaluation data)
- **Genuine match mean:** ~0.92
- **Impostor match mean:** ~0.65
- **Unknown rejection:** Enabled

---

**Built with precision. Secured with intelligence.** 🔐