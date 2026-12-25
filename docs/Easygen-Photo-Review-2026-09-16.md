# easYgen bench-photo review — 16 September 2026

The 60 supplied photographs (IMG_1742–IMG_1801) were compared with the simulator menus. They establish visible captions, row order, softkey positions and graphical layout. Bench alarms, measured numbers, operating state, access level and configuration values are excluded from equivalence claims. The photos show the 3000XT face. Jacob subsequently identified the bench unit as an easYgen 3500XT P2; the live Toolkit connection identifies application EG3500XTP2 2.15-0_53419 (see the follow-up below).

The working tree retains version 0.57. This is a presentation correction, not an internal release. No protection pickups, transfer timers, CAN settings, controller values or site evidence were changed. CD sets and later site markups still govern installed configuration. The separate Publix Old / EGCP-2 changes already in the working tree are unrelated to this review.

## Source and reproduction

The [evidence manifest](../references/easygen-bench/2026-09-16/manifest.json) records original DNG hashes, capture timestamps and extracted JPEG hashes. Full-frame JPEG previews are retained beside the manifest; the DNG originals remain in `C:/Users/Jacob/Downloads`.

Run `scripts/build.ps1`, `scripts/emulator/tests/test-front-panel.ps1`, then `scripts/emulator/data-tools/render-easygen-review.ps1`. The last command generates one 960 × 720 LCD rendering for each photo in `artifacts/0.57/easygen-photo-review`. It uses the installed Destin P1 profile, not copied bench values. A rendered page is evidence of display coverage, not proof that the corresponding physical function is implemented or validated.

## Corrected presentation

- Parameter, Configure HMI, interfaces, CAN 1/2/3, Next Page, Setpoints, Synchroscope and Multi-unit use the photographed physical softkey positions. The Parameter access-level indicator uses the simulator's actual level, not the photographed 05.
- CAN load share is reached through Configure CAN interfaces. Ethernet A/B/C/SNTP and Receive/Transmit PDOs are selectable rows; Enter opens the selected page and Back restores the row. The former fourth-child reachability gap is covered by a regression test.
- Parameter pages have ten rows, a full-width selected row and parent-page breadcrumbs. Captured row orders replace numeric parameter-ID sorting on the photographed pages.
- Ethernet and SNTP addresses combine their four existing source octets. CAN COB-IDs display all eight hexadecimal digits, including disabled-ID high bits. Units and numeric padding follow the captured formats where established by the photographs.
- The HMI Screen configuration page also exposes the existing Home screen data setting. The source parameter remains in its original profile location and both views refer to the same value.
- LogicsManager and AnalogManager screens draw their source boxes, operators and connections instead of dumping dictionary/array text. Imported sources, operators and delays remain authoritative.
- Generator setpoints use left-side +/− keys; existing Walmart trim authorization and controller behavior are retained. PID 1/2/3 have bounded individual display pages. Up/derating uses the five photographed rows.
- Synchroscopes use the circular indicator and paired V/f scales; absent live phase is unavailable rather than a copied desk reading. Multi-unit screens use device grids, alignment boxes and diagnostic lamps. One-line drawings use equipment outlines rather than substitute text glyphs.
- Shared presentation is used by Walmart and Publix easYgen screens. Publix retains its own plant and available measurements. No new Comms page or site network was added.

## Remaining gaps — not certified as a complete match

