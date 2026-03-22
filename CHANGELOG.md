# Changelog

All notable changes to the **arduino-nRF5-smartwatches** project are documented in this file.

This project provides Arduino board support for nRF5-based smartwatches including the ID100HR, ID107HR, ID107HR Plus, IDO003, LEMDOIE T28, and MPOW DS-D6.

## [Unreleased]

_No unreleased changes at this time._

---

## 2019-11-22

### Added

- **ID107HR+ vibration motor pin mapping** — Added vibration motor pin definition for the ID107HR Plus variant, enabling haptic feedback functionality. Thanks to [@scientistnobee](https://github.com/scientistnobee) ([#12](https://github.com/erickim20/arduino-nRF5-smartwatches/issues/12))

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2019-01-31

### Added

- **BLE UART example** — New `bleUart` example sketch demonstrating Bluetooth Low Energy serial communication, useful for wireless debugging and data transfer. Thanks to [@scientistnobee](https://github.com/scientistnobee)
- **MPOW DS-D6 smartwatch support** — New board variant with pin mapping for the MPOW DS-D6, contributed by [@fanoush](https://github.com/fanoush)
- **ID107 OLED example** — New example using the u8g2 library for the OLED display with internal libraries for heart rate sensor and accelerometer
- **Release script** — Added `release.sh` for automated release packaging

### Changed

- **Libraries updated to x.x.1** — All bundled libraries (including Si1143) updated to their latest x.x.1 releases
- **Examples moved to libraries folder** — Examples are now organized under the libraries directory, making them visible in the Arduino IDE's Examples menu
- **Release script improved** — Updated `release.sh` to clean up the release folder after packaging

### Fixed

- **Debug code removed** — Removed an early return statement left from debugging that could prevent normal code execution

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2018-07-31

### Added

- **Si1143 heart rate sensor library** — Added [micooke/Si1143](https://github.com/micooke/Si1143) as a submodule for heart rate sensor support
- **HP203B barometric pressure library** — Added [micooke/HP203B](https://github.com/micooke/HP203B) as a submodule for altitude and pressure readings

### Changed

- **Submodules updated** — All library submodules updated to latest versions
- **README updated** — Added references and documentation for T28, Taida Gold Core, and BLE400 boards
- **Soft device download script** — Created a helper script demonstrating how to download and install Nordic soft device hex files

### Removed

- **U8g2_Arduino submodule removed** — Removed the large U8g2_Arduino submodule since this widely-used library is likely already installed by users
- **watch_64x32 binary removed** — Cleaned up pre-compiled binary that is no longer needed

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2018-04-18

### Added

- **Compatible libraries as submodules** — Added recommended libraries as Git submodules for easier dependency management
- **64x32 screen watch example** — New example using u8g2 with SDL for simulated display development on local machines (not the microcontroller)

### Changed

- **README updated** — Expanded documentation with library information

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2017-12-15

### Added

- **LEMDOIE T28 smartwatch support** — New board variant for the LEMDOIE T28 smartwatch
- **Development board variants** — Added Taida Century nRF52 minidev and Waveshare BLE400 HRM variants for development purposes (not included in releases)

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2017-09-12

### Changed

- **Default programmer updated** — Changed default programmer from Black Magic Probe (BMP) to `sandeepmistry:openocd`, which is more widely available
- **Soft device flashing support** — Added the ability to flash Nordic soft devices, requiring `softdevices.txt` and the correct folder structure in `cores/`
- **Capacitive touch pinout updated** — Corrected capacitive touch pin documentation in README
- **Images moved to external hosting** — Moved images to `micooke.github.io` repo and updated all references

### Removed

- **Redundant platform.txt removed** — Removed `platform.txt` settings that were duplicated from the base nRF5 core by [@sandeepmistry](https://github.com/sandeepmistry)

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2017-09-07

### Added

- **ID107HR Plus variant** — New board variant supporting the ID107HR Plus smartwatch with full pin mapping
- **LED_BUILTIN definitions** — Added standard Arduino `LED_BUILTIN` defines mapped to the vibration motor pin

### Changed

- **README expanded** — Added installation instructions, complete pin allocation tables, hardware references, and ID107HR Plus documentation

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## 2017-09-06

### Added

- **Initial release** — First commit with Arduino board support for three nRF5-based smartwatches:
  - **IDO003** — nRF51822-based fitness tracker
  - **ID100HR** — nRF51822-based heart rate smartwatch
  - **ID107HR** — nRF51822-based heart rate smartwatch with OLED display

**Contributor:** [Mark Cooke (@micooke)](https://github.com/micooke)

---

## Daily Changelog Report — 2026-03-22

**Status:** No new commits detected in the past 24 hours.

The most recent commit was on **2019-11-22** by [@micooke](https://github.com/micooke). This repository has been stable with no recent development activity.

### Supported Smartwatch Variants

| Board | Chip | Status |
|-------|------|--------|
| IDO003 | nRF51822 | Supported |
| ID100HR | nRF51822 | Supported |
| ID107HR | nRF51822 | Supported |
| ID107HR Plus | nRF51822 | Supported |
| LEMDOIE T28 | nRF52832 | Supported |
| MPOW DS-D6 | nRF51822 | Supported |
