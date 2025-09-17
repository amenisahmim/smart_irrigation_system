# 🌱 Smart Irrigation System with ESP32

This project implements an intelligent and automated irrigation system designed to prevent water waste.  
It uses an **ESP32 microcontroller** and multiple sensors to monitor environmental conditions and control a water pump.

---

## 🚀 Features
- 🌡️ Monitors **soil moisture**, **air temperature**, and **air humidity**  
- 🧠 Dual Mode: **Manual** and **Automatic**  
- 💧 Controls irrigation based on **real-time sensor data**  
- 📱 Remote control and monitoring via **Blynk App**  
- 🔊 Ultrasonic sensor checks the **water level in the tank**  
- 🔴 Built-in LEDs indicate **system status**  

---

## ⚙️ Components
- ESP32  
- DHT11 (Temperature & Humidity Sensor)  
- Soil Moisture Sensor  
- Ultrasonic Sensor (HC-SR04)  
- Relay Module  
- Water Pump  
- LEDs (for status)  
- Resistors, jumper wires  
- Breadboard  

---

## 📐 Wiring Diagram
A schematic was created using **circuito.io** to visualize the connections between the ESP32 and sensors.  
![Wiring Diagram](images/schemairrigationproject.png)

---

## ⚡ How It Works
- **Manual Mode**: The user controls the pump directly via the Blynk app.  
- **Automatic Mode**: The ESP32 checks:  
  - Soil Moisture  
  - Temperature  
  - Air Humidity  
  - Water Level  
  Based on these conditions, it activates the pump for a short or long irrigation cycle.  

- **LED Indicators** show whether the system is idle or currently irrigating.  

---

## 📲 Blynk Configuration
Works with **Blynk Legacy** or **Blynk IoT**.  

Virtual pins setup:  
- `V0` → Soil Moisture  
- `V1` → Manual Pump Control  
- `V4` → Mode Selection (Manual/Auto)  
- `V5` → Air Humidity  
- `V6` → Temperature  
- `V7` → Water Level  
- `V9, V10, V11` → LED Status Indicators  
![Blynk Interface](images/blynkinterface.png)
---

## 📂 Project Files
- **main.ino** → Arduino code for ESP32  
- **README.md** → Project documentation  

---

## ✅ Requirements
- Arduino IDE  
- Blynk Library  
- ESP32 Board Package  

---

## 📸 Real Setup
![Real System Setup](images/circuitreel.png)
