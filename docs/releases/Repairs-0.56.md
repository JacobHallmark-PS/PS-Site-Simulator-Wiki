# 0.56 repair record

This release adds Destin 1362 and Edinburg 5809 instructor exercises from the 10 Sep 2026 remote-monitoring exports, Publix home exercises from the 27 May 2026 analog and alarm export, and corrects home-library transfer-scheme selection. Electrical ratings, protection pickups and transfer timers are unchanged. Parity scores are unchanged.

## Findings and corrections

- Downloads CSVs — alarm history 29 May 2025–8 Sep 2026, 24 h of 5 s Utility / G1 / G2 / GT on 8 Sep 2026, and the same four units on 28 Apr 2026 — are the evidence record in [Destin telemetry 0.56](Destin-telemetry-0.56.md). The CD set still wins for sequence of operation. GT analog columns are empty; G2 fuel is empty; values that are not in those files are not invented.
- Home library is the five Destin rows plus five Edinburg 5809 rows from [Edinburg telemetry 0.56](Edinburg-telemetry-0.56.md): overnight 669 kW, LTP load management at 788 kW (Start load management, 52-M stayed closed), 21 Sep 2025 analog collapse at 846 kW (Fail utility; this export has no LOM that day), G1 fail-to-start 14 Jul 2026 (`g1-start`), GGB fail-to-open 23 May 2026 (`g1-ggb-open` / `g2-ggb-open`). Generic 900/950 kW walk-throughs are not listed.
- `ScenarioEntry.LoadManagement` calls `StartLoadManagement()` after the same 75 s healthy-utility cue. Do not map the 8 Sep Edinburg run to Start curtailment — 52-M never opened.
- Fail utility, LMM Run, basin and aggregator exercises use `EventDelayMs` 75000 so the healthy store is visible before the recorded event. Restart exercise re-applies that cue. LMM is not a weekly isolate schedule.
- `ScenarioEntry.Curtailment` calls `StartCurtailment()` when the exercise does not also fail utility.
- `ScenarioLibrary.ModeOf` used exact `"LTP"` / `"STP"`, so `LTP · Walmart 5809 Edinburg` always applied Destin 100 ms CTT. It now matches the scheme prefix.
- `--verify-ui` checks the Destin and Edinburg library rows and the LTP/STP/CTT prefix map.
- Publix home library is a separate `publix-scenario-library.json` (six rows) from [Publix telemetry 0.56](Publix-telemetry-0.56.md): overnight 181 kW, isolated supply at 268 kW (Start Isolate, utility stayed 210 V / 60 Hz), 52-M fail-to-open at 267 kW (`52m-open`), 86 lockout (`sel-trip`), rupture basin, engine failure. The 12:54 LOM/UV/OF cluster is not Fail utility. Store numbers stay off trainee chrome and exercise copy.
- `ScenarioEntry.StartIsolate` / `StartLtp` / `FuelPercent` apply on the Publix plant only. Walmart `ScenarioLibrary.Apply` ignores them. `--verify-publix` checks the six rows and the isolate / 52-M / 86 cues.

## Limits

Idle Auto Active **14353**, return **13260**, 25 s recorded curtailment lead vs 60 s `CurtailmentLeadMs`, GCB close before rated, G1-only crank DC dip, and G2 fuel not exported remain gaps. Default Destin battery 28 V / fuel 80% and 900 kW training peak are unchanged.

Distribute the whole `artifacts/0.56` application folder, including `packs`. Copying only the executable omits the site packs.
