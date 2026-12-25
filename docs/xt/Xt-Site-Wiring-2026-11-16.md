# Woodward site-terminal evidence and remaining native sensing gaps

Follow-up: the [NAND/terminal expectation review](Xt-Terminal-Expectations-2026-11-16.md)
found a permitted P1 capture in the existing personal-test kit and proved all
12 P1 and 23 P2 electrical input channels individually. Native Walmart relay
ownership and application identity remain separate gaps; the earlier statements
below about unverified P1 routing describe the state before that test.

16 November 2026. This continues the [panel transport](Xt-Panel-Transport-2026-11-16.md)
and [two-device performance](Xt-Panel-Timer-2026-11-16.md) work. The external
drawings are available locally. Missing external wiring documentation is **not**
the general blocker to live sensing. The remaining native blockers are the
internal electrical conversion, acquisition timing, firmware-specific routing
and ownership described below. No new physical bench work was performed.

## Sources and dates

`artifacts/xt-research/site-wiring-20261116/sources.json` records absolute local
paths, full SHA256 hashes, PDF metadata and page counts. Adjacent page text and
rendered PNGs retain the inspection evidence. PDF page numbers below are
one-based, distinct from drawing sheet numbers.

| Evidence | Local site location and inspected sheets |
| --- | --- |
| Publix 208 V and 480 V REV5 | `references/site/Publix New Switchgear/Drawings Publix New Style/Current Versions/`; E201/E203/E209/E211/E212/E213 (PDF 20/22/28/30/31/32), I/O report PDF 8. Revision lists include 23 March and 27 November 2023 changes. |
| Walmart 1362 CD set | `references/site/walmart-1362/Review-As Shipped/Drawings/Copy of CD - Walmart 1362 (CDSET - 1227531 - 1 - 4) - 1.PDF`; January 2025 utility revisions. |
| Walmart 1362 engine cabinet | Same directory, `EM-200V-A0002690-Diesel-Skintight 625kW (ECC).pdf`; sheets 101/106/107/108 (PDF 13/18/19/20), 5 April 2023 release. Sheet 107 includes the explicit red Gen 2-only rupture-basin annotation. |
| Walmart 1362 generator breaker cabinet | Same directory, `200V-A0007492_GBC.pdf`; sheet 101 (PDF 7), revision B dated 9 February 2021. |
| Walmart 5809 CD set | `references/site/WalMart 5809 - 102181 Edinburg TX/LTP _conversion/Copy of CD - Walmart 5809 (CDSET - 1191065 - 1 - ASB) - 1.PDF`; March 2026 as-built set, including LTP sequence. |
| Walmart 5809 engine cabinet | That site's `Review-As Shipped/Drawings/200V-A0007168_NATGAS (ECC).pdf`; sheets 101/107/108 (PDF 13/19/20). Sheet 101 has a dated 16 August 2021 wire-gauge correction. |
| Controller installation manual | `references/manuals/woodward-p1-37668.pdf`; the actual pages identify publication **37580A**, despite the filename. Sections 3.3.5/3.3.6/3.3.10/3.3.13 cover voltage, CT, discrete and auxiliary analog terminals. This is generic device evidence, not a selected-site configuration. |

Associated mail/document text, paths and dates are retained in
`associated-documents.json`. The 30 May 2025 Walmart 1362 commissioning mail is
later than its January 2025 CD set: it reports completion in CTT 100 ms, remote
Isolate testing, a blown G1 trip fuse and incorrectly landed voltage-bias wires.
These field corrections qualify the as-shipped output wiring; they do not give
an alternative ADC map or prove every analog input healthy. No timer override is
inferred from them.

The 13 May 2026 Walmart 5809 commissioning mail confirms LTP conversion after the
March 2026 as-built set and supersedes the older as-shipped operating context. It
also reports Gen 1 backfiring/slow starting requiring service. It does not certify
the retained desktop XT hardware. The simulator already has the LTP site choice;
no sequence or timer was changed in this review. Publix later documents and their
unresolved timer/configuration conflicts remain recorded in
[the prior dated-document review](Publix-Later-Commissioning-Evidence.md).

## Publix electrical contacts