| Gap | Treatment |
|---|---|
| Firmware-dependent visibility | The bench unit is now identified as 3500XT P2, application 2.15-0_53419, and the matching 2.15-0_53419 Toolkit definition was subsequently inspected (see follow-up). These observations do not justify deleting extra entries from other supported profiles. Export-only entries remain available after photographed rows, or under a bottom-center More key. That More key is a simulator extension, not a photographed OEM key. |
| Export-only entries in the current site profiles | Examples: Configure Others, Lock keypad 1, Show engine fields, Node-ID and RPDO description rows. Exact firmware- and mode-dependent visibility remains unresolved. |
| Clock/date, Display brightness, REBOOT, address-apply, configure-external-device and DTC-reset fields absent from loaded exports | Photographed labels are present with unavailable values; no desk value or fabricated parameter ID is assigned. These rows cannot change the plant. |
| Manager edits and complete cursor behavior | Diagrams support inspection and selection. +/−/Enter explicitly report that manager editing is unavailable. No new manager execution behavior is claimed. |
| Analog/logic diagnostics | Available Walmart/LS6 analog inputs and manager results come from the selected controller's existing logic engine. Input and output TRUE/FALSE indicators now follow that engine; unavailable bindings, settings-only views and Publix manager readings show unknown. OEM delay-state indicators and complete diagnostics remain incomplete. |
| PID trimming and source selection | Display pages use exported descriptions/source selectors. Unsupported trim actions are explicit. Exact alternate setpoint-bank display and OEM numeric glyphs remain unverified. |
| Up/derating, sequencing state/timer, parameter alignment and System Update | Layouts are reproduced; unimplemented values show — or ?. System Update reports unavailable. The photos do not establish the necessary dynamic behavior. |
| Network diagnostics | Installed generator identities and current simulated path health populate the Walmart grid. A green simulated path does not certify an OEM learned constellation. Publix network health is unavailable. |
| Pixel fidelity | Font, LCD palette, line weights, icons and some spacing are approximations; this is not a pixel-perfect reproduction. Color differences cannot be calibrated from these photographs alone. |
| Access level 05 | The simulator retains its established access policy; a photograph of an unlocked device is not evidence for its password or authorization behavior. |

No parity score is raised to 1.00. The two affected ledger entries cite this visual comparison while keeping their existing scores.

## Validation

The default build (including UI, clock, Publix and EGCP-2 checks), 41 front-panel/profile tests and 60-page rendering are used for this change. The new tests exercise physical key positions, CAN hierarchy, PDO row navigation, Ethernet/SNTP Enter and Back, IP/COB-ID formatting, profile immutability, unavailable actions and PID page bounds. Full behavioral regression is not required for this presentation-only change under AGENTS.md; Jacob's internal-release retest remains separate.

## Sequencing follow-up

A renewed comparison of IMG_1798 with the generated simulator image found duplicated installed-device numbers and an Up key on the initial page that is absent in the photograph. The shared member renderer now prints installed numbers only once, aligned with the uninstalled numbers; Walmart and Publix suppress the first-page Sequencing Up key. This is a presentation correction only. It does not establish sequencing state, timer behavior, later-page wrap behavior or pixel-perfect mode icons. The build compiled, all 45 front-panel/profile checks passed, and all 60 photo review pages rendered; IMG_1798-simulator.png was inspected after the change. Parity scores remain unchanged.

## Photo index

