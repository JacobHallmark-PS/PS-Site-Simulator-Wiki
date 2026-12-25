# Woodward build 0.36

## Faster regression

The plant still advances on 1 ms ticks so overlap, breaker travel and synchronizer dwell stay exact. The expensive LS6 WoodwardLogic scan and idle synchronizer observes now run on the 20 ms event-timer cadence unless a breaker is travelling or a 100 ms closed transition is in progress. Door and condition applies scan immediately so ATS pickup delays still start at the contact change.

Independent test processes run in parallel (one suite per process, throttled to the CPU count). A GPU path would not help this discrete plant model.

## Instructor 100 ms CTT vs LTP

Utility & transfer now has a closed-transition scheme selector (also on Conditions → Site & utility, and saved with scenarios):

| Scheme | Curtailment / peak shave | Return from isolate | Isolate | Beckwith parallel watchdog |
|---|---|---|---|---|
| **100 ms CTT** (default, Destin) | Close 52-GT, open 52-M after ~20 ms; trip at 90 / 140 / 215 ms | Close 52-M, open 52-GT | Opens 52-M | Armed |
| **LTP** | Close 52-GT, **keep 52-M closed** | Close 52-M, **keep 52-GT closed** | Still opens 52-M | Blocked (jumper PR-TB3 / PR-TB4) |

This is the transfer scheme and Beckwith jumper, not a full Walmart 5809 profile apply. Destin ratings stay 625 kW. Switching from LTP to 100 ms while paralleled arms the Aux A watchdog so the missing jumper can be demonstrated. End LTP opens 52-GT onto utility cooldown.

## Parity progress

**Woodward parity progress: 68.00%.** LS-6 transfer evidence now includes the instructor LTP scheme. No 0.75 item is raised to 1.00.

Executable: `artifacts/0.36/PS-Site-Simulator.exe`  
SHA-256: `9842600939919633692DD929743A379F5C9A49BFD3F44EF6F69D63CCF1B93188`
