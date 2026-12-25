# Repaired SINGLE runtime: first measured comparison

3 October 2026. Six balanced one-controller observations completed after the
repaired runtime passed its original-state, ROM arithmetic and captured JIT
gates. No speed gain or sustained full-speed capacity is accepted from these
observations.

Complete aggregate:
`profiles/inline-seh-capacity-single-native-root-first/result.json`
SHA256 `3a0cf87d088c4c5cbba10c5c3cdb0eeb7e04928c4196ff56c4a28e8d3b517c34`.
Every run used a fresh private NAND seed, actual verified CPU placement, original
instruction timing and strict pacing, at least 25 seconds of warmup and about
60 seconds of measurement. The host reports 12 physical cores, 24 logical
processors and one efficiency class. This is not an Intel P/E-core validation.

| Run order | Process CPU seconds | Observed guest/wall ratio | Minimum 5-second ratio | Maximum reported interval lag |
| --- | ---: | ---: | ---: | ---: |
| Reference, first | 48.391 | 100.470% | 99.539% | 357.767 ms |
| Candidate off, first | 51.984 | 100.999% | 99.369% | 679.592 ms |
| Candidate on, first | 52.266 | 100.280% | 90.909% | 919.653 ms |
| Candidate on, second | 50.422 | 100.237% | 97.523% | 283.083 ms |
| Candidate off, second | 53.250 | 101.723% | 96.521% | 1,163.483 ms |
| Reference, second | 54.938 | 101.497% | 96.631% | 1,825.007 ms |

Ratios use actual interior panel timestamps; the complete record retains the
uncovered endpoint gaps, each process CPU counter's own read timestamps and
raw pacing chronology. Ratios above 100% can include recovery of earlier lag.
They do not erase slow windows or establish continuous full speed. No clock,
CPU counter or measurement window was fitted or normalized.

The two reference runs' CPU costs differ materially. The same executable's
off/on comparison changes direction between the first and mirrored second
pairs. Background work, processor power and cache effects were not measured,
so their cause is unresolved. Comparing reference with candidate also changes
the executable and PGO training; only candidate off/on shares one executable.

Each timed interval completed 300 Toolkit reads, except the second enabled run,
which completed 301. No timed Toolkit errors occurred, identity replies agreed,
and complete panel/contact/Toolkit record replay passed. Actual Toolkit EOF,
owned QMP EOF and all native/reader/writer joins were retained. Strict pacing
records show no observed deficit discard or rebase during measurement.

All six panel connections ended with actual Windows connection reset 10054.
Every transport-lifetime verdict therefore remains false; reset was not treated
as EOF. These runtimes do not contain the separately tested panel WRITE-cleanup
candidate. Shutdown repair and the complete live sensing/output path remain
separate gates.

The larger inline conversion block and removed helper calls are verified code
changes. This comparison supplies no reliable causal speed or fleet-capacity
conclusion. Retain it when designing representative training and a controlled
follow-up profile; do not promote the runtime on its average ratio.

The separate read-only replay passed in
`profiles/inline-seh-capacity-summary-root-first/result.json` (SHA256
`316b2b98d297dddda9e4f193fdfaee900a878974cc5f1a6c5e64200c67c0e542`).
It retains the actual endpoint gaps, raw transport failures and opposite
directions of the mirrored off/on CPU comparisons. It accepts no speed gain.

Further timestamp inspection found repeated loss of phase near guest-second
boundaries divisible by five. Panel and native heartbeat receipts were close,
so the pattern is not explained solely by delayed panel delivery. CPU time is
currently available only at interval endpoints, which cannot distinguish active
emulation work from a descheduled vCPU or synchronization waits.

The root-owned Windows CPU.light trace attempt is preserved in
`profiles/inline-seh-scheduling-native-root-first`. WPR refused to enable system
profiling with Windows error `0xc5585011` before launching a guest. A query of
that exact private named instance confirmed that it was not recording. No
global recording was stopped. This is a Windows tracing-permission limitation,
not an automatic approval-review rejection or evidence of any timing cause.
The separate process-level CPU/cycle observer does not require this privilege.

The first all-thread census completed as a diagnostic in
`profiles/inline-seh-thread-counters-native-root-first/result.json` (SHA256
`e27ef2031b3459890d5a0d7dedc14d0738f67394b99d6543074b36986bfb789b`).
Its measured census elapsed median was about 51 ms, too large for low-impact
timing attribution. Those brackets include observer scheduling and are not
subtractable CPU costs. The result remains retained rather than used to claim
a gain.

The separate single-handle observer completed in
`profiles/inline-seh-vcpu-counters-native-root-first/result.json` (SHA256
`6bfea2a13ac9538e2bdcc4ef0b1f29dc2d9543b8a5a799c6931ed386b6406ced`).
It retained 300 measured samples, with thread-counter API elapsed median
10.3 microseconds and maximum 20.7 microseconds. The full sample elapsed
median was 46.9 microseconds; its accounting counters showed a coarser
15.625 ms quantum despite their 100 ns representation. No sampling thread
suspension, clock fitting or deficit discard was used.

This 30-second observation consumed 20.140625 process CPU seconds. Its
minimum observed five-second ratio was 99.7065%, mean interior ratio 99.8348%,
and maximum reported interval lag about 99.5 ms. Across the sampled span,
vCPU CPU time was 19.921875 seconds and process CPU time 20.015625 seconds;
their uncorrected residual includes other threads and endpoint skew. Intervals
ending on guest multiples of five generally consumed more vCPU CPU time and
lost phase, but the read gaps and Windows Ready/Wait reasons remain unresolved.
This is evidence for investigating periodic emulation work, not attribution to
a particular original application function or proof of full-speed capacity.
All owned processes and workers joined and complete raw observation replay
passed. Actual panel reset 10054 still makes transport-lifetime acceptance false
for this runtime.
