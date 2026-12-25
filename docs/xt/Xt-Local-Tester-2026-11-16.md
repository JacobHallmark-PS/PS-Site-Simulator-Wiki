# Local native contact tester and original analog response

This continues the [terminal expectation audit](Xt-Terminal-Expectations-2026-11-16.md) and [site wiring review](Xt-Site-Wiring-2026-11-16.md). The local build is a contact tester, not an accepted firmware-controlled electrical simulator. Live plant AC/auxiliary analog integration remains incomplete. No firmware, native timing, protection pickup, transfer timer or original settings was changed in this slice. Existing uncommitted work was retained; the excluded directory and its recomp were not used. Nothing was committed or distributed.

The subsequent [settings-retention investigation](Xt-Settings-Retention-2026-11-16.md) adds isolated current-source NAND storage and a host lifecycle, but repeated original saves fail without a continuous RTC calendar. The default contact tester remains volatile. The separate experimental storage option is not reliable settings-persistence acceptance.

## Changes available in the local build

Walmart now has one independent native P1 panel per generator. Selecting a generator starts its guest when Real firmware is enabled; previously visited guests keep their own inputs and state while hidden. Disabling Real firmware or closing the site stops both. The first full workspace check exposed a startup race: both instances requested the same Toolkit forward. GEN1 now uses local `127.0.0.2:666` and GEN2 `127.0.0.4:666`. The subsequent actual workspace/native lifecycle check passed. These are host forwards, not invented site Ethernet addresses.

`WalmartFirmwareWiring` uses the selected site's electrical terminal sources, independent of the C# controller's configured DI meanings. Destin GEN1 supplies six contacts and GEN2 seven; Edinburg supplies seven for each. DI7 remains unresolved because ECC 106/107 loops the native unit's R08 back into DI7. It does not use the C# relay or main breaker as a substitute. Unmapped spares and provision-only circuits remain nullable. Explicit instructor terminal overrides apply, including deliberate DI7 stimulation. Breaker inputs retain the physical auxiliary delay/stuck-contact behavior. No analog mapper was inferred from those contacts.

The common panel transport now accepts P1's twelve inputs or P2's twenty-three, with the correct status denominator and unchanged FIFO semantics. A research runtime override no longer implicitly relocates the capture path. An explicit absolute `PS_XT_P1_CAPTURE` or `PS_XT_P2_CAPTURE` may select a local capture. The tester launcher binds the permitted retained P1 capture by full SHA256 rather than restoring or searching excluded files.

The P1 dump is application **2.17-0/54725**, OS 1.10-4; Walmart as-left applications are **2.15-0/53422**. Both native P1 guests still use the captured bench settings. Publix uses the existing bundled P2 2.15-0/53419 / OS 1.10-5 and fifteen supplied contacts. The ordinary simulator continues to own the simulated plant; native actuator ownership is unavailable. Instructor speed/step/reset still do not advance or restore the independent native guest. Settings changed in the guest remain volatile.

## Original analog behavior verified without forced readings

`scripts/emulator/xt/verification/verify-xt-p2-raw-response.py` is a self-contained bounded verifier. It does not import the relocated firmware extraction tools. It binds the retained native package, original NAND, metadata, SID and immutable research settings seed, creates a private writable NAND overlay for each run, and sends only bound read-only Servlink requests. It injects full raw frames through the existing research PSC/DMA interface, not application measurement globals. The frozen runtime is `windows-p2-ac-raw-memtx-ns-probe-none`, executable SHA256 `0b4eb05821fe31934cadb70b6d03b314519e6dda820d59a1ab15aae147099109`.

The raw source uses fixed peak amplitudes **1000 and 2000 signed counts**, with a declared synthetic 60 Hz waveform at 100,000 ns intervals. It never divides by live calibration or PT/CT settings to force a desired meter value. The first run exercised the three queried lanes. The second used balanced phases on all nine named generator-voltage, generator-current and mains-voltage lanes. Other lanes were explicitly zero only as a synthetic fixture, not as a healthy physical terminal assertion. Each run delivered 4096 frames to each ADC port, completed the original RX DMA history, and retained the base capture and seed hashes.

Balanced-case original Servlink readings:

| SID measurement | 1000-count peak | 2000-count peak |
| --- | ---: | ---: |
| 123 Mains voltage L3-N | 28.945431 V | 57.889015 V |
| 111 Generator current L1 | 187.019165 A | 374.026947 A |
| 114 Generator voltage L1-N | 28.937939 V | 57.876591 V |
| 117 Generator frequency L1-L2 | 60.000591 Hz | 59.999512 Hz |
| 144 Generator frequency | 60.000175 Hz | 59.999752 Hz |
| 147 Mains frequency | 59.999809 Hz | 59.999931 Hz |

Voltage/current began at zero. Their amplitude ratios were 1.999936, 1.999939 and 2.000025. Frequency handles/types were independently checked in the original SID, SHA256 `d03c7da9bf41e194d067cc69466a12b3e44e29bf224ccc9fdc6d7f3331f761dc`. This establishes original nonzero software response and synthetic frequency response. It does **not** establish volts/amperes per physical terminal count, a healthy captured board, or continuous live integration.

