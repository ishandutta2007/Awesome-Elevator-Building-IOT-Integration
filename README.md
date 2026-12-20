![Awesome Elevator & Building IoT Integration Banner](assets/banner.svg)

# 🏢 Awesome Elevator & Building IoT Integration

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Elevator-Building-IOT-Integration/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> **Curated List of Smart Elevator IoT SaaS Platforms & Open-Source Building Automation Projects**  
> *Focused on Predictive Maintenance, Real-Time Telemetry, BMS Integration & Self-Hosted Vertical Transportation*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Elevator & Building IoT Integration**. These tools connect elevators, escalators, and building management systems (BMS) to cloud and edge platforms—covering everything from OEM predictive maintenance suites that analyze real-time equipment data to open-source IoT frameworks, MQTT brokers, and time-series monitoring stacks.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Smart Elevator & Building IoT** market is valued at approximately **$18.2B–$26.8B in 2025** (projected to reach **$19.6B–$29.7B in 2026**), with pure IoT-in-elevator systems growing at a **12%–17% CAGR** ($4.2B+ in 2025). The sector is **heavily concentrated (oligopolistic)**—top OEMs including **Otis, KONE, Schindler, and TK Elevator** control over **40%–50%** of the global market due to proprietary controller ecosystems and strict passenger safety certifications—while **moderate fragmentation** exists in the third-party retrofit sensor, edge gateway, and open-source BMS integration layers.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company size (annual revenue or valuation, descending).*

