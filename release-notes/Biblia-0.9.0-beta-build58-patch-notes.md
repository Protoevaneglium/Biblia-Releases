# Biblia 0.9.0 Beta · Android build 58

Patch notes for the update from build 57 · 12 December 2026

**[Build 58 is the official Beta](https://github.com/Protoevaneglium/Biblia-Releases/releases/tag/v0.9.0-beta-build58).** Update over Build 57 without uninstalling. Build 57 remains available in the release archive.

The final Android 14 emulator check installed the official APK over Build 57. The test note, highlight and chapter were preserved, and offline narration played in airplane mode.

## Scripture Search

### Android 6 fixes

- Fixed crashes in **Find verses** and **Study** and a loading problem that could leave **Parallel Verses** stuck.
- Fixed recognition of book names, abbreviations and verse references on Android 6. If two entries use the same abbreviation, the first match still takes priority.

### Responsive offline search

- Moved word and phrase searches off the main screen thread. Searches reuse a background worker with a separate read-only database connection.
- Added **Searching offline…** while a lookup runs and a retry message if the edition cannot be searched.
- Pending searches now stop when you start another search, leave the screen, switch editions or close the reader. Late results and errors can no longer replace the current screen.
- Searches now display the first 20 matches when the lookup finishes. Tap **Show more matches** to see 20 more at a time, up to 100. A message explains when more matches exist.
- Improved searches in bundled and downloaded editions by scanning books in Bible order so common queries can stop at the result limit. Exact references and Parallel Verses keep their own actions.

## Startup, Study and audio

### Battery Saver and low-memory devices

- Switched to the still launch portrait when Battery Saver is on, Android reports low memory or classifies the phone as low-RAM, or the device has 2 GiB of RAM or less.
- Applied the existing reduced-motion preference earlier on Android 8 and later. The still portrait now skips video setup, decoder allocation and the video timeout entirely.
- Avoided a startup decoder fault seen on a 1.5 GiB Android 6 emulator. Other devices retain the skippable 2.4-second intro.

### Reader and Study

- Sped up chapter lists by removing duplicate book and chapter pairs before looking up book names. The reader and Study now share the same lookup.
- Fixed how Study displays headings before and between verses on Android 6. Editions without headings open normally.
- Narrowed Parallel Verses previews to the requested chapters and verses. Separate lookups handle single-chapter and cross-chapter passages while preserving verse order, blank-verse handling and the ellipsis on long excerpts.
- Made grouping of Catena commentary and translation notes by verse range compatible with Android 6.

### Downloaded narration

- Fixed Android 6 compatibility when grouping tracks by narrator in new and saved catalogs. Streamlined chapter validation while keeping the reader’s playback order.

## Web research and indexing

### Research on older phones

- Fixed Android 6 compatibility in topic matching, suggested corrections, book alias checks, passage selection and citation verification.
- Kept the first matching reference, URL or place when removing duplicates. Preserved category order for research results and the existing limits for each website.
- Updated article and excerpt ranking for Android 6. Kept the same word-frequency scores, title tie-breaks and checks for permitted excerpts.
- Added a cancellation check immediately before web retrieval. Searches cancelled during local preparation can now skip the network request.
- Avoided creating duplicate request objects, per-site connection controls and place descriptions.

### Less temporary memory

- Reused text-cleanup patterns, checked digits directly and reduced repeated case conversion and text normalization.
- Reused unique terms and alias groups when indexing verses, checking names and comparing answers with sources. Removed redundant lists, sets and repeated parsing.
- Halved the size of the two per-verse match arrays using 16-bit values. The existing 14-term search limit stays the same.
- Reused one set of matching verses across terms, merged matches in bulk and allocated phrase counters only for queries that use them.
- Updated result sorting and search-term selection to work on Android 6 while preserving ranking in the tested queries.

## Measured performance

Lower values are better. These are median results on a development computer using the same Bible data for both builds.

| Work measured | Build 57 | Build 58 | Reduction |
| --- | ---: | ---: | ---: |
| Index allocations | 567.7 MiB | 144.7 MiB | 74.5% |
| Index build | 461.8 ms | 324.5 ms | 29.7% |
| 1,000 passage previews | 176.115 ms | 12.999 ms | 92.6% |
| Reader chapter list | 4.256 ms | 2.815 ms | 33.9% |
| Narration chapter list | 2.426 ms | 2.054 ms | 15.3% |
| Bundled, 4 common terms | 48.200 ms | 23.611 ms | 51.0% |
| Bundled, 7 other terms | 100.611 ms | 74.210 ms | 26.2% |
| Downloaded, 4 common terms | 119.364 ms | 51.673 ms | 56.7% |
| Downloaded, 7 other terms | 195.142 ms | 148.414 ms | 23.9% |

### How to read the results

- Index allocations count all memory allocated by the indexing thread, including memory later reclaimed. Peak RAM, battery life and frame times on physical phones were not measured.
- Indexing used five runs after warmup. Database timings used seven runs. Search rows cover groups of queries. The downloaded-edition benchmark used the token search query against the same test Bible.

### Accuracy checks

- Compared 31,086 nonblank verses and 11 ranked searches. Normalized text, rankings and suggested search terms matched build 57.
- Verified every one of the 61,943 indexed passage ranges at both preview lengths, including 495 cross-chapter ranges. All 130 extra boundary checks passed.
- Both chapter lists retained all 1,189 entries in order. Both search methods returned the same results as build 57 for all 11 test queries.

## Build and release checks

### Packaging and signing

- Raised the Android version code from 57 to 58. Kept version 0.9.0-beta, the application ID, Android 6 minimum, Android 15 target and permissions.
- Added an unsigned build option, verified audio reuse from build 57 and consistent file timestamps. Two builds produced identical unsigned APKs.
- Added a compact way to reproduce the tested build using the official build 57 APK. Signing credentials stay on the signing computer. A checksum is generated only after the signed APK passes verification.
- Added checks for known Android 6 incompatibilities in compiled code, the original signing certificate, v1 and v2 APK signatures, alignment, app identity, manifest and contents. Tests rejected an incorrect input and a different signing certificate.

### Test coverage and limits

- Added repeatable benchmarks and tests for startup, search cancellation, result batches, lookup accuracy, Study, passage limits and offline research planning.
- Passed 19 automated suites, six Bible data tests and installed-app checks on Android 6 and 14. Android 14 retained John 2 and its saved note in a direct test upgrade. Android 6 retained the note across restarts.
- Test copies used separate app identities and test keys. The Android 14 emulator showed system warnings during both runs. Live web requests, an optional source comparison and a legacy WEB edition check remain unverified.

**Content preserved.** Scripture, cross-references, licenses, artwork, fonts and all 1,189 offline recordings are unchanged. Background audio and its wake-lock policy are unchanged.
