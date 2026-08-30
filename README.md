<<<<<<< HEAD
---
title: Route MVP
emoji: 🌴
colorFrom: blue
colorTo: green
sdk: docker
pinned: false
---

# Route MVP

This repo now includes a small Google Routes fetcher for collecting the default
route plus available alternatives and saving them as JSON for later scoring.

It also now includes a small Gemini-powered trip intake chatbot under
`chat/` for collecting:
- origin
- destination
- duration

It also includes:
- `roadlk/` for route-side incident enrichment
- `weather/` for route-segment weather enrichment
- `crowd/` for holiday/weather/road-pressure trip scoring
- `nsgaii/` for Pareto-style route ranking across enriched route profiles
- `trip_graph/` for the LangGraph route-first backend flow
- `api.py` for a FastAPI backend
- `streamlit_app.py` for a chat-first route intelligence dashboard

## Hugging Face Spaces

This repo is now prepared for a **Hugging Face Docker Space** that runs the
Streamlit app directly.

Before you push it to HF:

1. Create a new **Docker Space**.
2. Push this repository to the Space.
3. Add these Space secrets:

```env
GOOGLE_MAPS_API_KEY=your_google_maps_key
GEMINI_API_KEY=your_gemini_key
```

Notes:
- The app entrypoint is `streamlit_app.py`.
- The Docker image launches Streamlit on the HF-provided `PORT`.
- The `outputs/` directory is created in the container at runtime.
- HF Space disk is ephemeral by default, so saved itinerary files in `outputs/`
  can disappear after restarts unless you attach persistent storage.

## Local Setup

1. Create a `.env` file in the project root. You can start from `.env.example`:

```env
GOOGLE_MAPS_API_KEY=your_demo_or_regular_maps_key_here
GEMINI_API_KEY=your_gemini_key_here
```

2. Install the Python dependencies:

```bash
python3 -m pip install -r requirements.txt
```

## Run the FastAPI backend

```bash
python3 -m uvicorn api:app --host 0.0.0.0 --port 7860
```

API endpoints:
- `GET /health`
- `POST /chat`
- `POST /plan`

## Run the intake chatbot

```bash
python3 -m chat.cli
```

The chatbot reads `GEMINI_API_KEY` from the project root `.env` or
`google_routes/.env`.

## Run the Streamlit dashboard

```bash
python3 -m streamlit run streamlit_app.py
```

The dashboard uses:
- chat intake for origin, destination, and duration
- Google route alternatives
- curated attraction enrichment
- lodging enrichment
- optional Gemini refinement
- optional RoadLK, weather, and crowd scoring
- NSGA-II style route recommendation
- a LangGraph backend flow under `trip_graph/`
- a Streamlit-first route intelligence interface with map, pressure, route, stay, and itinerary views

## Run NSGA-II style route selection

```bash
python3 -m nsgaii.select_routes \
  --input outputs/enriched-routes-20260605-024754.json
```

The selector automatically uses whatever objectives are available across all
routes in the input file, such as distance, duration, attraction value,
lodging quality, RoadLK risk, weather risk, and crowd pressure.

## Fetch and save route alternatives

```bash
python3 -m google_routes.fetch_routes \
  --origin-lat 6.9271 \
  --origin-lng 79.8612 \
  --destination-lat 7.2906 \
  --destination-lng 80.6337
```

By default this writes a JSON file under `outputs/`.

## Saved route shape

Each saved file contains:

- origin and destination coordinates
- route count
- one object per returned route
- route labels
- distance
- duration
- encoded polyline
- raw route payload for later enrichment
=======
# 🌍 Next-Generation AI Framework for Intelligent Travel Support in Sri Lanka

An AI-powered smart tourism management platform designed to improve the travel experience in Sri Lanka through intelligent planning, crowd prediction, safety verification, and adaptive tourism technologies.

This research project focuses on solving real-world tourism challenges such as overcrowding, poor travel planning, transportation safety, and lack of real-time tourist support by integrating Artificial Intelligence, GIS technologies, Machine Learning, and real-time analytics.

---

# 🚀 Project Overview

Sri Lanka’s tourism industry faces multiple challenges including:

- Overcrowded tourist destinations
- Lack of real-time crowd monitoring
- Transportation safety concerns
- Poor travel route optimization
- Static travel planning systems
- Limited personalized tourism support

This project introduces an intelligent AI-driven ecosystem that provides:

- Smart travel planning
- Real-time adaptive route optimization
- Crowd prediction and redistribution
- Emotion-aware tourist experience management
- Safety and transport verification
- AI-powered conversational support

---

# 🧩 System Components

## 1️⃣ AI Conversational Travel Analyzer + Intelligent Package Generator
### 👨‍💻 Member
**IT22082442 – Senevirathna T.M.N.D.L**

### 📌 Description
An AI-powered travel planning system that analyzes user preferences using NLP and Large Language Models to generate personalized travel packages and adaptive itineraries for Sri Lanka.

