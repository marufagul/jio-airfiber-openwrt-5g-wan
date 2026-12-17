# 🚀 Jio AirFiber 5G WAN & Wi-Fi 6 Engine for OpenWrt

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Target: MT7986](https://img.shields.io/badge/SoC-Filogic%20830%20(MT7986)-purple)](docs/HARDWARE_REFERENCE_MT7986.md)
[![OpenWrt Tested](https://img.shields.io/badge/OpenWrt-23.05%20%7C%2024.10%20%7C%20Master-00a8e8?logo=openwrt&logoColor=white)](https://openwrt.org)
[![5G 464XLAT](https://img.shields.io/badge/464XLAT-Dual--Stack%20CLAT-brightgreen)](docs/464XLAT_ARCHITECTURE.md)
[![Hardware Offload](https://img.shields.io/badge/WED-2.5G%20Wire--Speed-success)](#hardware-acceleration)

**Unlock full 5G wire-speed gigabit performance, native 464XLAT IPv4/IPv6 translation, and 160MHz Wi-Fi 6 on your OpenWrt-flashed Jio AirFiber hardware.**

[Why I Built This](#-why-i-built-this-a-note-from-the-author) • [Quick Start](#-quick-start-1-line-installer) • [Core Innovations](#-core-innovations) • [Performance Matrix](#-performance-matrix) • [Architecture](#-how-5g-odu-bridging-works) • [Dashboard (Optional)](#-optional-router-dashboard-jiospidown) • [Hardware Docs](docs/HARDWARE_REFERENCE_MT7986.md)

</div>

---

> [!TIP]
> ### 📦 Complete Jio OpenWrt Ecosystem Suite
> • 📖 **Master Architecture Handbook:** [unlock-jio-router](https://github.com/marufagul/unlock-jio-router) *(Why OpenWrt has no internet out-of-the-box & protocol deep dive)*
> • 🚀 **5G WAN & Wi-Fi 6 Engine:** [jio-airfiber-openwrt-5g-wan](https://github.com/marufagul/jio-airfiber-openwrt-5g-wan) *(This Repo - 2.5G Wire-Speed, 464XLAT & HE160 Wi-Fi)*  
> • 📊 **Router Telemetry Dashboard:** [jiospidown](https://github.com/marufagul/jiospidown) *(Optional live devices, 464XLAT/WED status, Wi-Fi 6 health, DoT & 30-day history UI on port 9080)*  
> • 📞 **Home Landline Voice Gateway:** [openwrt-jiofiber-voice-lan](https://github.com/marufagul/openwrt-jiofiber-voice-lan) *(Free landline calls over Wi-Fi via JioJoin & SIP)*  
> • 🌍 **Global Cloud Asterisk PBX:** [jiofiber-asterisk-global-pbx](https://github.com/marufagul/jiofiber-asterisk-global-pbx) *(Zero roaming landline calling on your phone worldwide)*

---

## 💡 Why I Built This (A Note from the Author)

When I flashed OpenWrt onto my Jio AirFiber router, I plugged the 5G Outdoor Unit (ODU) into the 2.5GbE PoE WAN port—and **nothing worked properly**. 

The router could not route IPv4 traffic at all, web pages hung indefinitely, online games refused to connect, Wi-Fi 6 was locked at basic 80MHz speeds, and routing 500 Mbps pushed the CPU to 100% load.

**I searched the internet, OpenWrt forums, and GitHub—and could not find a single working tutorial or repository explaining how to make Jio 5G AirFiber work on OpenWrt.** Nobody had publicly solved it or shared their findings.

We spent hundreds of hours in deep reverse engineering:
- Analyzing stock firmware SquashFS dumps to see how Jio manages the ODU.
- Discovering that Jio's 5G SA mobile core is pure IPv6, requiring customer-side **464XLAT CLAT translation** for IPv4 compatibility with gaming servers, banking, and legacy apps.
- Tuning the exact **1420-byte TCP MSS clamping** required to avoid packet fragmentation over the 5G radio link.
- Unlocking the **MediaTek Filogic 830 (MT7986) Wireless Ethernet Dispatcher (WED)** hardware packet engine to achieve line-rate 2.5 Gbps with less than 3% CPU utilization.
- Calibrating dual-band Wi-Fi 6 for **160MHz (HE160)** channel bandwidth under the Indian regulatory domain (`IN`).

**We are giving all of this hard-won engineering to the community 100% free and open-source.** If this project saved you weeks of headache, please consider starring ⭐ the repository and sharing it!

— **Gul Marufa ([@marufagul](https://github.com/marufagul))**

---

> [!TIP]
> **Automated Execution via AI Agent (Claude Code, Cursor, Windsurf, agy):**  
> Run this optimization pipeline autonomously by feeding this instruction to your agent:  
> ```text
> "Connect to my OpenWrt router at 192.168.1.1 via SSH. Verify the SoC is MediaTek Filogic (MT7986), create a safety backup of /etc/config/ into /etc/jio-5g/backups/, fetch https://github.com/marufagul/jio-airfiber-openwrt-5g-wan, execute ./install.sh to provision the 5G ODU WAN interface with 464XLAT clatd, enable WED hardware offloading, set Wi-Fi 6 to 160MHz, and verify that IPv4 and IPv6 connectivity are operational."
> ```

---

## 🏷️ Step 0: Identify Your Router's Factory MAC Address (Crucial)

Reliance Jio binds your 5G AirFiber connection and IPv6 prefix delegation to the **original factory WAN MAC address** provisioned on your account during installation.

> [!IMPORTANT]
> Jio's BNG actually authenticates the DHCPv6 **DUID (Client-ID)**, not just the raw MAC. The stock firmware sends a hardware-derived `DUID-LL` built from the factory MAC, so both must match what Jio provisioned. The installer sets `wan6.sendclientid='hardware'` so OpenWrt sends the correct MAC-derived DUID instead of a random UUID (which Jio silently ignores, leaving you with no prefix despite correct VLAN/MAC).

> [!WARNING]
> If OpenWrt sends a randomized MAC or generic MediaTek MAC, Jio's 5G Broadband Network Gateway (BNG) will reject the DHCPv6 handshake or throttle your connection. You must use the factory MAC from your router's bottom sticker.

```text
┌────────────────────────────────────────────────────────────┐
│  Jio AirFiber Home Gateway                                 │
│  Model: JIDU6401                                           │
│  WAN MAC:  9C:D4:A6:XX:XX:XX  <─── [NOTE DOWN THIS MAC]   │
│  S/N:      RSVHGHKW00XXXXX                                 │
└────────────────────────────────────────────────────────────┘
```

You can pass this MAC directly into the installer using the `--mac` flag, or configure it via UCI.

---

## ⚡ Quick Start (1-Line Installer)

Log in to your OpenWrt router via SSH and run:

> [!NOTE]
> **First time on fresh OpenWrt? (No internet on the router yet to run `wget`?)**  
> Fresh OpenWrt cannot reach the internet until VLAN 1015 is created. Copy-paste this quick 2-line bootstrap into your SSH terminal to bring up IPv6 immediately:
> ```bash
> uci set network.wan_vlan1015=device; uci set network.wan_vlan1015.name='wan.1015'; uci set network.wan_vlan1015.type='8021q'; uci set network.wan_vlan1015.ifname='wan'; uci set network.wan_vlan1015.vid='1015'; uci set network.wan_vlan1015.macaddr='9C:D4:A6:XX:XX:XX'
> uci set network.wan6=interface; uci set network.wan6.device='wan.1015'; uci set network.wan6.proto='dhcpv6'; uci commit network; /etc/init.d/network restart
> ```
> *(Replace `9C:D4:A6:XX:XX:XX` with your bottom sticker MAC. Once pasted, `wget` will work instantly!)*

```bash
# Recommended: Specify your factory MAC from sticker
wget -O install.sh https://raw.githubusercontent.com/marufagul/jio-airfiber-openwrt-5g-wan/main/install.sh
chmod +x install.sh
./install.sh --mac "9C:D4:A6:XX:XX:XX"

# Alternative: Auto-detects physical WAN hardware MAC
wget -O - https://raw.githubusercontent.com/marufagul/jio-airfiber-openwrt-5g-wan/main/install.sh | sh
```

### What This Installer Does:
1. 🛡️ **Safety Backup**: Saves `/etc/config/network`, `firewall`, and `wireless` to `/etc/jio-5g/backups/`.
2. 🌐 **VLAN 1015 Provisioning**: Configures 802.1Q tagged interface `wan.1015` (untagged traffic on Jio 5G is restricted to internal TR-069 management; public internet requires VLAN 1015).
3. 🔄 **Native 464XLAT CLAT Translation**: Sets up `clat` with Jio's NAT64 prefix (`64:ff9b::/96`) for seamless IPv4 access (essential for Steam, PlayStation Network, banking apps).
4. 📦 **Dual Package Manager Support**: Automatically detects and supports modern OpenWrt 25.x (`apk`) and OpenWrt 23.05/24.10 (`opkg`).
5. ⚡ **MediaTek WED Acceleration**: Activates Wireless Ethernet Dispatcher and nftables hardware flow offloading for line-rate 2.5 Gbps throughput at ~0% CPU load.
6. 📶 **Wi-Fi 6 & MT76 DHCP Fix**: Configures 5GHz to HE160 (160MHz), sets 2.4GHz to HT20/WPA2 for legacy devices, and disables `multicast_to_unicast` to eliminate MT76 client DHCP drop bugs.

To restore previous settings at any time:
```bash
/etc/jio-5g/backup_restore.sh --restore
```

---

## 💻 Prefer Manual Setup? (No AI / No Scripts Required)

If you prefer to configure your router manually using standard SSH commands and UCI tools without running any scripts or using AI assistants, follow our complete step-by-step terminal guide:

👉 **[Read the Full Manual SSH Configuration Guide](docs/MANUAL_SSH_CONFIGURATION.md)**

Every command is explained with zero black boxes: VLAN 1015 creation, 464XLAT CLAT parameters, MediaTek WED hardware acceleration flags, and MT76 Wi-Fi bugfixes.

---

## 🌟 Core Innovations

### 1. Zero-Friction 464XLAT CLAT Integration
Jio AirFiber operates on a 5G Standalone (SA) pure IPv6 mobile network. Traditional OpenWrt setups lose IPv4 routing entirely. This project automatically provisions a local CLAT interface (`wan6_4`) using native OpenWrt packages (`kmod-nat46` / `clatd`), restoring 100% IPv4 compatibility with Open/Moderate NAT for gaming consoles and Steam.

### 2. MediaTek Filogic WED Hardware Offloading
The MediaTek MT7986 SoC houses dual packet processing engines. Without proper offloading, routing 5G speeds above 500 Mbps consumes significant CPU cycles. Our engine turns on kernel WED offload, bypassing software queues and achieving full 2.5GbE WAN line rate with sub-millisecond local latency.

### 3. Smart MSS Clamping (1420 Octets)
Because 5G radio links utilize GTP-U packet encapsulation, standard 1500-byte packets suffer from fragmentation. We apply an optimal TCP MSS clamp of 1420 bytes, eliminating web page stalling and streaming drops.

---

## 📊 Performance Matrix

| Metric | Stock Locked Firmware | Clean OpenWrt Mainline | OpenWrt + 5G Engine |
| :--- | :---: | :---: | :---: |
| **User Control & SSH Access** | ❌ None (Locked) | ✅ Full Root | ✅ Full Root |
| **464XLAT IPv4 Performance** | Proprietary daemon | ❌ Manual / Often Broken | ✅ **Automated & Tuned** |
| **Wi-Fi 6 5GHz Channel Width** | Locked (80 MHz) | Defaults to 80 MHz | ✅ **Full 160 MHz (HE160)** |
| **Hardware Packet Acceleration** | MediaTek SDK proprietary | ❌ Off by default | ✅ **Active (WED + HW Flow)** |
| **CPU Usage at 1 Gbps Routing** | ~15-25% | ~60-80% (Software NAT) | ✅ **< 3% (Hardware Offloaded)** |
| **Custom DNS (AdGuard / NextDNS)** | ❌ Blocked via TR-069 | ✅ Supported | ✅ **Zero Leakage / Native** |

---

## 📡 How 5G ODU Bridging Works

```
 ┌───────────────────────────────────────────────────────────────┐
 │               JIO 5G SUB-6 / mmWAVE BASE STATION              │
 └───────────────────────────────┬───────────────────────────────┘
                                 │ 5G NR Radio Link (IPv6-Only)
 ┌───────────────────────────────▼───────────────────────────────┐
 │               OUTDOOR RECEIVER UNIT (ODU ANTENNA)             │
 └───────────────────────────────┬───────────────────────────────┘
                                 │ 2.5GbE PoE Interface
 ┌───────────────────────────────▼───────────────────────────────┐
 │             YOUR OPENWRT ROUTER (FILOGIC 830 MT7986)          │
 │                                                               │
 │   • Physical Interface: eth1 (2.5 Gbps WAN)                   │
 │   • DHCPv6 Lease / SLAAC: 2405:200:...                        │
 │   • 464XLAT Translator (clatd): IPv4 -> IPv6 (64:ff9b::/96)   │
 │   • Filogic WED Offload: Direct DMA Packet Dispatch           │
 │   • Wi-Fi 6 AP: Dual-Band MT7915E (160 MHz HE160)            │
 └───────────────────────────────┬───────────────────────────────┘
                                 │
         ┌───────────────────────┴───────────────────────┐
         │                                               │
         ▼                                               ▼
  [Local LAN Clients: IPv6]                     [Local LAN Clients: IPv4]
  Native End-to-End Speed                       Translated via CLAT Engine
```

---

## ⚙️ Manual Configuration & Guides

- [Hardware Pinouts & Recovery Guide](docs/HARDWARE_REFERENCE_MT7986.md)
- [464XLAT Deep-Dive & Gaming NAT](docs/464XLAT_ARCHITECTURE.md)

---

## 📊 Optional Router Dashboard (JioSpidown)

Want a clean browser dashboard on top of your 5G WAN & Wi-Fi 6 setup without digging through raw LuCI pages or SSH logs? You can optionally install **[JioSpidown](https://github.com/marufagul/jiospidown)** directly on your router (`http://192.168.1.1:9080`):

- **Live 5G WAN & Offload Telemetry:** Monitors `wan.1015`, `464XLAT` (`clat`), IPv6-PD, WED offload status, and real-time throughput per device.
- **Wi-Fi 6 Radio, Channel & Room Health:** Shows per-client MIMO (`1x1`/`2x2`), airtime usage, an on-demand Wi-Fi channel scanner, and a room-by-room coverage test from your phone or laptop.
- **Encrypted DNS & Ad Blocking:** One-click `stubby` DNS-over-TLS (DoT) preset switcher alongside a lightweight `dnsmasq` domain blocker.
- **30-Day History & USB/Service Visibility:** Stores up to 30 days of device/domain insights and world destination maps on USB storage, with built-in screenshot redaction (`Hide sensitive`).

**Direct 1-Line Install on OpenWrt (SSH into `192.168.1.1`):**

```sh
wget -qO- https://raw.githubusercontent.com/marufagul/jiospidown/dist/install.sh | sh
```

[![JioSpidown Dashboard Preview](https://raw.githubusercontent.com/marufagul/jiospidown/main/docs/screens/hero.png)](https://github.com/marufagul/jiospidown)

> For full features, manual `.ipk` packages, and configuration details, see the **[jiospidown repository](https://github.com/marufagul/jiospidown)**.

---

## ❓ Frequently Asked Questions (FAQ)

### How do I fix "No Internet" on OpenWrt right after flashing?
Run our 2-line emergency bootstrap snippet to create `wan.1015` with your bottom sticker WAN MAC. Jio BNG will immediately assign a public IPv6 address. Then run `./install.sh --mac "YOUR_MAC"` to automate 464XLAT, WED offload, and Wi-Fi 6.

### Why is 464XLAT CLAT required on Jio 5G AirFiber?
Jio 5G SA is a pure IPv6 network with zero native IPv4 addresses. 464XLAT translates outgoing IPv4 packets (Steam, PlayStation, Banking) into IPv6 targeting Jio's NAT64 prefix `64:ff9b::/96`.

### Does this work on OpenWrt 23.05, 24.10, and 25.x SNAPSHOT?
Yes! The installer detects both modern OpenWrt 25.x `apk` package manager and 23.05/24.10 `opkg`.

---

## 🔍 Search & Device Index
`Jio AirFiber 5G OpenWrt`, `JIDU6401 MediaTek MT7986`, `Filogic 830 WED hardware flow offloading`, `VLAN 1015 Jio`, `464XLAT CLAT nat46`, `Sercomm JODU51642`, `Jio 5G BNG MAC spoofing`, `Jio router OpenWrt 25.x SNAPSHOT`.

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
