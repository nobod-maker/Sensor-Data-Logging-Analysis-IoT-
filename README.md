# IoT Distributed Sensor Data Pipeline

## 📌 Project Overview

**Simulated IoT Sensor Data Logging & Analytics System**

This project demonstrates a production-grade **Distributed Data Engineering Pipeline** designed to ingest, process, and visualizes time-series data from multiple IoT sensors. It simulates a real-world industrial IoT environment where devices publish telemetry data via MQTT, which is then persisted, analyzed, and visualized in real-time.

## 🏗 Architecture

The system follows a decoupled microservices-like architecture:

```mermaid
graph LR
    A[IoT Sensor Simulator] -- MQTT (JSON) --> B[Mosquitto Broker]
    B -- Sub/Pub --> C[Data Ingestion Service]
    C -- Writes --> D[(SQLite/PostgreSQL)]
    D -- Reads --> E[Analytics Engine]
    E -- API --> F[Real-Time Dashboard]
```

### Key Components

1.  **Sensor Simulator (`sensor_simulator.py`)**: Generates high-fidelity synthetic data (Temperature, Humidity, Pressure) with configurable noise.
2.  **Message Broker**: Uses **Mosquitto** (MQTT) for decoupled, asynchronous communication.
3.  **Ingestion Service (`mqtt_subscriber.py`)**: Subscribes to telemetry topics, validates data, detects anomalies in real-time, and persists records.
4.  **Storage (`database.py`)**: Relational storage (SQLite) optimized for time-series logging.
5.  **Analytics & Visualization**:
    - **Backend**: Flask API serving aggregated stats.
    - **Frontend**: Real-time Chart.js dashboard.

## 🚀 Key Features

- **Scalable Ingestion**: Designed to handle multiple sensor IDs (`sensor_id` tagged payload).
- **Real-Time Anomaly Detection**: Immediate alerting when values cross safety thresholds.
- **Observability**: Integrated logging (`system.log`) for auditing pipeline health and data flow.
- **Automated Orchestration**: One-click startup script (`run_all.bat`) managing all services.

## 🔧 Setup & Execution

### Prerequisites

- Python 3.8+
- Mosquitto MQTT Broker

### Installation

```bash
pip install -r requirements.txt
```

### Running the System

**Windows (Automated):**
Double-click `run_all.bat` to launch the Broker, Subscriber, Publisher, and Dashboard.

**Manual Start:**

1.  Start Mosquitto: `mosquitto`
2.  Start Subscriber: `python mqtt_subscriber.py`
3.  Start Dashboard: `python app.py`
4.  Start Publisher: `python mqtt_publisher.py`

### Access

- **Dashboard**: [http://localhost:5000](http://localhost:5000)
- **Logs**: Check `system.log` for runtime events.

## 📊 Sample Data Payload

```json
{
  "sensor_id": "sensor_01",
  "timestamp": "2023-10-27 10:30:00",
  "temperature": 24.5,
  "humidity": 60.1,
  "pressure": 1013.2
}
```

## 🛠 Future Roadmap

- [ ] Migration to PostgreSQL for high-volume storage.
- [ ] Dockerization of all components.
- [ ] REST API documentation (Swagger/OpenAPI).
# Sensor-Data-Logging-Analysis-IoT-
