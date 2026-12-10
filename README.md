# Home Lab

A self-hosted home lab I built and run myself across two sites (my house and a family member's house), connected over a Tailscale mesh. Everything runs in Proxmox containers on low-cost, mostly used hardware, and I manage it headless over SSH from my phone and a Linux laptop.

## Hardware

| Device | OS | Role |
| --- | --- | --- |
| Lenovo ThinkPad T480s | Proxmox VE 9 | Main server at home (cameras, photos, Home Assistant, DNS, monitoring, local AI) |
| HP t630 thin client | Proxmox VE 9 | Off-site server (password manager, backup DNS, off-site alerts, off-site camera copies) |
| Acer Chromebook | Debian 13 (headless) | Network security scanner, third DNS server, Reticulum node |
| Samsung Chromebook 4+ | Debian 13 (Xfce) | Admin workstation |
| 3x ESP32 DevKit V1 | ESPHome | Bluetooth presence proxies and temperature/humidity sensors, one per floor |
| 2x Heltec V3 LoRa boards | Reticulum | Off-grid radio link between the two sites (being set up) |

## Services

All services run in their own Proxmox LXC containers so one project can't break another. The camera system gets top CPU priority.

| Service | What it does |
| --- | --- |
| Frigate NVR | Records the home cameras on motion with object detection; cameras are blocked from the internet at the router and only reachable through Frigate |
| Immich | Self-hosted family photo library (replaced Google Photos) with face recognition, for two user accounts |
| Home Assistant | Automation hub: ESPHome nodes, Bluetooth room presence (Bermuda), MQTT camera alerts announced on smart speakers, a local "Hey Jarvis" voice assistant, smart plug and Matter bulb control |
| Pi-hole (x3) | Network-wide ad and tracker blocking; all devices on the tailnet use it for DNS, including phones on mobile data |
| Uptime Kuma (x2) | Monitors every server over Tailscale; the off-site copy alerts my phone if my home network goes down |
| ntfy | Self-hosted push notifications to my phone |
| Vaultwarden | Self-hosted Bitwarden-compatible password manager, sign-ups closed, nightly backups |
| Ollama + Open WebUI | Local AI model (Gemma) reachable from my phone over HTTPS inside the tailnet |
| Radicale | Self-hosted CalDAV calendar synced to phones |
| OpenCanary | Honeypot container that alerts on scanning or login attempts |
| Glance | Dashboard showing service status and stats at a glance |
| Grist | Self-hosted spreadsheet for tracking projects |

## Networking

- **Tailscale** mesh across both sites; the main server is the subnet router and exit node
- **Pi-hole DNS** pushed to every device through Tailscale, with three servers for redundancy
- **Router firewall rules** that block IoT cameras and unknown devices from reaching the internet
- **SSH key authentication** everywhere, with short aliases so I can reach each machine from my phone (Termux)
- **Auto power-on** after outages so servers and their containers come back on their own

## Backups

- **Family photos:** nightly rclone copy to Backblaze B2, with a check that skips the job if the drive isn't mounted
- **Camera recordings:** copied every minute over Tailscale to the off-site server, kept to a 20 GB rolling window (oldest deleted first)
- **Password vault:** nightly Proxmox backups (7 kept) mirrored back to a drive at my house
- **Containers:** Proxmox vzdump backups to a separate HDD

## Security projects

- Nightly **Nmap** scan of the home network that flags any new device
- **Wi-Fi survey** every 30 minutes with a USB adapter that flags new networks and "evil twin" copies of my own network name
- **OpenCanary** honeypot
- **USBGuard**, a BIOS password and boot lockdown on the off-site server so nobody can plug in and use it

## Off-grid messaging (Reticulum)

A headless Chromebook upstairs runs **Reticulum** as a transport node and store-and-forward message mailbox (LXMF), with its own Wi-Fi hotspot. From my phone (Sideband) I can send encrypted messages and open a remote shell (rnsh) on the off-site server. It runs over Tailscale today; two Heltec V3 LoRa boards are being added so it keeps working with no internet.

## Things I learned the hard way

- **A failing NVMe drive:** a refurbished server's drive started throwing read errors after 6 days. I moved every container off it, returned the machine, and restored everything onto new hardware from Proxmox backups with no data lost.
- **VMs vs. containers:** I moved Frigate, Immich and Home Assistant from VMs to LXC containers. They now share RAM as needed instead of each reserving a fixed block, so all three can run at the same time.
- **GPU passthrough:** I gave containers access to the Intel iGPU so camera object detection and photo face recognition run on the GPU instead of the CPU (OpenVINO).
- **Mounts that fail quietly:** a backup job ran for days copying empty folders because a drive didn't mount at boot. Now every backup job checks that the mount is there before it runs.
