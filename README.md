# Nmap--Fastscanner
Nmap-Fastscanner
<h1 align="center">⚡ FASTSCAN ⚡</h1>
<h3 align="center">High-Performance Two-Tier Port Scanner</h3>
<p align="center">
  <em>Inspired by Nmap, RustScan & Masscan — built for real-world pentesting.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scan%20Speed-Ultra%20Fast-0cf?style=for-the-badge">
  <img src="https://img.shields.io/badge/Architecture-Two--Tier-1E90FF?style=for-the-badge">
  <img src="https://img.shields.io/badge/OS%20Detection-Enabled-9400D3?style=for-the-badge">
  <img src="https://img.shields.io/badge/Scripts-NSE%20Compatible-blueviolet?style=for-the-badge">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge">
  <img src="https://img.shields.io/badge/Supports-TCP%20%7C%20UDP%20%7C%20SYN-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/CIDR%20Scan-Yes-blueviolet?style=for-the-badge">
</p>

---

# 🚀 Overview

**FASTSCAN** is an **asynchronous, high-performance, two-tier port scanner** designed for serious cybersecurity work.

It combines:
- ⚡ **Tier 1: Rapid discovery scanning**  
- 🔎 **Tier 2: Deep inspection & service fingerprinting**  
- 🎯 **NSE-style script engine**  
- 🛰 **CIDR scanning**  
- 🔐 **TLS/SSL analysis**  
- 👁 **OS fingerprinting**  
- 📡 **UDP scanning**  
- 💠 **Live terminal UI (Rich)**

FASTSCAN has the architecture of **RustScan + Nmap**, but written entirely in Python with full async support.

---

⭐ Author

Project by Mani Vidyadhar
GitHub: https://github.com/manividyadhar

# 🧩 Features

### **Two-Tier Architecture**
- **Tier 1 (Discovery)**  
  Very fast TCP/UDP scanning using async sockets.  

- **Tier 2 (Detail)**  
  Deep fingerprinting, banner grabbing, TLS detection, framework ID, OS heuristics.

---

### **Service Database Builder**
Automatically builds a database using:
- `/usr/share/nmap/nmap-services`
- `/etc/services`
- Python’s `socket.getservbyport`
- Built-in fallback database  
- Saves to: `~/.fastscan/services.json`

---

### **NSE-Style Script Engine**
Scripts auto-generated on first run:
- `http-title.py`
- `ssh-banner.py`
- `ftp-anon.py`
- `ssl-cert.py`

Each script defines:

def probe(port, protocol): ...
async def run(...): ...

CIDR Range Scanning

✔ Expands IP ranges
✔ Tracks each host
✔ Limits huge subnets
✔ Displays progress UI

OS Detection

Correlates:

TCP TTL

Window size

Banner heuristics

Protocol signatures

Multi-port fingerprinting

UDP Scanning

Supports:

DNS

SNMP

NTP

TFTP

DHCP

Generic UDP probes

Output Options

💠 Rich terminal tables

🧾 JSON export

📝 Saved logs in ~/.fastscan/scan.log

🏗 Architecture Diagram





<img width="235" height="606" alt="image" src="https://github.com/user-attachments/assets/fce9e5d8-73c8-4bbe-8e97-286e562cb242" />







📦 Installation
Requirements

Python 3.10+

Linux recommended

Optional root for SYN scan

scapy for SYN scan

rich for UI

Install:
pip install rich scapy

🏁 Usage
Basic TCP Scan
python fastscan.py -t 192.168.1.10 -p 1-1000

UDP Scan
python fastscan.py -t 192.168.1.10 -p 53,123 --udp

SYN Scan
sudo python fastscan.py -t 10.0.0.5 -p 1-1000 --syn

CIDR Scan
python fastscan.py -t 192.168.1.0/24 -p 1-1000

Run All Scripts
python fastscan.py -t 192.168.1.10 -p 1-500 --scripts

JSON Output
python fastscan.py -t 10.0.0.1 -p 1-1000 -o results.json --json

Refresh Service DB
python fastscan.py --refresh-db

🖼 Terminal Screenshot (Simulated)
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                            FASTSCAN v2.1                             ┃
┃          High-Performance Two-Tier Asynchronous Port Scanner         ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

[ LEGAL NOTICE ]
Only scan systems you own or have written permission to test.

[ TARGET ]      192.168.1.10
[ PORTS ]       1–1000
[ PROTOCOL ]    TCP
[ SCRIPTS ]     ENABLED

┏━━━━━━━━━━━━━━┳━━━━━━┳━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━┓
┃ Target       ┃ Port ┃ Proto┃ State  ┃ Service              ┃
┡━━━━━━━━━━━━━━╇━━━━━━╇━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━┩
│ 192.168.1.10 │ 22   │ tcp  │ OPEN   │ ssh (OpenSSH 8.4)    │
│ 192.168.1.10 │ 80   │ tcp  │ OPEN   │ http (Apache 2.4.57) │
│ 192.168.1.10 │ 443  │ tcp  │ OPEN   │ https (nginx 1.22)   │
└──────────────┴──────┴──────┴────────┴──────────────────────┘

[ SUMMARY ]
• Open Ports: 3
• Scan Time: 1.42s
• OS Guess: Linux/Unix

Screenshots

https://github.com/manividyadhar/FASTSCAN-Advanced-Two-Tier-Port-Scanner/tree/FASTSCAN/FastScan_Screenshots


📚 JSON Output Example
{
  "target": "192.168.1.10",
  "port": 22,
  "protocol": "tcp",
  "state": "open",
  "service": "ssh",
  "version": "OpenSSH 8.4",
  "banner": "SSH-2.0-OpenSSH_8.4",
  "os_guess": "Linux/Unix",
  "timestamp": "2024-01-12T10:12:45"
}

