# P2 live input, stopped output and plant ownership

3 October 2026. Source-only review and two isolated C# research files. No guest,
compiler, full copy, shared C# edit, shipping runtime or settings change was made.
The existing raw decoder remains unchanged. The raw input and output components
are separate native lineages; accepting either separately does not accept their
composition or a firmware-controlled plant.

## Next native composition

Use the distinct full parent `qemu-11.1.1-p2-ac-live-owned-cleanup-probe` and retain
its ten live/clock source files, named-channel cleanup, full private NAND and
strict clock semantics. Its machine is SHA256
`436f35a5ba7e76af9e2479cdab9e3f2d1dc73040d0ca9fb689a0a7dca028c889`.
The complete parent/source entry is `verify-xt-p2-ac-live-owned-cleanup-source.py`,
SHA256 `2922af48ff1a22221ead04b3a7a414f0276610e1d0a21c354c639c24e221c937`.
Prepare a new target rather than changing either accepted predecessor.

Transplant the 17 exact accepted-store/reset/capability hooks from
`prepare-xt-p2-raw-outputs-source.py` (SHA256
`4f41fc0848d976bd7df5e3e3cbad6e62fcef3fddbcb1d35b2714662f800e40c5`)
and the exact immediate-prefix helper from
`prepare-xt-p2-raw-outputs-startup-source.py` (SHA256
`57bdbce8b546448a554e5b5bad3db54e886b78767c88758dd7d5ba4bf6ff0390`).
Keep the existing XTOP v1 schema and initial/service handshake unchanged. Full
source inverses must restore the complete live-input parent, not just the older
NAND-safe machine. Original AC memory/readiness/exchange/RX-completion functions,
clock stop/idle-warp guards, descriptor semantics and raw deadlines stay intact.
Do not transplant the old cleanup character files over the new parent: it
already contains panel WRITE shutdown and the separately accepted clock/input
WRITE shutdown callbacks.

One additional composition seam is necessary. `xt_outputs_flush` currently runs
on the 100 ms panel callback. A window shorter than 100 ms can stop with output
events still queued. In `xt-clock-barrier.c.inc`, the physically stopped
main-loop `xt_clock_barrier_complete` calls `xt_live_boundary` before its clock
reply. Add the output drain at that boundary, after actual input conservation
and before the clock reply. Preserve original stop/error handling. The output
helper must not write from MMIO, SPI, timer or vCPU callbacks.

The next host needs an explicit output-boundary witness; ordinary XTOP service
records have millisecond time and can coincide within one millisecond. Do not
infer raw-nanosecond alignment or a window identity from those records. A
separately versioned bounded panel record should follow the actually sent XTOP
service record on that same stream and bind its sequence, output connection and
device epochs, clock epoch/sequence, requested and actual raw nanoseconds, actual
physical stop, captured-change count and output failure/completeness. This is a
protocol design requirement, not an existing native receipt. Any partial write,
unavailable output, missing boundary, reset, sequence mismatch or time mismatch
leaves the device unavailable for another ADVANCE. A clock STOPPED reply remains
a clock result; it must not be described as output completeness.

Root acceptance should first repeat disabled/default/zero controls with every
literal and parsed terminal group and complete private NAND, then exercise the
stopped initial/service prefix before the sole clock owner releases boot. Repeat
the existing exact 64-frame input history with outputs enabled and retain the
complete output stream and boundary witness. Actual joined EOF on panel, clock,
input, QMP and stderr stays mandatory. Add at least one window ending before a
panel timer, an ordered on/off pulse, incomplete/overflow output and a reset or
disconnect between input admission and release. Previously failed gates stay
failed. This composition still requires new actual native evidence.

## Isolated C# ordered output owner

`scripts/emulator/xt/XtRawOutputOwner.cs` wraps the unchanged research
`XtRawOutputDecoder.cs`, SHA256
`ce77ddba9b0b9bc3373683be0b77790cf715254e97fbc07e4e162a59e16cbd3e`.
It retains an ordered bounded immutable-record queue instead of only the latest
latch, requires the exact stopped initial/service prefix, rejects stale owners,
invalidates readiness on reset/final/error/overflow and retains the first actual
unavailability reason. A new session requires a new current owner. It supplies
raw diagnostics only; `TransportReady` is not physical contact availability or
permission to release the guest. The future clock coordinator must independently
validate the actual stopped QMP state and the new boundary witness.

`tests/XtRawOutputOwnerTests.cs` contains controlled-byte checks for two changes
within the same millisecond, immutable packet retention, old owner replacement,
late Stop/Receive/consumer calls, both bad startup prefix times, reset/final,
latched channel failure, overflow and attempted same-owner restart. The files
have not been compiled or run. A root C#5 control build needs only those two
new files, the unchanged decoder and normal System assemblies; no WPF or guest.
These files are outside the normal shipping source list.

## Shipping edits after native acceptance

