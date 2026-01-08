# Splunk Detections — Windows Security Lab

## Data Assumptions
- index=security_lab
- sourcetype=_json
- Windows Security Event IDs present (4624, 4625, 4672, 4735, 4798, 4799)
- Fields used: _time, Id, MachineName, Message
- Log data normalized from EVTX to JSON prior to ingestion

---

## Detection 1 — Failed Logons (4625)

### SPL
```spl
index=security_lab sourcetype=_json Id=4625
| table _time MachineName Message
```
### What it detects
Detects failed authentication attempts on the system.

### Why it matters
Repeated failed logons may indicate brute-force attacks, password spraying, or misconfigured services attempting to authenticate with invalid credentials.

---

## Detection 2 — Successful Logons (4624)
```spl
index=security_lab sourcetype=_json Id=4624
| table _time MachineName Message
```
### What it detects

Detects successful authentication events on the system.

### Why it matters

Establishes a baseline of normal login behavior and allows correlation with failed logons to identify suspicious access.

---

## Detection 3 — Privileged Logons (4672)
```spl
index=security_lab sourcetype=_json Id=4672
| table _time MachineName Message
```
### What it detects

Detects logons where special administrative privileges were assigned.

### Why it matters

Privileged accounts are high-value targets for attackers and misuse can lead to full system compromise.

---

## Detection 4 — Local Group Modified (4735)

```spl
index=security_lab sourcetype=_json Id=4735
| table _time MachineName Message
```
### What it detects

Detects modifications to local group configurations.

### Why it matters

Unauthorized group changes can be used to escalate privileges or maintain persistence.

---

## Detection 5 — Group Enumeration (4798 / 4799)
```spl
index=security_lab sourcetype=_json (Id=4798 OR Id=4799)
| stats count by Id, MachineName
| sort - count
```
### What it detects

Detects enumeration of local or domain group memberships.

### Why it matters

Enumeration activity is often part of attacker reconnaissance prior to privilege escalation or lateral movement.

---