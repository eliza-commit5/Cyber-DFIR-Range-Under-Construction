# Architecture

> 🚧 **Under construction.** This is the target design. Values marked *TBD* are filled in as the host is identified and each build phase is completed.

## Overview

The range is a single Proxmox VE host running three VMs on an isolated virtual network. One Windows workstation is the detonation target, a Windows Server Core box provides Active Directory, and a REMnux box pretends to be the internet. Evidence is collected offline and analyzed on a separate desktop that never touches the lab network.

| Design goal | How it's met |
|---|---|
| Realistic enough for IR practice | Domain-joined workstation, real AD, standard Windows logging |
| Contained | Lab bridge has no physical port and no host IP |
| Fits 12 GB RAM | Server Core DC, small Linux gateway, no in-range SIEM |
| Repeatable | Every VM reverts to a `clean-baseline` snapshot after each detonation |
| Portfolio-ready | Every detonation produces a case folder and a write-up |

---

## Host

| Item | Value |
|---|---|
| Hypervisor | Proxmox VE (bare metal) |
| Make / model | *TBD* |
| CPU | *TBD* — must support VT-x or AMD-V |
| RAM | 12 GB |
| Storage | 256 GB SSD — ext4 root + `local-lvm` thin pool for VM disks |
| NIC | 1 × onboard, to the home hub (management only) |
| Video | Add-in GPU if the CPU has no integrated graphics (install and troubleshooting only) |
| Host tools | `tmux`, `p7zip-full`, `genisoimage`, `tcpdump` |

### Resource budget

| Consumer | RAM | Disk |
|---|---|---|
| Proxmox host | ~1.5 GB | ~20 GB (OS + ISOs) |
| GW01 | 1 GB | 20 GB |
| DC01 | 2 GB | 25 GB |
| WS01 | 4 GB | 40 GB |
| Snapshots + case evidence | — | ~60 GB |
| **Headroom** | **~3.5 GB** | **~90 GB** |

---

## Network

```mermaid
flowchart TB
    subgraph PHYS["Physical"]
        HUB["Home hub"]
        DESK["Analyst desktop"]
        DESK --- HUB
    end

    subgraph PVE["Proxmox host"]
        NIC["Physical NIC"]
        VMBR0["vmbr0<br/>host management IP<br/>web UI :8006"]
        VMBR1["vmbr1<br/>no ports · no IP<br/>10.10.10.0/24"]
        GW["GW01 · 10.10.10.1"]
        DC["DC01 · 10.10.10.10"]
        WS["WS01 · 10.10.10.20"]
        NIC --- VMBR0
        GW --- VMBR1
        DC --- VMBR1
        WS --- VMBR1
    end

    HUB --- NIC
    VMBR1 --x|"no bridge port, no routing"| VMBR0
```

### Bridges

| Bridge | Physical port | Host IP | Attached | Purpose |
|---|---|---|---|---|
| `vmbr0` | Onboard NIC → home hub | Yes (static, home LAN) | Host only | Proxmox web UI from the analyst desktop |
| `vmbr1` | **None** | **None** | GW01, DC01, WS01 | Isolated lab network |

```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
#Isolated malware lab — no uplink
```

### Why this is isolated without VLANs or a firewall
- `vmbr1` has no physical port, so its frames can't reach the hub.
- The host has no IP on `vmbr1`, so it can't route lab traffic anywhere.
- IP forwarding on the host is off (`net.ipv4.ip_forward = 0`).
- Every lab VM has exactly one NIC, and it's on `vmbr1`.
- GW01 has no default route, so even it can't send traffic out.

The home network can be a single dumb hub and this still holds. The only traffic the host puts on the hub is its own management traffic (HTTPS to the web UI).

### Isolation checks (run before every session)

```bash
grep -H 'net[0-9]' /etc/pve/qemu-server/*.conf   # every NIC: bridge=vmbr1
ip -br addr show vmbr1                           # no inet address
ip -br link show master vmbr1                    # only VM tap interfaces
sysctl net.ipv4.ip_forward                       # 0
tcpdump -ni vmbr0 net 10.10.10.0/24              # zero packets while the lab is active
```

---

## Virtual machines

| VMID | Name | OS | vCPU | RAM | Disk | IP | Gateway | DNS |
|---|---|---|---|---|---|---|---|---|
| 100 | GW01 | Ubuntu + REMnux | 1 | 1 GB | 20 GB | 10.10.10.1/24 | none | — |
| 101 | DC01 | Windows Server 2022 Core (eval) | 2 | 2 GB | 25 GB | 10.10.10.10/24 | 10.10.10.1 | 127.0.0.1 |
| 102 | WS01 | Windows 10 Enterprise LTSC 2021 (eval) | 2 | 4 GB | 40 GB | 10.10.10.20/24 | 10.10.10.1 | 10.10.10.10 |

**Common Proxmox settings:** machine `q35`, VirtIO SCSI single controller, VirtIO NIC on `vmbr1`, CPU type `host`, memory ballooning off, QEMU guest agent on (Windows). Windows VMs load VirtIO storage and network drivers from `virtio-win.iso` during install.

### GW01 — fake internet
- REMnux on Ubuntu, with **INetSim** bound to `10.10.10.1`
- `dns_default_ip 10.10.10.1`: every hostname resolves to GW01
- iptables `REDIRECT` on `ens18` catches connections to hard-coded IPs
- Answers DNS, HTTP/S, SMTP, FTP and more with fake responses; logs every request
- Booted only during detonations

