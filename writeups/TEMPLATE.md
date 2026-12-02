<!--
  HOW TO USE THIS TEMPLATE
  1. Copy this file to writeups/<case-id>/README.md   (case-id = YYYYMMDD-family, e.g. 20270115-asyncrat)
  2. Fill every section. Delete guidance comments like this one before publishing.
  3. Pre-publish checklist is at the bottom — every box must be ticked.
  HTML comments like this one do not render on GitHub, so they are safe to leave while drafting.
-->

# [Family / Sample Name] — Incident Write-up

> **Case ID:** `YYYYMMDD-family` · **Status:** Draft / Final · **Analyst:** [@eliza-commit5](https://github.com/eliza-commit5)

| | |
|---|---|
| **Date detonated** | YYYY-MM-DD |
| **Malware family** | e.g. AsyncRAT |
| **Category** | RAT / Loader / Infostealer / Ransomware / Other |
| **Sample SHA256** | `...` |
| **Sample source** | e.g. MalwareBazaar (tag, upload date) |
| **Simulated initial access** | e.g. Phishing attachment (.lnk in ZIP), malicious download |
| **Patient zero** | WS01 · `RANGE\username` (standard user) |
| **Defender state** | Off (`clean-baseline`) / On (`defender-on`) |
| **Severity (if this were real)** | Low / Medium / High / Critical |

---

## 1. Executive summary
<!-- 3–5 sentences for a non-technical reader: what happened, what the malware did, what was at risk, how it was contained. No jargon. -->

## 2. Key findings
<!-- Bullet the 3–6 things a SOC lead needs to know. -->
- **Execution:**
- **Persistence:**
- **Credential access:**
- **Command and control:**
- **Impact:**

---

## 3. Environment
<!-- Keep this short; link to the architecture doc for detail. -->
Detonated in the [Malware IR Range](../../docs/architecture.md): a single-DC `range.lab` domain on an isolated network with simulated internet (INetSim). No real external connectivity.

| Host | Role | Involved? |
|---|---|---|
| WS01 (10.10.10.20) | Victim workstation | ✅ |
| DC01 (10.10.10.10) | Domain controller | ✅ / ❌ |
| GW01 (10.10.10.1) | Fake internet | Network responses only |

**Limitations of this run:**
<!-- e.g. "C2 never returned a real tasking, so post-exploitation behavior was not observed." -->

---

## 4. Detonation details

| | |
|---|---|
| **Delivery method** | e.g. Transfer ISO → extracted on Desktop |
| **Execution** | e.g. Double-clicked `invoice.lnk` as `RANGE\jsmith` |
| **Detonation time (UTC)** | YYYY-MM-DD HH:MM:SS |
| **Observation window** | e.g. 15 minutes |
| **Collection time (UTC)** | YYYY-MM-DD HH:MM:SS |

---

## 5. Detection
<!-- Write this as if you were the SOC analyst who caught it. What fired or would have fired first? -->

| First signal | Source | Event ID / Rule | Time (UTC) |
|---|---|---|---|
| e.g. Unsigned binary spawned from `%APPDATA%` | Sysmon | 1 | |

**How it would be caught in production:**
<!-- Which EDR/SIEM logic would surface this. Mention gaps honestly. -->

---

## 6. Timeline
<!-- Chronological, UTC. One row per meaningful event. Source = where you found it. -->

| Time (UTC) | Host | Event | Source |
|---|---|---|---|
| | WS01 | Sample executed | Sysmon 1 |
| | WS01 | | |
| | GW01 | First DNS request | PCAP / INetSim |
| | DC01 | | Security 4769 |

---

## 7. Attack flow

```mermaid
flowchart LR
    A["Initial access<br/>e.g. LNK in ZIP"] --> B["Execution<br/>e.g. PowerShell download cradle"]
    B --> C["Persistence<br/>e.g. Run key"]
    B --> D["Defense evasion<br/>e.g. Process injection"]
    D --> E["Credential access<br/>e.g. LSASS access"]
    E --> F["Command and control<br/>e.g. HTTPS beacon"]
```

<!-- Edit node labels to match what you observed. Remove stages that didn't happen. -->

---

## 8. Technical analysis

### 8.1 Execution
<!-- Process tree, command lines, parent/child relationships. Paste relevant Sysmon 1 / 4688 entries (trimmed). -->

```
parent.exe (PID)
└── child.exe (PID)  "command line"
```

### 8.2 Persistence
<!-- Registry keys, scheduled tasks, services, startup folder, WMI. Include exact paths. -->

### 8.3 Defense evasion
<!-- Injection, AMSI/ETW tampering, masquerading, log clearing. -->

### 8.4 Credential access
<!-- LSASS access (Sysmon 10), browser credential theft, Kerberoasting (4769 with RC4). -->

### 8.5 Discovery & lateral movement
<!-- whoami/net/nltest commands, SMB to DC, remote service creation. -->

### 8.6 Command and control
<!-- Domains, IPs, ports, beacon interval, user agent, protocol. Defang everything. Note what INetSim returned. -->

| Indicator | Detail |
|---|---|
| Protocol / port | |
| Beacon interval | |
| User-Agent | |
| URI pattern | |

### 8.7 Impact / objectives
<!-- What was the malware trying to achieve? Data staged, files encrypted, nothing observed? -->

---

## 9. MITRE ATT&CK mapping

| Tactic | Technique | ID | Evidence |
|---|---|---|---|
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 | |
| Execution | | | |
| Persistence | | | |
| Defense Evasion | | | |
| Credential Access | | | |
| Discovery | | | |
| Command and Control | | | |

---

## 10. Indicators of compromise
<!-- DEFANG EVERYTHING: hxxp://, example[.]com, 10.10.10[.]20. No live, clickable infrastructure. -->

### File
| Name | SHA256 | Path | Notes |
|---|---|---|---|
| | | | Original sample |
| | | | Dropped payload |

### Network
| Type | Value | Context |
|---|---|---|
| Domain | `example[.]com` | C2 |
| IP | `0.0.0[.]0` | Hard-coded fallback |
| URL | `hxxps://example[.]com/gate.php` | Check-in |

### Host
| Type | Value |
|---|---|
| Registry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\...` |
| Scheduled task | |
| Mutex | |
| Service | |

---

## 11. Detections
<!-- Write at least one rule per data source you used. Store full rules under detections/ and link them. -->

### Sigma
```yaml
title: [Behavior name]
id: <generate a UUID>
status: experimental
description: Detects ...
references:
    - https://github.com/eliza-commit5/<repo>/tree/main/writeups/<case-id>
author: Eliza Belcher
date: YYYY-MM-DD
tags:
    - attack.execution
    - attack.t1059.001
logsource:
    product: windows
    category: process_creation
detection:
    selection:
        ParentImage|endswith: '\explorer.exe'
        Image|endswith: '\powershell.exe'
        CommandLine|contains: ''
    condition: selection
falsepositives:
    - Unknown
level: medium
```

### KQL (Microsoft Defender XDR)
```kql
DeviceProcessEvents
| where Timestamp > ago(7d)
| where InitiatingProcessFileName =~ ""
| where ProcessCommandLine has ""
| project Timestamp, DeviceName, AccountName, InitiatingProcessFileName, FileName, ProcessCommandLine
```

### SPL (Splunk + Sysmon)
```spl
index=sysmon EventCode=1 ParentImage="*\\explorer.exe" Image="*\\powershell.exe"
| table _time host User ParentImage Image CommandLine
```

**Validation:** <!-- Did each rule fire against this case's data? Note true positives and any false positives seen in the clean baseline. -->

---

## 12. Containment, eradication & recovery
<!-- What you'd do in a real environment, in order. -->

| Phase | Action |
|---|---|
| Containment | e.g. Isolate host via EDR, disable `jsmith`, block C2 domains |
| Eradication | e.g. Remove persistence, reimage WS01 |
| Recovery | e.g. Reset credentials exposed on WS01, monitor for re-infection |
| Scope check | e.g. Hunt for hash and C2 across the fleet |

*In the range: all VMs rolled back to `clean-baseline` after evidence extraction.*

---

## 13. Lessons learned
<!-- Be honest — this is the part hiring managers read. -->
- **What worked:**
- **What I missed first time:**
- **Telemetry gaps:**
- **What I'd tune or add to the range:**

---

## Appendix A — Evidence inventory
<!-- Hashes from the host case folder (sha256sum). Raw evidence is NOT published. -->

| File | SHA256 | Description |
|---|---|---|
| `collection.zip` | | Velociraptor offline collection (WS01) |
| `lab.pcap` | | Host capture on vmbr1 |
| `inetsim/` | | INetSim service logs |

## Appendix B — Tools used
| Tool | Version | Purpose |
|---|---|---|
| Sysmon | | Host telemetry |
| Velociraptor | | Offline collection |
| Wireshark | | PCAP analysis |
| | | |

## References
<!-- Vendor reports, sandbox results, MalwareBazaar page, ATT&CK pages. -->
-

---

<!--
PRE-PUBLISH CHECKLIST
[ ] No malware, payloads, or raw evidence committed
[ ] All network IOCs defanged
[ ] No home network IPs, hostnames, or usernames in text or screenshots
[ ] No employer data, names, or tooling screenshots
[ ] Detections tested against this case's data
[ ] Guidance comments removed
-->
