# Linux SIEM Detection Lab

## Overview

A home lab simulating a real SOC detection environment using Splunk Enterprise,
Linux audit logging (auditd), and custom detection rules mapped to MITRE ATT&CK.
Demonstrates end-to-end detection engineering: log ingestion → rule writing →
attack simulation → validated alert generation.

---

## Architecture

| Component | Role | OS | IP |
|---|---|---|---|
| SIEM Server (VM 1) | Splunk Enterprise via Docker | Ubuntu Server 22.04 | 192.168.18.2 |
| Victim Server (VM 2) | Monitored endpoint + Splunk UF | Ubuntu Server 22.04 | 192.168.18.3 |
| Attacker | Attack simulation | Kali Linux | 192.168.18.4 |

### Log Flow

```
Victim VM (auditd + Splunk Universal Forwarder 9.0.1)
    /var/log/auth.log        → sourcetype: linux_secure
    /var/log/audit/audit.log → sourcetype: linux_audit
    /var/log/syslog          → sourcetype: syslog
              ↓ TCP port 9997
SIEM VM (Splunk Enterprise 9.x — Docker)
    Index: linux_logs
    Scheduled Alerts (*/5 * * * *)
              ↓
    Triggered Alerts Dashboard
```

![Architecture Diagram](screenshots/architecture_splunk_web.png)

---

## Detection Coverage

| Rule | MITRE ID | Tactic | Severity | Schedule | Validated |
|---|---|---|---|---|---|
| SSH Failed Logins Overview | T1110.001 | Credential Access | Low | */15 | ✅ |
| SSH Brute Force | T1110.001 | Credential Access | High | */5 | ✅ |
| Brute Force Succeeded | T1078 | Credential Access | Critical | */5 | ✅ |
| Root SSH Brute Force | T1110.001 | Credential Access | Critical | */5 | ✅ |
| Distributed Brute Force | T1110.001 | Credential Access | High | */10 | ✅ |
| Username Enumeration | T1110.003 | Credential Access | Medium | */10 | ✅ |
| Shadow File Access | T1003.008 | Credential Access | Critical | */5 | ✅ |
| New User Created | T1136.001 | Persistence | High | */5 | ✅ |
| Cron Persistence | T1053.003 | Persistence | High | */5 | ✅ |
| Systemd Persistence | T1543.002 | Persistence | High | */5 | ✅ |
| Sudo Group Add | T1098 | Privilege Escalation | High | */5 | ✅ |
| Sudo Execution | T1548.003 | Privilege Escalation | Medium | */5 | ✅ |
| Suspicious Bash Execution | T1059.004 | Execution | High | */5 | ✅ |
| Log Tampering | T1070.002 | Defense Evasion | Critical | */5 | ✅ |

---

## Tools Used

- **Splunk Enterprise 9.x** (Docker) — SIEM platform, indexing, detection rules
- **Splunk Universal Forwarder 9.0.1** — log shipping from victim to SIEM
- **auditd** with custom ruleset — Linux kernel-level audit logging
- **Sigma** — universal detection rule format (platform-agnostic)
- **Kali Linux** — attack simulation (hydra, nmap, manual techniques)
- **SPL** (Splunk Processing Language) — query and alerting language

---

## Key Findings

- **14/14** detection rules deployed and scheduled in Splunk ✅
- **14/14** rules validated as true positives during attack simulation (100%) ✅
- **3** false positives identified and tuned with exclusion filters:
  - Suspicious Bash (SSH daemon false alarm) — FIXED
  - Sudo Execution (normal admin activity) — FIXED
  - Systemd Persistence (package manager updates) — FIXED
- **0** false negatives — all attack patterns detected successfully ✅
- **Average alert latency:** 5-7 seconds from attack event to alert generation
- **Lab environment:** 3-VM setup (SIEM + Victim + Attacker) proven effective for detection validation

---

## Repository Structure

```
siem-detection-lab/
├── README.md                        # This file
├── architecture/
│   ├── diagram.png                  # Network topology diagram
│   └── network-topology.md          # Written topology description
├── sigma-rules/                     # Detection rules in Sigma format
│   ├── credential-access/
│   ├── persistence/
│   ├── privilege-escalation/
│   ├── execution/
│   └── defense-evasion/
├── splunk-spl/                      # Splunk SPL implementations
├── attack-simulation/
│   ├── playbook.md                  # How attacks were run
│   └── results/                     # Per-technique test results
├── coverage/
│   └── coverage_matrix.md           # Full MITRE coverage analysis
└── screenshots/                     # Evidence of working detections
```

---

## How to Replicate This Lab

1. Provision two Ubuntu Server 22.04 VMs on same network
2. Install Splunk Enterprise (Docker) on VM 1
3. Install auditd + Splunk Universal Forwarder on VM 2
4. Configure log forwarding (VM 2 → VM 1 port 9997)
5. Create `linux_logs` index and enable receiving in Splunk
6. Deploy Sigma rules as Splunk scheduled alerts
7. Run attack simulations from Kali
8. Validate detections in Triggered Alerts dashboard
