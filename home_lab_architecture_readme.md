# Personal Home Lab & Self-Hosted Infrastructure

A multi-node, isolated home lab built to host personal cloud services, local AI models, password management, and real-time uptime monitoring. This project serves as a hands-on environment for learning Linux administration, Docker containerization, networking (subnets, DNS, powerline transit, VPN meshes), and system monitoring alongside my Computer Science studies.

> **Security Note:** All sensitive details—including internal/public IP addresses, hostnames, credentials, and webhook URLs—have been intentionally omitted or replaced with placeholders.

---

## Network Architecture

![Home Lab Network Architecture](./network-diagram.png)
*(Tip: Upload your diagram image to your GitHub repo as `network-diagram.png` so it renders directly here.)*

Because the ISP modem and primary router are located in the living room, my lab is physically bridged to my bedroom over the home's electrical wiring and isolated on its own subnet:

1. **Primary Gateway (Living Room):** ISP Modem / primary router serving the main household Wi-Fi network.
2. **Secondary Router (Living Room):** A **TP-Link Archer AX20** connected behind the primary router to create an isolated private LAN and dedicated Wi-Fi network (Double-NAT isolation).
3. **Powerline Transit:** A **TP-Link AV1000 Powerline Ethernet Adapter Kit** routes the network signal from the Archer AX20 in the living room to my bedroom without running long cables through walls.
4. **Bedroom Distribution:** A **Netgear 8-Port Gigabit Ethernet Switch (GS608 v3)** connects the bedroom powerline adapter to all physical lab nodes via wired Ethernet.
5. **Remote Access:** **Tailscale** creates an encrypted peer-to-peer WireGuard mesh VPN, allowing secure remote access to select services (Vaultwarden, Uptime Kuma) from outside the house without exposing ports to the public internet.

---

## Hardware & Software Stack

| Hardware Node | Role | OS / Platform | Key Services & Software |
| :--- | :--- | :--- | :--- |
| **Unraid Tower Server** | NAS & Media Storage | Unraid OS | Local storage array, Docker engine, **Immich** (self-hosted photo & video backup) |
| **Lenovo ThinkCentre M710q Tiny** | Local AI Compute (15 GiB RAM, CPU-only) | Ubuntu Server | **Ollama** + **Open WebUI** via Docker Compose (local-only, powered on demand) |
| **Raspberry Pi 3** | Security & Remote Gateway | Raspberry Pi OS | **Vaultwarden** (Docker password manager), **Tailscale Serve** |
| **Raspberry Pi 5** | Monitoring Hub | Raspberry Pi OS | **Uptime Kuma v2** (Docker), Discord webhook alerts, Tailscale |
| **TP-Link Archer AX20** | Isolated Network Router | TP-Link Firmware | Dedicated LAN subnet & personal Wi-Fi |
| **TP-Link AV1000 + Netgear GS608 v3** | Physical Layer Transit & Switching | Plug-and-Play | Powerline Ethernet backhaul & gigabit switching |

---

## Setup & Implementation Steps

### 1. Isolated Network & Physical Layer
- Configured the **TP-Link Archer AX20** as a secondary router behind the main household router to isolate lab traffic and provide a dedicated Wi-Fi network for personal devices.
- Paired the **TP-Link AV1000 Powerline** adapters between the living room router and my bedroom wall outlet.
- Connected the bedroom adapter to the **Netgear GS608 v3** gigabit switch to wire up the Unraid server, Lenovo mini PC, Raspberry Pi 3, and Raspberry Pi 5.

### 2. Self-Hosted Photo Backup (Unraid + Immich)
- Deployed **Immich** via Docker on the Unraid Tower server to replace cloud photo storage.
- Configured custom storage templates (`{{y}}/{{y}}-{{MM}}-{{dd}}/{{filename}}`) and ran the storage template migration job to keep backed-up media cleanly organized on the array.
- Set up iOS client sync with structured album management and built-in media filters.

