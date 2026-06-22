# ⚽ Football Video Analytics Platform

### AI-Powered Football Match Analysis using Computer Vision & Deep Learning

Detect • Track • Analyze • Visualize





\

---

## 📌 Project Overview

Football Video Analytics Platform is an end-to-end AI-powered system designed to automatically analyze football match videos using Computer Vision, Deep Learning, and Multi-Object Tracking techniques.

The platform detects players and the ball, tracks movement throughout the match, identifies key events, generates tactical visualizations, and provides advanced performance analytics through an interactive dashboard.

---

## 🚀 Key Features

### 🎯 Detection & Tracking

* Player Detection (YOLOv8)
* Ball Detection
* Referee Detection
* Multi-Object Tracking
* Stable Player IDs (ReID)

### 📊 Analytics

* Team Possession Analysis
* Player Statistics
* Team Statistics
* Pass Analysis
* Shot Analysis
* Match Summary Generation

### 📈 Visualizations

* Player Heatmaps
* Ball Heatmaps
* Tactical Movement Maps
* Match Timelines
* Possession Charts

### 📂 Data Export

* CSV Export
* JSON Export
* Match Reports
* Analytics Reports

### 🌐 Web Application

* FastAPI Backend
* Streamlit Dashboard
* REST API
* Docker Deployment

---

## 🏗️ System Architecture

```text
Match Video
     │
     ▼
Frame Extraction
     │
     ▼
YOLOv8 Detection
     │
     ▼
Player & Ball Tracking
     │
     ▼
Player ReID
     │
     ▼
Event Detection
     │
     ▼
Analytics Engine
     │
     ▼
Dashboard & Reports
```

## 📂 Project Structure

```text
football-video-analytics-platform/
│
├── configs/
├── data/
├── models/
├── notebooks/
├── src/
│   ├── detection/
│   ├── tracking/
│   ├── reid/
│   ├── event_detection/
│   ├── analytics/
│   ├── visualization/
│   ├── preprocessing/
│   ├── exports/
│   └── utils/
│
├── api/
│   ├── routes/
│   └── schemas/
│
├── streamlit_app/
│   ├── pages/
│   └── assets/
│
├── tests/
├── docs/
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## 🛠️ Technology Stack

### Computer Vision

* YOLOv8
* OpenCV
* Supervision

### Deep Learning

* PyTorch
* TorchVision

### Tracking

* ByteTrack
* DeepSORT

### Backend

* FastAPI
* Uvicorn

### Frontend

* Streamlit

### Deployment

* Docker
* GitHub Actions

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Arif-miad/football-video-analytics-platform.git

cd football-video-analytics-platform
```

### Create Environment

```bash
conda create -n football_ai_env python=3.10 -y

conda activate football_ai_env
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Run FastAPI

```bash
uvicorn api.main:app --reload
```

---

## 🚀 Run Streamlit

```bash
streamlit run streamlit_app/app.py
```

---

## 📋 Development Roadmap

### Phase 1

* Video Upload System
* Frame Extraction

### Phase 2

* Player Detection

### Phase 3

* Ball Detection

### Phase 4

* Multi-Object Tracking

### Phase 5

* Heatmap Generation

### Phase 6

* Team Possession Analysis

### Phase 7

* Event Detection

### Phase 8

* Match Statistics

### Phase 9

* Streamlit Dashboard

### Phase 10

* FastAPI Backend

### Phase 11

* CSV/JSON Export

### Phase 12

* Docker Deployment

### Phase 13

* Player ReID

### Phase 14

* Tactical Analysis

### Phase 15

* Production Deployment

---

## 📸 Demo Screenshots

Coming Soon...

---

## 📊 Future Improvements

* Expected Goals (xG)
* Team Formation Detection
* Automatic Team Classification
* Tactical Pattern Recognition
* Real-Time Match Analytics
* Multi-Camera Support

---

## 👨‍💻 Author

### Arif Miah

AI Engineer | Machine Learning | Deep Learning | Computer Vision | NLP

📧 Email: [arifmiahcse@gmail.com](mailto:arifmiahcse@gmail.com)

💼 LinkedIn: https://www.linkedin.com/in/arif-miahai/

🐙 GitHub: https://github.com/Arif-miad

🏆 Kaggle: https://www.kaggle.com/miadul

📝 Medium: https://medium.com/@arifmiahcse

📺 YouTube: https://www.youtube.com/@ArifNeuralLab

💬 WhatsApp: +880134958858

---

## ⭐ Support

If you find this project useful, please consider giving it a star on GitHub.

---

## 📄 License

This project is licensed under the MIT License.
