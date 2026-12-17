# Hands-On SOC Lab: Integrating Suricata IDS with Wazuh SIEM

## Project Overview

This project documents a hands-on cybersecurity lab where I integrated Suricata IDS with Wazuh SIEM to monitor network activity, collect security events and analyse alerts through a centralised dashboard.

The objective was to understand how Network Intrusion Detection Systems (NIDS), endpoint log collection and Security Information and Event Management (SIEM) work together in a SOC environment.

## Lab Architecture

| System | Role |
|---|---|
| Kali Linux | Wazuh Manager and Dashboard; source of test network traffic |
| Ubuntu Linux | Wazuh Agent and Suricata IDS |

### Event Flow

Kali Linux → Ubuntu Network Interface → Suricata IDS → eve.json → Wazuh Agent → Wazuh Manager → Wazuh Dashboard

## Implementation

### 1. Suricata Installation and Configuration
- Installed and configured Suricata on Ubuntu.
- Downloaded and configured Emerging Threat detection rules.
- Configured `suricata.yaml` for network variables, rules and packet capture.
- Configured AF_PACKET to monitor the Ubuntu network interface.
- Tested and validated the Suricata configuration.

### 2. Wazuh Agent Integration
- Configured the Wazuh Agent to collect Suricata's `eve.json` logs.
- Restarted and verified the Wazuh Agent.

### 3. Network Traffic Testing
- Generated network traffic from Kali Linux to Ubuntu.
- Verified the resulting Suricata events and alerts in Wazuh.

## Tools and Technologies

- Wazuh SIEM
- Suricata IDS
- Emerging Threats rules
- Kali Linux
- Ubuntu Linux
- AF_PACKET
- JSON / EVE logging
- Oracle VirtualBox

## Skills Demonstrated

- SIEM monitoring
- Network intrusion detection
- Log collection and analysis
- Linux administration
- Security event monitoring
- IDS and SIEM integration
- Alert validation

## Lab Results and Evidence

### 1. Suricata Alert Details

![Suricata Alert](screenshots/suricata-alert-details.png)

### 2. Wazuh Threat Hunting Events

![Wazuh Events](screenshots/wazuh-suricata-events.png)

## Disclaimer

This project was conducted in a controlled virtual lab environment for educational purposes.

## Author

**Daniel Asena**

- LinkedIn: https://www.linkedin.com/in/daniel-asena-972121261
- GitHub: https://github.com/asenadaniel



