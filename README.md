# 2009 Apple iMac 27" HDMI Monitor Conversion

> Turning a dead iMac into the best 2560×1440 monitor you can buy for under $200 — with everything still working.

| Feature | Apple Cinema Display 27" | This Build |
|---------|--------------------------|------------|
| Panel | 2560×1440 IPS | 2560×1440 IPS |
| iSight Camera | ✅ | ✅ |
| Microphone | ✅ | ✅ |
| Speakers | ✅ | ✅ |
| SD Card Reader | ✅ | ✅ |
| IR Receiver | ✅ | ✅ |
| Ambient Light Sensor | ✅ | ✅ |
| USB Hub | ✅ | ✅ |
| Voice Commands | ❌ | ✅ |
| HDMI Input | ❌ | ✅ |
| Internal Signal Generator | ❌ | ✅ |
| BLE Remote Control | ❌ | ✅ |
| Internal PSU (no brick) | ❌ | ✅ |
| DisplayPort Input | ✅ | ❌ |
| Thunderbolt Daisy Chain | ✅ | ❌ |
| Optical Slot DVD-RW | ❌ | ✅ |

---

## Overview

This project converts a 2009 Apple iMac 27" (A1312) into a fully standalone HDMI monitor. The logic board and MXM GPU are removed and sold, making the BOM cost negative before a single part is purchased. What remains is one of the finest monitor enclosures ever made: aluminum chassis, 27" 2560×1440 IPS panel, integrated speakers, iSight camera, SD card reader, IR receiver, and a power button that still does exactly what it should.

No hot glue. No dangling boards. No compromises on the peripheral story.

NOTE: This is not Target Display Mode. The Apple logic board is removed; the original panel and peripherals are driven by new internal electronics.

---

## Status

> Active build. Hardware validated. Awaiting HDMI controller board delivery (10–14 days) and audio amplifier delivery (7–10 days).

---

## Hardware

### Display
- **Panel**: LM270WQ1-SDA2 — original Apple 27" 2560×1440 IPS
- **Controller**: LCD controller board for LM270WQ1-SDA2, HDMI/VGA/eDP, 2K iMac panel driver board
- **Inputs**: HDMI (primary, via enlarged mDP1 port opening), VGA (internal, to TTGO-VGA)

### Power
- **PSU**: Original Delta (stock, untouched mains section, foil wrapped)
- **Always-on rail**: `PP12V_G3H_ACDC` — 11.97V measured
- **Buck 1**: 5.04V → XIAO ESP32-S3 Service Controller
- **Buck 2**: 5.03V → LILYGO TTGO-VGA
- **Fan**: AVC blower direct on 12V (retained, stock mounting)

### Service Controller — XIAO ESP32-S3
- Always-on via `PP12V_G3H_ACDC` buck
- Connected to stock Apple U.FL antenna (left side)
- OTA update capable
- Handles:
  - Power button (open-loop momentary → GPIO with 10K pullup to 3.3V)
  - PS_ON control via NPN transistor stage (pull-to-GND, PSU enable)
  - `PP12V_G3H_ACDC` presence monitoring (PSU health)
  - `PP12V_S0_PS` monitoring (system-on confirmation)
  - OSD button board control (pull-to-GND per button)
  - Ambient light sensor input
  - IR receiver passthrough / reinterpretation
  - BLE phone interface (OSD toy, status, diagnostics)
  - Mode switching to/from TTGO-VGA for status display

### Maker Playground — LILYGO TTGO-VGA
- Attached to VGA input of HDMI controller board (internal)
- Displays status during OTA updates, boot events, mode changes
- Persistent maker access point: test patterns, diagnostics, ESPDoom
- Update flow: XIAO triggers VGA mode → TTGO prints status lines → XIAO switches back on completion

### USB Hub Mesh
- **U2HUB** (primary): 4× USB 2.0 rear ports → downlink to U2HUB2 Port 1
- **U2HUB2** (peripheral hub):
  - Port 1: U2HUB downlink
  - Port 2: Apple iSight Camera (cable 593-1027)
  - Port 3: Apple SD Card Reader 820-2531-B (cable 593-1041-B)
  - Port 4: Apple IR Receiver 820-2540-A

### XIAO #2 — Cinema Display Identity Spoof
- USB HID descriptor spoofing Apple Cinema Display (VID/PID)
- macOS: recognized as ACD, correct profile, all peripherals enumerate natively
- Windows: triggers USB MSC "driver disc" — serves `README.txt` + `index.html` with BootCamp driver instructions and links (no hosted binaries)
- Tied into USB hub mesh

