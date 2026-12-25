# 0.53 repair record

This release continues the 0.52 site-pack architecture and the uncommitted Publix work already in the repository. No changes were discarded or committed.

## Findings and corrections

- The saved 0.52 startup error reported a missing `PSSimulator.WalmartPack` type. Inspection found that type in the current sealed Walmart pack, and the existing 0.52 UI verification passed. The saved failure was not reproducible. Version 0.53 rebuilds the engine and both packs together rather than reusing that saved error as evidence of a current loader defect.
- Pack builds now read the container signature using an API supported by both Windows PowerShell and PowerShell 7. Recursive staging cleanup validates that each target remains within the selected artifact directory. A compiler failure no longer kills every running simulator process.
- The SEL face now has the physical two-line LCD proportions, compact navigation cluster, directional key outlines, continuous light operator inserts, blue circular buttons and nine-pin Port F. D05 supplies 52-M, 52-GT, PARALLEL / NOT PARALLEL and ALLOW CLOSE / BLOCK CLOSE legends. The four unused positions remain blank as shown by the site drawing; the generic 700G0 generator photograph is not a source for this intertie relay's legends.
- SEL-700GT hold actions follow `700G_IM_20260130` §8.2 / Table 8.2 and §8.14: ESC held two real seconds opens the contrast box (`FP_CONT` 1–8, site default 5); Right raises, Left lowers, ENT saves, ESC cancels. TARGET RESET illuminates every front-panel LED for as long as it is held and resets latched targets on release. Tricolor lamp-test colour cycling (red / green / amber, one second each) is a training stand-in — the IM only says the LEDs stay illuminated, and it does not publish a cycle interval. Factory LOCK hold-three-seconds is not this site's D05 52-M / 52-GT inserts. Rotating display points advance every two seconds; that interval is not `FP_CONT`.
- QuickSet `Set_F.txt` exports for the 208 V / 3000 A and 480 V / 2000 A packages were compared with the imported RDB-derived data. All 223 fields in each export match. The existing enhanced parser and display-point handling are retained.
- Walmart loss-of-mains initiation is restricted to the relevant mains alarm stages or decoupling that blocks CBA. It no longer treats every Class D alarm or CBB-selected decoupling as a request to open the utility main and start an outage sequence.
- Generator-failure recovery now reports utility supply / reset required accurately and continues recording trend samples while waiting. The exclusive recovery path applies only while utility can be restored; with no acceptable utility, acknowledged generators dead-bus pickup and resynchronize instead of remaining dark. Operator-facing bench mode and About text use Isolated / Isolate mode; persisted enum identifiers remain compatible.
- The event-message column has a minimum readable width instead of collapsing to a few characters during initial layout.

- Named-bus communications (CAN, Modbus TCP, SCADALink) run on the engine kernel. Destin topology, Comms page and instructor injects are in the Walmart pack. WW01/WW02 holding registers follow `Data_Protocol_5016.xls` with AL 3184=5016 and Destin 3181/3182/3183; LS6 follows B37914 protocol 5300. BEC `CURR_*` / `LINE_VOLTAGE_*` / `LOAD_VOLTAGE_*` follow M-7651A Table 4 MagPrimary (registers 1800–1814, 1950, 1966) with AL unit ID 1 — not the Weintek block start 445501. See `docs/releases/Comms-0.53.md`.

## Recovery verification

New Walmart coverage exercises generator protective shutdown during curtailment, utility restoration, fault removal without reset, and resumed generator supply after manual acknowledgment. Isolate recovery after both generators trip still dead-bus pickups 52-GT once the Class F STOP/reset sequence finishes; the exclusive failsafe-to-utility path no longer leaves the store dark. Publix coverage now also exercises failure while isolated with unacceptable utility, restoration when utility becomes acceptable, manual-reset retention, and remaining on utility when Auto is selected. Existing Publix checks cover Online resumption in 208/480 V and LTP/OTT, UV2 pickup/delay, mains qualification and transfer interlocks. A complete `-Full` regression passed after that isolate-pickup correction.

Sources: Publix REV5 D04/D05; the site's Final Testing Protocol REV15, “Emergency Standby Operation – Failsafe to Utility” and “Loss of Generator when in Isolate Mode”; supplied P2 profiles (UV2 IDs 3006–3011, mains delay 2800, settling 2801); QuickSet exports in `references/site/Publix New Switchgear/Programming Files Publix New Style/SEL FILES/Exported`; SEL instruction manual section 8; user-supplied physical panel photograph.

## Limits

This does not establish full device parity. SEL protection and SELogic are still not fully executed; OUT302 indication remains the existing synchronizing-window approximation. Drawing-specific labels are not established by the settings export alone. Protection paths outside the supported model still need implementation and field/OEM comparison. Woodward and Beckwith ledger scores are unchanged; the Walmart scores do not measure Publix parity.

Distribute the whole `artifacts/0.53` application folder, including `packs`. Copying only the executable omits the site packs.
