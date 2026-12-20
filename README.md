# Meehl Solutions Powder Trickler — Firmware Releases

Public firmware binaries for the **Meehl Solutions Powder Trickler** (ESP32-S3).

Two release channels; the Squarespace updater page has a Stable / Beta switch that reads one or the other:

| Channel | Folder    | Who it is for                                   | Versions          |
|---------|-----------|-------------------------------------------------|-------------------|
| Stable  | `stable/` | Every customer                                  | 1.x, 2.x          |
| Beta    | `beta/`   | Test units; features may be unfinished/untested | 0.0.x-beta        |

## Layout

```
stable/
  manifest.json      Stable release index (read by the Stable updater page)
  ota.json           Newest stable release (device "Check online" for stable units)
  releases/FWxyz.bin         Merged flash image (bootloader+partitions+app), flash at 0x0
  releases/FWxyzapp.bin      App-only image (offset 0x10000) for on-device OTA pull
beta/
  manifest.json      Beta release index (read by the Beta updater page)
  ota.json           Newest beta release
  releases/...
manifest.json        Legacy combined index (stable then beta) for the old single updater page
ota.json             Legacy device OTA manifest = copy of beta/ota.json. Units already in the
                     field (0.0.6 to 0.0.8-beta) read this path, and they are all beta units.
```

Binaries are named `FW<version-digits>.bin` (2.0.0 -> FW200.bin, 0.0.8-beta -> FW008.bin).

## Served URLs

```
https://raw.githubusercontent.com/HappyMeehl/trickler-firmware-releases/main/stable/manifest.json
https://raw.githubusercontent.com/HappyMeehl/trickler-firmware-releases/main/beta/manifest.json
https://cdn.jsdelivr.net/gh/HappyMeehl/trickler-firmware-releases@main/stable/releases/FW200.bin
https://cdn.jsdelivr.net/gh/HappyMeehl/trickler-firmware-releases@main/beta/releases/FW008.bin
```

Manifests are fetched from raw.githubusercontent.com (no cache lag); binaries go through
jsDelivr (CORS-friendly CDN, caches up to 12 h on `@main`, but a new file name is fetched fresh).

## Publishing a new firmware

From the firmware source repo:

```powershell
./tools/publish-firmware.ps1 -Version 2.0.1 -Notes "..."              # -> stable/
./tools/publish-firmware.ps1 -Version 0.0.11-beta -Notes "..."        # -> beta/ (auto: 0.0.x or -beta)
./tools/publish-firmware.ps1 -Version 2.1.0-beta -Channel stable ...  # force a channel
```

The script copies the merged and app-only images into `<channel>/releases/`, prepends the
release to `<channel>/manifest.json`, writes `<channel>/ota.json`, regenerates the legacy root
`manifest.json` and `ota.json`, then commits and pushes.

## manifest.json schema (per channel)

```json
{
  "name": "Meehl Solutions Powder Trickler",
  "channel": "stable",
  "channelLabel": "Stable",
  "chipFamily": "ESP32-S3",
  "offset": 0,
  "releases": [
    {
      "version": "2.0.0",
      "channel": "stable",
      "file": "stable/releases/FW200.bin",
      "notes": "...",
      "published": "2026-08-28",
      "appFile": "stable/releases/FW200app.bin"
    }
  ]
}
```

Newest release at the top. `file` and `appFile` are relative to the repo root.
`appFile` is optional (older stable builds were published without one, so they cannot
be pulled by on-device OTA, only flashed over USB).