`XtFirmwarePanel.cs:75–86` needs a per-device runtime descriptor with private
storage and distinct panel/clock/input/QMP endpoints. Start with original `-S`,
start all owned readers, receive the output prefix, recheck stopped state and
then let the clock owner authorize boot. `:154–169` must recognize the bounded
XTOP and new boundary packets alongside XTTM/XTFB. No reader thread calls engine
or breaker methods. Graceful owned QMP quit, joined readers and storage worker
completion must precede a replacement process; current `:89–95` kill is only a
failed fallback. The separate storage proposal owns the seed/bundle changes.

`XtFirmwarePanel.cs:100–107` currently sends D/P/R independently. Once the
coordinator owns the guest, contacts are one complete stopped electrical
snapshot on its clock command and all raw frames are acknowledged before release.
Do not keep 100 ms D polling or P/R as competing writers. Key requests can be
queued to the same device owner and applied only at an acknowledged stop.

`PublixWindow.cs:80–85` must route pause, advance and step through the coordinator,
not directly through `Plant.Advance`. Keep requested raw time, actual raw time
and completed 1 ms plant ticks separate. Strict-v1 targets must be representable;
the full 60 Hz rational step needs the separately accepted clock-grid/pause
composition. Reset needs an explicit coordinated device/checkpoint contract and
must not silently erase private settings. `:122–125` can keep Bench ROM default,
but display selection alone cannot transfer controller authority.

The plant split is larger than extracting `PublixSimulation.cs:287–324`:

- `:228–286` contains C# mains protection, start demand, cooldown, transfer,
  synchronization permissions and breaker commands. Exclude those decisions
  when firmware owns the controller.
- `:289–293` computes host synchronization and governor/AVR commands;
  `:306–309` computes firmware-setting-based P targets, ramps and speed bias.
  Exclude those decisions too. Firmware mode accepts final hardware commands
  and independently established physical response rather than recomputing them.
- Keep site load/environment, physical faults, engine/alternator response,
  breaker movement and actual auxiliary feedback as plant responsibilities.
  A received final latch and a moved physical contact are distinct events.
- `BindLogic` at `:324` and shadow Toolkit meters/alarms/settings remain simulation
  backend activity. Bench mode must not present them as firmware readback. Use
  original Servlink and actual guest final states for that backend.

Use a single explicit controller owner, chosen only after healthy native
capabilities and the physical response contract are present. Firmware failure
freezes/reports an unavailable session; it must not quietly reenable the C#
sequencer, invent a command or reuse another device's last latches.

## Relay path and physical constraints

The original final-state proof and generic manufacturer contact contract support
R04→CR1 engine run/start; R06/R07→CR2/CR3 generator close/trip;
R08/R09→CR4/CR5 main close/trip. Those paths need no ADC volts-per-count guess.
Use the accepted GPIO/expander final latches with actual direction/pad state,
not LogicsManager or staging values. No second inversion of a firmware breaker
operating setting is appropriate. Retain an unavailable route when output drive
or external circuit state is unresolved.

The CD REV5 E206/E207/E209 physical circuit still sits between that command and
the breaker. The text extraction identifies 86 b contacts in the trip/close
circuits and SEL OUT302 in the main-close relay path. The implementation needs
the full series/parallel circuit and actual contact state, not an unconditional
`Main.Command(true)` from R08 or a host synchronizer pretending to be SEL OUT302.
E-stop, circuit power/fuses, lockout and fault feedback likewise belong to their
documented physical circuits. Do not carry the current host's `sourceOk`, transfer
mode or sync permission into that path unless the CD explicitly wires a matching
physical interlock.

Current `Breaker` in `Simulation.cs:51–73` accepts software Boolean commands and
models mechanical/auxiliary response. Its constants 40/60 ms and 15 ms auxiliary
delay are existing simulation values, not physical site timing proved by this
review. Profile 5705/5715 are firmware breaker-monitoring settings, not measured
travel. A physical command follower needs independently supplied coil/contact/
travel behavior and must retain open/close failures and stuck auxiliary faults;
it must not reapply monitoring timers as the equipment delay. Simultaneous close
and trip, lost control power, contact pickup/release, spring charge, anti-pump
and GPIO31 supply/boost behavior remain unresolved unless separately evidenced.

AC terminal transfer, physical phase mapping, fitted converter/GPIO29, AI2 fuel,
AI3 utility-kW 4–20 mA, MPU teeth and analog bias conditioning remain evidence
gaps. Firmware PT/CT/calibration settings are software interpretation, not the
fixed physical transfer. Current aggregate RMS/Hz/P/Q is not a phase waveform.
Native numerical raw fixtures can exercise the loop but cannot be relabeled as
live utility/load sensing. AO3's later 250 ohm output test does not calibrate AI3.

The CD revision C dated 27 November 2023 remains site authority under the later
commissioning review; this plan applies no later override and changes no timer,
rating, settings, parity or version. Native queue/output correctness, physical
closed-loop behavior and sustained fleet speed require separate actual evidence.
