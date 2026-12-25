# Woodward build 0.35

## Walmart 5809 as a second executable profile

The Edinburg commissioning set in `references/site/WalMart 5809 - 102181 Edinburg TX` is now compared against the Destin runtime. Current LTP as-left files are `Commissioning-As Built/LTP _conversion/LTP AL files 5-13-2026/` (G1/G2 AL 5-12-2026 and LS6 AF 5-12-2026). Destin remains the installed plant.

| Item | Destin 1362 | Edinburg 5809 LTP AL |
|---|---|---|
| Generator kW / kvar | 625 / 469 | 650 / 487.5 |
| LS6 System A kW | 1250 | 1300 |
| LS6 3470 response | 0.09 s | 0.12 s |
| Load SP1 / SP2 | 20 / 100 | 20 / 250 |
| Load SP maximum | 86.4% | 93% |
| Analog AI2 | Linear (fuel) | Off |
| LDSS 12930 / 15026 | Forced False | Forced False |
| Flag 3 (96.03) | Forced False | Live: (12.04 AND 12.05) OR 96.12 |

Applying the 5809 G1 file changes only that machine to 650 kW. Compiling the 5809 LS6 file changes System A to 1300 kW and both LS6 synchronizer stable times to 120 ms. The May 5.7.25 G1 as-left still had import SP2 at 600 kW; the LTP conversion lowered it to 250 kW.

## Load management vs LDSS

5809 “load management” in this package is Long-Term Parallel import control, not easYgen LD-start/stop. IOP reserve-power setpoints are filled in, but 12930 and 15026 remain Forced False on both sites. The live difference is Flag 3: when SCS is Online and MSS is Baseload, 5809 selects load setpoint 2 (250 kW import). Destin forces that flag false, so the same door state stays on setpoint 1.

`data/walmart-5809/site-wiring.json` carries Edinburg identity and the same retail LS6 DI1/DI5/DI8 map as Destin. GEN1 analogInputs is empty because the LTP as-left AI2 type is Off (the 4–20 mA fuel conversion file is incomplete). Applying the 5809 G1 file onto Destin wiring latches DI11 as Class F low coolant; Destin uses that terminal only on GEN2 for rupture basin. CDSet and ECC PDFs were not text-extracted; the map follows the Destin retail I/O family and the 4PMLG4E lineup, not a newly traced wire list.

## Remaining 5809-specific work

The Beckwith note `JUMP PR-TB3 AND PR-TB4 FOR LTP` is hardware, not yet a loaded profile. Destin UI still presents the 100 ms CTT path. Shipped ECC is the NATGAS drawing while the as-left start/stop mode remains Diesel. HMI `.cd31` and the TCC PDF are not imported. LDSS stays unimplemented until a site file actually enables 12930.

## Parity progress

**Woodward parity progress: 68.00%.** Cross-site configuration validation moves from 0.50 to 0.75. No 0.75 item is raised to 1.00.

Executable: `artifacts/0.35/PS-Site-Simulator.exe`  
SHA-256: `4A52F560B19A56C8BE60EEB886A86006E0D023007CD7577986A7679487BC00D2`
