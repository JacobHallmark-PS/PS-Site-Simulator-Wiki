# Cabinet doors — build 0.25

Operators stand in front of AASB Section 2 and GCC doors drawn from the site elevations (AAS D04 / D04.1, ECC D04), not from drawing callout letters.

## AASB Section 2 (2A / 2B)

Layout matches door-mount devices left-to-right:

| Face / switch | Placard / device | Action |
|---|---|---|
| Beckwith face | M-7651A | Click → Beckwith page |
| RP face | RP-3000XT | Click → RP page (LS-6 / gens) |
| HMI face | Weintek / Maple 9.7" | Click → Site HMI |
| E-stop | EMERGENCY STOP | Plant lockout |
| SDS | SERVICE DISCONNECT SWITCH | CONNECTED / DISCONNECTED |
| ATS Mode | ATS MODE SWITCH | OFF / ON |
| SCS | SYSTEM CONTROL SWITCH | AUTO / OFF / ENGINE RUN / ONLINE |
| MSS | MODE SELECT SWITCH | BASELOAD / LOAD FOLLOW / ISOLATE |
| 52-M | Breaker face on 2B | Status |
| ERMS | ERMS 52-M / 52-GT | Indication |

No “Detail A/F” labels. Device faces look like the mounted hardware; the whole face is the hotspot.

## GCC1 / GCC2 (ECC D04)

| Face / switch | Placard | Action |
|---|---|---|
| easYgen-3500XT face | — | Click → that generator’s panel |
| E-stop | EMERGENCY STOP | Generator DI1 |
| GCS | GENERATOR CONTROL SWITCH | AUTO / OFF / ENGINE RUN |
| 52-G | Status | Aux feedback |

## Wiring (unchanged from 0.24)

Door SCS/MSS/SDS still publish onto WW01 Ext DI; GCS/E-stop use existing `GeneratorControls`. See Cabinet-doors-0.24.md for plant inhibit behavior.

## Remaining gaps

- Full LS6 IKD / ATS Mode relay ownership
- ERMS trip circuits
- Manual 52-M trip/close from the door
- Finer device-face artwork vs photos