### Audio
- Source: HDMI controller board audio output
- Amplification: 2× TPA6211A1 3.1-W mono fully differential amplifiers (pending delivery) driving original Apple speakers
- Both 1/8" jacks on rear I/O driven from same amp circuit

### Rear I/O (Custom PETG Insert)
| Port | Function |
|------|----------|
| HDMI | Primary video input (enlarged mDP1 opening) |
| mDP1 | PETG silver plug |
| mDP2 | PETG silver plug |
| 2× 1/8" | Stereo audio out |
| 4× USB 2.0 | Hub downlinks |
| Ethernet | PETG silver plug |

### OSD Control Panel
- HDMI controller OSD PCB mounted in memory bay opening (bottom of chassis)
- Printed PLA-CF insert: print-in-place plungers, c-clip retention, original Apple screws
- Memory bay cover: 170mm × 21mm plate, 168mm × 19mm inner lip, 1.5mm plate / 1.2mm lip, screw holes at 5mm from ends, 80mm center-to-center
- Status LED routed through insert
- Extra buttons (MCU mode, reset) included in layout

### Optical Drive Bay (Optional Addon)
- Slot available, bracket guide printed
- Restore path: USB-SATA bridge + slim optical drive, 5V from internal buck, printed alignment guide
- Software or physical eject button optional

---

## Power Sequencing

```
AC present
  └─ PP12V_G3H_ACDC live (11.97V)
       └─ Bucks live → XIAO boots → listening

Power button press
  └─ XIAO GPIO pulled LOW (10K pullup, dry contact)
       └─ XIAO NPN stage pulls PS_ON to GND
            └─ PSU enables → PP12V_S0_PS live
                 └─ HDMI controller, hubs, peripherals power on

Power button hold / soft off
  └─ XIAO releases PS_ON → PSU disables
       └─ XIAO remains on (G3H rail still live)
```

---

## Preserved Original Hardware

| Component | Board | Cable | Status |
|-----------|-------|-------|--------|
| iSight Camera | — | 593-1027 | ✅ Retained |
| SD Card Reader | 820-2531-B | 593-1041-B | ✅ Retained |
| IR Receiver + LED | 820-2540-A | — | ✅ Retained |
| Power Button | — | — | ✅ Retained |
| Ambient Light Sensor | — | — | ✅ Retained |
| Speakers (L+R) | — | — | ✅ Retained |
| AVC Blower Fan | — | — | ✅ Retained |
| Wi-Fi/BT Antennas | U.FL | — | ✅ Repurposed (ESP32) |
| Aluminum Chassis | — | — | ✅ Retained |

---

## What Was Removed / Sold

| Item | Disposition |
|------|-------------|
| Logic Board | Sold — negative BOM contribution |
| MXM GPU | Sold — negative BOM contribution |
| Optical Drive | Removed — bay available for optional addon |
| CPU/GPU fans | Removed — "Apple fans don't sell for shit unless bulk" box |

---

## CAD / Printed Parts

- `2009_imac_memory_bay_cover_blank.scad` — OpenSCAD parametric memory bay cover with print-in-place plungers
- Rear I/O insert (PETG Silver) — in progress, pending HDMI controller PCB dimensions
- Optical drive bracket alignment guide — in progress

---

## Cost

| Item | Cost |
|------|------|
| Logic Board (sold) | −$ |
| MXM GPU (sold) | −$ |
| HDMI Controller Board | + |
| Bucks (×2) | + |
| XIAO ESP32-S3 (×2) | + |
| LILYGO TTGO-VGA | + |
| USB 2.0 hub boards (×2) | + |
| TPA6211A1 (x2)  | + |
| PETG / PLA-CF filament | + |
| Misc (JST, wire, shrink) | + |
| **Net** | **< $0 before parts / ~$150–180 complete** |

> Exact BOM will be updated when build is complete.

---

## License

Hardware design files: [CERN OHL-P v2](https://ohwr.org/cern_ohl_p_v2.txt)  
Documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  
Firmware: [MIT](https://opensource.org/licenses/MIT)

---

## Author

**Jason / ThisOldCPU**  
[YouTube](https://youtube.com/@ThisOldCPU) · [GitHub](https://github.com/thisoldcpu)
