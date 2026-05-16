# 🌱 AI-Based Smart Irrigation & Soil Health Monitoring System

An advanced **IoT + AI-powered smart agriculture system** that automates irrigation, monitors soil health, and detects crop diseases using computer vision. This project integrates **ESP32 hardware**, **AI models**, and a **web application dashboard** to provide real-time insights and intelligent recommendations for farmers.

---

## 🚀 Features

### 💧 Smart Irrigation

* Automatic pump control using soil moisture & rain sensor
* AI-based irrigation prediction (smart watering decisions)
* Overwatering & underwatering detection

### 🌡️ Soil Health Monitoring

* Real-time monitoring of:

  * Soil Moisture
  * Soil Temperature
  * Soil pH
  * NPK (Nitrogen, Phosphorus, Potassium)
* Soil Health Score (0–100)
* Smart fertilizer recommendations

### 🧠 AI Disease Detection

* Detect crop/leaf diseases using image input
* Supports:

  * 📸 Camera capture (mobile/web)
  * 📷 ESP32-CAM field monitoring
* Outputs:

  * Disease name
  * Confidence score
  * Treatment suggestions

### 🌐 Web Application

* Live sensor dashboard
* Image upload & AI detection
* Graphs & analytics
* Irrigation history
* Alerts & notifications

### 📡 IoT Connectivity

* Real-time data transmission using Wi-Fi (ESP32)
* MQTT / HTTP communication
* Cloud-based storage

---

## 🧩 System Architecture

Sensors → ESP32 → Cloud Server → AI Models → Web App → User

---

## 🛠️ Tech Stack

### 🔹 Hardware

* ESP32 Dev Board
* ESP32-CAM
* Soil Moisture Sensor (Capacitive)
* Soil pH Sensor
* NPK Sensor
* Rain Sensor
* DHT11 / DHT22
* Water Pump + Relay

### 🔹 Software

* Frontend: React / Next.js
* Backend: Node.js / FastAPI
* AI/ML: TensorFlow / PyTorch
* Image Processing: OpenCV
* Database: MongoDB / Firebase
* Cloud Storage: Firebase / Cloudinary

---

## 📁 Project Folder Structure

```
AI-Smart-Irrigation-System/
│
├── hardware/
│   ├── circuit_diagram/
│   ├── esp32_code/
│   └── esp32_cam_code/
│
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   └── models/
│   ├── main.py / server.js
│   └── requirements.txt / package.json
│
├── ai-model/
│   ├── dataset/
│   ├── training/
│   ├── models/
│   ├── inference/
│   └── utils/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── assets/
│   └── package.json
│
├── database/
│   ├── schemas/
│   └── seed_data/
│
├── docs/
│   ├── screenshots/
│   ├── diagrams/
│   └── report/
│
├── .env
├── README.md
└── LICENSE
```

---

## 📷 AI Disease Detection Flow

1. User captures/uploads image
2. Image sent to backend
3. AI model processes image
4. Prediction returned:

   * Disease Name
   * Confidence (%)
   * Suggested Treatment

---

## 🌱 Soil Health & Fertilizer Recommendation

The system analyzes:

* pH level
* Moisture
* NPK values
* Temperature

### 📊 Output:

* Soil Health Score
* Deficiency detection
* Fertilizer suggestion

**Example:**

* Low Nitrogen → Urea
* Low Phosphorus → DAP
* Low Potassium → MOP

---

## 📊 Web Dashboard Features

* 📡 Live Sensor Data
* 💧 Pump Status (ON/OFF)
* 📈 Graphs (Moisture, Temperature)
* 🧪 Soil Health Score
* 🌿 Disease Detection Results
* 🔔 Alerts & Notifications

---

## 🔌 Hardware Setup

### Required Components:

* ESP32
* ESP32-CAM
* Capacitive Soil Moisture Sensor
* Rain Sensor
* Relay Module
* Water Pump
* Power Supply (12V)

---

## 🧠 Future Enhancements

* 🌦️ Weather API Integration
* 🤖 Self-learning irrigation (AI)
* 🌍 Multi-zone irrigation system
* 🔋 Solar-powered system
* 🗣️ Voice assistant (Hindi/English)
* 📱 Mobile app support

---

## 🏆 Use Cases

* Smart Farming
* Precision Agriculture
* Water Conservation
* Crop Disease Monitoring
* AgriTech Startups

---

## 📌 Project Highlights

✔ Combines **IoT + AI + Web**
✔ Real-time monitoring & automation
✔ Practical & scalable solution
✔ Ideal for **Final Year Project / Hackathon / Startup**

---

## 🤝 Contribution

Contributions are welcome!
Feel free to fork the repo and submit pull requests.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed with ❤️ for smart agriculture innovation.
