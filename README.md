# 📡 WiFi Network Digital Twin & Predictive Analysis [WIP]

> **Status:** 🚧 Work In Progress
> **Context:** Synthesis Project (Universitat Autònoma de Barcelona) - Team 3.

## 📝 Project Description
This project aims to analyze, model, and simulate the behavior of a large-scale WiFi network. By massively processing connection logs, we are building a **Digital Twin** capable of reproducing the network's state under different scenarios (exam periods, massive events, etc.). 

Additionally, we are implementing predictive models to anticipate congestion and a Generative AI-based conversational assistant (RAG) to interact with the infrastructure using natural language.

---

## ⚙️ Architecture and Workflow

The project is divided into 5 main phases:

### 1️⃣ Data Engineering & Preprocessing 
**Ingestion:** Massive loading of JSON files and conversion to optimized tabular formats (CSV / Parquet) to speed up the analysis.
**Cleaning:** Use of Python and Pandas (evaluating Dask for large volumes). Normalization of key numerical columns such as *Signal Strength*, SNR, and upload/download speeds.
**Transformation:** Conversion of timestamps (UNIX to datetime) and relational data joining between Access Points (APs) and clients via MAC addresses or serial numbers.

### 2️⃣ Exploratory Data Analysis (EDA) & Spatial Visualization
Calculation of key metrics: unique devices per hour/day, APs with the highest traffic, and average signal strength per location.
**Visualization:** Usage histograms, signal *boxplots* by building, and correlation matrices using Seaborn and Matplotlib.
**Heatmaps:** Generation of spatial density heatmaps using Plotly and Folium to visually identify critical areas on campus.

### 3️⃣ Machine Learning & Predictive Modeling 
Use of the `scikit-learn` library and advanced models:
**Time Series:** Prediction of WiFi traffic by hour and day using algorithms such as Random Forest Regressor, XGBoost, or Prophet.
**Spatial Clustering:** Application of K-Means to group devices based on their mobility patterns and identify the most populated areas.

### 4️⃣ Digital Twin (Simulation) 
Development of a Python module for scenario simulation:
Reading of parametric scenario configurations (time, type of day, estimated attendance).
Calculation of simulated metrics (connected users, congestion, AP saturation) based on logical rules and ML models.

### 5️⃣ 🤖 Bonus: Interactive GenAI Assistant (RAG) 
Implementation of an interactive chatbot to query the network status:
**Stack:** LangChain + Vector DB (FAISS / Chroma).
**Models:** Integration with LLM APIs (GPT-4 / Claude via OpenRouter).
**Use cases:** Answers to natural language questions such as *"Which areas have the worst coverage at 2:00 PM?"* or *"Simulate WiFi demand on an exam day at 4:00 PM"*.

---

## 🛠️ Tech Stack
**Language:** Python 
**Data Processing:** Pandas, Dask, Numpy 
**Machine Learning:** Scikit-Learn, XGBoost, Prophet 
**Visualization:** Matplotlib, Seaborn, Plotly, Folium 
**Generative AI / NLP:** LangChain, FAISS/Chroma, OpenAI API 

---

## 📌 Current Project Status (To-Do)
- [x] Architecture and KPI definition.
- [x] Ingestion and normalization of JSON to Parquet.
- [⏳] Exploratory Data Analysis (EDA) and outlier cleaning.
- [⏳] Training of base Time Series models.
- [ ] Rendering of the interactive map (Folium/Plotly).
- [ ] Construction of the Digital Twin engine.
- [ ] Integration of the RAG pipeline with LangChain.

> *Note: This repository is updated weekly with the team's progress.*
