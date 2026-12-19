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

| Platform | Key Features & Best For | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Otis ONE](https://www.otis.com/en/us/otis-one)** | 24/7 real-time equipment status, remote intervention/rescue, predictive insights, and Otis Developer Portal API. Best for buildings with Otis equipment wanting OEM-native predictive maintenance. | Bundled with Otis maintenance contracts (Prime, Plus, and Pro tiers; quote-based per elevator). | No public self-serve free trial (requires physical IoT hardware installation); free design consultations and quotes. |
| **[KONE 24/7 Connected Services](https://www.kone.com/en/services/24-7-connected-services/)** | AI-powered 24/7 predictive monitoring, remote fault review, and KONE Online status updates across mixed-vendor portfolios. | Bundled with KONE Care maintenance packages (Standard, Advanced, and Premier tiers; quote-based per unit). | No public self-serve free trial (requires physical IoT sensor installation); free site evaluation and quote. |
| **[TK Elevator MAX](https://www.tkelevator.com/)** | Azure IoT real-time predictive maintenance across 175,000+ units, OEM-agnostic support, and optional auto-dispatch. | Base MAX included at $0 extra with TKE maintenance agreement; MAX Plus and MAX Pro paid tiers (quote-based per unit). | Base MAX ($0 extra with maintenance agreement: web/mobile status & email alerts); no public self-serve trial for MAX Plus/Pro (custom demos via TKE). |
| **[Schindler PORT](https://www.schindler.com/)** | Destination dispatch (PORT 4D), up to 30% faster travel times, ECO Mode (up to 40% energy savings), myPORT mobile access, and Schindler Colab toolbox. | Enterprise hardware + software project quote (varies by elevator cars, terminals, and access control scope). | No public free trial for physical installations; developer portal / CoLab API access available via enterprise partnership. |
| **[Honeywell Forge](https://www.honeywell.com/)** | Hardware-agnostic AI building IoT platform serving 25,000+ customers and ~5.5M assets for self-optimizing buildings. | Enterprise SaaS (Essentials / Professional tiers, quote-based by assets/sites); Visitor & Contractor Management from ~$65/site/month. | No free trial for industrial/building IoT modules (guided demos only); 14-day free trial on select workplace apps (e.g., Visitor Management). |
| **[Johnson Controls OpenBlue](https://www.johnsoncontrols.com/)** | AI-native building ecosystem with OBI Agentic AI, Energy & Comfort Intelligence, automated onboarding, and OpenBlue Airwall zero-trust security. | 1-year or 3-year enterprise cloud subscription (quote-based by portfolio size and modules). | No public free trial or free version (requires BMS/HVAC/IoT hardware integration); custom demos via JCI sales. |
| **[Siemens Building X](https://www.siemens.com/)** | Open building operating platform with AI-assisted fault detection agent in Operations Manager and Space Manager analytics. | Annual/multi-year SaaS subscription (quote-based by sites, apps, and connected devices; also on AWS Marketplace). | 14-day short-term platform trial; up to 6-month single-site evaluation for select modules under master service agreements. |
| **[Schneider Electric EcoStruxure Building](https://www.se.com/)** | Open IP-native building management backbone with analytics, failure prediction, energy efficiency, and remote cybersecurity monitoring. | Scalable "Pay As You Grow" enterprise licensing (foundational Server + WorkStation bundles start in the several-thousand-dollar range). | No public free trial for Building Operation (requires SmartX hardware); 42-day trial on select EcoStruxure engineering tools and partner demo licenses. |
| **[Mapped](https://mapped.com/)** | Building data & Physical AI platform with GraphQL API, ontology mapping, and Azure Event Hub / MQTT connectors. Best for prototyping without a real building. | Starter $0/month; Pro (per-building or per-SQFT); A-La-Carte (monthly metered); Physical/Edge gateway from ~$250/month. | Free-forever Starter tier: $0/month, up to 5 buildings, Sandbox 2.0 access (5 simulated sites, ~5,400 equipment including 13 elevators). |
| **[Facilio](https://facilio.com/)** | IoT and AI facilities optimization platform managing 20M+ sq.ft across 150+ commercial buildings, unifying siloed legacy systems. | Annual named-user subscription (Standard / Essential / Enterprise tiers; enterprise deployments typically start around ~$10,000+/year + one-time onboarding fee). | No self-serve free trial; guided "Test Drive" / proof-of-concept evaluation available via sales. |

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
