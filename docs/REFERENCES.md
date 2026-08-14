# Technical References for Codex

This file is the external reading list for GUI MAN.

**Codex rule:** before implementing a subsystem, read the relevant primary documentation below. Do not guess APIs from memory, and do not copy an example architecture blindly. The project contract in this repository (`ARCHITECTURE.md`, `FLOWS.md`, `THEME_SCHEMA.md`) remains the source of truth for product behavior.

## Reading priority

- **P0 — must read before implementation**: directly affects the architecture or device contract.
- **P1 — implementation reference**: use while building a feature.
- **P2 — inspiration only**: study UX/architecture ideas; do not add as a dependency without a clear reason.

---

# 1. ESP32-S3 / ESP-IDF OTA

## P0 — ESP-IDF OTA API

Official documentation:

- https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/ota.html

Why it matters:

- OTA partition selection
- `otadata`
- active/inactive application slots
- image validation
- rollback behavior
- marking an application valid after first boot

Project rule derived from this area:

> Never overwrite the only known-good application image during a normal OTA update.

Read before implementing Phase 9.

## P0 — ESP HTTPS OTA

Official documentation:

- https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/esp_https_ota.html

Why it matters:

- ESP32 downloads firmware over HTTPS
- certificate verification
- OTA streaming
- image verification
- resume/partial download capabilities when applicable

GUI MAN should use a **device-pull model**: backend provides desired firmware state and a protected download path; ESP32 downloads the binary itself.

## P0 — ESP-IDF Partition Tables

Official documentation:

- https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/partition-tables.html

Why it matters:

GUI MAN requires storage for two different categories:

1. executable firmware OTA slots
2. mutable theme/assets storage

Do not finalize a partition CSV until actual flash size and firmware size are known.

Likely logical regions:

```text
bootloader
partition table
nvs
otadata
ota_0
ota_1
theme/assets data
```

The exact sizes are hardware-profile-specific.

## P1 — Secure Boot v2

Official documentation:

- https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/security/secure-boot-v2.html

Why it matters:

A production device should not accept arbitrary modified firmware merely because a URL or OTA record points to it.

Study:

- signed application images
- key management
- interaction with OTA
- signed data partitions if later used for protected compiled theme packages

Do **not** enable irreversible production eFuse settings casually during early development.

## P1 — Flash Encryption

Official documentation:

- https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/security/flash-encryption.html

Why it matters:

- protection of flash contents on production devices
- interaction with Secure Boot
- implications for field recovery and serial flashing

Security must be designed together with the USB recovery flow. Do not independently enable security options that make the planned recovery workflow impossible.

---

# 2. LVGL runtime UI, fonts, images and storage

## P0 — LVGL main documentation

Official documentation:

- https://docs.lvgl.io/master/

GUI MAN's device renderer is expected to create LVGL objects from declarative theme data.

Important principle:

```text
Theme JSON -> validated model -> LVGL objects
```

Do not serialize or transmit raw LVGL pointers/structures.

## P0 — Runtime binary fonts

Official documentation:

- https://docs.lvgl.io/master/main-modules/fonts/binfont_loader.html

Why it matters:

Custom user fonts should normally be compiled server-side into a device-friendly format, then loaded at runtime by the ESP32 UI engine.

Expected pipeline:

```text
TTF / OTF / WOFF
        |
        v
validate + subset glyphs
        |
        v
LVGL binary font
        |
        v
Theme asset package
```

Do not assume the ESP32 should receive and render every original desktop font file directly.

## P0 — LVGL font converter

Official repository:

- https://github.com/lvgl/lv_font_conv

Why it matters:

- subset only required Unicode ranges/characters
- generate LVGL-compatible fonts
- choose bitmap depth/compression appropriately
- produce binary fonts for runtime loading

GUI MAN should retain the original uploaded font for web editing, but deploy a compiled/subset font asset to the device.

For dynamic values such as RPM, speed and voltage, the compiler must automatically include required glyphs such as digits, decimal point, percent symbol, degree symbol and unit characters.

## P1 — LVGL font overview

Official documentation:

- https://docs.lvgl.io/master/main-modules/fonts/overview.html

Study before deciding whether the project needs binfont, Tiny TTF, FreeType, or another runtime font path.

Initial project preference: **server-compiled binary fonts**, because memory use and device behavior are easier to control.

## P0 — LVGL images

Official documentation:

- https://docs.lvgl.io/master/widgets/image.html

Why it matters:

User-uploaded images/backgrounds must be converted into a format the selected LVGL build can load efficiently.

The source image in the web editor and the compiled device image are different artifacts.

