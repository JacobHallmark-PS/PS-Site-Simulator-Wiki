# Owned input admission source proposal

This isolated C# 5 proposal implements the original XTAI/XTAK v2 wire codecs and an input admission/boundary ledger. It keeps timestamps and eighteen raw u16 words unchanged, hashes the entire original request, and returns diagnostic receipts. It does not convert utility or generator voltage/current into ADC words, change settings, dispatch a plant step, start a guest or select a shipping build. Physical sample calibration and plant authority remain unavailable in this proposal.

The current source record is `artifacts/xt-research/qemu/profiles/p2-owned-input-admission-source-agent-second/result.json`. The first record and its exact C# copies remain preserved. The successor changes the ledger only by an explicit warm-bootstrap scope comment; its complete byte inverse is recorded separately. C# compilation and the constructed/captured-message controls remain pending in these source records.

The protocol authority is the frozen cleanup source's `hw/ppc/xt-p2-ac-live-input.c.inc` and `scripts/emulator/xt/xt_p2_ac_live_wire_second.py`. Actual message vectors come from the joined `p2-live-output-composition-second-wire-native-root-first/composition-0` run: `input.tx` and `input.rx`. Every vector byte is bound to those captures, and the frozen Python reference checks the actual request hashes, reply fields and 16/16/32-frame full-drain chronology. No native run is repeated by this source workflow.

XTAI has an 80-byte header and up to 512 frames of 44 bytes, for a maximum request of 22608 bytes. A frame contains its original u64 timestamp followed by eighteen u16 raw words in the two original nine-word lane order. All integers are big-endian. The original cadence is 100000 ns. XTAK is exactly 112 bytes and includes native connection/device/clock ownership, input sequence, actual/target time, count/first ordinal, the 32-byte hash of the original request, and six state bits. The codecs preserve arbitrary full-width native rejection fields and unavailable actual-time sentinels.

BEGIN has input sequence 1, first ordinal 1 and zero frames. Its request target is the first future source time; the native BEGUN reply target is zero. After BEGIN, a COMMIT has the next input sequence and source ordinal, an exact actual stopped time and a window of at most 512 × 100000 ns. Its count includes a sample at the target: `floor((target - nextSource) / period) + 1`, or zero when the target precedes the next source time. Every declared frame timestamp must equal that cadence. The ledger's even-time requirement is the stricter host contract for the frozen shift = 1 configuration; it is not an invented native wire field or a physical sample calibration.

The input and clock sequence spaces remain distinct. In the actual capture, input COMMIT sequences 2/3/4 accompany clock ADVANCE sequences 3/4/5. This input ledger couples the admitted window's actual clock epoch and target to the recorded clock request. The independent clock ledger remains responsible for its own sequence ordering, exact XTCA acceptance and the output rendezvous.

Admission requires an exact ACK of every request byte, identity, count, ordinal and stopped time. The coordinator consumes that admission before recording its actual clock ADVANCE. Admission alone cannot complete a raw sample. A native BOUNDARY reply may still own one active sample and one sample due exactly at that boundary. The ledger retains those original immutable samples and their ordinals. It permits monotone due-to-active or due-to-completed progress observed by the next admission, retires completed carry only when that admission is consumed, and appends the next original raw frames. A boundary with carried samples is distinct from full drain. Flags 19 describe the stopped, begun, fully drained boundary; EOF cannot forgive active, due or pending work.

The accepted/started/completed ordinal accounting is derived from the frozen native error-zero ACK/flag contract and the ledger's original sample ownership. It is not an independent observation of guest DMA lanes, destinations or register activity. Actual original RX/DMA diagnostics, complete EOF joins, private NAND preservation and terminal comparisons remain separate required gates.

The actual captured warm startup remains unavailable for physical plant publication. Its first 25 s clock ADVANCE at epoch 9, sequence 2 occurs before input BEGIN because the native source readiness check needs guest-configured DMA. HELLO at clock epoch 0/time 0 and the later input BEGIN sequence 1 at time 25 s cannot attest input completion for that earlier clock phase. This ledger creates no external clock-phase validation and supplies no substitute current-epoch input proof. A future explicitly diagnostic boot-only phase with no plant publication, or a separately proved hardware-ready stepped boot using actual raw input, is required. The captured-message controls exercise only the later input protocol.

Each ledger has one readonly typed token for its lifetime and no owner replacement or restart API. The actual coordinator must create it once per real connection, after the fresh single-use token's clock claim succeeds and before exposing an input endpoint. A failed clock claim must not construct or reactivate a panel/input owner. Reset or transport failure permanently retires this input attempt. The coordinator must hold one ownership lock across actual QMP status, clock/input/output validators, the panel framer and all readers/writers. It must check the actual panel framer both before a full rendezvous is consumed and before the next clock advance is armed. Every input admission and boundary receipt reports `PhysicalPlantAuthority = false`.

The current source verifier emits fresh frozen input C# copies and the root-only compile plan:

```powershell
& artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/verification/verify-xt-owned-input-admission-source-second.py --output <fresh-workspace-profile>
```

Root compiles these exact seven source files with the existing .NET Framework compiler into a fresh controlled-test executable, preserves its compiler diagnostics, then runs it and retains exit/stdout/stderr:

1. `scripts/emulator/xt/XtDeviceConnectionToken.cs`
2. `scripts/emulator/xt/XtClockBarrierCodec.cs`
3. `scripts/emulator/xt/XtOwnedClockPhaseLedger.cs`
4. `scripts/emulator/xt/XtInputLiveCodec.cs`
5. `scripts/emulator/xt/XtOwnedInputAdmissionLedger.cs`
6. `scripts/emulator/xt/XtP2CapturedInputVectors.cs`
7. `tests/XtOwnedInputAdmissionLedgerTests.cs`

The options are `/nologo /langversion:5 /target:exe /main:XtOwnedInputAdmissionLedgerTests /r:System.dll`. The controls combine actual native message literals with explicitly constructed raw ownership cases. They cover every reply split at 1 through 111 bytes, exact frame hashes and immutable words, inclusive cadence, zero-frame/max-frame windows, active/due carry and full drain, distinct sequences, stale owners, late/native errors, reset, partial EOF and extra bytes. Running those controls accepts the isolated C# codec/ledger only; actual transport startup, warm bootstrap, physical conversion and continuous fleet operation remain required work.
