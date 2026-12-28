# Biblia 0.9.0 Beta — Build 111: notification audio hotfix

Build 111 is a focused patch to the official Build 110 beta, preserving its features, appearance and offline resources.

## Fixed

- Temporary Android audio-focus interruptions could permanently pause narration. The player now retains its playback position and resumes when Android restores audio focus, rather than requiring the listener to press Play again.
- Recorded narration can lower its volume during short audio interruptions and restore normal volume afterward. System notifications remain audible.
- Intentional Pause or Stop, permanent focus loss, headset disconnection, phone calls and chapter changes cancel inappropriate automatic resumption.
- Existing chapter navigation, audio controls, background playback, settings, search and Study functionality are preserved.

## Verification and installation

- 334 host checks passed (231 audio-focus/lifecycle and 103 audio-navigation checks). These simulate Android callbacks; they are not a substitute for testing every device and notification behavior.
- The release bundle uses the original upload certificate; the universal APK is signed by Google Play using the existing Biblia app-signing certificate. The APK's DEX and all 229 assets match the approved bundle.
- Android 6.0 and later (API 23+); target SDK 36. No new permissions or app-owned tracking.
- Update over your existing official Biblia installation. Do not uninstall or clear storage. Use Google Play if you installed through Play; closed testing is not a public Play launch.

APK: `Biblia-0.9.0-beta-build111.apk` (45,201,550 bytes)

SHA-256: `8d89b4622e8576ee38a97df6f16f5c65ca96698e1cae13bc2c630708d934ad46`

[Build 110 patch notes](Biblia-0.9.0-beta-build110-patch-notes.md)