```text
SourceAsset
  original PNG/JPEG/WebP

CompiledAsset
  target-resolution / target-format device file
```

## P0 — LVGL file system abstraction

Official documentation:

- https://docs.lvgl.io/master/main-modules/fs.html
- https://docs.lvgl.io/master/libs/fs_support/fs.html

Why it matters:

Runtime fonts/images need a predictable file-access layer.

Theme asset references should resolve through an abstraction, for example:

```text
A:/themes/<revision>/fonts/rpm.bin
A:/themes/<revision>/images/logo.bin
```

The exact storage implementation can change without changing the theme schema.

## P1 — littlefs support

Official LVGL documentation:

- https://docs.lvgl.io/master/libs/fs_support/lfs.html

Upstream project:

- https://github.com/littlefs-project/littlefs

Use as reference for a resilient embedded filesystem. Do not choose LittleFS automatically until flash layout, asset update strategy and atomic theme switching are designed.

---

# 3. Web visual editor

## P0 — Konva

Official documentation:

- https://konvajs.org/docs/

Repository:

- https://github.com/konvajs/konva

GUI MAN currently prefers **Konva + react-konva** for the editor canvas.

Study these concepts:

- Stage
- Layer
- Text
- Image
- Shape
- drag/drop
- Transformer
- event model
- scaling
- coordinate conversion

### Important project rule

Do **not** persist `stage.toJSON()` as GUI MAN's device/theme contract.

Konva is an editor implementation detail. Persist our own `ThemeProject` schema.

## P0 — React Konva drag and drop

Official example:

- https://konvajs.org/docs/react/Drag_And_Drop.html

Important idea:

Persist normalized object position into editor state on meaningful events. Do not treat the mutable Konva node as the source of truth.

## P0 — React Konva Transformer

Official example:

- https://konvajs.org/docs/react/Transformer.html

Critical detail for implementation:

Konva transforms often modify node scale. GUI MAN's serialized object model should normalize transformations back into explicit values such as:

```text
x
y
width
height
rotation
```

Do not accidentally save transient `scaleX/scaleY` values and then create inconsistent device dimensions.

## P1 — Resize limits and snapping

Official examples:

- https://konvajs.org/docs/select_and_transform/Resize_Limits.html
- https://konvajs.org/docs/select_and_transform/Resize_Snaps.html

Useful for:

- keeping elements within screen bounds
- minimum widget sizes
- snap-to-edge
- snap-to-center
- alignment guides

## P1 — Image resize example

- https://konvajs.org/docs/sandbox/Image_Resize.html

Useful when implementing image objects, crop/fit controls, and handles.

---

# 4. Alternative editor projects — inspiration only

These are **P2 references**, not selected dependencies.

## Moveable

- https://github.com/daybrush/moveable
- https://daybrush.com/moveable/

Study:

- resize handles
- snapping
- rotation
- multi-selection
- guidelines

Possible alternative if Konva becomes unnecessarily difficult for DOM-based editing.

## Puck

- https://github.com/puckeditor/puck
- https://puckeditor.com/

Study:

- component registry
- controlled component palette
- property editing
- user-created layouts from developer-approved components

This product concept maps well to GUI MAN: users can arrange only widget types supported by the firmware.

Do not use Puck's page model as the device schema.

## Craft.js

- https://github.com/prevwong/craft.js

Study:

- editor state
- component tree
- selection
- drag/drop architecture

Useful for architecture ideas only.

## EEZ Studio

- https://github.com/eez-open/studio

Study because it is much closer to embedded GUI design than normal website builders.

Focus on:

- screens
- widget properties
- object hierarchy
- asset handling
- LVGL-oriented workflow

Do not attempt to clone EEZ Studio wholesale. GUI MAN should remain much simpler for end users.

---

# 5. Web application stack

## P0 — Next.js

Official documentation:

- https://nextjs.org/docs
- https://nextjs.org/docs/app/getting-started/route-handlers

Use for:

- editor application
- device pages
- theme pages
- API/route handlers when suitable

Do not mix database, object-storage and ESP device protocol logic into React components.

## P0 — React

Official documentation:

- https://react.dev/

Keep canvas rendering components separate from serialized editor state and domain models.

## P0 — Zustand

Official documentation:

- https://zustand.docs.pmnd.rs/

Repository:

- https://github.com/pmndrs/zustand

Suggested uses:

- current project state
- selection
- tool state
- preview vehicle data
- undo/redo command/history state

Do not push every mousemove to the backend.

## P0 — Zod

Official documentation:

- https://zod.dev/

Repository:

- https://github.com/colinhacks/zod

Use runtime validation at trust boundaries:

