# Network Topology

## IP Addresses

| Host | Role | IP | OS |
|---|---|---|---|
| VM 1 | SIEM — Splunk Enterprise (Docker) | 192.168.18.2 | Ubuntu Server 22.04 |
| VM 2 | Victim — Splunk Universal Forwarder | 192.168.18.3 | Ubuntu Server 22.04 |
| Kali | Attacker | 192.168.18.4 | Kali Linux 2024.x |

---

## Network Mode

All machines on bridged network — each receives a real IP on the home LAN.
Kali (Mac) can reach Victim (PC) directly over the same WiFi network.

---

## Log Flow

```
┌─────────────────────────────┐
│      VM 2 — Victim          │
│                             │
│  /var/log/auth.log          │
│  /var/log/audit/audit.log   │──→ Splunk UF 9.0.1 ──→ TCP:9997 ──┐
│  /var/log/syslog            │                                     │
│                             │                                     │
│  auditd (custom ruleset)    │                                     │
└─────────────────────────────┘                                     │
                                                                    ▼
┌─────────────────────────────┐      ┌──────────────────────────────────┐
│    Kali — Attacker          │      │       VM 1 — SIEM                │
│                             │      │                                  │
│  hydra (SSH brute force)    │──→   │  Splunk Enterprise 9.x (Docker)  │
│  nmap (reconnaissance)      │      │  Index: linux_logs               │
│  manual techniques          │      │  14 Scheduled Alerts             │
└─────────────────────────────┘      │  Triggered Alerts Dashboard      │
                                     └──────────────────────────────────┘
```

---

## Log Sources

| Log File | Splunk Sourcetype | What It Captures |
|---|---|---|
| /var/log/auth.log | linux_secure | SSH logins, sudo, PAM events |
| /var/log/audit/audit.log | linux_audit | Syscalls, file access, process exec |
| /var/log/syslog | syslog | General system events, service starts |

---

## Port Reference

| Port | Protocol | Purpose |
|---|---|---|
| 9997 | TCP | Splunk forwarder → indexer (log ingestion) |
| 8000 | TCP | Splunk Web UI |
| 8089 | TCP | Splunk management port |
| 22 | TCP | SSH (victim — attack surface) |
