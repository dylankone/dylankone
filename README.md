### Hi, I'm Dylan Kone

**Industrial IT Technician & Systems Administrator** | **OT/IT Infrastructure, Endpoint Automation & Local AI**  
M.S. in Information Systems Candidate (Expected July 2027) · [LinkedIn](https://www.linkedin.com/in/dylankone/)

---

### What I'm Building
- **[workshop-homelab](https://github.com/dylankone/workshop-homelab):** Enterprise-style self-hosted infrastructure—multi-node local LLM/RAG (`Ollama` across dual RTX 2000 Ada + on-demand Threadripper PRO RTX 4090, `Open WebUI`, `OpenCode`, automated `Paperless-ngx` RAG sync), **Proxmox VE 9.3.1** Ubuntu/Win11 golden-snapshot sandboxes, **HA dual-host Pi-hole** DNS failover, ARM64 VPN-isolated storage node, Omada dual-WAN & solar telemetry, Tailscale `sshfs` workstation mesh, and encrypted `rclone crypt` off-site backups.
- **[pixel-linkrunner](https://github.com/dylankone/pixel-linkrunner):** Rootless Android Switch, VLAN, Link, PoE, STP & Port DHCP Analyzer over USB-C Ethernet (`Realtek RTL8152/8153/8156`) for field network diagnostics.
- **[ram1500-diag-ai](https://github.com/dylankone/ram1500-diag-ai):** Clean-room FastAPI diagnostic dashboard, local Ollama + RAG copilot, and **Kotlin/Material 3 Android OBD-II companion app** for a 2021 Ram 1500 Big Horn (5.7L HEMI eTorque), streaming live USB-C `OBDLink EX` telemetry over Tailscale for manual-cited troubleshooting.
- **[roadpilot-us](https://github.com/dylankone/roadpilot-us):** Android & Android Auto Kotlin/Jetpack Compose road-trip copilot featuring a Gemini AI voice copilot with offline fallback, live weather/radar, crosswind & drive-timer alerts, and phone/tablet product flavors.
- **[mx-tray](https://github.com/dylankone/mx-tray):** Zero-bloat native C# Windows tray & CLI utility communicating over HID++ 2.0 (Logi Bolt) with Logitech MX Master 4 + MX Keys—supporting Gaming/Workstation profiles, DPI/SmartShift/Fn-lock toggles, and 15 custom haptic waveforms.
- **[sccm-log-collector](https://github.com/dylankone/sccm-log-collector):** PowerShell & Batch WinPE USB toolkit that automates SCCM/Windows failed-deployment log collection (`SMSTSLog`, `CCM\Logs`, `Panther`, `DISM`, `CBS`, `Windows\Debug`) by hostname, serial number, and timestamp.

### Core Stack
- **Infrastructure & Virtualization:** Linux (Ubuntu / Armbian), Proxmox VE (KVM / LXC / Cloud-Init), Docker / Compose, Active Directory, Microsoft Intune, SCCM
- **Automation & Local AI:** PowerShell, Python, Bash, Kotlin/Compose, Ollama (Dual RTX 2000 Ada + RTX 4090), Open WebUI / Paperless RAG, OpenCode & AI Workflow Agents
- **Networking, Security & Monitoring:** Omada Dual-WAN, Tailscale, WireGuard/NordLynx, HA Pi-hole, `rclone crypt`, Uptime Kuma, Scrutiny
