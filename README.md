# Fantic Analyzer

An independent Android companion app for the **e-shock BLE communication module** integrated into modern Fantic motorcycles (Caballero 125/500, XMF/XEF 125). Connects via Bluetooth Low Energy (UDS over BLE) to display live telemetry, record trips, run diagnostics, navigate, and manage maintenance.

<p align="center">
  <img src="https://github.com/user-attachments/assets/37232971-7975-4077-858f-bafb0931bf9e" width="200">
  <img src="https://github.com/user-attachments/assets/65652787-b581-4b5b-8038-ce76f760e808" width="200">
</p>

## Contents
- [Features at a Glance](#features-at-a-glance)
- [Quick Start & How-To](#quick-start--how-to)
- [Supported Models & VIN Decoding](#supported-models--vin-decoding)
- [Technical Docs & Related Projects](#technical-docs--related-projects)
- [Disclaimer & Legal](#disclaimer--legal)
- [Thanks & Contact](#thanks--contact)

---

## Features at a Glance

### Cockpit & Live Dashboard
- **Fantic Design System (Light & Dark):** Localized in **EN / DE / FR / IT** with configurable color styles (`multi`, `race`, `mono`), compact landscape tab navigation, clean offline empty states, and orientation lock.
- **Fullscreen Cockpit (Portrait & Landscape):** 240° animated RPM arc gauge, tap-to-switch **GPS ↔ ECU speed**, live speed-limit alerts (visual + helmet/speaker gong via Overpass API), shift light (`Schaltblitz`), and **2 customizable telemetry slots** persisted per bike.
- **2D Lean & Pitch Sensor:** Orientation-independent roll/grade calculation with 5-second or instant calibration.
- **Smart Cockpit & Pocket Mode:** Launch directly from the Dash bar — supports standalone **"Free Ride"** GPS/sensor recording without a connected module, reliable Pocket Mode with live distance notifications, and safe GPX/CSV finalization on disconnect or cold shutdown.
- **Unified Status Banners:** Rain/storm alerts (Open-Meteo) and active MIL/DTC warnings cleanly integrated above the dashboard.

### FaReFlash Extended Telemetry & Rider Assistant
When connected to a gateway running [FaReFlash](https://github.com/MarioLange1983/FaReFlash), Fantic Analyzer automatically unlocks:
- **Live OBD-II & Status Cards:** Intake pressure (**MAP**), **IAT**, **Ignition Timing**, plus **Turn Signals / Hazard**, **ABS**, and **ECU** indicators.
- **Rider Assistant & Helmet TTS:** Configurable visual banners and spoken alerts for coolant overheating, low battery, new DTCs, forgotten turn signals, ABS Offroad mode, and engine warm-up (cold-RPM warning + ready notification).
- **Gateway Health & Blackbox:** Chip temperature, supply voltage, Wi-Fi AP toggle, and blackbox freeze-frame viewer.

### Navigation & Weather
- **Motorcycle Routing (Valhalla + MapLibre):** Avoid highways, tolls, ferries, or unpaved roads; supports custom Valhalla servers, destination search (Photon), favorites, **1-tap Home & Work quick destinations**, and background turn-by-turn voice guidance (**EN / DE / FR / IT**).
- **GPX Tours & Round-Trips:** Import external `.gpx` files (Kurviger, Calimoto, Garmin) or re-ride recorded trips with smart loop entry, or generate 20–250 km round-trips with anti-spur filtering.
- **Real-Time Rain Warnings:** Background Open-Meteo precipitation monitoring with visual and spoken alerts.

### Trip Recording & Analytics
- **GPX + CSV Logging (BLE & Free Ride):** Garmin-compatible GPX (coordinates, altitude, RPM, speed, engine temp, lean angle) plus detailed CSV snapshots stored per VIN — or under **`FREE RIDE`** when recording via GPS/phone sensors without a module.
- **Yearly Season Summary:** Collapsible per-bike, per-year overview in the Trips tab showing distance, ride count, riding time, top speed & max lean angle, monthly kilometer bar chart, and yearly season costs.
- **Replay, Charts & Shareable Cards:** MapLibre route replay with speed controls, synchronized zoomable Vico charts, cornering style rating, shareable **Trip Cards** (`Card`, `Photo`, `Sticker` + **Private Mode**), and **RiderCard** images.

### Diagnostics, Garage, Maintenance & Document Safe
- **Vehicle Hero Card, Fuel Range & Find My Bike:** Top-of-tab vehicle overview with tap-to-change avatar, odometer, service countdown, 1-tap **"Refueled"** range estimator, and parking-spot saver with navigation back to your bike.
- **Real-Time DTC & MIL Monitor:** Categorized into Critical / Warning / Notice with rider action recommendations, VIN-vs-Gateway profile mismatch check, and optional Debug Terminal (`SCAN` / `LOOPSCAN` / raw UDS).
- **Multi-Bike Offline Garage:** Tracks odometer, specs (tires, oil, registration/HU dates), unified service intervals (1,000 km initial + model-specific regular intervals), virtual wear bars, swipe-to-delete, and push reminders.
- **Customizable Multi-Page PDF Health & Service Report:** Choose sections before export (Tech Specs, ECU/DTCs, Digital Service History, Workshop Stamp Box, optional Highlights & Costs, Hide License Plate, Workshop Note, plus automatic **FaReFlash** battery, blackbox & freeze-frame diagnostics).
- **Encrypted Document Safe & Cost Analytics:** AES-256 vault for registration, ABE, TÜV, and invoices with **ML Kit Document Scanner & OCR**, automatic TÜV date detection, and yearly/category cost charts.
- **Encrypted `.fsafe` Backup:** Password-protected export/import of vehicle profile, documents, service history, **app/cockpit/rider-assistant settings & navigation favorites**, and optional trips.
- **Helmet Companion & Home-Screen Widgets:** Auto-launch and auto-connect when your Sena/Cardo powers on (with volume, brightness, rotation restore, and silent audio keep-alive), plus a **Vehicle Status Widget (`4×1` / `4×2`, System Auto / Dark / Light, transparency & live preview)** and a **transparent `1×1` QuickStart Widget**.

---

## Quick Start & How-To

- **First Connection:** Tap the LED icon (or **Connect** on the Vehicle tab) to pair and connect via BLE (`Just Works` pairing runs automatically; confirm the Android pairing prompt if shown).
- **Start Riding / Cockpit:** Tap the **Cockpit** icon in the Dash bar to launch Fullscreen mode (with or without trip recording), start a standalone **Free Ride** recording without a module, or add the **QuickStart Widget** for 1-tap connect + calibrate + record.
- **Helmet Automation:** Go to **Settings → Helmet Companion**, pick your paired intercom, and enable the desired automations.
- **Document Safe & PDF:** Open the **Vehicle** tab → **Folder icon** for the AES-256 Safe, or the **PDF icon** to customize and export the multi-page health & service report.
- **Backup & Restore (`.fsafe`):** Go to **Settings → Data Management → Vehicle Export / Import** to transfer your bike, documents, settings, and trips between devices.
- **Debug Terminal:** Enable **Settings → Developer & Debug → Always show Debug Terminal** for `SCAN`, `LOOPSCAN`, and raw UDS commands.

> [!CAUTION]
> Sending malformed UDS commands in Debug Mode can trigger ECU error codes or lockouts. Only use raw commands if you know the UDS protocol.

---

## Supported Models & VIN Decoding

The app decodes the 17-character Fantic VIN (`ZFM` + 4-char Model + 2-char Submodel + Year `R=2024 / S=2025` + `M` + 6-digit Serial):

| Model | Submodel | Variant | Gateway Profile |
| :--- | :--- | :--- | :--- |
| `CA13` / `CA14` | `0S`, `1S`, `5S`, `1F`, `1R` | Caballero 125 (Scrambler / Deluxe / Flat Track / Rally) | **Model 5** (`0x0005`, Full Telemetry) |
| `CA50` | `1S`, `5S`, `1F`, `1R` | Caballero 500 (Scrambler / Deluxe / Flat Track / Rally) | **Model 4** (`0x0004`, Full Telemetry) |
| `FA13` | `MP`, `MC`, `EP`, `EC` | XMF / XEF 125 (Performance / Competition) | **Model 1** (`0x0001`, Limited Telemetry) |

*Primarily tested on a **2024 Fantic Caballero 125/500** (Euro 5) and **Android 15/16/17 (Pixel 9)**. Other 2024/2025 Euro 5 / Euro 5+ Fantic models using the e-shock module are likely compatible.*

---

## Technical Docs & Related Projects

- 📘 **[PROTOCOL.md](PROTOCOL.md):** BLE GATT (`0xE550`), framing, CRC-8, Security Access, `C3`/`C4` streams, and complete BLE/CAN DID tables.
- 🧪 **[EMULATOR.md](EMULATOR.md):** ESP32-C3 CAN-bus ECU emulator (`Fantic-CAN-Lab`) for bench testing without a motorcycle.
- 🔧 **[FaReFlash](https://github.com/MarioLange1983/FaReFlash):** Experimental clean-room gateway firmware for the ESP32-C3 module, fully compatible with this app.

**Stack & APIs:** Jetpack Compose (Material 3), MapLibre Native, OpenFreeMap, Vico Charts, Valhalla, Photon, Overpass API, Open-Meteo, Google ML Kit (Scanner & OCR), Jetpack Security Crypto & DataStore, Coil.

---

## Disclaimer & Legal

- **Experimental / As-Is:** Independent private research project created without manufacturer documentation or support, developed with AI assistance. Provided without warranty — use at your own risk.
- **EU/German Interoperability Compliance:** Conducted strictly for non-commercial, private interoperability and personal vehicle maintenance in accordance with **§ 3 GeschGehG** and **§ 69e UrhG**.
- **FAQ – Why a License Key?** Keeps feedback tied to active testers and prevents uncontrolled redistribution of an experimental diagnostic tool.
- **Clean Disconnect:** Active BLE streams and trip recordings are automatically finalized on normal exit, disconnect, or swipe-kill.

---

## Thanks & Contact

Thanks to **ariciluca85**, **FlaFlaMobile**, **DavidePepo**, **lukasmuller90**, **DommenicoRenna**, **giovesoft**, **Lionel Thiery**, and **ambroiseloiselpro** for logs, testing, and support.

Questions or feedback? Open an issue in this repository and leave your contact details.
