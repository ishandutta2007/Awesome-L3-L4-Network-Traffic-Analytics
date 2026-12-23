# Awesome-L3-L4-Network-Traffic-Analytics

![Banner](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

## 🌟 Top L3/L4 Network Traffic Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Flow Analysis, Packet Forensics & Self-Hosted Traffic Observability*  

**Last updated: March 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **L3/L4 Network Traffic Analytics**. These tools analyze network-layer (IP, ICMP) and transport-layer (TCP, UDP) traffic—flow records, packet captures, and session metadata—to answer who is talking to whom, how much bandwidth is being consumed, where bottlenecks exist, and whether traffic patterns indicate compromise or misconfiguration.

**Examples** include Cloudflare Network Analytics, Kentik, ThousandEyes, ExtraHop, SolarWinds NPM, NetScout, Datadog NPM, LogicMonitor, Auvik, Plixer Scrutinizer, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the flow-collection and analysis layers**, though the tools solve different problems. **Akvorado** is the most complete open-source flow analyzer—receives NetFlow/IPFIX/sFlow, enriches with ASN and GeoIP, stores in ClickHouse, and presents a Sankey diagram web UI. **GoFlow2** provides a high-performance collector in Go for NetFlow v5/v9, IPFIX, and sFlow—the foundation for building custom pipelines. **vFlow** offers a scalable collector with Kafka/NSQ/NATS output. **ntopng** combines flow collection with deep packet inspection (nDPI) and an on-prem AI analyst. The gap versus SaaS is **managed scale and packet-level forensics**—ExtraHop and NetScout provide deep packet inspection with Smart Data metadata, while open-source flow collectors analyze records, not raw packets.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📊 Sector Overview & Market Dynamics

The **Network Traffic Analytics & Observability** market is estimated at **$3.2–4.5 billion** (2024), growing at ~15–18% CAGR driven by hybrid-cloud adoption, Zero Trust architectures, and regulatory compliance (GDPR, SOC2). The sector is **moderately concentrated**: the top 5 vendors (Cisco/ThousandEyes, NetScout, ExtraHop, Kentik, SolarWinds) control ~55–60% of enterprise spend, but a long tail of specialized SaaS (Datadog NPM, LogicMonitor, Auvik, Plixer, Cloudflare) and a vibrant open-source ecosystem (ntopng, Akvorado, GoFlow2) prevent winner-take-all dynamics. Buyers typically combine 2–3 tools: a SaaS platform for managed visibility + an open-source collector for cost-effective high-volume flow ingestion.

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending)*

