<div align="center">

```
                        █████            █████████                  █████                   
                       ░░███            ███░░░░░███                ░░███                    
  █████  █████ ████  ███████   ██████  ░███    ░███  ████████    ███████  ████████   ██████ 
 ███░░  ░░███ ░███  ███░░███  ███░░███ ░███████████ ░░███░░███  ███░░███ ░░███░░███ ███░░███
░░█████  ░███ ░███ ░███ ░███ ░███ ░███ ░███░░░░░███  ░███ ░███ ░███ ░███  ░███ ░░░ ░███ ░███
 ░░░░███ ░███ ░███ ░███ ░███ ░███ ░███ ░███    ░███  ░███ ░███ ░███ ░███  ░███     ░███ ░███
 ██████  ░░████████░░████████░░██████  █████   █████ ████ █████░░████████ █████    ░░██████ 
░░░░░░    ░░░░░░░░  ░░░░░░░░  ░░░░░░  ░░░░░   ░░░░░ ░░░░ ░░░░░  ░░░░░░░░ ░░░░░      ░░░░░░  
                                                                                            
```

---
<div align="center">
  <h1><code>whoami</code></h1>
</div>


</div>

```bash
$ cat /etc/profile.d/andro.sh

NAME="Andrijan Tadic"
ALIAS="sudoAndro"
LOCATION="Solothurn, Switzerland 🇨🇭"
BACKGROUND="20 years CNC Machinist → IT & Cybersecurity"
TRAINING="ICT-Power-User SIZ & Professional SIZ (System & Network) – in progress"
GOAL="Protect people through cybersecurity"
STATUS="Learning every day | Breaking things | Fixing them better"
```

---

## 🍯 Latest Project: Cloud Honeypot

> 16 days, one deliberately vulnerable server in Google Cloud, disguised as a company backup server with 1 TB of RAM.
>
> **128,411 connections · 3,223 IP addresses · 533 captured files · a botnet turf war observed live**

[🌐 Project page with charts](https://andrijantadic.ch/honeypot.html) · [📦 Repository](https://github.com/sudoAndro/gcp-cowrie-honeypot)

---

## Focus Areas

```
[■■■■■■■■■ ]  Windows Administration
[■■■■■■■■░░]  Linux Administration
[■■■■■■░░░░]  Network Security
[■■■■■■░░░░]  Homelab & Virtualization
[■■■░░░░░░░]  Active Directory (in training)
[■■■░░░░░░░]  Secure Application Development (Android)
[■■■░░░░░░░]  Cybersecurity (in progress)
```

---

## Tech Stack

**Operating Systems**

![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=flat-square&logo=windows11&logoColor=white)
![Windows 10](https://img.shields.io/badge/Windows_10-0078D4?style=flat-square&logo=windows&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

**Windows & Active Directory**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=flat-square&logo=windows&logoColor=white)

**Virtualization & Infrastructure**

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat-square&logo=opnsense&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

**Networking & Security**

![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=flat-square&logo=pihole&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![NordVPN](https://img.shields.io/badge/NordVPN-4687FF?style=flat-square&logo=nordvpn&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-4D4D4D?style=flat-square&logo=gnubash&logoColor=white)

**Services & Tools**

![Samba](https://img.shields.io/badge/Samba_NAS-1C1C1C?style=flat-square&logo=linux&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

**Mobile Development**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)

---

## Homelab

A secure homelab architecture centered on OPNsense, with NordVPN/WireGuard, Tailscale mesh connectivity, Pi-hole DNS filtering, and Vaultwarden service hosting.

![Andro Lab — Network Architecture](./assets/andro-lab-network.svg)

*This diagram shows the secure homelab topology with OPNsense, VPN, DNS filtering, and Tailscale mesh.*

**Key points:**
- OPNsense functions as the WAN gateway, VPN killswitch, firewall, DHCP controller, and Tailscale subnet router.
- Pi-hole handles DNS filtering with Cloudflare/Quad9 upstream resolution.
- Vaultwarden runs in Docker with Caddy TLS and Crowdsec protection.
- Tailscale provides secure overlay access for mobile clients, laptops, and remote management.



---

## Featured Projects

| Repository | Description | Status |
|---|---|---|
| [gcp-cowrie-honeypot](https://github.com/sudoAndro/gcp-cowrie-honeypot) | SSH/Telnet honeypot in Google Cloud, analysed with MITRE ATT&CK | ✅ Completed |
| [Banking-live](https://github.com/sudoAndro/Banking-live) | Hardened Debian live system for secure e-banking | 🟢 Active |
| [linux-secure-setup](https://github.com/sudoAndro/linux-secure-setup) | Hardening scripts for Debian/Ubuntu | 🟢 Active |
| [samba-nas-setup](https://github.com/sudoAndro/samba-nas-setup) | Samba NAS with Cloudflare Tunnel | 🟢 Active |
| [andro-lab](https://github.com/sudoAndro/andro-lab) | Multi-Layer Cybersecurity Homelab | 🟢 Active |
| [proxmox-scripts](https://github.com/sudoAndro/proxmox-scripts) | Automation & setup scripts for Proxmox | 🟢 Active |
| [linux-starter-kit](https://github.com/sudoAndro/linux-starter-kit) | Aliases, tuning & tips for beginners | 🟢 Active |
| [windows-starter-kit](https://github.com/sudoAndro/windows-starter-kit) | Automated PowerShell 7 + Terminal setup | 🟢 Active |
| [active-directory-lab](https://github.com/sudoAndro/active-directory-lab) | Active Directory Lab – Domain Controller, GPOs, DNS Filtering & Logging | 🟢 Active |
| [VaultCalculator](https://github.com/sudoAndro/VaultCalculator) | A fully functional calculator for Android with a private file vault | 🟢 Active |
| [Snip-Snip-Tool](https://github.com/sudoAndro/Snip-Snip-Tool) | Windows tool that combines several screenshots into one image | 🟢 Active |

---

## Roadmap 2026–2027

- [x] Proxmox Homelab aufgebaut
- [x] OPNsense Firewall konfiguriert
- [x] Raspberry Pi – Pi-hole & Samba NAS
- [x] Cloudflare Tunnel eingerichtet
- [x] Active Directory – Windows Server (in Ausbildung)
- [x] VPN-routed network segment (Policy-Based Routing + Kill Switch + Pi-hole DNS)
- [x] Multi-country VPN gateways (parallel WireGuard tunnels)
- [x] Cloud-Honeypot betrieben und ausgewertet (128'411 Verbindungen, MITRE ATT&CK)
- [ ] ICT Supporter SIZ abschliessen
- [ ] ICT Professional SIZ abschliessen
- [ ] CompTIA Security+ vorbereiten
- [ ] Erstes CTF (Capture The Flag) abschliessen
- [ ] Cybersecurity Einstiegsposition finden

---

## Connect

[![Website](https://img.shields.io/badge/Website-andrijantadic.ch-0d1117?style=flat-square&logo=firefox&logoColor=58a6ff)](https://www.andrijantadic.ch)
[![GitHub](https://img.shields.io/badge/GitHub-sudoAndro-0d1117?style=flat-square&logo=github&logoColor=white)](https://github.com/sudoAndro)

---

<div align="center">

*"The quieter you become, the more you are able to hear."* — Kali Linux

![Visitor Count](https://komarev.com/ghpvc/?username=sudoAndro&color=58a6ff&style=flat-square&label=Profile+Views)

</div>
