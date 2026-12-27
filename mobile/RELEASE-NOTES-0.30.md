# Helios SSTV Mobile 0.30 Alpha (Android)

Android 8+ / ARM64. Upgrade from 0.25 through Settings → Software updates. Same Android package and signing certificate as previous GitHub builds; the Play edition and Windows releases are separate.

- Open Receive History while microphone/USB or Internet SDR reception continues; search, filter and swipe through saved pictures. Refresh to see newly saved images.
- Select or long-press a saved image to choose one or multiple pictures, Select visible to select eligible filtered pictures, and confirm Delete. Active RX pictures and unfinished or metadata-less saves are protected while receiving.
- Optional SDR callsign identification (Settings → SDR identification), off by default. When enabled the configured callsign may be displayed by a receiver and retained in its logs. Reconnect after changing the setting.
- Bounded SDR reconnect/fallback, local audio recovery, non-blocking TX safety improvements and optional local technical diagnostics.
- The decoder is unchanged. Existing settings and image storage remain compatible.

Build/regression tests, artifact SHA-256 and APK signature verification passed. Real-device tests of the new History changes and SDR identity, and real radio CAT/PTT tests, remain pending. Experimental CAT PTT: supervise the radio and enable its independent TX timeout.

This is a public Android test prerelease, not an official Google Play release.
Privacy: https://sv5byp.github.io/helios-mobile-privacy.html
