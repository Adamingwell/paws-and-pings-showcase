# Phase 4: Project Reflection

## 1. What Did You Learn?
* **Physical-to-Digital Edge Computing:** I learned how low-power microcontrollers like the ESP32 translate real-world physical phenomena—such as acoustic echo bounce times—into discrete digital variables that trigger hardware actuators and network payloads.
* **Local Autonomous Fault Tolerance:** I gained an understanding of high availability in IT system architecture[cite: 1]. Critical physical functions (dispensing scheduled meals) must run independently on the edge device’s local hardware clock rather than relying on a cloud server[cite: 1]. If the home Wi-Fi disconnects or external servers fail, the core system continues to operate reliably without starving the pet[cite: 1].
* **Lightweight Network Telemetry:** Working with the MQTT protocol demonstrated why publish-subscribe architectures with 2-byte header footprints are preferred over heavy HTTP/REST web requests for constrained embedded hardware operating on wireless networks[cite: 1].

---

## 2. What Was Harder Than Expected?
* **Human-Centered Design & Edge-Case Behavior:** The most challenging engineering hurdle was not wiring the breadboard, but designing the system around human living conditions[cite: 1]. In early planning, off-hours bowl raids triggered an audible alarm chirp regardless of time[cite: 1]. However, in real life, a loud buzzer sounding at 2:00 AM because a pet walked by creates an unacceptable user experience that leads owners to unplug the unit[cite: 1]. Designing and implementing an automated quiet-hours firmware window (Sleep Mode: 10:00 PM – 6:00 AM) that mutes the physical buzzer while preserving cloud telemetry required rethinking how software rules impact household quality of life[cite: 1].
* **Decoupling Physical Logic from Cloud Connectivity:** Ensuring that network connectivity code did not block microcontroller execution loops required careful state management so a lagging Wi-Fi handshake would never stall the motor timer or sensor polling[cite: 1].

---

## 3. What Would You Improve With More Time?
* **Digital Strain-Gauge Scale (Load Cell):** Integrate an HX711 analog-to-digital converter module connected to a strain-gauge load cell beneath the bowl to measure the exact gram weight of food dispensed and eaten[cite: 1]. This would provide veterinary-grade compliance data and detect when a pet is refusing to eat[cite: 1].
* **13.56 MHz RFID Collar Reader:** Add an RC522 RFID scanner adjacent to the bowl to detect passive microchip collar tags[cite: 1]. This would allow the feeder to differentiate between multiple household pets, unlocking the dispensing chute exclusively for an animal on a prescription diet while locking it against other pets[cite: 1].
* **Battery Backup Power Rail:** Design an onboard lithium-ion battery charging circuit (e.g., TP4056 module) with an automatic power-multiplexing switch, ensuring the device remains operational during domestic utility power outages.