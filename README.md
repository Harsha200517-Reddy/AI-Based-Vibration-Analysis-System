<div align="center">

# 🚨 VibraSense AI
### Autonomous Structural Health Monitoring using Computer Vision + AI

<img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge"/>
<img src="https://img.shields.io/badge/FastAPI-Backend-green?style=for-the-badge"/>
<img src="https://img.shields.io/badge/YOLOv8-ComputerVision-red?style=for-the-badge"/>
<img src="https://img.shields.io/badge/OpenCV-RealTime-orange?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Supabase-CloudDB-3FCF8E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/AI-StructuralMonitoring-purple?style=for-the-badge"/>

### Real-time AI-powered vibration analysis, structural integrity monitoring, and threat detection.

Detect vibration anomalies from webcam, IP cameras, or video streams and convert them into actionable structural intelligence.

</div>

---

# 🌍 Problem Statement

Bridges, towers, buildings, cranes, and infrastructure develop structural issues long before visible failure occurs.

Traditional monitoring systems require:

❌ Expensive sensors  
❌ Physical installation  
❌ Manual inspection  
❌ Specialized hardware  

VibraSense AI replaces this using **Computer Vision + AI + Frequency Analysis**.

Just point a camera at a structure.

The system:

- detects structures
- tracks vibration movement
- computes oscillation frequency
- measures displacement
- estimates structural health
- detects danger conditions
- stores reports automatically

---

# ✨ Features

### 🎥 Multi Source Input

- Webcam feed
- Video upload
- Mobile IP camera
- Real-time stream switching

---

### 🧠 AI Detection Engine

Uses:

- YOLOv8 object detection
- Good Features To Track (GFTT)
- Optical Flow
- FFT frequency analysis
- ECC motion stabilization

for detecting structural behavior.

---

### 📊 Structural Metrics

Real-time monitoring of:

- Frequency (Hz)
- Vibration amplitude
- Joint displacement
- Flow vectors
- Health score
- Threat level
- FFT spectrum

---

### 🚨 Threat Detection

Automatic classification:

🟢 NORMAL  
🟡 WARNING  
🔴 DANGER  

Threats are computed from vibration thresholds.

---

### 📈 Historical Analytics

Includes:

- Timeline charts
- Historical reports
- Export CSV
- Search + filtering

---

### ☁ Cloud Integration

Integrated with Supabase for:

- report storage
- settings
- alerts
- contact management
- snapshot uploads

---

### ⚡ Live Dashboard

Features:

- futuristic HUD
- real-time charts
- vibration spectrum
- live camera feed
- health status
- notifications

---

# 🏗 Architecture

```text

Camera Feed
     ↓
Video Stabilization
(ECC Motion Compensation)
     ↓
YOLOv8 Detection
     ↓
Corner Detection
(GFTT)
     ↓
Optical Flow Tracking
     ↓
RMS Displacement
     ↓
FFT Analysis
     ↓
Health Score
     ↓
Threat Classification
     ↓
Dashboard + Database
