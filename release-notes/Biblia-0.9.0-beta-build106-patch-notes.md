# Biblia 0.9.0 Beta · Build 106

Released December 27, 2026 as the official GitHub beta. Submitted to Google Play closed testing; availability in Play depends on Google's review.

## What's new

- **How to Study:** redesigned the guide with a rounded scrollable reading area, fixed title and footer, and consistent typography.
- **Historical resources:** added separate offline reading panels for the Westminster Confession of Faith (1647) and the Nicene Creed (381), clearly presented as historical resources subordinate to Scripture.
- **Christmas themes:** brighter, more saturated red and green, with stronger touch feedback and a distinct selected gradient. The other 54 themes are unchanged.
- **Google Search:** appends ` :in Biblical Context` to the submitted Google search terms; Scripture Search and Biblia Web Search remain separate.
- **App resume:** improved recovery of interface and audio controls when returning from other apps, including cancellation and rearming of lifecycle callbacks.

All prior Build 105 features and fixes are retained, including chapter-navigation audio synchronization and the shared selector correction.

## Download and update

The universal APK is signed by Google Play with the existing Biblia application signing certificate. Application ID `org.biblia.study.test`, version code 106, version name 0.9.0-beta. APK size: 45,181,070 bytes (45.2 MB).

SHA-256: `6836e82152257af063f8e7d10f3ce383d4abf66a703a57a048ff99350152def9`.

Install the APK over an existing official Biblia release; do not uninstall or clear storage. If installed through Google Play, update through Play once approved. The separate QA 106 installation is not the official app. The existing app identity and signing certificate are preserved; a populated official-device migration test has not independently been completed.

## Verification

The owner approved the private preview after testing. The signed Play bundle was verified against the approved unsigned candidate; the Google-signed universal APK has the expected application certificate, exact approved DEX and all 229 asset payloads. Host checks passed for the new lifecycle, historical-resource, Google Search and theme changes. No new diagnostics or analytics are included.

The closed-testing track remains limited to enrolled testers; this is not a public Google Play launch.
