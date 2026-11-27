# Home Assistant Integration (Future Feature Consideration)

> [!NOTE]
> **Status:** Future Feature Consideration / Roadmap.
> Home Assistant integration is not yet implemented in the current production release of StoryDeck Core. This document outlines the architectural strategy for integrating with Home Assistant in tandem with the established [`cdnninja/yoto_ha`](https://github.com/cdnninja/yoto_ha) integration without duplicating entities or features.

---

## 🎯 Architecture Philosophy: Complement, Don't Duplicate

Home Assistant users already have access to the first-party and community [`yoto_ha`](https://github.com/cdnninja/yoto_ha) integration, which directly queries Yoto Cloud and provisions:
- `media_player.yoto_<player_name>` (Playback transport, volume steps, cover art, track progress)
- `sensor.yoto_<player_name>_battery` & `battery_status`
- `sensor.yoto_<player_name>_temperature` & `ambient_light`
- `switch.yoto_<player_name>_nightlight` & Day/Night schedule entities
- Direct card playback services via `yoto://card/<id>`

### The StoryDeck Role in Home Assistant
StoryDeck Core does **not** re-export Yoto hardware `media_player` entities or recreate hardware battery/nightlight sensors. Instead, StoryDeck Core exposes **middleware-exclusive constructs** that only StoryDeck knows about:

1. **StoryDeck Touch Hardware Appliances:**
   - Online/offline status, Wi-Fi RSSI, and IP address of physical 4.3" bedside touchscreens.
   - Screen backlight state / sleep status.
   - Active paired Listener Profile on that physical touchscreen.
2. **Listener Profile & Curation States:**
   - Active Listener Profile selector (`select.storydeck_active_profile`).
   - Profile bedtime lock toggle (`switch.storydeck_<profile>_bedtime_lock`).
   - Profile-assigned player binding (`select.storydeck_<profile>_target_player`).
3. **Smart Network Proximity & Travel Presence:**
   - Proximity sensor (`binary_sensor.storydeck_<player>_home_proximity` or `sensor.storydeck_<player>_presence_badge`).
   - Flags whether the player is home on the local subnet or traveling away (`✈️ AWAY`), allowing Home Assistant automations to automatically suspend nursery sleep routines while on vacation.
4. **Coordinated Sleep Timers:**
   - Exposes StoryDeck's synchronized bedtime sleep timer controls (`number.storydeck_<player>_sleep_timer`), which coordinate directly with Yoto's native API while honoring travel proximity safety locks.

---

## 🏛️ Ecosystem Topology

```mermaid
flowchart TD
    subgraph HA["Home Assistant"]
        YotoHA["yoto_ha Integration\n(cdnninja/yoto_ha)"]
        StoryDeckMQTT["StoryDeck MQTT Discovery\n(Planned StoryDeck Addon/Bridge)"]
        Automations["Home Assistant Automations &\nLovelace Dashboards"]
    end

    subgraph YotoEcosystem["Yoto & Core Infrastructure"]
        YotoCloud["Yoto Developer Cloud"]
        Core["StoryDeck Core Hub\n(Port 5055)"]
        Touch["StoryDeck Touch\n(Waveshare 4.3-inch Bedside)"]
        Player["Yoto Player / Mini"]
    end

    YotoHA <-->|"Cloud API (Media Player, Hardware, Battery, Nightlight)"| YotoCloud
    YotoCloud <--> Player

    Touch <-->|"Local REST / WebSocket"| Core
    Core <-->|"Proximity & Metadata"| Player
    Core -->|"StoryDeck Metadata & Appliance State"| StoryDeckMQTT

    YotoHA --> Automations
    StoryDeckMQTT --> Automations

    Automations -.->|"Control Hardware via yoto_ha\nControl Profiles/Timers via StoryDeck"| HA
```

---

## 📋 Non-Duplicative Entity Mapping Specification

| Entity Domain | Responsible Integration | Entity ID Pattern | Purpose & Rationale |
| :--- | :--- | :--- | :--- |
| **Physical Yoto Media Player** | `yoto_ha` | `media_player.yoto_<player>` | Transport controls, volume 0-16, now playing, official media browser. |
| **Yoto Hardware Sensors** | `yoto_ha` | `sensor.yoto_<player>_battery`, `temperature` | Hardware battery level, charging state, room temperature, nightlight color. |
| **StoryDeck Touch Appliance** | **StoryDeck Core** | `binary_sensor.storydeck_touch_<device>_status` | Device connectivity of the bedside Waveshare ESP32 touch appliance. |
| **Bedside Display Backlight** | **StoryDeck Core** | `switch.storydeck_touch_<device>_screen` | Turn bedside touch screen display off/on for sleeping. |
| **Active Bedside Profile** | **StoryDeck Core** | `select.storydeck_touch_<device>_active_profile` | View or switch which listener's library is currently loaded on the bedside touch. |
| **Bedtime Profile Lockout** | **StoryDeck Core** | `switch.storydeck_profile_<listener>_bedtime_lock` | Software lockout gate preventing listener from starting new audio after curfew. |
| **Network Proximity / Travel** | **StoryDeck Core** | `binary_sensor.storydeck_<player>_is_home` | Subnet-aware travel presence (`on` = home, `off` = away). |
| **Bedtime Sleep Timer** | **StoryDeck Core** | `number.storydeck_<player>_sleep_timer` | Timer countdown that disarms automatically when traveling to prevent ghost cuts. |

---

## 💡 Practical Automation Examples

### 1. Nursery Bedtime Routine (Using Both Integrations Together)
```yaml
alias: "Nursery: Bedtime Audio & Lights"
trigger:
  - platform: time
    at: "19:30:00"
condition:
  # Only run if the Yoto Player is confirmed home on the local subnet via StoryDeck
  - condition: state
    entity_id: binary_sensor.storydeck_nursery_is_home
    state: "on"
action:
  # 1. Dim the bedside touch display via StoryDeck
  - action: switch.turn_off
    target:
      entity_id: switch.storydeck_touch_nursery_screen
  # 2. Set Yoto nightlight to warm orange via yoto_ha
  - action: light.turn_on
    target:
      entity_id: light.yoto_nursery_nightlight
    data:
      rgb_color: [255, 140, 0]
      brightness_pct: 15
  # 3. Start Bedtime audio via yoto_ha
  - action: media_player.play_media
    target:
      entity_id: media_player.yoto_nursery
    data:
      media_content_type: "yoto"
      media_content_id: "yoto://card/bedtime_stories_vol1"
  # 4. Set 30-minute sleep timer via StoryDeck
  - action: number.set_value
    target:
      entity_id: number.storydeck_nursery_sleep_timer
    data:
      value: 30
```

### 2. Vacation / Travel Safety Lock
When family leaves home, `binary_sensor.storydeck_nursery_is_home` turns `off` (`✈️ AWAY`). Home automations naturally bypass nursery audio routines, preventing random bedtime stories from playing unexpectedly in a hotel room or grandma's house.
