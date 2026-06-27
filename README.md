# SHIFT App 🩺

[cite_start]**AI-powered Surgical Readiness: Eliminating Errors, Saving Lives** [cite: 2]
Real-time fatigue detection mobile application designed to improve patient safety by monitoring the mental and physical readiness of surgical teams. 
The app addresses the critical issue of doctor exhaustion, which accounts for over 43% of surgical errors.
---

## The Problem

[cite_start]While healthcare is inherently patient-centric, the well-being of doctors is often overlooked[cite: 7]. 
* [cite_start]Doctors frequently work 16-24 hour shifts, sometimes with less than 5 hours of sleep[cite: 19, 20].
* [cite_start]This results in high levels of mental and physical fatigue, leading to reduced focus, delayed reflexes, and decision errors[cite: 10, 14].
* [cite_start]Alarmingly, over 43% of surgical errors are linked to the fatigue and cognitive overload of doctors[cite: 18].
* [cite_start]Fatigue directly causes a 15% increase in post-surgery complications[cite: 22].
* [cite_start]Current methods to track readiness rely on manual, static pen-and-paper checks that completely lack real-time fatigue detection[cite: 11, 12].

## Solution

[cite_start]**SHIFT App** is an AI-Powered real-time fatigue detection mobile application designed specifically for medical professionals[cite: 31, 32]. 

[cite_start]Using a smartphone's front camera, the app analyzes facial cues via MediaPipe to detect a doctor's fatigue levels instantly and predict their optimal working capacity (e.g., whether they are fit for major surgery, minor surgery, consultations, or require rest)[cite: 33, 34].

### How We Detect Fatigue
* [cite_start]**Physical Fatigue:** Detected through indicators like muscular relaxation, yawning, prolonged eye closure, and head-nod dynamics[cite: 35].
* [cite_start]**Mental Fatigue:** Detected by analyzing cognitive overload, reduced facial expressivity, slower gaze responses, and a blank affect[cite: 36].

---

## Key Features

* [cite_start]**Dual Fatigue Detection:** Analyzes both mental and physical fatigue using MediaPipe, LSTM, and ViT architectures[cite: 63, 64].
* [cite_start]**Real-Time Readiness Indicator:** Predicts medical suitability (major surgery, minor surgery, consultation, or rest) based on current cognitive states[cite: 65, 66, 67].
* [cite_start]**Rest Tracking & Insights:** Tracks the time elapsed since the last operation or rest period, visualizing the impact of rest on overall fatigue levels[cite: 68, 69, 70].
* [cite_start]**Historical Data Visualization:** Provides daily, weekly, and monthly fatigue trends with graphical insights[cite: 73, 74].
* [cite_start]**Blockchain Logging:** Ensures immutable, tamper-proof records of fatigue logs using the Aptos blockchain[cite: 71, 72].

---

## Technology Stack

* [cite_start]**AI Model:** Python, TensorFlow, OpenCV, MediaPipe [cite: 77, 78]
* [cite_start]**Datasets Trained On:** YAWDD, DDD, Facial Fatigue, FER2013 [cite: 79, 80]
* [cite_start]**Frontend:** React.js / Flutter, HTML, CSS [cite: 81, 82]
* [cite_start]**Backend:** Flask / FastAPI [cite: 83, 84]
* [cite_start]**Database:** Firebase / MongoDB [cite: 85, 89]
* [cite_start]**Visualization:** Plotly / Chart.js [cite: 86, 87]
* [cite_start]**Blockchain Integration:** Aptos SDK (Python/JS integration) [cite: 88, 90]

---

## AI Model Backend

The core fatigue detection logic for the SHIFT App is powered by a standalone multimodal AI model hosted in a separate repository. The app interfaces with this model to process and classify facial cues in real time.

**[View the Core Model Repository: ViT-LSTM_Multimodal_Fatigue_Detection](https://github.com/vi31di/ViT-LSTM_Multimodal_Fatigue_Detection)**
Brief about model's dual-encoder structure:
* **Physical Fatigue Encoder:** Processes physical inputs through a Transformer Encoder, Multi-Head Self Attention, and an LSTM Temporal Encoder to track historical data.
* **Mental Fatigue Encoder:** Processes mental inputs using a Transformer Encoder and Attention on Static Features.
---

## Future Scope

* [cite_start]**Multimodal Fatigue Analysis:** Integrating additional biometrics such as ECG, EEG, HRV, and body temperature to further improve detection accuracy[cite: 200, 201].
* [cite_start]**Smart Shift Management:** Automating scheduling and shift rotations based dynamically on collected fatigue data[cite: 202, 203]. 

---
