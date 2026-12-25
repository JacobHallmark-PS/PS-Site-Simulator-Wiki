# Destin 1362 remote-monitoring exports (0.56)

Supplied 10 Sep 2026 as Downloads CSVs. They are later than the Destin CD set, so they may correct observed operating values (store kW, LMM path, LOM load) but they do not replace ratings, devices or sequence of operation in the construction documents.

Do not invent GT volts, G2 fuel, or alarm-id → HMI-tag maps that are not in the EBPro project.

## Files

8 Sep 2026 01:00:04 → 9 Sep 2026 00:59:59 Eastern (17280 rows, 5 s). Utility / G1 / GT from the first drop; G2 from the second.

| File | Role | Bytes | SHA-256 |
|---|---|---|---|
| `C:\Users\Jacob\Downloads\export.csv` | Alarm history, 1464 rows, 29 May 2025 16:02 EDT → 8 Sep 2026 09:20 EDT | 120248 | `d32e086b3e6c6f905257a644cb0352ecb5650d0f77a3155934b99705c0ac4e44` |
| `...\Walmart Supercenter 1362 W-Utility-Variables.csv` | Utility | 2905119 | `f5f0109f4e329dc6c362a12c36172f18fce699ade0fcf22e695b7aa207aa5764` |
| `...\Walmart Supercenter 1362 W-PB1-1 [G1]-Variables.csv` | G1 | 2859318 | `4a442d9890a33228761534e18e59ffafaff003067bdbe33784763d7f50ccbe44` |
| `...\Walmart Supercenter 1362 W-PB1-2 [G2]-Variables.csv` | G2 (same 8 Sep window). `fuellevel` empty on every row | 2793244 | `36e780755392007a374892a9cc0564a99f9d13a99f1147e01b7f648c3dc5b775` |
| `...\Walmart Supercenter 1362 W-GT-Variables.csv` | GT `brk` only | 1659039 | `b20eb3d6001ef45bb083f621d803c9bf98fdec6b58b61d266bd28b1ab6b00c59` |

28 Apr 2026 01:00:01 → 29 Apr 2026 00:59:55 Eastern (Windows `(1)` copies). Utility 17260 rows.

| File | Role | Bytes | SHA-256 |
|---|---|---|---|
| `...\Walmart Supercenter 1362 W-Utility-Variables (1).csv` | Utility, LOM day | 2651501 | `24cae9f3bf62b288e0c572d41670f860d432eb77ca85e974c9657034dae392a9` |
| `...\Walmart Supercenter 1362 W-PB1-1 [G1]-Variables (1).csv` | G1 | 3009877 | `c73dd26b087e6481829ca55618981ffa83f89373a875cdedde712de5e87ac3f4` |
| `...\Walmart Supercenter 1362 W-PB1-2 [G2]-Variables (1).csv` | G2. `fuellevel` empty | 2923326 | `4da607f57fbca428249c88c0112739a8e0618863f0013a699670b3eeba414ba8` |
| `...\Walmart Supercenter 1362 W-GT-Variables (1).csv` | GT `brk` only | 1656735 | `979d77573ddc530ca86ee1b165b6acd5b502ff6471913feccc52286dcfedc768` |

## Measured plant (8 Sep 2026)

Utility, `brk=1`:

- 01:00–06:00: kW avg **572** (518–612), PF avg **−0.897**, Vab avg **492**, freq 59.96–60.04
- 08:40–08:50 (before LMM): kW avg **616** (560–653), PF avg **−0.914**
- 12:00–18:00: kW avg **708** (633–785)
- Day max **787 kW**. Simulator default 900 kW remains a training peak.

Both generators at rest before 08:50: battery **26.4 V**, `om` flipping **14353** / **13253**. G1 fuel **72%**, kWh 5290→5400, runhours 32.6→33.2. G2 kWh 5610→5730, runhours 32.8→33.4. G2 `fuellevel` empty. Simulator idle AUTO publishes **13253** only.

## LMM Run 8 Sep 2026 — not a utility collapse

LMM is dispatched from fuel vs electricity prices and other factors. There is no weekly isolate schedule.

Alarms: Utility Start Signal (id **116**), Load Shed (id **270**), Class B (id **26**). No LOM / UV / UF. While 52-M was open, utility Vab stayed **~490 V** / **60 Hz**.

Trace (5 s bins, Eastern):

