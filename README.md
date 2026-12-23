# Awesome-L3-L4-Network-Traffic-Analytics

# Top L3/L4 Network Traffic Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Flow Analysis, Packet Forensics & Self-Hosted Traffic Observability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **L3/L4 Network Traffic Analytics**. These tools analyze network-layer (IP, ICMP) and transport-layer (TCP, UDP) traffic—flow records, packet captures, and session metadata—to answer who is talking to whom, how much bandwidth is being consumed, where bottlenecks exist, and whether traffic patterns indicate compromise or misconfiguration.

**Examples** include Cloudflare Network Analytics, Kentik, ThousandEyes, ExtraHop, SolarWinds NPM, NetScout, Datadog NPM, LogicMonitor, Auvik, Plixer Scrutinizer, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the flow-collection and analysis layers**, though the tools solve different problems. **Akvorado** is the most complete open-source flow analyzer—receives NetFlow/IPFIX/sFlow, enriches with ASN and GeoIP, stores in ClickHouse, and presents a Sankey diagram web UI . **GoFlow2** provides a high-performance collector in Go for NetFlow v5/v9, IPFIX, and sFlow—the foundation for building custom pipelines . **vFlow** offers a scalable collector with Kafka/NSQ/NATS output . **ntopng** combines flow collection with deep packet inspection (nDPI) and an on-prem AI analyst . The gap versus SaaS is **managed scale and packet-level forensics**—ExtraHop and NetScout provide deep packet inspection with Smart Data metadata , while open-source flow collectors analyze records, not raw packets.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Kentik](https://www.kentik.com/)**  
  **Network intelligence platform** with flow analysis, synthetic monitoring, cloud visibility, and DDoS protection . **Pricing**: **Pro/Premier editions from $2,000/month billed annually** ($24,000/year)—annual contracts only . **Features**: Kentik Core (network, traffic, device, capacity, data exploration), Kentik NMS (interface statistics, streaming telemetry), Kentik Synthetics (synthetic performance), Kentik Cloud (cloud and hybrid), Kentik Protect (DDoS detection), Kentik Edge (peering and traffic engineering) . **Retention**: 120 days traffic visibility, 45 days forensic data . **Best for**: network teams wanting flow analysis with synthetic monitoring and cloud visibility in one platform.

- **[ThousandEyes (Cisco)](https://www.thousandeyes.com/)**  
  **Synthetic monitoring and network intelligence**—Network & App Synthetics, Endpoint Experience, Internet Insights, Cloud Insights, Traffic Insights . **Pricing**: annual subscription based on visibility needs—**test units** calculated from number, type, and frequency of monitoring tests; **FPS** (flows per second) calculated as a percentage of synthetic test units . **Traffic Insights**: detailed visibility into network traffic at enterprise locations—correlates synthetic and traffic data for faster root cause . **Best for**: enterprises needing global synthetic monitoring with traffic visibility at enterprise locations.

- **[ExtraHop](https://www.extrahop.com/)**  
  **Network performance monitoring and detection/response**—**packet sensors** capture, store, and analyze metric data about network traffic . **Data depths**: **metrics** (aggregated observations), **records** (structured transaction/metadata), and **packets** (raw data) . **Smart Sensor**: browser-based interface with top-down and bottom-up investigation workflows; **REST API** and **Trigger API** (JavaScript) for customization . **Coverage**: L2–L7 visibility—network performance monitoring and network detection and response . **Best for**: security and network teams needing packet-level forensics with deep transaction metadata.

- **[SolarWinds Observability Self-Hosted (SWOSH)](https://www.solarwinds.com/)**  
  **Node-based licensing with extensive network monitoring modules**—**Essentials at ~£6/node/month**, **Advanced at £10/node/month**, **Premier at £13/node/month** . **Modules included**: NPM (Network Performance Monitor), Log Analyzer, SAM (Server & Application Monitor), IPAM, VNQM (VoIP & Network Quality Manager), UDT (User Device Tracker) in Essentials; **Advanced adds NCM, NTA (NetFlow Traffic Monitor), VMAN, SCM, and ML-powered anomaly alerting** . **NetPath**: hop-by-hop maps with latency and packet loss . **NTA**: automatically picks up NetFlow feeds and provides detailed application views . **Best for**: organizations wanting node-based licensing with broad monitoring module coverage—accepting separately purchased SQL Server host.

- **[NetScout](https://www.netscout.com/)**  
  **Adaptive Service Intelligence (ASI) technology**—creates **Smart Data** from deep packet inspection (DPI) . **Four-layer data pyramid**: Packets (stored, indexed, compressed), Sessions (DNS requests, login attempts, HTTP URLs, TLS/SSL handshakes), Conversations (who is talking to whom on what protocol), and **Smart Data** (alerts, workflows, trends, graphs) . **Real-time processing**: data processed at instrumentation layer—only key metrics and metadata passed to server layer . **AIOps-ready**: exports curated data to data lake or AIOps solution . **Best for**: large enterprises and federal agencies needing packet-derived Smart Data for performance and security.

- **[Datadog NPM](https://www.datadoghq.com/)**  
  **Cloud-native network monitoring**—deep visibility into which services are talking, where bottlenecks are, and how traffic flows . **Pricing**: **Network Performance from $5 per host/month** (annual billing)—includes network traffic analysis, flow monitoring, and device health . **Capabilities**: drill down to individual connections, monitor bandwidth usage, set alerts for unusual activity . **Integrations**: 850+ services and devices . **Best for**: cloud-native IT and DevOps teams needing unified network monitoring with broad integrations—accepting high data ingestion costs and complexity.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Automated network monitoring with AIOps**—agentless collector, automated resource discovery, and built-in AIOps . **Flow protocols**: SNMP, jFlow, NetFlow, sFlow, WMI, NBAR2, IPFIX . **Features**: auto-generated topology mapping, dynamic thresholds, root cause analysis, anomaly detection, forecasting . **Best for**: hybrid infrastructure teams wanting automated discovery and AIOps-driven network monitoring.

- **[Auvik](https://www.auvik.com/)**  
  **Cloud-based network management with per-device pricing**—two tiers: **Basic** and **Core** (adds flow monitoring, ML-powered application visibility, centralized syslog, unified troubleshooting dashboards) . **Device categories**: network devices (priced highest), infrastructure devices, edge devices . **Volume pricing**: more devices = lower per-device cost . **Example**: small business Core tier with 5 network devices + 5 servers + 100 workstations = **~$315/month** . **Best for**: MSPs and IT teams wanting per-device network monitoring with automatic server/endpoint inclusion.

- **[Plixer Scrutinizer](https://www.plixer.com/)**  
  **NetFlow analyzer and collector**—analyzes raw NetFlow data into operational intelligence . **Real-time monitoring**: continuous flow analysis, instant detection of spikes and drops . **Analytics**: behavioral baselines, detection of suspicious traffic patterns, performance optimization insights . **Scalability**: high-volume flow ingestion without degradation . **Best for**: network and security teams wanting NetFlow-based visibility with behavioral analytics.

- **[Cloudflare Network Analytics](https://www.cloudflare.com/)**  
  **Web performance and security analytics**—tracks metrics across all domains without impacting site speed . **GraphQL Analytics API** for custom dashboards and virtual data warehouse queries . **Use cases**: DNS Analytics, Firewall Analytics, Load Balancing Analytics . **Pricing**: Free ($0), Pro ($20/year or $25/month), Business ($200/year or $250/month), Enterprise custom . **Best for**: Cloudflare customers wanting traffic and security analytics within the Cloudflare ecosystem.

## Open-Source GitHub Projects

- **[Akvorado](https://github.com/akvorado/akvorado)**  
  **Open-source NetFlow/IPFIX/sFlow collector, enricher, and visualizer**—receives flow data from routers, enriches with **ASN and geolocation lookups**, stores in **ClickHouse**, and presents a **Sankey diagram web UI** showing traffic by source ASN, destination ASN, IP version, port, and more . **Deployment**: Docker Compose quickstart handles ClickHouse, Kafka, and Akvorado service; runs on SOHO-scale hardware (AMD Ryzen 5, 32GB RAM, 1TB SSD) . **Prerequisites**: SNMP enabled on router (for interface names), NetFlow v9/IPFIX export configured . **Best for**: network engineers wanting self-hosted flow analysis with real-time visualization—accepting ClickHouse operational ownership.

- **[GoFlow2](https://github.com/netsampler/goflow2)**  
  **NetFlow/IPFIX/sFlow collector in Go**—gathers network information (IP, interfaces, routers) from flow protocols and serializes in a common format . **Protocols**: NetFlow v5, IPFIX/NetFlow v9 (sampling rate from Option Data Set), sFlow v5 . **Modularity**: decoder converts payload into structure; out-of-box protobuf and raw producers; build custom collectors by replacing parts . **Limitations**: **storage, transport, enrichment, graphing, alerting are not provided**—you build the pipeline . **Best for**: teams needing a high-performance flow collector as the foundation for custom analytics pipelines—accepting that aggregation and visualization must be built separately.

- **[vFlow](https://github.com/EdgeCast/vflow)**  
  **High-performance, scalable IPFIX/sFlow/NetFlow collector** in pure Go . **Protocols**: IPFIX RFC7011, sFlow v5 raw header/counters, NetFlow v5 and v9 . **Outputs**: Apache Kafka, NSQ, NATS; replicate IPFIX and sFlow to third-party collectors . **Monitoring**: Prometheus and RESTful APIs . **Decoded data**: sFlow raw header L2/L3/L4, NetFlow v5 fields . **Best for**: teams wanting a scalable collector with message queue output for downstream processing—accepting Kafka/NSQ/NATS dependency.

- **[ntopng](https://github.com/ntop/ntopng)**  
  **AI-powered network monitoring and traffic analysis**—traffic analysis, NetFlow collection, **deep packet inspection (nDPI)**, and an **on-prem AI analyst** in one console . **nDPI**: recognizes **450+ protocols**—sees Teams and Netflix, not just port 443, plus TLS, JA4, and DNS metadata . **Flow collection**: NetFlow, sFlow, IPFIX into ClickHouse for historical charts . **AI analyst**: ask in plain language and get charts, root causes, and evidence log—all computed on-prem, no traffic sent to cloud . **Community edition**: free and open source (GPLv3) with real-time visibility, L7 detection, and alerts . **Scale**: 10–100 Gbit with PF_RING and nProbe Cento . **Best for**: teams wanting flow collection + DPI + on-prem AI analysis in one self-hosted tool.

### Additional Strong Open-Source Options

- **nProbe** — NetFlow/sFlow/IPFIX collector and probe—forwards flows to ntopng or other collectors . **Best for**: high-speed flow collection with PF_RING acceleration.
- **n2disk** — Packet capture to disk at high speeds—pulls exact packets for forensic analysis . **Best for**: packet-level forensics alongside flow analysis.

**Frameworks for building custom systems**: For **flow analysis with real-time Sankey visualization**, **Akvorado** provides NetFlow/IPFIX/sFlow collection, ASN/GeoIP enrichment, ClickHouse storage, and web UI . For **a high-performance collector foundation**, **GoFlow2** handles NetFlow v5/v9, IPFIX, and sFlow—leaving storage and graphing to you . For **scalable collection with message queue output**, **vFlow** produces to Kafka/NSQ/NATS . For **flow collection plus deep packet inspection with on-prem AI**, **ntopng** combines nDPI protocol detection, ClickHouse flow storage, and an AI analyst . **No open-source project matches ExtraHop's packet-level forensics with Smart Data** or **NetScout's ASI technology**—those are commercial deep packet inspection platforms .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Flow analysis vs. packet forensics are distinct**: Akvorado, GoFlow2, vFlow, and ntopng analyze **flow records** (NetFlow/IPFIX/sFlow)—metadata about traffic, not raw packets . ExtraHop and NetScout provide **packet-level forensics**—deep packet inspection that captures raw traffic and derives Smart Data . These solve different problems and are often combined.
- **GoFlow2 is a collector only**: It explicitly states **storage, transport, enrichment, graphing, and alerting are not provided**—you must build the analytics pipeline around it . Akvorado is the complete stack (collector + enricher + ClickHouse + UI) .
- **Akvorado requires SNMP for interface names**: Without SNMP enabled on the router, you see interface indices rather than meaningful labels like "WAN" or "ether1" . Configure SNMPv2c read-only community on your exporter before deploying.
- **Kentik requires annual contracts**: The $2,000/month Pro edition is **billed annually** ($24,000/year)—no monthly option . Retention is **120 days traffic visibility and 45 days forensic data** .
- **SolarWinds SWOSH requires a separately purchased SQL Server host**: The node-based licensing is simple (~£6–£13/node/month), but the database host is an additional cost .
- **Datadog NPM costs scale with hosts**: Network Performance starts at **$5 per host/month** (annual), but log ingestion and APM costs add up quickly for large environments .

---

**Made for network engineers, SREs, and security teams evaluating L3/L4 traffic analytics and flow observability infrastructure.**  
Let's make traffic analytics choices more open, flow-aware, and honestly scoped.
