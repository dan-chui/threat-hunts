# 🔎 Threat Hunting Investigations

This repository contains a collection of threat hunting investigations using **Microsoft Defender telemetry and KQL**.

These investigations focus on **reconstructing attacker behavior across the full attack lifecycle**, including reconnaissance, credential access, persistence, staging, and impact.

---

## 🧪 Investigations

### 🛰️ Tor Browser Activity Threat Hunt  
**Focus:** Endpoint telemetry analysis & SOC investigation  

Investigation into Tor Browser installation and network activity using Microsoft Defender Advanced Hunting (KQL), including timeline reconstruction and risk assessment.

🔗 Repository:  
[Threat Hunt: Tor Browser Investigation](https://github.com/dan-chui/Threat-Hunt-Tor-Browser-Investigation)

**Techniques Investigated**

- Tor network detection  
- Endpoint and network telemetry analysis  
- Process execution investigation  

---

### 💣 Ransomware Intrusion Threat Hunt  
**Focus:** Attack reconstruction & incident response  

Reconstructed a multi-stage ransomware attack using Microsoft Defender telemetry and KQL, covering reconnaissance, credential discovery, persistence, data staging, and encryption.

🔗 Repository:  
[Threat Hunt: Ransomware Intrusion Investigation](https://github.com/dan-chui/Threat-Hunt-Ransomware-Investigation)

**Techniques Investigated**

- LOLBin abuse  
- Credential discovery (LSASS enumeration)  
- Shadow copy deletion  
- Ransomware deployment and cleanup  

---

## 🧠 Approach

Each investigation follows a structured threat hunting methodology:

- 📊 Log and telemetry analysis (process, file, network)  
- 🧩 Timeline reconstruction of attacker activity  
- 🛡 Mapping to MITRE ATT&CK techniques  
- 🚨 Identification of detection opportunities  

---

## 🚀 Objective

These projects demonstrate practical experience in:

- Threat Hunting & Incident Investigation  
- SIEM analysis and alert triage  
- Endpoint detection using Microsoft Defender  
- Translating technical findings into risk-based insights  

---
