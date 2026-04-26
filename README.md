# Networking Labs

> Hands-on networking exercises with packet captures, command-line walkthroughs, and IR/DFIR-relevant analysis.

![Platform](https://img.shields.io/badge/Platform-LabEx%20%7C%20Wireshark%20%7C%20CLI-blue?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Networking%20Fundamentals-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow?style=flat-square)

---

## Purpose

This repo documents networking concepts the way a defender uses them — not as memorized theory, but as evidence in a packet capture, a line in a log, or an indicator in an investigation. Each writeup connects a hands-on exercise to a real IR/DFIR use case and, where applicable, a MITRE ATT&CK technique.

Background reading is the **Lammle CompTIA Network+ Study Guide** (chapters referenced per module). Network+ is studied for foundations only — the target exam is Security+.

---

## My Background & Goal

|  |  |
| --- | --- |
| **Coming from** | Project Management |
| **Target role** | IR/DFIR Analyst |
| **Why this repo** | Networking is the substrate every blue team alert sits on top of — you can't investigate what you don't understand |
| **Roadmap fit** | Phase 1 Foundations · supports Security+ and CDSA prep |

---

## Module Progress

```
Module 1 — Network Basics (MAC/IP/reachability):  ░░░░░░░░░░  In Progress
Module 2 — Packets & Frames (Wireshark intro):    ░░░░░░░░░░  Planned
Module 3 — TCP/UDP & Ports:                       ░░░░░░░░░░  Planned
Module 4 — OSI Model in Practice:                 ░░░░░░░░░░  Planned
Module 5 — DNS & DHCP Analysis:                   ░░░░░░░░░░  Planned
Module 6 — NAT & Routing Behavior:                ░░░░░░░░░░  Planned
Module 7 — Network Tools (tcpdump · Nmap):        ░░░░░░░░░░  Planned
Module 8 — Common Network Attacks (defender view):░░░░░░░░░░  Planned
```

---

## Repository Structure

```
networking-labs/
│
├── README.md                            ← You are here
├── TEMPLATE.md                          ← Standard writeup format
│
└── modules/
    ├── 01-network-basics/
    │   ├── README.md
    │   ├── exercises/
    │   └── pcaps/
    ├── 02-packets-and-frames/
    └── ...
```

Each module folder contains a module-level README, exercise writeups using the standard template, and any relevant `.pcap` or `.pcapng` files for the captures referenced.

---

## Writeup Format

Every exercise writeup follows the same structure:

1. **Summary** — what the exercise covered in 2–3 sentences
2. **Concepts** — networking concepts exercised, with brief explanations
3. **Walkthrough** — commands run, output observed, packets captured
4. **Tools Used** — table of tools with actual syntax
5. **IR/DFIR Takeaway** — how this concept appears in real investigations (logs, alerts, artifacts)
6. **MITRE ATT&CK Mapping** — relevant techniques (where applicable)
7. **References** — Lammle chapters, RFCs, or further reading

See [TEMPLATE.md](./TEMPLATE.md) for the canonical format.

---

## Tools Used Across the Repo

| Tool | Purpose |
| --- | --- |
| `ping` / `arp` / `ip` | Reachability, ARP cache, interface inspection |
| `nslookup` / `dig` | DNS resolution and record inspection |
| `tcpdump` | CLI packet capture |
| `wireshark` | GUI packet analysis |
| `nmap` | Host discovery and port scanning |
| LabEx sandbox | Browser-based Linux environment for exercises |

---

## How This Fits the Bigger Plan

| Phase | Focus | This Repo's Role |
| --- | --- | --- |
| **1 — Foundations** | Networking + Linux fundamentals | Primary content — every module landed here |
| **2 — SOC Foundations** | SOC L1, Security+, log analysis | Reference back when alerts touch network protocols |
| **3 — Investigations** | CDSA, Sherlocks, packet-level forensics | Foundational pcaps and walkthroughs feed deeper investigations |

---

## Connect

- 🔗 LinkedIn: [linkedin.com/in/esteban-gonzalez-3400ab233](https://www.linkedin.com/in/esteban-gonzalez-3400ab233)
- 💀 TryHackMe: [tryhackme.com/p/egonzalez.1679](https://tryhackme.com/p/egonzalez.1679)
- 📂 Companion repos: [tryhackme-writeups](https://github.com/egonzalez071679/tryhackme-writeups) · [labex-writeups](https://github.com/egonzalez071679/labex-writeups)
