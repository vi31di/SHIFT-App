# SHIFT App 🩺

**AI-powered Surgical Readiness: Eliminating Errors, Saving Lives**

Real-time fatigue detection mobile application designed to improve patient safety by monitoring the mental and physical readiness of surgical teams. 
The app addresses the critical issue of doctor exhaustion, which accounts for over 43% of surgical errors.

---

## The Problem

While healthcare is inherently patient-centric, the well-being of doctors is often overlooked. 
* Doctors frequently work 16-24 hour shifts, sometimes with less than 5 hours of sleep.
* This results in high levels of mental and physical fatigue, leading to reduced focus, delayed reflexes, and decision errors.
* Alarmingly, over 43% of surgical errors are linked to the fatigue and cognitive overload of doctors.
* Fatigue directly causes a 15% increase in post-surgery complications.
* Current methods to track readiness rely on manual, static pen-and-paper checks that completely lack real-time fatigue detection.

## The Solution

**SHIFT App** is an AI-Powered real-time fatigue detection mobile application designed specifically for medical professionals. 

Using a smartphone's front camera, the app analyzes facial cues via MediaPipe to detect a doctor's fatigue levels instantly and predict their optimal working capacity (e.g., whether they are fit for major surgery, minor surgery, consultations, or require rest).

### How We Detect Fatigue
* **Physical Fatigue:** Detected through indicators like muscular relaxation, yawning, prolonged eye closure, and head-nod dynamics.
* **Mental Fatigue:** Detected by analyzing cognitive overload, reduced facial expressivity, slower gaze responses, and a blank affect.

---

## Key Features

* **Dual Fatigue Detection:** Analyzes both mental and physical fatigue using MediaPipe, LSTM, and ViT architectures.
* **Real-Time Readiness Indicator:** Predicts medical suitability (major surgery, minor surgery, consultation, or rest) based on current cognitive states.
* **Rest Tracking & Insights:** Tracks the time elapsed since the last operation or rest period, visualizing the impact of rest on overall fatigue levels.
* **Historical Data Visualization:** Provides daily, weekly, and monthly fatigue trends with graphical insights.
* **Blockchain Logging:** Ensures immutable, tamper-proof records of fatigue logs using the Aptos blockchain.

---

## Technology Stack

* **AI Model:** Python, TensorFlow, OpenCV, MediaPipe
* **Datasets Trained On:** YAWDD, DDD, Facial Fatigue, FER2013
* **Frontend:** React.js / Flutter, HTML, CSS
* **Backend:** Flask / FastAPI
* **Database:** Firebase / MongoDB
* **Visualization:** Plotly / Chart.js
* **Blockchain Integration:** Aptos SDK (Python/JS integration)

---

## AI Model Architecture

The core fatigue detection logic for the SHIFT App is powered by a standalone multimodal AI model hosted in a separate repository. The app interfaces with this model to process and classify facial cues in real time.

🔗 **[View the Core Model Repository: ViT-LSTM_Multimodal_Fatigue_Detection](https://github.com/vi31di/ViT-LSTM_Multimodal_Fatigue_Detection)**

A brief about model's dual-encoder structure:
* **Physical Fatigue Encoder:** Processes physical inputs through a Transformer Encoder, Multi-Head Self Attention, and an LSTM Temporal Encoder to track historical data.
* **Mental Fatigue Encoder:** Processes mental inputs using a Transformer Encoder and Attention on Static Features.

---

## Future Scope

* **Multimodal Fatigue Analysis:** Integrating additional biometrics such as ECG, EEG, HRV, and body temperature to further improve detection accuracy.
* **Smart Shift Management:** Automating scheduling and shift rotations based dynamically on collected fatigue data.
