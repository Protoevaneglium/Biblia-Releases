# Biblia 0.9.0 Beta · Build 110

December 28, 2026 · Official GitHub beta and live Google Play closed-test update

## Settings layout refinements

- Settings now calculates the available window height independently of the transient keyboard frame when opening from Search; the original 16dp window clearance, wordmark, and Done controls are preserved. Older Android versions retain a display-metrics fallback.
- Internal scroll clipping now respects 8dp horizontal and 12dp vertical padding, preserving rounded borders and access to Quick tour, App license and Privacy Policy.
- All Build 108 improvements remain, including the open audio panel during chapter navigation, working playback controls, Scripture-first search, offline comparison, original-language study, historical resources and all themes.

## Verification

- 6,303 compiled sizing checks and 103 audio/navigation assertions passed with simulated Android inputs.
- Compared all 672 decoded classes against QA 109. Only Settings population changed in QA 110; all assets and resources are unchanged. The signed Build 110 bundle matches the approved QA 110 DEX and all 229 assets.
- Google Play reports no newly unsupported devices (20,764 supported models), a 45.1 MB estimated first download and approximately 106 KB update from Build 108. Only the nonblocking deobfuscation warning remains.
- The exact Google Play-signed APK has the original app-signing certificate and the same application ID, `org.biblia.study.test`. Physical Android performance and a populated official upgrade have not been independently measured.

## Distribution

- [Official Build 110 APK](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build110/Biblia-0.9.0-beta-build110.apk) · [SHA-256 checksum](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build110/Biblia-0.9.0-beta-build110.apk.sha256)
- APK size: 45,181,070 bytes. SHA-256: `8fa01cc822eed5cf5da7d7b79ca2573c51b3859f0679bb66eaa15fb05e94dbf3`.
- Build 110 was approved and released to selected Google Play Closed testing – Alpha testers on December 28 at 12:40 AM MST. Open testing is not yet public.

Update in place without uninstalling or clearing app storage. Use Google Play for Play-installed copies. If an update is rejected, keep the existing app and data.

Biblia remains free, ad-free, offline-first proprietary freeware © 2026 Travis Stange. Third-party resources retain separate licenses.
