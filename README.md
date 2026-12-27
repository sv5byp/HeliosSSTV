# Helios SSTV

Free Windows slow-scan television application by SV5BYP (Rhodes, Greece). Analog SSTV, offline AI Enhance, experimental KG-STV Digital (MSK, 4L-FSK, NORM and CONV/FEC), picture editor, logbook and network services.

## Android — Helios SSTV Mobile

**0.30 Alpha** (Android 8+, ARM64) — public test release.

- [Android release notes](https://github.com/sv5byp/HeliosSSTV/releases/tag/mobile-30)
- [Helios_SSTV_Mobile_0.30-alpha-arm64.apk](https://github.com/sv5byp/HeliosSSTV/releases/download/mobile-30/Helios_SSTV_Mobile_0.30-alpha-arm64.apk)

Mobile updates use an independent [alpha channel](https://github.com/sv5byp/HeliosSSTV/blob/main/updates/mobile-alpha.json). Existing earlier Alpha users can update in Settings → Software updates; the APK is also available for manual installation. Android asks for installation confirmation. The Windows update channels below are separate and unchanged. Mobile application source remains private.

## Current stable release — 3.0.11

[Release notes and all downloads](https://github.com/sv5byp/HeliosSSTV/releases/tag/v3.0.11)

| Installation | Download |
| --- | --- |
| Original Helios SSTV (including Google Drive versions) or new installation | [HeliosSSTV-Setup-3.0.11.exe](https://github.com/sv5byp/HeliosSSTV/releases/download/v3.0.11/HeliosSSTV-Setup-3.0.11.exe) |
| Separate legacy Helios SSTV Beta (e.g. 2.1.06) | [HeliosSSTV-Setup-3.0.11-LegacyBeta.exe](https://github.com/sv5byp/HeliosSSTV/releases/download/v3.0.11/HeliosSSTV-Setup-3.0.11-LegacyBeta.exe) |

Close Helios and back up your personal data first. Use the matching installer: the tested upgrade routes preserve existing folders, image libraries, templates, settings and logbooks. A separate legacy Beta needs its matching installer manually for the first upgrade.

Both GitHub update channels (Stable and Beta) now point to 3.0.11. The installer downloads can be verified against [SHA256SUMS.txt](https://github.com/sv5byp/HeliosSSTV/releases/download/v3.0.11/SHA256SUMS.txt). There is no independent code-signing certificate. Windows build, synthetic KG-STV receive tests, and three upgrade routes passed. Analog reception, installation and the new PSK Reporter equipment metadata were tested by the operator. Real-world KG-STV HF validation remains pending; both Hybrid modes are excluded.

## Licensing

Helios SSTV 3.0.11 is [freeware with private application source](https://github.com/sv5byp/HeliosSSTV/releases/download/v3.0.11/Helios-3.0.11-freeware-license.txt). Earlier GPL releases retain their original terms and rights. The historical repository LICENSE is retained for those releases and does not change the license of the separate 3.0.11 application. Third-party components retain their own licenses. The release includes relevant notices and references the unchanged Qt and MinGW source archives at [the 3.0.2 release](https://github.com/sv5byp/HeliosSSTV/releases/tag/v3.0.2), along with [source and replacement information](https://github.com/sv5byp/HeliosSSTV/releases/download/v3.0.11/Third-Party-Source-and-Replacement.txt).

GitHub's automatic “Source code” archives for v3.0.11 contain this public distribution repository, not the private Helios application source.

73 de SV5BYP
