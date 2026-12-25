# easYgen active power mismatch — build 0.23

Audit of GEN1 AL and P1 monitoring selected the densest On-but-unimplemented power path: generator and mains active-power mismatch, plus a trivial GGB fail-to-open bind.

## Choice and why

| Candidate | Site | Decision |
|---|---|---|
| **2920 Gen act.pwr mismatch** | **On**, Class B, 5%, 30 s → **06.29** | Implemented |
| **2930 Mns act.pwr mismatch** | **On**, Class B, 5%, 100 s, Always → **07.16** | Implemented |
| Mains import/export 3200… | **Off** | Skipped (same plant power path, not enabled) |
| Mains PF lagging/leading | **Off** | Skipped |
| **08.35 GGB fail-to-open** | Unused by equations | Trivial instructor mirror of 08.34 |

Site load bank 1 is **Import** at 20 kW (5526/5520); mains rated power 1748 = 625 kW; gen rated 1752 = 625 kW.

## Implemented behavior

| Path | Runtime |
|---|---|
| 2920 On + `Regulator.PowerControl` | \|gen kW − `ActiveTarget`\| / Pn ≥ 2925 for 2923 → latch **06.29** |
| 2920 Off or no power control | Inactive |
| 2930 On + PowerControl + Import/Export bank | \|UtilityKw (or −UtilityKw for Export) − load setpoint\| / Pmains ≥ 2935 for 2933 → latch **07.16** |
| Steady / non-Import-Export | Inactive |
| Utility/MCB not paralleled | Unresolved (honest) |
| 2936 Enabled gate | Honored |
| Fixed 0.5% hysteresis | Pickup hold before delay reset |
| 08.35 | `GgbFailToOpen` Conditions bit |

Does not feed 07.25 decoupling (Class B warning path). Import/export limit stages and mains PF remain Off/unimplemented.

## Instructor

Setup → Conditions: freeze speed bias / raise load for import error; override gen kW target for 06.29; **GGB fail to open (08.35)**.

## Remaining limits

- Exact firmware hysteresis value (manual names it; no discrete hyst parameter in this bank).
- Import/export power stages and mains PF when turned On.
- LS6 ownership, QV/FRT/VDE, LDSS, physical breaker attempt counters.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md).
