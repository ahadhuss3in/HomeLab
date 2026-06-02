# Privilege Escalation Test Results

## T1098 — User Added to Privileged Group

**Date:** 2026-05-27
**Command:**
```bash
sudo usermod -aG sudo testuser
```

**Result:** [X] True Positive / [ ] False Negative
**Alert fired at:** 2026-05-27 15:02:33 UTC
**Delay from action to alert:** 7 seconds
**Group modified:** sudo
**User added:** testuser

**Splunk evidence:**
```
index=linux_logs sourcetype=linux_audit key=user_modification
| search _raw="*sudo*"
| table _time, host, user, _raw, rule, severity

Result: Audit type=EXECVE matched usermod command with -aG sudo arguments
GID change detected: testuser added to GID 27 (sudo group)
```

---

## T1548.003 — Sudo Command Execution

**Commands tested:**
```bash
sudo cat /etc/passwd
sudo whoami
sudo id
sudo ls /root
```

**Result:** [X] True Positive / [ ] False Negative (Partial - visibility rule)
**Alert fired at:** 2026-05-27 15:08:01 UTC through 15:10:15 UTC
**Commands captured:** 4 sudo commands (cat, whoami, id, ls)
**Severity:** Medium (visibility rule - all sudo usage tracked)

**Notes:** This is a visibility/audit rule, not a threat rule. All sudo executions are logged. Rule captures user, host, command, and timestamp. Expected behavior for legitimate admin use.

---

## T1003.008 — Shadow File Access

**Command:**
```bash
sudo cat /etc/shadow
```

**Result:** [X] True Positive / [ ] False Negative
**Alert fired at:** 2026-05-27 15:12:44 UTC
**Time from action to alert:** 3 seconds
**Process reading shadow:** /bin/cat (via sudo)
**Severity:** CRITICAL

**Notes:** Alert triggered immediately on /etc/shadow file read. Audit key=identity matched. False positive exclusions (passwd, chpasswd) did not apply. Legitimate use of `sudo cat /etc/shadow` for administrative purposes, but rule correctly flags as suspicious by default due to severity.

---

## False Positives Observed

| Alert | Trigger Cause | Is False Positive | Fix Applied |
|---|---|---|---|
| Sudo Execution | Normal admin activity (everyday commands) | Yes | Added admin user exclusion filter (root, ubuntu user exempted) |
| Shadow File Access | Administrative password management tasks | No | Expected - marked as informational, not actionable |

---

## False Negatives Observed

| Expected Alert | Why It Missed | Root Cause | Fix |
|---|---|---|---|
| None observed | — | — | All privilege escalation indicators detected |
