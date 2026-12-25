# Hey there! I'm Ossama Elmessaoudi 👋

### 🚀 Cybersecurity & AI Security Engineering Student

I am a Master's student in **Computer Security & Big Data** at FST Tanger with a background in **Software Engineering** from FST Fès. I work at the intersection of offensive AI security, defensive SOC engineering, cloud infrastructure automation, and secure network architecture.

Instead of just studying theory, I red-team AI agents, build multi-agent SOC assistants, simulate cyber threats across enterprise networks, automate security baselines with IaC, and design scalable detection pipelines. I break systems to understand how they work, and build architectures to keep them safe.

---

## 🛠️ Technical Toolbox

| Category | Technologies & Tools |
| :--- | :--- |
| **AI & LLM Security** | ![LangGraph](https://img.shields.io/badge/LangGraph-000000?style=flat-square&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logoColor=white) `MCP Servers` `OWASP Top 10 for LLM` `Prompt Injection` `RAG Poisoning` `Hypothesis` |
| **Cybersecurity & SOC** | ![Wazuh](https://img.shields.io/badge/Wazuh-000000?style=flat-square&logo=wazuh&logoColor=white) ![Suricata](https://img.shields.io/badge/Suricata-EF3B2C?style=flat-square&logo=suricata&logoColor=white) ![Snort](https://img.shields.io/badge/Snort-000000?style=flat-square&logo=snort&logoColor=white) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) `ZTNA` `UFW` `Cisco ZPF` `SIEM` `KQL` |
| **Cloud & DevSecOps** | ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) `Checkov` `Trivy` `Falco` `Sentinel` `Defender for Cloud` |
| **Networking & Labs** | ![GNS3](https://img.shields.io/badge/GNS3-61427B?style=flat-square&logo=gns3&logoColor=white) ![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white) ![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat-square&logo=pfsense&logoColor=white) `IPsec` `CARP HA` `OpenVPN` `VLAN Segmentation` `VirtualBox` |
| **Infrastructure & Monitoring** | ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![OpenStack](https://img.shields.io/badge/OpenStack-EC1C24?style=flat-square&logo=openstack&logoColor=white) ![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white) `Netdata` `NFS` `Bastion SSH` `TLS 1.3` |
| **Programming & Data** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) |

---

## 🔬 Featured Engineering Labs & Projects

### 🤖 1. AI Agent Red Teaming & MCP Security Framework
* **Core Stack:** `Python`, `LangGraph`, `Ollama`, `MCP SDK`, `FastAPI`, `Pytest`, `Hypothesis`
* **Overview:** Built a deliberately vulnerable local AI agent (LangGraph + Ollama) exposing MCP tool servers with RBAC, expiring tokens, and session memory. Developed a multi-turn red teaming framework with simulated clock to detect temporal authorization flaws — TOCTOU races, expired token reuse, post-revocation persistence, and session memory escalation. Validated fixes against the OWASP Top 10 for LLM Applications.

### 🧠 2. Intelligent SOC Assistant — Multi-Agent AI System
* **Core Stack:** `LangGraph`, `Neo4j`, `Hybrid RAG`, `SLMs (Qwen/Phi)`, `FastAPI`, `React/TypeScript`
* **Overview:** Designed a multi-agent SOC assistant that automates triage, investigation, and incident response using specialized LangGraph agents. Built a Graph-RAG pipeline over a Neo4j knowledge graph populated with MITRE ATT&CK, CVE/CWE, and threat intelligence data. Integrated LLM security controls against prompt injection, RAG poisoning, and excessive agency.

### 🛡️ 3. Active Defense Architecture & ZTNA Infrastructure
* **Core Stack:** `GNS3`, `nftables`, `Nginx/Keepalived/HAProxy`, `OpenVPN`, `Snort IDS`, `Python`
* **Overview:** Engineered a multi-zone enterprise network with zone-based firewalling (nftables), high-availability reverse proxy clusters (Nginx + Keepalived + HAProxy), and site-to-site VPN (OpenVPN + Easy-RSA PKI). Developed a custom ZTNA orchestrator in Python for continuous posture assessment. Configured Snort IDS with a machine learning classifier for automated threat response.

### ☁️ 4. Azure Cloud Security Operations Lab
* **Core Stack:** `Azure Sentinel`, `Defender for Cloud`, `Entra ID`, `Terraform`, `KQL`
* **Overview:** Deployed a full cloud security monitoring environment on Azure. Provisioned infrastructure with Terraform, configured Entra ID with conditional access policies, and built KQL detection queries in Microsoft Sentinel. Integrated Defender for Cloud recommendations and automated incident response workflows.

### 🔒 5. DevSecOps Pipeline on Kubernetes
* **Core Stack:** `Terraform`, `Checkov`, `Trivy`, `Falco`, `AKS`, `CI/CD`
* **Overview:** Built a security-first CI/CD pipeline deploying to Azure Kubernetes Service. Enforced infrastructure compliance with Checkov (CIS Benchmarks), container image scanning with Trivy, and runtime threat detection with Falco. Automated policy gates across the full build-ship-run lifecycle.

### 🌐 6. pfSense Enterprise Network & IPsec VPN
* **Core Stack:** `GNS3`, `pfSense`, `Cisco IOSv/IOSvL2`, `IPsec`, `VLAN`, `CARP HA`
* **Overview:** Designed a multi-site enterprise network in GNS3 with pfSense HA (CARP failover), Cisco routers and L2 switches. Implemented 4-zone VLAN segmentation (Users, Servers, Guest, DMZ), IPsec site-to-site VPN between sites, SSL/IPsec remote access for teleworkers, and dual-WAN load balancing with failover. Validated across 8 test scenarios.

### 🕵️ 7. SIEM Laboratory & SOC Monitoring Environment
* **Core Stack:** `Wazuh SIEM`, `Suricata IDS/IPS`, `Kali Linux`, `Metasploitable 2`
* **Overview:** Built a defensive security lab mirroring SOC operations. Deployed Wazuh paired with Suricata for log correlation and live traffic monitoring. Simulated attack scenarios from Kali against Metasploitable 2 targets and tuned detection rules mapped to MITRE ATT&CK and ISO 27001 controls.

### 📊 8. Secure Multi-Node Infrastructure & IoT Telemetry
* **Core Stack:** `Ubuntu Server`, `Docker Compose`, `Nginx (TLS 1.3)`, `PostgreSQL`, `Pandas`, `Netdata`
* **Overview:** Designed a headless 4-node secure cluster with centralized Bastion Host, Ed25519 SSH-key authentication, and strict UFW rules. Deployed a containerized IoT telemetry backend (Flask + PostgreSQL) with automated Z-Score anomaly detection via Pandas. Monitored with Netdata dashboards.

---

## 🎓 Credentials & Certifications

* **NVIDIA** | Building RAG Agents with LLMs (2026)
* **NVIDIA** | Building AI Agents with Multimodal Models (2026)
* **Cisco** | Cybersecurity Defense Analyst (2026)
* **Cisco** | Network Defense (2026)
* **Cisco** | Junior Cybersecurity Analyst (2025)

---

## 📬 Let's Connect

If you want to talk AI Security, SOC Engineering, Cloud Architecture, or infrastructure automation, let's get in touch!

* 📧 **Email:** [ossamaelmessaoudi80@gmail.com](mailto:ossamaelmessaoudi80@gmail.com)
* 💼 **LinkedIn:** [www.linkedin.com/in/ossama-el-messaoudi-2ab3b941a](https://www.linkedin.com/in/ossama-el-messaoudi-2ab3b941a)