- imported theme JSON
- API payloads
- server compiler input
- manifest parsing

TypeScript types alone do not validate external data.

## P1 — JSON Schema

Official site:

- https://json-schema.org/

Potential use:

- publish a language-independent schema for the theme format
- validate fixtures
- make the contract easier to consume outside TypeScript

The repository may use Zod internally and generate/maintain JSON Schema only if it provides real value. Avoid two independently-maintained schemas.

---

# 6. USB browser recovery

## P0 — esptool-js

Official Espressif repository:

- https://github.com/espressif/esptool-js

This is the primary reference for a future browser-based ESP32 recovery/flashing page.

Study:

- Web Serial transport
- chip connection
- erase/flash flow
- ESP32-S3 support
- binary segments and addresses

Do not implement USB recovery by inventing a custom ROM flashing protocol.

## P0 — Web Serial API

MDN documentation:

- https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API

Important:

- browser support is not universal
- requires user permission/interaction
- use only in a dedicated recovery workflow

The normal product update path remains HTTPS OTA.

## P2 — ESP Web Tools

Repository:

- https://github.com/esphome/esp-web-tools

Use as UX/implementation inspiration for web-based ESP flashing and manifests.

Do not make it a dependency until requirements are compared with direct `esptool-js` usage.

---

# 7. Theme assets and server processing

## P1 — Sharp

Official documentation:

- https://sharp.pixelplumbing.com/

Repository:

- https://github.com/lovell/sharp

Candidate server-side image pipeline for:

- metadata inspection
- resize
- crop
- rotate
- output conversion

Remember: browser preview image and device image are separate outputs.

## P1 — fontTools

Official repository:

- https://github.com/fonttools/fonttools

Potentially useful for font inspection/subsetting before or alongside LVGL conversion.

Only add it if the Node-only pipeline cannot satisfy validation/subsetting needs cleanly.

---

# 8. Storage / backend concepts

GUI MAN does not need to commit to a cloud vendor yet.

Conceptual requirements:

- relational DB for users/devices/themes/revisions/deployments
- S3-compatible object store for large immutable binaries
- signed or authenticated download URLs
- SHA-256 for firmware/theme artifacts
- immutable theme revisions once deployed

Do not store large firmware/image/font binaries directly in ordinary relational rows unless there is a specific reason.

The device should receive a small manifest and download immutable versioned artifacts.

---

# 9. Security reading checklist

Before production OTA/device enrollment work, Codex should review:

1. ESP-IDF Secure Boot v2
2. ESP-IDF Flash Encryption
3. ESP HTTPS OTA certificate validation
4. firmware signing/release process
5. per-device authentication design
6. replay/authorization rules for desired state
7. signed/hashed theme assets
8. upload validation for fonts and images
9. storage quotas and decompression-bomb protection
10. recovery implications after production eFuses are configured

Do not enable irreversible hardware security settings in prototype firmware without an explicit production provisioning plan.

---

# 10. Reference architecture principles to preserve

Regardless of library choice, keep these rules:

```text
Web editor model != Konva internal model
Editable source assets != device compiled assets
Theme update != firmware OTA
K-Line packet model != UI data model
Desired deployment != confirmed deployment
Downloaded package != verified package
New version != known-good version
```

The GUI MAN repository's own schema and flows override examples in third-party documentation.

---

# 11. Codex reading map by implementation phase

| Phase | Read first |
|---|---|
| Phase 0 — project setup | Next.js, React, Zustand, Zod |
| Phase 1 — canvas editor | Konva docs, React Drag/Drop, Transformer, resize limits |
| Phase 2 — fonts | LVGL font overview, BinFont Loader, lv_font_conv |
| Phase 3 — images | LVGL Image, LVGL FS, Sharp |
| Phase 4 — compiler | THEME_SCHEMA.md + font/image docs + Zod/JSON Schema |
| Phase 5 — ESP theme loader | LVGL main docs, LVGL FS, BinFont, Image |
| Phase 6/7 — persistence/devices | Next.js route handlers + internal architecture docs |
| Phase 8 — theme deploy | FLOWS.md + theme manifest/hash rules |
| Phase 9 — firmware OTA | ESP-IDF OTA, ESP HTTPS OTA, partition tables, Secure Boot |
| Phase 10 — USB recovery | esptool-js, Web Serial, Secure Boot/Flash Encryption implications |

## Final instruction for coding agents

When a referenced API/version disagrees with older examples found online, prefer the **current official documentation for the exact library/ESP-IDF/LVGL version pinned by this repository**. Once dependencies are pinned, add their versions to the project documentation and avoid silently switching major versions.