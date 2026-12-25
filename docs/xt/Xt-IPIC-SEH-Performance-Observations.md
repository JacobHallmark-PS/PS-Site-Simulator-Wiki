3 October 2026. Actual Windows single-device observations; no shipping promotion
or full-speed capacity acceptance.

The fresh IPIC/Win64 PGO-use executable passed its own ten original firmware
state cases, ten stopped reset/IRQ cases, three original arithmetic ROM cases
and actual generated-code review. Those gates are recorded in
`ipic-zero-scan-seh-source-plan.md`. They preserve original firmware and do not
establish physical plant calibration or complete site functionality.

Two balanced orders measured reference/off/on, then on/off/reference. Each
trial warmed for 25 seconds and measured for 60 seconds on the same discovered
physical core, with the first physical core reserved. Actual Windows topology
reported 12 physical cores, 24 logical processors and one efficiency class.
This host does not supply an Intel P/E-core comparison.

| Round | Mode | Process CPU seconds | Mean observed ratio | Minimum 5 s ratio | Maximum reported lag, ms |
| --- | --- | ---: | ---: | ---: | ---: |
| 0 | Reference | 37.828125 | 0.9999496 | 0.9973239 | 114.985497 |
| 0 | Candidate off | 37.421875 | 0.9999981 | 0.9979894 | 177.369704 |
| 0 | Candidate on | 35.359375 | 0.9999906 | 0.9974939 | 68.461242 |
| 1 | Candidate on | 35.000000 | 1.0000094 | 0.9978879 | 72.710426 |
| 1 | Candidate off | 35.312500 | 1.0000246 | 0.9979881 | 103.377299 |
| 1 | Reference | 37.812500 | 0.9999895 | 0.9967317 | 102.268456 |

The enabled path used less process CPU than the disabled path in both rounds:
about 5.5% in the first and 0.9% in the second. Disabled CPU use also changed
between rounds. These are observed differences from two rounds, not a stable
speedup estimate. The near-one mean ratios do not erase short lag, uncovered
measurement edges or the remaining task-profile gap. No interval was rebased
or normalized to make it pass.

Every trial completed 300 actual Toolkit reads at the requested 5 Hz with zero
Toolkit errors. All owned children and readers/writers joined after unforced
QMP quit. However, every panel reader ended with actual WinError 10054 instead
of literal peer EOF. Transport-lifetime acceptance is false in all six trials.
This failure is retained; averages do not substitute for continuous transport,
full plant operation or fleet capacity.

Complete actual result:
`artifacts/xt-research/qemu/profiles/ipic-zero-scan-seh-capacity-single-native-root-first/result.json`,
SHA256 `c2ea1250b47fca3a747f1cf6471d0ac0775f16583746dac52530011ec9a61754`.
The six trial directories retain raw panel, contact, Toolkit, QMP, stderr,
private NAND and counter records. The next useful work is the combined owned
input/output transport and a sparse original-task phase observer. Neither is
accepted by these timing observations.
