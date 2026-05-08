# Tea Dispenser — Firmware Releases

This repo hosts compiled firmware binaries for the Tea Dispenser
(VIEWE UEDX80480043E-WB-B / ESP32-S3-WROOM-1-N16R8). It exists as a
public distribution channel so devices can pull updates over the air
without auth tokens.

**Source code is not published here.**

## OTA endpoints

The device's `Setting → WIFI → Check for Updates` flow fetches:

- `https://github.com/GEESales/tea-dispenser-firmware-releases/releases/latest/download/firmware.version`
  — plain text, first line is the latest version string (e.g. `0.1.1`).
- `https://github.com/GEESales/tea-dispenser-firmware-releases/releases/latest/download/firmware.bin`
  — the compiled binary, served with `Content-Length`.

## Release cadence

Each tag is one release. Tag naming is `vX.Y.Z`, attached assets are
exactly `firmware.bin` and `firmware.version`. No source, no maps, no
debug symbols — those stay private.
