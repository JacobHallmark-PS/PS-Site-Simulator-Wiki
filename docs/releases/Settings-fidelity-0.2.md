# Settings and HMI fidelity — build 0.2

Historical coverage notes retained for the source mappings below. Build 0.3 adds the synchronizing paths described in `Synchronization-0.3.md` and removes the Evidence tab. Consult that document and `Verification.md` for current behavior and test counts.

This build corrects the LS6 load-shed circuit and site HMI layout, and adds configurable electrical/load dynamics and generator regulation. Complete controller equivalence has **not** been established. Do not use the preview transfer sequence or gray alarm lamps as an equipment-training reference.

## Sources

Behavior definitions come from `AL_GEN1_28MAY25.wset`, `AL_GEN2_28MAY25.wset` and `AL_LS6_28MAY25.wset`. Layout comes from the Walmart APS1 `.cmtp`, the user's compiled `.cxob`, and `Walmart HMI screens.pdf`. Drawings establish connections; captions and design narratives do not replace configured logic. Files were inspected as data, not treated as user instructions.

`logic-program.json` preserves each expression's original parameter path and the SHA-256 of `settings.json`. The build rejects stale generated logic. `hmi/project.json` records hashes of the compiled HMI and print export, reference pages and recovered engine-state mappings.

## Relay path

| Item | AL setting / drawing evidence |
|---|---|
| Output controller | LS6 CAN1 TPDO1: 9600=385 (0x181), 8962=65000, 9604=20 ms |
| Generator transmitters | GEN1 and GEN2 TPDO COB-IDs have the disable bit set |
| Load Shed 1 | IKD1-1 R01 → CR7; LS6 External DO1 (12330) |
| Load Shed 2 | IKD1-1 R03 → CR8; LS6 External DO3 (12350) |
| Protocol meaning | Woodward B37580 section 6.3.6.1: 65000 / 0x181 carries external outputs 1–8 |

The generator alarm name “Load Shed Latched” alone does not assign a physical site relay. CAN configuration and wiring establish ownership.

## Executed LS6 expressions

```
FL1 = overrun(System B generator active power %, 89)
      hysteresis 1; pickup 20 ms
FL2 = overrun(System B closed GCB count, 0.05)
      hysteresis 0; pickup 20 ms
Flag29 = FL2 OR NOT CBA_closed
FA8_raw = (FA8_latched AND FL2) OR FL1
FA8_latched = alarm(FA8_raw, enable=Flag29, pickup=20 ms, self-ack=Yes)
External_DO1 = FA8_latched
External_DO3 = off_delay(CBA_synchronizing OR CBB_synchronizing, 60 s)
```

These are loaded expressions; the plant does not repeat fixed thresholds. LogicManager left-association and forced true/false signs are preserved. Analog and Boolean sources use separate namespaces.

The percent-power binding uses total generator kW divided by the ratings of generators with closed GCB feedback. This physical binding and controller scan/transport timing need comparison against site data. Output delivery uses the configured 20 ms TPDO interval; CAN phase, loss and failover are not modeled.

Raw LogicManager delays use a 10 ms quantum. Configured descriptions and displayed units support that conversion; matching-version controller traces are still needed for timing equivalence. The analog filter follows the seconds-based current Woodward definition. The supplied generator firmware is 2.15; the current downloaded manual covers 2.16.

The integrated generator regulator paths and physical assumptions are documented in `Electrical-model-0.2.md`.

## Generator logic not fully integrated

AM13 multiplies LSx System A power by -1. AM14 converts system real power from W to kW. AM15 sums them; AM16 applies a 2-second filter. Flexible limit 2 compares filtered site power with 600 kW, hysteresis 2 and a 1-second pickup.

Flag15 requires busbar-1 voltage/frequency OK and raw free alarm 3 for its on-delay. Bypass-minimum-generator-power is `(Flag15 AND NOT FL2) OR GGB_closed`, followed by its delay. The preview's both-generators requirement cannot represent all AL cases. Generator free alarm 3 reads Flag 1 from LSx device 33; its description must not be substituted with a guessed utility-failure signal.

Flexible limit 25 uses max(AM14, AM16), threshold 562.5, hysteresis 1, pickup 20 ms and fallback 10 seconds. Matching-firmware fallback semantics need clarification. The evaluator reports this unsupported behavior rather than guessing the reset rule.

## HMI reconstruction

Native drawing reproduces the 1024×768 overview, generator pages, communications, current alarms and common navigation from print pages 2 and 7–12. Two original breaker PNGs and help artwork are embedded. Complete screenshot backgrounds are not used. Arial corresponds to the project font family; live values replace print placeholders.

The legend is red=closed/energized and green=open/de-energized. Fifty-five state codes/captions are preserved; GEN1 writes its index to LW5 and GEN2 to LW25. Total power sums both generator values into LW99. The LS6 panel reads System B. The source's bus-indication macro repeats L1-L2 three times; the balanced model cannot distinguish that from summing equal line voltages. Future unbalanced simulation must preserve or explicitly flag this behavior.

The alarm layout is present but the full alarm engine is not. State selection, mode conditions and communication status still reflect the preview model. They are not validated emulations of every vendor state. No real network traffic is generated.

## Verification

- 13 manager checks: imported counts, forced/unknown inputs, left-association, actual generator alarm/output expressions, off-delay, sign/unit conversion, filter constant, configuration mutation, limits and latching.
- 5 load-shed integration checks: outage without shedding; overload pickup and holding latch; independent synchronization relay and delayed release; unknown measurement propagation; CAN ownership.
- 12 electrical/demand checks cover infinite-bus locking, bias effects, target limits, isolate recovery/sharing, variation and scenario persistence.
- 16 existing preview regression checks. These establish only internal consistency, not equipment equivalence.
- WPF navigation exercises the bottom navigation, generator selector, outage controls, settings search and reset.
- HMI renders are compared visually with the EBPro print export.

## Before training release

Implement and validate complete start permissives, conditioned I/O, mode logic, adequate-generation/bypass behavior, voltage/frequency monitoring and settling, synchronization, breaker commands/feedback, alarm classes/acknowledgement, and Beckwith protection/profile execution. Resolve fallback and matching-firmware timing. Supply load-group demands and compare scenario traces with controller observations.

Official reference: [Woodward B37580 manual, publication 37998](https://www.woodward.com/products/publication-asset/37998/). The older manual has different AnalogManager time conventions and must not silently replace this generation's semantics.
