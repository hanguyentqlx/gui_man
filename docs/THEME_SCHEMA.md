# Theme / UI Schema

This document defines the first contract between the web editor and the ESP32 UI engine.

The goal is not to freeze the final format forever. The goal is to ensure the web and firmware teams implement the same concepts from day one.

---

## 1. Principles

1. Theme data is declarative. It never contains executable code.
2. Every theme declares a schema version.
3. Coordinates are expressed in target-screen pixels for the first MVP.
4. Every object has a stable ID.
5. Vehicle widgets bind to normalized data-source names.
6. Assets are referenced by asset ID, not arbitrary URLs.
7. Unknown object types must fail validation safely.
8. Unknown optional properties may be ignored only when the schema version explicitly allows it.

---

## 2. Top-level project example

```json
{
  "schemaVersion": 1,
  "themeId": "racing-red",
  "revision": 1,
  "name": "Racing Red",
  "target": {
    "width": 480,
    "height": 320,
    "orientation": "landscape"
  },
  "background": {
    "type": "color",
    "value": "#080808"
  },
  "objects": [],
  "assets": [],
  "settings": {
    "temperatureUnit": "C",
    "speedUnit": "kmh"
  }
}
```

---

## 3. Common object properties

Every drawable object should share this base structure:

```json
{
  "id": "object-001",
  "type": "text",
  "x": 20,
  "y": 30,
  "width": 120,
  "height": 40,
  "rotation": 0,
  "opacity": 1,
  "visible": true,
  "zIndex": 10
}
```

Constraints for MVP:

```text
x >= 0
y >= 0
width > 0
height > 0
rotation may initially be restricted to 0 if firmware does not support rotation
opacity: 0.0 .. 1.0
```

Objects should normally stay within the target canvas. The editor can allow temporary overflow while dragging, but save/deploy validation should reject unsupported off-screen layouts.

---

## 4. Text object

```json
{
  "id": "title-001",
  "type": "text",
  "x": 20,
  "y": 15,
  "width": 200,
  "height": 40,
  "zIndex": 20,
  "text": "MY BIKE",
  "fontAssetId": "font-orbitron-32",
  "fontSize": 32,
  "color": "#ffffff",
  "align": "center"
}
```

Possible MVP properties:

- text
- fontAssetId
- fontSize
- color
- align: left / center / right

Later:

- letter spacing
- line height
- shadow
- stroke

Do not include advanced typography until ESP32 rendering support exists.

---

## 5. Image object

```json
{
  "id": "logo-001",
  "type": "image",
  "x": 10,
  "y": 10,
  "width": 80,
  "height": 50,
  "zIndex": 5,
  "assetId": "img-logo-abc123",
  "fit": "contain",
  "opacity": 1
}
```

Editor source data may additionally hold crop/transform metadata that is used by the server compiler. The final ESP32 layout should refer to the compiled image asset.

---

## 6. Vehicle-value text widget

Useful for RPM, TPS, battery, temperature etc.

```json
{
  "id": "battery-value",
  "type": "value_text",
  "source": "battery_voltage",
  "x": 360,
  "y": 240,
  "width": 110,
  "height": 50,
  "zIndex": 20,
  "format": {
    "decimals": 1,
    "suffix": " V"
  },
  "fontAssetId": "font-digital-36",
  "fontSize": 36,
  "color": "#ffffff"
}
```

Suggested normalized sources:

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

These names are UI contracts. Firmware may obtain them from K-Line, local sensors or another source internally.

---

## 7. RPM gauge widget

```json
{
  "id": "rpm-gauge-main",
  "type": "rpm_gauge",
  "source": "rpm",
  "x": 20,
  "y": 25,
  "width": 300,
  "height": 230,
  "zIndex": 10,
  "range": {
    "min": 0,
    "max": 12000,
    "warningFrom": 9000
  },
  "styleVariant": "arc",
  "style": {
    "foreground": "#ff3b30",
    "background": "#303030",
    "warning": "#ff0000",
    "text": "#ffffff"
  }
}
```

`styleVariant` is controlled by firmware-supported choices. Do not allow arbitrary renderer code from the web.

