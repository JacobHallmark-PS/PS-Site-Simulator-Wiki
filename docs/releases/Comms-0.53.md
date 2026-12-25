# 0.53 — Real communications kernel (Walmart Destin)

Engine named buses carry CAN, Modbus TCP and SCADALink wireless I/O frames. Walmart 1362 mounts a Comms page at Site index 17. Publix has no Comms page; CAT remains hardwired.

Clock timestamps stay milliseconds on the existing 1 ms tick. Nanosecond stamps and reverse-step are not in this kernel.

## Sources

- AL `AL_LS6_28MAY25` / compiled `logic-program.json`: TPDO1 **9600 = 385 (`0x181`)**, protocol **8962 = 65000**, event timer **9604 = 20 ms**. GEN1/GEN2 the same TPDO has the disable bit (9600 unavailable). Load-share **9920 = "5xx Hex"**, **9921 = 0.1 s**, **9924 = CAN**, node-IDs **8950** GEN1 = 1 / GEN2 = 2. Modbus protocol number **3184** is **5016** on GEN1/GEN2 and **5300** on LS6. Destin exponents **3181 = 3**, **3182 = 0**, **3183 = 0** on those three devices.
- Monitoring workbook Network Info: HMI `172.16.80.201`, WW01 `172.16.1.1` protocol **5016**, WW02 `172.16.1.2` protocol **5016**, LS6 `172.16.2.41` protocol **5300**, BEC `172.16.40.1` protocol **Custom**. Columns F/G (`400001` / `401001` / `445001` / `445501`) are the Weintek device-block starts, not Woodward visualization addresses. WW03 is listed as optional/template; the one-line is two generators, so WW03 is omitted.
- Woodward `Data_Protocol_5016.xls` (and P1 manual 37580A §9.2.13): visualization holding-register map used on WW01/WW02. `Data_Protocol_5010.xls` is the 5010 predecessor; `Data_Protocol_5003.xls` is the multiplexed visualization CAN/Modbus telegram, not the AL 9920 load-share 5xx path. LS6 registers come from LS-6XT B37914 §9.3.1 protocol 5300 (no 5300 workbook was supplied).
- Beckwith `M-7679-M-7651A-MODBUS.pdf` Rev. 15 Table 4 (metering): one-based MagPrimary current 1800–1805 and Y-side voltage 1808–1813; Z-side Vs/V4/V5 at 1814, 1950, 1966. Device I.D. 339 for M-7651A. FC 03 = 04. Max 128 registers per read.
- Recovered EBPro macros (`data/walmart-1362/hmi/macro-*.txt`): tag names such as `GEN_VALs_PWR_W`, `AVE_GEN_*` (GetData count 1 + `SWAPW` on the 32-bit objects), `Digital_IO_Ext_DI_*`, `TTL_Engine_Hours_j1939`. Per-tag Weintek numeric fields were not recovered; tags bind by 5016/5300 description. Beckwith `CURR_A` / `LINE_VOLTAGE_*` / `LOAD_VOLTAGE_*` bind by those names to M-7651A Table 4 MagPrimary registers (no SWAPW in macro-2675882).
- Destin AL `M7651A_AL_28MAY25`: **MODBUS ADDRESS = 1**, **MODBUS IP PORT = 502**, **PHCTRATIO.I = 800**, **PHPTRATIO.V = 1**, **NOMVOLT = 120**, **NOMCURR = 5**, **VTCONFIG = Wye**. BEC Modbus TCP unit ID is that AL address. easYgen unit ID is still the 0xFF placeholder.
- Drawing **200V-A0002113** (`E200V-A0002113 - Wireless Load Shed`): RIO900 TX/RX, DI-ESD-M (2 DI), DO-ESD-R (2 DO), LSR-1…6 on the standard box. Destin plant demand models **Load Shed 1 and 2 only** (LS6 Ext DO1/DO3 → IKD R01/R03 → CR7/CR8). LSR-3…6 are not consumers on this store. The weekly report says wireless load shed was installed; commissioning report row “Complete all load shed schemes, and customer BMS integration *if applicable*” is **N/A**. Installed equipment and verified test coverage are separate facts.
- AAS interconnect: `[SG-EE] - 200V-A0029058 - WM FY23 - AAS - 4PMLG4S.pdf`, PDF page 41 / sheet 115 (revision A, 2023-03-01): CR7 contact 6-4 feeds TX-ITB 3 to DI 1-A; DI 1-B returns via TX-ITB 4. CR8 contact 6-4 feeds TX-ITB 5 to DI 1-C; DI 1-D returns via TX-ITB 6. Input 2 is expressly marked provisional. The standard wireless drawing is revision B dated 2020-10-19.
- The mockup PGN `0x18F0040` and a generic IN1–IN4 / OUT1–OUT4 grid are not site evidence and are not on the buses.

## Bindings used on the wire

PDU start addresses are the spreadsheet / B37914 **Modbus-Address** column (manual Start addr (*1) without the leading 4). AL 3181=3 means int16 power is W × 10³, i.e. kilowatts in the register.

