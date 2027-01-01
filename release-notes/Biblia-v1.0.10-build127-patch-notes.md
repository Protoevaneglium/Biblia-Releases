# Biblia v1.0.10 Stable · Build 127

**Offline Interlinear and Septuagint study** · January 1, 2027

Open **Study** and tap the translation selector in either pane. Your usual translations remain available. The new views are optional and do not change the main Bible reader.

- **Interlinear** displays Hebrew and Aramaic in the Old Testament and Greek in the New Testament, in source order. Short English readings appear beneath the words. Tap a word for available transliteration, grammar, Strong’s entries and other occurrences. At 17 positions where the Berean tables lack source words, the pane displays a source note instead of guessing.
- **Septuagint** displays the Greek Old Testament for the 39 books in Biblia’s Old Testament. It uses the Swete text, not the Hebrew interlinear. The English glosses are **draft study aids**, not a separate finished translation. Some words share a phrase, and some have no separate gloss. A dot marks a shared phrase, ≈ a dictionary sense and a dash an unavailable separate gloss. Word details and grammar coverage vary.
- **Try it:** Set both panes to Genesis 1. Put the BSB above and Septuagint below, then switch the top pane to Interlinear to compare Hebrew and Greek. In Psalms, choose Psalm 23 for Greek Psalm 22. The panes navigate independently. The Greek and Hebrew traditions can differ in wording, order and numbering.

## Updating

Use Google Play if you're enrolled in closed testing, or use the official GitHub APK to update an existing official APK. Do not uninstall or clear storage. The private preview is a separate app; its local data is not transferred to the official app. The larger download includes the new offline study data. This GitHub release is not a Google Play production launch.

- File: `Biblia-1.0.10-build127.apk` (71,282,514 bytes), Google Play-signed universal APK
- App ID: `org.biblia.study.test` · version code 127 · minimum Android 6.0 (API 23) · target API 36
- APK SHA-256: `5e7474d476bcfcf4e6866fb53c3e058662bace7b479781b515d4e2e05a40702d`
- App signing certificate SHA-256: `90686a04554342e8ede67a71ae5e3952d6b3c9f6989c6ef535014a42559fb510`

## Checks and sources

Compared with v1.0.9, all 328 original bundled assets were retained byte for byte. Only the two existing Study comparison classes changed, alongside the new interlinear classes and resources. No permission changes or new storage migration. Google Play reported no lost device support. Automated checks included both Study selectors, word details, switching back to BSB, long chapters, font settings, search hints, theme contrast and saved preference checks. These are not a guarantee of error-free operation or of every word alignment.

- [Berean Bible translation tables](https://berean.bible/downloads.htm) and [terms](https://berean.bible/terms.htm): public domain; reordered by source word and grouped by chapter, with the edition's textual notes where applicable.
- [STEPBible / Tyndale House, Cambridge](https://github.com/STEPBible/STEPBible-Data/tree/5de0a47f35f0fc13dfe1430d104e5db8a4285f9c/Lexicons): selected Hebrew and Greek supplemental dictionary senses, reformatted under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [OpenLXX / Greek Source Bible](https://openlxx.org/) · [data snapshot](https://github.com/openlxx/openlxx.org/tree/f24676c4e5b61405d80d43e0ddad883b3d5c4014/data): Swete Greek transcription, available tags, draft literal phrases and numbering data, CC0. Grouped by Biblia chapter; unmatched readings are not silently substituted. Supplemental Strong’s and Dodson lexicons are public domain. Where shown, comparison grammar from matching Berean word forms is a study aid, not a verified contextual parse.
