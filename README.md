# GUI MAN

Web platform for managing an ESP32-S3 motorcycle display: **firmware OTA**, **drag-and-drop dashboard editing**, **custom fonts/images**, and **theme deployment**.

> This repository is focused on the web/device-management side. Vehicle values such as RPM, TPS, battery voltage, ECT, IAT, O2 and vehicle speed are already read from the motorcycle ECU over **K-Line**. The K-Line hardware path uses optical isolation and is already working reliably.

## Product context

Target display hardware:

- MCU: ESP32-S3
- Display variants:
  - 2.8 inch, typically 320×240
  - 3.5 inch, typically 480×320
- LCD transport may be SPI or parallel depending on hardware version
- Vehicle data source: ECU over K-Line
- Additional local sensors may include outside temperature/humidity
- Future device features may include anti-theft/location features

The web application must let an end user:

1. See and manage their display device.
2. Update ESP32 firmware over OTA.
3. Visually edit the dashboard by dragging/resizing elements.
4. Add ECU-data widgets such as RPM, TPS, ECT, IAT, O2, battery and speed.
5. Add free text.
6. Upload custom images/backgrounds.
7. Upload or select fonts.
8. Change colors, sizes, positions, layers and widget styles.
9. Preview at the exact target resolution.
10. Send a theme to the ESP32 without reflashing firmware.
11. Recover/reflash a device over USB as a fallback path.

## Core design rule

**Firmware OTA and UI/theme updates are two separate systems.**

- Firmware OTA changes executable ESP32 code.
- Theme deployment changes only layout/config/assets.
- A simple color/font/layout change must never require recompiling firmware.

```mermaid
flowchart LR
    U[User] --> W[Web App]

    subgraph Cloud
      W --> E[Dashboard Editor]
      W --> D[Device Manager]
      W --> F[Firmware Manager]
      E --> TC[Theme Compiler]
      TC --> AS[(Asset Storage)]
      F --> AS
      D --> API[Device API]
    end

    API <-->|HTTPS| ESP[ESP32-S3]
    AS -->|Firmware / Theme / Assets| ESP

    ECU[Motorcycle ECU] -->|K-Line via opto isolation| ESP
    ESP --> LCD[2.8 / 3.5 inch LCD]
```

## Recommended web architecture

For the first implementation:

- **Next.js + React** for the web application
- **react-konva / Konva** for the visual editor canvas
- **Zustand** for editor state/history
- PostgreSQL for users/devices/themes/releases when persistence is required
- S3-compatible object storage for firmware, images, fonts and compiled theme assets
- HTTPS pull model for ESP32 firmware/theme download

The editor should behave like a small, controlled version of Canva/Figma rather than a general website builder. Only objects supported by the ESP32 UI engine are allowed.

## Main system modules

```mermaid
flowchart TB
    WEB[Web UI]

    WEB --> EDITOR[Visual Dashboard Editor]
    WEB --> DEVICES[Device Manager]
    WEB --> OTAUI[Firmware Releases]

    EDITOR --> STATE[Editor State]
    STATE --> JSON[Theme JSON]
    STATE --> IMAGE[Image Pipeline]
    STATE --> FONT[Font Pipeline]

    JSON --> BUILD[Theme Compiler]
    IMAGE --> BUILD
    FONT --> BUILD

    BUILD --> STORE[(Object Storage)]
    OTAUI --> STORE

    DEVICES --> API[Device API]
    API --> ESP[ESP32-S3]
    STORE --> ESP

    ESP --> UIENGINE[LVGL UI Engine]
    UIENGINE --> LCD[LCD]
```

## Data separation

The UI engine should consume normalized vehicle values, not K-Line packets directly.

Example logical sources:

```text
rpm
speed
tps
battery_voltage
engine_temp
intake_temp
o2
outside_temp
outside_humidity
```

The K-Line/ECU decoder updates vehicle data. The UI engine binds widgets to those normalized names.

```mermaid
flowchart LR
    KL[K-Line ECU data] --> DEC[ECU decoder]
    DEC --> VD[VehicleData]
    VD --> UI[UI Engine]
    THEME[Theme definition] --> UI
    UI --> LCD[LCD]
```

## Repository documentation

**Coding agents should read these before implementing features:**

- [System architecture](docs/ARCHITECTURE.md)
- [System flows](docs/FLOWS.md)
- [Theme and UI schema](docs/THEME_SCHEMA.md)
- [Implementation roadmap / Codex guide](docs/IMPLEMENTATION_PLAN.md)
- [Technical references / required reading for Codex](docs/REFERENCES.md)

`docs/REFERENCES.md` maps each implementation phase to the relevant official Espressif, LVGL, Konva, Next.js, Web Serial and other upstream documentation. Prefer current primary documentation over old examples or remembered APIs.

## First MVP

The first useful version should **not** start with OTA. Start with the visual editor using simulated vehicle data:

- choose 320×240 or 480×320
- add RPM / speed / TPS / temperature widgets
- add text
- add image
- drag and resize
- edit properties
- layers
- undo/redo
- export/import theme JSON
- live preview with fake RPM/speed values

After the theme schema is stable, implement the ESP32 theme loader, then online deployment and firmware OTA.

This sequence is intentional: the theme schema is the contract between the web editor and the ESP32 firmware.