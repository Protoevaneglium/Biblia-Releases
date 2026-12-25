# Biblia 0.9.0 Beta — Build 104 emergency hotfix
December 25, 2026

Build 104 replaces Build 103. A shared list-feedback renderer was using the outline width (2) as an index into a two-element array. This caused crashes opening some pickers, including Settings themes, Bible and audio selections, Study chapter/verse selections, and prevented Historical Maps from opening.

- Restored the correct zero-based layer index while preserving the stronger two-pixel outlines.
- Reproduced the exact exception with Build 103's compiled renderer. The corrected renderer passed 336 path checks across all 56 themes, including normal, selected, focused and pressed list states.
- All 56 palette definitions and swatches, earlier Scripture search, catalog, Strong’s, tab-memory, wordmark and map improvements remain intact. All 227 app assets are unchanged from Build 103.
- Maintains the official app ID and original signing identity with a higher version code. Update in place without uninstalling or clearing app storage. Host regression checks passed; a populated physical-device upgrade has not yet been verified.

Build 103 was withdrawn from Play review. Build 104 is being prepared for official distribution and closed testing.
