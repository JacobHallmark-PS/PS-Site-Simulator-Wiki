# Publix remote-monitoring exports (0.56)

Supplied 10 Sep 2026 as Downloads CSVs from a commissioning day with a failed isolate. They may correct observed operating values (store kW, isolate path, 52-M fail-to-open) but they do not replace ratings, devices or sequence of operation in the construction documents.

Do not invent a utility collapse from the 12:54 LOM/UV/OF cluster. Analog utility stayed ~210 V / 60 Hz. Do not use fuel 3276.7 — that is a reboot sentinel. Publix has no Comms page; do not add aggregator path faults.

## Files

27 May 2026 Eastern (5 s). Generator and Utility from the variable exports. Alarm history is a separate 556-row pull.

| File | Role | Bytes | SHA-256 |
|---|---|---|---|
| `C:\Users\Jacob\Downloads\export (2).csv` | Alarm history, 556 rows, 16 Apr 2024 → 20 Aug 2026 EDT | 41743 | `eb46f5af27227606fde82b7c87c3b8f0928dd687d48bd7e614088a7ce3c251b8` |
| `...\Publix 2011-Generator-Variables.csv` | Generator | 2648709 | `28d9aec66afb62785a92c87edfc70b736f9f1724bc391a299fca526953608c0a` |
| `...\Publix 2011-Utility-Variables.csv` | Utility | 2227339 | `901737469af643236c3f9631502bd51d61db47dc22a3e6b9533cd32697272e28` |

The variable-file names carry a store number. That number is evidence-file identity only. It does not appear on trainee chrome or exercise copy.

## Measured plant (27 May 2026)

208 V class: Va ~120, Vab ~210. Utility `brk=1` overnight.

- 01:00–06:00: utility **181 kW** avg (148–223.5), PF avg **0.94**, Vab **210**, freq ~60 Hz
- Generator at rest: `brk` 0, rpm 0, battery **26.1 V**, fuel **86.5%**, `om` **13253** only
- 07:00–07:15 (before isolate): utility **268 kW** avg, PF avg **0.95**

## Isolated supply 27 May 2026 — not a utility collapse

Utility Vab stayed **210 V** / **60 Hz** while 52-M was open.

Trace (5 s bins, Eastern):

1. 07:15:13 generator rpm 1218, om **13254**, `brk` 0
2. 07:15:18 rpm 1800, Vab 208
3. 07:15:33 52-G closes, 148 kW
4. 07:15:48 52-M opens. Utility residual ~3.7 kW
5. Isolated paired samples **3749**: generator **267 kW** avg (max **355**). Last isolated pair 13:10:29
6. 07:45:23 generator kW to 0; 07:45:28 52-G opens, om **13204**. Breaker 86 id **12** asserts

Home exercise waits **75 s** on the measured 268 kW utility, then **Start Isolate** — not Fail utility.

## 52-M fail to open 27 May 2026 13:08

Afternoon restart after a stop / easYgen reboot. Analog utility never went to 0 V or 0 Hz.

1. 12:30 still isolated from the morning: generator 267 kW, fuel **74%** then **72.5%**
2. 12:36–12:42 unload, 52-G open, engine stop
3. 12:43 Controls In Manual; 12:45 Aggregator Communication Failure
4. 12:54 LOM / UV1 / UV2 / OF1 / OF2 / Power Supply / Class B / Syst Update sit next to Aggregator Comms Loss and EG Reboot. Utility analog stays **210 V / 60 Hz**. Fuel prints **3276.7** then **10** then returns **72.5%** — treat 3276.7 as stale
5. 13:07 restart. 13:08:09 52-G closes
6. 13:08:29–13:08:39 **Utility Breaker Fail To Open** id **16** and Class B (10 s). Utility `brk` still 1 at 260.9 kW
7. 13:09:04 52-M opens. 13:10:34 52-G opens. Stop 13:15:39

Home exercise waits **75 s** on 267 kW / 0.94 PF / 72.5% fuel, then Start Isolate with **52-M fails to open**. Recorded alarms go to SOE: Utility Breaker Fail To Open, Class B. Do not map the 12:54 cluster to Fail utility.

## 86 lockout 27 May 2026 07:45

Breaker 86 id **12** asserted 07:45:28, cleared 12:34:49. Maps to Publix `SelTrip`. Home exercise waits **75 s** on the 268 kW utility, then the SEL trip contact.

## Other alarm facts

- Rupture Basin id **94** — 62 events. Contact-only exercise; no analog on those dates.
- Engine Failure id **42** with Onboard Breaker Trip id **428** and Class D id **28** on 16 Apr 2024. No analog that day. Maps to `EngineFault`.
- E-STOP id **44** and Remote Service Disconnect id **427** are in the same April 2024 cluster. Not separate home rows.
- Generator Breaker Fail To Open id **16** — 2 events, 16 Apr 2024. Not a home row.
- Low Fuel id **60** at 12:56 lasted ~20 s beside the reboot. Analog fuel after the window is **72.5%**. Do not inject Low Fuel.

## Modeling gaps (recorded, not filled)

- 12:54 LOM / UV / OF with live 210 V / 60 Hz analog is a stale/reboot cluster, not a source collapse.
- Fuel 3276.7 and the brief 10% / 7.8% prints are not used.
- Aggregator Communication Failure, EG Reboot, Syst Update EasyGen, Controls In Manual and Power Supply Input have no Publix comms page or reboot model.
- Class F / Shutdown Malfunction pairs recur on other dates with no analog. Not mapped to a fabricated electrical collapse.
- Idle `om` 14353 vs 13253 after the afternoon stop: gap. Simulator idle publishes **13253** on the overnight rest samples.
- Default Publix fuel 75% is unchanged except on exercises that have a measured percent.
- Isolation lead in the recording (crank 07:15:13, 52-M open 07:15:48) is shorter than the trainer Start Isolate sequence. CD set / P2 timers still own the model.
