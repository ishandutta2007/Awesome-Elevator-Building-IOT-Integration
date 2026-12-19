# Awesome-Elevator-Building-IOT-Integration

## Top Elevator & Building IoT Integration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Predictive Maintenance, Real-Time Monitoring & Self-Hosted Building Automation*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Elevator & Building IoT Integration**. These tools connect elevators, escalators, and building systems to cloud and edge platforms—covering everything from OEM predictive maintenance suites that analyze real-time equipment data to open-source frameworks and IoT prototypes that bring transparency and control to vertical transportation.

**Examples** include Otis ONE, KONE 24/7 Connected Services, TK Elevator MAX, Schindler PORT, Honeywell Forge, Johnson Controls OpenBlue, Siemens Building X, Schneider Electric EcoStruxure, Mapped, and Facilio (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted elevator IoT, open-source building automation, and community-driven vertical transportation tooling—ideal for building owners, facility managers, and developers seeking data sovereignty and avoiding per-elevator SaaS subscription fees that compound across portfolios. The open-source landscape is genuinely functional: **OGEMA** provides a Fraunhofer-built framework for edge and cloud building management with multi-level security , **MEETA** demonstrates a complete multi-elevator ETA system using MQTT, Node-RED, InfluxDB, and Grafana , and **Facilio** offers an open IoT platform for real-time facilities optimization .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Otis ONE](https://www.otis.com/en/us/otis-one)**  
  **The most widely deployed OEM elevator IoT platform.** Connects elevators to the cloud for **real-time equipment status visibility (24/7)**, **remote intervention and rescue**, and **predictive insights**. **Three maintenance packages**: Prime (customer portal, eService data), Plus (VoIP in cab, real-time notifications, remote dispatching), Pro (voice/video in cab, customizable displays). **Otis Developer Portal** provides API access to integrate elevator performance data directly into your Building Management System [citation:7][citation:19]. Best for buildings with Otis equipment wanting OEM-native predictive maintenance.

- **[KONE 24/7 Connected Services](https://www.kone.com/en/services/24-7-connected-services/)**  
  **Predictive, remote, transparent elevator maintenance.** Digitally monitors elevators around the clock to identify developing service needs before unexpected shutdowns. **AI and connected data** help KONE technicians and help desk review faults remotely for faster troubleshooting. **KONE Online** gives property teams equipment status updates. Proven at scale: **KONE maintains 700 elevators and escalators for Swiss Federal Railways (CFF)** with two-thirds manufactured by other OEMs [citation:8]. Best for commercial properties wanting proactive maintenance across mixed-vendor portfolios.

- **[TK Elevator MAX](https://www.tkelevator.com/)**  
  **The industry's first real-time predictive maintenance solution.** Uses **Microsoft Azure IoT** to continuously collect elevator data, analyzed against **175,000+ MAX-connected elevators worldwide**. **AI directs technicians to precise maintenance**—claims **up to 50% reduction in equipment downtime**. **Three tiers**: MAX (free with maintenance agreement, web portal and mobile app), **MAX Plus** (real-time status, traffic statistics, failure alerts), **MAX Pro** (auto-dispatch on detected failures). Available on **any OEM equipment** [citation:9][citation:21]. Best for buildings wanting OEM-agnostic predictive maintenance with optional auto-dispatch.

- **[Schindler PORT](https://www.schindler.com/)**  
  **Transit management with destination dispatch.** **Schindler PORT 4D** optimizes travel times via smartphone app—reduces time to destination by **up to 30%** compared to conventional control, and lowers energy consumption by **up to 40%** with ECO Mode. **Schindler Colab** provides an open, secure, modular building integration toolbox for connecting Schindler digital services to BMS. **myPORT** enables mobile phone door unlock and elevator calls [citation:10]. Best for high-traffic buildings needing destination dispatch and tenant experience features.

- **[Honeywell Forge](https://www.honeywell.com/)**  
  **AI-powered industrial and building IoT platform with hardware-agnostic open architecture.** Connects different devices and systems, fusing AI with domain knowledge into an "intelligence layer." **Serves 25,000+ customers across 288,000+ sites**, managing ~5.5 million equipment assets. **Forge Smart Building** solutions drive "self-aware, self-optimizing, self-running" buildings [citation:11]. Best for enterprises wanting a proven, scalable building IoT platform with AI.

- **[Johnson Controls OpenBlue](https://www.johnsoncontrols.com/)**  
  **AI-native building ecosystem with agentic AI.** **Energy & Comfort Intelligence** (powered by Nantum AI) cuts airside energy use by **nearly 10%** without compromising comfort. **OBI Agentic AI** proactively surfaces insights, makes recommendations, and executes approved workflows with human-in-the-loop. **Automated onboarding** reduces implementation from months to days (up to 95% faster). **OpenBlue Airwall** zero-trust cybersecurity. Forrester study: **up to 155% ROI** [citation:12]. Best for facilities wanting AI-driven energy optimization and agentic operations.

- **[Siemens Building X](https://www.siemens.com/)**  
  **Open building operating platform with AI fault analysis.** **Building X Operations Manager** now includes an **Agent for fault detection**—users explore faults with AI-assisted analysis to understand likely root cause and resolution paths. **Space Manager** transforms occupancy, utilization, and environmental data into actionable insights for space planning. Forrester TEI study: **176% ROI**, payback in **under six months** [citation:13]. Best for organizations wanting open, scalable building operations with AI.

- **[Schneider Electric EcoStruxure Building](https://www.se.com/)**  
  **Open, collaborative IoT platform for smart buildings.** **Ethernet IP backbone** securely connects hardware, software, and services. **Analytics and services** personalize experiences, predict failures, reveal energy efficiency, and plan space usage. **Cybersecurity and resilience** with continuous remote monitoring. Scalable for any building size—hospitals, offices, campuses [citation:14]. Best for organizations wanting an open, IP-native building management backbone.

- **[Mapped](https://mapped.com/)**  
  **AI-powered building data platform with a unique ontology approach.** **Sandbox 2.0** provides **five live simulated sites** (warehouse, data center, airport, office building, retail store) with **~5,400 pieces of equipment** streaming real data—including **13 elevators in the office building**. **GraphQL API** enables real-time queries. **Destination connectors**: Azure Event Hub, MQTT, and integrations for Nuvolo, FAMIS 360, ENERGY STAR Portfolio Manager [citation:15]. Best for developers wanting to prototype building IoT applications without a real building.

- **[Facilio](https://facilio.com/)**  
  **IoT and AI platform for real-time facilities optimization.** Harnesses existing building automation to utilize performance data for predictive optimization. **20 million+ sq.ft managed across 150+ commercial buildings** globally. Focused on breaking down siloed legacy systems to create unified experiences for people, sustainability, and machines [citation:16]. Best for CRE owners wanting a modern, unified facilities management platform.

## Open-Source GitHub Projects

- **[OGEMA](https://github.com/ogema)**  
  **The most complete open-source framework for edge and cloud building management.** Developed by **Fraunhofer IIS** as a linkage platform for diverse communication technologies. **Runtime environment for local apps** runnable on various edge controllers or in the cloud. **Data mapped to standardized internal data types** for interoperability; **directed data graph** resource database can model physical building structure (floors, apartments, rooms). **Multi-level security concept** with role-based access rights and encrypted communication. **App concept** allows condition monitoring, visualization, and energy/load management apps with standardized interfaces [citation:17]. Best for organizations wanting a proven, security-conscious open-source framework for building IoT edge/cloud integration.

- **[MEETA (Multi Elevator ETA System)](https://github.com/Melihg0/IoT-Based-Multi-Elevator-ETA-System)**  
  **The most complete open-source multi-elevator ETA prediction prototype.** **ESP32 hardware** with Wi-Fi, MQTT, and OLED display for physical output. **Three elevators simulated**—one physical ESP32, two via local IoT server. **MQTT broker** collects instantaneous floor, direction, and active stop queue data; system dynamically calculates arrival times. **Node-RED** subscribes to `asansor/#` topic, processes data, transfers to **InfluxDB**; **Grafana** visualizes time-series data live (floor changes, movement history, elevator directions, active stop queues). **Docker-based deployment** for Mosquitto, Node-RED, InfluxDB, and Grafana [citation:18]. Best for developers wanting a working reference implementation for multi-elevator IoT integration.

- **[Facilio Open IoT Platform](https://github.com/facilio)**  
  **Open-source components of Facilio's IoT platform** for real-time facilities optimization. Connects people, sustainability, and machines in real-time. Best for organizations wanting to build on Facilio's open IoT foundation for building performance monitoring.

### Additional Strong Open-Source Options

- **Node-RED + InfluxDB + Grafana stack** — **The de facto open-source IoT stack for building monitoring**, demonstrated by MEETA [citation:18]. Node-RED handles MQTT ingestion and processing; InfluxDB stores time-series elevator data; Grafana visualizes live dashboards. Best as a composable foundation for custom elevator monitoring.
- **MQTT (Mosquitto)** — **Lightweight publish/subscribe protocol** ideal for elevator telemetry—low bandwidth, real-time, and widely supported by IoT edge devices [citation:18].
- **openHAB** and **Home Assistant** — **Open-source home/building automation platforms** that can integrate elevator systems via MQTT, Modbus, or custom bindings—not elevator-specific, but capable of building-wide orchestration.

**Frameworks for building custom systems**: Combine **OGEMA** for a security-conscious edge/cloud building framework , **MEETA** as a reference for multi-elevator ETA with MQTT/Node-RED/InfluxDB/Grafana , and **Node-RED + InfluxDB + Grafana** as the composable IoT stack for custom elevator monitoring dashboards.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Elevator IoT platforms handle real-time equipment data and potentially safety-critical control signals; **never rely solely on third-party monitoring for passenger safety**—OEM maintenance agreements and regulatory inspections remain mandatory. Connectivity to elevator controllers should be validated against the manufacturer's API terms and safety certifications.
- **Elevator IoT is dominated by OEM platforms, but open-source is viable for monitoring and ETA.** **Otis ONE, KONE 24/7, and TK Elevator MAX are OEM-native**—they provide deep integration with their own controllers and predictive models trained on global fleets [citation:7][citation:8][citation:9]. **TK Elevator MAX is notable for OEM-agnostic support**—it can monitor any brand of elevator [citation:9]. **Schindler PORT differentiates on destination dispatch**—30% faster time-to-destination and 40% energy savings with ECO Mode [citation:10]. **Honeywell Forge, JCI OpenBlue, Siemens Building X, and Schneider EcoStruxure are building-wide platforms** that include elevator integration as part of broader building management—not elevator-specific [citation:11][citation:12][citation:13]. **Mapped's Sandbox provides a unique free sandbox** with simulated elevator data for prototyping [citation:15]. **Open-source options are genuinely functional for monitoring**: OGEMA provides a Fraunhofer-built framework with security and app concepts [citation:17], MEETA demonstrates a complete multi-elevator ETA system with MQTT and Grafana [citation:18]. **Validate whether you need OEM-native predictive maintenance (Otis, KONE, TKE), building-wide IoT (Honeywell, JCI, Siemens), or open-source monitoring (OGEMA, MEETA)** before committing.

---

**Made for building owners, facility managers, and developers building vertical transportation IoT infrastructure.**  
Let's make elevator and building IoT integration more open, transparent, and predictive.