### DC01 — domain controller
- Server Core (no GUI) to save roughly 2 GB of RAM over Desktop Experience
- Roles: **AD DS** and **DNS**
- Forest/domain: `range.lab` (NetBIOS `RANGE`)
- DNS forwarder → `10.10.10.1`, so external lookups reach INetSim
- Seeded with a small org: standard users, an IT admin, a helpdesk group, and a service account with an SPN. That gives credential theft and lateral movement realistic targets.

### WS01 — detonation target
- Domain-joined to `range.lab`
- Samples run as a **standard domain user**, not a local admin
- Microsoft Defender **disabled** in the `clean-baseline` snapshot. An optional `defender-on` snapshot is kept for detection-focused scenarios.
- Has 7-Zip (to open `infected`-protected archives) and the Velociraptor offline collector staged locally

### Evaluation licensing
Windows VMs use Microsoft evaluation media (Server: 180 days, Windows 10 LTSC: 90 days). When an evaluation expires, the VM is rebuilt from the build guides and a new `clean-baseline` is taken.

---

## Telemetry

| Source | Host(s) | Captures |
|---|---|---|
| **Sysmon** (sysmon-modular config) | DC01, WS01 | Process creation, network connections, file creates, registry, image loads, WMI, DNS queries |
| **Advanced audit policy** | DC01, WS01 | Logons (4624/4625), special logons (4672), process creation with command line (4688), service installs (4697), scheduled tasks (4698), account and group changes |
| **Kerberos auditing** | DC01 | TGT/TGS requests (4768/4769) for Kerberoasting and ticket abuse |
| **PowerShell logging** | DC01, WS01 | Script block (4104) and module logging |
| **Packet capture** | Proxmox host on `vmbr1` | All lab traffic, captured passively by the host |
| **INetSim logs** | GW01 | Every fake service request the malware made |
| **Velociraptor offline collector** | WS01 (DC01 if touched) | Post-detonation triage: event logs, prefetch, registry hives, persistence, running processes, network state |

Logging is applied per machine with `auditpol` and registry settings rather than Group Policy. That avoids needing RSAT or internet access inside the lab. Event log sizes are raised so detonation activity isn't overwritten.

---

## Data flows

```mermaid
flowchart LR
    subgraph IN["Into the lab"]
        SRC["Sample source<br/>e.g. MalwareBazaar"]
        TOOLS["Tools<br/>Sysmon, 7-Zip, collector"]
        ISO["Transfer ISO<br/>built on host"]
        SRC -->|"password-protected zip<br/>downloaded on host"| ISO
        TOOLS -->|"copied to host"| ISO
    end

    subgraph LABF["Lab"]
        WS1["WS01"]
        EDISK[("Evidence disk<br/>attached per case")]
        WS1 -->|"collector output"| EDISK
    end

    subgraph OUT["Out of the lab"]
        HOSTC["Host case folder<br/>/root/cases/case-id"]
        DESKA["Analyst desktop<br/>offline analysis"]
        HOSTC -->|"7z archive + SHA256"| DESKA
    end

    ISO -->|"attached as virtual CD-ROM"| WS1
    EDISK -->|"VM off → disk detached<br/>→ mounted read-only on host"| HOSTC
    PCAP["Host tcpdump on vmbr1"] --> HOSTC
```

### Into the lab
Nothing enters the lab over a network. Files are packed into an ISO on the Proxmox host (`genisoimage`) and attached to the VM as a virtual CD-ROM. No shared folders, clipboard, or USB passthrough is ever used.

### Out of the lab
1. A fresh 16 GB **evidence disk** is hot-attached to WS01 after detonation.
2. The Velociraptor offline collector writes its archive to that disk.
3. WS01 is shut down and the disk is detached in Proxmox.
4. The host mounts the disk **read-only, noexec** and copies the collection into the case folder.
5. The evidence disk is deleted and WS01 is rolled back to `clean-baseline`.
6. The case folder (collection + PCAP + hashes) is archived with 7-Zip and copied to the analyst desktop.

The evidence disk is never attached when the baseline snapshot is taken, so a rollback can't erase or recycle it.

---

## Snapshots

| VM | Snapshot | Contents |
|---|---|---|
| GW01 | `clean-baseline` | REMnux configured, INetSim ready |
| DC01 | `clean-baseline` | Domain built, users seeded, logging on |
| WS01 | `clean-baseline` | Domain-joined, logging on, tools staged, Defender off |
| WS01 | `defender-on` *(optional)* | Same as above with Defender enabled |

All three VMs roll back after every detonation, including DC01 and GW01, since malware may have touched them through the domain or the network.

---

## Limits of this design

| Limitation | Impact | Planned fix |
|---|---|---|
| One workstation | Limited lateral movement | More hosts after the RAM upgrade |
| No live SIEM | Detection is reconstructed after the fact, not alerted in real time | In-range Wazuh or Elastic after the upgrade |
| Fake internet only | Samples that need real C2 responses may stall | Documented in each write-up. A VPN-egress design may come later. |
| Evaluation licenses | VMs need periodic rebuilds | Accepted. Rebuilds also refresh the baseline. |

## Future state

With a 64 GB-class host (e.g. HP Z440 / Dell T5810 / Lenovo P520):
- Rebuild as range-as-code with **Ludus**
- Replace the single-DC lab with **GOAD** (multi-domain AD)
- Add more workstations and a member server
- Add an in-range SIEM on `vmbr1`