Example variants later:

```text
arc
bar
circular
digital
racing
```

---

## 8. Speed widget

```json
{
  "id": "speed-main",
  "type": "speed_value",
  "source": "speed",
  "x": 310,
  "y": 40,
  "width": 150,
  "height": 110,
  "zIndex": 30,
  "fontAssetId": "font-digital-72",
  "fontSize": 72,
  "color": "#ffffff",
  "unit": "kmh",
  "showUnit": true
}
```

---

## 9. Shapes

First MVP can support only simple rectangles and circles.

Rectangle:

```json
{
  "id": "panel-bg",
  "type": "rect",
  "x": 300,
  "y": 200,
  "width": 170,
  "height": 100,
  "zIndex": 1,
  "fill": "#101010",
  "borderColor": "#404040",
  "borderWidth": 1,
  "radius": 8,
  "opacity": 0.9
}
```

Circle:

```json
{
  "id": "status-dot",
  "type": "circle",
  "x": 10,
  "y": 290,
  "width": 16,
  "height": 16,
  "fill": "#00ff66"
}
```

---

## 10. Asset records

Editor/project form:

```json
{
  "id": "img-logo-abc123",
  "kind": "image",
  "sourceName": "logo.png",
  "sourceAssetKey": "user-assets/u1/logo-original",
  "mimeType": "image/png"
}
```

Compiled/device manifest form might become:

```json
{
  "id": "img-logo-abc123",
  "kind": "image",
  "path": "images/img-logo-abc123.bin",
  "size": 10240,
  "sha256": "...",
  "format": "lvgl-bin"
}
```

Fonts use the same concept.

---

## 11. Font assets

Source asset:

```json
{
  "id": "font-custom-001",
  "kind": "font-source",
  "sourceName": "Orbitron.ttf"
}
```

Compiled font variants may be separated by size:

```json
{
  "id": "font-custom-001-48",
  "kind": "font",
  "sourceFontId": "font-custom-001",
  "pixelSize": 48,
  "glyphSet": "0123456789RPM.%Vkm/h°C",
  "path": "fonts/font-custom-001-48.bin",
  "sha256": "..."
}
```

The server should derive the glyph set from all actual theme text plus required dynamic widget characters.

For example, an RPM number widget needs at least digits even if preview currently shows only `8500`.

---

## 12. Manifest

Example compiled theme manifest:

```json
{
  "packageVersion": 1,
  "themeId": "racing-red",
  "revision": 7,
  "schemaVersion": 1,
  "minimumFirmware": "0.1.0",
  "minimumUiSchema": 1,
  "target": {
    "width": 480,
    "height": 320
  },
  "layout": "layout.json",
  "assets": [
    {
      "id": "img-logo-abc123",
      "path": "images/img-logo-abc123.bin",
      "size": 10240,
      "sha256": "..."
    }
  ],
  "totalSize": 123456,
  "packageSha256": "..."
}
```

---

## 13. Validation

The backend should validate at least:

```text
schemaVersion supported
target resolution supported
all IDs unique
all asset references exist
all source names valid
all widget types supported
numbers are finite and within range
objects fit supported coordinate constraints
font/image limits respected
package fits target device storage budget
```

The ESP32 must independently perform a smaller defensive validation before loading the theme.

Never trust a theme just because it came from the web backend.

---

## 14. Editor source vs device package

Keep these concepts separate.

### Editable project

Contains information useful for future editing:

- original image references
- crop state
- editor-only metadata
- human-readable asset names
- object selection/grouping metadata

### Device package

Contains only what ESP32 needs:

- normalized layout
- compiled fonts
- optimized images
- compatibility manifest
- hashes

```mermaid
flowchart LR
  PROJECT[Editable Theme Project] --> COMPILER[Theme Compiler]
  COMPILER --> PACKAGE[ESP32 Theme Package]
```

Do not make the ESP32 parse the entire web editor project format.

---

## 15. Schema evolution

When incompatible capabilities are added:

```text
schemaVersion: 1 -> 2
```

A theme should declare the required schema version and the web should know each device's supported version.

Never silently deploy a newer schema to an older device.