🧠 How It Works
Tier 1 — Discovery

Fast async connect attempts

SYN packets (optional)

UDP heuristics

Only open/filtered ports forwarded

Tier 2 — Deep Analysis

Banner grabbing

TLS inspection

Framework detection (Apache, Nginx, Django, Node, Express, IIS)

Script engine execution

OS heuristics

🛠 Script Engine
Script Example
def probe(port, protocol):
    return port == 80

async def run(target, port, protocol, banner):
    return {"title": "Example"}


Stored under:

~/.fastscan/scripts/

⚠ Legal Warning

Scanning networks without authorization is illegal.

Use FASTSCAN only on systems you own or have explicit permission to test.

👨💻 Contributing

Pull requests welcome!

Roadmap:

More NSE scripts

Better OS fingerprints

Web GUI

Rust-based Tier 1 engine

📜 License

MIT License
Free to modify and distribute with attribution.



Multi-port correlation for accuracy

✅ UDP Support

DNS, SNMP, NTP, DHCP, TFTP probing

Detects open, closed, and filtered

✅ Rich Terminal UI

Live tables

Progress bars

Open ports counter

Real-time event updates

Legal advisory notice

✅ Output Options

JSON streaming output

Rich tables

Logging under ~/.fastscan/scan.log

🏗 Project Architecture
FASTSCAN
│
├── Tier 1 (Discovery Layer)
│     ├── TCP Connect Scan
│     ├── TCP SYN Scan (Scapy)
│     ├── UDP Scan
│     └── Rapid port state detection
│
├── Tier 2 (Detail Layer)
│     ├── Banner grabbing
│     ├── Service & version detection
│     ├── TLS/SSL detection
│     ├── Script Engine (NSE-like)
│     └── OS Fingerprinting
│
├── Service Database System
│     ├── Load nmap-services
│     ├── Load /etc/services
│     ├── Auto-fallback + enhancements
│     └── Cache DB to ~/.fastscan/services.json
│
├── Script Engine
│     ├── probe() → decides if script is applicable
│     └── run() → executes script asynchronously
│
├── CIDR Engine
│     ├── Expand IP ranges
│     └── Live progress tracking
│
└── Output Manager
      ├── Live UI (Rich)
      ├── JSON export
      └── Logging system

📦 Installation
Requirements

Python 3.10+

Linux recommended

Optional: root privileges (for SYN scanning)

Optional: Scapy library

Install dependencies:
pip install rich scapy

🏁 Usage
Basic Scan
python fastscan.py -t 192.168.1.10 -p 1-1000

CIDR Range Scan
python fastscan.py -t 192.168.1.0/24 -p 1-500

Enable SYN Scan
sudo python fastscan.py -t 10.0.0.5 -p 1-1000 --syn

UDP Scan
python fastscan.py -t target.com -p 53,161,123 --udp

Run All NSE-Style Scripts
python fastscan.py -t 192.168.1.10 -p 1-2000 --scripts

Export JSON Output
python fastscan.py -t 10.0.0.1 -p 1-1000 -o output.json --json

Refresh Service Database
python fastscan.py -t 1.1.1.1 -p 1-200 --refresh-db

📄 Example Output
Terminal Output (Rich Table)
┏━━━━━━━━━━━━━━┳━━━━━━┳━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━━┓
┃ Target       ┃ Port ┃ Proto┃ State  ┃ Service           ┃
┡━━━━━━━━━━━━━━╇━━━━━━╇━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━━┩
│ 192.168.1.10 │ 22   │ TCP  │ OPEN   │ ssh (OpenSSH 8.4) │
│ 192.168.1.10 │ 80   │ TCP  │ OPEN   │ http (Apache 2.4) │
│ 192.168.1.10 │ 443  │ TCP  │ OPEN   │ https (nginx)     │
└──────────────┴──────┴──────┴────────┴──────────────────┘

JSON Output
{
  "target": "192.168.1.10",
  "port": 22,
  "protocol": "tcp",
  "state": "open",
  "service": "ssh",
  "version": "OpenSSH 8.4",
  "banner": "SSH-2.0-OpenSSH_8.4",
  "os_guess": "Linux/Unix",
  "timestamp": "2024-01-12T10:12:45"
}

🧠 How FASTSCAN Works (Deep Explanation)
Tier 1 – Rapid Discovery

Uses async TCP connect or SYN scan

For UDP uses timed probes

Minimal packet exchange → very fast

Only open ports are forwarded to Tier 2

Tier 2 – Deep Inspection

Reads banners

Attempts protocol-specific probes

Uses advanced regex-based banner analysis

Runs custom NSE-like scripts

Extracts:

SSL certificates

Server names

Framework fingerprints

OS clues

OS Detection

TCP fingerprinting (TTL + Window Size)

Banner analysis heuristics

UDP service identification

Multi-port correlation for best guess

🛠 Script Engine (NSE-Style Plugins)

Each script must define:

def probe(port, protocol):
    return True or False   # decides if script should run

async def run(target, port, protocol, banner):
    return {"key": "value"}  # JSON result


FASTSCAN auto-loads scripts from:

~/.fastscan/scripts/


If missing, it auto-creates default scripts.

⚠️ Legal Warning

You must ONLY scan networks you own or have written permission for.

Unauthorized port scanning is illegal in many countries.

FASTSCAN displays a legal advisory panel before running.

👨💻 Contribution

Pull requests are welcome!
Ideas to contribute:

More NSE scripts

Better OS fingerprinting

Web dashboard for results

Rust-backend for Tier 1 scanning
