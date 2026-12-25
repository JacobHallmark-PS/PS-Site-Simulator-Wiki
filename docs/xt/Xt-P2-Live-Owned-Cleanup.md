# P2 live owned-channel cleanup successor

The actual midpoint-boundary run reached all 64 accepted, started and completed
frames, with both original eighteen-byte port RX records per frame, zero late
STARTs and exact 100,000 ns min/max intervals. The stopped boundary was exactly
25,006,450,000 ns. Its independent bounded-source check passed. The whole gate
remains failed: clock/input sockets recorded literal WinError 10054 rather than
EOF. Panel and QMP pipes closed correctly, all readers joined, the owned process
exited zero without force and the full private NAND was retained. Evidence stays
in `profiles/p2-ac-live-wire-even-native-root-first`.

The earlier odd-boundary run also delivered all source frames, but requested
25,006,499,999 ns and actually stopped at 25,006,500,000 ns. It remains failed.
The midpoint is a separately declared synthetic test input; no clock rounding,
cadence tolerance or physical converter claim was added. The first BEGIN host
parser incorrectly treated the native committed-boundary field as source origin.
Its separate successor changes only that field expectation and the corresponding
BEGIN diagnostic expectation. The original failure and constructed fixtures are
preserved.

The cleanup successor changes only `chardev/char.c` on a fresh root copy of the
frozen live source. Full inverse restores the parent file exactly. The previous
panel callback, socket WRITE-shutdown implementation, header API, ten live
source files, clocks, FIFO, DMA, queue, captured firmware and settings stay exact.
Default-off `XT_OWNED_CHANNEL_CLEANUP_DISCONNECT=1` requires the configured clock
role `xtclock` and input role `xtinput`, and selects only those actual labels.
Other names, missing/empty/shared roles and other chardevs are untouched. This
first candidate intentionally supports only those current dedicated labels.

At the original stopped `qemu_cleanup` path, after `vm_shutdown`, it calls the
existing optional WRITE-shutdown method, retains its raw return and Error state,
then invokes the existing disconnect. Each socket method retains its original
`chr_write_lock` scope. There is no outer lock around both calls, which would
recursively lock the unchanged disconnect. Per-channel shutdown and disconnect
receipts are recorded. An absent method or error is disclosed, not normalized
into successful transport closure.

Root compiled and executed the source-extracted C/API fixture with 17 cases.
The result SHA is `48648f7be51b7c39edc10be40872d011cb9c4811f8405c55bebfc5ee63ab45a0`;
the complete artifact supplement SHA is
`9ee1d0d756b1e99ae3606b0b5d3941d76f24ee56740f3c6ec1137361127735cf`.
Compiler stderr was empty. Controlled tests cover inactive flags, exact roles,
label selection, panel preservation, unavailable APIs, raw errors, disconnected
states, lock/order and cleanup lifetime. They use controlled object/environment/
QIO/Error APIs and do not prove native socket EOF. No QEMU was launched for them.

Root must separately copy, apply one exact file, apply the staged build selector,
build the untrained candidate and rerun complete original-state controls before
the repeated live phase. The entrypoint defaults to emission, supports explicit
`--apply-to-existing`, and uses read-only `--verify-existing` for build preparation.
The new namespace is `p2-ac-live-owned-cleanup-probe-v1`; training/reuse is refused.
The frozen source preview is `profiles/p2-ac-live-owned-cleanup-source-first`.
No shared selector, shipping source or full tree was written by this preparation.
Root's cleanup selector application precedes any separately staged IPIC/SEH work;
later proposals must rebase on the actual applied complete files.

The short functional route after native EOF passes is a per-device C#5 input
owner around this existing queue/clock handshake. It must preserve the private
connection/device/clock epochs, commit every future raw sample before ADVANCE,
receive both boundary witnesses, and quarantine replacement/disconnect/reset.
The native source already checks the original PSC configuration, anchors and
DMA descriptors; those guards must remain authoritative. Continuous acquisition,
the final tail and a longer complete-history observation require their own
tests. A bounded 64-frame delivery does not establish indefinite operation.

Physical conversion remains an evidence task, not a missing default number.
The original software proves generator-voltage ADC1 lanes 1/2/3, mains-voltage
ADC1 lanes 6/7/8 and generator-current ADC2 lanes 1/2/3 as software consumers.
It preserves factory calibration words, original RMS coefficients and PT/CT
settings. These facts alone do not identify the fitted converter, its response
pipeline or physical terminal-to-lane transfer. The newer ADS816x branch is
unselected in the existing capture; AD7689-style words remain a hypothesis.

Use an existing authoritative board/part record or a matched physical-controller
raw transfer capture with identified sensing terminals, known applied signals,
the original nine-word command/RX chronology, calibration bytes and unchanged
settings. That can fix the channel, sign, pipeline and terminal units/count
contract. Keep that frontend contract immutable when the trainee changes PT/CT
or correction settings, so their effects remain in the real firmware. The
software inverse fixtures can continue to test original metering, but must not
be promoted as fitted terminal calibration. AI3 and physical GPIO29 routing
remain separate unresolved circuits; no dummy lane or engineering scale is
filled in to make them appear available.
