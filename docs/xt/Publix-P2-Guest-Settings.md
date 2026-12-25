# Original guest settings comparison and numeric application

On 2 October 2026, `probe-p2-guest-settings.py` read the original P2 application's own Ethernet Servlink service. It did not use `XtToolkitLiveBridge`, a C# settings bank, a synthetic service, or application-memory injection. The private native process forwarded a temporary local port to its actual Ethernet service. The guest's returned application identifier exactly matched original SID and selected export: `EG3500XTP2 2.15-0_53419`.

The selected input is `data/publix/208-ltp.json`, exported from `8440-2088-J 208V REV11 Publix  ( STANDARD )2-15.wset`. This comparison follows that selected standard export; it does not establish a store-specific as-left revision or resolve conflicts with later commissioning documents. The reports retain the SID, export and runtime hashes. Source captures and site exports were not edited.

## Complete scalar comparison

`profiles/p2-guest-settings-all-complete/result.json` records all 3,219 writable scalar settings present in the export: 3,182 matched the exact original-SID wire bytes and 37 differed, with no unavailable scalar readings. The actual guest supplies every compared value. Thirty-two-bit bit fields follow the explicit SID size; variable-length UTF-8 strings require valid bounded termination. No floating tolerance or value normalization was applied. Integer signedness absent from the SID remains explicitly unsigned raw bits unless declared; equality uses exact bytes.

The earlier first subset returned 23 matches, two differences and one unsupported string. The first broad pass returned 3,176 matches/29 differences/14 unavailable; the second corrected string pass returned 3,176/37/6. The final pass decodes the six explicit 32-bit fields and returns 3,182/37/0. Earlier reports remain intact. These are successive decoder coverage changes, not changing or concealing guest values.

Examples of genuine differences:

| ID | Setting | Captured guest | Selected export |
| --- | --- | --- | --- |
| 1101 | AI3 user-defined minimum display | 106.4 | 114.4 |
| 1754 | Generator rated current | 2,000 | 1,736 |
| 1807 | Mains CT primary rated current | 1 | 3,000 |
| 2800 | Mains-fail delay | 10 | 120 |
| 3400 | GCB/MCB transfer time | 1 | 2 |

The full difference set includes nineteen single-precision values, three one-byte Boolean settings, three integer/enumeration settings, eight strings, three Ethernet address octets and one serial-number field. The serial number is hardware identity evidence and must not be treated as an ordinary site import merely because an export labels it writable. The Ethernet octets require a coordinated actual endpoint change; do not lose the guest connection by treating them as unrelated scalars. Structured AnalogManager and LogicManager settings are outside this scalar comparison.

## Actual guest writes verified

The first private probe applied selected ID 1101 using the original guest's Accounts authentication and Servlink value write. The factory-pattern account remains a hypothesis until accepted; this guest returned `0005`, accepted the write and Save Values (`00`), and returned exact bytes `0042e4cccd` afterward. This establishes this emulated guest's authorization and response, not physical account provisioning or security parity.

The following private probe applied the nineteen differing single-precision values: 1101, 1754, 1807, 2204, 2205, 2210, 2550, 2551, 2800, 3073, 3400, 4036, 4037, 5711, 5712, 5713, 5714, 5792 and 5793. It requires unique original-SID bindings, `ReadWrite` access, explicit permitted write level, single-precision representation and satisfied declared constant bounds. Dynamic bounds remain unavailable for application. The original guest accepted all writes and Save Values, then returned all nineteen exact selected byte values on a fresh unauthenticated read connection with the same application identity. Initial values remain recorded separately; summary counts describe the pre-write readback.

Evidence: `profiles/p2-guest-settings-write-first/result.json`, `profiles/p2-guest-settings-write-numeric-first/result.json` and their run logs. All nineteen fresh-connection checks passed, with no run-phase unit errors. Panel connection closure during intentional process cleanup remains separately recorded rather than suppressed. Probe checkpoints are atomic and bounded to periodic writes; this diagnostic is not a throughput or capacity benchmark.

The original full NAND still hashes to `629de86e968f4ba6588bd984b68994ff0094c76d9e0c68c8ca341c6526d42bd8` after these writes. NAND modifications exist only in the temporary native process's overlay. Save/read/reconnect therefore proves execution-time settings application, **not persistence across a guest restart or site-pack startup**. Shipping, the Intel test ZIP, selected C# protection/transfer logic, version and parity scores are unchanged.

## Original SDK structures and equations

`export-p2-firmware-settings.ps1` uses the installed original SID SDK's own serializers to emit typed saved-value bindings. The manifest contains 3,219 scalar settings, 124 structures and 222 logic equations. All 3,219 scalar byte sequences independently match the Python original-SID encoder. Saved-value kind is required when selecting a SID descriptor: live Boolean outputs can share a handle with a saved equation and must not replace its type. Earlier exporter failures and the corrected export log are retained. The SDK snapshot also reports 1,185 unavailable names, including nested components; their relationship to serialized parents still requires explicit reconciliation before claiming complete saved-file coverage.

`profiles/p2-guest-managers-first/result.json` records reads from the actual firmware service: 120 structures and 216 equations matched, four structures and six equations differed, and none were unavailable. Every returned payload had the original SDK's expected 14-byte shape. Differing equations include immediate GCB opening, transition mode, Relay 12 and Flags 14, 21 and 32. These differences are meaningful configuration evidence; they must not be hidden behind simulator settings.

`profiles/p2-guest-managers-write-first/result.json` records actual authenticated writes of those ten differing saved values with original type `0x44`, explicit SID write level, Save Values, and exact readback on a fresh connection. All ten checks passed with no run-phase errors. Intentional cleanup's panel connection closure is retained separately. This test changes only a private guest overlay; it proves execution-time application, not reboot persistence, selected-site authority, physical controller parity or firmware ownership of the plant. The shipping build and Intel kit remain unchanged.

## Remaining integration

The separate private runtime now proves reboot retention of the tested structures and equations; see [native NAND persistence](Xt-Nand-Persistence.md), including the initial immediate-close failure. Reconcile complete typed original-SID/WSET coverage; distinguish hardware identity from site configuration; coordinate actual network endpoint changes; verify scalar retention and safe production storage; and prove automatic selected settings on site-pack startup before connecting output ownership and plant sensing. Do not replace firmware parameter handling with C# values or RAM writes. Firmware response to settings under real site sensing and faults still requires CD-based verification, full regression when controller ownership/logic changes, and Jacob's release retest. The acquisition timer transition, converter/terminal scale, output feedback, common clock and sustained multi-device real-time requirements remain incomplete.
