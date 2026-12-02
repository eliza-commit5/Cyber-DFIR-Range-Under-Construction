# 🚧 Malware IR Range — Under Construction 🚧

> **Status:** Phase 0 — planning & hardware prep. Nothing is deployed yet. Working on securing sufficient hardware or scaling and working with what I currently have.
> This repo documents the build of a small, isolated enterprise-style range for detonating malware and practicing incident response. Write-ups will land in [`writeups/`](writeups/) as the range comes online.

---

## What this is

A self-hosted, single-box cyber range built to:

- **Detonate real-world malware** inside a contained Active Directory environment
- **Practice the full IR lifecycle** — detection, scoping, timeline, containment, root cause
- **Produce public write-ups and detections** (Sigma / KQL / SPL) from what the malware actually does

Everything runs on one Proxmox host. The lab network is a **virtual, isolated bridge with no uplink** — infected VMs have no route to the home network or the internet. "The internet" is simulated by INetSim.

---

## Architecture

```mermaid
flowchart LR
    subgraph HOME["Home network"]
        HUB["Hub"]
        DESK["Analyst desktop<br/>Proxmox UI + offline analysis"]
        OTHER["Other household devices"]
        DESK --- HUB
        OTHER --- HUB
    end

    subgraph HOST["Proxmox VE host · 12 GB RAM · 256 GB SSD"]
        VMBR0["vmbr0 · management bridge<br/>Proxmox web UI :8006 only<br/>no lab VMs attached"]

        subgraph LAB["vmbr1 · isolated lab · 10.10.10.0/24 · NO uplink"]
            GW["GW01 · REMnux<br/>10.10.10.1<br/>INetSim fake internet<br/>tcpdump / Wireshark"]
            DC["DC01 · Windows Server 2022 Core<br/>10.10.10.10<br/>AD DS + DNS · range.lab"]
            WS["WS01 · Windows 10 Enterprise<br/>10.10.10.20<br/>Sysmon + PowerShell logging<br/>detonation target"]
        end

        EVD[("Evidence disk<br/>Velociraptor offline collections")]
    end

    HUB ---|"HTTPS :8006"| VMBR0
    WS -->|"Kerberos / LDAP / SMB"| DC
    WS -->|"DNS"| DC
    DC -->|"DNS forwarder"| GW
    WS -->|"HTTP/S + C2 attempts"| GW
    WS -.->|"post-detonation collection"| EVD
    EVD -.->|"exported via host after revert"| DESK
    LAB --x|"no route"| HUB
```

### Detonation workflow

```mermaid
flowchart TD
    A["Revert all VMs to clean snapshot"] --> B["Start packet capture on GW01"]
    B --> C["Stage sample on WS01<br/>(password-protected zip)"]
    C --> D["Detonate as domain user"]
    D --> E["Let it run<br/>observe network + host"]
    E --> F["Collect evidence<br/>Velociraptor offline collector + PCAP"]
    F --> G["Revert VMs to clean snapshot"]
    G --> H["Export evidence via Proxmox host"]
    H --> I["Investigate blind<br/>alert, scope, timeline, root cause"]
    I --> J["Publish write-up + detections<br/>hashes & defanged IOCs only"]
```

---

## Planned build

| VM | Role | OS | vCPU | RAM | Disk | IP |
|---|---|---|---|---|---|---|
| **GW01** | Fake internet, network capture | REMnux (INetSim) | 1 | 1 GB | 20 GB | 10.10.10.1 |
| **DC01** | Domain controller + DNS | Windows Server 2022 Core | 2 | 2 GB | 25 GB | 10.10.10.10 |
| **WS01** | Victim workstation | Windows 10 Enterprise | 2 | 4 GB | 40 GB | 10.10.10.20 |
| *Host* | Hypervisor | Proxmox VE | — | ~1.5 GB | — | home LAN (mgmt only) |

Domain: `range.lab` · Windows VMs run on Microsoft evaluation ISOs and are rebuilt as evals expire.

Full details: [`docs/architecture.md`](docs/architecture.md)

---

## Roadmap

- [ ] **Phase 0** — Identify host hardware, enable virtualization in BIOS, add a cheap GPU if needed for install
- [ ] **Phase 1** — Install Proxmox VE bare metal, lock down management access
- [ ] **Phase 2** — Build isolated `vmbr1` lab bridge, verify zero egress
- [ ] **Phase 3** — Deploy GW01 (REMnux + INetSim), DC01 (Server Core, AD DS), WS01 (domain-joined)
- [ ] **Phase 4** — Telemetry: Sysmon, PowerShell script block logging, packet capture, Velociraptor offline collector
- [ ] **Phase 5** — Clean baseline snapshots + first test detonation (benign / EICAR)
- [ ] **Phase 6** — First live-sample detonation and write-up
- [ ] **Future** — Upgrade hardware (64 GB+) and scale to [GOAD](https://github.com/Orange-Cyberdefense/GOAD) via [Ludus](https://docs.ludus.cloud), add a SIEM inside the range

Progress is tracked in [`docs/build-log.md`](docs/build-log.md).

---

## Safety

Containment rules for this range are in [`docs/safety.md`](docs/safety.md). The short version:

- Lab VMs attach to **`vmbr1` only** — never the management bridge
- No shared folders, clipboard, or USB passthrough while samples are live
- **No malware samples are stored in this repository.** Hashes and defanged IOCs only.

---

## Repo layout

```
.
├── README.md
├── docs/
│   ├── architecture.md   # Host, network, and VM design
│   ├── build-log.md      # Dated progress notes
│   └── safety.md         # Containment and handling rules
├── configs/
│   ├── proxmox/          # Network + VM configs (sanitized)
│   └── sysmon/           # Sysmon config used on Windows VMs
├── writeups/
│   └── TEMPLATE.md       # Incident write-up template
└── evidence/             # Placeholder — real evidence is never committed
```

---

*Built and maintained by [@eliza-commit5](https://github.com/eliza-commit5) for incident response and detection engineering practice.*
