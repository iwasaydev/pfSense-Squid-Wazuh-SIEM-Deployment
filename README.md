# 🛡️ pfSense + Squid Proxy + ClamAV + Wazuh SIEM Integration

## 📋 Project Overview

This repository contains the complete implementation of **Week 3 Task** as part of my **SOC Analyst Internship** at **ITSimplera Solutions**. The objective was to deploy and configure pfSense Firewall, Squid Proxy with ClamAV, and Wazuh SIEM to detect and monitor malware activities.

---

## 🎯 Task Objectives

- ✅ Deploy and configure pfSense Firewall as perimeter gateway
- ✅ Install and configure Squid Proxy with ClamAV antivirus
- ✅ Configure Syslog-NG and integrate with Wazuh SIEM
- ✅ Create custom Wazuh decoders and rules
- ✅ Test malware detection using EICAR test file
- ✅ Monitor and verify security alerts in Wazuh Dashboard
- ✅ Analyze logs and develop Incident Response Plan

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| **pfSense CE** | Firewall & Router Platform |
| **Squid Proxy** | Web Proxy & Caching |
| **ClamAV** | Antivirus Engine (via C-ICAP) |
| **Syslog-NG** | Log Forwarding |
| **Wazuh SIEM (4.x)** | Centralized Security Monitoring |
| **VMware Workstation** | Virtualization Platform |

---

## 📊 Architecture Overview

┌─────────────────────────────────────────────────────────────────────┐
│ Internet │
└────────────────────────────┬────────────────────────────────────────┘
│
┌────────────────────────────┴────────────────────────────────────────┐
│ pfSense Firewall │
│ (192.168.18.72 / 192.168.1.1) │
│ │
│ ┌───────────────┐ ┌──────────────────────────────────────┐ │
│ │ Squid Proxy │ │ ClamAV (Antivirus via C-ICAP) │ │
│ │ Port 3128 │ │ Malware Scanning │ │
│ └───────────────┘ └──────────────────────────────────────┘ │
│ │ │
│ ┌─────────┴─────────┐ │
│ │ Syslog-NG │ │
│ │ (UDP 514) │ │
│ └─────────┬─────────┘ │
└──────────────────────────────┼──────────────────────────────────────┘
│
┌──────────────────────────────┴──────────────────────────────────────┐
│ Wazuh SIEM │
│ (192.168.18.87) │
│ Custom Decoders & Rules Created │
│ ┌────────────────────────────────────┐ │
│ │ Wazuh Dashboard │ │
│ │ Alerts & Threat Hunting │ │
│ └────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘


---

## ✅ Implementation Steps Summary

### 1. pfSense Firewall Deployment
- Downloaded pfSense CE ISO
- Created VM in VMware with 2GB RAM, 20GB Disk
- Configured WAN (NAT) and LAN (Host-only) interfaces
- Accessed WebGUI at `https://192.168.1.1`

### 2. Squid Proxy Installation & Configuration
- Installed Squid Proxy package via pfSense Package Manager
- Enabled Squid Proxy on LAN interface, port 3128
- Configured Local Cache settings

### 3. ClamAV Integration
- Enabled ClamAV antivirus scanning via C-ICAP
- Verified ClamAV services running

### 4. Syslog-NG Integration with Wazuh
- Installed Syslog-NG package on pfSense
- Configured syslog-ng.conf with Wazuh destination
- Enabled remote syslog input in Wazuh `ossec.conf`

### 5. Custom Wazuh Decoders & Rules
- Created `squid-proxy` and `clamav-log` decoders
- Created custom rules (100010, 100020, 100102)
- Validated using `wazuh-logtest`

### 6. EICAR Malware Detection Test
- Created EICAR test file
- Scanned with ClamAV → `Eicar-Signature FOUND`
- Forwarded log to Wazuh via syslog
- Verified alert in Wazuh Dashboard

### 7. Incident Response Plan
- Developed NIST SP 800-61 compliant IR Plan
- Documented phases: Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned

---

## 📸 Screenshots Summary

| # | Screenshot | Description |
|---|------------|-------------|
| 1 | `01-pfsense-dashboard.png` | pfSense WebGUI Dashboard |
| 2 | `02-squid-proxy-settings.png` | Squid Proxy General Settings |
| 3 | `03-squid-local-cache.png` | Squid Local Cache Configuration |
| 4 | `04-clamav-antivirus.png` | ClamAV Integration with Squid |
| 5 | `05-syslog-ng-install.png` | Syslog-NG Package Installation |
| 6 | `06-syslog-ng-config.png` | Syslog-NG Configuration |
| 7 | `07-syslog-ng-service.png` | Syslog-NG Service Running |
| 8 | `08-wazuh-remote-syslog.png` | Wazuh Remote Syslog Input |
| 9 | `09-custom-decoders-rules.png` | Custom Decoders & Rules |
| 10 | `10-wazuh-logtest.png` | wazuh-logtest Output |
| 11 | `11-eicar-clamscan.png` | ClamAV EICAR Detection |
| 12 | `12-eicar-wazuh-alert.png` | Wazuh Dashboard Alert |
| 13 | `13-firewall-logs.png` | Firewall Logs Analysis |
| 14 | `14-incident-response-plan.png` | Incident Response Plan |

---

## 🔍 Challenges Faced & Resolutions

| Challenge | Resolution |
|-----------|------------|
| Syslog-NG service not starting | Fixed permissions and configuration |
| Wazuh remote syslog not receiving logs | Added UDP 514 input in `ossec.conf` |
| Custom decoders XML syntax errors | Corrected root tags and file structure |
| Wazuh Manager restart failures | Removed invalid XML, restarted successfully |
| EICAR alert not showing in Dashboard | Verified via `wazuh-logtest` and archives |

---

## 📚 Key Learnings

- ✅ End-to-end security monitoring pipeline deployment
- ✅ SIEM integration with firewall, proxy, and antivirus logs
- ✅ Custom log parsing using Wazuh decoders
- ✅ Malware detection validation using EICAR test file
- ✅ Incident Response Plan development for SOC environments
- ✅ Hands-on experience with open-source security tools

---

## 📝 Author

**Abdul Wasay**  
SOC Analyst Intern at ITSimplera Solutions

---

## 🔗 Useful Links

- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/)
- [Squid Proxy Docs](http://www.squid-cache.org/Doc/)
- [ClamAV Docs](https://docs.clamav.net/)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Syslog-NG Docs](https://www.syslog-ng.com/technical-documents/)

---

## 📄 License

This project is for educational purposes as part of the ITSimplera Internship Program.
