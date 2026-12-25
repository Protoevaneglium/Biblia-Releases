# Biblia 0.9.0 Beta — Build 103
**Christmas patch · December 25, 2026**

Status: **Known regression; Build 103 withdrawn from review.** [Archived GitHub Beta](https://github.com/Protoevaneglium/Biblia-Releases/releases/tag/v0.9.0-beta-build103). The shared list renderer could crash theme, Bible, audio, and Study selectors and prevent Historical Maps from opening. A Build 104 hotfix has been prepared. If already using Build 103, update in place when available; do not downgrade or clear storage.

## Study without losing your place
- Switching between Bible, Study, Scripture Search, and Web Search retains the current reading position, both comparison panes, and search queries/results during the session.
- Each chapter button now gives its own touch feedback instead of highlighting the entire chapter grid.

## Better Scripture search and word study
- Scripture Search handles exact phrases, related wording, and curated Scripture connections, with the distinctions clearly labeled. It retrieves genuine matches in pages without an arbitrary cap. No AI or generated verses.
- Expanded offline World English Bible (WEB) Strong’s coverage across all 66 books using screened word-to-number links. Unverified words remain clearly identified rather than receiving guessed Strong’s numbers. BSB, KJV and ASV word study remains available.
- Fixed the offline dictionary cache issue that prevented verified WEB links from opening correctly.
- Translation selectors in Study and the catalog reached through Settings or the reader’s audio controls now initiate catalog loading when needed. Manual refresh remains available.

## A more polished Biblia
- Rounded the scrollable Strong’s and comparison translation panels; improved footer spacing and prevented the wordmark from being clipped.
- The Biblia wordmark is standalone, while its return-to-Bible action remains available.
- Added 25 optional gradient themes: 12 vibrant neon combinations, 12 calming combinations, and Christmas Glow. All 56 themes have gradient preview swatches in Settings. Existing theme fills, gradients and text colors, including Sunrise and Neon, are unchanged.

- Audited borders and dividers across all 56 palettes. Strengthened low-contrast outlines in 24 palettes and increased the shared outline stroke for visibility without altering gradient fills, text, or layout.

## Updates and compatibility
Biblia remains free, ad-free and offline-first. Bible text, audio availability, personal notes, highlights, settings and downloads are not intentionally changed by this patch. Install the official GitHub update in place (or update through Google Play once approved); do not uninstall Biblia or clear its storage. Google Play installations should update through Google Play.

The candidate retains the existing official application identity and registered upload signing certificate; its version code is 103, to follow 102. Physical-device populated upgrade verification remains outstanding. The Google Play-signed APK has been downloaded from GitHub and independently verified byte-for-byte. APK SHA-256: `bf28560dc9fb2b9ccf9faba62e56f11ee194e5c4d86fed36783ed8204a90b1b4`.
