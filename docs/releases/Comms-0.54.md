# 0.54 — Per-device comms path faults (Walmart Destin)

0.53 added the named-bus kernel (CAN, Modbus TCP, SCADALink). 0.54 makes instructor faults on individual Destin components change the live equipment the way a broken RJ45 or a dead CAN node would. The 0.53 map, IPs and chart overlay cards are unchanged. See `docs/releases/Comms-0.53.md` for the kernel record.

Publix has no Comms page; CAT remains hardwired.

## Path faults (drawing 102850)

IES-AAS-1 is the SCALANCE XB008 on the APS Ethernet. HMI-AAS is `172.16.80.201`. WW01 / WW02 / LS6 / BEC are the four HMI Modbus TCP slaves. CAN carries LS6 TPDO1, IKD1-1 DI, IKD1-2 DI, and load-share 5xx.

| Catalog id | Instructor | Effect |
|---|---|---|
| `hmi-rj45` / `hmi-modbus` | HMI RJ45 / Modbus TCP lost | HMI master cannot poll or write. Every Network lamp OFFLINE. Bound meters and last-good hold. Last remote run/mode bits stay latched in the controllers. Chrome SOE: **Aggregator Comms Loss**. Restore: **Aggregator comms restored**. |
| `ies-aas-1` | IES-AAS-1 SCALANCE lost | Same aggregator path: the switch takes every slave out of reach of the HMI. |
| `ww01-rj45` / `ww02-rj45` / `bec-rj45` | that device Ethernet RJ45 lost | Only that HMI slave goes OFFLINE. Others keep polling. No Aggregator Comms Loss. |
| `ls6-eth-a` | LS6 Ethernet A lost (existing LS-6 catalog row) | LS6 HMI slave times out. LS6 TPDO on CAN still runs. |
| `ww01-can2` / `ww02-can2` | that easYgen CAN2 lost | That node's load-share frames are captured as No-ACK and the 9921 mailbox freezes. HMI Modbus to that easYgen still updates. |
| `ikd-can` | IKD1-1 CAN lost | Drawing 102850/102181 CAN ID 2. LS6 RPDO1 `0x201` / protocol 65000 No-ACK. Both easYgens hold last Ext DI 1–8. Load-shed TPDO still runs. |
| `ikd2-can` | IKD1-2 CAN lost | Drawing 102850/102181 CAN ID 3. LS6 RPDO2 `0x202` / protocol 65001 No-ACK. Both easYgens hold last Ext DI 9–16. |
| `ikd2-ps1` / `ikd2-ps2` / `ikd2-racked` | IKD1-2 I/O | PS1/PS2 DC OK (N.C. Class B Ext DI 14/15) or racked-in (Ext DI 16). Delivered on IKD1-2 CAN. |

Bus-wide injects from 0.53 remain: CAN CRC / no-ACK, Modbus timeout / illegal function, wireless miss / weak. Global Modbus timeout is the HMI still sending with no response, not aggregator loss.

## Remote writes

Commissioning: remote monitoring writes run and mode bits to the local aggregator (HMI); the HMI writes them on to the controllers. Instructor Conditions 04.13 / 04.37 / 04.40 / 04.44 / 04.14 are that write path, not live hardwired contacts. While the HMI master and that slave Ethernet are up, intent is copied into the device. An HMI, SCALANCE, or that easYgen RJ45 drop leaves the last delivered bits latched — releasing the instructor checkbox does not clear them until the path is restored.

Destin compiled logic: FA11 Remote Engine Run is 04.13 ∧ 04.37; FA14 Remote Isolate is 04.13 ∧ 04.40 (delay 0.02 s). Parameter 503 remote control word 1 is the generic Modbus map (40504); Destin visualization is 3184 = 5016. Recovered EBPro macros only `SetData` to `"Local HMI"`. The 5016 write addresses are not invented on the capture bus.

Instructor Start curtailment / Load management / Return are the CD-set remote-controlled transfer commands and use the same aggregator path. They are not delivered while the HMI master is down; an already-asserted curtailment or isolate hold stays. Door SCS/MSS/E-stop and utility-fail remain IKD CAN / hardwired and do not require the HMI. GCS Stop on the easYgen face stays local. LS6 04.53 / 04.58 have no instructor fields and stay unset.

## HMI freeze

Bound tags already hold last-good when that slave is OFFLINE. 0.54 also snapshots generator-page frequency, RPM, oil, coolant, biases, kvar, phase Va/Aa, GCB status and Current Alarms while the HMI master is up, and holds them when it is not. Utility kW/kvar on Overview follow BEC last-good. Named generator alarm lamps without recovered per-lamp tags still follow controller latches. Overview one-line breaker icons still follow Plant (no recovered breaker-status Modbus tags).

## Sources (unchanged from 0.53)

- Drawing **102850** / **102181** communications: HMI-AAS, IES-AAS-1, WW01/WW02/LS6/BEC RJ45, CAN to LS6 (ID 1) / IKD1-1 (ID 2) / IKD1-2 (ID 3) / easYgens.
- AL `AL_LS6_28MAY25` / compiled `logic-program.json`: TPDO1 **9600 = 385 (`0x181`)**, protocol **8962 = 65000**, event timer **9604 = 20 ms**. RPDO1 **9300 = 513 (`0x201`)**, protocol **8970 = 65000**. RPDO2 **9310 = 514 (`0x202`)**, protocol **8971 = 65001**. TPDO2 **9610** disabled. Load-share **9920 = "5xx Hex"**, **9921 = 0.1 s**, **9924 = CAN**.
- Destin AAS 200V-A0029058 D08 / GEN1 Ext DI descriptions: IKD1-1 DI 1–8 (E-stop, SCS, MCS, SDS, Util Remote Start) and IKD1-2 DI 1–8 (E-stop, PR fail/trip, 52-M/52-GT bell, PS1/PS2 DC OK, racked in). IKD1-1 R01/R03 are Load Shed 1/2; IKD1-2 relays are spare.
- Monitoring workbook Network Info: HMI `172.16.80.201`, WW01 `172.16.1.1` protocol **5016**, WW02 `172.16.1.2` protocol **5016**, LS6 `172.16.2.41` protocol **5300**, BEC `172.16.40.1` protocol **Custom**.
- Beckwith `M-7679-M-7651A-MODBUS.pdf` Rev. 15 Table 4 MagPrimary; Destin AL **MODBUS ADDRESS = 1**.

The former IKD handle `0x190` is retired; LS6 RPDO COB-IDs 513/514 are the cited receive map. Load-share 8-byte packing is still uncited. easYgen Modbus unit ID is still the 0xFF placeholder. 5016 write addresses for parameter 503 / remote control word 1 are not in the recovered EBPro macros. IKD analog map stays unpublished. 5809 drawing 102181 agrees on IKD node IDs 2 and 3; 5809 still reuses the Destin I/O names and Network Info sheet (5809 switchgear is **4PMLG4E**, Destin is **4PMLG4S**).

## Chrome

Instructor Communications expander now has drawing 102850 device-path checkboxes in addition to the 0.53 bus injects. The Fault catalog lists the same ids. Capture, pause decode, step frame and overlay cards are unchanged.

No Woodward or Beckwith parity score is increased. Version is 0.54.
