# EGCP-2 parity acceptance record

Target: PowerSecure-faced EGCP-2, user identity 8406-123 Rev C. Installed firmware unknown. Updated 2026-09-20. No claim of 100% parity.

| Capability | Implemented / evidence | Remaining acceptance work |
|---|---|---|
| Physical face | Photo-based PowerSecure colors, two LCDs, 19 keys; LCD uses reconstructed GCP LCD 7×9 raster; keys use reconstructed 32×24 glyphs from the HMI CHM 43×29 4-bit bitmaps | Dimensional comparison at matching perspective; physical-panel font/icon comparison; original FON/CHM not shipped |
| Password entry | Worksheet 1112/2307; video UP/RIGHT 2307 trace | Other access-level mappings; left/backspace and digit boundary traces |
| Menu selection | Video top list, item prefixes, block cursor and value footer | Every conditional menu and selection/scroll boundary |
| Saved network address | Video value commit changes left Unit | Hardware traces across all supported revisions |
| Configuration | 197 worksheet entries, 10 groups, four separate profiles | Worksheet out-of-range values and unavailable calibration reconciliation |
| Memory | ENTER persists; ESC discards; profile retention and restore | Physical power-loss behavior during edit/write, factory-reset behavior |
| Basic start inhibition | Configuration-only open value screen; speed/frequency, MPU tooth-count, rated power and PT secondary-voltage checks (26174 p.74); group # markers and Program Config Error screen (p.73); correction/ESC/restore coverage; pound-sign config error suppresses alarm/shutdown execution | Resolve CT/kVA equation typography; exact check invocation/latching and downloaded-setpoint commitment |
| Status routing | Manual left/right independence and nine status keys; MAINS/GEN `--` / `+-` / `++` from in-spec then GEN/MAINS STABLE DLY; engine OFF/PREGLOW/CRANK/RUN/COOLDOWN/SPINDOWN/RETRY; AUTO/MAN plus DROOP/ISOCHRONOUS/BASELOAD; KW-Hrs (MW-Hrs above 10 000) and run-time from 0, retained in memory; GEN/I/O/SYNC/ATS use plant voltages, DI1–3/8–9/11–12, DO3–5/11; unwired I/O reads 0 | Exact OEM field widths; SET DATE/TIME remain unavailable so ENGINE MM-DD stays `-- --`; process input and LON |
| Alarms | 16 entries, selection, silence/acknowledge/remove, hard shutdown; DI11/DI12 re-trigger while latched; battery/oil/temp pickups per 26174 arming; pound-sign config error suppresses alarm/shutdown execution | Oil/temp sender curves and calibration; exact MM-DD timestamps until SET DATE is known |
| Transfer and synchronization | Auto LOM → dead-bus close; return uses Mains Parallel, Soft Transfer, STABLE delays, SYNC MODE RUN/CHECK/PERMISSIVE, DWELL TIME; CHECK MAINS BREAKER via DI8/DI9; CLOSE ATTEMPTS / RECLOSE DELAY lock out with Sync reclose; G30 H1/H2/H3 trip from VO4/VO5/VO6; 25-1/25-2 gate close; bulletin Mains Trip and Gen Close fuses isolate those coils | PLC ladder; physical aux travel; I2/V2/3I0 remain 0 on the balanced plant |
| Backlight | Manual 300 s / >50 RPM / battery <9 V | Physical timing and contrast comparison |
| G30 frequency protection | Original 5.90 XML pickups and delays; underfrequency 1–3 reset 2 s, overfrequency 1–3 reset 0.5 s; block feeds comparator then timer per GEK-113380B figure 5-99; balanced-plant underfrequency current fallback with source disconnection checks; 60 direct XML comparisons; overfrequency equality correction passes 15 isolated checks, rebuilt-pack verification and the combined 25-suite full regression | Independent VT/CT signal availability, waveform/physical traces and overfrequency source selection; other protection timers and group-change semantics need separate review |
| Instructor clock | Clock display and paused manual advance corrected | Reverse electrical cycle stepping remains a shared-kernel follow-on |
| Engine sequence | Start Sequencing Disabled: DO4 fuel/run-stop to ER-7; idle then rated from Engine Control; Test Engine does not close the generator | PLC/ECM crank path unwired; Preglow/Crank must stay off |
| Load and reactive control | Isolated supply uses store load; parallel uses BASE LOAD / UNLOAD TIME / UNLOAD TRIP; PF from PF REF | Process/voltage/speed bias PID, droop, and measured I/O |
| Site communications | HMI 1.0 DDE item names reconstructed (Front Panel.Line.0–3 left, 4–7 right, 19 buttons, MSM overview); no wire protocol | Servlink Server 1.58.3 / LON attach, PLC/HMI source behavior and fault traces |

Known source conflicts: LOM ACTION DELAY 120 vs printed 0.1–30 s; AUTO SEQUENCE DELAY 120 vs 1–100; PROCESS LOW LMT 3 vs 4–20; new C15 calibration offsets outside printed ranges. These are preserved, not silently corrected. Hardware identity alone cannot resolve firmware-dependent ranges.

Validation must compare key/input sequences and resulting LCDs, outputs and timing against the target controller or authoritative traces. Passing simulator tests establishes internal behavior only. The supplied video is evidence for its observed navigation; its software identifier is not assigned to the user's controller.
