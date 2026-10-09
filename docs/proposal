# Phase 1: Project Proposal

## Project Information
* **Project Title:** Paws & Pings: Automated Smart Pet Feeder and Intrusion Detection System[cite: 1]
* **Chosen Topic:** IoT, Hardware & Emerging Tech — *How Smart Devices Collect Data*[cite: 1]
* **Target Audience:** Pet Owners, Veterinary Clinicians, and Entry-Level IT Students/Technicians[cite: 1]

---

## 1. What Problem Does This Address?
Standard gravity pet feeders allow uncontrolled free-feeding, leading to pet overeating, obesity, feline diabetes, and gastrointestinal distress[cite: 1]. Conversely, manual scheduled feeding is difficult to maintain consistently around irregular work and commute schedules[cite: 1]. 

Existing commercial smart feeders address portion control but present major drawbacks: units routinely cost between $100 and $200, and several popular brands lock basic scheduling features behind $5/month cloud subscriptions[cite: 1]. Furthermore, if the manufacturer shuts down its proprietary cloud servers, the feeder becomes non-functional e-waste[cite: 1]. 

There is an immediate need for an open, reliable, cost-effective IoT solution that automates portion-controlled feedings while detecting and reporting off-hours food bowl intrusions without recurring fees[cite: 1].

---

## 2. Who Would Use This?
* **Pet Owners:** Individuals who need automated portion management and peace of mind while away from home, without being forced into monthly software subscriptions[cite: 1].
* **Veterinary Clinicians:** Medical staff seeking objective, verifiable compliance logs for animals placed on strict therapeutic or weight-loss diets[cite: 1].
* **IT Students & Technicians:** Learners studying how edge microcontrollers capture physical analog phenomena (acoustic echo timing), execute deterministic firmware logic, and stream telemetry to cloud message brokers over local Wi-Fi[cite: 1].

---

## 3. What Will You Build to Showcase It?
To demonstrate this concept clearly without requiring complex enterprise infrastructure, this showcase delivers:

1. **An End-to-End System Architecture Pipeline:** A visual flowchart tracing the complete data path from physical proximity detection, through edge microcontroller evaluation, across home 2.4 GHz Wi-Fi, to cloud MQTT brokers and mobile push notifications[cite: 1].
2. **A 3-State Firmware Logic Matrix:** A deterministic decision table detailing system operations across:
   * **Authorized Mealtime (e.g., 07:00 / 17:00):** Servo gate opens for 2.5 seconds (45g dispensed), status green LED illuminates, and `{"status": "FED"}` is logged[cite: 1].
   * **Daytime Raid Mode (06:00 – 22:00 Off-Hours):** Gate remains locked, an audible 2.5 kHz deterrent chime sounds, status red LED flashes, and `{"status": "DAY_RAID"}` is transmitted[cite: 1].
   * **Night Raid / Sleep Mode (22:00 – 06:00 Quiet Hours):** Gate remains locked, the audio chime is suppressed to avoid household sleep disturbance, status red LED illuminates, and a silent telemetry payload `{"status": "NIGHT_RAID"}` is logged[cite: 1].
3. **A Prototype Hardware Circuit Schematic & Pinout:** Mapping physical connections between an ESP32 microcontroller, an HC-SR04 ultrasonic distance sensor, an SG90 micro-servo motor, indicator LEDs, and a piezo buzzer[cite: 1].

---

## 4. Why Is This Useful and Important in the Real World?
In modern enterprise IT, physical automation and distributed telemetry are critical operational standards[cite: 1]:
* **Industrial Logistics & Fulfillment:** The same sensor-to-cloud pattern used in Paws & Pings operates conveyor diverter gates in facilities like Amazon fulfillment centers, where optical sensors detect parcel distance and pneumatic actuators sort packages into regional bins[cite: 1].
* **Physical Access Control:** Corporate badge turnstiles use this exact day-vs-night logic: allowing authorized entry during shift hours, while triggering silent security alerts if access is attempted after facility lockdown[cite: 1].
* **Edge Resilience:** The project proves an essential IT architectural principle: **fault tolerance**[cite: 1]. Critical physical actions (scheduled meals) run locally on the microcontroller's hardware clock even if the local network drops, ensuring the system remains safe and functional during internet outages[cite: 1].