### ✨ Features
- Intelligent itinerary generation
- Real-time travel adaptation
- Voice-based travel assistant
- Weather and transport-aware rerouting
- Personalized recommendations

### 🛠 Technologies
- React.js
- Node.js
- FastAPI
- MongoDB
- Llama 3 / GPT Models
- Genetic Algorithms
- REST APIs

---

## 2️⃣ Crowd Prediction & Tourism Flow Optimization System
### 👨‍💻 Member
**IT22607614 – Anuja Manthrirathna**

### 📌 Description
An AI + GIS-based tourism flow optimization system that predicts tourist crowd levels using real-time and historical data to reduce overcrowding and improve destination distribution across Sri Lanka.

### ✨ Features
- Real-time crowd heatmaps
- Crowd prediction dashboard
- Smart route optimization
- Alternative destination suggestions
- Seasonal demand analysis
- Event impact analysis

### 🛠 Technologies
- React.js
- FastAPI
- Node.js
- MongoDB (GeoJSON)
- ArcGIS
- QGIS
- TensorFlow
- Scikit-learn
- Mapbox API
- OpenWeather API

### 🤖 ML Models & Algorithms
- LSTM
- ARIMA
- Random Forest
- K-Means Clustering
- Kernel Density Estimation (KDE)
- Dijkstra Algorithm
- A* Routing Algorithm

---

## 3️⃣ Adaptive Emotion Recognition for Tourist Experience Management
### 👨‍💻 Member
**IT22216014  Kaweeshwara M.D.O** 

### 📌 Description
A multi-modal emotion recognition system that monitors tourist emotions and environmental context to improve visitor satisfaction and detect unusual situations in real time.

### ✨ Features
- Tourist emotion monitoring
- Real-time engagement heatmaps
- Satisfaction analysis
- Emergency behavior detection
- Smart recommendations for experience improvement

### 🛠 Technologies
- Python
- OpenCV
- TensorFlow
- CNN Models
- LSTM Models
- React.js

---

## 4️⃣ Smart Safety & Transport Verification System
### 👨‍💻4 Member
**IT22176974 Rupasinghe M.L.K.S**

### 📌 Description
A smart transport safety platform that verifies tourists and drivers using Face-ID technology while monitoring travel safety using AI-powered risk analysis.

### ✨ Features
- Dual Face-ID verification
- GPS tracking
- AI safety risk scoring
- Emergency alert notifications
- Route adherence monitoring

### 🛠 Technologies
- React.js
- Node.js
- MongoDB
- OpenCV
- GPS APIs
- AI Risk Analysis Models

---

# 🧠 Research Novelty

- Combines AI + GIS technologies
- Uses real-time and historical datasets
- Predicts future tourism crowd behavior
- Provides proactive travel assistance
- Sri Lanka-focused intelligent tourism ecosystem
- Integrates safety, personalization, and optimization into one platform

---

# 📊 Datasets & APIs

- ArcGIS Open Data
- OpenStreetMap
- SLTDA Tourism Data
- Google Popular Times
- OpenWeather API
- Transport Datasets

---

# 💻 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, React Native |
| Backend | Node.js, Express.js, FastAPI |
| Database | MongoDB |
| GIS | ArcGIS, QGIS, Mapbox |
| AI / ML | TensorFlow, Scikit-learn |
| APIs | OpenWeather API, Google Maps API |
| Programming Languages | JavaScript, TypeScript, Python |

---

# 📌 Expected Outputs

- AI-powered travel planning platform
- Real-time crowd prediction system
- Tourism heatmaps
- Smart recommendation engine
- Safety verification dashboard
- Adaptive tourism management system

---

# 📚 Research Domain

- Artificial Intelligence
- Smart Tourism
- Machine Learning
- GIS & Spatial Computing
- Computer Vision
- Natural Language Processing

---

# 👨‍🏫 Supervisors

## Main Supervisor
- Dr. Kaushalya Dissanayake

## Co-Supervisor
- Mrs. Suriya

---

# 👥 Research Team

| Member Name | Registration Number | Component |
|---|---|---|
| Senevirathna T.M.N.D.L | IT22082442 | AI Conversational Travel Analyzer |
| Anuja Manthrirathna | IT22607614 | Crowd Prediction & Tourism Flow Optimization |
| Kaweeshwara M.D.O | IT22216014 | Adaptive Emotion Recognition |
| Rupasinghe M.L.K.S | IT22176974 | Smart Safety & Transport Verification |

---

# 🏫 Academic Information

**University:** Sri Lanka Institute of Information Technology (SLIIT)  
**Degree Program:** BSc (Hons) in Information Technology  
**Research Group:** SST – Software Systems & Technologies  
**Project ID:** R26-IT-112

---

# 📂 Repository Structure

```bash
project-root/
│
├── frontend/
├── backend/
├── ml-models/
├── datasets/
├── assets/
├── README.md
└── package.json
>>>>>>> 9aa15013b943a11130687bad2106a85ecdd8c3c0