| Photo | Photographed page |
|---|---|
| [IMG_1742.DNG](../references/easygen-bench/2026-09-16/IMG_1742.jpg) | Home |
| [IMG_1743.DNG](../references/easygen-bench/2026-09-16/IMG_1743.jpg) | Parameter |
| [IMG_1744.DNG](../references/easygen-bench/2026-09-16/IMG_1744.jpg) | Configure language / clock — first rows |
| [IMG_1745.DNG](../references/easygen-bench/2026-09-16/IMG_1745.jpg) | Configure language / clock — DST rows |
| [IMG_1746.DNG](../references/easygen-bench/2026-09-16/IMG_1746.jpg) | Configure HMI |
| [IMG_1747.DNG](../references/easygen-bench/2026-09-16/IMG_1747.jpg) | Configure Remote Panel |
| [IMG_1748.DNG](../references/easygen-bench/2026-09-16/IMG_1748.jpg) | RP Full mode |
| [IMG_1749.DNG](../references/easygen-bench/2026-09-16/IMG_1749.jpg) | RP Annunciator |
| [IMG_1750.DNG](../references/easygen-bench/2026-09-16/IMG_1750.jpg) | RP Off mode |
| [IMG_1751.DNG](../references/easygen-bench/2026-09-16/IMG_1751.jpg) | Configure display |
| [IMG_1752.DNG](../references/easygen-bench/2026-09-16/IMG_1752.jpg) | Screen configuration |
| [IMG_1753.DNG](../references/easygen-bench/2026-09-16/IMG_1753.jpg) | AM Engine speed |
| [IMG_1754.DNG](../references/easygen-bench/2026-09-16/IMG_1754.jpg) | AM Engine oil pressure |
| [IMG_1755.DNG](../references/easygen-bench/2026-09-16/IMG_1755.jpg) | AM Engine hours |
| [IMG_1756.DNG](../references/easygen-bench/2026-09-16/IMG_1756.jpg) | AM Engine fuel level |
| [IMG_1757.DNG](../references/easygen-bench/2026-09-16/IMG_1757.jpg) | AM Engine batt.voltage |
| [IMG_1758.DNG](../references/easygen-bench/2026-09-16/IMG_1758.jpg) | AM Engine coolant temp. |
| [IMG_1759.DNG](../references/easygen-bench/2026-09-16/IMG_1759.jpg) | Parameter (repeat) |
| [IMG_1760.DNG](../references/easygen-bench/2026-09-16/IMG_1760.jpg) | Configuration |
| [IMG_1761.DNG](../references/easygen-bench/2026-09-16/IMG_1761.jpg) | Configure interfaces |
| [IMG_1762.DNG](../references/easygen-bench/2026-09-16/IMG_1762.jpg) | Modbus protocol |
| [IMG_1763.DNG](../references/easygen-bench/2026-09-16/IMG_1763.jpg) | Configure CAN interfaces |
| [IMG_1764.DNG](../references/easygen-bench/2026-09-16/IMG_1764.jpg) | Configure CAN load share |
| [IMG_1765.DNG](../references/easygen-bench/2026-09-16/IMG_1765.jpg) | Configure CAN interface 1 |
| [IMG_1766.DNG](../references/easygen-bench/2026-09-16/IMG_1766.jpg) | General CAN 1 settings |
| [IMG_1767.DNG](../references/easygen-bench/2026-09-16/IMG_1767.jpg) | Receive PDOs |
| [IMG_1768.DNG](../references/easygen-bench/2026-09-16/IMG_1768.jpg) | Receive PDO 1 |
| [IMG_1769.DNG](../references/easygen-bench/2026-09-16/IMG_1769.jpg) | Transmit PDOs |
| [IMG_1770.DNG](../references/easygen-bench/2026-09-16/IMG_1770.jpg) | Transmit PDO 1 |
| [IMG_1771.DNG](../references/easygen-bench/2026-09-16/IMG_1771.jpg) | Configure CAN interface 2 |
| [IMG_1772.DNG](../references/easygen-bench/2026-09-16/IMG_1772.jpg) | General CAN 2 settings |
| [IMG_1773.DNG](../references/easygen-bench/2026-09-16/IMG_1773.jpg) | CANopen |
| [IMG_1774.DNG](../references/easygen-bench/2026-09-16/IMG_1774.jpg) | J1939 — first rows |
| [IMG_1775.DNG](../references/easygen-bench/2026-09-16/IMG_1775.jpg) | J1939 — later rows |
| [IMG_1776.DNG](../references/easygen-bench/2026-09-16/IMG_1776.jpg) | ECU seq. B_IN_1 |
| [IMG_1777.DNG](../references/easygen-bench/2026-09-16/IMG_1777.jpg) | Configure CAN interface 3 |
| [IMG_1778.DNG](../references/easygen-bench/2026-09-16/IMG_1778.jpg) | General CAN 3 settings |
| [IMG_1779.DNG](../references/easygen-bench/2026-09-16/IMG_1779.jpg) | Configure Ethernet interface |
| [IMG_1780.DNG](../references/easygen-bench/2026-09-16/IMG_1780.jpg) | Ethernet A |
| [IMG_1781.DNG](../references/easygen-bench/2026-09-16/IMG_1781.jpg) | Ethernet B |
| [IMG_1782.DNG](../references/easygen-bench/2026-09-16/IMG_1782.jpg) | Ethernet C |
| [IMG_1783.DNG](../references/easygen-bench/2026-09-16/IMG_1783.jpg) | SNTP |
| [IMG_1784.DNG](../references/easygen-bench/2026-09-16/IMG_1784.jpg) | Configure RS485 interface |
| [IMG_1785.DNG](../references/easygen-bench/2026-09-16/IMG_1785.jpg) | Interconnectivity |
| [IMG_1786.DNG](../references/easygen-bench/2026-09-16/IMG_1786.jpg) | Next Page |
| [IMG_1787.DNG](../references/easygen-bench/2026-09-16/IMG_1787.jpg) | Setpoints |
| [IMG_1788.DNG](../references/easygen-bench/2026-09-16/IMG_1788.jpg) | Setpoints generator — P/PF |
| [IMG_1789.DNG](../references/easygen-bench/2026-09-16/IMG_1789.jpg) | Setpoints generator — V/f |
| [IMG_1790.DNG](../references/easygen-bench/2026-09-16/IMG_1790.jpg) | PID1 control |
| [IMG_1791.DNG](../references/easygen-bench/2026-09-16/IMG_1791.jpg) | PID2 control |
| [IMG_1792.DNG](../references/easygen-bench/2026-09-16/IMG_1792.jpg) | PID3 control |
| [IMG_1793.DNG](../references/easygen-bench/2026-09-16/IMG_1793.jpg) | Up/derating |
| [IMG_1794.DNG](../references/easygen-bench/2026-09-16/IMG_1794.jpg) | Synchroscope |
| [IMG_1795.DNG](../references/easygen-bench/2026-09-16/IMG_1795.jpg) | Synchroscope generator/busbar |
| [IMG_1796.DNG](../references/easygen-bench/2026-09-16/IMG_1796.jpg) | Synchroscope busbar/mains |
| [IMG_1797.DNG](../references/easygen-bench/2026-09-16/IMG_1797.jpg) | Multi-unit |
| [IMG_1798.DNG](../references/easygen-bench/2026-09-16/IMG_1798.jpg) | Sequencing |
| [IMG_1799.DNG](../references/easygen-bench/2026-09-16/IMG_1799.jpg) | States easYgen |
| [IMG_1800.DNG](../references/easygen-bench/2026-09-16/IMG_1800.jpg) | Genset parameter alignment |
| [IMG_1801.DNG](../references/easygen-bench/2026-09-16/IMG_1801.jpg) | Diagnostic devices |

