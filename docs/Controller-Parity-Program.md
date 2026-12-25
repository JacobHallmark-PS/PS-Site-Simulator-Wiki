# Controller parity and standalone firmware program

Status: active research and implementation, not a claim of full parity. First target: easYgen 3500XT P2, release 2.15-0 build 53419. Jacob accepts any XT as the first target; the connected P2 supplies a physical reference. Shared boards do not by themselves prove firmware, peripheral or variant compatibility.

Current continuation guide: [Controller-Parity-Handoff.md](Controller-Parity-Handoff.md), updated 17 September 2026. This file retains chronological milestone history; the initial inventory and implementation-order states below describe the start of the program and are superseded by later milestones.

## Required outcomes

1. Site packs reproduce their documented installed systems, including device behavior, wiring, protection, timing and failure recovery. CD sets and later site markups retain precedence.
2. A standalone controller uses the same controller behavior as the site instance, with explicit simulated terminals and independent settings, clock, storage and communications.
3. Matching Toolkit connects, identifies the controller, reads and writes supported settings, monitors live values, saves/reloads settings and reconnects after restart.
4. A firmware execution backend loads and executes the original supported firmware payload. Package inspection, reading settings and reimplementing behavior are separate milestones, not substitutes for this outcome.

## What exists

- `ControllerProfile.cs` imports supported real WSET snapshots. It is not a complete device parameter store or a WSET round-trip implementation.
- `FrontPanelModel.cs` is directly coupled to `Plant` and generator state; Publix has its own panel model. A shared presentation helper does not yet create a reusable controller runtime.
- `CommsKernel.cs` constructs modeled CAN and Modbus traffic. No Toolkit service endpoint or firmware executor was found in the inspected source.
- The repository contains matching P2 SCP, SID and WTool assets. Prior resource extraction and payload inventories are retained under `references/analysis`.
- Physical photos and live Toolkit observations are recorded in `Easygen-Photo-Review-2026-09-16.md`.

## Firmware feasibility evidence

`scripts/emulator/xt/firmware/inspect-xt-firmware.py` parses SCP segments as data, checks contiguous writes and lengths, hashes payloads, and inspects ELF headers and undefined symbols. It does not run vendor commands, extract paths supplied by a package, flash hardware, or execute firmware. Its reproducible output is `data/xt-p2-firmware-inspection.json`.

