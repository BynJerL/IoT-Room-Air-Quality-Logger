# IoT Room Air Quality Logger
![Cover](./assets/cover.png)<br>
*Note: This repository contains the system architecture and design documentation for the IoT Room Air Quality Logger. The firmware and backend source code are kept in a private repository.*


## Tech Stacks
- **Hardware & Firmware**: ``Embedded C++ (Arduino), ESP32, Embedded Peripheral Integration``
- **​Networking & Protocols**: ``HTTP/MQTT, REST API``
- **​Cloud & Backend**: ``Firebase Realtime Database (NoSQL)``
- **​Frontend & Visualization**: ``HTML, CSS, JavaScript, Python (Matplotlib)``
- **Integrations & DevOps**: ``Python (Telegram Bot), Linux (Armbian), GitHub``
- **Mechanical Design**: ``3D Design & Printing (Tinkercad & Bambu Lab) ``

## About the project
This is an IoT air quality monitoring system built as an integral component of my home lab. The project originated from a need to track indoor humidity levels more effectively; earlier sensor lacked database connectivity, making long-term data analysis difficult. By logging environmental metrics in real time, this system enables historical trend analysis and serves as the foundation for automated responses to air quality issues.

## Architecture
![Device](./architecture-diagram/device.png)
![Netowrk](./architecture-diagram/network.png)

## Key Features
- **Comprehensive Environmental & System Monitoring**: Tracks temperature, humidity, barometric pressure, TVOC, eCO₂, and ambient light, alongside device heartbeat status and network telemetry (RSSI and upload latency). 
- **Configurable Network Connectivity**: Supports adjustable local network settings for flexible deployment.
- **Cloud Database Integration**: Streams sensor readings directly to Firebase Realtime Database for persistent storage.
- **Real-Time Local Dashboard**: Displays live readings and interactive trend graphs covering the past hour of measurements.
- **Home Lab API & Alerts**: Exposes a local API for home network integration, currently connected to a Telegram bot that dispatches automated air quality alerts.

## Project Milestones
- Successfully established reliable data transmission to Firebase Realtime Database.
- Verified continuous, stable operation for over a week. 
- Integrated the device with the home lab's automated Telegram alert system.

_This project is actively maintained and intended for long-term deployment, with ongoing updates planned._

## License & Attribution

[![License: CC BY 4.0](https://licensebuttons.net/d/cc.png)](https://creativecommons.org)

This architecture and documentation are licensed under the **Creative Commons Attribution 4.0 International License ([CC BY 4.0](https://creativecommons.org))**.

### What You Can Do
* **Share & Adapt:** You are free to fork, copy, reference, and build upon this IoT architecture for any purpose (including commercial projects), provided you give proper credit.
* **No Additional Restrictions:** You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

### How to Credit
If you use, fork, or reference this architecture in your project, article, or portfolio, **you must give appropriate credit** by including:
1. My name (**Bryan Jeremias Legihono**)
2. A direct link back to this original repository (**https://github.com/BynJerL/IoT-Room-Air-Quality-Logger**)
3. A note indicating if any changes were made

**Example attribution:**
> *IoT Architecture adapted from "[IoT Room Air Quality Logger](https://github.com/BynJerL/IoT-Room-Air-Quality-Logger)" by [Bryan Jeremias Legihono](https://github.com/BynJerL), licensed under [CC BY 4.0](https://creativecommons.org).*

---

**Author:** Bryan Jeremias Legihono  
**GitHub:** https://github.com/BynJerL


## Related Link
- **[Kaggle](https://www.kaggle.com/datasets/bynjerl/iot-room-air-quality-logger-data)** <-- Click here
- **[Short Demo](https://youtube.com/shorts/UqmrXD-Uc_4)** <-- Click here