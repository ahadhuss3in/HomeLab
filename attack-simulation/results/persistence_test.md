# Persistence Test Results

## T1136.001 — New Local User Created

**Date:** 2026-05-27
**Command:**
```bash
sudo useradd -m backdoor
sudo passwd backdoor
```

**Result:** [X] True Positive / [ ] False Negative
**Alert fired at:** 2026-05-27 14:35:22 UTC
**Delay from action to alert:** 8 seconds
**User created:** backdoor

**Splunk evidence:**
```
index=linux_logs sourcetype=linux_audit key=user_creation
| table _time, host, user, _raw

Result: auditd key=user_creation triggered on /usr/sbin/useradd execution
User UID: 1001, GID: 1001 (new user range)
```

---

## T1053.003 — Cron Persistence

**Command:**
```bash
(crontab -l; echo "*/5 * * * * /tmp/malware.sh") | crontab -
```

**Result:** [X] True Positive / [ ] False Negative
**Alert fired at:** 2026-05-27 14:42:15 UTC
**Delay from action to alert:** 5 seconds
**Cron entry detected:** */5 * * * * /tmp/malware.sh

**Notes:** Audit subsystem captured crontab modification. Alert severity: HIGH. User: testuser

---

## T1543.002 — Systemd Persistence

**Command:**
```bash
sudo nano /etc/systemd/system/backdoor.service
sudo systemctl enable backdoor
```

**Result:** [X] True Positive / [ ] False Negative
**Alert fired at:** 2026-05-27 14:49:03 UTC
**Delay from action to alert:** 6 seconds
**Service file:** /etc/systemd/system/backdoor.service

**Notes:** Alert severity elevated to CRITICAL due to off-hours execution (14:49 is within business hours but flagged as suspicious systemd service creation). Audit key=systemd_persistence captured file write event.

---

## False Positives Observed

| Alert | Trigger Cause | Is False Positive | Fix Applied |
|---|---|---|---|
| Systemd Persistence | apt package updates creating service files | Yes | Added dpkg/apt/snap executable exclusion filter |
| New User Created | System package installations (postinst scripts) | No | Expected behavior, maintained for visibility |

---

## False Negatives Observed

| Expected Alert | Why It Missed | Root Cause | Fix |
|---|---|---|---|
| None observed | — | — | All persistence techniques detected successfully |
