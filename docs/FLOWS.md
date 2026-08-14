# System Flows

This file describes the main end-to-end flows between the user, web platform and ESP32-S3.

---

## 1. Device claim / onboarding

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant API as Backend
    participant ESP as ESP32-S3

    U->>W: Sign in
    U->>W: Enter device claim code
    W->>API: Claim device
    API->>API: Verify code + ownership state
    API-->>W: Device linked to account
    ESP->>API: Authenticate as device
    API-->>ESP: Desired state + account binding
```

Minimum state after onboarding:

- user owns/controls the device
- backend knows device model and resolution
- backend knows current firmware version
- backend knows supported UI schema version

---

## 2. Create a new dashboard theme

```mermaid
sequenceDiagram
    participant U as User
    participant E as Web Editor
    participant S as Theme Store

    U->>E: New theme
    E->>U: Select 320x240 or 480x320
    U->>E: Add widgets / text / images
    U->>E: Drag, resize, style
    E->>E: Update editor state
    E->>E: Validate theme schema
    U->>E: Save
    E->>S: Save project + revision
    S-->>E: revision_id
```

The editor project is editable source data. It is not yet necessarily the final package used by ESP32.

---

## 3. Add a vehicle-data widget

Example: RPM.

```mermaid
sequenceDiagram
    participant U as User
    participant E as Editor

    U->>E: Drag RPM widget to canvas
    E->>E: Create object type=rpm_gauge
    E->>E: Bind source=rpm
    U->>E: Resize / move / color / style
    E->>E: Save x,y,w,h + properties
```

Example persisted object:

```json
{
  "id": "rpm-main",
  "type": "rpm_gauge",
  "source": "rpm",
  "x": 18,
  "y": 20,
  "width": 280,
  "height": 200,
  "zIndex": 10,
  "props": {
    "min": 0,
    "max": 12000,
    "warningFrom": 9000,
    "unit": "RPM"
  },
  "style": {
    "primaryColor": "#ff3b30",
    "textColor": "#ffffff"
  }
}
```

---

## 4. Add custom text/font

```mermaid
sequenceDiagram
    participant U as User
    participant E as Editor
    participant API as Backend
    participant FP as Font Pipeline

    U->>E: Add Text
    U->>E: Enter text
    U->>E: Upload font file
    E->>API: Upload TTF/OTF/WOFF
    API->>FP: Validate source font
    FP-->>API: Font accepted
    API-->>E: font_asset_id
    E->>E: Preview font in browser
```

At deployment time, the font pipeline should collect the glyphs actually needed by the theme and generate a compact device font asset.

Important: a source font used in the editor and the compiled font sent to ESP32 are different artifacts.

---

## 5. Add custom image

```mermaid
sequenceDiagram
    participant U as User
    participant E as Editor
    participant API as Backend
    participant IP as Image Pipeline

    U->>E: Upload image
    E->>API: Upload image source
    API->>IP: Validate/decode
    IP-->>API: Source image accepted
    API-->>E: image_asset_id + preview URL
    U->>E: Drag image onto display
    U->>E: Crop / resize / rotate / opacity
```

When building the device package, the backend should use the final rendered size and transform data to produce an optimized device image.

---

## 6. Preview with simulated live data

The editor should provide fake/live-changing values so the user can judge the design before deploying.

```text
RPM: 800 -> 9500 -> 3000
Speed: 0 -> 120 km/h
TPS: 0 -> 100%
ECT: 40 -> 105 C
Battery: 11.5 -> 14.5 V
```

```mermaid
flowchart LR
    SIM[Simulator] --> DATA[Preview VehicleData]
    DATA --> W1[RPM widget]
    DATA --> W2[Speed widget]
    DATA --> W3[TPS widget]
    DATA --> W4[Temperature widget]
```

This should be implemented before connecting the editor to a physical device.

---

## 7. Build / compile a theme

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant API as Backend
    participant TC as Theme Compiler
    participant OBJ as Object Storage

    U->>W: Apply to device
    W->>API: Build theme revision
    API->>TC: Project + target device info
    TC->>TC: Validate schema/resolution
    TC->>TC: Optimize images
    TC->>TC: Build font subsets
    TC->>TC: Generate layout + manifest
    TC->>TC: Hash assets/package
    TC->>OBJ: Upload compiled package
    OBJ-->>API: package URL/id
    API-->>W: build successful
```

