# Smart Energy Optimization Using Fuzzy Logic

This project implements a **Smart Energy Optimization System** using **Fuzzy Logic** to control and forecast the behavior of household electrical devices such as HVAC, AC, Fan, Heater, and Lights.  
The system adapts dynamically based on **environmental conditions, time, and user context**, aiming to optimize energy consumption.

---

## 📌 Features

- 🌍 **Automatic Location Detection**
  - Uses IP-based geolocation to fetch latitude and longitude.
- ☁️ **Weather-Aware Decision Making**
  - Fetches real-time weather data using OpenWeatherMap API.
- 🤖 **Fuzzy Logic Controller**
  - Implements fuzzy rules to intelligently manage device outputs.
- 📊 **Visualization**
  - Heatmap visualization using Matplotlib
  - Interactive time-series visualization using Plotly
- ⚡ **Energy Optimization**
  - Predicts and optimizes device usage over a forecast period

---

## 🛠️ Technologies Used

- **Python**
- **Scikit-Fuzzy** – Fuzzy logic implementation
- **Requests** – API calls (location & weather)
- **Matplotlib** – Static visualizations
- **Plotly** – Interactive graphs
- **Geopy** – Geographical computations

---

## 📦 Installation

Install the required dependencies before running the notebook:

```bash
pip install scikit-fuzzy geopy matplotlib requests plotly