## Live Toolkit follow-up

Jacob authorized exploration of his powered, non-site-connected 3500XT P2. A read-only UI survey on 16 September 2026 confirmed Toolkit connected on COM3, network device G1, application ID `EG3500XTP2 2.15-0_53419`. The open definition was `8440-2088_H_EG3500XTP2_2.12-1_51263.wtool`. Definition version and controller application version are distinct evidence; compatibility or completeness is not established by their successful connection alone.

The Configure language / clock page showed:

- Actual clock readbacks: 1692 Hour, 1691 Minute, 1690 Second, 1693 Day, 1694 Month, 1695 Year. Seconds advanced between observations.
- Separate values to be set: 1710 Hour, 1709 Minute, 1708 Second, 1711 Day, 1712 Month, 1713 Year.
- Separate commands: 1698 Transfer time to clock and 1699 Transfer date to clock, both observed No. No transfer was requested; staged values are not current clock values.
- Time zone 4589 and daylight-saving configuration 4591–4599 were visible. Bench timezone and DST values are not adopted as site settings.

Configure HMI / Configure display exposed 7796 2nd display brightness, 4557 Key activation time, 7794 Enable 2nd display brightness, 7799 Enable front foil heater, and 12978 Lock keypad 1. Lock keypad 1 therefore is present in this connected Toolkit definition, although absent from the photographed portion of the hardware menu. This does not yet establish hardware visibility conditions. The page did not expose a primary Display brightness field.

This survey changed no controller parameters, outputs, operating mode, application, or firmware. It establishes additional parameter identity and navigation evidence; clock write behavior and firmware-specific front-panel visibility still need separate verification. Simulator clock placeholders remain unavailable pending their proper implementation.
## Matching Toolkit definition review