Build failures must return a useful error, for example:

- unsupported widget type
- image exceeds constraints
- invalid font
- missing glyph
- theme exceeds flash budget
- wrong resolution
- UI schema incompatible

---

## 8. Deploy a theme to ESP32

Theme deployment does **not** update firmware.

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant API as Device API
    participant ESP as ESP32-S3
    participant OBJ as Storage

    U->>W: Apply theme
    W->>API: Set desired theme revision
    API-->>W: Deployment queued

    ESP->>API: Check desired state
    API-->>ESP: New theme package metadata
    ESP->>OBJ: HTTPS download theme
    OBJ-->>ESP: package
    ESP->>ESP: Verify hash/schema
    ESP->>ESP: Save new theme to inactive/staging area
    ESP->>ESP: Load/test theme
    ESP->>API: Report success
    ESP->>ESP: Mark theme active
```

Recommended reliability rule: keep the last-known-good theme until the new one is fully validated.

```text
active theme: revision 12
staging theme: revision 13

revision 13 verified OK -> activate
revision 13 invalid/crash -> stay on revision 12
```

---

## 9. Firmware OTA update

Firmware OTA is separate from theme deployment.

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant API as Device API
    participant ESP as ESP32-S3
    participant OBJ as Firmware Storage

    U->>W: Select firmware update
    W->>API: Assign firmware version
    API-->>W: Update queued

    ESP->>API: Check desired state
    API-->>ESP: Firmware metadata + version + hash
    ESP->>OBJ: HTTPS download firmware
    OBJ-->>ESP: firmware.bin
    ESP->>ESP: Verify image
    ESP->>ESP: Write inactive OTA partition
    ESP->>ESP: Reboot
    ESP->>ESP: Boot + self-test

    alt firmware healthy
        ESP->>ESP: Mark app valid
        ESP->>API: Report update success
    else firmware fails
        ESP->>ESP: Roll back to previous app
        ESP->>API: Report rollback/failure
    end
```

Web UI should clearly display:

```text
Current firmware: 1.3.2
Available:        1.4.0
Status:           Updating / Success / Rolled back / Failed
```

---

## 10. Firmware/theme compatibility check

Before applying a theme:

```mermaid
flowchart TD
    START[Apply theme] --> R{Resolution matches?}
    R -- No --> STOP1[Reject]
    R -- Yes --> S{Theme schema supported?}
    S -- No --> FW[Require firmware update]
    S -- Yes --> M{Package fits device?}
    M -- No --> STOP2[Reject / optimize]
    M -- Yes --> GO[Deploy]
```

Example:

```text
Device:
  firmware = 1.2.0
  ui_schema = 2
  screen = 480x320

Theme:
  requires_ui_schema = 3
  screen = 480x320

Result:
  Do not deploy theme.
  Ask user to update firmware first.
```

---

## 11. USB recovery flow

If normal OTA cannot run, provide a browser-based recovery path later.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant ESP as ESP32-S3 USB

    U->>B: Open Recovery page
    U->>ESP: Connect USB
    B->>ESP: Web Serial / supported flashing path
    B->>ESP: Flash recovery/stable firmware
    ESP->>ESP: Reboot
```

This is a recovery mechanism, not a replacement for OTA.

---

## 12. Editor undo/redo flow

Every user editing command should be represented as state changes suitable for history.

```text
add widget
move widget
resize widget
change color
change font
change property
delete object
reorder layer
```

Do not create a server revision for every mouse movement. Keep local editor history and save/debounce project state periodically.

---

## 13. Offline / interrupted theme download

Expected behavior:

```mermaid
flowchart TD
    DL[Download new theme] --> OK{Complete + hash valid?}
    OK -- No --> OLD[Keep current theme]
    OK -- Yes --> LOAD{Can load theme?}
    LOAD -- No --> OLD
    LOAD -- Yes --> NEW[Activate new theme]
```

The display must remain usable if Wi-Fi disappears during an update.