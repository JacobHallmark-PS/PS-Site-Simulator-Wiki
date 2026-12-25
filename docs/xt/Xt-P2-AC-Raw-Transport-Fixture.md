# P2 raw AC transport fixture

`scripts/emulator/xt/verification/test-xt-p2-ac-raw-transport.py` prepares a separate standalone fixture for the source-proven eighteen-byte PSC2/PSC3 receive transport. It extracts the existing native PSC and DMA implementation without changing shipping source, executing a guest or assigning physical units. The [original sample-path report](Xt-P2-AC-Raw-Path.md) supplies the descriptor and firmware cursor evidence.

The fixture supplies explicit deterministic sixteen-bit response words. Its exchange callback checks the actual captured nine-word transmit sequence and the native sixteen-bit exchange width. The actual PSC primitive stores the response bytes, updates its eighteen-byte RX alarm and exposes the RX register to the actual DMA minor-loop implementation. The fixture bus routes those exact RX/TX register addresses and a bounded synthetic RAM range. It preserves the native `address_space` byte arrays and checks every destination byte, halfword order, stride and ring guard.

Four captured descriptors are retained byte for byte except their RAM source/destination addresses, which are replaced by explicit synthetic fixture addresses. RX channels 2/3 retain source offsets zero, destination offsets two, NBYTES eighteen, CITER/BITER 10,000 and destination-last minus 180,000. TX channels 34/15 retain source offsets two, destination offsets zero, NBYTES eighteen, source-last minus eighteen and CITER/BITER one. Channel 34 retains CSR `0x0f20`, linking channel 15. The native DMA MMIO writer installs every descriptor byte, so its complete-descriptor checks remain active.

The native software START register explicitly starts channel 34. This synthetic stimulus tests the existing 34-to-15 major link independently of ERQ. It does not represent an external GPIO29 edge. The actual extracted `xt_dma_enable` rejects channel 34 when experimental inputs are unavailable; with that provisional option enabled it sets ERQ but generates no edge request. Both behaviors are checked. There is no automatic GPIO29, GPT or converter-frequency connection in this fixture.

The original format `0x0280c000`, RX command `0x85`, RX alarm eighteen and TX command `0x81` are retained. FIFO capacity is an explicitly synthetic 64-byte partition; this test does not establish the board's FIFO SRAM partition. Caller-driven exchange ordering and consumer polling instants are also synthetic. No real-time performance claim follows from this standalone test.

| Fixture case | Required observation |
| --- | --- |
| Complete frame and linked transmit | Distinct boundary words, including `0x0000`, `0x7fff`, `0x8000` and `0xffff`, retain complete big-endian bytes; both RX descriptors decrement exactly once |
| Unavailable response | Callback refusal leaves TX head/count, RX count, CITER and destination unchanged |
| Incomplete frame | Eight words leave RX at sixteen bytes without DMA service or destination visibility; the ninth word reaches eighteen and retires one minor loop |
| Request gates | Clearing ERQ or RX DMA_EN retains the queued frame; restoring both permits the actual transfer |
| Width/alignment/empty guards | Native mismatched-width, odd-address and empty-source paths stop with their original named reasons |
| Major loop and ring | 10,000 actual two-port frames decrement/reload CITER and wrap the 180,000-byte rings; the next frame overwrites only the first complete frame and clears DONE |
| Derived cursor arithmetic | Actual CITER/BITER feed the twenty-frame margin; original previous-end/count/raw-counter rules retain wrap and the 149-frame cap |
| GPIO source unavailable | Original enable guard remains active; provisional ERQ alone does not create channel 34 service |
| Explicit software START | Actual channel 34 START and its major link fill both TX FIFOs even with their ERQ bits clear |
| FIFO and mode guards | Disabled transport, zero RX capacity, full TX capacity and unsupported format retain native outcomes without an exchange |

The cursor checks are C arithmetic derived from the exact original `DMA5125_LastMajorLoop` and `Get_GolbalInformation_for_Filtering` bytes. They read actual native DMA MMIO CITER/BITER. The original PPC functions are not translated or executed by this fixture. The cap stores the actual new end while limiting count to 149; a subsequent poll at the same producer end has count zero. The fixture does not claim that excess frames remain pending. Original filters, calibration, gain assignment, measurement units and physical terminal/channel mapping remain outside its execution scope.

| Input | SHA-256 |
| --- | --- |
| Native `xt-psc.h` | `f7f8d088baa9c7fd17a7103db7d3aa85f68526562e586bb991989708172e3bf0` |
| Native `xt-psc.c` | `c069ff31d8f8dea95194662c0996e96dd48f5e1946cc2af7099e039666fa9f31` |
| NAND-safe `hw/ppc/xt-machine.c` | `eb4944792e6daff4a242a33b6f2df0adb83308d30bc79f7ead0738b9d82d427a` |
| Original sample-path report | `bd142fb47dd761658dbd5aa23b8a9fb07762658d47315f23985731e1e25e7779` |
| Earlier descriptor capture | `0e930dbe17944a8127e779388199079fafcdd307d1fa12973db77e8ff5243b4c` |
| Original `DMA5125_LastMajorLoop` bytes | `70b05a5587f9ebe4b8896243d1db960bbb7e7ae9fa76c481d27f4b4cdf5c7f51` |
| Original `Get_GolbalInformation_for_Filtering` bytes | `1e8b1c7a6904e4fe654d7a48a5adcfe9fbd49aa5da9d8f529d4320947730e1bb` |

The original application identity is `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`. Descriptor evidence is the earlier twenty-second capture; it is not the independently anchored sixty-five-second RAM context. The source-path report retains that distinction. The fixture's provenance saves all original descriptors, complete source identities, exact extracted source byte ranges/hashes, original cursor byte contexts and explicit synthetic fields. Extraction replaces only the PSC local-header include with the exact hash-pinned header content; no native function body is rewritten.

The first emit-only preparation passed at `artifacts/xt-research/qemu/profiles/ac-raw-204xxz8t/provenance.json`, with fixture C SHA-256 `1d636c2a34e56826cbf5f80d8dd9bc0383360983f2d9ca11aa8c21f85bbbb25b`. The first compiler attempt then failed a controlled fixture bus-adapter indentation warning under `-Werror`; its output is retained at `profiles/ac-raw-2m0eb4i6/build.log`. Adding braces to that fixture loop changes no extracted native function. The corrected emit-only preparation passed at `profiles/ac-raw-de9gir8l`, with C SHA-256 `b3f79aab61da7b0c42cd2463f54df8e4eba46cfea83f7e78f0a20c21c294a23b`. Root subsequently compiled and executed that exact source successfully: all ten cases and the strict result validator passed at `profiles/ac-raw-mkoa6fv4/result.json`, recorded in `p2-ac-raw-transport-helper-native-corrected-20261002.log`. An earlier invocation used the unsupported `--compile-run` option and produced no fixture; compilation/execution use the script without options.

Each later invocation creates a new preserved case containing source/provenance and, when authorized, compiler output, executable identity and raw fixture results. The Python validator requires the exact ten named cases and explicit no-guest/no-GPIO/raw-word scope fields before recording PASS.

Continuous native acquisition still needs the actual producer edge, converter response timing, converter/channel identity and physical scaling. This fixture supplies transport verification for controlled raw input; it does not close those evidence gaps or justify writing measurement globals to bypass the original path.
