# Cabinet doors - build 0.26

## Layout and navigation

The AASB and GCC elevations follow the shipped AAS and ECC drawings. Position legends sit immediately above the selector operators, with their engraved plates directly below. Clicking a selector knob advances through the displayed physical positions (including OFF → AUTO → ENGINE RUN).

The cabinet easYgens now share the full controller renderer and hit regions. LCD, softkeys, operating-mode buttons, engine I/O, Home and acknowledge all use the same coordinates and controller state as the enlarged page.

## Door input paths

Source: AAS drawing 200V-A0029058, E117–E120; imported GEN1, GEN2 and LS6 settings.

| Control | Input path |
|---|---|
| AAS E-stop | IKD1-1 DI01, NC terminal state to both easYgens; their external DI01 applies configured polarity, delay and Class F action |
| SCS OFF / ENGINE RUN / ONLINE | IKD1-1 DI02–04 to both easYgens; AUTO opens all three contacts |
| MSS BASELOAD / ISOLATE | IKD1-1 DI05–06 to both easYgens; LOAD FOLLOW opens both contacts |
| Service disconnect | IKD1-1 DI07 to both easYgens; configured Class D action |
| ATS MODE | LS6 DI01; configured polarity, enable and 0.2-second pickup |
| GCC GCS / E-stop | Existing generator DI02/03 and NC DI01 paths |

The seven easYgen external inputs now apply parameters 16000–16064 and their configured descriptions. Pickup timers, Control-class dropout, alarm classes and self-acknowledgment use the same protection machinery as the local inputs. The shipped external input pickup delays are 0.02 seconds. These are evaluated on the existing 20 ms controller scan.

LS6 receives IKD terminal states in addition to its conditioned ATS input, allowing its imported LogicsManager expressions to consume those contacts. BASELOAD no longer enables or changes the instructor's active-power override; the imported controller logic owns normal target selection.

## Verification and remaining limits

Cabinet tests cover both generator consumers, input pickup and recovery, Class F/Class D actions, LS6 ATS timing and flag evaluation, scenario persistence and transfer inhibits. UI verification exercises the cabinet Parameter and Home buttons through the shared geometry.

This is not a declaration of complete device parity. The overall transfer sequence still contains plant-level door interlocks; LS6 free alarms and the complete ATS relay sequence have not all been replaced by settings-driven device execution. ERMS hardware trip-circuit behavior remains unimplemented. CAN transport faults and all unused external input channels are outside this change.
