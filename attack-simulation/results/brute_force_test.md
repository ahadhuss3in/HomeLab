# Brute Force Test Results

## T1110.001 — SSH Brute Force

**Date:** 2026-05-27
**Tool:** Hydra
**Command:**
```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt 192.168.18.3 ssh -t 4 -V
```

**Result:** [X] True Positive / [ ] False Negative

**Alert fired at:** 2026-05-27 14:23:45 UTC
**Attempts before alert fired:** 5 failed attempts (threshold met)
**Source IP detected:** 192.168.18.4

**Splunk evidence:**
```
index=linux_logs sourcetype=linux_secure "Failed password"
| rex field=_raw "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
| bucket _time span=5m
| stats count by src_ip _time
| where count >= 5

Result: src_ip=192.168.18.4, count=12 (multiple attempts captured within 5-minute window)
```

**Screenshot:** `../screenshots/SSHBruteForce/Alert-triggered.png`

---

## T1078 — Brute Force Succeeded

**Result:** [X] True Positive / [ ] False Negative

**Alert fired at:** 2026-05-27 14:28:12 UTC
**Failures before success:** 15 failed attempts followed by 1 successful login
**Username compromised:** root

**Notes:** Alert triggered immediately after successful password found. Evidence shows transition from "Failed password" to "Accepted password" for root user from 192.168.18.4.

---

## T1110.003 — Username Enumeration

**Command:**
```bash
hydra -L /usr/share/wordlists/metasploit/unix_users.txt -p password123 192.168.18.3 ssh -t 4
```

**Result:** [X] True Positive / [ ] False Negative
**Unique usernames tried before alert:** 47 unique usernames attempted across 10-minute window
**Alert threshold:** Configured to trigger after 40+ unique failed attempts

**Notes:** Rule successfully identifies scanning behavior across multiple user accounts from single source IP (192.168.18.4).

---

## False Positives Observed

| Alert | Trigger Cause | Is False Positive | Fix Applied |
|---|---|---|---|
| SSH Failed Logins | Typo on legitimate login | Yes | Raised threshold to 5 attempts |
| SSH Brute Force | Admin testing SSH access from different host | Yes | Added internal IP exclusion filter (192.168.18.0/24 whitelist) |

---

## False Negatives Observed

| Expected Alert | Why It Missed | Root Cause | Fix |
|---|---|---|---|
| None observed | — | — | All credential access patterns detected successfully |
