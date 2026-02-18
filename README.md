# Residential IoT Infrastructure & Security Automation

## 📡 Project Overview
This repository hosts the configuration and automation logic for a **comprehensive Smart Home ecosystem**, designed to bridge the gap between physical security hardware and modern software intelligence. 

The system moves beyond standard home automation by integrating **Industrial IoT principles** into a residential setting: redundancy, local-first processing, active monitoring, and AI-driven decision making. It manages critical infrastructure including HVAC, perimeter security, and photovoltaic energy production.

## 🛠️ Tech Stack & Architecture

* **Core OS:** Home Assistant OS (Linux-based) running on dedicated hardware.
* **Orchestration:** YAML configuration files & Python Scripts.
* **Logic Layer:** Advanced **Jinja2 Templating** for dynamic sensor data processing.
* **Cloud Integration:** Google Cloud Platform (API) for Speech-to-Text (STT) and Text-to-Speech (TTS).
* **AI Integration:** Google Gemini LLM via Home Assistant `conversation` agent for context-aware interactions.
* **Protocols:**
    * **Modbus/TCP:** Solar Inverter monitoring (Solis).
    * **RTSP/Onvif:** CCTV Data ingestion (Dahua/Imou).
    * **Zigbee/Bluetooth:** Environmental sensor mesh.
    * **Wake-on-LAN:** Network endpoint management.

## 🔑 Key Features

### 1. Energy Management & Grid Optimization
* Real-time monitoring of **PV Production vs. Consumption**.
* Automated logic to balance loads based on battery levels and grid export status.
* Custom financial tracking dashboards (Daily/Monthly P&L logic).

### 2. Active Perimeter Security
* Integration of **AI-enabled cameras** (Human vs. Motion detection).
* **Active Deterrence:** Automated spotlight activation and TTS warnings upon confirmed perimeter breach.
* **Tablet Dashboard wakeup:** Dedicated control panels automatically wake and display video feeds when threats are detected.

### 3. HVAC & Environmental Health
* **Mold Prevention Algorithm:** A 4-zone logic system that continuously monitors humidity thresholds. Uses dynamic Jinja2 templating to alert specific rooms via voice.
* **Smart Heating:** PID-style Generic Thermostat implementation using averaged sensor data from multiple endpoints for consistent thermal comfort.

### 4. "Robonache" - Context-Aware AI Agent
* Custom voice assistant pipeline using **Google STT/TTS**.
* Integrates system state (Energy usage, Weather, Security status) into LLM prompts to generate natural, context-aware verbal status updates.

## 📊 Dashboard Previews
*(Include screenshots of your Energy Dashboard and Security Dashboard here)*

## 🛡️ Security & Privacy
* **Local-First Design:** Critical logic (Heating, Security) runs locally without cloud dependencies.
* **Sanitized Code:** This repository contains a sanitized version of the configuration. Sensitive data (IPs, Credentials, MACs) has been redacted using `secrets.yaml` best practices.
