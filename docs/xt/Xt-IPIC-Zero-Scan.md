# IPIC priority search with no pending interrupt

The accepted finite GPT trace found 362 of 383 updates with both computed interrupt masks zero. `prepare-xt-ipic-zero-scan-source.py` proposes one default-off change: exact `XT_IPIC_ZERO_SCAN=1` bypasses only the 16-entry priority search in that state. It retains the DMA, FIFO, FEC, GPT and CAN scans, the NAND-controller snapshot before DMA, register merges, vector assignments and every GPIO lookup and `qemu_set_irq` call in its original order. The masks are recomputed on every call; no stateful cache or timing change is introduced.

The frozen source emission is `profiles/ipic-zero-scan-source-prepared-agent-first/xt-ipic-zero-scan-provenance.json`, SHA-256 `c71a3de110567caa627a4d6e4f5f752acab057bf16e3032fc22728543f14c1eb`. Three reversible bindings add the host choice, assign it once at machine initialization and guard the pure search loop. Reversal restores all 139,540 original machine-source bytes. Other original function bodies and original reset/tick bodies remain unchanged.

On 3 October 2026, root compiled and ran the isolated native C fixture in `profiles/ipic-zero-scan-controlled-native-root-first`. All 669 cases across 15 fresh process groups passed the declared raw ordered API and state-projection comparisons. The fixture embeds nine complete original function bodies, with declaration renames only where required for linkage. It exercises configuration, hostile priority values, active sources, mask/register mutations, acknowledge behavior, recursive DMA inputs, stop continuation and line observers. Its QEMU objects, DMA/BQL actions and CPU delivery are projections or mocks. Passing this fixture does not establish real guest interrupt or timing behavior.

Root then made the distinct full `qemu-11.1.1-ipic-zero-scan` parent copy and applied the frozen bindings. `verify-xt-ipic-zero-scan-source.py` verifies that full tree without copying or building. The separate selector is recorded in `profiles/ipic-zero-scan-selector-applied-root-first`, including complete original/proposed selector bytes and their exact inverse. The application's default runtime is unchanged.

The full untrained build passed on 3 October 2026. Its packaged executable SHA256 is `bdcd21eab60b3608c85c4570069773b77fc26dd5fddc896d801b213aca30f091`; the complete build log is `profiles/ipic-zero-scan-build-none-first-20261003.log`. `profiles/ipic-zero-scan-original-state-native-root-first/result.json` records ten accepted original-firmware controls: reference, candidate default-off, explicit zero, word off and exact one, each twice. Every native case joined at the original 60-second/exit-3 boundary; all five literal and parsed terminal groups and complete initial/final private NAND bytes match the reference. Source, controlled artifacts, actual runtimes, compiler metadata and complete captured inputs were checked before and after each case.

These are finite state controls. Actual reset/IRQ delivery coverage, fresh profile training, sustained site functionality and matched performance/capacity measurements remain pending. No speed gain is accepted.

The stopped native reset/IRQ gate subsequently passed all ten controls in
`profiles/ipic-zero-scan-native-reset-irq-native-root-third/result.json`, SHA256
`4971aef54eaa446c7b67a88c96f8d8000c219a04d4fa9c14ecb2c9c995d0ecec`.
Each case performs the same 44 actual MMIO operations, verifies all 293
source-declared reset cells, preserves the scratch RAM across QMP reset and
compares the complete original CPU interrupt trace, including repeated levels
and both unconditional decrementer resets. Native QTest close, owned unforced
exit zero, actual QMP stdio EOF and all reader/writer joins passed.

The second driver failed on the reference because it searched for LF-only
`CLOSED` before a buffered Windows text log had been flushed. Its actual CRLF
close row and failure remain unchanged. The separate third driver validates
complete original OPENED/CLOSED rows after joined shutdown, and includes the
two source-required decrementer reset events that the earlier expectation
omitted. No native trace row is filtered or rewritten.

This establishes the stopped real QEMU model's MMIO, reset and CPU input/pending
behavior under those stimuli. It does not execute a guest interrupt handler,
establish physical interrupt parity, or accept a speed gain. Fresh trained
compiler profiles and a matched capacity measurement remain required.