### 3. Self-Hosted Password Manager (Raspberry Pi 3 + Vaultwarden)
- Deployed **Vaultwarden** via Docker Compose, binding the container strictly to localhost (`127.0.0.1:<port>:80`) so it is never directly exposed on the local network or public internet.
- Exposed the service securely over HTTPS using **Tailscale Serve** (`.ts.net` domain) with `SIGNUPS_ALLOWED=false` to lock down account creation.

### 4. Local AI Environment (Lenovo ThinkCentre M710q + Ollama)
- Installed **Ollama** and **Open WebUI** via Docker Compose on Ubuntu.
- Evaluated CPU-only inference performance on 15 GiB RAM across multiple models (`llama3.2:3b` and `qwen3:4b`).
- Selected `llama3.2:3b` for responsive local inference (~5–10s response times) after tuning Open WebUI to disable heavy background tasks, built-in tools, and automatic prompt generation.
- Scoped the machine to local Wi-Fi access only and left it on manual power-on to save energy when not needed for coursework.

### 5. Uptime Monitoring & Alerting (Raspberry Pi 5 + Uptime Kuma)
- Deployed **Uptime Kuma v2** via Docker Compose on the Raspberry Pi 5.
- Configured monitors for:
  - Core web applications (**Unraid**, **Immich**, **Vaultwarden**)
  - Local network infrastructure (**Archer AX20 gateway**, **Raspberry Pi 3**)
  - External connectivity (`1.1.1.1` ping check to distinguish ISP outages from local server issues)
  - On-demand compute (**Lenovo Open WebUI**, grouped separately with alerts muted)
- Integrated a **Discord Webhook** to receive free, instant push notifications on mobile devices whenever a core service goes down.

---

## Key Engineering Challenges & Solutions

Building and maintaining this lab involved solving real-world networking and systems problems:

1. **Docker DNS Resolution for Tailscale MagicDNS (`.ts.net`):**
   - *Problem:* Uptime Kuma running inside an isolated Docker container could not resolve Vaultwarden's `.ts.net` domain because Docker bypasses the host's Tailscale DNS resolver.
   - *Solution:* Configured explicit DNS forwarding (`100.100.100.100` for Tailscale MagicDNS alongside the local router fallback) in Uptime Kuma's `compose.yaml`, allowing it to monitor both `.ts.net` services and raw LAN IPs simultaneously.

2. **macOS Global DNS Slowdowns with Tailscale:**
   - *Problem:* Enabling Tailscale's global DNS setting on macOS slowed down general web browsing in Chrome.
   - *Solution:* Disabled global DNS override (`--accept-dns=false`) on the MacBook and implemented split-DNS by creating `/etc/resolver/ts.net` pointing exclusively to `100.100.100.100`. This routes only `.ts.net` lookups through Tailscale while keeping normal internet browsing fast.

3. **Optimizing Local LLM Latency on CPU-Only Hardware:**
   - *Problem:* Initial responses in Open WebUI were slow due to model thinking overhead and background agent tasks running on CPU.
   - *Solution:* Disabled unnecessary built-in tools, function calling, and background auto-generation prompts in Open WebUI and standardized on a lightweight 3B parameter model (`llama3.2:3b`).

---

## Skills & Concepts Demonstrated
- **Networking:** Subnets, Double-NAT isolation, Gigabit switching, Powerline Ethernet, Split-DNS, WireGuard/Tailscale mesh VPNs.
- **Systems & Containers:** Linux administration (Ubuntu, Raspberry Pi OS), Unraid storage management, Docker & Docker Compose.
- **Security:** Localhost container binding, reverse proxying via Tailscale Serve, disabling public signups, zero-trust remote access.
- **Observability:** Service health checks, heartbeat tuning, webhook-based alerting.

---

## Future Roadmap
- [ ] Add automated off-site encrypted backups for critical Vaultwarden and Immich data.
- [ ] Set up an external heartbeat/push monitor to alert if the Raspberry Pi 5 monitoring hub itself goes offline.
- [ ] Explore containerizing additional developer tools and self-hosted documentation services.