E211 uses common terminal 66, E212 common 152. Both return on wire 20406.
Values below mean voltage present at the input relative to its common, before
firmware inversion, alarm classification or filtering.

| Input / terminal | Drawing contact | Current plant binding |
| --- | --- | --- |
| DI1 / 67 | Series local/remote NC E-stop | `!EmergencyStop` |
| DI2/3/4 / 68/69/70 | SCS Off / Engine Run / Online | Corresponding physical selector position |
| DI5/6 / 71/72 | MSS Load Follow / Isolate | Corresponding physical selector position |
| DI7/8 / 73/74 | 52-M / 52-G auxiliary B | Actual `AuxiliaryB`, including its delay and stuck-contact faults |
| DI9 / 75 | Utility remote start CTB 9/10 | `RemoteStart` |
| DI10 / 76 | SS3 service disconnect, revised NC contact | `!ServiceDisconnected`; retain revised polarity |
| DI11/12 / 77/78 | Main / generator bell alarm A | Respective breaker `TripLatched` |
| DI13 / 141 | SEL UPR trip C01/C02 | `SelTrip` |
| DI14 / 142 | SEL relay fail A07/A09 | Unresolved; no independent relay-health model |
| DI15 / 143 | PS1 DC OK 13/14 | Unresolved |
| DI16 / 144 | Battery charger healthy 3/4 | Unresolved; do not substitute a generic alarm Boolean |
| DI17 / 145 | TVSS alarm | Unresolved |
| DI18 / 146 | CR1 86R contact 14/16, utility-option wiring | Unresolved; software lockout is not this physical contact |
| DI19 / 147 | Genset fault ITB 7/8 | `EngineFault` |
| DI20 / 148 | Remote service-disconnect circuit | Unresolved; distinct from local SS3 and the ETB 20/21 remote command path |
| DI21 / 149 | Spare through ITB/ETB 10 | Unresolved; no inferred external termination |
| DI22 / 150 | Rupture basin ITB 22 | `RuptureBasin` |
| DI23 / 151 | Separate onboard generator breaker Aux B, ITB 23 | Unresolved; do not reuse the switchgear 52-G contact |

The existing fifteen bindings agree with the drawings. No extra healthy contact
was invented. `PublixFirmwareWiringTests.cs` now checks NC polarity, each selector
position, mapped alarms, independent snapshots, delayed auxiliary transitions,
stuck feedback and all eight unresolved inputs against the current source.
It uses the real Breaker implementation at the terminal-provider boundary;
it does not run a controller scan or infer physical health from a simulated test.

## Voltage, current and auxiliary analog circuits

Publix E201 routes generator CTs through SB2 to GSC L1 **4/3**, L2 **6/5**,
L3 **8/7**. The residual return passes through **2/1**. The sheet leaves CT
primary ratios as `XXXX:5` and refers to the mechanical design; that placeholder
must not become a guessed fitted ratio. Generator A/B/C voltage reaches
**30/32/34**, with neutral **36**. E203 routes utility A/B/C voltage to
**22/24/26**, neutral **28**. The 208 V Woodward branches are FU14/15/16;
the 480 V branches are FU21/22/23. On 480 V the SEL branch uses the 277:120 UPT,
but the Woodward branch is upstream of that PT. Do not apply the SEL PT ratio
to the Woodward voltage input.

Utility CTs go through SB1 to SEL 700-GT E01/E02, E03/E04, E05/E06. They do
**not** supply an invented Woodward mains-current channel. E213 routes SEL
AO301 C09/C10 to GSC AI3 **13-/14+** for utility real power. AI2 **11-/12+**
is the fuel interface, with the external sender supply and return on the shown
ITB/ETB circuit. AI1 **9-/10+** is spare. MPU is **79+/80-**. Speed and voltage
bias are outputs **16+/17-** and **19+/20-**; the load output **108+/107-** is
AO3, not AI3. The selected SEL and Woodward scaling exports still have the
documented endpoint/polarity conflict; the drawing does not resolve it.

