# Woodward front panel and controller files — 0.4

The Woodward tab replaces the earlier meter card with a native easYgen-3500XT faceplate. It includes three left softkeys, four right softkeys, three bottom softkeys, TEST/STOP/AUTO/MAN, engine Start/Stop, Home and acknowledgement. The screen is drawn at 320 × 240 logical coordinates and scales with the window. It is not a screenshot background or firmware runtime.

## Navigation and display

- Home: voltage-display cycle, two customer screens, Alarm, Parameter and Next Page. Home data follows parameter 4103; the single-line option follows 4129. Customer labels and values use 14895/14897 and their configured AnalogManagers.
- Configuration: the six softkey positions follow the manual's navigation-screen example. Major branches follow the manual tree; remaining hierarchy comes from the loaded parameter paths. A slash inside a caption remains part of the caption. Pages containing both parameters and submenus retain access to their values.
- Value pages: Up/Down selects a value, Enter starts/commits a supported edit, bottom +/− changes it, and Back cancels an uncommitted edit. Read access follows the file's descriptor level. Write access requires the appropriate code level and an implemented behavior binding.
- Status: live generator, utility/bus, engine, counters, manager variables, event history, setpoint and synchroscope displays. Unknown diagnostics show no measurement rather than an invented healthy state.
- Setpoints generator: P/PF and V/f pages show setpoints and actual values. Up/Down changes selection/page. A trim is available only when the regulator is released, the applicable native source passes through its AnalogManager and the relevant instructor override is absent.
- Each generator retains its own menu location. Home returns directly to the main display; Back returns to the preceding menu and selection.
- Simulator access codes 0001 and 0003 follow the documented basic and commissioning defaults. These are simulator codes, not imported site credentials. Level 2/4 challenge calculations, level 5, password changes and access timeout are not implemented.

The manual establishes the main hierarchy and standard navigation patterns. Exact deep-menu softkey order and pagination are not available in every setting record; those pages use a consistent arrangement and parameter-ID ordering. These details, the approximate display font, and specialized screen layouts need a device-by-device walkthrough before navigation can be called fully equivalent. In particular, this release does not claim every screen matches every firmware revision pixel for pixel.

## P1 and P2

The included Walmart GEN1/GEN2 files identify `EG3500XTP1 2.15-0_53422`. The included P2 example identifies `EG3500XTP2 2.12-1_51263` from the supplied Publix 480 V file. Its generator rating is 500 kW and its home data is Generator/Mains. Walmart's P1 rating is 625 kW and its home data is Generator/LSx/GC. File contents determine these differences; the P2 button does not just rename the P1 faceplate.

The firmware folder also contains P1 and P2 update packages, P2 2.15 ToolKit definitions and an earlier P2 manual. The installed ToolKit files were inspected as references. No firmware was installed, no vendor object graph was executed, and no vendor executable or communications component is bundled.

## Loading a controller

1. Select Generator 1 or Generator 2, then Load .wset. The header identifies P1/P2 and the firmware. Loading initially opens a settings view with no live measurements or plant commands.
2. Inspect the file's home display, menus, ratings and parameter values. P2 example opens the supplied example in this same view.
3. Use on this generator compiles the file's LogicManager/AnalogManager definitions and installs them for the selected generator. The simulation restarts and loads that generator's ratings and targets. The other generator and the Walmart wiring/LS6 configuration remain in place.
4. Restore site settings returns both devices to the original Walmart P1 configuration.

The reader supports the supplied ToolKit gzip/JSON `.wset` format. It resolves shared descriptor references, computed values and stored manager structures without deserializing vendor types. Bit/field views do not overwrite their parent packed parameter. Partial files can be inspected but cannot replace a controller; unsupported device families, missing required model parameters, non-60-Hz configuration and a nominal voltage different from the current site bus are rejected before applying.

Applying a controller is not importing a complete site. The current electrical bindings and transfer wiring still describe Walmart 1362. Application-layer differences, alternate breaker ownership, additional generators, switchgear, transformer ratios and other manufacturers require a site definition and additional bindings. Only the previously implemented control paths execute; a successfully parsed file does not establish complete firmware equivalence.

Loaded controller files and front-panel edits are in memory for this run. Scenario JSON currently saves conditions and targets, not controller-file replacements. Keep the original .wset for the next session. Source files remain unchanged.

## Mode controls

MAN permits engine Start/Stop and a GCB request through the existing synchronizer. A manual close cannot bypass source qualification, voltage, slip or phase checks. The GCB opens immediately on a manual open command.

STOP blocks automatic starting. For a running generator, this implementation opens the GCB and starts the existing cooldown; pressing STOP again stops the engine. Complete application-dependent soft unloading is not implemented. TEST runs unloaded. Full configured TEST-with-load and MCB manual control are not implemented. The site HMI displays each generator's selected mode.

## Instructor controls

Clock, Utility & transfer, Customer load, Load shed groups and Faults are separate collapsible sections. Clock, transfer and load start expanded; fault and shed configuration start collapsed. Existing controls and event export remain available.

## References

- Woodward B37580/publication 37998 P1 technical manual, display/menu chapters 4.1 and mode/password descriptions; local current manual covers firmware 2.16.
- [Woodward B37581 P2 technical manual, revision N](https://wss.woodward.com/manuals/PGC/easYgen-3000XT_series/easYgen-3400XT-3500XT-P2/01_Technical_Manuals/B37581_TM_easYgen-3400-3500-XT-P2_N.pdf), PDF pages 147–175 and corresponding operation chapters.
- Supplied faceplate and navigation screenshots; AL GEN1/GEN2/LS6 28 May 2025; Publix 480 V REV9 settings; installed ToolKit and local firmware-folder inventory.

The operating files use earlier firmware revisions than the current manuals. Differences must be resolved with the matching devices and firmware documentation before claiming complete navigation or behavior fidelity.