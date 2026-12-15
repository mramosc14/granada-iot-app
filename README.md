# Granada SensorOps

Interactive prototype and technical documentation for a field-support tool aimed at predictive maintenance of urban IoT sensors in **Granada, Spain**, created for **Challenge #46 (Innovation & IoT)** at the *Líderes Digitales Universitarios* competition (6th place).

## Overview

Urban IoT nodes (such as Low Emission Zone parking, air quality, and waste container sensors) can experience battery drain anomalies or failures due to moisture, water ingress after rain, or connectivity issues. **Granada SensorOps** explores centralizing node status on a map to help field technicians prioritize inspections before a sensor goes offline.

## Repository Contents

* **Interactive web prototype (`appSensorOps.html`):** Simulated mobile interface with three screens:
  1. Sensor type and Granada district/zone selection.
  2. Interactive map displaying color-coded nodes by operational status.
  3. Sensor detail view with battery voltage, discharge rate ($\Delta V/\Delta t$), signal level (`RSSI`), diagnostic note, and work-order action.
* **LaTeX files (`.tex`):** Technical framing, system architecture, data flow, decision logic, and Beamer slides (in Spanish, matching the competition context).

## How to Run the Prototype

1. Download or clone the repository.
2. Open `appSensorOps.html` in any modern web browser.

## Notes & Limitations

* **Simulated data:** Telemetry readings, node statuses, and reported figures come from a simulated dataset built for demonstration and conceptual validation (with a 15-minute *Keep-Alive* reporting interval in the design).
* **Classification logic:** Uses battery voltage, discharge rate ($\Delta V/\Delta t$), and signal quality to categorize nodes into healthy, warning, or critical states.

## Author

**María Ramos Calderón**