1. 08:50:14 G1 rpm 1733, om **13206**, batt **22.8 V**
2. 08:50:19 G2 rpm 1761, om **13250**, batt **28.1 V** (no 22.8 V dip on G2 in this export). G2 Load Shed + Class B
3. 08:50:39 Utility Start Signal; **52-M opens** at **482 V / 60.01 Hz**; **52-GT closes**
4. 08:50:44 G1 GCB closes, om **13251**, 1733 rpm / 420 V / 57.8 Hz
5. 08:50:49 G2 GCB closes at 1798 rpm / 479 V / 60 Hz. G1 177 kW
6. Both GCBs closed **357** samples. G1 **231 kW** avg, G2 **230 kW** avg, combined **461** (max **525**). Pre-isolate utility was **616 kW**. Load Shed was asserted; do not invent a shed-group kW from 616−461
7. 09:20:19 G1 om **13260**; 09:20:24 G2 GCB opens, om **13204**
8. 09:20:44 52-M closes; 52-GT opens. 09:20:49 G1 GCB opens. Relay Trip id **50** ~35 s at return
9. Cooldown ~5 min; both back to **13253** by 09:26:04

Home exercise `LMM Run` waits **75 s** on healthy utility, then **Start curtailment** — not Fail utility. Recorded alarms are written to the chrome sequence-of-events list at that instant: Utility Start Signal (id 116), Load Shed (id 270) and Class B (id 26) on G1 and G2. Do not map LMM to `Faults: ["main"]`.

## Utility LOM 28 Apr 2026 — source collapse

This is not an LMM run. 05:38:21 utility freq goes to 0 with 52-M still closed; 05:38:26 52-M open, Vab 0, kW 0. LOM + UV1/UV2 + UF1/UF2 in the alarm history until 12:44:21. 52-M closed 12:50:06 (~6 min after voltage returned).

- Overnight 01:00–05:38: utility **485 kW** avg, |PF| **0.90**, Vab **493**
- Last live utility sample: **482 kW** at 05:38:15
- Isolate: GT closed 05:38:26–12:50:01. G1 GCB 05:38:31–12:49:31, G2 GCB 05:38:36–12:49:36
- Both GCBs closed **5170** samples: G1 **215 kW** avg, G2 **214 kW** avg, combined **429** (max **530**)
- G1 rest battery **26.5 V**, fuel **74%**. G2 rest battery **24.0 V** that morning (min 24.0); fuel empty
- 5 s bins jump from 0 rpm to 1800 rpm; crank is not resolved. om **13211** (mains emergency) then **13251**. Return uses **13205** (mains settling) then **13204**
- G1 kWh 2940→4480, runhours 19.75→27.05; G2 kWh 2930→4480, runhours 19.35→26.6

Home exercise `Destin utility LOM · 28 Apr 2026` waits **75 s** on the measured 482 kW utility, then Fail utility. Recorded alarms go to SOE at that instant: LOM, UV1/UV2, UF1/UF2, Utility Start Signal, Class B. The analog kW that day is now in the `(1)` files. The simulator holds 482 kW; the live isolated supply rose toward 530 kW by midday.

## Other alarm facts

- Repeated LMM-shaped events: Utility Start + Load Shed + Class B ~30 min, Relay Trip on return. Not a calendar schedule.
- Short LOM clusters: 22 Dec 2025 06:51 (~35 s). 30 May 2025 commissioning is mixed with breaker-fail and manual.
- G2 Rupture Basin id **94** only on PB1-2 — catalog `g2-basin`.
- Aggregator Communication Failure id **254** — catalog `hmi-rj45`. Last Crank Low DC 373 + Class F + Amber often sit beside aggregator / Missing 3000XT / CAN members. Do not inject all three as one engine failure.
- Volvo D16 SPN **4334 FMI 4** is the bulk G1 DTC. Catalog `g1-vol-4334-4`.

## Modeling gaps (recorded, not filled)

- GT analog columns empty on both days. Only `brk` is used.
- G2 `fuellevel` empty on both days. Do not invent G2 fuel.
- Idle `om` 14353 vs 13253 on both machines: gap until 10202 vs another SYS_VAL is identified.
- Recorded LMM return used **13260**; simulator synchronizer-with-live-reference publishes **13259**.
- `CurtailmentLeadMs` is 60 s; recorded crank-to-52-M-open was 25 s. CD set still owns the timer.
- G1 closed GCB at 1733 rpm / 420 V / 57.8 Hz on the LMM run. Simulator waits for ready/rated. G2 closed at rated.
- G1 crank battery 26.4 → 22.8 → 28.2 V on 8 Sep is not modeled. G2 on that crank showed 26.4 then 28.1 with no 22.8 sample.
- Combined LMM generator kW 461 vs 616 kW utility. Load Shed was asserted; shed-group kW is not taken from that difference.
- Destin aggregator names (LOM, Utility Start Signal, Load Shed) are logged on the chrome SOE from the alarm history. easYgen Current Alarms still use Woodward names (Mains undervoltage 1, …) when those stages pick up.
- Default Destin battery 28 V / fuel 80% unchanged. 28 Apr G2 rest 24.0 V is instructor input if needed.
- Cooldown ~5 min and LOM qualification ~6 min sit next to `CooldownMs` / `UtilityQualificationMs` 300000. Left alone.
