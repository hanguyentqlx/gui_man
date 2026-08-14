# Implementation Plan / Codex Guide

This plan is intentionally ordered to stabilize the **theme contract** before building OTA/device management.

## Phase 0 — Repository foundation

Create a web app and basic project structure.

Suggested layout:

```text
apps/
  web/
packages/
  theme-schema/
  ui-components/
  editor-core/
services/
  theme-compiler/
docs/
```

Recommended stack:

- Next.js
- React
- TypeScript
- react-konva / Konva
- Zustand
- Zod or JSON Schema validation

Acceptance criteria:

- app runs locally
- 320x240 and 480x320 canvases can be selected
- shared theme schema package exists

---

## Phase 1 — Visual editor MVP

Implement the editor before OTA.

### Required features

- canvas with exact device aspect/resolution
- toolbar / object library
- add object
- select object
- drag
- resize
- delete
- duplicate
- layer order
- property panel
- undo/redo
- import/export JSON
- simulated vehicle data

### First object types

- text
- image
- rectangle
- RPM gauge
- speed value
- generic value text

Generic value text must support sources such as:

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

### Editor state example

```ts
interface EditorState {
  project: ThemeProject;
  selectedIds: string[];
  history: HistoryState;
  previewData: VehiclePreviewData;
}
```

### Important rule

Mouse movement can update local state frequently, but do not persist every drag event to the server.

---

## Phase 2 — Text and custom font pipeline

### Browser/editor

- add text object
- choose built-in font
- upload custom TTF/OTF/WOFF
- preview uploaded font
- font size
- alignment
- color

### Server/compiler

- validate font file
- keep original source font for future editing
- collect required characters from theme
- add required dynamic glyphs for bound widgets
- subset/convert font to embedded-friendly format
- output compiled font asset

Acceptance criteria:

- custom font appears correctly in browser
- exported device package references compiled font asset by ID
- unused Unicode ranges are not automatically shipped to ESP32

---

## Phase 3 — Image asset pipeline

### Browser/editor

- upload PNG/JPEG/WebP
- add image to canvas
- drag/resize
- opacity
- fit contain/cover
- optional crop
- background image support

### Server/compiler

- validate image
- inspect dimensions safely
- resize based on final device usage
- convert to device-supported format
- calculate SHA-256

Acceptance criteria:

- very large input image is transformed into a sensible device-sized asset
- layout references asset IDs, not arbitrary URLs

---

## Phase 4 — Theme compiler

Build a deterministic theme package from an editable project.

Input:

```text
ThemeProject
TargetDeviceProfile
SourceAssets
```

Output:

```text
manifest.json
layout.json
fonts/*
images/*
```

Compiler steps:

```mermaid
flowchart TD
  P[Theme Project] --> V[Validate]
  V --> A[Resolve Assets]
  A --> I[Compile Images]
  A --> F[Compile Fonts]
  I --> L[Normalize Layout]
  F --> L
  L --> M[Build Manifest]
  M --> H[Hash Package]
  H --> O[Compiled Theme]
```

Acceptance criteria:

- same project + same inputs generate equivalent output
- unsupported widget causes explicit error
- target resolution mismatch fails
- total package size is reported

---

## Phase 5 — ESP32 theme loader contract

This repo may not contain the final ESP32 firmware, but the contract must be tested against a small device-side implementation.

Device responsibilities:

- load manifest
- validate schema
- validate resolution
- verify assets
- create LVGL objects
- bind data source names to VehicleData
- keep last-known-good theme

Pseudo flow:

```text
boot
 -> load active theme
 -> validate
 -> create UI
 -> bind normalized vehicle data
 -> render
```

Do not make K-Line decoder code understand theme/widget details.

---

## Phase 6 — User/account/theme persistence

Add persistence only after editor behavior is stable.

Entities:

- User
- Theme
- ThemeRevision
- Asset

Features:

- save theme
- duplicate theme
- rename
- revision history
- delete/archive
- My Assets

Later:

- community themes
- public/private themes
- sharing

---

## Phase 7 — Device management

Entities:

- Device
- DeviceModel
- Deployment

Device data:

```text
device_id
owner_user_id
hardware_model
screen_width
screen_height
firmware_version
ui_schema_version
last_seen
active_theme_revision
```

Web page example:

```text
My Display
Device: GUI-83AF21
Screen: 480x320
Firmware: 0.3.1
Theme: Racing Red r12
Last seen: online

[Customize UI]
[Apply Theme]
[Update Firmware]
```

---

## Phase 8 — Theme deployment

Backend desired-state model:

```json
{
  "deviceId": "GUI-83AF21",
  "desiredThemeRevision": 13
}
```

ESP32 polls/checks desired state and downloads the package.

Required states:

```text
queued
downloading
verifying
applying
success
failed
```

Web must show actual device acknowledgement, not declare success merely because a deployment record was created.

---

## Phase 9 — Firmware OTA

Add firmware release management.

Firmware release fields:

```text
version
hardware_model
file
sha256
minimum/current compatibility
release notes
channel: stable/beta/dev
```

ESP32 uses inactive OTA partition, verifies image, reboots, self-tests, then marks firmware valid.

Web deployment states should distinguish:

```text
queued
downloading
rebooting
success
rollback
failed
```

Do not remove the previous stable firmware path until the new firmware is confirmed.

---

## Phase 10 — USB recovery

Later, add a recovery page for supported desktop browsers.

Goals:

- connect ESP32-S3 via USB
- identify compatible target
- flash known stable firmware
- clear/rebuild theme storage if needed

This is a recovery tool, not the main update flow.

---

## Phase 11 — Theme marketplace/community (later)

Only after core deployment is reliable.

Possible features:

- publish theme
- screenshot/preview
- compatible screen sizes
- clone/remix
- ratings/download counts later

Security rule: public themes may contain only declarative theme data and validated assets, never executable JS/C/Lua code.

---

# Suggested first Codex tasks

Work in this order.

## Task 1

Initialize Next.js + TypeScript and create a route `/editor`.

Do not add backend/auth yet.

## Task 2

Implement fixed-resolution canvas selector:

```text
320x240
480x320
```

Scale visually in the browser if necessary while preserving device-pixel coordinates in state.

## Task 3

Implement `ThemeProject` TypeScript types and runtime validation.

Source of truth should live in a shared package, not be duplicated in random components.

## Task 4

Add Konva editor support for:

- select
- drag
- resize
- delete
- z-order

## Task 5

Create first objects:

- TextObject
- RectObject
- ImageObject
- ValueTextWidget
- RpmGaugeWidget

## Task 6

Create right-side properties panel driven by selected object type.

## Task 7

Add fake vehicle-data simulator.

Example controls:

```text
RPM slider
Speed slider
TPS slider
Engine temp slider
Battery slider
```

The same object bindings must later map to real ESP32 VehicleData names.

## Task 8

Add export/import theme JSON and sample themes under `examples/`.

Only after these tasks are stable should work begin on server-side asset compilation and device connectivity.

---

# Coding rules for this project

1. Keep editor state serializable.
2. Do not persist raw Konva object instances in the theme JSON.
3. Do not expose arbitrary HTML/CSS/JS as a theme feature.
4. Every persisted object type needs a corresponding schema definition.
5. Every firmware-rendered object needs a compatibility/version story.
6. Keep browser/editor source assets separate from ESP32 compiled assets.
7. Never tie vehicle widget rendering directly to K-Line packet format.
8. UI changes must not require firmware OTA.
9. Theme deployment must be reversible to a last-known-good theme.
10. Test both 320x240 and 480x320 from the beginning.