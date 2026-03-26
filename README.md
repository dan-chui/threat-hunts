# Threat Hunting Investigations

This repository contains a collection of threat hunting investigations performed using Microsoft Defender telemetry and KQL queries.

These investigations reconstruct attacker activity across different phases of the attack lifecycle including reconnaissance, persistence, credential access, and ransomware deployment.

---

## Investigations

### Tor Browser Threat Hunt

Investigation into suspicious Tor Browser activity detected in the environment.

Repository:

[Tor Browser Threat Hunt](https://github.com/dan-chui/Threat-Hunt-Tor) 

Techniques investigated

- Tor network detection
- Network telemetry analysis
- Process investigation


---

### Ransomware Intrusion Threat Hunt

Investigation reconstructing a multi-stage ransomware attack including reconnaissance, credential discovery, data staging, and encryption.

Repository:

[The Buyer Threat Hunt](https://github.com/dan-chui/Threat-Hunt-Buyer) 

Techniques investigated

- LOLBin abuse
- Shadow copy deletion
- Ransomware deployment
