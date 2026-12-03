# Illusionary Dynamics Op-1 Rev1

**First public revision — source distribution candidate.** An ESP32-S3-based protogen display controller derived from the working legacy display firmware. This is not the V3.0 system and is not an ESP32-P4 port.

## What it does

- Drives two daisy-chained 64 × 32 HUB75 RGB matrix panels, with one side mirrored in software.
- Eight factory expressions, blinking, breathing, morphing, color presets, rainbow mode, brightness, startup animation, ERR effect and a small dinosaur game.
- Local Wi-Fi access point and self-contained browser remote; no cloud service required.
- SSD1306 interior display (128 × 32, I2C) and two addressable RGB ear strips.
- Capacitive boop sensing, adjustable threshold/hold/linger/hysteresis, saved settings and live remote feedback.

No extension UART, microphone, fan controller, SD support or custom-file loader is included. Cooling must be provided independently. Factory masks can be edited in source; the browser preview has its own corresponding masks.

## Start here

1. Extract the entire archive. Open this folder in PlatformIO (VS Code) or use the PlatformIO CLI. The reference profile uses ESP32-S3, Arduino, 16 MB flash, native USB CDC, and disabled PSRAM. Choose a board/flash configuration appropriate for your hardware. This profile is not a universal ESP32 build.
2. Open `src/Op-1_Rev1.ino`. Read its top-of-file guide and edit **BUILDER CONFIGURATION**. Replace every required `UNASSIGNED_PIN` with the actual GPIO number from your board's documentation. All required GPIOs must be distinct; the default E pin is unused for the reference 1/16 scan panels. The guard catches missing and duplicate assignments but cannot detect board-specific pin restrictions.
3. Set your own Wi-Fi SSID and password (8–63 characters). Do not publish a copy containing your actual credentials. Make sure GPIOs do not conflict with flash/PSRAM, USB, boot strapping, or other onboard circuits. Do not treat connector numbers as GPIO numbers.
4. Wire according to your own board and panel documentation. HUB75 GND goes to ground. The function and BOOT inputs are active-low switches to **actual GND**, not a GPIO driven low. Check the touch-capable input, OLED address (default `0x3C`), I2C pull-ups and ear-strip count. The reference sketch expects these peripherals; builders omitting them must adapt the code.
5. Provide an appropriately rated regulated supply for the panels, with a common signal ground and suitable logic-level interface. Power high-current LEDs and motors separately from MCU GPIOs. Test power, cooling, and wiring before wearing the device.
6. `pio run` to build, `pio run -t upload` to upload, and `pio device monitor -b 115200` for logs. The unconfigured source intentionally fails the configuration checks. For Arduino IDE, copy both files from `src/` into a sketch folder named `Op-1_Rev1`; use the equivalent ESP32-S3 Arduino core and libraries. Enable USB CDC on boot and disable PSRAM for the reference configuration.
7. Join the device Wi-Fi AP and open its IP shown in the serial log (HTTP port 80). The remote uses WebSocket port 81. This is a local trusted network interface, not an internet-facing service; anyone with access to the AP can control the device.
8. Adjust physical boop settings in the browser: compare released and touched sensor readings, choose a threshold between them, and test hold/release behavior. The defaults are illustrative and may need calibration.

## Customize the code

- `PANEL_W`, `PANEL_H`, `PANEL_CHAIN`: reference geometry. The factory masks and drawing coordinates assume 64 × 32 and two panels; changing these constants alone does not support different panels.
- `EAR_COUNT`: RGB LEDs on each ear; adjust to match the strips.
- `BREATH_AMP`, `BREATH_SPEED`, `MORPH_SPEED`, `BLINK_INTERVAL`, `BLINK_JITTER`, `BLINK_SPEED`: animation tuning. Factory masks `BM_*` are row-major 0/1 arrays. `addBuiltIn()` registers the face and bounding boxes; update browser masks and command mappings for added faces.
- `ControlSettings.h`: validated boop settings and non-blocking detection state machine.
- `REMOTE_HTML`: embedded HTML, CSS and JavaScript. No separate web server files are required.
- Button behavior: double click starts the dinosaur game (click to jump); triple click shows the ERR effect. The web remote also supports manual blink and boop.

### Adding your own fan

Search the sketch for `FAN EXTENSION POINT`. The builder configuration, `setup()`, `loop()` and command dispatch have comments indicating where to add a model-specific implementation. No GPIO, driver, PWM duty calculation, saved fan setting, WebSocket command or active fan UI is supplied. Verify fan voltage/current, driver circuitry, PWM interface and polarity against the fan manufacturer's documentation. Maintain independent or fail-safe ventilation; a firmware setting is not evidence that the fan is cooling effectively. Do not wear the head until ventilation has been verified.

## Dependencies

PlatformIO downloads pinned upstream library versions from `platformio.ini`. `DEPENDENCIES.json` records their upstream repositories and releases. ESP32 platform reference version: `espressif32@6.10.0`. Third-party license texts are included under `third_party_licenses/`; dependencies are not bundled or relicensed. If distributing compiled firmware, review all upstream licensing obligations, especially LGPL libraries and applicable relinking/source requirements. No compiled binary is included here.

## License and mandatory attribution

Copyright (c) 2026 Illusionary Dynamics. The proposed release uses the **Illusionary Dynamics Op-1 Attribution License (Rev1)**, a permissive MIT-style license with an additional explicit attribution condition. It is not the standard MIT License and is not represented as OSI-approved. See `LICENSE` for the controlling terms. Public projects and distributed products must give visible credit, whether commercial or noncommercial:

> Powered by Illusionary Dynamics Op-1 Rev1

Keep the copyright and license notices. Private use requires retaining the notices. Commercial use is permitted; we kindly request that you contact us beforehand as a courtesy, not as a licensing restriction.

**Contact:** fallingmaplesj@gmail.com

## Release validation and limitations

This is a source release candidate, not a tested production binary. Host tests and static checks are recorded in `VALIDATION.md`. An ESP32-S3 build with a valid builder pin map and bench tests are required before publishing as a verified release. Confirm ownership/permission for all inherited graphics and any third-party contributions before distribution. The original legacy archive is unchanged.
