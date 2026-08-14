# System Architecture

## 1. Goal

GUI MAN is the web/control plane for an ESP32-S3 motorcycle display.

The system has two independent delivery channels:

1. **Firmware OTA** — executable firmware update.
2. **Theme deployment** — UI layout/assets update without reflashing firmware.

This separation is mandatory.

---

## 2. High-level architecture

```mermaid
flowchart TB
  USER[User Browser]

  subgraph WEB[Web Platform]
    AUTH[Auth / Account]
    DEV[Device Manager]
    EDIT[Dashboard Editor]
    THEMES[Theme Library]
    OTA[Firmware Releases]
    COMP[Theme Compiler]
    API[Device API]
  end

  DB[(Database)]
  OBJ[(Object Storage)]

  USER --> AUTH
  USER --> DEV
  USER --> EDIT
  USER --> THEMES
  USER --> OTA

  DEV --> DB
  THEMES --> DB
  OTA --> DB
  EDIT --> COMP
  COMP --> OBJ
  OTA --> OBJ
  API --> DB

  ESP[ESP32-S3 Device] <-->|HTTPS| API
  ESP -->|Download theme/assets/fw| OBJ

  ECU[Motorcycle ECU] -->|K-Line + opto isolation| ESP
  ESP --> LCD[LCD 320x240 / 480x320]
```

---

## 3. Web editor architecture

Recommended first implementation:

- Next.js
- React
- Konva / react-konva
- Zustand

```mermaid
flowchart LR
  TOOLBOX[Widget / Element Toolbox] --> CANVAS[Editor Canvas]
  CANVAS --> STORE[Editor Store]
  PROPS[Properties Panel] --> STORE
  LAYERS[Layers Panel] --> STORE
  STORE --> CANVAS
  STORE --> HISTORY[Undo / Redo]
  STORE --> SERIALIZER[Theme Serializer]
  SERIALIZER --> JSON[theme.json]
```

### Editor object classes

Supported object families:

- vehicle data widget
- text
- image
- shape
- icon
- group/container later if needed

The editor must not allow arbitrary HTML/CSS to be sent to the device. The browser editor may use HTML/Canvas internally, but the persisted project must use a controlled schema understood by the ESP32 UI engine.

---

## 4. Device-side architecture

The ESP32 firmware should expose a normalized data model to the UI engine.

```mermaid
flowchart TB
  KL[K-Line IO] --> ECUDEC[ECU Protocol Decoder]
  ECUDEC --> DATA[VehicleData]

  SENS[Local Sensors] --> DATA

  THEMEMGR[Theme Manager] --> UI[LVGL UI Engine]
  DATA --> UI
  UI --> LCD[LCD Driver]

  NET[Wi-Fi / HTTPS] --> THEMEMGR
  NET --> OTA[OTA Manager]
```

Example normalized data:

```cpp
struct VehicleData {
    uint16_t rpm;
    float speed;
    float tps;
    float battery_voltage;
    float engine_temp;
    float intake_temp;
    float o2;
    float outside_temp;
    float outside_humidity;
};
```

The theme binds widgets to field names such as `rpm` or `engine_temp`. It never references K-Line packet offsets.

---

## 5. Theme package architecture

A compiled theme package should contain:

```text
theme-package/
├── manifest.json
├── layout.json
├── fonts/
│   ├── font_001.bin
│   └── font_002.bin
└── images/
    ├── img_001.bin
    └── img_002.bin
```

The exact image/font binary format can evolve, but the manifest must identify:

- theme version
- schema version
- target resolution
- minimum firmware/UI-engine version
- assets
- hashes/checksums
- total package size

---

## 6. Asset pipeline

### Images

Do not blindly ship uploaded source images to the ESP32.

```mermaid
flowchart LR
  UP[User Upload PNG/JPEG/WebP] --> CHECK[Validate]
  CHECK --> CROP[Crop / Transform]
  CROP --> RESIZE[Resize to device need]
  RESIZE --> CONVERT[Convert/Optimize]
  CONVERT --> ASSET[Device Asset]
```

Rules:

- enforce maximum upload size
- decode server-side before trusting dimensions
- resize to the actual rendered size where possible
- avoid keeping a 4000x3000 source image in device flash when displayed at 100x80
- generate deterministic asset IDs/hashes

### Fonts

```mermaid
flowchart LR
  FONT[TTF / OTF / WOFF] --> VALID[Validate Font]
  VALID --> GLYPHS[Collect Used Glyphs]
  GLYPHS --> SUBSET[Subset / Rasterize]
  SUBSET --> BIN[Device Font Asset]
```

The web project may keep the source font for editing, but the device package should contain a reduced embedded-compatible asset.

---

## 7. Storage model

Suggested logical entities:

```text
User
Device
DeviceModel
FirmwareRelease
Theme
ThemeRevision
ThemeAsset
Deployment
```

Important relationships:

```mermaid
flowchart LR
  U[User] --> D[Device]
  U --> T[Theme]
  T --> R[ThemeRevision]
  R --> A[ThemeAsset]
  D --> DEP[Deployment]
  R --> DEP
  FW[FirmwareRelease] --> DEP
```

A `Deployment` record is useful for knowing what was requested for which device and whether the device successfully applied it.

---

## 8. Device identity

Each device should have at least:

```text
device_id
hardware_model
screen_width
screen_height
firmware_version
ui_schema_version
serial/claim_code or provisioning identity
```

Avoid relying only on MAC address as an account-facing identifier.

---

## 9. Compatibility rules

Before a theme is deployed:

```text
Theme target resolution == device resolution
Theme schema <= supported UI schema
Theme required UI engine <= device UI engine
Theme package size <= available theme storage
```

If incompatible, the web must stop deployment and explain why.

---

## 10. Security principles

- HTTPS only for cloud/device communication.
- Firmware manifests and theme manifests must contain hashes.
- Firmware should eventually be signed and verified.
- A device may only fetch deployments assigned to itself.
- Asset uploads must be treated as untrusted input.
- Theme JSON must be schema-validated on both web/server and ESP32.
- Never let a theme control arbitrary memory addresses, filenames, network URLs or executable code on ESP32.

---

## 11. Design decision: pull, not blind push

The cloud should normally tell a device that a new deployment exists; the ESP32 then downloads it over HTTPS.

```mermaid
sequenceDiagram
  participant ESP as ESP32
  participant API as Device API
  participant OBJ as Object Storage

  ESP->>API: Check desired state
  API-->>ESP: theme revision / firmware version
  ESP->>OBJ: HTTPS download
  OBJ-->>ESP: package
  ESP->>ESP: verify + apply
  ESP->>API: report success/failure
```

This is easier to make reliable than attempting to directly stream arbitrary binary data from the browser to a remote motorcycle display.