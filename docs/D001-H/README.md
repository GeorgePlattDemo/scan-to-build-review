# D-001 Revision H | First-build engineering candidate

Frozen review exhibit · 27 December 2026 · 3D Solutions LLC

How little equipment could prepare enough useful components to justify a place in an existing yard? Reference the work against the fixed fence (datum A) and on the fixed bed (datum B). Track material position along X. The proposed stations would use those same references to position each cut and feature. Loss of reference leaves subsequent operations unresolved.

![Left saw study with stock, outward cut projections and end contact](reach.svg)

[Open the two-ended CAD study](reach.dxf). Units are millimetres. These lines represent reach questions, not a toolpath. The drawing uses the Revision G plan coordinates with an outward comparison on each end. It preserves the 1,778 × 304.8 × 25.4 mm stock, fence at Y = 0, saw axes at X = 26.75 and 1,043.25, feed centres at 367 and 703 and four lateral contacts at −300, 461, 609 and 1,370. The board extends toward negative Y.

The larger illustrated arrangement includes two spot tools; the minimum supervised trial starts with one. The earlier approximately five-by-three-foot core target and the later 72-by-36-inch base study are separate candidate targets, not installation dimensions.

## What changes and what remains open

| Question | G record | H review condition |
|---|---|---|
| Saw | 18-inch blade in the solid model | Investigate the 20-inch proposal in First Build Review 04. Require actual sweep, depth and clearance evidence. |
| Swivel and insert | The scaled slot reaches 204 mm along the blade line. | The 30° face span is 304.8 / cos(30°) = 351.95 mm. The green 380 mm projected extent is a study choice, about 24.29 mm beyond the near edge in Y. Neither the insert nor the swivel is qualified. |
| End contact | Left roller centre (−300, −335.8), radius 31 mm | The extended outward 45° line passes within 6.40 mm of its centre. The projection intersects the roller footprint. This does not establish a three-dimensional collision. Hold that case for review. |
| Control | Two feed positions 336 mm apart. The earlier register uses 609.6 mm. | Identify every handoff including single-contact intervals. Establish independent restraint, reference recovery and inspection before relying on any operation. |
| Space | Static bound 1,828 × 1,438 × 2,064 mm | Only 0.8 mm remains to a 72-inch width. A 72 × 36 inch base target cannot establish installation fit, access or extraction space. |
| Internal fit | Source reports 1,332 valid solids, 921 within-group overlap pairs and no between-group pairs in its screen. | Resolve fits and investigate moving envelopes separately. Neither the readback nor this study demonstrates safe operation. |

## Custody and limits

The owner's D001-G-CAD.zip (SHA-256 `fb03dfd374b5d45af398143a211fccd93f6b69b464c6812fb6110895d72cdfe7`) supplies the [component register](components.csv) with normalized line endings, [STEP readback](check.txt), [station observations](verification.txt) and [contact screen](review.txt). The archive manifest was checked. The readback and overlap findings are supplied results. No independent solid rebuild is claimed. The original G STEP remains the source for hidden interfaces. This H exhibit is a new 2D study, with no replacement solid assembly.

The owner's D-001-First-Build-Review-04.pdf (SHA-256 `7bc7c5d13d3f28b35fb0de283ed35a886384897104ff6de26135c0b8f96a8383`, page 5) supplies the later blade proposal and full-width target. The prior [digital manufacturing exhibit](../D001_Project1_Review.md) remains a separate record. Compare the [yard's investment question](https://github.com/GeorgePlattDemo/Store-2/blob/main/STB-CELL-OPT-IN.md) with actual demand before assigning a station. No controller instructions, commissioning, physical release or manufacturing approval follow.
