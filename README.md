# 🚗 DriveSafe Edge AI - Driver Drowsiness Detection System

<div align="center">

![Edge AI](https://img.shields.io/badge/Edge-AI-00f5a0?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge\&logo=python)
![Flask](https://img.shields.io/badge/Flask-black?style=for-the-badge\&logo=flask)
![OpenCV](https://img.shields.io/badge/OpenCV-red?style=for-the-badge\&logo=opencv)
![Offline](https://img.shields.io/badge/Offline-Ready-green?style=for-the-badge)

**Edge AI-based Driver Monitoring System for Fleet Safety in Low-Connectivity Regions**

</div>

---

## 👨‍🎓 Project Details

* **Name:** Danush G
* **USN:** 1GA22AI010
* **Domain:** Edge AI / Computer Vision
* **Project Theme:** Fleet Monitoring in Low-Connectivity Regions

---

## 📋 Overview

This project presents a **real-time Edge AI-based driver drowsiness detection system** designed specifically for **fleet monitoring in low-connectivity environments**.

Unlike cloud-dependent systems, this solution performs **on-device inference**, enabling reliable operation in remote areas with poor or no internet connectivity.

The system continuously monitors driver behavior using computer vision techniques and detects early signs of fatigue such as:

* Eye closure
* Yawning
* Reduced attentiveness

It provides **instant alerts** to prevent accidents and improve road safety.

---

## 🎯 Problem Statement

* Driver fatigue is a major cause of road accidents
* Fleet vehicles often operate in **low or no network regions**
* Cloud-based monitoring systems fail in such environments

---

## 💡 Proposed Solution

A **lightweight Edge AI system** that:

* Works fully **offline (no cloud APIs)**
* Performs **real-time driver monitoring**
* Detects drowsiness using visual cues
* Provides **instant alerts** to the driver
* Can be deployed in fleet vehicles

---

## ⚙️ Edge AI Constraints (Assignment Requirements)

This system is designed to meet strict Edge AI constraints:

* ✅ **On-device inference only** (no internet dependency)
* ✅ **Low latency (<100ms)** real-time processing
* ✅ **Lightweight processing pipeline**
* ✅ **Power-efficient execution**
* ✅ **Deployable on edge devices (Raspberry Pi / Jetson Nano)**

---

## ✨ Features

### 🚘 Driver Monitoring

* Real-time face detection using MediaPipe Face Mesh
* Eye tracking using Eye Aspect Ratio (EAR)
* Yawn detection using Mouth Aspect Ratio (MAR)
* Blink rate monitoring

### 🚨 Drowsiness Detection

* Continuous eye closure detection
* Fatigue scoring system (0–100 scale)
* Multi-level alerts:

  * 🟢 Normal
  * 🟡 Warning
  * 🔴 Alert

### 📊 Dashboard

* Live video feed with facial landmarks
* Real-time metrics (EAR, MAR, blink count)
* Drowsiness score visualization
* Alert history tracking
* Interactive timeline graph

### 🔊 Alert System

* Audio alert (beep sound)
* Visual alert (screen flash)

---

## 🧠 How It Works

### Eye Aspect Ratio (EAR)

```
EAR = (||p2-p6|| + ||p3-p5||) / (2 * ||p1-p4||)
```

* EAR > 0.25 → Eyes open
* EAR < 0.25 → Eyes closed
* Prolonged closure → Drowsiness detected

---

### Mouth Aspect Ratio (MAR)

```
MAR = (vertical distance) / (horizontal distance)
```

* MAR > 0.6 → Yawning detected

---

### Drowsiness Score

```
score = 0
+ eye closure
+ blink pattern
+ yawning
+ inactivity
```

---

## 🛠️ Technology Stack

### Backend

* Python
* Flask
* OpenCV
* MediaPipe
* NumPy
* SciPy

### Frontend

* HTML5
* CSS3
* JavaScript
* Chart.js

---

## 📦 Installation

```bash
git clone <your-repo-link>
cd <project-folder>
pip install -r requirements.txt
```

---

## 🚀 Usage

```bash
cd backend
python app.py
```

Open browser:

```
http://127.0.0.1:5000
```

---

## 🎬 Demo Flow

1. Start system → Live dashboard appears
2. Normal state → Green indicator
3. Close eyes for 3+ seconds
4. System triggers alert 🚨
5. Score increases and graph updates

---

## 📁 Project Structure

```
backend/
  app.py
  drowsiness_detector.py
  utils/
frontend/
  index.html
  css/
  js/
```

---

## ⚡ Performance

* Real-time processing (~15 FPS)
* Low latency suitable for edge deployment
* Works fully offline
* Efficient computation using optimized pipeline

---

## 🚀 Future Enhancements

* TFLite model integration for true Edge AI
* GPS-based fleet tracking
* Multi-driver monitoring
* Mobile app integration
* Cloud sync when connectivity available

---

## 🏆 Conclusion

This project demonstrates how **Edge AI can be effectively used for fleet safety in low-connectivity regions**. By eliminating dependency on cloud services and optimizing for real-time performance, the system ensures reliability, efficiency, and scalability for real-world deployment.

---

## 🙏 Acknowledgments

* MediaPipe (Google)
* OpenCV Community
* Chart.js

---

<div align="center">

**Developed by Danush G (1GA22AI010)**

⭐ Star this repo if you find it useful!

</div>
