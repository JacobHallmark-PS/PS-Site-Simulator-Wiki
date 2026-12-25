# Windows PGO socket-close layout

3 October 2026. The first trained public SINGLE build passed ten original
firmware terminal/NAND controls, but failed its ROM control before `cont`.
The reference ROM control passed. The candidate with SINGLE disabled finished
the complete stopped RAM write/readback, then exited with Windows access
violation `0xc0000005` during QTest socket closure. The original failed report
is retained in `profiles/tosingle-inline-public-pgo-use-rom-native-root-first`.
It is not an accepted arithmetic or speed result.

An owned debugger reproduction retained both exception chances, complete
context, code and stack bytes. The debugger changed scheduling and is diagnostic
evidence only. Stack values are candidate return addresses, not an unwound call
stack. The read-only PE review in `profiles/windows-close-metadata-root-first`
provides a separate concrete layout finding:

| Image | Close scope begin RVA | End RVA | Within its function |
| --- | ---: | ---: | --- |
| NAND-safe reference | 4,094,856 | 4,094,868 | Yes |
| Untrained public SINGLE | 4,095,816 | 4,095,828 | Yes |
| Trained public SINGLE | 435,722 | 172,596 | No |

The trained scope is attached to `qemu_close_wrap.cold`; its begin exceeds its
end and falls outside that function's exception range. The original inline
MinGW `__try1` macro emits a `.text` directive. GCC inlined the protected close
routine into its caller and partitioned the caller into different code sections.
The malformed scope and misplaced region are an actual linked-image defect;
the repaired build now passes the unmodified native ROM control described
below. The earlier failed executable and its evidence remain unchanged.

The distinct `qemu-11.1.1-tosingle-inline-seh` candidate adds only GCC Win64
`noinline`, `noclone` and an explicit `.text` section to
`qemu_close_socket_osfhandle`. Its complete original function body, handler,
close operations and header macros remain byte-identical. Removing the added
declaration attributes restores the complete parent Windows source. The
public SINGLE arithmetic, NAND machine and guest clock are unchanged.

[GCC documents](https://gcc.gnu.org/onlinedocs/gcc/Common-Attributes.html)
the function attributes; its [optimization documentation](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
states that a user-defined function section disables hot/cold block
partitioning. This candidate constrains one host routine rather than changing
the build's general optimization flags. It is being built in a fresh
generate/use namespace; earlier profiles and the failed executable remain
immutable.

The fresh generate build trained on five actual firmware runs and produced 709
profiles in its separate profile directory. Its generate and use images both
have a distinct protected close function with a valid exception scope. In the
use image, the scope is RVA 290,127 through 290,139, within the function's
290,039 through 290,181 range, and retains the original exception handler.

Ten original terminal/NAND controls passed in
`profiles/tosingle-inline-seh-use-state-native-root-first/result.json`
(SHA256 `7ab80743df188bc5cf3b7654bed9ce0d13b5994403d517579df51dc5c207ba63`).
Every original terminal group and complete private NAND comparison passed;
all ten owned children joined without forced cleanup.

The reference, repaired candidate off, and repaired candidate on ROM controls
passed in `profiles/tosingle-inline-seh-use-rom-native-root-first/result.json`
(SHA256 `ae45d9ef836dbf0373015170dc099c8c7298d226c767dbf5e94ef541901efea4`).
Each retains the original QTest socket close before execution, replays all
700,416 operands, and compares every complete 64-byte architectural record,
416-byte register snapshot, input readback and completion marker. Each process
exited normally with actual owned QMP EOF. This establishes that the repaired
trained runtime survives the formerly failing close path under these controls.

The actual JIT review passed separately in
`profiles/tosingle-inline-seh-use-jit-root-first/result.json`
(SHA256 `18dfab56806978838e36abd0d72c38804308ffe010f1473f89f7730b6eb44981`).
It replays the complete original architectural records without modifying native
evidence and decodes contiguous captured executable bytes. The reference and
disabled candidate emit four conversion-helper calls; the enabled candidate
emits none. The common block is 336 bytes. The conversion block grows from
1,520 to 2,008 bytes, so the removed calls alone do not establish a speed gain.
Manual spill and slow-path review is recorded separately.

Performance, fleet capacity and complete physical site behavior remain
unaccepted until independently measured.