| Tag | Device | Address | Size | Scale |
|---|---|---|---|---|
| `GEN_VALs_PWR_W` | WW01/WW02 | 50010 | int16 | 3181 (Destin: kW in register → HMI watts) |
| `GEN_VALs_V_L1_L2` / `_L2_L3` / `_L3_L1` | WW01/WW02 | 50013–50015 | int16 | 3182 |
| `GEN_VALs_PF_Raw` | WW01/WW02 | 50012 | int16 | ×1000 |
| `AVE_GEN_WYE_VLTGE` | WW01/WW02 | 50416 | uint32 | ×0.1 V |
| `AVE_GEN_DLTA_VLTGE` | WW01/WW02 | 50418 | uint32 | ×0.1 V |
| `AVE_GEN_CURR` | WW01/WW02 | 50422 | uint32 | ×0.001 A |
| `SYS_VALs_Oil_Temp_1_C_Raw` | WW01/WW02 | 50204 | int16 | ×0.1 °C (SPN 175) |
| `TTL_Engine_Hours_j1939` | WW01/WW02 | 50532 | uint32 | ×1 h (SPN 247) |
| GCS DI 2/3/4 | WW01/WW02 | 50139 | bits | 4000h / 2000h / 1000h |
| Ext DI 2–6 | WW01 | 50141 | bits | 0002h–0020h |
| Alarm class A–F latched | WW01/WW02 | 50114 | bits | 0001h–0020h |
| `LS_SYS_B_VLTG_L1_L2` / `_L2_L3` / `_L3_L1` | LS6 | 50033–50035 | int16 | 3182 |
| `CURR_A` / `_B` / `_C` | BEC | 1800 / 1802 / 1804 | uint32 LSW,HSW | 1 A primary |
| `LINE_VOLTAGE_A` / `_B` / `_C` | BEC | 1808 / 1810 / 1812 | uint32 LSW,HSW | 1 V Y-side MagPrimary |
| `LOAD_VOLTAGE_A` / `_B` / `_C` | BEC | 1814 / 1950 / 1966 | uint32 LSW,HSW | 1 V Z-side Vs / V4 / V5 MagPrimary |

BEC addresses are one-based Table 4 rows from `M-7679-M-7651A-MODBUS.pdf` Rev. 15 (PDF page 889). MagPrimary is secondary × AL `PHPTRATIO.V` (Destin = 1), so LINE is ~120 V with the drawing 277:120 VT — not 480 V bus or sequential Weintek block `445501`. Register 1815's extracted scale column reads 100; that row is the high word of the 1 V Vs MagPrimary pair and is encoded as scale 1 V. Demand MagPrimary1 points 5251–5262 are not used.

`SYS_VALs_GEN_State_Display` has no 5016 row in the workbook and is not polled. The generator-tile caption still uses the controller state code.

## Live path

`ICommsSite` binds Destin publishers from `src/packs/walmart/WalmartComms.cs`. An unbound engine emits no Destin frames.

- **CAN1 CANopen:** LS6 TPDO1 0x181 at 20 ms (Ext DO1 = Load Shed 1, Ext DO3 = Load Shed 2). IKD1-1 discrete inputs carry AASB SCS/MSS/SDS; both easYgens receive that image, and WW01 Modbus Ext DI tags reflect it. The IKD1-1 transmit COB-ID is **not in the compiled AL extract**; `0x190` is an unresolved handle so the live path can exist, named in the decoder. Load-share kW/kvar travel as CAN frames on `0x500 + node-ID`. `SharePathUp` is only the transmit gate. Receivers decode the captured payload into the 9921 mailbox; CRC, no-ACK, or node drop leaves the last sample until 3 periods elapse. The 8-byte packing (LE int16 ×10 kW/kvar, rated kW/kvar) is **uncited** — it is not protocol 5003.
- **Modbus TCP:** HMI master polls WW01 / WW02 / LS6 / BEC using serialized MBAP/PDU bytes. easYgen unit ID is not in the 5016/5300 tables; those captures use `0xFF` as the Modbus TCP unused-gateway placeholder. BEC uses AL **MODBUS ADDRESS = 1**. Site HMI meters for bound tags read the decoded client image only; missing bindings display as unavailable. Timeout or illegal function leaves that slave OFFLINE; last-good values remain until a successful poll.
- **SCADALink:** LS6 TPDO → IKD DO → RIO900 hop → store LSR-1 / LSR-2. TX emits on input change (and the initial prime); RX is a separate event. Missed update or weak signal holds last DO. Radio RSSI and link-quality percentages are not on the drawings and are not shown as measured values.

J1939 transport, CANopen SDO, full IKD analog map, Red Lion CSMSTRLE/SX and Digi are out of this slice. Engine hours reach the HMI as Modbus `TTL_Engine_Hours_j1939`. Generator-page frequency, RPM, oil pressure, coolant, biases, kvar and the three-phase Va/Aa lines still read Plant; they have no recovered EBPro tags in this slice. 5809 still reuses the Destin workbook map until a 5809 Network Info sheet is recovered.

## Chrome

Comms is the last Walmart Site tab (index 17) so `--verify-ui` pages 0–16 stay valid. Header chips report per-bus Online / error counts. Chart overlay cards appear only after a spike on that chart is selected (or that bus's decode is paused). Instructor Communications expander sits under Clock and does not replace Utility / Load / Faults. Capture, pause decode, step frame, CRC / no-ACK, Modbus timeout / illegal function, link down, weak signal and missed update inject onto the Destin buses.

Capability token `comms-stack` is required by the Walmart pack.

No Woodward or Beckwith parity score is increased. Version stays 0.53.