| Platform | Company Size (Revenue / Valuation) | Key Features & Best For | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Siemens Building X](https://www.siemens.com/)** | ~$87.33B USD (€78.91B, FY25) | Open building operating platform with AI-assisted fault detection agent in Operations Manager and Space Manager analytics. | Annual/multi-year SaaS subscription (quote-based by sites, apps, and connected devices; also on AWS Marketplace). | 14-day short-term platform trial; up to 6-month single-site evaluation for select modules under master service agreements. |
| **[Schneider Electric EcoStruxure Building](https://www.se.com/)** | ~$45.43B USD (€40.15B, FY25) | Open IP-native building management backbone with analytics, failure prediction, energy efficiency, and remote cybersecurity monitoring. | Scalable "Pay As You Grow" enterprise licensing (foundational Server + WorkStation bundles start in the several-thousand-dollar range). | No public free trial for Building Operation (requires SmartX hardware); 42-day trial on select EcoStruxure engineering tools and partner demo licenses. |
| **[Honeywell Forge](https://www.honeywell.com/)** | $37.44B USD (FY25) | Hardware-agnostic AI building IoT platform serving 25,000+ customers and ~5.5M assets for self-optimizing buildings. | Enterprise SaaS (Essentials / Professional tiers, quote-based by assets/sites); Visitor & Contractor Management from ~$65/site/month. | No free trial for industrial/building IoT modules (guided demos only); 14-day free trial on select workplace apps (e.g., Visitor Management). |
| **[Johnson Controls OpenBlue](https://www.johnsoncontrols.com/)** | $23.60B USD (FY25) | AI-native building ecosystem with OBI Agentic AI, Energy & Comfort Intelligence, automated onboarding, and OpenBlue Airwall zero-trust security. | 1-year or 3-year enterprise cloud subscription (quote-based by portfolio size and modules). | No public free trial or free version (requires BMS/HVAC/IoT hardware integration); custom demos via JCI sales. |
| **[Otis ONE](https://www.otis.com/en/us/otis-one)** | $14.43B USD (FY25) | 24/7 real-time equipment status, remote intervention/rescue, predictive insights, and Otis Developer Portal API. Best for Otis equipment. | Bundled with Otis maintenance contracts (Prime, Plus, and Pro tiers; quote-based per elevator). | No public self-serve free trial (requires physical IoT hardware installation); free design consultations and quotes. |
| **[Schindler PORT](https://www.schindler.com/)** | ~$12.4B USD (CHF 10.95B, FY25) | Destination dispatch (PORT 4D), up to 30% faster travel times, ECO Mode (up to 40% energy savings), myPORT mobile access, and Schindler Colab. | Enterprise hardware + software project quote (varies by elevator cars, terminals, and access control scope). | No public free trial for physical installations; developer portal / CoLab API access available via enterprise partnership. |
| **[KONE 24/7 Connected Services](https://www.kone.com/en/services/24-7-connected-services/)** | ~$12.2B USD (€11.25B, FY25) | AI-powered 24/7 predictive monitoring, remote fault review, and KONE Online status updates across mixed-vendor portfolios. | Bundled with KONE Care maintenance packages (Standard, Advanced, and Premier tiers; quote-based per unit). | No public self-serve free trial (requires physical IoT sensor installation); free site evaluation and quote. |
| **[TK Elevator MAX](https://www.tkelevator.com/)** | ~$10.0B USD (€9.2B, FY24/25) | Azure IoT real-time predictive maintenance across 175,000+ units, OEM-agnostic support, and optional auto-dispatch. | Base MAX included at $0 extra with TKE maintenance agreement; MAX Plus and MAX Pro paid tiers (quote-based per unit). | Base MAX ($0 extra with maintenance agreement: web/mobile status & email alerts); no public self-serve trial for MAX Plus/Pro (custom demos via TKE). |
| **[Facilio](https://facilio.com/)** | ~$140M Valuation ($45M+ funding) | IoT and AI facilities optimization platform managing 20M+ sq.ft across 150+ commercial buildings, unifying siloed legacy systems. | Annual named-user subscription (Standard / Essential / Enterprise tiers; enterprise deployments typically start around ~$10,000+/year + one-time onboarding fee). | No self-serve free trial; guided "Test Drive" / proof-of-concept evaluation available via sales. |
| **[Mapped](https://mapped.com/)** | $40M+ Total Funding (Series B) | Building data & Physical AI platform with GraphQL API, ontology mapping, and Azure Event Hub / MQTT connectors for prototyping. | Starter $0/month; Pro (per-building or per-SQFT); A-La-Carte (monthly metered); Physical/Edge gateway from ~$250/month. | Free-forever Starter tier: $0/month, up to 5 buildings, Sandbox 2.0 access (5 simulated sites, ~5,400 equipment including 13 elevators). |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Ideal for building owners, facility managers, and developers seeking data sovereignty and self-hosted elevator/building IoT.*

- **[Home Assistant Core](https://github.com/home-assistant/core)** [![GitHub_Stars](https://img.shields.io/github/stars/home-assistant/core?style=social&color=white)](https://github.com/home-assistant/core/stargazers)  
  Open-source home and building automation platform with 2,500+ integrations, capable of orchestrating elevator telemetry, access control, and BMS workflows via MQTT and Modbus.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  The de facto open-source observability and time-series visualization platform—widely used to build live elevator floor-change, direction, fault, and traffic dashboards.

- **[InfluxDB](https://github.com/influxdata/influxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white)](https://github.com/influxdata/influxdb/stargazers)  
  High-performance open-source time-series database designed for high-frequency IoT sensor telemetry, elevator ride logs, and predictive maintenance metrics.

- **[Node-RED](https://github.com/node-red/node-red)** [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Low-code, event-driven visual programming tool for wiring together MQTT elevator topics, edge hardware, APIs, and time-series databases.

- **[ThingsBoard](https://github.com/thingsboard/thingsboard)** [![GitHub_Stars](https://img.shields.io/github/stars/thingsboard/thingsboard?style=social&color=white)](https://github.com/thingsboard/thingsboard/stargazers)  
  Open-source IoT platform for device management, data collection, rule-engine alerting, and multi-tenant smart-building visualization via MQTT, CoAP, and HTTP.

- **[Eclipse Mosquitto](https://github.com/eclipse/mosquitto)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse/mosquitto?style=social&color=white)](https://github.com/eclipse/mosquitto/stargazers)  
  Lightweight open-source MQTT message broker ideal for low-bandwidth, real-time elevator telemetry and edge-to-cloud pub/sub messaging.

- **[openHAB Core](https://github.com/openhab/openhab-core)** [![GitHub_Stars](https://img.shields.io/github/stars/openhab/openhab-core?style=social&color=white)](https://github.com/openhab/openhab-core/stargazers)  
  Vendor-agnostic open-source automation framework with bindings for KNX, Modbus, BACnet, and MQTT for building-wide orchestration.

- **[Eclipse VOLTTRON](https://github.com/VOLTTRON/volttron)** [![GitHub_Stars](https://img.shields.io/github/stars/VOLTTRON/volttron?style=social&color=white)](https://github.com/VOLTTRON/volttron/stargazers)  
  Distributed sensing and control software platform developed for smart buildings, HVAC, and grid-interactive building equipment integration.

- **[OGEMA](https://github.com/ogema/ogema)** [![GitHub_Stars](https://img.shields.io/github/stars/ogema/ogema?style=social&color=white)](https://github.com/ogema/ogema/stargazers)  
  Fraunhofer-built open-source framework for edge and cloud building management featuring standardized data models, directed resource graphs, and multi-level role-based security.

- **[MEETA (Multi Elevator ETA System)](https://github.com/Melihg0/IoT-Based-Multi-Elevator-ETA-System)** [![GitHub_Stars](https://img.shields.io/github/stars/Melihg0/IoT-Based-Multi-Elevator-ETA-System?style=social&color=white)](https://github.com/Melihg0/IoT-Based-Multi-Elevator-ETA-System/stargazers)  
  Complete open-source multi-elevator ETA prediction prototype using ESP32 hardware, MQTT (Mosquitto), Node-RED, InfluxDB, and Grafana in Docker.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or update entries in `README.md` (follow the existing table/list format).
3. Include: name, official link, concise description, and pricing/star details.
4. Submit a Pull Request with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Elevator IoT platforms handle real-time equipment data and potentially safety-critical control signals; **never rely solely on third-party monitoring for passenger safety**—OEM maintenance agreements and regulatory inspections remain mandatory.
- Always validate connectivity to elevator controllers against the manufacturer's API terms and local safety certifications.

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Elevator-Building-IOT-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Elevator-Building-IOT-Integration&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Elevator & Building IoT Integration**!  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new projects or updates
- 📢 **Sharing** it with fellow building automation and IoT developers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)
