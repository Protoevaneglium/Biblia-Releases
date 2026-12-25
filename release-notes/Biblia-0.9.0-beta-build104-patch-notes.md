# Biblia 0.9.0 Beta — Build 104 emergency hotfix
December 25, 2026

Build 104 replaces Build 103. A shared list-feedback renderer was using the outline width (2) as an index into a two-element array. This caused crashes opening some pickers, including Settings themes, Bible and audio selections, Study chapter/verse selections, and prevented Historical Maps from opening.

- Restored the correct zero-based layer index while preserving the stronger two-pixel outlines.
- Reproduced the exact exception with Build 103's compiled renderer. The corrected renderer passed 336 path checks across all 56 themes, including normal, selected, focused and pressed list states.
- All 56 palette definitions and swatches, earlier Scripture search, catalog, Strong’s, tab-memory, wordmark and map improvements remain intact. All 227 app assets are unchanged from Build 103.
- Maintains the official app ID and original signing identity with a higher version code. Update in place without uninstalling or clearing app storage. Host regression checks passed; a populated physical-device upgrade has not yet been verified.

Build 103 was withdrawn from Play review. Build 104 was submitted for Closed testing – Alpha review on December 25, 2026, and is available as the [official GitHub beta](https://github.com/Protoevaneglium/Biblia-Releases/releases/tag/v0.9.0-beta-build104). Build 104 became available to existing Google Play closed testers at 03:32 MST on December 25. The newer [Build 105 audio hotfix](https://github.com/Protoevaneglium/Biblia-Releases/releases/tag/v0.9.0-beta-build105) supersedes this GitHub beta and was submitted for closed-testing review.

[Verified APK](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build104/Biblia-0.9.0-beta-build104.apk) · [SHA-256 checksum](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build104/Biblia-0.9.0-beta-build104.apk.sha256)

APK SHA-256: `ba15aac3e978ee9751a792859abb5860772232c04c7646ca09267e5d0a69e690`.
