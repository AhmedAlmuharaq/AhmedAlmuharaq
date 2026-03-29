<div align="center">
  <img src="images/banner.png" alt="Ahmed Almuharaq — IoT Engineer & AI Developer" width="100%"/>
</div>

<br/>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-ahmedalmuharaq.github.io-0A0A0A?style=for-the-badge&logo=github&logoColor=white)](https://ahmedalmuharaq.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahmed_Almuharaq-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/almuharaqa/)

</div>

---

## About Me

I'm a **Master 1 IoT student** at Université Marie et Louis Pasteur (Montbéliard, France), building at the intersection of embedded systems, distributed algorithms, and AI.

My work covers the full stack — from C++ sensor firmware and Android apps, to LangChain multi-agent systems and real-time IoT dashboards. I'm especially interested in systems that sense, reason, and act autonomously.

- Working on **medical AI multi-agent systems** and **smart warehouse automation**
- Studying **distributed algorithms**, **predictive & generative AI**, and **mobile applications**
- Open to internship and research opportunities in IoT / AI / embedded systems

---

## Tech Stack

<div align="center">
  <img src="images/tech-stack.png" alt="Tech Stack" width="80%"/>
</div>

<br/>

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=chainlink&logoColor=white)
![Mistral AI](https://img.shields.io/badge/Mistral_AI-FF7000?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS_RAG-4285F4?style=flat-square&logo=meta&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-E84D3D?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-660066?style=flat-square)
![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white)
![InfluxDB](https://img.shields.io/badge/InfluxDB-22ADF6?style=flat-square&logo=influxdb&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Qt](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

</div>

---

## Featured Projects

### 🏥 Medical AI Multi-Agent System

<div align="center">
  <img src="images/medical-ai.png" alt="Medical AI Multi-Agent System" width="75%"/>
</div>

A production-grade platform for **diabetes risk assessment**. Six specialised LangChain agents — Data, XGBoost Prediction, RAG Knowledge Retrieval, LLM Explanation, Clinical Alerts, and SHAP Analysis — orchestrated by a Mistral intent router with conversation memory. Deployed as a Streamlit dashboard.

[![Repo](https://img.shields.io/badge/View_Repo-0A0A0A?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedAlmuharaq/medical-multiagent)
`Python` `LangChain` `XGBoost` `FAISS` `SHAP` `Streamlit` `Pydantic`

---

### 🏭 Hybrid IoT Smart Warehouse

<div align="center">
  <img src="images/smart-warehouse.png" alt="Hybrid IoT Smart Warehouse" width="75%"/>
</div>

A fully containerised IoT platform for warehouse automation. ESP32 sensors + Arduino Nano 33 IoT publish via MQTT → Node-RED automation → InfluxDB → Grafana. Autonomous logic: PIR night-mode security, ultrasonic auto-door (< 50 cm), flood detection, and IMU vibration predictive maintenance (Magnitude = √x²+y²+z²).

[![Repo](https://img.shields.io/badge/View_Repo-0A0A0A?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedAlmuharaq/Hybrid-IoT-Live-Control-Center-Smart-Warehouse)
`JavaScript` `Docker` `MQTT` `Node-RED` `InfluxDB` `Grafana` `ESP32`

---

### 🤖 ML & Generative AI Portfolio

6 predictive ML labs (Pandas, K-Means, Random Forest, XGBoost, Regression/CV, Time Series) + 5 generative AI labs (Mistral API, Structured Outputs, RAG/FAISS, LangChain Agents, Multimodal Pipelines). All converging into the medical capstone.

[![Repo](https://img.shields.io/badge/View_Repo-0A0A0A?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedAlmuharaq/ml-generative-ai-labs)
`Python` `Jupyter` `LangChain` `Mistral` `FAISS` `XGBoost` `ARIMA`

---

### 🔥 Wildfire Smoke Localization App

Native Android app for firefighters. Fuses **GPS + compass + accelerometer** to compute smoke coordinates via great-circle navigation, then pre-fills an emergency SMS — all live on the camera feed.

[![Repo](https://img.shields.io/badge/View_Repo-0A0A0A?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedAlmuharaq/Wildfire-Smoke-Localization-App)
`Java` `Android` `CameraX` `GPS` `Sensor Fusion`

---

### 🚁 DroneAndRooms — Distributed Navigation Simulator

Qt/C++ simulation of drones navigating autonomously through Voronoi-partitioned rooms using Floyd-Warshall shortest paths and a 4-state finite automaton.

[![Repo](https://img.shields.io/badge/View_Repo-0A0A0A?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedAlmuharaq/DroneAndRooms-Ahmed)
`C++17` `Qt6` `Voronoi` `Floyd-Warshall` `Delaunay`

---

## GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=AhmedAlmuharaq&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AhmedAlmuharaq&layout=compact&theme=tokyonight&hide_border=true&langs_count=8"/>

</div>

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=AhmedAlmuharaq&theme=tokyonight&hide_border=true"/>

</div>

---

## Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/almuharaqa/)
[![Portfolio](https://img.shields.io/badge/Portfolio-0A0A0A?style=for-the-badge&logo=github&logoColor=white)](https://ahmedalmuharaq.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-AhmedAlmuharaq-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AhmedAlmuharaq)

**📍 Montbéliard, France &nbsp;·&nbsp; 🎓 M1 IoT &nbsp;·&nbsp; 📬 Open to opportunities**

</div>
