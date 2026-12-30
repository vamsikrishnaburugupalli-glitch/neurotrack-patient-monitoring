# neurotrack-patient-monitoring
Team-developed embedded patient-monitoring prototype using GNSS tracking, LoRa communication, geofencing and caregiver alerts.

# 1. Project Overview
NeuroTrack is a prototype patient-monitoring system that uses GNSS position, LoRa wireless and geofencing to give location info and alerts to the caregiver.
There are 2 main units:
Patient Unit - collects the geo-location information and sends it wirelessly.
Caregiver Unit - receives this information and checks the distance from a defined point and shows the information via a dashboard.
# 2. Project Objectives
- To develop a Location based Patient Monitoring Prototype.
- Wireless communication between the patient and caregiver units.
- Geofencing for safety.
- Giving the caregiver information about the location and movement.
- Exploring Embedded Systems in Assisted Health Care.
# 3. System Architecture
- Patient Unit
- Arduino Uno
- L86 GNSS Module
- E220 LoRa Module
- This unit is responsible for gathering the location info and sending this info to the caregiver unit.
- Caregiver Unit
- LoRa Receiver
- ESP32 / ESP8266
  This unit is responsible for receiving the location info, checking the geofencing and showing the monitoring info on the dashboard.
# 4. Key Features
- GNSS Based Location Tracking
- This uses the geographical co-ordinates from the GNSS module to get an estimation of where the patient is.
- LoRa Wireless Comm.
- Used to pass on the location info. between the patient and caregiver unit.
- Three Level Geo-fencing
- Zone Distance from Ref pt
- SAFE 0-200m
- WARNING 200-500m
- EMERGENCY >500m
- Direction and Distance Info.
  Distance, direction and angle are worked out relative to some pre-defined ref. point.
- Caregiver Dashboard
  A localised monitor to show the patients position and their status.
# 5. Technologies Used
- Arduino Uno, ESP32, ESP8266, E220 LoRa, L86 GNSS
- Languages - Embedded C/C++
- Wireless Comm., Geo-fencing, Web Dashboard Dev.
# 6. Project Development
- This was a proto-type involving all the above aspects – hardware, comm. with GNSS, LoRa data transfer, geo-fence calcs and the dash-board dev.
- Involves the use of serial comm., module interfacing and receiving of wireless data.
# 7. Project Status
- This is an academic team project.
- This repo is to document the design and build.
- It is a proto-type and has not been clinically validated.
# 8. Future Improvements
- Better location accuracy.
- Add wearables.
- Cellular comms.
- More efficient power usage.
- Dash board improvements.
# 9. Project Information
- Project: NeuroTrack – Amnesia Patient Monitoring System
- Institution: Amrita Vishwa Vidyapeetham
- Project Type: Academic Team Project

---

Exploring embedded systems and wireless technologies for assistive healthcare.
