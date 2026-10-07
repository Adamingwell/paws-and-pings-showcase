# 🐾 Paws & Pings: Automated Smart Pet Feeder & Intrusion Detection System

[![IT Pathway Capstone](https://img.shields.io/badge/Course-IT%20Pathway%20Capstone-blue)](#)
[![Hardware-ESP32](https://img.shields.io/badge/Hardware-ESP32%20Microcontroller-green)](#)
[![Protocol-MQTT](https://img.shields.io/badge/Protocol-MQTT-orange)](#)
[![Status-Showcase%20Ready](https://img.shields.io/badge/Status-Showcase%20Ready-brightgreen)](#)

> **Final Project Showcase: Propose • Build • Explain**  
> *An Internet of Things (IoT) prototype demonstrating edge computing, scheduled mechanical dispensing, multi-mode behavioral deterrence, and cloud telemetry.*

---

## 📋 Executive Summary

Traditional gravity pet feeders allow uncontrolled free-feeding, leading to pet obesity and digestive health issues. While commercial smart feeders address this, they typically cost upwards of $150 and often lock basic scheduling behind recurring monthly subscriptions.

**Paws & Pings** is an open, cost-effective IoT system built using an ESP32 microcontroller, an acoustic ultrasonic distance sensor, and an SG90 micro-servo actuator. The system dispenses portion-controlled meals based on a local hardware clock, logs telemetry to the cloud via MQTT over Wi-Fi, and enforces a **3-State Firmware Logic** that actively deters daytime bowl raiding while maintaining zero-disturbance quiet hours at night.

---

## 🎯 Target Audience

* **Pet Owners:** Requiring reliable, automated portion control without recurring subscription fees.
* **Veterinary Clinicians:** Seeking objective meal compliance logs for animals on strict weight-management diets.
* **IT Students & Technicians:** Exploring how physical edge sensors interface with microcontrollers and relay telemetry across local networks to cloud endpoints.

---

## 🏗️ System Architecture & Data Pipeline

The device follows the core IoT lifecycle: **Sense**, **Decide**, and **Act**.

```mermaid
flowchart TD
    subgraph Physical [Physical Environment]
        Pet([Pet Approaches Bowl <10cm])
    end

    subgraph Edge [Edge Hardware Layer - ESP32]
        Sensor[HC-SR04 Ultrasonic Distance Sensor]
        MCU{ESP32 Logic Controller}
        Servo[SG90 Servo Motor: Gate Actuator]
        Buzzer[Piezo Buzzer: Audio Deterrent]
        LED[Status LEDs: Green / Red]
    end

    subgraph Network [Network & Cloud Layer]
        Router[Local 2.4 GHz Wi-Fi Router]
        MQTT[Adafruit IO Cloud MQTT Broker]
    end

    subgraph User [User Interface Layer]
        Phone[Owner Smartphone: Push Alert]
        Dash[Web Telemetry Dashboard]
    end

    Pet -->|Acoustic Echo Return| Sensor
    Sensor -->|Pulse Microseconds| MCU

    MCU -->|Condition 1: Meal Window| Servo
    MCU -->|Condition 2: Day Raid| Buzzer
    MCU -->|Condition 2: Day Raid| LED
    MCU -->|Condition 3: Night Raid| LED

    Servo -->|Dispense 45g Meal| Physical

    MCU -->|Lightweight Telemetry Ping| Router
    Router -->|TLS / MQTTS Port 8883| MQTT

    MQTT -->|Webhook Trigger| Phone
    MQTT -->|Live Stream| Dash