| Product | Company Size (Valuation/Revenue) | Pricing (Starting Tier) | Free Tier / Trial Limits | Key Features |
|---------|----------------------------------|-------------------------|---------------------------|--------------|
| **[ThousandEyes (Cisco)](https://www.thousandeyes.com/)** | **$1.1B+ valuation** (Cisco acquired for ~$1B in 2020; Cisco Networking revenue $28.5B FY2024) | **Custom annual subscription** — Test Units from ~$500/test-unit/year; FPS (Flows Per Second) at ~15% of test unit cost | **Free trial: 30 days** — Up to 50 test units, 100 FPS, 30-day data retention; No permanent free tier | Synthetic monitoring (Network, App, Endpoint), Internet Insights, Cloud Insights, Traffic Insights (NetFlow/sFlow correlation), BGP/Path visualization, API & webhooks |
| **[NetScout](https://www.netscout.com/)** | **$1.3B market cap** (NASDAQ: NTCT); ~$850M annual revenue (FY2024) | **Custom quote** — Typically $50K–$200K+/year for enterprise; Per-sensor licensing for nGeniusONE | **Free trial: 30 days** — nGeniusONE sandbox with 5 sensors, 1M flows/day, 7-day retention; No permanent free tier | Adaptive Service Intelligence (ASI), Smart Data from DPI, 4-layer data pyramid (Packets→Sessions→Conversations→Smart Data), AIOps exports, Real-time processing at instrumentation layer, Federal/DoD certified |
| **[ExtraHop](https://www.extrahop.com/)** | **$900M+ valuation** (Private, last funding 2021); ~$200M+ ARR (est.) | **Custom annual** — Reveal(x) Enterprise from ~$75K/year (5 sensors); Reveal(x) 360 (cloud) from ~$120K/year | **Free trial: 30 days** — Reveal(x) 360 cloud trial: 5 sensors, 100 GB/day ingest, 30-day retention; No permanent free tier | Packet sensors (L2–L7), 3 data depths (Metrics/Records/Packets), Smart Sensor UI, Trigger API (JS), NDR + NPM unified, MITRE ATT&CK mapping, Decryption (TLS 1.3) |
| **[Kentik](https://www.kentik.com/)** | **$500M+ valuation** (Private, Series D 2022); ~$80M+ ARR (est.) | **Pro: $2,000/mo billed annually ($24K/yr)** — 120 days traffic, 45 days forensic; **Premier: Custom** — Adds NMS, Synthetics, Cloud, Protect, Edge | **Free trial: 30 days** — Full platform, 10 devices, 1M flows/day, 30-day retention; **No permanent free tier** | Kentik Core (traffic/device/capacity), Kentik NMS (SNMP/streaming telemetry), Kentik Synthetics, Kentik Cloud (AWS/Azure/GCP), Kentik Protect (DDoS), Kentik Edge (peering), 120-day retention |
| **[Datadog NPM](https://www.datadoghq.com/)** | **$45B market cap** (NASDAQ: DDOG); $2.1B+ revenue (FY2024) | **Network Performance: $5/host/mo (annual)** — Includes flow monitoring, device health, traffic analysis; **+$0.10/GB** network flow logs ingestion | **Free tier: Forever** — Up to 5 hosts, 1-day metric retention, 100 MB/log ingest/day; **Trial: 14 days** — Full features, unlimited hosts | 850+ integrations, Drill-down to connections, Bandwidth alerts, Cloud VPC flow logs (AWS/Azure/GCP), Kubernetes network monitoring, Service map, DNS monitoring |
| **[SolarWinds Observability Self-Hosted (SWOSH)](https://www.solarwinds.com/)** | **$1.8B market cap** (NYSE: SWI); ~$730M revenue (FY2024) | **Essentials: ~£6/node/mo** ($7.50); **Advanced: ~£10/node/mo** ($12.50) — Adds NTA (NetFlow), NCM, VMAN, ML anomaly; **Premier: ~£13/node/mo** ($16.25) | **Free trial: 30 days** — Full modules, 100 nodes, 30-day retention; **Free tools** — Individual free tools (e.g., NetFlow Analyzer free for 1 interface) | Node-based licensing, NPM, NTA (NetFlow/sFlow), NCM, SAM, IPAM, VNQM, UDT, NetPath (hop-by-hop), SCM, ML anomaly alerting, Requires separate SQL Server |
| **[LogicMonitor](https://www.logicmonitor.com/)** | **$1.5B+ valuation** (Private, last funding 2021); ~$150M+ ARR (est.) | **Custom quote** — Typically $15K–$50K+/year; Per-device ~$4–$8/device/mo for network; Volume discounts | **Free trial: 14 days** — Full platform, 100 devices, unlimited metrics; **No permanent free tier** | Agentless collector, Auto-discovery, AIOps (dynamic thresholds, root cause, forecasting), Topology mapping, Flow protocols (NetFlow, sFlow, jFlow, IPFIX, NBAR2), SNMP/WMI |
| **[Auvik](https://www.auvik.com/)** | **$500M+ valuation** (Private, Series C 2021); ~$60M+ ARR (est.) | **Basic: ~$15/device/mo** (network devices); **Core: ~$25/device/mo** — Adds flow, ML app visibility, syslog, unified dashboards; Volume discounts >50 devices | **Free trial: 14 days** — Full Core features, unlimited devices; **No permanent free tier** | Per-device pricing, Auto-discovery & mapping, Flow monitoring (NetFlow/sFlow/IPFIX), ML application visibility, Centralized syslog, Configuration backup, MSP multi-tenant |
| **[Plixer Scrutinizer](https://www.plixer.com/)** | **~$100M+ valuation** (Private); ~$30M+ ARR (est.) | **Custom quote** — Typically $20K–$80K/year; Per-collector licensing | **Free trial: 30 days** — Full features, 2 collectors, 1M flows/min, 30-day retention; **Free edition** — Scrutinizer Free: 1 collector, 100K flows/min, 7-day retention | NetFlow/IPFIX/sFlow collector & analyzer, Behavioral baselines, Threat detection, Performance optimization, High-volume ingestion, Multi-tenant, API |
| **[Cloudflare Network Analytics](https://www.cloudflare.com/)** | **$35B market cap** (NYSE: NET); $1.3B+ revenue (FY2024) | **Free: $0** — Basic analytics; **Pro: $20/mo** ($25/mo monthly) — Enhanced analytics, 30-day retention; **Business: $200/mo** ($250/mo) — 12-month retention, Logpush; **Enterprise: Custom** | **Free tier: Forever** — Unlimited domains, basic analytics, 24-hour retention, GraphQL API; **Pro trial: 14 days** — Business features | DNS Analytics, Firewall Analytics, Load Balancing Analytics, GraphQL Analytics API, Virtual Data Warehouse, Zero-impact on site speed, Integrated with Cloudflare WAF/CDN |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending) — with live Stars_Badges linking to stargazers page*

| Project | GitHub_Stars | Description | Language | Key Features |
|---------|-------|-------------|----------|--------------|
| **[ntopng](https://github.com/ntop/ntopng)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ntop/ntopng?style=social&color=white)](https://github.com/ntop/ntopng/stargazers) | AI-powered network monitoring & traffic analysis — flow collection, **deep packet inspection (nDPI)**, on-prem AI analyst in one console | C/Lua | **450+ protocols** via nDPI (sees Teams/Netflix, not just port 443), TLS/JA4/DNS metadata, NetFlow/sFlow/IPFIX → ClickHouse, **On-prem AI analyst** (plain-language queries → charts/root causes/evidence), Community Edition (GPLv3) free, Scale: 10–100 Gbit with PF_RING |
| **[GoFlow2](https://github.com/netsampler/goflow2)** | [![GitHub Repo stars](https://img.shields.io/github/stars/netsampler/goflow2?style=social&color=white)](https://github.com/netsampler/goflow2/stargazers) | High-performance **NetFlow/IPFIX/sFlow collector in Go** — gathers network info from flow protocols, serializes in common format | Go | Protocols: NetFlow v5, IPFIX/NetFlow v9 (sampling rate from Option Data Set), sFlow v5; Modular decoder → protobuf/raw producers; **Collector only** — storage, transport, enrichment, graphing, alerting **not provided** (build your pipeline) |
| **[Akvorado](https://github.com/akvorado/akvorado)** | [![GitHub Repo stars](https://img.shields.io/github/stars/akvorado/akvorado?style=social&color=white)](https://github.com/akvorado/akvorado/stargazers) | **Complete open-source flow stack** — NetFlow/IPFIX/sFlow collector, enricher (ASN/GeoIP), ClickHouse storage, **Sankey diagram web UI** | Go/TypeScript | Docker Compose quickstart (ClickHouse, Kafka, Akvorado); Runs on SOHO hardware (Ryzen 5, 32GB, 1TB SSD); **Requires SNMP** on router for interface names; Best for self-hosted flow analysis with real-time viz |
| **[vFlow](https://github.com/EdgeCast/vflow)** | [![GitHub Repo stars](https://img.shields.io/github/stars/EdgeCast/vflow?style=social&color=white)](https://github.com/EdgeCast/vflow/stargazers) | **Scalable IPFIX/sFlow/NetFlow collector** in pure Go with message queue outputs | Go | Protocols: IPFIX RFC7011, sFlow v5, NetFlow v5/v9; Outputs: **Kafka, NSQ, NATS**; Replicate to 3rd-party collectors; Prometheus/REST monitoring; Decoded sFlow L2/L3/L4, NetFlow v5 fields |
| **[nProbe](https://github.com/ntop/nprobe)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ntop/nprobe?style=social&color=white)](https://github.com/ntop/nprobe/stargazers) | NetFlow/sFlow/IPFIX **collector & probe** — forwards flows to ntopng or other collectors; PF_RING acceleration for high-speed capture | C | High-speed flow collection, NetFlow v5/v9/IPFIX/sFlow export, Plugin architecture, DPI integration with nDPI, ZMQ/JSON/Kafka output |
| **[n2disk](https://github.com/ntop/n2disk)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ntop/n2disk?style=social&color=white)](https://github.com/ntop/n2disk/stargazers) | **Packet capture to disk** at high speeds — pulls exact packets for forensic analysis alongside flow analysis | C | Wire-speed packet capture, PCAP/PCAPNG output, Indexing for fast retrieval, PF_RING/DNA support, Integration with ntopng/nProbe |
| **[GoPacket](https://github.com/google/gopacket)** | [![GitHub Repo stars](https://img.shields.io/github/stars/google/gopacket?style=social&color=white)](https://github.com/google/gopacket/stargazers) | **Go library for packet processing** — decoding, capture, assembly; foundation for custom DPI/flow tools | Go | libpcap/AF_PACKET capture, Protocol decoders (Ethernet/IP/TCP/UDP/ICMP/DNS/HTTP/TLS+), Packet assembly (TCP reassembly), BPF filtering, High-performance |
| **[Zeek (formerly Bro)](https://github.com/zeek/zeek)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers) | **Network analysis framework** — passive traffic analysis, protocol parsing, event engine, scripting language for custom detection | C++/Zeek | Protocol analyzers (HTTP, DNS, SSL, SSH, SMB, 100+), Event-driven scripting, File extraction, TLS/JA3 fingerprinting, Cluster deployment, Package manager (zkg) |
| **[Suricata](https://github.com/OISF/suricata)** | [![GitHub Repo stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers) | **Network IDS/IPS/NSM engine** — multi-threaded, protocol detection, Lua scripting, Eve JSON output for SIEM integration | C/Rust | IDS/IPS modes, Protocol parsing (70+), File extraction/MD5, TLS/JA3, HTTP/2, DNS, SMB, Kerberos, Eve JSON/Unified2 output, Hyperscan acceleration |
| **[Flowmill](https://github.com/flowmill/flowmill)** | [![GitHub Repo stars](https://img.shields.io/github/stars/flowmill/flowmill?style=social&color=white)](https://github.com/flowmill/flowmill/stargazers) | **eBPF-based network observability** — kernel-level flow tracking without packet capture overhead | Go/C/eBPF | Zero-config eBPF probes, Kubernetes/container awareness, Service topology, Latency/throughput metrics, Prometheus/Grafana integration |
| **[Cilium](https://github.com/cilium/cilium)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) | **eBPF-powered networking, security, observability** for Kubernetes — L3/L4/L7 visibility, network policies, load balancing | Go/eBPF | L7 protocol visibility (HTTP/gRPC/Kafka/DNS), Network policies, Transparent encryption, Cluster mesh, Hubble observability UI, Service mesh |
| **[DeepFlow](https://github.com/deepflowio/deepflow)** | [![GitHub Repo stars](https://img.shields.io/github/stars/deepflowio/deepflow?style=social&color=white)](https://github.com/deepflowio/deepflow/stargazers) | **eBPF-based auto-discovery observability** — auto-instrumentation, distributed tracing, metrics, profiling, network flow | Go/eBPF | Auto-discovery (K8s, cloud, processes), Distributed tracing (eBPF), Continuous profiling, Network flow (L4/L7), Universal map, Grafana dashboards |

---

### 🛠 Additional Strong Open-Source Options

| Tool | Type | Best For |
|------|------|----------|
| **nProbe** | Collector/Probe | High-speed flow collection with PF_RING acceleration; forwards to ntopng/others |
| **n2disk** | Packet Capture | Wire-speed packet-to-disk for forensic analysis alongside flow data |
| **GoPacket** | Library | Building custom packet processing/decoding tools in Go |
| **Zeek** | Framework | Passive network analysis, protocol parsing, custom detection scripting |
| **Suricata** | IDS/IPS/NSM | Multi-threaded intrusion detection, protocol detection, Eve JSON for SIEM |
| **Flowmill** | eBPF Observability | Kernel-level flow tracking without packet capture overhead |
| **Cilium** | K8s Networking | eBPF-powered L3/L4/L7 visibility, policies, service mesh for Kubernetes |
| **DeepFlow** | Auto-Discovery | eBPF auto-instrumentation, distributed tracing, continuous profiling |

---

### 🏗 Frameworks for Building Custom Systems

| Use Case | Recommended Project(s) |
|----------|------------------------|
| **Complete flow stack (collector + enricher + storage + UI)** | **Akvorado** — NetFlow/IPFIX/sFlow → ASN/GeoIP → ClickHouse → Sankey UI |
| **High-performance collector foundation** | **GoFlow2** — Handles NetFlow v5/v9, IPFIX, sFlow; you build storage/graphing |
| **Scalable collection with message queue output** | **vFlow** — Produces to Kafka/NSQ/NATS for downstream processing |
| **Flow collection + Deep Packet Inspection + On-prem AI** | **ntopng** — nDPI (450+ protocols), ClickHouse flow storage, AI analyst |
| **Packet-level forensics (commercial gap)** | **ExtraHop / NetScout** — No open-source equivalent matches DPI + Smart Data |

**Key Distinction**: *Flow analysis vs. packet forensics are distinct*. Akvorado, GoFlow2, vFlow, ntopng analyze **flow records** (metadata). ExtraHop and NetScout provide **packet-level forensics** (raw traffic + Smart Data). These solve different problems and are often combined.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing table format).
3. Include: name, link, 1–2 sentence description, SaaS vs open-source, pricing/free tier specifics, company size, Stars_Count (for OSS).
4. Submit PR with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Flow analysis vs. packet forensics are distinct**: Akvorado, GoFlow2, vFlow, ntopng analyze **flow records** (NetFlow/IPFIX/sFlow) — metadata about traffic, not raw packets. ExtraHop and NetScout provide **packet-level forensics** — deep packet inspection that captures raw traffic and derives Smart Data. These solve different problems and are often combined.
- **GoFlow2 is a collector only**: It explicitly states **storage, transport, enrichment, graphing, and alerting are not provided** — you must build the analytics pipeline around it. Akvorado is the complete stack (collector + enricher + ClickHouse + UI).
- **Akvorado requires SNMP for interface names**: Without SNMP enabled on the router, you see interface indices rather than meaningful labels like "WAN" or "ether1". Configure SNMPv2c read-only community on your exporter before deploying.
- **Kentik requires annual contracts**: The $2,000/month Pro edition is **billed annually** ($24,000/year) — no monthly option. Retention is **120 days traffic visibility and 45 days forensic data**.
- **SolarWinds SWOSH requires a separately purchased SQL Server host**: The node-based licensing is simple (~£6–£13/node/month), but the database host is an additional cost.
- **Datadog NPM costs scale with hosts**: Network Performance starts at **$5 per host/month** (annual), but log ingestion and APM costs add up quickly for large environments.

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-L3-L4-Network-Traffic-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-L3-L4-Network-Traffic-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-L3-L4-Network-Traffic-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-L3-L4-Network-Traffic-Analytics&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network engineering, SRE, and security teams
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this resource current and comprehensive for the network observability community. Thank you! 🙏

---

**Made for network engineers, SREs, and security teams evaluating L3/L4 traffic analytics and flow observability infrastructure.**

*Let's make traffic analytics choices more open, flow-aware, and honestly scoped.* 🚀
