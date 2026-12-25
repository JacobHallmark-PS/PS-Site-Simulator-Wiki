# Publix UI — 0.46

The control-compartment view now follows the relative placement in the Publix REV5 drawing D04 and the device/selector details on D05. The HMI sits above the SEL, with the easYgen to their right. Lockout, emergency stop and service disconnect are above the equipment; system control and mode select are below the easYgen. This is a compartment view, not the complete switchgear lineup.

Rotary switches have position marks, pointers and nameplates. Click a position label to select it, or click the knob to advance one position. Mode select is physically ordered BASE LOAD / LOAD FOLLOW / ISOLATE while preserving the existing runtime enum mapping. Remote utility start remains an instructor input rather than an invented door control. Device faces open their equipment pages.

The SEL basic LCD is two rows of sixteen characters. Long text scrolls automatically; left/right switches to manual scrolling. Main-menu order follows the instruction manual: Meter, Events, Targets, Control, Set/Show, Status, Breaker, Quit. The face now uses the two-line display/navigation layout, two columns of operator buttons, target indicators and Port F. Site labels follow D05; their custom field inserts still need photographic validation.

The Weintek page has a proportionally scaled bezel around the existing native 800 × 480 live HMI. The easYgen mode-button lettering is larger and its single-line utility symbol is drawn as a pylon. Hardware colors remain independent of the application theme. Source filenames were removed from the operating header; source information remains in Setup.

## References

- `references/site/Publix New Switchgear/Drawings Publix New Style/Current Versions/[SG-EE]-PUBLIX-208V REV5.pdf`, D04/D05 (PDF pages 4/5).
- Voltage-specific Rev5 Weintek project exports in the same site's programming folder; existing imported P2 and SEL packages remain in use.
- Site-folder photographs IMG_1267 through IMG_1271: compartment arrangement, HMI housing, blue SEL face with light operator inserts, selector positions and easYgen hardware. The SEL photo has default inserts; D05 supplies the application-specific legends used by this view.
- `C:/Users/Jacob/Downloads/700G_IM_20260130.pdf`, section 8, Two-Line Display Front Panel, especially 8.5 (PDF page 625): scrolling and main-menu operation.
- `C:/Users/Jacob/Downloads/700G_DS_20250501.pdf`, page 3: standard 2 × 16-character LCD versus optional touchscreen. The touchscreen illustration is not the installed face used here.

## Scope and parity

These are UI/navigation changes. No protection, transfer or CAT dynamics parity is added by this release. The existing Publix limitations in `Publix-0.45.md` still apply, including non-executed SEL protection/SELogic. Walmart ledger scores remain Woodward 70.50% and Beckwith 77.25%; neither percentage measures Publix parity.

Use `--render-publix <output.png> <page>` to capture HMI (0), door (1), easYgen (2), or SEL (3). Rendered pages are under `artifacts/0.46`; the full build log and verification results are stored alongside them.

Validation on September 8, 2026: all 22 regression suites passed, followed by UI and live-clock verification. Publix checks passed for 208/480 V and LTP/OTT, including the revised two-line SEL navigation. All four operating views were rendered and visually inspected. The final cosmetic adjustments were compiled into the same 0.46 executable used by the concluding UI/clock checks.
