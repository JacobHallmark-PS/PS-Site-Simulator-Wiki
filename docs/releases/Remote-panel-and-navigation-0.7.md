# RP1 and navigation — build 0.7

## Where to find things

| Group | Pages |
|---|---|
| Site | Site HMI, One-line, Trends |
| Equipment | RP-3000XT, easYgen 3500XT, Beckwith M-7651A |
| Diagnostics | Synchronizing, Protection, Transfer status, Woodward logic, Beckwith logic |
| Setup | Conditions, Controller files, As-left settings |

Each group remembers its last page. Changing pages preserves the running exercise, controller menu positions and pending panel edits. The instructor controls and sequence of events remain available. Generator file inspection, application and restore controls are now under **Setup → Controller files**, with a link from the generator panel. Generator selection stays synchronized between these two pages.

## RP-3000XT operation

Open **Equipment → RP-3000XT**. RP1 initially displays the LS6. Its blue LCD areas are touch keys. The Home button at upper left returns to the connected controller's home display. The bottom-left arrow returns to the device-selection screen; select LS6, GEN1 or GEN2 there.

The local and remote generator panels use the same menu, selection, access level, pending edit and controller data. Remote generator mode, engine, breaker and acknowledge commands use the existing generator controls and their permissives. Switching the remote device does not reset either controller or the site.

The LS6 configuration menus contain **1,526 parameters** parsed from `AL_LS6_28MAY25.wset`, which identifies `LS612XTP1 2.11-0_51650`. Its status menu follows the LS6 structure: Counters, Measured values, Diagnostic, Synchroscope and Multi-unit. It does not use the generator's engine/setpoint menu tree. The implemented views include System A/B voltage and frequency, current, power, power factor, customer-bus load, breaker positions, customer analog screens, logic variables, supported status and event pages, and the synchronizer.

The selected controller's Remote Panel LogicsManager functions govern access: Off takes precedence over Annunciator, then Full. Unresolved control permissions inhibit remote changes. The supplied LS6 file selects Full; its remote Off and Annunciator expressions are false. Local generator-panel operation remains separate from remote permission.

The device list displays Ethernet A addresses from the files: LS6 `172.16.2.41`, GEN1 `172.16.1.1` and GEN2 `172.16.1.2`. These are labels for simulated devices. No network discovery or equipment connection occurs. The gear's installed RP IP address and its saved network preferences were not recovered.

The RP Settings page supports a session-only auto-connect-to-last-device preference with a 1–120 second delay. The cleaning control blocks touchscreen input for 15 real seconds, including while the exercise is paused or accelerated. Returning from cleaning restores the prior RP page.

## Limits of this panel implementation

- LS6 setting values are viewable, but writes and manual breaker operation are not implemented. MAN is disabled; the transfer engine continues its existing automatic behavior.
- LS6 acknowledgement resets the implemented synchronization/load-shed targets. It does not clear Beckwith targets or a mechanically tripped breaker, and it does not implement every LS6 firmware alarm's reset behavior. Use the existing switchgear reset where the exercise requires it.
- Some diagnostic pages, counters, complete alarm listings, measurement display options, phase imbalance and firmware-specific screen details remain incomplete. Unavailable pages say so. System B power and current come from the existing plant model; exact LS6 external measurement routing and all power-sign settings are not reproduced.
- The RP shell is drawn in WPF; it is not vendor firmware. Device icons, fonts and some spacing differ. It uses the reference layouts described below. Exact release-2 firmware and the installed RP application configuration were unavailable, so pixel-for-pixel equivalence is not claimed.
- Only the three loaded site devices appear. Address editing, subnet discovery, link faults, startup timing, audible feedback, first-device auto-connect and persistence of RP preferences are not simulated. The settings page intentionally exposes only implemented behavior.
- Controller file replacements and panel edits remain session-only, as in build 0.6. Earlier behavior/protection limitations still apply.

## Reference basis

The supplied `RP tag.jpg` identifies RP1 as **8446-1068, revision A**, serial 23124726. The site drawing and settings provide the controller identities and associated measurements.

The [Woodward RP specification 37594E](https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/37594_E.pdf) identifies 8446-1068 as the touchscreen model supporting both easYgen and LS6. It refers to manual 37928 for this release; that manual was not available from the download endpoint during this work.

The accessible [Woodward RP manual 37593B](https://www.woodward.com/products/publication-asset/37593/) supplies the BASE/device-list arrangement, touch-key mapping, shared remote display behavior and cleaning/settings interaction. It covers an earlier RP revision. The LS6-specific toolbar, home layout and menu structure were compared with Woodward manual **B37914 revision A**, pages 81–85 and its status descriptions, obtained as a [distributor-hosted copy of the Woodward manual](https://eshop.kuhse.de/media/products/LS-5%20%7C%20LS-6/Manual_EN_B37914_TM_LS-612XT-P1_A.pdf).

## Verification

The Windows checks exercise actual RP touchscreen targets, Home, device selection, shared generator state, LS6 imported settings and menu paths, access-mode precedence, isolated LS6 acknowledgement, cleaning timeout, grouped navigation and generator selection in Controller files. The existing HMI, Woodward, Beckwith and protection UI checks remain in the same run. Normal and 1100 × 740 window layouts were rendered and inspected. The eight existing model suites cover 125 regression cases.

Render commands keep the earlier page numbers for reproducibility. RP1 is page 12 and Controller files is page 13. `--render image.png remote 12`, `remote-menu 12` and `remote-list 12` produce RP reference views. Add `compact` as the last argument to render the minimum window size.
