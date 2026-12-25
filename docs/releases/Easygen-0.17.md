# easYgen mains alarm and decoupling — build 0.17

Each easYgen now evaluates mains over/under voltage and frequency alarm stages, phase-shift and df/dt change-of-frequency monitors, and the 07.25 mains decoupling aggregator. These are separate from the 0.16 operating-range qualification and emergency-run path. The build progresses mains protection; it does not claim complete device parity.

## Implemented paths

| Settings / source | Runtime behavior |
|---|---|
| 2850/2856, 2900/2906 | Mains overfrequency and underfrequency stages 1 and 2. Percentage of rated frequency (1750), configured limit/delay/class/reset/gate, frequency hysteresis. |
| 2950/2956, 3000/3006 | Mains overvoltage and undervoltage stages 1 and 2. Percentage of rated voltage (1768) on the same phase selection as GeneratorMains (1771/1853). Voltage hysteresis 0.7%. |
| 07.06–07.13 | Alarm signals for the eight mains V/f stages. Unavailable measurements leave the stage unresolved and cannot complete pickup. |
| 3058, 3053–3056, 3051–3052 | Change-of-frequency mode: Off, Phase shift, df/dt, or both. Phase-shift limits for 1-phase and 3-phase counts; class, self-acknowledge and enable gate. |
| 3104, 3105, 3101–3103 | df/dt limit, delay, class, self-acknowledge and enable gate. Instructor df/dt injection supplies the measured rate. |
| 3110–3113, 8844, 8845 | Decoupling ownership (Off / GCB / MCB / cascade / LM), feedback delay, and optional L1 OV/UV feed into 07.25. Level-2 stages always feed decoupling when latched. |
| 12942, 12922 | Enable and external decoupling LogicsManager equations. Unknown enable leaves 07.25 unresolved. |
| 07.14, 07.15, 07.25 | Phase shift, df/dt and decoupling signals, bound into protection and regulator managers. Cascade fallback is an internal alarm (not a published 07.xx variable). |

Phase shift requires GCB and MCB closed (04.06 and 04.07) and mains voltage above 50%. Cascade modes open the primary breaker first; if feedback does not show open within 3113, the alternate breaker is commanded and an internal cascade-fallback alarm latches (not a published 07.xx variable). Site LS6 ownership of 52-M remains incomplete; the plant main is commanded so cascade behavior is observable on the bench.

Monitoring defaults in the supplied site files leave the V/f stages Off and 3110 Off. Enabling stages and decoupling for an exercise is required before 07.25 acts.

## Instructor and panel controls

Setup → Conditions → Generator 1/2 → easYgen mains sensing adds phase-shift degrees/phase count and df/dt injection. These are independent of physical utility power. Existing voltage/frequency unavailable controls also affect the new stages.

Diagnostic → Mains decoupling shows mode, 07.25, L2 flags, L1 link settings, phase-shift/df/dt, enable 12942 and feedback status. Native configuration menus allow editing the supported mains-alarm and decoupling scalars at the required code level. Profiles remain session-local.

## Reference and remaining limits

Primary reference: Woodward B37580 P1 technical manual, mains monitoring and decoupling sections. Exact firmware comparison remains necessary.

- Q(V), time-dependent voltage, voltage increase, FRT and VDE-4105 paths are not implemented.
- Linked GGB/MCB ownership, transfer-mode restoration, segment selection and GC/CAN transports remain open.
- Phase-shift and df/dt use instructor injection rather than a full waveform/ROCOF measurement chain.
- MCB open in linked-LS6 applications still uses the plant main command; it does not emulate every LS6 ownership path.
- Exact scan timing, comparator boundary equality and revision-specific hysteresis require comparison with the installed controller.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md). Counts are checks of implemented behavior, not percentages of device parity.
