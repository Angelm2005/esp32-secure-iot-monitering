# ESP32 Secure IoT Environment Monitoring System

IoT project demonstrating sensor integration, MQTT ccommuniation, and security practices.

# Project Overview
Multi-phase project starting from basic sensor monitoring to secure cloud-connected IoT system.

**Skills Demonstrated**
- Embedded Systems (ESP32, Arduino IDE, C++)
- Sensor Integration (DHT22, BMP280, PIR)
- MQTT Protocol (Mosquitto Broker)
- Security (TLS encryption, certificate management) 
- Cloud Development (AWS/Azure)
- Formal Documentation (SRD, SDD, Test plans)

## Hardware
- ESP32-WROOM-32E
- DHT22 Temperature/Humidity Sensor
- 0.96" OLED Display (128x64, I2C) 
- [Phase 2+] BMP280, PIR Motion Sensor

## Project Phases

### Phase 1: Local Sensor Display - Current
- Read DHT22 Sensor
- Display Temperature/Humidity readings on OLED display
- Error handling
- **Docs** [SRD v1.1](docs/SRD_v1.1.md)

### Phase 2: MQTT Local Network - In Progess
- MQTT broker on local network
- Publish sensor data
- **Docs** coming soon

### Phase 3: Secure MQTT - Planned
- TLS encryption 
- certified-based authenticaiton

### Phase 4: Cloud Deployment
- AWS IoT Core / Azure IoT Hub

## Photos

## How to Run

## Documentation
- [Software Requirements (SRD)](docs/SRD_v1.1.md)
- [Design Documend (SDD)](docs/SDD_v1.1.md) - Coming Soon


