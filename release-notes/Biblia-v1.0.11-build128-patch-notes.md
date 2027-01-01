# Biblia v1.0.11 Stable · Build 128

January 1, 2027 · Android 6.0 and later

## Resume narration after a call

This patch fixes a problem that could leave narration paused after you answered a phone or internet call. Biblia keeps your place and waits for the call to end, even if Android returns audio control a little early. Recorded chapters resume from the paused position. A device voice may repeat the interrupted verse.

- Temporary interruptions can now last up to two hours instead of five minutes while the playback service is running.
- If you tap Pause or Stop, disconnect headphones, or switch chapters, the interrupted chapter won’t restart on its own.
- With **Mix with other apps** on, narration can continue alongside other media when Android allows it. If another app takes over audio permanently, tap Play to resume.

## Updating

Use [Google Play](https://play.google.com/store/apps/details?id=org.biblia.study.test) if you’re enrolled in the closed test, or get the [Google-signed universal APK](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v1.0.11/Biblia-1.0.11-build128.apk?download=1). Install over your existing official copy. Do not uninstall or clear storage. The private preview is a separate installation.

The app ID and signing certificate are unchanged. This patch adds no permissions and makes no storage or download-format changes. [Build 127’s interlinear and Septuagint tools](Biblia-v1.0.10-build127-patch-notes.md) are unchanged.

## Verification

All 103 automated tests passed on the Play-signed APK: 63 audio tests and 40 other regression tests. Four audio cases that failed on Build 127 now pass. Tests used simulated Android environments, not live phone calls or Facebook playback on every device. Google Play reported no loss of supported devices. All 2,845 bundled assets matched Build 127 byte for byte.

- Package: `org.biblia.study.test`
- APK: `Biblia-1.0.11-build128.apk` (71,282,514 bytes)
- SHA-256: `8f075336abb793c292ac3739c85f3d745f9eb69d1ff41f016ad8132e67332e84`
- [Checksum file](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v1.0.11/Biblia-1.0.11-build128.apk.sha256)
