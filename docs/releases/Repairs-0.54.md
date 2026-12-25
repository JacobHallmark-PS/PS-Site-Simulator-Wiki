# 0.54 repair record

This release continues the 0.53 named-bus kernel. No changes were discarded or committed.

## Findings and corrections

- Destin drawing 102850 path faults are instructor-injectable on individual components. HMI RJ45 / Modbus TCP master failure or IES-AAS-1 SCALANCE loss stops HMI polling: every Network lamp is OFFLINE, last-good meters hold, and the chrome sequence-of-events list records **Aggregator Comms Loss**. That event is site-monitoring wording specified for the chrome SOE; it is not in the recovered EBPro macros and is not written onto easYgen, LS6 or Beckwith alarm lists. Restoring the master logs **Aggregator comms restored**.
- Remote monitoring → HMI → local devices: 04.13 / 04.37 / 04.40 / 04.44 / 04.14 are delivered only while that HMI Ethernet path is up. An HMI drop leaves the last written remote run/mode bits latched in the easYgens (Destin Remote Engine Run and Remote Isolate flags). Instructor curtailment / load management / return are the same aggregator write path and are rejected while the HMI master is down; local doors and utility-fail remain hardwired.
- A single WW01 / WW02 / BEC / LS6 Ethernet drop only takes that HMI slave offline. Controllers keep running. LS6 Ethernet A lost leaves TPDO on CAN.
- WW01/WW02 CAN2 and IKD1-1 / IKD1-2 CAN drops capture No-ACK frames for that node. GEN load-share mailboxes freeze on that easYgen; IKD1-1 holds Ext DI 1–8 and IKD1-2 holds Ext DI 9–16. HMI Modbus stays up when only CAN is down. Drawings 102850 and 102181 both show two IKD1 modules (CAN ID 2 and 3). LS6 AL RPDO1 513 / protocol 65000 and RPDO2 514 / protocol 65001 replace the former `0x190` handle. IKD1-2 DI follows Destin AAS / GEN1 Ext DI 9–16 (shared E-stop, BEC OUT3/OUT5, 52-M/52-GT bell, PS1/PS2 DC OK, racked in). LS6 TPDO2 is disabled, so IKD1-2 relays stay spare.
- Site HMI bound tags already held last-good. 0.54 also freezes generator-page Plant-live meters, GCB status and Current Alarms while the HMI master cannot poll. Utility kW/kvar follow BEC last-good.
- Version is 0.54 in `scripts/build-version.txt`, both parity ledgers (scores unchanged), both pack manifests, README, About, and this record. See `docs/releases/Comms-0.54.md`.

## Limits

IKD analog map, load-share packing, easYgen Modbus unit ID, `SYS_VALs_GEN_State_Display`, EBPro per-tag numeric addresses, 5016 write addresses for parameter 503, and a 5809 Network Info / 4PMLG4E I/O schedule remain unresolved. Named HMI generator alarm lamps without recovered per-lamp tags still follow controller latches. Overview one-line breaker icons still follow Plant.

Distribute the whole `artifacts/0.54` application folder, including `packs`. Copying only the executable omits the site packs.
