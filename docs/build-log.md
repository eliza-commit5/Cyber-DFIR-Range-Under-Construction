# Build Log

Dated notes on building the range: what was done, what was decided, what broke and how it was fixed. Newest entries go at the top of **Entries**.

---

## Status

| Phase | Description | Status | Started | Completed |
|---|---|---|---|---|
| 0 | Hardware identified, BIOS ready | 🟡 In progress | 2026-12-02 | |
| 1 | Proxmox installed and hardened | ⚪ Not started | | |
| 2 | Isolated `vmbr1` network verified | ⚪ Not started | | |
| 3 | GW01 / DC01 / WS01 deployed | ⚪ Not started | | |
| 4 | Telemetry configured | ⚪ Not started | | |
| 5 | Baselines + test detonation (EICAR) | ⚪ Not started | | |
| 6 | First live-sample write-up | ⚪ Not started | | |

**Legend:** ⚪ Not started · 🟡 In progress · 🟢 Done · 🔴 Blocked

---

## Hardware inventory

| Item | Value | Verified |
|---|---|---|
| Make / model | *TBD* | ☐ |
| CPU | *TBD* | ☐ |
| Virtualization (VT-x / AMD-V) | *TBD* | ☐ |
| Integrated graphics | *TBD* — if none, add-in GPU needed | ☐ |
| RAM | 12 GB | ☐ |
| Storage | 256 GB | ☐ |
| Storage type | *TBD* (SSD / HDD) | ☐ |
| NIC | *TBD* | ☐ |
| Operating system | None (bare) | ✅ |

---

## Decisions

Major design choices and why they were made. Changing one means adding a new entry here, not editing the old one.

| # | Date | Decision | Why | Alternatives considered |
|---|---|---|---|---|
| D1 | 2026-12-02 | Build on existing 12 GB / 256 GB box | Zero cost; get started now | Used workstation (HP Z440, Dell T5810, Lenovo P520) with 64 GB, postponed due to 2026 RAM pricing |
| D2 | 2026-12-02 | Proxmox VE bare metal | ~1.5 GB host overhead vs ~3–4 GB for a Windows host; snapshots; web UI; same platform Ludus uses | VMware Workstation or VirtualBox on Windows |
| D3 | 2026-12-02 | Virtual-only isolation (`vmbr1`, no port, no IP) | Home network is a single hub with no VLANs or firewall; isolation happens on the host | Physical segmentation, deferred until a firewall is added |
| D4 | 2026-12-02 | Minimal lab: 1 DC + 1 workstation + REMnux | Fits 12 GB; mirrors GOAD's mini lab layout | GOAD-Light (3 Windows VMs), doesn't fit |
| D5 | 2026-12-02 | Windows Server 2022 **Core** for DC01 | Saves ~2 GB RAM over Desktop Experience | Server with GUI |
| D6 | 2026-12-02 | Windows 10 Enterprise **LTSC 2021** eval for WS01 | Standard Win10 Enterprise eval no longer reliably downloadable; LTSC 2021 still offered | Windows 11 Enterprise eval (needs vTPM, more RAM) |
| D7 | 2026-12-02 | No in-range SIEM; offline collection (Velociraptor) + host PCAP | No RAM for a SIEM; forwarding to the desktop's Wazuh would break isolation | Wazuh agent forwarding through a firewall rule |
| D8 | 2026-12-02 | Files enter only via transfer ISO; evidence leaves only via a detachable disk | No network path, shared folders, or clipboard between lab and anything else | Shared folders, SCP from a lab VM |
| D9 | 2026-12-02 | Evidence extracted **before** rollback, with VM powered off | Snapshot rollback would otherwise wipe evidence on attached disks | Revert first, extract after |

---

## Open questions

| # | Question | Blocking | Notes |
|---|---|---|---|
| Q1 | What CPU is in the box? Does it support virtualization? | Phase 0 | Check case sticker or BIOS; Proxmox installer will warn if VT-x is missing |
| Q2 | Does the CPU have integrated graphics? | Phase 1 | If not, buy a ~$15–30 used Quadro K600 / NVS 310 (full height) |
| Q3 | Is the 256 GB drive an SSD? | Phase 3 | HDD will make Windows VMs very slow |
| Q4 | Which Ubuntu release does REMnux currently support? | Phase 3 | Check docs.remnux.org before downloading |
| Q5 | When to upgrade hardware? | Future | Watching used workstation and RAM prices |

---

## Entries

<!--
ENTRY TEMPLATE — copy above the newest entry

### YYYY-MM-DD — Short title
**Phase:** N · **Time spent:** ~Xh

**Done**
-

**Decisions** (add to the Decisions table if major)
-

**Problems & fixes**
| Problem | Cause | Fix |
|---|---|---|
| | | |

**Next**
-
-->

### 2026-12-02 — Project kickoff and design
**Phase:** 0 · **Time spent:** planning

**Done**
- Researched lab platforms: Ludus + GOAD (best fit long-term), DetectionLab (archived, ruled out), Splunk Attack Range (cloud-based, ruled out for live malware)
- Confirmed the entire software stack is free: Ludus community edition, GOAD, Proxmox (no-subscription), Sysmon, Velociraptor, REMnux/INetSim; Windows via evaluation media
- Priced hardware upgrades. 64 GB workstations are ~$450–600+ on eBay due to the AI-driven 2026 RAM price spike, so the upgrade is postponed.
- Settled on starting with the existing 12 GB / 256 GB box (no OS installed)
- Wrote architecture, safety rules, write-up template, and this log
- Created the GitHub repo

**Decisions**
- D1 – D9 above

**Problems & fixes**
| Problem | Cause | Fix |
|---|---|---|
| Home network is one hub; no way to segment | No managed switch / firewall yet | Isolation done virtually with `vmbr1` (D3) |
| Win10 Enterprise eval ISO unavailable | Microsoft redirects to Windows 11 | Use Win10 Enterprise LTSC 2021 eval (D6) |

**Next**
- Identify the CPU and model (Q1, Q2, Q3)
- Enable virtualization in the BIOS
- Make the Proxmox USB installer
- Download ISOs: Server 2022 eval, Win10 LTSC 2021 eval, virtio-win