Walmart 1362 ECC sheet 101 identifies 1000:5 CTs and the same generator current
and residual terminal pairs. GBC sheet 101 establishes the voltage origins:
ECC-ITB1 1/2/3/4 is alternator-side A/B/C/N, and 5/6/7 is the switchgear-bus
side of 52-G. ECC fuses route these to generator **30/32/34/36** and local
"mains" **22/24/26/28**. The **38/40** busbar pair branches from the latter A/B
circuit. Thus these local "mains" terminals must not simply receive utility
voltage regardless of tie/breaker state.

Walmart 5809 ECC sheet 101 shows the same terminal destinations, 1000:5 CTs and
GBC interconnect labels; sheet 108 marks all three auxiliary analog inputs spare.
The inspected 5809 folder lacks the separate GBC drawing used above for 1362;
do not silently use the 1362 cabinet as proof of every 5809 upstream connection.
The 1362 diesel ECC instead labels AI2 as fuel. Its site configuration connects
fuel on Gen 1 only; no new Gen 2 sender is inferred from a generic cabinet sheet.

## Walmart contacts and the native boundary

Both ECC drawings route DI1/2/3 (67/68/69) to NC E-stop, selector Off and Engine
Run. DI7 (73) loops **controller R08 terminals 53/54** back into its input; it
is not a direct main-breaker wire. DI8 (74) comes from generator breaker Aux2 B;
DI9 (75) is battery charger AC alarm; DI12 (78) is bell alarm A. On 1362 DI4/5/6
and DI10 are spare, and DI11 (77) rupture basin is explicitly wired only on Gen 2.
On 5809 DI10 is the low-oil provision and DI11 is the NC low-coolant contact.
The provision alone does not establish an installed low-oil sender.

Existing `SiteWiring.GeneratorDiscrete` already models the R08-to-DI7 loop for
linked application modes, and the site JSONs preserve the different DI11 sources.
Feeding a native P1 from C# alarm values would bypass electrical polarity and
filtering. Feeding its DI7 from the shadow C# controller's relay would also give
the wrong controller ownership. An eventual native loop must use that native
device's validated relay state and preserve contact transitions.

The shipping Walmart native panel still has no P1 contact provider. The retained
P1 descriptor is bench application 2.17, whereas these site settings are 2.15.
The available P2 all-input native test proves neither P1 routing nor P1 timing.
No P1 capture was fetched from the excluded tree. `GeneratorMains.Sample` also
currently defaults its simulated measurements to utility; it is not a valid
terminal-value source for the newly traced 1362 bus connection. This review has
not changed that separate controller model or its protection behavior.

## Internal mapping and physical health remain unresolved

Drawings and installation manuals establish terminals, external circuits and
interface types. They do not establish the fitted ADC, board revision, front-end
gain/offset, response latency, raw channel order or acquisition edge. Earlier
P2 research identifies software consumers and synthetic raw-frame transport,
not a validated terminal-to-raw engineering transfer. Fuel and AI3 use a separate
auxiliary acquisition family; they must not be inserted into the AC sample array.
No direct writes to firmware measurement variables or inverse fitting through
editable calibration settings were added.

Jacob reports that some retained XT units were removed with damaged analog
inputs or other faults, with unit and channel unspecified. No matching
unit/channel health certificate was found in the reviewed records. Therefore
**no physical nonresponse is used as negative mapping evidence**. Historical
site commissioning success and a booting display do not certify a retained
bench channel. Unit serial/board revision and channel-specific health evidence
remain prerequisites to interpreting any future physical response. No new
bench work or physical hardware build was authorized or performed.

## Verification

Strata reported `loaded: false` and no Qwen/llama process was present before
these checks. Qwen remained unloaded; no model work was needed for this review.
Logs are in the evidence directory above:

- `publix-wiring-test.log`: **56** current-source terminal boundary checks passed.
- `walmart-io-test.log`: **28** generator I/O tests passed.
- `walmart-5809-test.log`: **14** site tests passed.

The new Publix check is included in `scripts/build.ps1 -Full`. It can also run
alone through `scripts/emulator/tests/test-publix-firmware-wiring.ps1` without
firmware bundling or access to the excluded tree. Existing dirty changes remain
intact. No new native analog route, timing change, persistence backend or
performance claim follows from these wiring tests. Earlier transport, fleet,
persistence and regression results retain their stated limits in the linked
records; live AC/analog sensing and native Walmart inputs remain incomplete.
