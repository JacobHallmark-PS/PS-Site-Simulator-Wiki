# Edinburg 5809 remote-monitoring exports (0.56)

Supplied 10 Sep 2026 as Downloads CSVs. They are later than the Edinburg CD set, so they may correct observed operating values (store kW, LTP peak-shave path) but they do not replace ratings, devices or sequence of operation in the construction documents.

Do not invent PF, fuel, GT volts, or an LOM id that is not in this alarm export. Do not treat the GT `brk` column as 52-GT.

## Files

8 Sep 2026 00:00:04 → 23:59:59 Central (17336 rows, 5 s).

| File | Role | Bytes | SHA-256 |
|---|---|---|---|
| `C:\Users\Jacob\Downloads\export (1).csv` | Alarm history, 813 rows, 6 May 2025 10:05 CDT → 14 Jul 2026 15:21 CDT | 64569 | `ea04ddeb30439f5fc0dc14d8251d7c8a5251970182d0a68acce4497948d74941` |
| `...\Walmart Supercenter 5809 W-Utility-Variables.csv` | Utility | 2375981 | `2eddfce32e0afdfebd41d7794ee091a204cf4337b4ae6d1a0df111d7d36c00e9` |
| `...\Walmart Supercenter 5809 W-PB1-1 [G1]-Variables.csv` | G1 | 2803290 | `b2570da4acfdee4c0c26cef38f05b8bda3a92d83eba98984267da1d8e3d4e6d6` |
| `...\Walmart Supercenter 5809 W-PB1-2 [G2]-Variables.csv` | G2. `fuellevel` empty on every row | 2802936 | `e09b582cdf6a56458f980aa3d430428c8eded0852d42b49a2e4082738d6e0f91` |
| `...\Walmart Supercenter 5809 W-GT-Variables.csv` | GT `brk` only; `brk=1` on every sample | 1664415 | `674771cd6d4317aedb8d1bf0ec586308e9da84b1895e176fb36a4c390c6af5db` |

21 Sep 2025 00:00:00 → 23:59:59 Central (Windows `(1)` copies, 17277 rows).

| File | Role | Bytes | SHA-256 |
|---|---|---|---|
| `...\Walmart Supercenter 5809 W-Utility-Variables (1).csv` | Utility, collapse day | 2344916 | `483b7e89378fe17f2422aca54135797c3a4dbb32a1aa670f0308cbf3b9846619` |
| `...\Walmart Supercenter 5809 W-PB1-1 [G1]-Variables (1).csv` | G1 | 2826351 | `d2b5bccb23b7564daf3f9516ad88671101ecad42ed8655280048b18c6522d51b` |
| `...\Walmart Supercenter 5809 W-PB1-2 [G2]-Variables (1).csv` | G2. `fuellevel` empty | 2801051 | `eaabc73ca9497cd2fac568e1e0d24014424ebf08bf27f99f5b2fec6662b6ea40` |
| `...\Walmart Supercenter 5809 W-GT-Variables (1).csv` | GT `brk` only; `brk=1` on every sample | 1658751 | `25761e6ff3dbef064dbeb545a16be24371bf4999852fc61a5a19bc7dc7a84fff` |

## Measured plant (8 Sep 2026)

Utility `brk=1` all day, freq 60.00. `pf` and `vab` are 0 on every row. Phase Va 271–279.

- 00:00–06:00: kW avg **669** (582–794), Va avg **277**
- 10:20–10:30 (before peak-shave): kW avg **788** (744–831), Va **275**
- 12:00–18:00: kW avg **857** (786–936)
- Day max **936 kW**

Both generators at rest before 10:30: battery **26.5 / 26.6 V**, `om` flipping **14353** / **13253**. G1 kWh 3090→3280, runhours 43.5→44.1. G2 kWh 2340→2530, runhours 32.9→33.5. Fuel empty on both. Simulator idle AUTO publishes **13253** only.

GT `brk` is 1 on every sample, including overnight with both GCBs open. Do not treat that as 52-GT closed.

## LTP load management 8 Sep 2026 — not isolate

