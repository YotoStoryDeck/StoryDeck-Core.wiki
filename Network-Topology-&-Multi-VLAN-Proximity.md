# Network Topology, Multi-VLAN & Travel Safety

This document explains the network architecture of **StoryDeck Core**, cross-VLAN deployment patterns, and the intelligent **Travel & Network Proximity Detection Engine**.

---

## 🌐 1. Network Topology & Cross-VLAN Architecture

In a structured homelab or family smart home, devices often reside in segmented VLANs for security:
- **Trusted LAN (Server / Admin VLAN):** Home servers, Audiobookshelf, StoryDeck Core (`:5055`), and admins' mobile phones.
- **IoT / Listeners VLAN:** Physical Yoto Players, ESP32 StoryDeck Touch displays, and smart speakers.
- **Guest / Roaming Network:** Visiting mobile devices and travel hotspots.

```mermaid
flowchart TD
    subgraph TrustedLAN["Trusted LAN (&lt;trusted-lan-cidr&gt;)"]
        Core["StoryDeck Core Hub &amp; Embedded Streamer<br/>(&lt;core-server-ip&gt;:5055)"]
        ABS["Audiobookshelf<br/>(&lt;abs-server-ip&gt;:13378)"]
    end

    subgraph IoTVLAN["IoT &amp; Listener Network (&lt;iot-vlan-cidr&gt;)"]
        TouchDevice["StoryDeck Touch<br/>(ESP32-S3 Display)"]
        YotoPlayer["Physical Yoto Player<br/>(Home Wi-Fi)"]
    end

    subgraph Remote["Roaming / Away Networks"]
        HotspotPlayer["Physical Yoto Player<br/>(Cellular Hotspot / Car)"]
    end

    TouchDevice -->|"REST API &amp; Thumbnails (:5055)"| Core
    Core <-->|"Metadata, Streams &amp; Progress Sync"| ABS
    YotoPlayer <-->|"LAN Stream /s/audio/... (:5055)"| Core
    HotspotPlayer <-->|"Public SSL Stream /s/audio/..."| Core
```

### Firewall Rules for Cross-VLAN Operation:
1. **IoT to Core (`:5055`):** Allow TCP port `5055` from `<iot-vlan-cidr>` to `<core-server-ip>` (covers Touch REST feeds, OTA firmware pulls, and Yoto player `/s/audio/` + `/s/icon/` streams).
2. **Core to IoT:** Allow established traffic plus HTTP port `80` from `<core-server-ip>` to Touch device LAN IPs when triggering remote OTA updates (`/ota/trigger`) or MicroSD cache maintenance (`/sd/*`).

---

## ✈️ 2. Subnet Proximity & Travel Safety Engine

### The Problem: Ghost Sleep Timers & Remote Interruptions
When listener travel away from home (in the car on a cellular hotspot or in a hotel room on travel Wi-Fi), the physical Yoto player remains connected to the cloud via MQTT.
If a bedtime automation or sleep timer triggers at home while the listener is traveling in a different time zone, the player might unexpectedly stop playing or change volume, causing frustration!

### The Solution: Multi-Tiered Proximity Detection
StoryDeck Core actively assesses the network proximity of every configured player:

```mermaid
flowchart TD
    Start["Check Player Network Proximity"] --> OnlineCheck{"Is Player Online\nin Yoto Cloud?"}
    
    OnlineCheck -- No --> OfflineMode["Flag as ⚪ OFFLINE"]
    OnlineCheck -- Yes --> WANCheck{"Does Player's Reported WAN Egress IP\nMatch Home Gateway Public IP?"}
    
    WANCheck -- Yes --> HomeMode["Flag as 🏠 HOME Mode\n(Enable Full Bedtime Automation)"]
    WANCheck -- No --> AwayMode["Flag as ✈️ AWAY Mode\n(Disarm Automated Sleep Timers)"]

    AwayMode --> Action["Display ✈️ AWAY Badge on Touch Screen\nDisarm Destructive Remote Timers"]
```

### Proximity Statuses:
- 🏠 **HOME:** Player shares the home gateway public WAN egress IP or streams directly via local LAN/VLAN IP addresses. Full bedtime automation, volume limits, and sleep timers apply.
- ✈️ **AWAY:** Player is connected via an external network (cellular mobile hotspot, vacation rental, or hotel Wi-Fi) with a mismatched public IP address:
  - Displays a subtle `✈️ AWAY` status badge on the Touch screen.
  - Automatically suspends automated bedtime sleep timer triggers to prevent killing audio while traveling in different time zones.
  - Commands the player to utilize the public HTTPS stream address.