After Jacob changed the open definition, the UI title confirmed `8440-2088_J_EG3500XTP2_2.15-0_53419.wtool`, connected on COM3. Status Menu / Diagnostic / Version independently showed Application (930), HMI (938), Bitmap (939), and Language (941) all at release 2.15-0, build 53419. This resolves the definition-version mismatch in the earlier survey; that survey is retained above as historical evidence.

The following pages were revisited or newly inspected directly in the connected Toolkit UI. This was a targeted inspection, not an exhaustive audit of every parameter or a controller behavior test.

| Page | Observation and implication |
|---|---|
| Parameter | Configure Others is present beneath Configure HMI in the matching definition. Toolkit navigation remains different from the photographed front-panel layout. |
| Configure language / clock | The actual/staged fields and separate transfer commands listed above were reconfirmed. No transfer was issued. |
| Configure display | 7796, 4557, 7794, 7799 and 12978 were reconfirmed. The primary Display brightness setting still was not exposed on this Toolkit page. |
| Logic Manager editor for 7794 | Three source rows, individual source treatment, two cascading And operations and separate Delay ON/OFF fields were visible. The bench expression was `(Not 04.64 Key activation And True) And True`; the two True-treated rows displayed source `02.01 LM FALSE`. Source selection and source treatment are distinct. The dialog was cancelled without edits. |
| Configure Others | Contains easYlite-200 Device 1 and Device 2. Device 1 exposes CAN1/2/3 enables, horn-reset permission and 16 LED source/logic/flash/color rows. This does not establish the presence of any external easYlite device. |
| Screen configuration | 4103 Home screen data and 4129 Oneline diagram with mains appear above the six engine display managers, spread across three Toolkit pages. This supports the existing simulator presentation alias for 4103. |
| Screen configuration managers | Manager IDs: speed 8891, oil pressure 8893, hours 8895, fuel 8897, battery 8899, coolant 8901. Numeric display readbacks are 8903 through 8908 respectively. All six observed bench managers use Pass through, A2 ONE and C1 zero. These bench selections are evidence, not replacement site settings. |
| Engine display sources | Speed 11.51; oil pressure 07.07; hours 11.55; fuel 06.03; battery 10.54; coolant 07.15. Oil, fuel and coolant readbacks displayed extremely large values with overflow/clipping. Their exact raw encoding and invalid-value semantics were not established; do not copy them as valid measurements. |
| Configure interfaces | CAN load share is grouped beneath CAN interfaces, alongside CAN1/2/3. Ethernet and SNTP use Toolkit pages rather than the hardware's selectable child rows. |
| Ethernet A | IP field 5330, Set IP address 7412; mask 5334, Set subnet mask 7413; gateway 5338, Set Gateway IP address 5342. The Set controls were Off. |
| Ethernet B and C | B: IP 5430/Set 7414, mask 5434/Set 7415. C: IP 7418/Set 7416, mask 7422/Set 7417. The Set controls were Off. No addresses or commands were changed. |
| SNTP | Address 7780, Rate 7784, Timeout 7785 and Mode 7786 were visible. |
| CAN1 Receive PDOs | Toolkit shows five PDO groups together. The COB-ID fields display signed decimal `-2147483648`, whose 32-bit representation is `80000000` hexadecimal. This supports retaining the full 32-bit pattern in the photographed front-panel hexadecimal format; it does not establish additional CAN behavior. |
| Setpoints PID 1–3 | Three groups are shown together in Toolkit. Description IDs 16338, 16339, 16348; internal control setpoints 5579, 5592, 5678; setpoint readbacks 5583, 5598, 5683; actual readbacks 5596, 5599, 5684; bias readbacks 5570, 5597, 5682. No setpoints were changed. |
| Multi-unit / Diagnostic easYgen | System update is 13356, observed No. Monitored easYgen 9925 and Valid easYgen devices 9951 both read 1. Device 01 showed green communication and Unit available; displayed devices 02–16 showed black indicators and Not installed. No update command was issued. |

Toolkit was returned to Home, still connected. This pass changed only this evidence record: no controller writes, site configuration changes, simulator behavior changes, or parity-score increases. The firmware mismatch is resolved; unsupported simulator edits, command execution, and dynamic multi-device behavior remain open rather than being inferred from inspection.
