# 0.47 — Isolate wording, SEL face, UV2 and generator-fail recovery

Continues the Publix work interrupted in Codex. Walmart transfer recovery is included where the same instructor scenario applies.

## Changes

- Operator-facing wording in the active README is **Isolate / isolated**. Door MSS and runtime labels already used Isolate; internal `OperatingState.Isolate` / `BenchConnection.Isolated` names match that wording.
- SEL-700GT faceplate insert text matches site photograph `IMG_1269` (factory card still installed): target LEDs DIFFERENTIAL / INST OC / O/U FREQ / V/Hz / FIELD LOSS / OVR POWER; operator PBs LOCK / SELECT / CLOSE / TRIP and AUX 1–4. LED equations remain the imported SET_F package (IN101/IN102/…).
- Publix mains undervoltage level 2 (**3006**, 90% / 0.06 s) feeds mains decoupling (`3110` MCB→GCB, enable `P:12942`) and opens 52-M without waiting for the 120 s LOM timer. Latched mains stages appear on the Publix HMI Current Alarms page and the easYgen Alarm list. Fail/settle timers (`2800`/`2801`) follow measured source quality, not the decoupling Present dropout, so a brief utility return still resets LOM qualification.
- Publix lockout with an acceptable utility restores 52-M after 52-G opens (engine fault / hardwired trip). SEL trip / 86 lockout still holds the main open. Clearing the fault and resetting resumes Online generator demand.
- Walmart curtailment: when both generators trip while utility remains acceptable, 52-GT opens and 52-M recloses under the existing `generatorRecovery` path; after acknowledge, curtailment/run demand can return the generators.

## Evidence

- Publix UV2 / decoupling: imported J-revision `.wset` (`3006` On, `3010` 90, `3011` 0.06, `3110` MCB→GCB).
- Walmart LS6 System A UV2: same 90% / 0.06 s in `logic-program.json`; already covered by `SiteLoadShedTests`.
- SEL labels: `references/site/Publix New Switchgear/Pictures/IMG_1269.jpg`. Drawing D05 application legends are not on the installed insert card in that photograph.
- Mode select engraving: `IMG_1270.jpg` — BASE LOAD / LOAD FOLLOW / **ISOLATE**.

## Validation

`--verify-publix` now checks UV2 timing/latch/open-main, 52-M restore under generator lockout, and Online resume after reset. `scripts/test-coordination-panel.ps1` (via `-Full`) includes curtailment generator-fail utility restore. Default build still runs Publix, `--verify-ui` and `--verify-clock`.
