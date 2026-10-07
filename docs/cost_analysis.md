
# Phase 2: Cost Analysis & Reasoning

## 1. Prototype Bill of Materials (BOM) & Budget Breakdown

This itemized budget covers the complete cost to build, wire, calibrate, and bench-test the working student prototype:

| Item | Cost Category | Source / Description | Unit Cost |
| :--- | :--- | :--- | :--- |
| **ESP32 Wi-Fi / BLE Microcontroller** | Hardware (Compute) | NodeMCU / DevKit 30-pin form factor | $7.50 |
| **HC-SR04 Ultrasonic Distance Sensor** | Hardware (Sensor) | 40 kHz acoustic transceiver pair | $3.50 |
| **SG90 9g Micro Servo Motor** | Hardware (Actuator) | Mechanical 0°–90° food dispenser sweep gate | $4.00 |
| **Piezo Buzzer & Status LEDs** | Hardware (Indicators) | 2.5 kHz audio transducer + 2 visual status LEDs | $2.50 |
| **Half-Size Breadboard & DuPont Jumper Wires** | Hardware (Wiring) | Solderless prototyping bus and connection leads | $5.50 |
| **Food Hopper, Chute & Mounting Brackets** | Materials | 3D-printed food-safe PLA plastic filament (~150g) | $15.00 |
| **5V 2A USB Wall Adapter & Micro-USB Cable** | Hardware (Power) | Continuous AC-to-DC utility line power supply | $8.00 |
| **Cloud MQTT Broker & Dashboard (Adafruit IO)** | Cloud Services | Free Tier (up to 30 data points/minute throttle) | $0.00 |
| **Assembly, Calibration, & Testing Labor** | Internal Labor | 8 technician bench hours @ $25.00/hr | $200.00 |
| **Total Estimated Prototype Cost** | | | **$246.00** |

---

## 2. Cost Category Summary

```text
┌──────────────────────────────────────────────┐
│ PROTOTYPE EXPENSE BY CATEGORY                │
├──────────────────────────────────────────────┤
│ Internal Technician Labor: $200.00  (81.3%)  │
│ Hardware Components:        $28.50  (11.6%)  │
│ Prototyping Materials:      $15.00   (6.1%)  │
│ Power Infrastructure:        $8.00   (3.3%)  │
│ Cloud Telemetry Services:    $0.00   (0.0%)  │
├──────────────────────────────────────────────┤
│ TOTAL:                     $246.00 (100.0%)  │
└──────────────────────────────────────────────┘