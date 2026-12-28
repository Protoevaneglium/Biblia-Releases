# Biblia 0.9.0 Beta · Build 108

December 27, 2026 · Official GitHub beta and live Google Play closed-test update

## Chapter navigation and audio controls

The audio panel remains open when changing chapters. The private Build 107 regression occurred because the reopened panel did not select the new chapter in the playback service when playback was idle. Build 108 separates panel visibility from source selection, binds the selected chapter, and preserves the existing playback/paused behavior. Closing the panel remains an explicit action. All Build 106 improvements are retained.

## Final regression and compatibility pass

- 103 compiled navigation, playback and audio-control assertions with simulated Android UI and player I/O.
- 99,175 host assertions covering the complete narration timeline (1,189 chapters and 31,086 timing cues), repeated playback scheduler transitions, speed boundaries, corrupt offline cache recovery and Scripture phrase searches. The Java host run passed with a 128 MiB heap limit; this is not the Android app's measured RAM use.
- Re-ran 17 lifecycle and binding checks, 28 study guide and historical-resource checks, 24 Google search policy checks, all 56 palette and preview checks, and 612 Christmas feedback assertions.
- SQLite integrity checks passed for all five bundled databases. Validated all 1,189 narration pack ranges, 63 gzip assets, 60 map images, 25 map sheets, five historical photo pairs, and UTF-8 interface/catalog files.
- Bundletool generated packages for seven profiles across Android API 23–36, ARM and x86, including different densities and locales. Google Play reported no newly unsupported devices and a 45.1 MB estimated first download. No ABI or permission changes.
- Compared all 672 decoded code classes and all 245 bundle entries with Build 106 and private Build 107. Only the reader's navigation/audio-panel logic and version code changed. All 229 assets and data formats are unchanged.

These checks are not physical Android execution or guarantees of compatibility on every device. Device temperature, battery usage, RAM, live network behavior, accessibility behavior and a populated official-device update have not independently been measured for Build 108. The closed beta exists to gather real-world evidence before open release.

## Distribution

- [Official Build 108 APK](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build108/Biblia-0.9.0-beta-build108.apk)
- [SHA-256 checksum](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build108/Biblia-0.9.0-beta-build108.apk.sha256)
- APK size: 45,181,070 bytes. SHA-256: `5c90e446b5b8e01c1d232139317772ccbf064987e012604d5ecab2be8e8902af`.
- The official APK is Google Play-signed, with the same app-signing certificate and application ID as Build 106. The APK DEX and all 229 assets match the verified signed app bundle. The GitHub asset digest matches the local verified APK.
- Build 108 was approved and released to selected Google Play Closed testing – Alpha testers on December 27 at 10:08 PM MST. Existing Google Play installations should update through the store when offered. Open testing is not yet public.

Update without uninstalling or clearing app storage. If Android rejects the update, keep the existing installation and its data. Previous releases remain available as historical records.

Biblia is free, ad-free, offline-first proprietary freeware © 2026 Travis Stange. Third-party resources retain their licenses.