# OUI-SPY

![OUI-SPY](ouispy.png)

**ESP32-S3 based multi-mode detection system with integrated buzzer and power management.**

This board has sick PCB art. Available on [colonelpanic.tech](https://colonelpanic.tech) - Ready-to-use, no additional components required.

> **All current firmware is passive and detection-only.** Nothing transmitted, nothing exploited — just listening. This is the **Blue Edition** (defensive/recon). A **Red Edition** with offensive capabilities is in development and will be released separately. Stay tuned.

---

## Flash from your browser

No Python, no PlatformIO, no drivers to install:

**https://colonelpanichacks.github.io/oui-spy-unified-blue/**

Chrome, Edge, or Opera on desktop. Plug in the XIAO ESP32-S3 with a USB-C data cable, click **Connect & Flash**, pick the serial port. Two tabs: **App version** (recommended), the firmware for the [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app), and **OUI SPY Unified Blue**, the standalone firmware with its own Wi-Fi boot menu.

---

## Firmware Options

### [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app) RECOMMENDED

**Your OUI SPY's screen: the surveillance gear, drones and trackers around you, on your phone and on a map. Android and macOS.**

**Get the app:** [Releases](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/latest) &middot; **Flash the board:** [colonelpanichacks.github.io/oui-spy-unified-blue](https://colonelpanichacks.github.io/oui-spy-unified-blue/) (the App version tab)

- **Detections** of body cameras, recording glasses, drones and trackers, matched by what they broadcast and named by what they are. Flag any device yourself and get alerts.
- **Drones:** Remote ID drones and their pilots live on the map (on an OUI SPY, while it runs Sky Spy).
- **One map** for detections, drones, your boards and your track, plus wardriving: the Wi-Fi networks and Bluetooth devices you pass, logged with GPS.
- **The mesh:** several boards on a long-range mesh, and the whole fleet from one phone.
- **Updates from the app:** new firmware for the board over Bluetooth, USB or the mesh, and signed app updates.

**Use Cases:** Spotting surveillance gear and drones on the move, mapping what is around you, running a fleet of boards from one phone.

---

### [OUI SPY Recon](https://github.com/colonelpanichacks/oui-spy-recon-app#oui-spy-recon)

**The handheld built around the app. Coming.**

<img src="https://raw.githubusercontent.com/colonelpanichacks/oui-spy-recon-app/main/img/recon-case.jpg" alt="OUI SPY Recon" width="420">

A screen of its own and a second radio chip (ESP32-C5), which brings 5 GHz Wi-Fi, 802.15.4 and 5.8 GHz FPV video. It also has its own GPS, a Grove port for sensors, and it runs the mesh. It works with the same app.

---

### [OUI-SPY Unified Blue](https://github.com/colonelpanichacks/oui-spy-unified-blue)

**All seven modes in one firmware — select from a boot menu, reboot, and go.**

**Flash from your browser:** [colonelpanichacks.github.io/oui-spy-unified-blue](https://colonelpanichacks.github.io/oui-spy-unified-blue/unified-blue/) (the OUI SPY Unified Blue tab)

One flash, seven capabilities. The unified build combines Detector, Foxhunter, Flock-You, PCAP, BLE Sniff, Sky Spy, and AXEOFF into a single firmware with a WiFi-based boot selector. No reflashing needed to switch modes.

- **Boot selector** on AP `oui-spy` / `ouispy123` at `192.168.4.1`
- **Hold BOOT button** 2 seconds to return to the selector from any mode
- **MAC randomization** on every boot for privacy
- **Global buzzer toggle** from the selector menu
- **Distinct boot sounds** per mode — each plays its own retro tune so you know which firmware you're in
- **Persistent mode selection** — remembers your last choice across power cycles
- **Configurable AP** — change the selector SSID/password from the web UI

Includes all features from the standalone firmwares below, plus GPS wardriving in Flock-You mode, session persistence to flash, KML export for Google Earth, and a prior session history tab.

**Use Cases:** Everything. Flash once, switch modes on the fly.

---

### [OUI-APEX, Luke Switzer's fork of Unified Blue](https://github.com/lukeswitz/oui-spy-unified-blue)

**A community fork with its own app for iPhone, Android and macOS. Beta.**

**Flash from your browser:** [lukeswitz.github.io/oui-spy-unified-blue](https://lukeswitz.github.io/oui-spy-unified-blue/) &middot; **Get the app:** [Android and macOS](https://github.com/lukeswitz/oui-spy-unified-blue/releases/latest) &middot; [iOS and macOS on TestFlight](https://testflight.apple.com/join/5RCKgnJ2)

Built by [Luke Switzer](https://github.com/lukeswitz). The firmware runs the scans on the OUI SPY and other ESP32 boards (XIAO ESP32-S3 and ESP32-C5, ESP32-S3 DevKitC, LilyGO T-Dongle, M5StickC), and the app on your phone runs everything.

- **Detections** of surveillance hardware, trackers and drones, on 2.4 GHz and on 5 GHz with an ESP32-C5 board
- **Wardriving** with WiGLE export
- **A mesh:** one manager board linked to the phone and up to six node boards
- **USB radios on Android:** an RTL-SDR for 315 / 433 / 915 MHz devices and ADS-B aircraft, and USB Wi-Fi adapters
- **Meshtastic and ATAK** integration
- **Phone only:** the app also scans with the phone's own radios, with less detail

**Use Cases:** An app-driven OUI SPY with more boards and, on Android, extra radios.

---


### [OUI-SPY Detector](https://github.com/colonelpanichacks/ouispy-detector)

**BLE alert tool — detect specific devices by MAC, OUI, or advertisement signature, with audio and LED feedback**

- Passive BLE scanning — nothing transmitted, just listening
- **Six signature classes:** OUI prefix, full MAC, BT SIG company ID, 16-bit service UUID, name substring, and composite filters (Meta/Ray-Ban preset fires only on co-located Luxottica CID + Meta UUID, or name match — RPA-safe)
- **Built-in OUI Database** of known surveillance hardware — RING, AXON, FLOCK SAFETY, DJI, PARROT, SKYDIO, META / RAY-BAN — one-click vendor signatures from the web UI
- Web config portal on AP `snoopuntothem` / `astheysnoopuntous` at `192.168.4.1`
- **MQTT / Home Assistant integration** with auto-discovery — detection blips publish straight to your dashboard
- **Optional NeoPixel LED** — same firmware with or without: breathing pink while scanning, flash sequence on detection (GPIO4)
- Persistent device history (up to 100 devices, NVS) with custom aliasing
- **Burn-in mode** — lock configuration and boot straight into scanning for fixed deployments
- MAC randomization on boot for privacy
- Also folded into OUI-SPY Unified Blue **Mode 1**

**Use Cases:** Targeted device detection, surveillance-hardware auditing, security sweeps, asset awareness

---


### [OUI-SPY Foxhunter](https://github.com/colonelpanichacks/ouispy-foxhunter)

**Precision proximity tracker for radio direction finding**

- Single target MAC address tracking with real-time RSSI analysis
- Variable proximity beeping based on signal strength (closer = faster beeps)
- Optimized for directional antenna usage and triangulation
- Aggressive scanning parameters for maximum sensitivity
- Clean audio feedback system for field operations
- Good for foxhunting competitions and asset recovery

**Use Cases:** Radio direction finding, asset tracking, security device location, RF analysis

---

### [AXEOFF](https://github.com/colonelpanichacks/axeoff)

**Headless Axon detector — no WiFi, no portal, no config. Just beeps. Instant, all-passive detection of Axon body cams, Tasers, and Fleet units.**

- **Zero interface by design** — power on, hear four ascending beeps, and it's already scanning; no AP, no web server, nothing to configure
- **Seven signatures across both radios** — BT SIG company ID `0x034D`, service UUIDs `0xFC81 / 0xFE6B / 0xFE6C`, IEEE OUI `00:25:DF` on BLE and on WiFi probe/beacon
- **Four sounds are the entire UX** — boot jingle, 8-bit detection arpeggio, lub-dub heartbeat that accelerates as the target closes in, descending pair when it's gone
- **All passive, all the time** — passive BLE scan (never sends a SCAN_REQ) plus promiscuous listen-only WiFi; randomized MAC on every boot
- **Flash from your browser:** [colonelpanichacks.github.io/axeoff](https://colonelpanichacks.github.io/axeoff/)
- Also folded into OUI-SPY Unified Blue **Mode 7**

**Use Cases:** Body-worn camera detection, surveillance transparency, screen-free field sweeps

---

### [OUI-SPY UniPwn](https://github.com/colonelpanichacks/Oui-Spy-UniPwn)

**Advanced Unitree robot exploitation system with web interface**

- BLE-based command injection exploits for Unitree Go2, G1, H1, and B2 robots
- AutoPwn automation with 7-step exploitation and bulletproof error handling
- Real-time BLE scanning with signal strength indicators and target management
- Custom command injection with SSID/password injection methods
- Comprehensive web interface with operations logging and system monitoring
- AES-CFB128 encryption implementation for Unitree's crypto protocol
- Based on original research by Bin4ry and d0splash

**Use Cases:** Security research, authorized penetration testing, educational robotics security assessment

---

### [Flock-You](https://github.com/colonelpanichacks/flock-you)

**Flock Cam detector — passive 2.4 GHz WiFi tiered-confidence detection with GPS wardriving**

- Passive 2.4 GHz promiscuous receiver — no AP, no transmit
- **Tiered confidence** — IE fingerprint (tier 4) + wildcard-probe signature + OUI matches (tiers 1-3), each with its own distinct audio so you know by ear which method fired
- Descending channel hop (11 / 6 / 1) at 250 ms dwell to intercept the target's ascending probe cycle fast
- Session persistence to on-device SPIFFS with CRC validation — previous session viewable in the dashboard history tab
- Flask companion dashboard in `api/` with live GPS-tagged feed, JSON / CSV / KML (Google Earth) export
- Standalone (no host required) or plugged-in (dashboard) — no mode switch
- USB-CDC command protocol: `CMD:DUMP_PREV`, `CMD:DUMP_LIVE`, `CMD:STATUS`, `CMD:VERSION`, `CMD:CLEAR_*`
- Also folded into OUI-SPY Unified Blue **Mode 3**

**Use Cases:** Surveillance-transparency research, privacy auditing, wardriving

> **For research & educational use only.** You assume all liability for any use or misuse of these devices — don't do anything illegal or dumb. Not affiliated with, endorsed by, or associated with any camera-network operator; all trademarks belong to their respective owners.

---

### [Sky-Spy](https://github.com/colonelpanichacks/Sky-Spy)

**Drone RemoteID detection and real-time mapping system**

- Dual-protocol scanning: WiFi promiscuous mode + BLE for OpenDroneID (ASTM F3411)
- Real-time GPS coordinate extraction from drone broadcasts (location, altitude, speed, heading)
- Operator/pilot location tracking and identification
- JSON serial output for mesh-mapper.py visualization integration
- Thread-safe audio alerts: 3 quick beeps on detection, heartbeat every 5 seconds
- Multi-drone tracking: Monitor multiple concurrent drones simultaneously
- Non-blocking buzzer implementation with dedicated FreeRTOS task

**Use Cases:** Drone detection, airspace monitoring, RemoteID compliance verification, counter-UAS awareness

---

### [Remote-ID-Spoofer](https://github.com/colonelpanichacks/Remote-ID-Spoofer)

**WiFi Remote ID spoofer and simulator with swarm mode**

> **WARNING:** Transmitting spoofed Remote ID signals is illegal in many jurisdictions. See the [full legal disclaimer](https://github.com/colonelpanichacks/Remote-ID-Spoofer#legal-disclaimer) before use. This firmware is for authorized security research and education only.

- WiFi-based ASTM F3411 Remote ID broadcast via NAN action frames and AP beacon vendor IEs
- Flask web UI with cyberpunk dark theme, dual control panels, and map-based flight path planning
- Swarm mode: spoof up to 20 simultaneous drones with configurable formations, offset/random flight paths, and stagger start
- Realistic variation engine: altitude drift, speed variation, GPS jitter, heading wobble, TX timing jitter -- all toggleable with live sliders
- Live telemetry feeds showing real-time broadcast data and per-drone swarm status
- Play/Pause/Stop state machine with status ticker and TX count
- Buzzer and LED feedback with mute controls
- 1Hz broadcast rate matching real Remote ID transmitters
- Inspired by [d0tslash](https://github.com/d0tslash) and **H.A.R.D** (Hackers Against Remote ID)

**Use Cases:** Security research, Remote ID protocol analysis, counter-UAS testing, educational demonstration

---

## 3D Prints

Enhance your OUI-SPY with custom 3D printed cases and accessories:

### [OUI-SPY Case – Slide-Lid, Flush USB-C Port](https://makerworld.com/en/models/3644976-oui-spy-case-slide-lid-flush-usb-c-port#profileId-4181453)
**by 1cyb3rpunk**
- Compact travel case with slider
- Single unit protective design for field use and storage
- Easy access to controls and indicators

### [OUI-SPY Case with External Antenna Hole](https://makerworld.com/en/models/1807562-oui-spy-case-with-external-antenna-hole#profileId-1928111)
**by out0fstep**
- Protective case with external antenna hole for enhanced RF performance
- Secure fit for OUI-SPY board with proper ventilation
- Compatible with external directional antennas for foxhunting applications

### [OUI-SPY Travel Case](https://makerworld.com/en/models/1805074-oui-spy-travel-case#profileId-1925189)
**by out0fstep**
- Compact travel case for portable OUI-SPY operations
- Protective design for field use and storage
- Easy access to controls and indicators

### [OUI-SPY Keychain](https://makerworld.com/en/models/1798874-oui-spy-keychain#profileId-1918093)
**by out0fstep**
- Portable keychain case for everyday carry
- Compact design for discreet operations
- Easy access to all controls and indicators

### [Mini Yagi Case](https://makerworld.com/en/models/1808177-mini-yagi-case#profileId-1928700)
**by out0fstep**
- Specialized case for directional antenna operations
- Designed for use with [2.4G Directional Antenna 10.5dB High Gain SMA](https://a.co/d/fv8AJuY)
- Optimized for foxhunting and directional RF detection
- Professional-grade directional antenna setup

### [OUI-SPY SMA Spacer](https://www.printables.com/model/1416886-oui-spy-sma-spacer?lang=cs)
**by Nitekry D Paul**
- SMA connector spacer for external antenna mounting
- Ensures proper antenna positioning and signal optimization
- Compatible with various SMA antenna configurations

### [OUI-SPY Tacti-kewl yagi grip with accessory mounts](https://makerworld.com/en/models/1945916-tacti-kewl-yagi-grip-with-oui-spy-mount#profileId-2090387)
**by out0fstep**
- Universal yagi Grip for foxhunting
- picitinny rail compatibility
  




---

## Hardware Specifications

- **MCU:** ESP32-S3 dual-core processor
- **Connectivity:** WiFi 802.11n, Bluetooth 5.0, BLE
- **Audio:** Integrated buzzer with PWM control
- **Power:** USB-C powered with efficient power management
- **Antenna:** Built-in antenna with option for external directional antenna
- **Form Factor:** Compact PCB design optimized for portable use

## Quick Start

### With the app (recommended)

1. **Purchase** your OUI-SPY board from [colonelpanic.tech](https://colonelpanic.tech)
2. **Get the [OUI SPY Recon app](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/latest)** for Android or macOS
3. **Flash the board** from the [web flasher](https://colonelpanichacks.github.io/oui-spy-unified-blue/)'s **App version** tab
4. **Pair it** in the app: **Settings > Connections**, switch on **Board over Bluetooth** and pick your board. The first time, it asks for the PIN: `123456`

### Standalone: Unified Blue

1. **Flash the [Unified Blue](https://github.com/colonelpanichacks/oui-spy-unified-blue) firmware** from the [web flasher](https://colonelpanichacks.github.io/oui-spy-unified-blue/unified-blue/)'s **OUI SPY Unified Blue** tab — one flash, all seven modes
2. **Power on** and connect to WiFi AP `oui-spy` / password `ouispy123`
3. **Select your mode** from the web selector at `http://192.168.4.1`
4. **Device reboots** into your chosen mode — hold BOOT 2s to return to menu anytime

### AP credentials per mode

Each mode brings up its own access point with its own credentials. After a
mode switch you are joining a **different** network, not the selector AP.

| Mode | SSID | Password | Dashboard |
|------|------|----------|-----------|
| **Boot Selector** | `oui-spy` | `ouispy123` | `192.168.4.1` |
| **Detector** | `snoopuntothem` | `astheysnoopuntous` | `192.168.4.1` |
| **Foxhunter** | `foxhunter` | `foxhunter` | `192.168.4.1` |
| **Flock-You BLE** | `flockyou` | `flockyou123` | `192.168.4.1` |
| **Flock-You WiFi** | *none* | — | USB-CDC + Flask dashboard |
| **Sky Spy** | *none* | — | serial JSON output only |
| **AXEOFF** | *none* | — | beeps only |

Selector, Detector, and both Flock-You APs are changeable from their web UI
and persist to NVS. Foxhunter is fixed.

> **Can't load `192.168.4.1` after joining?** On Android, a network with no
> internet gets deprioritised and your browser traffic goes out over mobile
> data instead. Turn mobile data off, or accept the "stay connected" prompt.
>
> **Says the password is wrong?** If you previously joined an AP with the
> same SSID under different credentials, your phone is retrying the saved
> one. Forget the network and rejoin.

## Technical Features

### Advanced BLE Scanning
- Maximum aggressive scanning parameters for optimal detection
- Dual-core processing for concurrent web interface and scanning
- Real-time RSSI analysis and signal strength reporting
- Support for both active and passive scanning modes

### Privacy & Security
- MAC address randomization for stealth operation
- No traceable hardware fingerprints
- Secure web configuration with timeout protection
- Local processing - no cloud dependencies

### Audio System
- Multiple beep patterns for different alert types
- Variable frequency proximity indication
- Clean startup and ready signals
- Non-overlapping audio sequencing

---

## OUI Reference

Looking for manufacturer prefixes?
Check the full list here: [OUI List (ouis.md)](https://github.com/colonelpanichacks/ouispy-detector/blob/main/ouis.md)

Gotta catch 'em all — contribute your findings!

If you need to verify an OUI, use one of these lookup tools:

- **Official IEEE OUI Lookup:** https://standards.ieee.org/products-services/regauth/oui/index.html
- **Alternate OUI Lookup:** https://macaddress.io/

---

**Choose your firmware above and start detecting.**

## License

MIT, see [LICENSE](LICENSE). Hardware available commercially on [colonelpanic.tech](https://colonelpanic.tech).