Strict acquisition acceptance still fails: the balanced runs had 217 and 1552 source starts one nanosecond late; panel termination still produced Winsock 10054 rather than clean EOF. Neither failure was suppressed or relabeled as timing parity. `live_integration_accepted` remains false. Records, exact requests/replies, raw sources, native logs, private overlays and a copy of the runner are retained under:

- `artifacts/xt-research/terminal-expectations-20261116/raw-count-response-first/`
- `artifacts/xt-research/terminal-expectations-20261116/raw-count-response-balanced/`

## Performance, persistence and regression scope

The two-P1 panel observation used the shipping portable native executable, live Walmart providers, visible offscreen panels, a 30-second warmup and a 30-second observation. Both rendered frames and completed 541 contact writes. Measured guest progress was 96.68% and 100.01%; host CPU averaged 0.127 cores and the maximum dispatcher pump gap was 29 ms. Heartbeat timestamps can be one second apart, so this short window does not establish a 3.3% sustained deficit or a speedup. It also does not establish full speed on a busy company laptop. Evidence: `tmp/xt-live-tester-20261116/p1-fleet.json`. Earlier P2/timer-candidate measurements remain separately scoped in [the timer record](Xt-Panel-Timer-2026-11-16.md); that research runtime was not promoted here.

The persistence recheck again observed shipping MMIO storage change from `57645772` to `12345678` in process and revert to `57645772` in a new process, with the immutable capture unchanged. The separate `windows-nand-safe-none` backend passed its format/error and joined-exit restart checks. This is not original Save Values retention or host integration acceptance. Evidence: `artifacts/xt-research/terminal-expectations-20261116/persistence-recheck/result.json`. The [persistence proposal](Xt-P2-Shipping-Persistence-Proposal.md) still requires the scoped native backport, per-device writable identity, seed validation, graceful exit/join, and ordinary save/copy/reboot readback.

Targeted checks passed: 71 panel transport checks, 158 Walmart terminal-provider checks, 12 actual Walmart workspace/native lifecycle checks, 56 Publix wiring checks, 28 existing generator I/O cases and 14 Walmart 5809 cases. The initial workspace timeout was a failed attempt; the distinct-forward fix passed the subsequent run. The broader applicable regression run passed all 26 suites, the standalone P2 pack boot/display/close check, 27 Publix Toolkit lifecycle checks, 11 write-ordering checks, the 71 transport checks, 39 scalar-state checks, and `--verify-ui` / `--verify-clock`. Log: `tmp/xt-live-tester-20261116/regression.log`. This used the reviewed regression tail with relocated test paths and four workers; it did not invoke the standard full build or excluded firmware bundler. The current engine and rebuilt Walmart pack were tested alongside the existing Publix packs.

The prepared local artifact is `artifacts/xt-contact-tester-20261116/`. Run its `Start-Local-Tester.ps1`; read its `README.md` first. `-VerifyOnly` passed and checks every recorded build/dependency hash and Qwen load state. The tester uses the existing permitted P1 dump in this repository rather than copying another full dump. It is intentionally not a portable distribution. The interactive launcher itself was not left running; actual workspace/native startup and shutdown were exercised by the test harness. Engine SHA256 is `7998c68b5f932caf2b8b1335c5770162b0fd23ea828d1b151e59745bdf20ee9a`; Walmart pack SHA256 is `42cb486413c7c62b5d0815a4c1d3ce048fbd168794813dd564989c70ab5460cd`. All packaged files and local dependencies are listed in `tester.json`. The preparer retains existing output directories and never reseeds guest settings.

Qwen was used for static review only. Its response was truncated and was not treated as evidence. Strata confirmed `loaded:false`, the unload endpoint reported `unloaded`, and process inspection found no Qwen/llama process before all tests. The unload receipt is `tmp/xt-live-tester-20261116/unloaded.json`.

## Remaining readiness work

1. Establish the fixed terminal-to-converter transfer/range, physical sample trigger and unknown lane roles from authoritative hardware evidence or a healthy unit trace already available. Nominal RMS coefficients and a correct 60 Hz synthetic response are insufficient. Do not invert editable calibration/settings to make the simulator agree. Publix fitted CT primary remains unspecified in the reviewed drawing; auxiliary fuel/SEL input assignment/scaling conflicts remain unresolved.
2. Close continuous raw input/clock ownership and exact-source cadence/EOF acceptance. Then implement the host physical-source adapter and prove settings changes affect original firmware results naturally. The separate finite verifier is not a host live feed.
3. Verify P1 analog paths independently; do not reuse P2 board or register assumptions. Resolve the P1 2.17 versus site 2.15 runtime/settings mismatch and native R08 loopback ownership.
4. Complete the per-device RTC lifecycle and repeat original save/copy/restart acceptance. The new optional private NAND host path uses QMP shutdown, but both P1 and P2 repeated saves fail with the incomplete calendar path. Advancing explicit synthetic RTC anchors passes the P1 diagnostic; repeating the same anchor fails. This is not yet a packaged persistence fix.
5. Prove firmware output ownership and physical plant response before native operating/transfer fidelity claims; then measure both controllers under representative laptop load. Distribution also requires firmware provenance/licensing resolution. No external sharing is authorized or performed.