The P2 USB package contains three ELF32 big-endian modules, machine 20, type 1, entry zero: VxService.out (245 undefined symbols), EG3500XTP2.out (254), and ServicePack.out (30). Machine 20 identifies PowerPC; type 1 identifies a relocatable object, not a standalone boot image. See the [PowerPC ABI](https://refspecs.linuxfoundation.org/elf/elfspec_ppc.pdf) and [ELF header specification](https://refspecs.linuxfoundation.org/elf/gabi4%2B/ch4.eheader.html).

Observed imports include task, semaphore/message-queue, interrupt, memory, file, network and MSCAN controller services. These are direct dependency evidence. They are not yet a complete board map or proof that this package includes its OS/BSP. A firmware backend needs relocation, dependency resolution, processor execution, scheduling, peripheral interfaces and persistent storage with verified semantics. Imports may resolve between modules; the counts above are not counts of missing OS services.

Woodward documents Toolkit USB/Ethernet connectivity in its [connection guidance](https://support.woodward.com/b/power-generation/en-US/kb/articles/how-i-can-toolkit-interface-to-easygen-3000xt-controls). The exact handshake, framing, data typing, access rules and write semantics still need evidence. Do not assume a Modbus listener is sufficient for Toolkit.

Woodward also offers [easYsim](https://www.woodward.com/products/industrial/easysim/). Its published features make it a possible comparison resource; they do not establish availability of a reusable local firmware runtime or arbitrary firmware loading. No purchase or vendor contact has been made.

## Implementation order and acceptance

| Work | Required acceptance evidence | State |
|---|---|---|
| Firmware inventory and dependencies | Reproducible hashes, validated segments, processor/object identification, imports | First P2 package inspected; execution remains open |
| Parameter schema and settings | Types, bounds, enum numeric mappings, IDs, access, units, manager structures and provenance; import/export round trip without lost fields | Import partial; complete schema/round trip open |
| Shared standalone runtime | Same controller core in site and bench; explicit input/output ownership, per-instance state, deterministic time | Architecture extraction open |
| Manager and PID editing | Validate edits, execute resulting logic, confirm source/invalid-data handling and persistence against hardware | Open |
| RTC and action parameters | Separate staged values and apply commands; date validation, time zone/DST, restart/reset behavior and access checks | IDs observed; behavior open |
| Display and diagnostics | Native visibility rules, OEM resources, all states and diagnostic transitions compared with hardware | Photo correction partial |
| Toolkit interoperability | Real Toolkit identity/read/write/save/reload/reconnect tests against a local endpoint with captured comparison evidence | Open |
| Firmware executor | Unmodified payload loaded and relocated, dependencies resolved, verified execution reaches identifiable controller behavior | Open; runtime/board dependencies unresolved |
| Multi-controller behavior | Discovery, alignment, message timing, stale/loss/recovery and system-update traces | Open |
| Site parity | All applicable capability paths and abnormal/restart cases verified against site evidence and physical/authoritative traces | Open; existing weighted ledgers remain authoritative |

Keep the reference-model backend usable while assessing firmware execution. Both backends should expose the same terminal, clock, storage and communications boundary. The application chrome and site packs remain shared. Unimplemented behavior must not return plausible success or healthy values.

## Verification rule

100% is a claim for an explicit device/revision/site scope. Every required capability needs expected behavior, evidence, implementation, verification results and remaining limitations. No menu screenshot or passing internal test certifies complete controller behavior. Keep unsupported firmware revisions rejected or explicitly experimental. Do not increase parity scores merely for this program, static analysis or new tests.

Next concrete work: inspect the complete SID/WTool parameter descriptors and module cross-dependencies; choose the execution boundary from those findings; implement the reusable parameter store and evidence-backed edits while protocol/runtime research continues. No real controller firmware changes are needed for these steps.

## Parameter-definition milestone

`scripts/emulator/xt/firmware/catalog-xt-sid.py` successfully catalogs the matching compressed SID: 6,311 DataItem definitions, retaining original XML for types, bounds, expressions, communication mappings and access metadata. The reproducible output is `artifacts/xt-research/p2-sid-catalog.json`; definitions are not assigned invented live values. The SID explicitly names Servlink and CANopen communication mappings and `ServlinkSaveValues` as its nonvolatile protocol. This confirms that Toolkit interoperability work must address the service protocol rather than infer it from the existing Modbus model.

Reproduce static inspection with Python:

```text
python scripts/emulator/xt/firmware/inspect-xt-firmware.py references/originals/woodward-firmware/EG3500XTP2_2.15-0_53419_usb.scp data/xt-p2-firmware-inspection.json
python scripts/emulator/xt/firmware/catalog-xt-sid.py "references/originals/woodward-firmware/EG3500XTP2 2.15-0_53419.sid" artifacts/xt-research/p2-sid-catalog.json
python tests/test_xt_firmware.py
```

Four inspector/compiler tests pass, including malformed/truncated input rejection and big-endian ELF identification. The supplied firmware package was inspected successfully. These checks do not execute controller code or establish parity.

## Service-definition implementation

`src/XtServiceDefinition.cs` now reads the matching compressed or XML SID without vendor object instantiation. It retains 6,311 DataItems, 222 LogicManagers and 124 StructureItems, parameter paths, enum numeric mappings, explicit write levels and Servlink handles. XML external entities/DTDs are rejected. The Python catalog also retains structured items and event definitions.

`XtSettingsBank` is an independent staged scalar-settings bank, intended as a component of the standalone backend. It validates explicit bounds, finite numbers, integer representation and enumeration membership; rejects unresolved dynamic bounds/access defaults; and distinguishes ordinary writable settings from device actions and readbacks. It does not fill values from factory InitialValue fields. It does not yet load a WSET, persist edits, execute a setting's controller effect, or expose a protocol service. Those limits are explicit so a successful staged write cannot be mistaken for a working controller function. It is not yet wired into site panels.

`scripts/emulator/tests/test-xt-service.ps1` passes 29 assertions against the actual matching SID and focused malformed/access/bounds fixtures. Checks include instance isolation, failed-write atomicity, rejection of device commands as settings, actual IP/PID boundaries and enum encoding. This is the first reusable metadata component, not closure of manager editing or Toolkit compatibility. Next implementation work is lossless settings import/export and controller-effect bindings, followed by manager structures and action semantics.

## WSET preservation and scalar persistence

`src/XtSettingsDocument.cs` retains the complete imported WSET JSON graph, including unmodeled settings, descriptors, IDs/references, header fields and manager structures. Unedited export returns the exact original bytes. Supported BasicParameter scalar edits are checked against the matching SID identity, parameter ID and Servlink handle, plus SID and snapshot write access. Numeric values and enum labels are written into the existing cache representation. Derived values and unsupported representations remain rejected; supported AnalogManager structure edits are described below. SaveCopy creates a new file and refuses to overwrite an existing file.

The extended service tests use the supplied Publix 208 V standard 2.15 settings export. They compare the entire original and saved graphs, proving one changed leaf for an IP-octet edit and two for an additional Home screen data enum edit, with identical dictionary keys and array lengths throughout. Both reload through the full document reader and the existing controller-profile importer. The original site file is read only. These edits exercise offline persistence, not device/network behavior.

The original ten-byte WSET envelope is preserved and its JSON payload recompressed after edits. Toolkit acceptance of a modified output has not yet been verified; do not describe the serializer as certified Toolkit-compatible. No test file has been loaded into the physical controller. The staged settings bank and complete WSET document remain separate components pending shared runtime integration.


## AnalogManager settings and encoding correction

The offline document editor now supports typed AnalogManager source, constant, function and unary-operator fields through the matching SID structure. It validates enumerated sources/functions and finite constants, checks access and firmware identity, and changes only the selected field. Packed unary edits preserve neighboring bits. The service suite passes 63 checks, including byte-identical unedited export, unchanged unrelated graph fields, and reload through the existing profile reader. These components are not yet connected to the site menu editor or a Toolkit endpoint.

The authoritative `ENUM_staUnary` mapping is 0 = Not, 1 = passthrough, 2 = True, 3 = False. The P2 2.15 SID and standard Publix WSET agree with the Destin GEN1 P1 2.15 and LS6 2.11 exports and the Edinburg P1 2.15 export. Both compilers previously reversed 2 and 3. The corrected generated definitions change four manager entries per Walmart site: GEN1/GEN2 manager 6236 (reboot timer run enable) and 5214 (AO2 second unary operator). No protection pickup or transfer timer setting was changed.

The correction exposed an older initialization workaround documented in `docs/releases/Easygen-0.20.md`: forced-false timers were assigned an arbitrary large elapsed value to prevent the reboot alarm at exercise start. That workaround is removed. A fresh `WoodwardLogic` starts its timer at zero and evaluates the imported reboot limit normally. Site hosts explicitly use `ForRunningSite`: only the configured, continuously enabled timer feeding the named Easygen Reboot Alarm is initialized at that site's underrun threshold. This is a declared exercise initial condition for an already-running controller, not a measured controller uptime or a claim about firmware power-up sequencing. Real boot timing, alarm suppression and restart acknowledgement still require hardware evidence.

Targeted checks pass: 18 manager-logic tests, 42 front-panel/profile tests, 63 SID/WSET checks, and four Python inspector/compiler tests. The first full regression exposed the initialization problem above. After its correction, `scripts/build.ps1 -Full` passed all 23 existing controller/site suites, pack verification, UI verification and clock verification. The 63-check XT service suite passed separately and is now included in future full builds. The complete run is recorded at `artifacts/xt-research/full-build-after-unary.log`. No parity scores were increased.


## Installed Woodward LDSS emulator assessment

The installed `C:/Program Files (x86)/Woodward/EmulationBase` contains `sim_EG3000XT.dll` and `sim_GC3000XT.dll`. Its own **LDSS Emulation Tool HELP, Version 1.2** states that it uses parts of the original application code for LDSS decisions and inter-node communication. It explicitly excludes full system dynamics and requires a tool version matching the devices. It documents Modbus/TCP on port 502, functions 3 and 16, generated per-project register lists, and Toolkit WSET generation using application package files. These are useful potential comparison/integration facilities; they do not establish a Servlink endpoint or the ability to load unmodified PowerPC firmware. The documented unlicensed scope is up to two group controllers with four generators per group; no license changes were made.

The help was inspected through the installed app; a partial text capture (truncated after approximately 20,000 characters) is retained in `artifacts/xt-research/emulation-help.txt`. File identities/hashes are in `data/xt-installed-emulator-evidence.json`. A local one-node example opened a blank view and established no operating-model or communications result. It was closed after inspection. No physical-controller settings were written. A properly grouped vendor example and matching-version evidence are needed before using this tool as a behavior oracle.

For the XT Toolkit path, Woodward's [Toolkit PC software guide](https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/B37917_B.pdf) shows the XT TCP connection using Servlink on port 666. That is distinct from the installed LDSS emulator's documented Modbus interface. Protocol compatibility remains open.

## Firmware loader prerequisites and relocation primitives

Static inspection now validates ELF section payload ranges, names, symbol tables and relocation references. It inventories allocated sections, zero-fill sections, exported-symbol counts, relocation forms/types, and candidate providers within the supplied package. Candidate names are not proof of ABI compatibility or successful linkage.

| Module | Allocated bytes before alignment | Relocation entries | Defined global/weak symbols | Imports with package candidates | Remaining external imports |
|---|---:|---:|---:|---:|---:|
| VxService.out | 199,002 | 7,508 | 731 | 0 | 245 |
| EG3500XTP2.out | 5,126,860 | 234,208 | 13,875 | 2 | 252 |
| ServicePack.out | 8,638 | 226 | 36 | 0 | 30 |

All observed relocations are RELA with explicit addends. The six observed PowerPC types are ADDR32 (1), ADDR16_LO (4), ADDR16_HA (6), REL24 (10), UADDR32 (24), and REL32 (26). The main application has candidate providers for `VxDirectorySyncActive` and `VxUserVersion` in VxService; the other imports still need runtime/BSP implementations. See the updated `data/xt-p2-firmware-inspection.json` for exact names and section sizes.

`scripts/emulator/xt/firmware/xt_ppc_relocation.py` implements these six big-endian fixups according to [PowerPC ABI Table 4-8](https://refspecs.linuxfoundation.org/elf/elfspec_ppc.pdf). It requires explicit addresses, rejects unsupported types, invalid ranges/alignment and out-of-range branches before mutation, and preserves branch opcode/link bits. No board memory map is invented. Nine Python tests pass, covering package validation, ELF imports/definitions/relocations, malformed references and ranges, all six fixup types, high-adjust rounding, signed branch boundaries, and failed-write atomicity.

This is a loader primitive, not execution of the supplied firmware: section allocation, symbol resolution, relocation of the complete modules, constructors, OS scheduling, device I/O, startup and Toolkit service behavior remain unfinished. The 23 controller/site suites passed in the prior implementation milestone; this milestone changes research tools only and does not increase parity scores.


## Complete-module diagnostic linking

`scripts/emulator/xt/firmware/xt_elf_link.py` now builds section buffers from the actual package, respects declared alignments, zero-fills BSS/common storage, resolves local/absolute and unique cross-module symbols, and applies supported RELA entries. It preserves source bytes, rejects overlapping allocations, reports ambiguous/missing references, and resets each attempt from the original data so a retry cannot retain stale fixups. Duplicate common definitions requiring coalescing, implicit-addend REL, and unresolved/ambiguous symbol policies remain outside this initial loader's supported scope. It does not execute constructors or firmware instructions.

The actual modules contain additional SHN_COMMON storage: six symbols totaling 1,788 bytes in VxService and 1,950 symbols totaling 6,418,767 bytes in the main application. These use alignments of 1, 2, 4 or 8 bytes. Common storage is allocated according to the [ELF symbol-table specification](https://refspecs.linuxfoundation.org/elf/gabi4%2B/ch4.symtab.html), rather than counted as missing runtime code. Zero-sized linker markers such as `_SDA_BASE_` can lie beyond their section; they are address values, not sized objects to be dereferenced during loading.

The reproducible diagnostic audit uses **synthetic test addresses**, supplied explicitly; they are not physical XT addresses:

```text
python scripts/emulator/xt/firmware/xt_elf_link.py references/originals/woodward-firmware/EG3500XTP2_2.15-0_53419_usb.scp data/xt-p2-link-audit.json --base VxService.out=0x10000000 --base EG3500XTP2.out=0x11000000 --base ServicePack.out=0x12000000
```

| Module | Image span including alignment/common | Applied fixups | Fixups waiting on external symbols | Remaining external symbols |
|---|---:|---:|---:|---:|
| VxService.out | 200,800 bytes | 5,079 | 2,429 | 245 |
| EG3500XTP2.out | 11,545,868 bytes | 230,745 | 3,463 | 252 |
| ServicePack.out | 8,640 bytes | 146 | 80 | 30 |

At these explicit addresses, 235,970 fixups apply with no range/alignment/type failures; 5,972 still await external symbol definitions. The report correctly returns `relocation_complete: false` and `execution_verified: false`, retains each unresolved name/reference count, and hashes each diagnostic section buffer. No incomplete image is written as a bootable artifact and no runtime-success stubs are synthesized. Successfully producing the audit is not successful firmware loading.

Fourteen focused Python tests pass, covering the prior package/fixup checks plus allocation boundaries/overlap, unresolved-import handling, internal and cross-module references, ambiguity, retry reset, aligned zero-filled common storage and linker markers. No controller/site runtime code changed during this milestone. Next firmware work remains runtime/BSP interface definition and evidence for initialization/execution; site/menu and Toolkit interoperability gaps also remain active.


## First execution of firmware leaf functions

`scripts/emulator/xt/xt_cpu_probe.py` now executes selected functions from the original P2 firmware in Unicorn's PPC32 big-endian CPU emulator. It uses the preceding diagnostic loader and the same explicitly synthetic module layout. This is instruction execution from the vendor payload, not a rewritten implementation of the tested functions. Unicorn's generic CPU mode is not yet established as the XT processor/board model.

The initial real-package probe calls `Swap4Bytes` with four values (zero, 0x12345678, 0xDEADBEEF, and all bits set) and calls `Crc16CcittNext` for each byte of `123456789`, starting at 0xFFFF. All four byte-swap outputs match independent byte-order conversion; all nine CRC steps match Python's independent `binascii.crc_hqx`, ending at 0x29B1. The 13 calls execute 135 firmware instructions. `data/xt-p2-cpu-probe.json` records the original package hash, code hashes, disassembly, executed addresses, inputs and expected/actual outputs.

The probe requires a completed relocation audit (which may report unresolved imports elsewhere). It stops on unresolved instruction/data bytes, reads of mutable or uninitialized storage, writes, calls, interrupts, execution outside the selected function, or instruction/time limits. It supplies no successful stand-in for an OS service. Missing imports elsewhere remain unresolved; the complete modules remain incompletely linked. The register arguments and return sentinel are test-harness values, not controller initial state or a board memory map.

Dependencies are pinned in `scripts/emulator/xt/xt-research-requirements.txt` (Unicorn 2.1.4 and Capstone 5.0.9), installed locally under ignored `artifacts/xt-research/python`. Reproduce:

```text
python -m pip install --only-binary=:all: --target artifacts/xt-research/python -r scripts/emulator/xt/xt-research-requirements.txt
python tests/test_xt_cpu_probe.py
python tests/test_xt_firmware.py
python scripts/emulator/xt/xt_cpu_probe.py references/originals/woodward-firmware/EG3500XTP2_2.15-0_53419_usb.scp data/xt-p2-cpu-probe.json
```

Nine CPU-boundary tests and fourteen package/linker tests pass. CPU-boundary tests independently check return values, read-only data access, rejection of unresolved code/data, mutable reads, writes, outside branches, calls and system calls, and loop termination. Relocation attempts now record unresolved byte ranges and invalidate prior audit state before retrying. No controller/site runtime code changed and parity scores remain unchanged.

This proves only the tested arithmetic/helper execution path. Controller startup, constructors, scheduled tasks, OS/BSP services, I/O, protection behavior, real timing, communication, and Toolkit connection are still unverified. The firmware goal is not complete. [Unicorn's official documentation](https://www.unicorn-engine.org/docs/tutorial.html) describes the CPU-emulation API used here; it does not supply the missing XT board model.


## Toolkit serial message framing

The installed public API in `ServlinkSerialEncoding.dll` exposes Packet factories and a stream writer. Inspection and memory-only calls to this library produced the authoritative vectors in `data/servlink-serial-vectors.json`, including the installed assembly version and SHA-256. `Servlink.dll` separately exposes connection/session, request and firmware-loader APIs; their presence is not an implemented service endpoint.

`src/ServlinkSerialFrame.cs` now encodes and validates complete **message** frames. The observed format uses start byte 0x01, header 0x20 plus a four-bit sequence number, unescaped message data for CRC calculation, delimiter 0x03, and CRC high byte followed by low byte. CRC starts at 0xFFFF and uses the reflected 0xA001 polynomial over header and payload, excluding the framing delimiters. Bytes 0x01, 0x03, 0x0D, 0x10, 0x11 and 0x13 are escaped as 0x10 followed by the byte XOR 0x20, including when present in the checksum. The implementation restricts sequence inputs to 0–15; callers must perform rollover (the observed vendor factory masks larger values).

`scripts/emulator/tests/test-servlink-serial.ps1` passes 8,384 checks using the installed vendor encoder as an independent comparison source. It compares exact output for 4,128 messages: all 16 sequence numbers with an empty payload, a payload containing all 256 byte values, and every individual byte payload. It also decodes each vendor-produced message and rejects the tested truncations and single-bit corruptions. It compiles as C# 5/.NET Framework without linking or shipping the vendor DLL; the test invokes the installed encoder in memory via its public API. The script accepts a `-Library` path and fails explicitly if that comparison dependency is unavailable.

Scope remains limited to complete serial message frames. Connection/slave negotiation, resend handling, incremental stream recovery, message-size limits, service request/reply semantics, security/access-level behavior, persistence commands and a real Toolkit session remain open. Connect-frame vectors are retained as observations but no meaning is invented for the factory's integer argument. This serial transport is not claimed to be the TCP transport, and no new network/COM endpoint was opened. The connected controller was not written. No parity scores changed.


## Toolkit TCP request framing and read-request evidence

Memory-only calls to the installed `Woodward.Servlink.Tcp.Packet` writer verify the TCP client frame: type byte, two-byte big-endian payload length, then payload. Message type is 1. Connect type is 0 with four payload bytes containing two big-endian 16-bit words. Their negotiation meaning has not yet been verified and is intentionally not assigned in the implementation.

`src/ServlinkTcpFrame.cs` implements message/connect encoding and a bounded incremental **client-request** reader. It handles fragmented and coalesced requests, emits independent payload copies, rejects unsupported request types/connect shapes and configured receive-size violations, detects incomplete input at end-of-stream, and requires explicit reset after a framing failure. It neither assumes serial framing on TCP nor opens a network listener.

`scripts/emulator/tests/test-servlink-tcp.ps1` passes 75 checks against the installed Servlink 1.1.255.0 packet writer. Cases cover zero-length through 65,535-byte messages, several fragment sizes, the two connect words across byte boundaries, combined messages, invalid headers, limits, truncation and reset. The locally installed library is a comparison dependency only; the simulator framing component has no vendor assembly dependency. Source identity and observed vectors are recorded in `data/servlink-tcp-evidence.json`.

The same library's public request serializers emit these read-request bytes: QuerySupportedFunctions 0x01, GetRunStatus 0x12, GetSymbolTableSize 0x21, GetControlIdentifier 0x52, and GetApplicationIdentifier 0x54. No device request was sent. Controlled calls to its reply decoder accepted a first byte of zero as successful in the tested cases and interpreted tested nonzero values (1, 2, 18, 82, 84) as failures. These synthetic decoder observations do not establish the physical controller's error semantics, valid identity contents, feature bitmap layout or status behavior. No replies or healthy/default controller values have been fabricated from them.

Connection negotiation, server-reply framing, service payloads, real access checks, settings effects/save/restart, a verified Toolkit session, and firmware/controller execution remain open. Site runtime behavior and parity scores are unchanged by this transport milestone.


## Verified identity replies and native run status

Further public API inspection identifies TCP connect arguments as `inBufferSize` and `outBufferSize`, in that order. `ServlinkTcpFrame.EncodeConnect` now uses those names. The fields' negotiation lifecycle and server-side limits still require verification; the names alone do not establish a working connection.

Memory-only calls to the vendor request decoder verify successful identity replies as a zero result byte followed by a null-terminated ASCII identifier. The actual SID identifier `EG3500XTP2 2.15-0_53419` is accepted unchanged by its GetApplicationIdentifier decoder. Testing result codes 0–255 confirms that the decoder marks 255 unsupported and 254 security lockout. These observations extend `data/servlink-tcp-evidence.json`; they remain client-decoder evidence, not a physical-controller trace.

`src/ServlinkReadOnlyService.cs` provides reference-backend bindings for application identity (0x54), an explicitly supplied instance identifier (0x52), and an explicitly supplied native run-status byte (0x12). Null/unavailable bindings and all unimplemented single-byte commands return unsupported. It rejects unparsed multi-byte request shapes and lossy/embedded-null identifier text. It implements no writes, restarts, security changes or firmware actions and has not been connected to a listener or site runtime.

The initial test correctly failed when run status was treated as a Boolean. The vendor decoder regards native status zero as controlling and tested nonzero values as not controlling. The final adapter therefore forwards a caller-supplied native byte; it never derives this status from engine running, AUTO/STOP mode or breaker state, and never chooses an arbitrary nonzero status to represent false. The controller runtime must provide a verified status binding before that read can succeed.

`scripts/emulator/tests/test-servlink-service.ps1` passes 269 checks through the installed vendor reply decoder, including identity parsing, changing native status, unavailable values, unsupported commands, invalid identities and request-shape rejection. `SIM-TEST` is only a test instance identifier, not a copied physical serial number or a running simulated controller identity. The TCP framing suite still passes 75 checks. These are service encoding components, not a verified Toolkit session, full settings service or firmware runtime. No physical-controller changes or parity score increases occurred.


## Combined vendor TCP-reader and service-decoder verification

`scripts/emulator/tests/test-servlink-tcp-reader.ps1` now tests our encoded frames against the installed `Woodward.Servlink.Tcp.Reader`, extending the earlier writer comparison. A bounded in-memory stream provides the read-timeout property required by that reader and limits each read to a chosen fragment size; it does not model network timeout behavior.

Six checks pass. Five deliver combined connect/message frames at fragment sizes 1, 2, 3, 7 and 65,535, checking frame order and exact payload contents. The sixth sends the read-only service adapter's application-identity reply through our TCP encoder, the vendor TCP reader, and then its GetApplicationIdentifier decoder. The identifier survives unchanged when delivered one byte at a time. This verifies the complete tested **in-memory reply path**, not a live connection.

The test uses installed vendor assemblies plus a .NET SDK netstandard compatibility reference for compilation; none is copied into the simulator or redistributed. It is an explicit research verification script rather than an added dependency of the routine build. Its result is retained in `data/servlink-tcp-evidence.json`.

Verified scope now includes the tested type-0/type-1 reply frame shapes and the framed application identity. Other reply types, negotiated buffer limits, connection ownership/reconnect, service discovery, actual Toolkit UI connection, real settings reads/writes/save, and runtime/firmware behavior remain open. No listener, COM session, physical-controller write or parity score change occurred.

## Local vendor-client connection verified

`src/ServlinkReadOnlySession.cs` now joins the bounded TCP request reader and read-only service into an experimental stream session. The first frame must be a connect request; repeated connects, smaller peer buffers outside the verified contract, oversized replies and incomplete frames are rejected. The host owns the stream and its lifetime. No persistent listener or application integration is added.

The installed vendor connection implementation subtracts three header bytes from each connect-reply buffer word. Our session advertises payload limits plus those three bytes. `scripts/emulator/tests/test-servlink-loopback.ps1` verifies a real socket connection on an ephemeral IPv4 loopback port using the installed `Woodward.Servlink.Tcp.Connection`: negotiated request/reply payload limits of 128/256 bytes, application identity, unavailable native status reported as unsupported, a subsequent instance-identity read, and orderly disconnect/server cleanup all pass. The instance identity `SIM-LOOPBACK` is explicitly a fixture.

An initial timeout came from the test passing no callback dispatcher to the vendor connection. Its reply delivery requires `ISynchronizeInvoke`; the test now supplies asynchronous dispatch and does not change or patch the vendor library. The passing test uses the vendor's normal public connection/request APIs. It does not touch the connected physical controller.

This advances verification from memory-only decoding to a local TCP session with Woodward's client library. It does **not** establish a Toolkit UI connection, device discovery, complete settings services, security/access enforcement, writes/save/restart, or a booted firmware runtime. Smaller-buffer negotiation and reconnection remain unsupported pending evidence. Site behavior and parity scores are unchanged.
## Supported-function discovery

The installed vendor `QuerySupportedFunctions.ReadReplyArguments` consumes the bytes following the successful result as a list. Its session's `QuerySupportedFunctionsFinished` searches that list with a predicate comparing each byte to a function identifier; it is not a bit mask. This establishes both framing and the client-side interpretation.

The experimental read-only service now implements command 0x01 and advertises discovery itself plus only configured identity/native-status bindings. Missing bindings are omitted; an installed native-status provider remains a capability even when its current value is unavailable. No settings, programming, locking, or writes are advertised. The vendor decoder accepts the exact returned function list, and a real loopback vendor connection reads `01-52-54` before the existing identity/status sequence. The service suite passes 270 checks and the loopback test passes. This remains client-library evidence, not a physical-device capability trace or Toolkit UI validation.
## Embedded SID availability probe no longer terminates the session

Inspection of the installed `SidReader.IsSidAvailable` and `OnIsReadBytesSupported` establishes that the client probes ReadBytes first and signals SID unavailable when that request returns unsupported. `ReadBytes.WriteRequestArguments` writes three UInt32 fields (handle, begin index, desired count) after command 0x2B. A zero desired count requests metadata; a successful reply then contains byte count and datatype as UInt32 fields. Actual SID retrieval subsequently resolves the name `__SID` through GetValueHandle. These are installed client implementation observations, not a captured physical-controller exchange.

The experimental service previously rejected all multi-byte payloads, terminating this expected discovery path. It now recognizes the exact 13-byte ReadBytes request shape and returns unsupported because no embedded SID read binding exists. Other unparsed shapes still fail explicitly. It does not advertise or fabricate SID contents, handles, metadata or settings values.

The loopback suite now sends the vendor's real `ReadBytes(0,0,0)` request, checks its unsupported result, and successfully continues through discovery and identity reads on the same connection. The service suite passes 273 checks, including malformed ReadBytes shapes. A full vendor Session and Toolkit UI session remain unverified; implementing actual SID and settings retrieval remains open.
## Vendor Session startup over loopback

The loopback test now creates the installed `Woodward.Servlink.Session` around the negotiated TCP connection through its public `IConnectionBuilder` interface. The fixture builder only delivers that existing loopback connection; it provides no credentials and rejects unexpected reconnection. The vendor Session performs its own startup requests and reaches `IsConnected` with the expected application identity. Assertions confirm no embedded SID, no symbol-table support, and no I/O locking support. Disposal closes the server session cleanly.

This test deliberately uses `interfaceDescriptoinRequired=false`, the vendor constructor argument. It proves identity/discovery session startup without a required service definition, not readiness for settings screens. Supplying the actual matching SID, verifying settings reads and writes with their access rules, and testing the Toolkit UI remain required. The test uses no controller writes or authentication automation and changes no parity scores.
## Required real SID accepted by vendor Session

The loopback suite now exercises both constructor modes. With the definition required, it subscribes to the vendor `SidRequested` event and supplies the original local `EG3500XTP2 2.15-0_53419.sid` through Woodward's own `SidDocument` parser and public Session property. The vendor requests the definition and completes startup. Assertions reject a placeholder document and confirm identifier address 974848, most-significant-byte-first encoding, and populated descriptors. The vendor parser reports 10,265 parameter descriptors (its expanded representation, distinct from the raw XML DataItem count).

Both startup modes pass independently on fresh local socket sessions. This verifies local definition provision, not embedded SID download. Metadata describing save/security functions is not evidence that those functions work on this backend; no credentials, settings writes or security operations are performed. Actual parameter exchanges and Toolkit UI validation remain open.
## Scalar ReadValue transport binding

The installed non-exported `ReadValue` request encodes command 0x23 followed by a UInt32 handle, and decodes successful reply data using the supplied SID datatype descriptor. A vendor-serialized request confirms big-endian handle bytes. The read-only service now accepts this exact five-byte request and forwards the handle to an optional caller-provided native-byte binding. It prepends the successful result byte only when the binding supplies a nonempty, bounded value. Missing bindings/values return unsupported; no default value, handle lookup, datatype or access authorization is invented. Discovery advertises 0x23 only when a binding exists.

The vendor request serializer and unsigned 32-bit decoder verify the synthetic handle/value fixture `0x12345678` end to end in memory. This is expressly a protocol fixture, not a controller address or site value. Empty/oversized values and unavailable bindings are covered. The service suite passes 279 checks; both loopback Session startup modes still pass. Binding verified WSET/SID values and access rules to this interface, plus testing real settings reads through the vendor parameter layer, remain outstanding.
## Preserve explicit read-security metadata before settings binding

The original P2 SID contains 53 explicit Read security entries: 32 at level 4, seven each at levels 3 and 5, five at level 1, and one each at levels 2 and 11. The definition model previously retained only Write security. `XtServiceParameter.ReadLevel` now preserves explicit read levels independently of writes; absence remains null rather than an invented zero/default. The actual IP octet parameter 5330 has no explicit Read level and retains its explicit Write level 2.

The XT definition/settings suite passes 66 checks, including complete retention of the 53 restrictions and the 32 level-four restrictions. This is metadata preservation, not enforcement or authentication implementation. Default read access when XML omits Security, scalar datatype defaults, and runtime authorization still need verification before broadly binding WSET values to communications.
## First real WSET scalar read through vendor TCP client

The required-SID loopback fixture now loads the matching original Publix P2 WSET and obtains parameter 5330 from its saved scalar cache, checking firmware identity and octet range. Its test-only provider exposes the verified SID handle 2219840722; other handles remain unavailable. The value is not a default or live bench reading.

Woodward's parser resolves this actual SID parameter to signed 32-bit, Read security level 0 and Write level 2, despite absent explicit IsSigned/Read attributes in its XML. Assertions retain these exact observations without applying an unverified global default to other parameters. The client sends its own ReadValue request over TCP and decodes the reply with that actual SID datatype descriptor. The received value equals the WSET value 172. Both session-startup variants and the real-setting read pass.

This is one complete local saved-setting read, implemented as a scoped test fixture. It is not yet a general WSET provider, runtime authorization service, live-controller measurement, settings write/save implementation, or Toolkit UI validation. The earlier synthetic codec checks remain separate. No site configuration or physical controller was changed.
## 2,004 saved scalar reads verified over TCP; empty-value correction

The loopback fixture now matches the real WSET's scalar names exactly to the vendor-parsed SID. It finds 2,004 matches, all with vendor-resolved read level zero in this file. Each is encoded with its actual vendor datatype descriptor, decoded and re-encoded to verify stable native bytes, and mapped by its SID Servlink handle. Duplicate handles fail rather than choosing an arbitrary value. Restricted or absent values are not bound. This vendor-dependent mapping remains a test fixture, not a general production provider.

The test then sends all 2,004 ReadValue requests through the installed vendor TCP connection and real local service. Each decoded reply re-encodes to the expected saved-setting bytes. All 2,004 pass, as do both Session startup modes and the separate 279 service checks.

The broader test initially failed at parameter 7496 Unit: its saved empty string legitimately encodes to zero bytes. The service's earlier nonempty-value requirement was incorrect. It now treats a non-null empty byte array as a valid empty value and null as unavailable; oversized payloads remain rejected. This supersedes the nonempty constraint described in the earlier scalar-binding milestone. The real string descriptor and TCP decoder verify the correction. Structured settings, general runtime bindings, authenticated access, writes/save/restart, Toolkit UI and firmware boot remain open. No physical controller or site configuration was changed.
## Structured WSET codec coverage

The loopback research suite now also matches saved structure caches by exact name to the vendor SID's StructureParameterDescriptors. It checks read level zero before encoding, uses the actual StructureDescriptor, verifies the decoded element count, compares every original and decoded field string, and requires full byte consumption. No field layout, packing or ordering is invented.

For the matching original Publix P2 WSET, 51 structures containing 357 fields pass this in-memory vendor codec comparison. The existing 2,004 scalar reads still pass over TCP. The structure result is not a claim that all 124 SID StructureItems have saved values or are supported by the application, nor does it verify structured-request framing, writes, field access rules or Toolkit operation. Those remain open.
## Structured settings verified through TCP ReadValue

Inspection of the installed `StructureParameterValueCache.BeginRead` shows that it constructs ReadValue with the structure's Servlink handle and StructureDescriptor; `ReadFinished` retrieves that request's decoded TextValue. Thus the existing ReadValue operation is the evidenced request path for these structures.

The loopback fixture now binds the 51 previously codec-verified structures by their actual SID handles, rejects collisions with scalar handles, and reads each using the vendor ReadValue request with the real StructureDescriptor. Each received structure re-encodes to the original saved-setting bytes. All 51 structured reads pass over TCP, alongside all 2,004 scalar reads and both startup modes. No protocol mutation was necessary because the existing read adapter already handles these encoded values.

This extends transport verification to the 357 saved fields covered by those structures. The mapping still resides in the vendor-dependent research fixture; general application integration, live state, restricted reads, writes/save/restart, Toolkit UI and full firmware execution remain unfinished. No parity score changes are justified by these client-library tests alone.
## Reusable optional vendor snapshot reader

`src/XtVendorSnapshotReader.cs` moves saved-setting binding out of the test fixture into an optional installed-vendor adapter. It checks exact SID/WSET identity and verified byte order, matches names exactly, accepts only vendor-resolved read level zero, uses real datatype encoders and handles, rejects handle collisions/oversized values, and returns copies of encoded values. Unknown handles remain unavailable. It creates a fixed saved-settings snapshot, not live state, and performs no writes or authentication.

The loopback test now uses this component as its server provider while retaining its independent expected-byte audit. All 2,004 scalar and 51 structured TCP reads still pass. A mutation check confirms callers cannot change the stored snapshot through returned arrays. For this WSET, 2,695 other entries are explicitly listed as unavailable; this is incomplete coverage and must not be interpreted as a complete settings service.

The adapter is compiled only by the optional vendor-dependent verification path at present. The routine simulator build does not acquire a vendor-library dependency, and no installed DLL is redistributed. Standalone hosting, unavailable-entry classification, live runtime bindings, writes/save/restart and Toolkit UI verification remain open.
## Escaped-name mapping correction and remaining-entry classification

Investigation of unavailable entries found that ParameterName.ToString returns a display name, whereas WSET DelimitedName stores escaped periods. Vendor ParameterName.EscapedName directly returns the stored delimited name. Both the reusable provider and its audit now match with EscapedName. This corrects the earlier exact-name comparison, which was exact against the wrong representation.

Coverage increases to all 3,219 BasicParameter entries and all 124 stored structures (868 fields) in this WSET. All 3,219 scalar and 124 structure reads pass through the actual vendor TCP client. One structure field normalizes numeric text `100.0` to `100`; verification accepts equal invariant decimal values while still checking complete field counts and byte-identical re-encoding. Non-numeric changes and numeric value changes fail.

The remaining 1,407 entries classify as 868 StructureFieldParameter entries, 317 BitFieldParameter entries, and 222 LogicManagerParameter entries. The first groups include derived views of parent data, so these counts must not be presented as 1,407 independent missing controller values. Their relationship and client access paths still require verification, and logic-manager service support remains incomplete. This milestone supersedes the earlier 2,004/51 coverage totals. No physical-device parity score increase is claimed.
## Vendor structure cache and field-view verification

The loopback suite now instantiates the installed Servlink StructureParameterValueCache for each of the 124 saved structures. It invokes the cache's ordinary UpdateValue operation, waits for its ValueUpdated event, requires IsValued, and compares its resulting encoded value with the original saved bytes. All caches populate successfully over TCP. Event handlers are removed before their wait handles are disposed.

For each loaded cache, the test constructs the vendor StructureParameter and its ordinary StructureFieldParameter views using actual SID field descriptors. All 744 descriptors of that field-view type report valued data equal to the indexed parent cache value. No write is attempted; write constraint/scheduler arguments are unused in this read-only test. The remaining field descriptor types are skipped explicitly, not counted as verified. In particular this does not yet verify all 868 saved field entries or the 317 bit-field views.

This strengthens the earlier request-level evidence with the vendor data layer used for fields. It does not establish a working Toolkit screen, live values, writes, authentication or firmware execution. The provider's unavailable-entry count remains unchanged because it still lists entries without independent read bindings; verified derived views must not be confused with additional protocol handles.
## Packed structure-field views verified

The remaining descriptors in each structure's FieldParameterDescriptors include ordinary ParameterDescriptor instances backed by IBitFieldDataTypeDescriptor. The test resolves each descriptor's actual BaseParameterName through the SID, constructs the vendor parent StructureFieldParameter and BitFieldParameter, and compares the valued result with the descriptor's extraction from the TCP-loaded parent structure. Missing base descriptors and unexpected derived types fail explicitly.

All 248 packed operator-field views pass alongside 744 ordinary field views, 124 structure cache reads and 3,219 scalar TCP reads. The two packed views per structure are derived from a packed parent field; they are not independent additional controller handles. This covers those 248 vendor views, not all 317 saved BitFieldParameter entries or all remaining settings access paths. Logic-manager values, other packed views, write/save semantics, live operation, Toolkit UI and firmware boot remain unfinished.
## All saved logic managers read through vendor caches

`XtSettingsDocument.TryReadLogic` now resolves the WSET logic-manager value cache and returns copies of the ten explicit fields: three selector IDs, three unary operators, two binary operators and two delays. Incomplete values fail; no initial/default values are substituted. `XtVendorSnapshotReader` matches the actual SID logic-manager descriptors, requires read level zero and a handle, validates named operators against the vendor enums, and uses LogicManagerValue.WriteToStream to encode the saved configuration. Handle collisions still fail.

The loopback suite invokes the actual vendor LogicManagerParameterValueCache.UpdateValue for all 222 saved managers. Each cache loads over TCP, and every one of its ten decoded fields is compared to the WSET source. All 2,220 comparisons pass, alongside the scalar, structure and field-view tests. The separate XT definition/settings suite still passes 66 checks.

The reader now binds 3,219 scalar settings, 124 structures and 222 logic managers. Its 1,185 remaining unbound entries are the 868 saved structure-field views and 317 bit-field views; some views have higher-level verification already, but this count is not silently reclassified as full coverage. This verifies saved manager configuration reads, not execution of manager logic, live state, editing, save/restart, Toolkit UI or firmware boot. No parity score increase is claimed.
## Standalone saved-settings host

`src/XtSnapshotHost.cs` and `scripts/emulator/settings/start-xt-snapshot.ps1` now provide a separate executable for the verified read-only service. By default the script uses the original matching P2 SID and Publix WSET, listens only on 127.0.0.1 port 666, and exits after 600 seconds. `-Sid`, `-Settings`, `-Port`, and `-DurationSeconds` select explicit inputs; `-BuildOnly` compiles without listening. It loads installed Woodward libraries by path and does not redistribute them. It reports its saved-data scope and binding counts at startup. This is an experimental settings snapshot host, not an executing controller.

The host handles one client at a time, allows later clients after a session ends, reports unsupported session failures, and stops its listener/current client at the configured deadline. No physical controller connection, parameter write, file save or firmware operation is performed. The existing negotiated 128/256-byte payload contract is retained pending further evidence.

A one-second ephemeral-port launch verified idle startup/shutdown. `tests/test_xt_snapshot_host.py` then launched the actual separate host, connected to its announced loopback port, verified the handshake and real application identity, kept the client open, and confirmed the deadline interrupts the pending read and removes the listener. The process test passes. Actual Toolkit UI connection remains the next unverified integration step; unsupported request families may still terminate that session.
## First actual Toolkit UI connection attempt

Using Toolkit's normal UI, disconnected the physical COM3 session, selected TCP/IP Servlink, added 127.0.0.1:666 and connected to the standalone host with the existing matching WTool. Toolkit displayed Connected on TCP/IP and identified the endpoint as SIM-SNAPSHOT. It then displayed a Security Login dialog identifying SIM-SNAPSHOT as secured; home-page values remained unavailable/error-marked. No credentials or physical-controller settings were entered or changed. The login dialog remains open and the first host process has exited.

The host log showed an unsupported multi-byte request, but the original message did not record its command or length. Do not infer the operation solely from the login dialog. The service now reports only command ID and payload length on unsupported request shapes, without logging request payloads. Authentication, polling and fully populated Toolkit screens remain unverified.

The UI attempt also found that InvalidDataException escaped the host's per-session failure handler. The host now ends only that malformed/unsupported session and remains available for subsequent clients. The separate-process host test passes after sending a malformed request, observing that client close, reconnecting successfully for handshake/identity, and verifying deadline shutdown. This corrects host robustness without pretending to support the rejected request. No listener from this attempt remains running.
## Actual Toolkit security probe identified; polling now next

A bounded restart of the host observed Toolkit automatically reconnecting and sending command 0x60 with six bytes. The installed SetSecurityLevel serializer verifies this shape as identifier, one-byte level and four-byte authorization code; its public CreateRequestForSecuritySeed also uses the same request. No payloads or credentials were captured.

The read-only service now recognizes that exact shape and returns unsupported, without granting a level, fabricating a seed or claiming successful authentication. The vendor seed-request test confirms unsupported and then continues all existing reads on the same connection. All loopback coverage and 279 service checks pass.

A second actual Toolkit reconnect progressed beyond that probe and next reported unsupported command 0x28, length five. Installed ReadMultipleValues identifies itself as 0x28, and each MultiReadElement serializes a four-byte handle, consistent with a one-element polling request. This identifies the next implementation gap from observed traffic rather than assuming authentication was the only cause. The host was run with a 15-second deadline; no controller writes or credentials were entered. Toolkit UI remains unverified for populated settings screens.
## Multi-parameter polling implemented

The observed Toolkit 0x28 request is now supported as a nonempty sequence of four-byte big-endian handles. Installed MultiReadElement.ReadReplyArguments verifies a separate result byte per element: success is followed by the descriptor-encoded value, failure carries no value bytes. The service emits an overall success followed by those element results, preserves request order and repeated handles, returns unsupported for missing bindings, bounds the combined frame and advertises the operation only with a read provider.

The vendor ReadMultipleValues serializer/decoder test sends two saved IP-parameter reads over TCP and then calls its ordinary SignalFinished to deliver both decoded results to the vendor caches. Both caches match the saved value. The test supplies a no-write operation adapter and vendor NullWriteConstraint; it accesses the vendor's four-argument internal BasicParameter constructor to avoid requiring a full parameter document. This does not establish full Toolkit polling behavior. A mixed known/missing/known reply check confirms status/value positions; the service suite now passes 280 checks and prior loopback coverage passes.

Authentication, additional polling edge cases, actual Toolkit screen population, writes/save and runtime/firmware behavior remain unverified. No physical-controller settings were changed.

## First visible saved setting in actual Toolkit

A fresh 30-second host run allowed the existing Toolkit TCP/IP session to reconnect automatically. The host reported one client connection and remained up until its configured deadline, without an unsupported-request or session-failure message. Toolkit displayed Connected on TCP/IP and populated parameter 3444 Application mode as GCB/MCB. Live mode, measurements and alarm fields remained error-marked. The SIM-SNAPSHOT Security Login dialog remained open; no credentials were entered and no authentication success is claimed. The host stopped normally at its deadline, leaving no listener running.

This is direct Toolkit UI evidence for a visible saved configuration value and a bounded connected session. It does not establish complete settings-screen coverage, live controller behavior, authentication, write/save support or firmware execution. The other red error markers are unavailable simulator data, not the physical bench alarms that the original photo comparison was instructed to ignore.

The separate-process host test now exercises the unsupported security probe followed by a real saved IP parameter read and repeated-handle multi-read on the same connection, in addition to malformed-session isolation and deadline cleanup. It uses the SID handle and WSET value already independently verified by the vendor-client suite. No parity score is raised by this milestone.

## Packed scalar views through Toolkit's multi-read path

The loopback suite now resolves each packed scalar descriptor's BaseParameterName through the real SID, requires a bound saved parent handle, reads the parent with the installed ReadMultipleValues/MultiReadElement path, and constructs the vendor BitFieldParameter view. All 69 views become valued and match the descriptor's extraction from the TCP-loaded parent. Together with the existing 248 packed structure views, this exercises 317 packed views. This is derived-value verification; no additional independent controller handles or live values were invented. The existing scalar, structure and logic-manager tests continue to pass.

An attempted BasicParameterValueCache.UpdateValue(250) fixture path reported an unvalued parent for parameter 2805 / handle 2219838197 while the session remained connected. The same parent succeeds through the multi-read path, as do all 69 packed scalar views. The cause of the direct-cache failure has not been established; the multi-read result must not be presented as proof that direct-cache polling works. Direct request-level scalar reads remain separately verified. This remaining client-integration discrepancy requires investigation alongside authentication and live-value support.

## Direct-cache discrepancy resolved as fixture subscription lifecycle

Installed BasicParameter.SignalValueUpdated explicitly calls BeUnvalued when its parameter-level ValueUpdated listener list is empty. The failed fixture subscribed only to the underlying cache. Its BasicParameter consequently discarded the freshly read value before the test checked it. MultiReadElement automatically installs a parameter-level listener, explaining why that path succeeded.

The test now subscribes to the parent BasicParameter before invoking direct cache UpdateValue, verifies a valued result, and removes that listener afterward. It then separately performs the multi-read and requires the same value. All 69 direct-cache reads and subsequent multi-read comparisons pass, along with prior coverage. This supersedes the unresolved direct-cache discrepancy above: no service change was required. Authentication, live runtime bindings, editing/save and full firmware execution remain open.

## Logic editor source catalog

The matching SID explicitly supplies InEnum1, InEnum2 and InEnum3 on each LogicManager. XtServiceDefinition.LogicInputChoices now resolves the requested input's actual enumeration and returns a copy of its label-to-selector mapping. Missing definitions fail instead of substituting a generic list. Verification covers all three inputs of all 222 managers, including the physical-review selectors 201 and 464, and confirms caller edits cannot alter the definition. The XT definition/settings suite passes 1,398 checks.

This supplies the authoritative source-selection catalog for the remaining manager editor; it does not enable editing yet. For 7794, the SID provides delay labels and seconds units, write level 2 and a native handle, but its LogicManager element does not explicitly state Access or delay limits. Those semantics need the vendor descriptor or controller evidence before staging writes. InitialValue remains a definition default, not a replacement for site settings.

## Logic delay representation verified

Installed LogicManagerValue reads and writes delays as UInt16, while its display conversion divides by 100. Its IsValidDelay validator allows at most two fractional digits and a maximum of 655.35 seconds. XtServiceDefinition.TryParseLogicDelay now validates invariant decimal input and converts it to unsigned hundredths without rounding or overflow. Vendor-oracle checks cover zero, one hundredth, fractional values, the maximum, overflow, negative and over-precision inputs, empty/invalid text and abbreviated decimal forms. All checks and the existing loopback suite pass.

This resolves the delay representation/limit question for the installed Toolkit library. It does not establish controller write acceptance, timer execution or physical keypad editing behavior. Logic-manager write access and editor integration remain unfinished.

## Reject saved logic wire overflow

The snapshot reader previously accepted UInt32 delays and signed Int32 selectors before passing them to the vendor encoder. That encoder narrows both to UInt16. The reader now requires unsigned 16-bit values before constructing a logic value, preventing silent truncation of malformed saved data. Boundary checks reject 65536, UInt32 maximum, negatives and fractional raw values; the maximum word remains accepted. All original saved-manager and loopback tests pass.

Further installed-library inspection found LogicManagerParameter.IsWriteable returns true, while IsWriteRestricted delegates to the value cache and WriteValue checks that restriction before scheduling a write. Thus absence of an Access attribute on a LogicManager is not evidence that the manager is read-only. The cache's security-level rules still need to be reproduced and verified before implementing saved-manager staging or protocol writes.

## Saved logic-delay editing

Installed Servlink LogicManagerParameterValueCache.IsWriteRestricted calls session.AuthorizedAt with the descriptor's WriteSecurityLevel and negates the result. XtSettingsDocument.StageLogicDelay now supports offline delay edits using a caller-supplied local code level, requiring matching firmware, a unique SID logic handle, explicit SID write level and sufficient snapshot write level. This is local staging, not protocol authentication or a claim of an authorized physical session.

The editor converts validated seconds into raw hundredths and retains the existing field representation. Tests reject an insufficient level and an excessive delay without changing the document, stage 1.25 seconds for 7794, reload it as 125 hundredths, and compare the complete WSET graph to require exactly one changed value. All 1,403 definition/settings checks pass. No controller write occurred. Source/operator editing, front-panel integration, protocol writes and live timer execution remain open.

## Saved manager source selection

StageLogicSource now validates the chosen label against the specific input's SID enumeration, requires a 16-bit selector and the same explicit write-level checks as delay staging, and saves both selector value and label. It allocates a separate graph identity for the replacement source so a shared enumeration object is not mutated for unrelated parameters. Invalid labels and insufficient levels leave the document unchanged.

The settings test changes 7794 input 1 to the SID label for selector 201, saves/reloads the file and checks every field of all 222 logic managers. Only that intended selector changes. This is local file editing; Toolkit reopening of an edited source object, protocol writes and panel integration still need verification.

## Edited manager served to vendor client

The loopback suite now creates a separate WSET copy with 7794 input 1 set to selector 201 and DelayOn set to 1.25 seconds. It starts the snapshot provider from that copy and repeats the vendor TCP cache checks, including all ten fields of all 222 managers. The edited source and raw delay 125 arrive through the actual installed vendor manager decoder, and the other saved scalar/structure reads continue to pass. The original file is not overwritten; a uniquely named edited fixture is retained under the build artifacts.

This verifies the edited-file-to-service-to-vendor-cache path. It does not verify Toolkit's own WSET deserializer, desktop editor display, device writes or execution of the edited manager.

## Vendor settings-file reopening verified

The suite now loads the edited WSET with installed Woodward.Settings.SettingsFile, calls ReadAsync with the matching SID, and retrieves the edited LogicManagerParameter. Its decoded input selector is 201 and DelayOn is 125 hundredths. This verifies the vendor's file deserializer accepts the edited graph, including the new source identity. The constructor alone does not load the settings; an initial fixture attempt omitted ReadAsync and failed before that lifecycle was corrected.

Both original and edited-file transport suites pass. This closes the vendor file-reopening check for these edits, not the desktop editor visual check, device write acceptance or runtime execution.

## Saved manager operator editing

StageLogicOperator now supports the three unary and two binary positions, using the installed LogicManagerValue enum names and the same SID/snapshot write-level checks. Unsupported names and positions are rejected. The edited-file fixture now also changes unary position 1 to False and binary position 1 to Xor. Both values survive the vendor TCP manager cache and Woodward.Settings.SettingsFile reopening, alongside the source and delay edits. This completes local staging APIs for the ten saved manager fields; front-panel integration, protocol writes and execution remain incomplete.

## Standalone settings editor command

`scripts/emulator/settings/edit-xt-settings.ps1` compiles and runs a vendor-independent offline editor. Required inputs are Sid, Settings, Output, ParameterName (the exact saved name), Field, Value and CodeLevel. Field `Value` selects scalar editing; `DelayOn`/`DelayOff`, `InputSelector1`–`InputSelector3`, `UnaryOperator1`–`UnaryOperator3`, and `BinaryOperator1`–`BinaryOperator2` select manager fields. Other field names go through the existing typed structure editor. Delays use seconds and sources use SID labels. The code level is a local validation input, not a device login.

Output must be a new file. A real process run saved a 7794 delay edit, and additional process checks exercised source, unary, binary and delay routing, rejected insufficient access without an output, refused existing-output overwrite, and confirmed original input bytes remained unchanged. This makes the existing editing APIs usable outside tests; it is not front-panel UI integration, live Toolkit writing or firmware execution.

## Integration build after settings-editor work

The standard scripts/build.ps1 run completed with exit code zero after the saved-manager and standalone editor changes. It compiled the application and three site packs, checked parity-ledger versions, completed Publix and EGCP-2 verification, and passed --verify-ui and --verify-clock. The long-running verification process was observed until completion rather than restarted. This was the standard build, not a new full regression run. Woodward remains 70.50% and Beckwith 77.25%; successful simulator checks do not establish physical parity.

## Manager identity check

Manager staging now requires the saved parameter ID as well as its handle to match the SID, consistent with scalar and structure staging. A fixture with the same handle but a changed SID parameter ID is rejected without changing the document. Both security levels were already enforced and remain unchanged. The definition/settings suite passes 3,849 checks.

## Additional P1 HMI reference package discovered

The local EG3500XTP1_2.17-0_54725 package ZIP contains Simulation/hmivisu.exe, HMI/bitmap/text resources, simulation lists, a SID and database/database.xml. Version.txt identifies APPLICATION EG3500XTP1, RELEASE 2.17-0, HANDOFF 54725. The XML begins with mainlist/dataset entries and layout/text fields; this offers a concrete source for further menu-reference investigation. data/xt-p1-217-hmi-package.json records the archive and each entry's size/hash. No executable was launched or resource interpreted as instructions.

This P1 2.17 package is not evidence of P2 2.15 equivalence or a full PowerPC/OS emulator. Jacob reported that he does not know of an available OS/BSP image or full flash backup. Firmware boot remains unresolved; the HMI package and existing controller/reference-model work can still proceed independently.

## P1 database caption and namespace evidence

The archive's database.xml contains 11,198 datasets with index, name, layout, localized text and comment fields. tmp_HMI_database.txt contains INDEX records with access levels, type and namespace references. For 7794 it explicitly records T_LOGMAN, read level 0, write level 2 and read/write flags. References resolve to PARAMETER / Configure HMI / Configure display; the first is marked Ly_Toolkit, so this namespace evidence must not be presented as a verified physical front-panel hierarchy or ordering.

data/xt-p1-217-hmi-menu-evidence.json records original INDEX lines, captions and resolved namespace references for 13 display/screen-manager parameters, tied to archive/database hashes. HMIList.WWResource declares a word/checksum format that remains undecoded. No simulator menu changed and no P2 parity score increased from this P1 evidence.

## HMI resource record integrity

scripts/emulator/xt/firmware/xt_hmi_resource.py validates the declared five-data-word plus checksum format. All 54,214 records in the P1 2.17 HMIList resource sum to zero modulo 65536, and their 271,070 data words account for the declared 542,140 bytes. The parser rejects checksum corruption, malformed records and size mismatches; focused tests pass. data/xt-p1-217-hmi-resource-audit.json records the source, hash and results.

This establishes record integrity and text word order only. It does not establish binary byte order, menu structures, navigation actions or revision compatibility. No executable was launched.

## Matching P2 HMI resources located in SCP

The original P2 2.15-0_53419 USB SCP contains HMIList.WWResource, TEXTRESOURCE_US.WWResource and screen/button configuration payloads. The HMI resource identifies that exact revision; all 53,758 records pass checksum validation and account for 537,580 declared data bytes. data/xt-p2-215-hmi-resource-audit.json records the package/resource hashes and audit. This is the preferred revision-specific source for further menu decoding, replacing reliance on the P1 package for that investigation.

The English text resource declares four header lines followed by repeated index/description/format/unit groups. screenConfig.txt declares a 320 by 240 screen region at 80,0 within its surrounding graphic. Button configuration supplies simulator graphic rectangles; these are not yet verified physical key geometry. Resource semantics and menu navigation remain to be decoded and compared against the photographs.

## Matching P2 English text catalog

The resource parser now reads TEXTRESOURCE records with strict UTF-8 decoding, complete four-line groups and unique numeric IDs. All 10,065 entries from P2 2.15-0_53419 are preserved in data/xt-p2-215-text-us.json with the resource hash. Captions include 4103 Home screen data, 4129 Oneline diagram with mains, 7794 Enable 2nd display brightness and 13356 System update. Parameter 7796 carries format 000 and percent units. Empty format/unit fields are retained; they are not replaced with inferred defaults. Parser tests reject duplicate and truncated records.

These are original revision-specific labels and formats, not proof of a parameter's visibility, ordering or behavior on a given screen.

## Corrected manager delay display units

Review found EasygenLcd.Manager formatted raw saved DelayOn/DelayOff values directly as seconds. WsetReader preserves the raw values, and the vendor library confirms hundredths. The shared display now converts raw 125 to 001.25s rather than 125.00s, and rejects unavailable/out-of-range raw values. This changes presentation only, not controller timers or saved settings. All 43 front-panel/profile tests pass and the application/site packs compile. No physical parity score increase is claimed.

## Located native HMI loader

The original P2 ELF exports loadHMIList (2,712 bytes) and DeallocHMIList (84 bytes). Static relocation inspection of loadHMIList finds references to TheDatabase, Application_ver, file/string/allocation functions and application-state messaging. data/xt-p2-hmi-loader-references.json records function-relative relocation locations, symbols and addends against the SCP hash. Unnamed section references remain unnamed; they are not assigned guessed meanings. An unrelocated disassembly is retained in research artifacts, whose zero placeholders must not be interpreted as final addresses.

This identifies the native parsing function to investigate the HMI word layout. It has not been executed, and the screen layout/navigation format remains unresolved.

## Native HMI record storage evidence

Further static inspection of the matching P2 loadHMIList shows five halfword stores at function offsets 828, 1004, 1180, 1356 and 1556, targeting offsets 0, 2, 4, 6 and 8 of r28. Offset 1564 advances r28 by ten bytes. The preceding arithmetic assembles each word from four ASCII hexadecimal characters; offsets 1756–1764 reduce the accumulated checksum to sixteen bits and branch on a nonzero result. On the module's declared big-endian PowerPC target, these halfword stores establish big-endian in-memory word storage. This is static instruction evidence, not an executed loader or a booted controller.

The parser currently validates hexadecimal records independently and accepts lowercase as well as uppercase. The inspected native conversion paths explicitly recognize digits and uppercase A–F; parser acceptance must not be presented as exact native malformed-input behavior. Menu structures, visibility and navigation still require separate decoding and physical comparison. The referenced diagnostic strings are preserved in data/xt-p2-hmi-loader-strings.json; their source is the same package and function recorded in data/xt-p2-hmi-loader-references.json.

## Manager state indicators and controller routing

B37581, page 173, section 4.1.5.13 and Fig. 128 explicitly distinguish an outlined command-variable indicator (FALSE) from an outlined indicator with a filled interior (TRUE). The page was visually inspected from references/manuals/woodward-p2-N.pdf. IMG_1753 also shows the AnalogManager input indicator positions. The shared manager renderer now draws the existing engine's raw source states separately from unary treatment, and shows the manager's evaluated Boolean output. Unavailable states use a question mark as an explicit simulator convention; this is not claimed as an OEM unknown-state glyph.

Review also found that the Walmart front-panel view always read the generator engine, even for LS6 pages. Manager input and result reads now route to the selected controller's engine. Results resolve the manager's parameter ID to its actual compiled signal, including signal aliases. Settings-only views suppress these live readings; Publix retains unavailable readings until its bindings are implemented. No expression, timer, site setting or controller write behavior changed.

All 44 front-panel/profile tests pass, including distinct generator/LS6 source values, unavailable inputs, output ID resolution and settings-only suppression. The application and three site packs compile. All 60 photo-review pages were regenerated; the changed logic and analog manager pages were visually inspected. Front-panel editing, full cursor behavior and OEM delay-state indicators remain incomplete. No parity score increase is claimed.

The subsequent standard scripts/build.ps1 run completed with exit code zero, including its site verification, UI and clock checks. This was not a full regression run or an internal release.

## PID manager result display

The PID visualization previously bypassed the manager evaluator: it read input A1 for Pass through and returned unavailable for every other operation. It now resolves the configured setpoint/actual-value manager IDs through the selected controller's compiled program and displays the evaluator's result. This preserves supported Constant, Summation and other evaluated operations without duplicating their formulas in the display. Missing bindings and settings-only views remain unavailable; Publix still supplies unavailable readings. The source descriptions remain those of the loaded profile.

The new fixture exercises Constant with an unavailable A1 and Summation with a multiplier, plus missing bindings and settings-only suppression. Its initial version modified shared test definitions and caused a later profile comparison to fail; restoring those fixture changes in finally removed that contamination. All 45 front-panel/profile tests then passed, and scripts/build.ps1 -SkipTests compiled all packs with matching parity-ledger versions. PID trim, alternate-bank selection and full PID runtime behavior are not implemented by this presentation correction. No parity score increase is claimed.

## Rental WUPDT package inspected for runtime components

The locally supplied EG3500XTP2_RENTAL_Denyo_2.16-1_55321.wupdt is readable as ZIP with a ten-byte prefix. Its SHA-256 is dae96a991a5f0bfb3a8851f3b90d3946ecf9b3e7fa42845bd2f3b7a1a20fb803. All 88 archive entries were read and hashed without extraction or execution; data/xt-rental-216-update-audit.json records the complete inventory, original Update.xml and ELF metadata.

Update.xml identifies platform EG3500XTP2_RENT and names HD1/Woodward/Applications/EG3500XTP2_RENT.out as its post-load application. The archive contains one ELF module: 32-bit big-endian PowerPC, relocatable type 1, entry zero, with 254 undefined symbols. These include task, semaphore, network, graphics and Woodward hardware services. The other entries are application support files and HMI resources; no OS/BSP image was identified. This supplies another real application package but does not remove the missing-runtime blocker. Its rental application and revision are distinct from the connected standard P2 2.15 unit. Manifest attributes were treated as evidence, never as instructions to stop, update or reboot a controller.

## Searchable saved-settings inspection

The offline editor now supports a read-only --inspect mode, exposed through scripts/emulator/settings/inspect-xt-settings.ps1. It checks SID/WSET firmware identity and searches saved names, returning exact names and raw scalar, structure or manager values as JSON. Unsupported derived entries stay explicitly unavailable rather than disappearing. docs/xt/XT-Settings-Workflow.md documents inspection, copy editing and the existing snapshot-service connection, including raw delay units and the distinction between offline access validation and authentication.

Process checks against the matching P2 SID and standard Publix WSET passed scalar, structure and manager inspection, empty search results, and inspect/edit/reinspect of a 1.25-second delay as raw 125. The original file hash and delay were unchanged. An initial fixture incorrectly expected the structure search to return only its parent; it was corrected to account for the actual saved derived-field entries. Source-choice browsing, GUI integration, live writes and runtime execution remain incomplete.

## Input-specific source-choice lookup

The inspector now supports --sources, exposed through -SourceInput and optional -SourceFilter. Given an exact saved manager name, lookup verifies firmware identity, parameter ID and Servlink handle before returning the matching SID input enumeration. It does not infer write access or runtime signal availability. Returned dictionaries cannot mutate the source definition. The unfiltered 7794 input-2 lookup returns 1,351 choices from the matching P2 SID.

All 3,857 definition/settings checks pass, including all three input enumerations, original-byte preservation and rejection of a matching handle with a different parameter ID. Process checks also verify invalid input/name rejection and selecting a returned label to edit and reopen a copied WSET. This closes command-line source-choice discovery; GUI integration, live writes and manager execution integration remain unfinished.

## Graphical saved-settings editor

src/XtSettingsWindow.cs and scripts/emulator/settings/start-xt-settings-editor.ps1 add a standalone saved-settings editor with file selection, name/ID search, scalar/structure/manager field selection, input source and operator choices, offline access-level validation, working-copy edits and save-to-new-file behavior. The CLI dispatch was extracted into XtSettingsEditor.Stage so graphical and command-line edits use the same staging path. The tool does not connect to hardware, execute settings, or mount a new site pack or simulator chrome.

The --verify path exercises the actual form handlers against the matching P2 SID/WSET: manager field discovery, scalar enumeration and structure-constant edits, source and delay edits, insufficient-access rejection, out-of-range delay rejection, saved-copy reopening and original-file overwrite refusal. A scalar fixture initially expected a numeric enum cache; the actual WSET stores its label, and that expectation was corrected. Verification now passes with a checked process exit code. The wrapper pipes the GUI process to wait for completion. The form was rendered offscreen and visually inspected; an initial narrow editing pane was corrected and the final layout is legible. The ordinary CLI inspector also compiled and read the unchanged original after dispatch extraction.

This supplies a graphical real-settings workflow. It does not close physical front-panel editing parity, Toolkit writes/authentication, firmware boot or execution of edited settings. The parity ledgers remain unchanged.

## Native write-request encoding evidence

The installed Servlink WriteValue request was inspected and serialized entirely in memory. Its identifier is 0x25; arguments are the four-byte handle, the descriptor's native type identifier and encoded value bytes. SaveValues serializes as the distinct one-byte request 0x26. data/servlink-write-evidence.json records six generated integer vectors, the source assembly hashes and unsupported-reply decoding. No request was sent to a controller or network service.

The IntegerDescriptor constructor explicitly names its Boolean argument isSigned. Observed type identifiers are unsigned/signed 8-bit = 02/82, 16-bit = 83/03, and 32-bit = 84/04. Consequently a single assumed high-bit signedness rule would be wrong for these observed values. All six request objects interpret reply FF as unsupported and unsuccessful. This is client-library encoding evidence, not evidence that a physical controller accepts an edit, persists it or authorizes a particular access level. Float/string/structure writes, authentication and receiver behavior remain to be established.

## Single-precision/string write vectors and bounded decoder

Additional offline vendor serialization establishes type 20 for single precision (1.25 encodes as 3F A0 00 00) and type 50 for the tested ASCII/UTF-8 strings. The empty-string request ends immediately after its type byte. The tested string payloads have no appended terminator or length field inside the request. Each string/float payload was decoded through the same vendor descriptor and matched its input. The installed FloatDescriptor explicitly rejects Double with NotImplementedException; this must not be treated as verified double-precision protocol support. The initial unguarded probe was terminated after that exception; the guarded rerun completed successfully. The evidence JSON now records these cases.

ServlinkValueWrite.Parse decodes only the observed command/type combinations, checks exact fixed-width lengths and the transport size bound, preserves string bytes for later SID-specific interpretation, and rejects unknown types. It copies payloads on input and access. scripts/emulator/tests/test-servlink-value-write.ps1 passes all ten vendor-generated vectors plus malformed-request and mutation-isolation checks. The decoder does not apply settings, authenticate a session or return a successful write reply, and is not wired into the read-only snapshot host. Receiver integration, schema/value authorization, write acceptance and persistence remain open.

## Native scalar request to validated working-copy staging

XtVendorSettingsWriter binds saved scalar entries through the installed matching SID. It rejects absent local access levels, mismatched firmware, unsupported byte order and ambiguous handles. Each request must match the native descriptor's type identifier, consume its payload completely and round-trip through the descriptor before reaching XtSettingsDocument.StageScalar. Existing SID range, parameter identity, saved-file write access and code-level checks remain authoritative. The supplied local level is not inferred from the request and does not represent Toolkit authentication.

scripts/emulator/tests/test-xt-vendor-writer.ps1 passes 12 checks using requests serialized by Woodward's WriteValue class for IP address 5330 and Home screen data 4103. Valid edits stage and reopen; absent/insufficient access, wrong types, truncated data, an out-of-range IP value and an unknown handle are rejected without changing the working copy. The original WSET bytes remain unchanged. This is an in-memory adapter; the read-only network host still has no writer attached. Structures, manager protocol writes, authenticated sessions and save-command persistence remain incomplete.

## Message-based security request evidence

SetSecurityLevel serializes command 60, a one-byte level and a big-endian 32-bit authorization code. SecurityCredentials.ToAuthorizationCode computes an unchecked 32-bit recurrence starting at zero: 31 times the prior code plus each UTF-16 character. MessageBasedSecurityLoginOperation sends that request and interprets unsuccessful completion as invalid level/password; its logout factory constructs level zero credentials. These are client-library observations, not a recovered controller password or a verified physical privilege policy.

An offline probe with the synthetic password simulator-test-only generated 60-02-50-03-F9-7E. Empty-password level-zero and seed-request level-255 frames were also serialized. Native decoding marks 00 successful, FF unsupported/unsuccessful, FE supported/unsuccessful, and FE followed by four bytes as an unsuccessful response carrying that seed. data/servlink-security-evidence.json preserves the observations and installed assembly hashes. No credentials were obtained from a physical controller or saved user configuration, and no messages were transmitted. Controller acceptance, lockout, retry, expiry and privilege-transition semantics remain unverified; the network host remains read-only.

## Native-client local working-copy session

ServlinkWorkingCopyService combines the verified request format with explicitly configured simulator credentials, the validated scalar writer and a save callback. It requires nonempty simulator credentials and identifies itself as SIM-WORKING-COPY. Each instance starts at level zero; successful matching credentials select the configured level, logout clears it, and failed login clears it as an explicit simulator policy. This is not claimed as the physical controller's credential, retry or privilege-transition policy. The four-byte authorization-code comparison follows the observed client format. It is not a new general-purpose authentication mechanism.

The existing framing/negotiation loop is now shared through ServlinkTcpSession; ServlinkReadOnlySession delegates to it without changing its service. XtVendorSettingsWriter.Read encodes current working-copy scalars only where the SID allows level-zero reads, so readback reflects accepted edits. Save success is returned only after its callback finishes; filesystem failure returns an unsuccessful reply. The test callback writes a new WSET and deliberately refuses overwrite.

scripts/emulator/tests/test-servlink-working-copy.ps1 passes 26 checks using Woodward's actual TCP Connection and request classes over IPv4 loopback: denied anonymous write, bad login, configured synthetic login, rejected range violation, accepted scalar write, native readback, save/reopen, failed-save reporting, logout, denied post-logout write and fresh-instance privilege reset. The original file is unchanged. Both original and edited-WSET read-only loopback suites still pass, including 3,219 scalar, 124 structure and 222 manager reads; the 12 writer checks also pass after transport extraction.

This is a verified local test service, not yet a user-facing writable host or Toolkit desktop login check. The standard snapshot launcher remains read-only. Manager/structure protocol writes, physical security parity, controller execution and real firmware boot remain incomplete.

## Runnable bounded working-copy host

XtWorkingCopyHost and scripts/emulator/settings/start-xt-working-copy.ps1 expose the verified scalar working-copy service as an IPv4-loopback-only host. SID, WSET and output folder are explicit inputs. The launcher obtains a simulator password through a SecureString prompt and passes it as UTF-8 standard input, not a process argument or file. Each connection receives a fresh security service while the settings document remains shared serially across connections. Each save writes a new uniquely named WSET; the source is never overwritten. The standard snapshot launcher remains read-only.

tests/test_xt_working_copy_host.py verifies the real process: anonymous and incorrect-password denial, accepted write/read/save, privilege reset on reconnect, retained working values, repeated saves to distinct files, deadline closure of an active connection, closed listener, and restart from the last saved copy with unsaved edits absent. A test wait initially expired before the host deadline; after correcting the observation timeout, the test exposed a listener-stop race. The host now handles stopped-listener acceptance only when its stopping flag is set; the read-only host received the same narrow race guard. Both host-process suites pass. The PowerShell launcher also completed its one-second synthetic-credential smoke run with exit zero. No host remains running from these checks.

Native Toolkit-library behavior is verified; desktop Toolkit login against the writable host is not yet visually checked. These are saved-settings services with explicit simulator security policy, not controller execution or firmware emulation. Manager/structure writes and physical security parity remain open.

## Atomic native logic-manager writes

Inspection of LogicManagerParameterValueCache.WriteValue shows the ordinary 25 request with a native StructureDescriptor, whose type identifier is 44. The native manager payload is fourteen bytes: two 16-bit delays, four packed/operator/reserved bytes, then three 16-bit selectors. The byte order and construction were checked through Woodward's own WriteToStream and CreateStructureDescriptor methods in the native-client test. This is distinct from WriteArray (27), which was inspected but is not implemented here.

XtVendorSettingsWriter now binds saved logic managers, validates exact shape, reserved bits, each input's SID choices and native operator enum membership, then checks decoding/re-encoding before staging. StageLogicValues validates all ten fields on a temporary graph and adopts it only on complete success. This prevents a late invalid delay or source from leaving earlier fields changed. Dynamic readback uses the edited manager, not the original snapshot.

The native-client working-copy suite passes 38 checks, including a complete manager write, exact encoded readback, save/reopen and rejection of reserved-byte, unknown-source and unknown-operator payloads without mutation. All 3,860 definition/settings checks pass, including late-field failure atomicity. Both original/edited read-only loopback suites still pass. The writable host was rebuilt with these bindings. General structure/AnalogManager writes, runtime execution of settings, desktop Toolkit workflow and physical parity remain incomplete.

## Atomic native AnalogManager writes

XtVendorSettingsWriter now binds saved structure descriptors and uses the installed vendor type to decode, fully consume and re-encode each incoming value. StageStructureValues applies the complete value to a temporary settings graph using the existing SID and saved-file access checks. Named packed fields are decoded through the SID enumeration and layout; overlapping definitions, unknown choices and changes to reserved bits are rejected. The graph is adopted only after every field succeeds. Reads serialize the current working values through the same native descriptor.

The native-client working-copy suite now passes 45 checks, including an AnalogManager 8891 source/constant/operator/function update over loopback, native readback, reserved-bit rejection without any partial mutation, and save/reopen. The definition/settings suite passes 3,865 checks, including insufficient access, a late invalid function, reserved-bit changes and successful complete structure persistence. The standalone working-copy host was rebuilt. These tests establish the tested saved-settings protocol path, not execution of AnalogManager functions or physical-controller acceptance. Desktop Toolkit verification, controller execution, firmware boot and site parity remain open; neither parity ledger was raised for this change.

## AnalogManager host recovery and malformed requests

The native-client suite now emits xt-analog-write-vector.json beside its executable, containing the actual installed vendor WriteValue serialization for the tested manager. The runnable-host test consumes that vector (run test-servlink-working-copy.ps1 first). It verifies anonymous and reconnect write denial, accepted structure readback, persistence across reconnect and process restart, and rejection of truncated and overlong structure payloads without changing the accepted value.

The truncated-payload check exposed a native decoder IOException that escaped the adapter and closed the session. The adapter now handles IOException specifically around decoding the in-memory payload and returns a failed write. The rebuilt host passes the complete process test, including subsequent reads on that same connection, two distinct saved copies, restored settings after restart, deadline closure and unchanged original WSET. These checks still use the local test client and do not establish the desktop Toolkit workflow or physical parity.

## Desktop working-copy connection and security mismatch

A fresh Computer Use observation of the open 8440-2088_J_EG3500XTP2_2.15-0_53419.wtool established that Toolkit was reconnecting to the old snapshot identity. Starting a bounded working-copy host produced an identity-change notice. After dismissing that notice and explicitly selecting the existing 127.0.0.1:666 TCP/IP endpoint, Toolkit showed Connected on TCP/IP, application mode GCB/MCB, and a Security Login dialog naming SIM-WORKING-COPY. Live measurement fields showed Error, consistent with the host having no runtime values. No login fields were filled and no desktop write was performed; the Computer Use skill prohibits automation of user authentication dialogs. The host exited normally at its 120-second deadline with no saved copies reported.

The matching original SID's SecurityProtocols/Servlink element declares Accounts, not level/password authentication. Installed Servlink.dll AccountSecurityLogin IL identifies command 0x61, writes the account name and password through DataStream.WriteString using ASCII, and reads one returned level byte. Exact string framing and failure behavior still require native generated vectors. This is a distinct missing protocol path, not a username alias for the tested 0x60 implementation. The SID also declares Save Values at level 5; the current working-copy service's authenticated-level save policy does not yet enforce this command requirement. Next work must add evidence-backed account protocol support and SID command-level enforcement before claiming desktop write/save compatibility. No physical credential or security behavior was inferred.

## SID Save Values permission enforcement

XtServiceDefinition now retains the Servlink authentication declaration and named command levels, rejecting malformed or duplicate command definitions. The working-copy host supplies the SID's Save Values level to the service. Saving requires an authenticated level at or above that requirement; an absent requirement fails closed. The original P2 SID requires level 5, so the launcher's default level 2 permits authorized edits but cannot persist them. The workflow documents explicit level 5 for native-client save checks.

The native-client suite passes 51 checks, including level-2 save denial without file creation, level-5 save success and unresolved-permission denial. The rebuilt host passes the scalar/AnalogManager process suite using level 5, including reconnect, save/restart, malformed payloads and unchanged originals. Account command 0x61 remains unimplemented, so this does not close the desktop login gap or establish physical security parity.

## Native account login support

scripts/emulator/settings/inspect-servlink-account.ps1 compiles a reproducible offline probe using only synthetic credentials. It serializes through the installed native SentMessageExchange, which selects big-endian, null-terminated strings. The actual TCP frame for simulator / simulator-test-only is 01-00-1F-61-73-69-6D-75-6C-61-74-6F-72-00-73-69-6D-75-6C-61-74-6F-72-2D-74-65-73-74-2D-6F-6E-6C-79-00. Empty strings produce 01-00-03-61-00-00. Native reply parsing accepts 00-05 as success at level 5, 00-00 as success at level 0, FF as unsupported and FE as supported failure. An initial direct serialization with stringsNullTerminated=false omitted separators; that was a probe configuration error, corrected by using the actual TCP send class.

The service now optionally accepts explicitly configured simulator accounts through command 0x61 and returns their configured level. It rejects malformed framing, non-ASCII data, unknown accounts and wrong passwords, resetting privilege on failed account attempts as an explicit simulator policy. The host enables account name simulator when the SID declares Accounts, using the supplied password and level. Level/password support remains available for existing native tests. Physical account provisioning, expiry, lockout and logout behavior are not claimed.

The native client suite passes 53 checks, including account failure/success followed by saving at the returned level. The rebuilt host process suite passes account login, malformed-login rejection, scalar/AnalogManager writes, save/reconnect/restart and original preservation. The desktop login dialog remains untouched; a manual desktop login/write/save check is still outstanding.

## Account logout verification

Inspection of the installed AccountBasedSecurity constructor shows that its logout operation comes from MessageBasedSecurityLoginOperation.CreateLogoutOperation. Account logout therefore uses the existing level-zero 0x60 request, rather than an empty account-login request. The native-client suite now passes 59 checks, including denial of both writes and saves after account logout, successful subsequent account login and restored write access. The rebuilt host process suite also passes logout/write-denial/save-denial/re-login through the same connection, in addition to save/restart and original preservation.

An attempted restricted-read fixture lookup found no saved scalar entries in the reference WSET whose native read level is between 1 and 5. The proposed authenticated-read extension was removed because this fixture could not verify it. Restricted runtime reads remain a separate unresolved capability; no controller values or access rules were invented to populate the saved settings.

## Standalone execution of saved managers

XtManagerBench loads a real WSET through ControllerProfile and ProfileCompiler, then runs the existing WoodwardLogic model independently of a Plant or site. It advances on explicit one-millisecond ticks, evaluates configured logic and analog managers, and accepts finite external input values only for sources referenced by that configuration. Built-in constants and engine-defined signals, including relay aliases, cannot be overridden through the bench inputs. Unresolved sources remain unknown and are exposed in the diagnostic list. Inputs take effect on the next tick. Constructing another bench from an edited WSET starts a separate clock and evaluator; live replacement with preserved timer state is not implemented.

scripts/emulator/tests/test-xt-manager-bench.ps1 passes 16 checks using the original P2 settings and locally edited copies: missing speed remains unknown, injected speed passes through manager 8891, removing that source restores unknown, an edited Constant manager returns 2.5, separate benches do not share state, ONE cannot be overwritten, and manager 7794's configured 1.25-second delay asserts at 1250 milliseconds rather than earlier. The application compiled after adding the read-only DefinesSignal query used to protect internal signals. This is execution of the supported simulator manager model, not firmware execution, controller boot, a complete standalone controller or a site sequence. Toolkit runtime-readback integration remains the next step; the working-copy host still serves settings only.

## Engine-display runtime readback adapter

XtManagerReadback connects the six engine-display managers to their live-value SID parameters: 8891/8903 speed, 8893/8904 oil pressure, 8895/8905 hours, 8897/8906 fuel level, 8899/8907 battery voltage and 8901/8908 coolant temperature. These identities were observed in the matching Toolkit review recorded in Easygen-Photo-Review-2026-09-16.md. The original P2 2.15-0_53419 SID supplies handles 3260031687 through 3260031692, Single formats, units and range limits. The adapter explicitly requires that firmware identity and matching settings; it does not assume other XT revisions share the mapping.

The adapter returns current manager results as big-endian Single values, and returns unavailable for unresolved inputs or values outside the SID bounds. It exposes Handles separately so future host composition can avoid falling back to stale saved data for an unresolved runtime handle. The manager suite passes 33 checks: a Servlink ReadValue request reads injected speed 1234 as 00-44-9A-40-00, source loss returns FF, all six edited Constant managers encode 2.5 as 40-20-00-00, and negative speed is unavailable rather than clipped. Existing manager execution and timer checks also pass. This is a tested service-level adapter; the runnable working-copy host has not yet been wired to it, and no desktop or physical runtime comparison is claimed.

## Runnable manager mode

The working-copy launcher now accepts -RunManagers; the executable accepts --run-managers. It compiles against the existing simulator executable, loads an independent manager bench from the initial WSET and serves the six mapped runtime handles before saved-setting fallback. On runtime reads it advances one-millisecond scans to elapsed host time. Unknown runtime values never fall through to a saved snapshot. External input injection is not yet exposed by the launcher.

Accepted document changes invalidate runtime readbacks until save and restart with the saved copy. This prevents old-configuration results from being displayed as current; it is a documented temporary limitation rather than emulated OEM hot-apply behavior. The rebuilt process test passes account login, writes and saves, reconnect, execution of the saved Constant speed manager as 2.5 after restart, and invalidation after another accepted setting change. Original files remain unchanged and both bounded host processes exit normally. The settings-only mode remains the default. Firmware execution, complete controller behavior, live input control and desktop/physical runtime comparison remain open.

## Timed external inputs for manager mode

XtBenchInputs validates an ordered scenario of analog/digital source changes before applying any event. It rejects unreferenced or internally defined sources, nonfinite analog values and unordered/out-of-range times. It applies changes at one-millisecond boundaries, with time-zero events taking effect on the first tick. The host and launcher accept an optional scenario file only with manager mode. Scripted inputs are explicit test stimuli and do not replace site evidence or controller settings.

The manager suite passes 37 checks, including exact-tick speed injection/loss and rejection of an attempted ONE override without advancing time. tests/test_xt_input_host.py passes against the rebuilt executable: Servlink reads show injected speed 1234, then FF after scheduled source loss, with no stale fallback, settings save or original-file mutation. The bounded host exits normally. Interactive controls, applying configuration changes without restart, additional runtime signals and physical comparison remain open.

## Internal-value and flag runtime diagnostics

The matching SID explicitly names public diagnostic DataItems with source codes: 10700 is 96.01 LM: Flag 1, handle 3243256268, Boolean8; 9642 is 91.01 AM Internal value 1, handle 3260032426, Single; 9643 is that same source's Boolean8 output, handle 3243255211. XtManagerReadback now binds public Boolean8/Single DataItems in these two explicitly labeled signal groups only when the loaded manager model defines the source. It does not infer arbitrary measurement names or manufacture missing flags.

The manager suite passes 47 checks. New cases execute a configured true Flag 1 and read its SID diagnostic, and configure internal AnalogManager 1 to Constant 3.5 with forced-false Boolean output. Numeric readback is 40-60-00-00 while Boolean readback is 00, establishing that the adapter does not substitute numeric truthiness for the manager's separate Boolean result. The host was rebuilt and the timed-input process test still passes. Desktop and physical diagnostic comparison remain outstanding; no parity score changed.

## Consistent grouped runtime reads

The host now advances manager time once before each ReadValue or ReadValues request, rather than independently inside each handle lookup. Every runtime value in a grouped response therefore uses the same completed model scan. This prevents request processing time from moving the simulated input state between two fields in one response. The rebuilt process test repeatedly reads the speed handle twice in a grouped request through scheduled source loss, accepts only two matching live values or two unavailable values, and verifies that later reads remain unavailable. The bounded process exits normally without settings writes. This is a simulator consistency guarantee; physical controller scan/communication scheduling remains unverified.

## Typed external-source validation

The matching SID names digital diagnostic 10856 as 07.07 Mains overfreq. 2, while the earlier connected Toolkit survey recorded analog source 07.07 for engine oil pressure. Numeric source codes therefore cannot be treated as a single untyped namespace. XtManagerBench now derives separate external analog and digital source sets from the compiled managers' corresponding inputs. Each setter and the full scenario validator enforce the appropriate set; built-in constants are excluded in their own source type. Sources used in both types remain separate engine input dictionaries.

The manager suite passes 50 checks, including rejection of analog-only codes supplied as digital inputs, digital-only codes supplied as analog inputs and scenario type mismatches before execution. The runnable host was rebuilt. This corrects simulator input validation; physical signal-response comparison remains outstanding.

## Shared settings-source reference repair

The same-code namespace test exposed a WSET graph defect: replacing a logic source that owned an $id definition removed that definition while other entries still referred to it. XtSettingsDocument now relocates the old definition to its first remaining reference before replacing the edited field with a new source identity. Other users of the old source retain their original values, and the serialized graph remains resolvable.

The vendor-writer suite passes 236 checks, including preservation of every other saved logic manager and reopening the edited source through Woodward.Settings.SettingsFile.ReadAsync with selector 707 retained. All 3,865 definition/settings checks pass. The manager suite passes 56 checks, including analog 07.07 at 12.5 while digital 07.07 is false, changing only the digital state to true, and removing only the analog value without disturbing the digital result. The host was rebuilt with the graph fix. No physical-controller edits or parity-score changes were made.

## UTF-8 scalar settings

The matching P2 SID contains 354 String DataItems with UTF-8 encoding and MaximumSize 39. Installed Woodward StringDescriptor validation measures encoded bytes; its bounded native transport encoding terminates short strings but does not append a terminator at the maximum length. Scalar validation now applies that byte bound, rejects embedded nulls and invalid Unicode, and permits empty strings. The write adapter recognizes the native trailing terminator and does not persist it in the WSET.

The vendor-writer suite passes 241 checks, including accented text, empty text, a maximum-length string, and rejection of an oversized multibyte string without changing settings. The native-client working-copy suite passes 63 checks, including text write/read over the TCP session. All 3,865 definition/settings checks pass; the host and settings editor rebuild successfully. Desktop Toolkit editing and physical-controller comparison remain outstanding. No parity score changed, and this adds no firmware execution capability.

The persistence follow-up passes 64 native-client checks, including UTF-8 text reopening after native SaveValues. The runnable host test writes accented text, rejects a 40-byte UTF-8 value without changing it, reconnects with write access revoked, saves, makes an unsaved text edit, and restarts from the saved WSET. The saved accented text is restored and the unsaved text is absent. The original WSET remains byte-identical and the bounded listener exits normally. The test discovers the text handle from the installed matching SID through the native-client fixture; it does not assign a guessed handle.

## Additional manager diagnostics

The matching SID explicitly identifies 9250/9330 as numeric/Boolean 82.01 flexible-limit source manager diagnostics, 7693/7694 as numeric/Boolean 90.01 customer-screen manager diagnostics, 11550 as Boolean 88.01 free-alarm logic and 11892 as Boolean 98.01 external digital-output logic. The existing profile compiler assigns these signal groups to the corresponding saved managers. XtManagerReadback now includes public Single/Boolean8 diagnostics in groups 82, 88, 90 and 98 when the loaded manager model defines the signal, in addition to groups 91 and 96.

All 77 manager checks pass. New cases configure real WSET manager entries and verify Constant 3.5 with an independently false Boolean output for flexible-limit and customer-screen source managers, and true free-alarm/external-output logic. A grouped Servlink read verifies all six typed results together. The host rebuilds and its timed-input/source-loss process check passes. This exposes manager calculations; it does not add alarm qualification, latching, acknowledgement or physical output terminals. Physical dynamic comparison remains outstanding and parity scores are unchanged.

## Relay manager readbacks

The P2 SID names 12580 Ready for op. OFF and relay-manager IDs 12110, 12310, 12320, 12130, 12140, 12150, 12160, 12170, 12180, 12560 and 12590 for relays 2–12. Its 11870–11881 Boolean8 diagnostics explicitly label the corresponding 99.01–99.12 signals. The shared engine already aliases those signals to those manager IDs. A read-only manager-signal query now exposes the existing aliases to the standalone adapter, which includes SID group 99 only for modeled signals.

The 88-check manager suite verifies relay 2 follows its configured input through true, false and unavailable states, agrees with direct manager evaluation, and does not expose the unmapped relay 13 diagnostic. The main application and host compile, and the runnable timed-input/source-loss test passes. No logic evaluation, protection or transfer behavior changed. These are relay-manager diagnostics, not validated contact states or terminal wiring. No parity score changed.

## Remaining saved relay and transistor managers

Further matching-SID inspection identifies saved relay managers 12690, 12700, 12710, 12720, 12730, 12740, 12750, 12760, 12770 and 12780 as relays 13–22, and 12790/12800 as transistor outputs 1–2. Their diagnostic labels are 99.13–99.22 and 99.33/99.34 (DataItems 11882–11891 and 11908/11909). The shared engine now aliases these signals when the matching manager exists, extending the previous twelve-output mapping. This also lets downstream managers resolve those signals internally instead of treating them as unsupplied external inputs.

The standalone suite passes 173 checks, including every added diagnostic and a saved Flag 1 consuming relay 13 internally; the source is excluded from injectable external inputs. The rebuilt host passes timed-input/source-loss verification. The required full build completes successfully: Publix and EGCP-2 verification, all 24 regression suites, UI and clock checks. These results establish modeled logic connectivity and protocol readback, not output polarity, contact voltage, physical response or full controller parity. No parity score changed.

## Standalone free-alarm lifecycle

XtManagerBench now uses the same ProtectionAlarm class as the site engine for saved free alarms. It applies the compiled enable source, pickup delay, self-acknowledge setting and Control-class clearing behavior. Unknown source/enable values leave diagnostics unavailable while preserving retained targets. Group 16 SID Boolean8 readbacks expose configured latched alarms separately from group 88 raw manager results. The matching SID identifies 11040 as 16.01 Free alarm 1 latched; its saved settings use 8121 class, 8122 self acknowledgement, 8123 enable and 8236 delay.

Bench scenarios accept explicit Acknowledge arrays of configured free-alarm signal codes. These run after the tick's input/manager/alarm evaluation; present or unresolved alarms cannot clear. This does not implement an undocumented Toolkit command. Manager feedback observes the previous completed alarm scan, an explicit model scheduling choice pending physical trace comparison. Engine/breaker alarm-class actions and flexible-limit alarm execution remain open.

All 191 standalone checks pass, including real WSET edits for a 20 ms pickup, non-self-reset latching, active/unresolved acknowledgement rejection, correction followed by acknowledgement, self-reset clearing, and validated scenario acknowledgement. A running-host TCP test separately observes raw true/latched true, raw false/latched true, cleared target after acknowledgement, and unavailable raw/latched readings after source loss. The test preserves its settings fixture and writes no WSET. The ordinary timed-input/source-loss host check also passes. The full build completed successfully with all 24 regression suites, Publix/EGCP-2 verification, and UI/clock checks. No parity score changed.

## 17 September: grouped string reads and flexible limits

Jacob confirmed the supplied Toolkit diagnostic log was captured against the local simulator. The installed native client reproduced a grouped-read error after a saved string: the local serializers omitted the bounded string terminator, allowing the next setting's status/value to be consumed as text. Both saved-snapshot and editable-reader paths now use the native terminated-string codec. A failing reproducer and passing result are retained in artifacts/0.57/xt-grouped-read-before.log and xt-grouped-read-after.log; current binaries are 0.58. The expanded loopback test verifies 311 interleaved text/integer requests per fixture, including empty, accented and maximum-byte-length strings, original and edited snapshots and the editable reader. The 64-check working-copy suite, 241-check writer suite and running-host persistence test pass. Desktop bulk export remains an explicit verification step.

Standalone flexible limits now execute through the shared WoodwardLogic.EvaluateLimit and ProtectionAlarm implementation. Group 15 exposes qualified signals; retained targets remain separate and cannot be cleared while active or unresolved. Monitoring/enable, underrun/overrun, hysteresis, pickup, fallback, self-reset and instructor acknowledgement retain shared model semantics. Limits 33–40 require explicit nullable IdleMonitoringSuppressed context; timed scenarios can supply or remove it. This does not implement the engine's idle state machine or alarm-class terminal actions.

The standalone suite passes 250 checks. New cases cover exact threshold/hysteresis boundaries, pickup interruption and restart after missing input, retained targets across source loss, acknowledgement, overrun/self-reset, fallback inhibition/rearming and explicit idle context. A bounded running-host grouped read verifies source plus qualification through alarm, correction, loss and recovery; the existing free-alarm process test also passes. No physical controller changes or parity-score increases were made. See the handoff for the final full-regression result and remaining acceptance gates.

## Flexible-limit recovery and timer-ordering evidence

P2 manual B37581 revision N (release 2.17-0) page 636 was extracted and visually inspected. Its fallback description does not resolve the site profile's equal 20 ms pickup/fallback reboot alarm: a trial concurrent-timer interpretation suppressed that configured pickup. The timer-origin change was removed; post-pickup fallback remains provisional pending the matching 2.15 physical trace. The matched SID separately declares 11117 (15.25 Flexible limit 25) and 10280 (Flexible alarm set 2 - latched, limit 25 at bit 8), allowing a direct comparison rather than assuming both readings have identical semantics. XT-Flexible-Limit-Bench-Protocol.md records exact handles, timing cases, capture uncertainty and restoration requirements; it has not been executed.

The retained implementation change resets a pending fallback interval when either source or enable becomes unknown. Recovery must qualify again and receives the full modeled fallback interval; already-expired inhibition remains until in-range or explicit disable. Previously the stale timer could expire immediately after recovery. The logic component suite passes 19 tests including both unknown paths, independent fixtures and expired-state preservation. The standalone suite passes 255 checks including recovery through the real WSET configuration, and the running-host flexible-limit source/qualification test passes. Full regression results are recorded in the handoff after completion. No settings, firmware or parity score was changed.
