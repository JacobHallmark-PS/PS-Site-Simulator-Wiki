# P2 live raw-input research build

3 October 2026. The distinct untrained `p2-ac-live-input-probe` build compiled
and packaged successfully. It remains a research runtime; it has not replaced
the site's default runtime or established complete plant behavior.

The root-owned source copy retained 12,409 regular files, 153,732,885 bytes.
Every selected file's complete size and SHA256 agreed between the parent before
and after the copy and the new target. ROM submodules, Git metadata and symlinks
were excluded. Evidence is retained in
`profiles/p2-ac-live-input-full-copy-root-first`.

The exact ten files from frozen ninth source receipt
`6e4a79d3425f4ce742d8c87c0ca594135c72811d562ea264ff1d1d12c208fca6`
were applied explicitly, with separate applied receipt
`34c91cdbd56b3e8289a63cb30ab11d9e3847b1125d09dfadc4cd6559fe520219`.
The original raw-consumption functions remain byte-identical. The original
strict configured clock, handoff and warp guard were composed by complete
source inverses. The staged selector preserves the existing SEH candidate and
default build selection; this live-input selector accepts only the untrained
phase and verifies the applied source before compilation.

| Complete artifact | SHA256 |
| --- | --- |
| `profiles/p2-ac-live-input-build-none-first-20261003.log` | `edaa8b975a220ecc8a604d76e090e0d742d6a23288a5d17d8ab773b4ad2b65fd` |
| `windows-p2-ac-live-input-probe-none/qemu-system-ppc.exe` | `a3f6ed4ac696ce706db969200fff863fde6d0bf629b1ea370726e147e9f8dd52` |
| `windows-p2-ac-live-input-probe-none/runtime-manifest.json` | `f018f0afb762981714eb7a01c08c72ab356dfc4d1164b0c9eea2a188042e44ea` |

The complete build log retains its warnings: missing prototypes for the inherited
translator observation functions, an inherited redundant exit-notifier
declaration, and inherited local `channel`/`bit` shadowing. Compilation success
does not resolve those warnings or establish native functionality.

The 23-case controlled C API fixture passed before this build. Its mocked clock,
readiness and checksum establish only those API assertions. Native original
firmware state, actual clock/input acknowledgements, complete RX history, final
transfer drain and transport EOF require separate runs. The previous one
nanosecond cadence failures remain failed evidence.

The first build-binding capture rejected the actual `build.ninja` because its
original eight MiB file limit was too small. That preflight failure started no
guest and remains preserved in
`profiles/p2-ac-live-input-actual-runtime-bindings-root-first`. The separate
`verify-xt-p2-ac-live-original-state-second.py` reader changes only the bounded
metadata limits: the complete 29,883,158-byte build file is read under a 32 MiB
limit, with the other metadata bounded at 16 MiB. Its whole-source inverse
restores the frozen first reader. Actual runtime descriptor
`profiles/p2-ac-live-input-actual-runtime-bindings-root-second/runtime-bindings.json`
has SHA256 `9022e341504ec0927d9ff79bf7e86c420174ec6f3b41a265a37b8849c7fadc2f`.

The six actual original-state controls passed in
`profiles/p2-ac-live-original-state-native-root-first/result.json`
(SHA256 `958118cd092d8e91803dd854ae02481092704bd597ab5ceea10df6a94d2e2b57`).
Two reference, two default-off and two explicit-inactive runs match all five
literal and parsed firmware terminal groups, complete initial private NAND and
complete final private NAND. Each owned process joined at its original expected
exit without forced cleanup. This is finite inactive-source acceptance; no
clock/input channel, sample completion, transport EOF or live cadence is proved.

The subsequent live runs retain three separate outcomes. The first stopped at
25 seconds and accepted BEGIN, but the original host checker incorrectly
expected BEGIN to echo its first sample deadline as a committed window target.
The native source leaves that target zero until COMMIT. The separate second
checker changes only the two BEGIN expectations and its parser binding.

With the original explicit raw fixture, that checker observed all 64 frames
complete through both native RX paths, without a late START. The final odd
target 25,006,499,999 ns was reached at 25,006,500,000 ns and failed the strict
clock check. This retained failure is not accepted under a timing tolerance.

The new explicit even-boundary fixture changes only that final target to
25,006,450,000 ns. In
`profiles/p2-ac-live-wire-even-native-root-first/live-0/result.json`, the
independent bounded-source check passed: all 64 frames, both complete RX records
per frame, original destinations and CITER progression, exact 100,000 ns sample
spacing, zero late starts and a drained physical stop at the exact requested
time. All sample words and deadlines remain unchanged. These are synthetic raw
test inputs, not a site engineering-unit calibration or a continuous plant loop.

The overall even-boundary gate still failed. Clock and input sockets ended with
literal Windows reset 10054 rather than EOF. Panel, QMP and stderr reached EOF;
all five readers joined, the owned process exited unforced with code zero and
the complete final NAND was retained. The existing cleanup selects only the
panel channel. A separate default-off transport correction is required before
the complete bounded live gate can pass. No missing original 60-second terminal
group is inferred from this bounded QMP quit.

Physical terminal-to-raw calibration, GPIO29 timing, AI3 utility-kW conversion,
firmware-owned plant outputs, coordinated electrical cycles, sustained speed
and fleet capacity remain outstanding.

The separate owned-channel cleanup candidate has now passed its complete
bounded live gate twice. Actual aggregate
`profiles/p2-ac-live-owned-cleanup-wire-native-root-first/result.json` has
SHA256 `3635f515737aad85fdfd8d1786524e3a51bd13e1a6a9858b654f7e3a6479a998`.
Both runs consumed all 64 explicit raw input frames through the original two
RX paths, drained the final transfer, and stopped at exactly 25,006,450,000 ns.
All five socket/pipe readers reached actual EOF and joined; the owned native
process exited unforced with code zero. Complete original RX history, panel
bytes, observed terminal bytes and parsed observations, initial private NAND,
and final private NAND agree between the repeats.

This candidate adds WRITE shutdown only for the explicitly owned clock and
input channels before their original disconnect. Its source defaults off;
the original panel cleanup and all sample, clock and DMA behavior stay intact.
The separately bound eight original-state controls passed before the live runs.
The bounded live quit does not supply the original five complete 60-second
firmware terminal groups. Earlier reset/odd-target failures remain preserved.
These synthetic raw frames establish the bounded transport and original RX
contract, not physical calibration, a continuous plant loop, or a speed gain.
