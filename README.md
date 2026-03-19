# 📡 WiFi Network Digital Twin & Predictive Analysis [WIP]

> **Status:** 🚧 Work In Progress
> [cite_start]**Context:** Synthesis Project (Universitat Autònoma de Barcelona) - Team 3[cite: 2, 3].

## 📝 Project Description
[cite_start]This project aims to analyze, model, and simulate the behavior of a large-scale WiFi network[cite: 1]. [cite_start]By massively processing connection logs, we are building a **Digital Twin** capable of reproducing the network's state under different scenarios (exam periods, massive events, etc.)[cite: 37, 38]. 

[cite_start]Additionally, we are implementing predictive models to anticipate congestion and a Generative AI-based conversational assistant (RAG) to interact with the infrastructure using natural language[cite: 34, 46].

---

## ⚙️ Architecture and Workflow

[cite_start]The project is divided into 5 main phases[cite: 5]:

### [cite_start]1️⃣ Data Engineering & Preprocessing [cite: 7, 11]
* [cite_start]**Ingestion:** Massive loading of JSON files and conversion to optimized tabular formats (CSV / Parquet) to speed up the analysis[cite: 8, 10].
* [cite_start]**Cleaning:** Use of Python and Pandas (evaluating Dask for large volumes)[cite: 9]. [cite_start]Normalization of key numerical columns such as *Signal Strength*, SNR, and upload/download speeds[cite: 12, 82, 84].
* [cite_start]**Transformation:** Conversion of timestamps (UNIX to datetime) and relational data joining between Access Points (APs) and clients via MAC addresses or serial numbers[cite: 13, 14].

### [cite_start]2️⃣ Exploratory Data Analysis (EDA) & Spatial Visualization [cite: 16, 27]
* [cite_start]Calculation of key metrics: unique devices per hour/day, APs with the highest traffic, and average signal strength per location[cite: 20, 21, 22].
* [cite_start]**Visualization:** Usage histograms, signal *boxplots* by building, and correlation matrices using Seaborn and Matplotlib[cite: 18, 24, 25, 26].
* [cite_start]**Heatmaps:** Generation of spatial density heatmaps using Plotly and Folium to visually identify critical areas on campus[cite: 30].

### [cite_start]3️⃣ Machine Learning & Predictive Modeling [cite: 31]
[cite_start]Use of the `scikit-learn` library and advanced models[cite: 32]:
* [cite_start]**Time Series:** Prediction of WiFi traffic by hour and day using algorithms such as Random Forest Regressor, XGBoost, or Prophet[cite: 33, 34].
* [cite_start]**Spatial Clustering:** Application of K-Means to group devices based on their mobility patterns and identify the most populated areas[cite: 35, 36].

### [cite_start]4️⃣ Digital Twin (Simulation) [cite: 37]
[cite_start]Development of a Python module for scenario simulation[cite: 42]:
* [cite_start]Reading of parametric scenario configurations (time, type of day, estimated attendance)[cite: 41, 43].
* [cite_start]Calculation of simulated metrics (connected users, congestion, AP saturation) based on logical rules and ML models[cite: 44, 45].

### [cite_start]5️⃣ 🤖 Bonus: Interactive GenAI Assistant (RAG) [cite: 46]
[cite_start]Implementation of an interactive chatbot to query the network status[cite: 48]:
* [cite_start]**Stack:** LangChain + Vector DB (FAISS / Chroma)[cite: 50].
* [cite_start]**Models:** Integration with LLM APIs (GPT-4 / Claude via OpenRouter)[cite: 55, 57].
* [cite_start]**Use cases:** Answers to natural language questions such as *"Which areas have the worst coverage at 2:00 PM?"* or *"Simulate WiFi demand on an exam day at 4:00 PM"*[cite: 54, 55].

---

## 🛠️ Tech Stack
* [cite_start]**Language:** Python [cite: 9]
* [cite_start]**Data Processing:** Pandas, Dask, Numpy [cite: 9]
* [cite_start]**Machine Learning:** Scikit-Learn, XGBoost, Prophet [cite: 32, 34]
* [cite_start]**Visualization:** Matplotlib, Seaborn, Plotly, Folium [cite: 18, 30]
* [cite_start]**Generative AI / NLP:** LangChain, FAISS/Chroma, OpenAI API [cite: 50, 56]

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
