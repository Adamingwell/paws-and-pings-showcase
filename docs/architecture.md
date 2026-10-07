# Phase 3: System Architecture & Technical Specifications

## 1. System Pipeline Overview
The Paws & Pings feeder operates on the foundational three-stage IoT paradigm: **Sense**, **Decide**, and **Act**.

```mermaid
flowchart TD
    subgraph Physical [Physical Environment]
        Pet([Pet Enters Detection Zone <10 cm])
    end

    subgraph Edge [Edge Hardware Layer - ESP32]
        Sensor[HC-SR04 Ultrasonic Distance Sensor]
        MCU{ESP32 Edge Microcontroller}
        Servo[SG90 Micro Servo: Dispenser Gate]
        Buzzer[Piezo Buzzer: Audio Deterrent]
        LED_G[Green Status LED: Authorized Feed]
        LED_R[Red Status LED: Raid Warning]
    end

    subgraph Network [Local & Cloud Network Layer]
        Router[Local 2.4 GHz Wi-Fi Access Point]
        MQTT[Adafruit IO Cloud MQTT Broker]
    end

    subgraph UI [User Interface Layer]
        Phone[Owner Smartphone: Push Notification]
        Dash[Web Dashboard: Telemetry History]
    end

    Pet -->|Acoustic Echo Reflection| Sensor
    Sensor -->|Pulse Timing in Microseconds| MCU

    MCU -->|Rule 1: Meal Window Match| Servo
    MCU -->|Rule 1: Meal Window Match| LED_G
    MCU -->|Rule 2: Daytime Raid Window| Buzzer
    MCU -->|Rule 2: Daytime Raid Window| LED_R
    MCU -->|Rule 3: Night Quiet Window| LED_R

    Servo -->|Dispense 45g Kibble Portion| Physical

    MCU -->|Lightweight Telemetry Ping| Router
    Router -->|TLS / MQTTS Over Port 8883| MQTT

    MQTT -->|Webhook Dispatch| Phone
    MQTT -->|Real-Time Topic Feed| Dash