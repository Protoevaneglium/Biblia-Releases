# Biblia 0.9.0 Beta — Build 112

## Study comparison polish

- Added a rounded, theme-matched border around the inner Scripture scrolling window in each independent Study comparison pane.
- The new outline follows all 56 color themes while preserving the existing outer panels, translation and chapter controls, Scripture content and reading layout. Added breathing room between the text and rounded edges.
- Retains the Build 111 notification-audio recovery fix, chapter navigation, search and previous improvements.

## Verification

- The owner approved the private comparison preview on his handset. The exact release candidate passed 8,580 host comparison constructor/repaint assertions across 56 palettes and three display densities. Modeled border contrast was at least 4.16:1 against the underlying reading surfaces.
- All 334 audio focus/lifecycle and navigation regression checks passed again. Only the comparison panel class changed among 672 classes. All 229 assets match Build 111. No new permissions or data migrations.
- Play reports no loss in supported device models. The checks simulate Android callbacks and view behavior; this is not a guarantee of every device's rendering, thermal performance or data retention.
- The universal APK was signed by Google Play with Biblia's original app-signing certificate. Its DEX and all assets match the approved bundle.

## Update in place

`Biblia-0.9.0-beta-build112.apk` (45,201,550 bytes). SHA-256: `af621a16ea0b0fdc8c32979d6d95fbf672bcd286f54e734aa5020aece9d4663e`.

Android 6.0 (API 23) or later. Do not uninstall or clear storage. Use Google Play if you installed through Play; closed testing is not a public Play launch.

[Build 111 notification-audio hotfix](Biblia-0.9.0-beta-build111-patch-notes.md)
