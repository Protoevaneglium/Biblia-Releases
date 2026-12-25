# Biblia 0.9.0 Beta — Build 105 audio hotfix

December 25, 2026

- Manual Bible chapter selection and the previous/next chapter arrows now retarget active narration to the selected chapter. The old player is closed before the new chapter starts, using the existing foreground playback lifecycle. The selected narration and playback speed are preserved.
- Rapid chapter navigation supersedes an earlier pending chapter. Same-chapter redraws and audio-driven advancement do not start duplicate playback. Paused or stopped audio does not begin playing unexpectedly. When a requested recording is unavailable, the old chapter stops rather than playing unrelated text.
- All Build 104 selector crash fixes, the 56 themes and the rest of the Christmas patch remain. All 227 bundled assets are unchanged from Build 104.
- 63 compiled-method host assertions passed with playback/source I/O simulated, including chapter 1 to 7, forward/back, rapid jumps, same-chapter redraws, paused/stopped states, missing audio, narrator and speed. Physical Android playback and populated in-place upgrade still require validation.

The original app identity and registered upload signing certificate are retained. Update in place; do not uninstall or clear storage.

Build 105 became available to enrolled Google Play closed testers on December 25, 2026, at 4:03 a.m. MST. Existing testers should [update through Google Play](https://play.google.com/store/apps/details?id=org.biblia.study.test) without uninstalling. Build 105 is also available as the [official GitHub beta](https://github.com/Protoevaneglium/Biblia-Releases/releases/tag/v0.9.0-beta-build105). Open Beta is not yet public.

[Verified APK](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build105/Biblia-0.9.0-beta-build105.apk) · [SHA-256 checksum](https://github.com/Protoevaneglium/Biblia-Releases/releases/download/v0.9.0-beta-build105/Biblia-0.9.0-beta-build105.apk.sha256)

APK SHA-256: `a0bf80499c75ddb5fda5c430df14eb6bcf574be2d27aa8b674ad1f1de3be9f54`.

[Build 104 selector hotfix notes](Biblia-0.9.0-beta-build104-patch-notes.md) · [Christmas patch notes](Biblia-0.9.0-beta-build103-patch-notes.md)
