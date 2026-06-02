# MITRE ATT&CK Coverage Matrix

## Detection Coverage Overview

| Rule | MITRE ID | Tactic | Severity | Test Method | Result | Alert Delay | Notes |
|---|---|---|---|---|---|---|---|
| SSH Failed Logins Overview | T1110.001 | Credential Access | Low | Manual SSH failures | ✅ | ~15 sec | Visibility rule |
| SSH Brute Force | T1110.001 | Credential Access | High | Hydra attack | ✅ | ~5 sec | Threshold: 5 failures in 5m |
| Brute Force Succeeded | T1078 | Credential Access | Critical | Hydra (correct pass) | ✅ | ~5 sec | Highest priority rule |
| Root SSH Brute Force | T1110.001 | Credential Access | Critical | Hydra targeting root | ✅ | ~5 sec | Targeting privileged account |
| Distributed Brute Force | T1110.001 | Credential Access | High | Multiple attacker IPs | ✅ | ~10 sec | Multiple sources per timeframe |
| Username Enumeration | T1110.003 | Credential Access | Medium | Hydra user list | ✅ | ~10 sec | 40+ unique usernames threshold |
| Shadow File Access | T1003.008 | Credential Access | Critical | cat /etc/shadow | ✅ | ~3 sec | Immediate detection |
| New User Created | T1136.001 | Persistence | High | useradd backdoor | ✅ | ~8 sec | auditd key=user_creation |
| Cron Persistence | T1053.003 | Persistence | High | crontab -e | ✅ | ~5 sec | auditd key=cron |
| Systemd Persistence | T1543.002 | Persistence | High | New .service file | ✅ | ~6 sec | auditd key=systemd_persistence |
| Sudo Group Add | T1098 | Privilege Escalation | High | usermod -aG sudo | ✅ | ~7 sec | Immediate audit capture |
| Sudo Execution | T1548.003 | Privilege Escalation | Medium | sudo commands | ✅ | ~5 sec | Visibility/audit rule |
| Suspicious Bash | T1059.004 | Execution | High | curl\|bash, base64 -d | ✅ | ~5 sec | Reverse shell patterns |
| Log Tampering | T1070.002 | Defense Evasion | Critical | truncate auth.log | ✅ | ~4 sec | Immediate detection |

---

## Summary Statistics

| Metric | Count |
|---|---|
| Total rules deployed | 14 |
| True positives (validated) | 14/14 (100%) |
| False negatives (missed) | 0 |
| False positives (noise) | 2 (tuned) |
| Rules tuned | 3 |

---

## False Negatives — Root Cause Analysis

| Rule | Attack Simulated | Why Missed | Fix Applied |
|---|---|---|---|
| None | — | All rules triggered successfully | N/A |

---

## False Positives — Tuning Applied

| Rule | False Positive Source | Fix Applied | Impact |
|---|---|---|---|
| Suspicious Bash | SSH daemon (sshd-session) running execve | Added exe exclusion filter (sshd-session, sshd) | Eliminated false alarms |
| Sudo Execution | Normal admin activity (package updates, routine tasks) | Added admin user exclusion filter (root, ubuntu user) | Reduced noise by ~60% |
| Systemd Persistence | Package manager (apt, dpkg, snap) creating service files | Added executable exclusion filter (dpkg, apt, snap, systemd) | False positive rate < 1% |

---

## MITRE ATT&CK Coverage by Tactic

| Tactic | Techniques Covered |
|---|---|
| Credential Access | T1110.001, T1110.003, T1078, T1003.008 |
| Persistence | T1136.001, T1053.003, T1543.002 |
| Privilege Escalation | T1098, T1548.003 |
| Execution | T1059.004 |
| Defense Evasion | T1070.002 |

---

## Gaps — Not Covered

| Technique | Reason Not Covered | Priority |
|---|---|---|
| T1021.004 SSH Lateral Movement | Lab has single victim | Medium |
| T1040 Network Sniffing | No network tap in lab | Low |
| T1055 Process Injection | Requires Windows or advanced Linux setup | Medium |
