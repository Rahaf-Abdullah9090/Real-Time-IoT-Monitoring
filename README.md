# Real-Time IoT Monitoring Pipeline

**ICS 574 Big Data Analytics — KFUPM · December 2025**

An end-to-end real-time IoT data pipeline that streams sensor readings through MQTT, Apache Kafka, and Spark Structured Streaming into InfluxDB, with Grafana dashboards and alerts — fully containerized with Docker.

## Architecture

```
Sensor Simulator (Modbus / MQTT)
        ↓
   Mosquitto (MQTT broker)
        ↓
   MQTT Forwarder → Apache Kafka
        ↓
   Spark Structured Streaming
        ↓
   InfluxDB (time-series storage)
        ↓
   Grafana (dashboards & alerts)
```

## Components
- `modbus_simulator.py` / `Modbus Simulator1.ipynb` — simulated sensor data source
- `mosquitto.conf` — MQTT broker configuration
- `mqtt_forwarder.py` / `mqtt-fowarder1.ipynb` — forwards MQTT messages to Kafka
- `spark_to_influx.py` — Spark Structured Streaming job writing to InfluxDB
- `telegraf.conf` — Telegraf metrics collection configuration
- `docker-compose.yml` / `Dockerfile` — containerized deployment
- `Screenshots/` — Grafana dashboards and pipeline outputs

## Tools
Python · MQTT (Mosquitto) · Apache Kafka · Apache Spark · InfluxDB · Grafana · Telegraf · Docker

---
By [Rahaf Bajabaa](https://github.com/Rahaf-Abdullah9090)