52-M stayed closed and 60 Hz. This is Start load management, not Start curtailment and not Fail utility. Alarm history ends 14 Jul 2026, so this day has no SOE lines.

Trace (5 s bins, Central):

1. 10:30:10 G2 rpm 1329, om **13254**, batt 26.5. G1 om **13206**, batt **21.9 V**
2. 10:30:15 both ~1800 rpm, om **13254**
3. 10:30:25 G2 GCB closes, om **13258**. 10:30:30 G1 GCB closes, 43 kW / 1800 rpm
4. Both GCBs closed **357** samples. G1 **377 kW** avg, G2 **380 kW** avg, combined **760** (max **832**). Utility during that window **30 kW** avg
5. Two utility samples go negative: **−920** at 10:41:20 and **−699** at 10:54:10. The rest of the window is small import. Do not invent a reverse-power pickup from those two points
6. 11:00:25 both GCBs open. 11:00:30–11:05:20 om **13204** at ~1800 rpm, 0 kW
7. 11:05:25 rpm falling, om **13203**. Both stopped by 11:06:00

Home exercise waits **75 s** on the measured 788 kW utility, then **Start load management**.

## Utility collapse 21 Sep 2025 — analog only

16:39:30 utility **850 kW / 60 Hz / 274 V**. 16:39:45 kW, Va and freq are **0**. Pre-event 16:30–16:39: **846 kW** avg.

- Class B on G1 and G2 at **16:39:40**
- G2 GCB 16:39:54; G1 GCB 16:40:05. om includes **13211** (mains emergency) and **13251**
- Utility analog stays 0 until **17:52** (Va returns, kW still 0). GCBs open **17:57:20**. Utility kW **247** at 17:57:30
- Utility `brk` stays 1 on every sample, including while Va/freq are 0
- This alarm export has **no LOM / UV / UF on 21 Sep**. Recorded LOM ids in the file are 6 May, 8 May and 30 May 2025 only
- G2 `{SPN:1384 FMI:31}` / Class F / Red Stop at **16:47:45** (GCB opened ~16:47:45, reclosed 16:49:14). Catalog has PSI **1384 FMI 12** only — FMI 31 is not mapped

Home exercise waits **75 s** on 846 kW, then Fail utility. SOE gets Class B on G1 and G2 only. Do not add Destin LOM / UV / UF strings, and do not inject the unmapped 16:47 DTC.

## Other alarm facts

- No Load Shed id 270 in this export
- Utility Start Signal id **116**: 6–8 May and 30 May 2025 only, next to LOM
- Attempted Fail To Start id **372**: G1-heavy (28 rows). Cleanest recent pair is 14 Jul 2026 09:50–12:52 on G1. 12 May 2026 is commissioning mixed with Relay Trip
- GGB Fail To Open id **347** on G1 and G2 at 23 May 2026 11:30:54, with fail-to-start 5 s later. Catalog `g1-ggb-open` / `g2-ggb-open`
- Aggregator Communication Failure id **254**: 6 May 2025, 4 Jun 2025, 12 May 2026 — commissioning / comms-stale clusters. Destin already has the `hmi-rj45` exercise
- 12 May 2026 has 18 Relay Trip asserts. Commissioning day; not a home exercise

## Modeling gaps (recorded, not filled)

- Utility `pf` and `vab` are 0 on both analog days. Simulator PF stays 0.9
- G1 and G2 `fuellevel` empty. Do not invent fuel
- GT analog columns empty except `brk`, and `brk` never changes. Do not use it as 52-GT
- 8 Sep load-management day has no alarm rows (history ends 14 Jul 2026)
- 21 Sep analog is a collapse; 52-M `brk` never opened and LOM/UV/UF are absent that day
- `{SPN:1384 FMI:31}` is not in the PSI catalog (1384 FMI 12 is)
- Default Edinburg battery 28 V / fuel 80% unchanged. Recorded rest battery 26.5 / 26.6 V is instructor input if needed
- Two 8 Sep utility export spikes are unresolved meter samples, not a settings value
