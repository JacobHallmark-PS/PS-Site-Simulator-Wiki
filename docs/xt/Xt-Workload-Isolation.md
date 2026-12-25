# Corrected runtime workload isolation

Status: first one-device diagnostic completed; no full plant or sustained acceptance.

The retained compiler-trained corrected-memory package a87697b09a71f317fbb8c1924ac2727ced65d347ca6a4172fe6e8e1766964327 runs with four corrected memory flags, original shift 1, original pacing, register fast path off and machine-state chaining off. The matrix changes contacts, Ethernet, five Toolkit identity reads/second and presence of host pacing. Unpaced runs remove the host-speed governor but preserve instruction timing; they are capacity observations, never real-time acceptance. No compiler or other emulator workload overlaps this matrix.

First thirty-second one-device means: full paced 89.93%, full unpaced 96.44%, contacts/Ethernet without Toolkit 98.97%, contacts 100.75%, bare 101.16%, full paced repeat 88.23%. Full cases have zero measured controller/Toolkit errors. Warmup connection retries remain recorded. These estimates use timestamped panel-message arrivals; short windows above 100% do not independently prove the instantaneous pacing bound. Full plant sensing, outputs, settings and shared clock remain incomplete.

The recurring main-thread CPU cost remains roughly 6.1–7.0 CPU seconds in each thirty-second measurement, including 3.4–5.0 seconds reported as kernel time. Translated CPU threads consume about 23.4–24.6 CPU seconds. Thread census duration and failures are retained. Endpoint waits do not identify exclusive time spent waiting; these counters do not alone identify which notifier, networking or locking path is responsible. The repeat supports examining communications and helper scheduling in addition to translated instructions. One sequential matrix does not prove a unique bottleneck or fleet capacity.

Outputs: profiles/corrected-workload-first. evaluate-xt-workload.py runs matched flags and records every case; profile-xt-runtime.py now exposes --unpaced as an explicit diagnostic option, leaving the default capped runtime unchanged.
